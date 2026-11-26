# AWS X-Ray Exporter for OpenTelemetry

This project allows reading trace telemetry (segment documents) pulled from the AWS X-Ray REST API and converting/forwarding it to an OpenTelemetry OTLP-compatible endpoint. 

It enables an observability solution to analyze the trace telemetry directly captured via e.g. OpenTelemetry together with X-Ray instrumented AWS services. Especially for fully managed (serverless) services such as Amazon API Gateway, which ONLY [support tracing using X-Ray](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enabling-xray.html), the integration of X-Ray gives much better insights and end-to-end visibility. 

### Original Trace in X-Ray
![X-Ray](images/x-ray.png)

### Trace exported into [Dynatrace](http://www.dynatrace.com)
![Dynatrace](images/dynatrace.png)

### Trace correlation 
As AWS X-Ray uses its proprietary trace context. A transaction which passes multiple tracing systems such as X-Ray and OpenTelemetry (using W3C-TraceContext) or other tracing systems, will generate separated traces. To follow such a transaction you need to correlate the traces by capturing the trace context from the incoming different tracing system. This concept is also called *[span linking](https://opentelemetry.io/docs/concepts/signals/traces/#span-links)*. 

#### Span-Linking with Dynatrace
Dynatrace OneAgent automatically captures the X-Ray trace-context within AWS Lambda invocations and stores them as a span-attribute (```aws.xray.trace_id```). To make this an actual span-link attribute, you can set-up a [OpenPipeline Span Processor]() with the following 

Matching condition
```
isNotNull(aws.xray.trace_id) AND isNull(aws.xray.segment_id)
```
and DQL processor definition
```
fieldsAdd span.links = array(record(trace.id=replacestring(substring(aws.xray.trace_id,from:7, to:indexOf(aws.xray.trace_id,";")),"-",""), span.id=substring(aws.xray.trace_id,from:indexOf(aws.xray.trace_id,";") + 8, to:indexOf(aws.xray.trace_id,";", from: indexOf(aws.xray.trace_id,";")+1))))
```

### Logs in context of traces
AWS services with X-Ray enabled include X-Ray trace IDs in their log events. You can either look up the logs by the origin AWS X-Ray trace context, which is included as span attributes (```aws.xray.trace.id``` and ```aws.xray.segment.id```) or you can transform the X-Ray trace context in log events into the W3C trace context as used by the conversion in XRay2OTLP. 

Whereas the span-id is derived from the segment-id without any further modification, the trace-id is converted using the logic ```SUBSTR(REPLACE_STRING(traceId, "-", ""), 1))```

An example of such a a log processing rule using Dynatrace is
```
PARSE(content, "JSON{STRING:traceId}(flat=true)")
| PARSE(content, "JSON{STRING:segmentId}(flat=true)")
| FIELDS_ADD(dt.trace_id:SUBSTR(REPLACE_STRING(traceId, "-", ""), 1))
| FIELDS_REMOVE(traceId)
| FIELDS_RENAME(dt.span_id: segmentId)
```
for structured logs or  
```
PARSE(content, "DATA 'XRAY TraceId:' SPACE? STRING:TraceId DATA 'SegmentId:' SPACE? STRING:SegmentId")
| FIELDS_ADD(TraceId,SegmentId)
| FIELDS_ADD(dt.trace_id:SUBSTR(REPLACE_STRING(TraceId, "-", ""), 1))
| FIELDS_REMOVE(TraceId)
| FIELDS_RENAME(dt.span_id: SegmentId)
```
for unstructured logs. 

## How does it work?

XRayConnector implements the workflow for polling from the [AWS X-Ray REST API](https://docs.aws.amazon.com/xray/latest/devguide/xray-api-gettingdata.html), does the data transformation and forwarding to an OpenTelemetry OTLP compatible endpoint. The data-transformation semantics converting from AWS X-Ray segment documents to OTLP is implemented in the XRay2OTLP library. 

### Architecture 

| Component | What it is | Where it runs |
|---|---|---|
| XRayConnector | Workflow that implements the data pipeline | Any Kubernetes cluster, e.g. **Amazon EKS** |
| State store | SQL Server storing workflow states | MSSQL in the cluster (as in this repo) or **Amazon RDS for SQL Server** |
| Scaling | [KEDA](https://keda.sh) | In the cluster |
| Cronjobs | Kubernetes CronJobs (defined in `xrayconnector.yml`) for health checks and storage maintenance | In the cluster |

#### Known limitations

##### Supported OpenTelemetry protocol
The **supported OpenTelemetry protocol** is [OTLP/HTTP JSON format](https://opentelemetry.io/docs/reference/specification/protocol/otlp/#otlphttp). 
If your Backend requires a different protocol/format, use an OpenTelemetry Collector.  

##### AWS X-Ray API-Limits
Traces are pulled via the AWS X-Ray REST API. Analytical read operations like `GetTraceSummaries` and `BatchGetTraces` sit in a middle tier of AWS API rate limits. AWS leaves their exact limits undocumented, because throttling depends on both the request count and the backend query cost. When the limit is reached, requests are throttled, which limits the total number of traces that can be pulled. The required number of requests for a number of traces can be estimated with the following formula:

````(NumberOfTraces * (1 + 20*RoundUp(AvgNumberofServicesPerTrace/10)))/100````

This number can be helpful to understand the request limits when optimizing the polling interval to balance telemetry latency and maximizing the number of traces that can be exported from X-Ray. For more details see section [Monitoring](#monitoring).

###### Ways to stay within the limit
* Reduce the number of traces at the source, e.g. with [X-Ray sampling rules](https://docs.aws.amazon.com/xray/latest/devguide/xray-console-sampling.html).
* Tune the polling interval using the [metrics](#monitoring) so the API is utilized continuously without being throttled.

##### Alternative: X-Ray Transaction Search
AWS X-Ray [Transaction Search](https://docs.aws.amazon.com/xray/latest/devguide/xray-transaction-search.html) delivers spans as OTLP-style data via CloudWatch Logs and can be streamed with Firehose. It is not subject to this API limit. Today, important resource attributes are missing from that data, so it cannot yet replace this connector. This connector is best suited for moderate trace volumes or services such as Amazon API Gateway or AWS Step Functions, where X-Ray is the only tracing option.

#### Workflow resiliency
The polling workflow is durable: its progress is checkpointed in the state store after every step, so it doesn't depend on a single pod staying alive.
* **Pod restarts, rolling updates and node failures:** the workflow resumes from its last checkpoint with the same polling window, and steps that already completed aren't repeated. A step interrupted mid-execution is run again, so processing is at-least-once. During a rolling update, the new pod takes over while the old one finishes.
* **Throttled requests:** throttling (including HTTP 429) from the X-Ray API doesn't fail or stall the workflow. The throttled call is logged as a warning, the remaining batches are still processed, and the next polling interval starts on schedule. The affected batch isn't retried, so use the [metrics](#monitoring) to size the polling interval and avoid throttling.
* **Failed or terminated workflow:** the watchdog CronJob detects it and, if `AutoStart` is enabled, restarts it automatically.
#### Workflow resiliency
The polling workflow is durable: its progress is checkpointed in the state store after every step, so it doesn't depend on a single pod staying alive.
* **Pod restarts, rolling updates and node failures:** the workflow resumes from its last checkpoint with the same polling window, and steps that already completed aren't repeated. A step interrupted mid-execution is run again, so processing is at-least-once. During a rolling update, the new pod takes over while the old one finishes.
* **Throttled requests:** throttling (including HTTP 429) from the X-Ray API doesn't fail or stall the workflow. The throttled call is logged as a warning, the remaining batches are still processed, and the next polling interval starts on schedule. The affected batch isn't retried, so use the [metrics](#monitoring) to size the polling interval and avoid throttling.
* **Failed or terminated workflow:** the watchdog CronJob detects it and, if `AutoStart` is enabled, restarts it automatically.

## Getting Started

### Pre-Requisites
The connector needs read access to the AWS X-Ray REST API. The IAM policy must include at least the actions ```xray:BatchGetTraces``` and ```xray:GetTraceSummaries```.

| Option | Configuration | Credentials |
|---|---|---|
| **EKS IAM role for service accounts (IRSA)** (recommended) | Leave `AWS_IdentityKey` / `AWS_SecretKey` unset. The connector uses the AWS SDK default credential chain, which picks up the web identity token injected by EKS. | Short-lived, auto-rotated |
| **IAM role assumption (STS)** | Set `AWS_RoleArn` and `AWS_RegionEndpoint`. The connector assumes the role and refreshes the session automatically. The identity used for `sts:AssumeRole` comes from the default credential chain, or from the access keys if set. | Short-lived, auto-refreshed |
| Access keys (testing only) | Set `AWS_IdentityKey` and `AWS_SecretKey`. | Long-lived, **not recommended for production** |

For role assumption, the trust policy of the target role must allow the connector's identity to assume it.

### Deploy to K8s 

#### Default configuration 
The default configuration (`xrayconnector-config.yml`) uses a **polling interval** of **5 minutes** to retrieve recent traces. 

The XRayConnector pod is configured to use up to 5 workers, which should be sufficient to run the workflow in most scenarios, but it is recommended to test under load conditions. You should consider scaling out workers if your database tables ```dt.NewEvents``` or ```dt.NewTasks``` start queuing up unprocessed events. 

The database is deployed using a stateful-set with 8 Gib storage. As DTFx is based on the event-sourcing pattern, the database can grow very fast. An automatic purge of the history is implemented as a cronjob in **xrayconnector.yml**. The cronjob calls the  [/api/PurgeHistory](#purge-workflow-history) **every 6 minutes** and keeps at least 30 minutes of historic events.

The xrayconnector.yml also includes a cronjob, that automatically calls [/api/WorkflowWatchdog](#check-status-of-the-workflow) to check the status of the workflow **every 3 minutes**. When auto-start is enabled, the workflow is automatically started/restarted.   

#### Step-by-Step Guide
**Step 1)** KEDA v2 is a pre-requisite. Make sure KEDA is up and running.  

For more details how to install KEDA, [see](https://keda.sh/docs/2.15/deploy/)

**Step 2)** Build the XRayConnector container and push it to your target repository
```
# Replace '<YOUR-REPOSITORY>' with your target container registry
docker build -t xrayconnector:latest -f ./xrayconnector/Dockerfile .
docker tag xrayconnector:latest <YOUR-REPOSITORY>/xrayconnector:latest
docker push <YOUR-REPOSITORY>/xrayconnector:latest
```

**Step 3)** Configure database 

Replace PLACEHOLDER in mssql-statefulset-secrets.yml to set the MSSql sa password ([MSSql password policy](https://learn.microsoft.com/en-us/sql/relational-databases/security/password-policy)) to setup database admin.

**Step 4)** Deploy mssql server and create the database
```
#!/usr/bin/env bash
set -euo pipefail

NAMESPACE="xrayconnector"

# 1) Create namespace (ignore error if it already exists)
kubectl create namespace "$NAMESPACE" || true

# 2) Apply secret and statefulset
kubectl apply -f mssql-statefulset-secrets.yml -n "$NAMESPACE"
kubectl apply -f mssql-statefulset.yml -n "$NAMESPACE"

# 3) Wait for the pod to be ready.
echo "Waiting for MSSQL pod to become Ready..."
kubectl wait --for=condition=ready pod -l app=mssql -n "$NAMESPACE" --timeout=300s

# 4) Get the pod name (by label). Falls back to the first pod if label isn't present.
mssqlPod=$(kubectl get pods -n "$NAMESPACE" -l app=mssql -o jsonpath="{.items[0].metadata.name}")

echo "Using pod: $mssqlPod"

# 5) Read SA password securely
read -s -p "Enter SA password: " mssqlPwd
echo

# 6) Create the DurableDB database using sqlcmd inside the pod
kubectl exec -n "$NAMESPACE" "$mssqlPod" -- /opt/mssql-tools18/bin/sqlcmd -C -S . -U sa -P "$mssqlPwd" \
  -Q 'CREATE DATABASE [DurableDB] COLLATE Latin1_General_100_BIN2_UTF8'

echo "CREATE DATABASE command sent."
```

**Step 5)** Configure the polling & forwarding of X-Ray data 

Replace the placeholders in xrayconnector-config.yml with proper values for the AWS role (`AWS_RoleArn`, `AWS_RegionEndpoint`), OTLP endpoints, ..

Access keys (`AWS_IdentityKey`, `AWS_SecretKey`) are commented out by default. Keep them unset when using IRSA or role assumption, as keys that are set take precedence over the default credential chain.


**Step 6)** Configure the function keys and registry in xrayconnector.yml

* (Recommended) Replace all function keys ( host.master, host.function.default, ..), which protect your functions with new ones, encoded in base64. 
    * Generate a new key with e.g. OpenSSL: ```openssl rand -base64 32```
    * Base64 encode the returned key: ```echo -n '<THE NEW KEY>' | base64```
* (Recommended) Replace the host.masterkey used in the xrayconnector-watchdog cronjob ```http://xrayconnector/api/WorkflowWatchdog?code=<REPLACE-WITH-THE-NEW-KEY>``` with the newly created key. 
* Replace &lt;YOUR-REPOSITORY&gt; with the container registry, hosting your image

**Step 7)** Deploy config and XRayConnector
```
NAMESPACE="xrayconnector"
kubectl apply -f xrayconnector-config.yml -n "$NAMESPACE"
kubectl apply -f xrayconnector.yml -n "$NAMESPACE"
```
Checking deployment status...
```
kubectl get pods -n "$NAMESPACE"
kubectl rollout status deployment xrayconnector -n "$NAMESPACE"
```

### Workflow management (REST API)

See ```test.http``` which provides api requests to be run in Visual Studio Code (VSCode) via the [REST Client extension](https://marketplace.visualstudio.com/items?itemName=humao.rest-client).

#### Manually start the workflow
If autostart is disabled, you need to automatically trigger the main workflow timer.

```POST https://xxxx/api/TriggerPeriodicAPIPoller?code=<YOUR-FUNCTION-HOST-MASTER-KEY>```

#### Terminate the workflow
Manually stop the workflow. Does not disable autostart! 

```POST https://xxxx/api/TerminatePeriodicAPIPoller?code=<YOUR-FUNCTION-HOST-MASTER-KEY>```

#### Check status of the workflow
Checks the status of the workflow. If autostart is enabled, enforces a start of the workflow. 

```POST https://xxxx/api/WorkflowWatchdog?code=<YOUR-FUNCTION-HOST-MASTER-KEY>```

#### Purge workflow history
Purges the workflow history for completed, failed or terminated instances. Optionally provide a timespan in minutes to only delete history older than X minutes. 

```
POST https://xxxx/api/PurgeHistory?code=<YOUR-FUNCTION-HOST-MASTER-KEY>
content-type: text/plain

360
```

#### Test API 
A simple endpoint to see if the api is up & running

```GET https://xxxx/api/TestPing?code=<YOUR-FUNCTION-HOST-MASTER-KEY>```

#### Ingest a sample trace into X-Ray for testing 
Sends a sample trace into X-Ray. This feature requires additional actions granted in your AWS IAM policy: ```xray:PutTelemetryRecords``` and ```xray:PutTraceSegments```

```POST https://xxxx/api/TestGenerateSampleTrace?code=<YOUR-FUNCTION-HOST-MASTER-KEY>``` 

#### Send a sample trace to the backend 
Sends a sample trace to the configured OTLP endpoint to validate connection settings. 

```POST https://xxxx/api/TestSendSampleTrace?code=<YOUR-FUNCTION-HOST-MASTER-KEY>``` 

## Monitoring

XRayConnector provides several metrics to monitor its execution: 

| Metric name | Metric type | Unit | Additional dimensions | Description 
|---|---|---|---|---
|workflow.polling_interval|Gauge|Milliseconds|workflow_instance, label|Times spent during polling interval
|api_calls|Counter|Count|api, account, operation, paged, replay|Number of api requests
|api_response_objects|Counter|Count|api, account, objectname|Number of objects returned
|process_memory_usage.total|Gauge|Bytes||Process total memory
|process_memory_usage.gc_heap|Gauge|Bytes||Process managed memory

![monitoring](images/dt_dashboard.jpg)
[Dynatrace Sample Dashboard Configuration](./XRayConnector-Dashboard.json)

### How metrics help optimizing configuration parameters
The following snapshot shows a test-run using the XRay Api simulator mode. It demonstrates an initially poor utilization of the X-Ray API in combination of an unnecessary high latency of data being exported and how it looks after configuration optimization is applied. 

![optimize](images/change_polling_interval.jpg)
In the first phase, a large polling interval is used and the majority of the time spent during a run is waiting, which can be seen in the "Workflow execution time breakdown" **(1)**, as well as the request numbers dropping to zero **(2)**.

After a configuration change, reducing the polling interval targeting only a minimal wait each interval, we see a constant utilization of the X-Ray api and processing of traces during the whole period **(3)**. *Note:  The rise in total api-calls and traces is caused as the simulator returns a fixed number of traces each call, independent of the polling interval.*

The sample also shows a seamless rolling update, having the new pod running in parallel showing a second instance **(4)**, before the first pod is terminated.  

## Contribute
This is an open source project, and we gladly accept new contributions and contributors.  

## License
Licensed under Apache 2.0 license. See [LICENSE](LICENSE) for details.
