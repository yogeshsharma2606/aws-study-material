[← Back to Observability & DevOps/IaC](README.md) | [Main index](../README.md)

# CloudWatch

## What & Why

CloudWatch is AWS's native observability service: logs, metrics, alarms, dashboards, and (with CloudWatch Logs Insights) ad hoc log querying, all in one place, automatically collecting telemetry from most AWS services with minimal setup. It's usually the first (and often only, for simpler architectures) observability tool a team reaches for on AWS.

**Real-world usage:**
- Centralized structured logging for Go services running on ECS/Lambda/EC2, queried via Logs Insights for debugging production incidents.
- Custom application metrics (business KPIs, not just infrastructure metrics) driving both dashboards and auto-scaling decisions.
- Alarms triggering automated responses: scaling actions, SNS notifications to on-call, or even automated remediation via Lambda.
- Container Insights / Lambda Insights for out-of-the-box resource utilization dashboards without custom instrumentation.

## Key Concepts

- **Logs, Metrics, Alarms — three distinct but connected primitives**: Logs are raw event records; Metrics are numeric time-series data (often derived from logs via metric filters, or published directly); Alarms watch a metric against a threshold and trigger an action (SNS notification, Auto Scaling action, EventBridge event).
- **Log Groups & Log Streams**: a log group is a named collection (e.g. per service/Lambda function); streams within it are typically per-instance/per-invocation-batch.
- **Metric filters**: extract a numeric metric from unstructured/structured log lines (e.g. count occurrences of `"level":"ERROR"` in JSON logs) without changing application code to publish a separate metric.
- **CloudWatch Logs Insights**: a purpose-built query language for ad hoc analysis across log groups (aggregations, filtering, parsing) — much more powerful than grep-ing raw logs, and doesn't require pre-defining a metric filter for exploratory investigation.
- **Custom metrics (EMF - Embedded Metric Format)**: Go applications can emit structured JSON logs following a specific schema that CloudWatch automatically extracts as metrics without a separate `PutMetricData` API call per metric — reduces API call volume/cost for high-cardinality custom metrics.
- **Composite alarms**: combine multiple alarms with AND/OR logic to reduce alert noise (e.g. only page if both error rate AND latency are elevated, avoiding pages for isolated blips).
- **Retention**: log groups have a configurable retention period (default: never expire, which silently accumulates cost) — a common cost-optimization interview/real-world gotcha.
- **Anomaly detection**: CloudWatch can build a statistical baseline for a metric and alarm on deviations from expected patterns rather than a fixed static threshold.

## Go Integration (AWS SDK for Go v2)

Structured logging that integrates naturally with CloudWatch Logs Insights querying (JSON logs are automatically parseable):

```go
package main

import (
	"log/slog"
	"os"
)

func main() {
	logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
	logger.Info("order processed",
		slog.String("orderId", "12345"),
		slog.Float64("total", 99.95),
		slog.Duration("processingTime", 120*time.Millisecond),
	)
	// CloudWatch Logs (via the ECS/Lambda logging driver) captures stdout automatically;
	// Logs Insights can then query: fields orderId, total | filter total > 50
}
```

Publishing a custom business metric directly:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/cloudwatch"
	"github.com/aws/aws-sdk-go-v2/service/cloudwatch/types"
)

func publishOrderMetric(ctx context.Context, total float64) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := cloudwatch.NewFromConfig(cfg)

	_, err = client.PutMetricData(ctx, &cloudwatch.PutMetricDataInput{
		Namespace: aws.String("MyApp/Orders"),
		MetricData: []types.MetricDatum{{
			MetricName: aws.String("OrderValue"),
			Value:      aws.Float64(total),
			Unit:       types.StandardUnitNone,
		}},
	})
	return err
}
```

Using Embedded Metric Format (EMF) to emit a metric via structured logs instead of a separate API call (lower cost/latency at high volume):

```go
func logEMFMetric(orderID string, total float64) {
	emf := map[string]interface{}{
		"_aws": map[string]interface{}{
			"Timestamp": time.Now().UnixMilli(),
			"CloudWatchMetrics": []map[string]interface{}{{
				"Namespace":  "MyApp/Orders",
				"Dimensions": [][]string{{}},
				"Metrics":    []map[string]string{{"Name": "OrderValue", "Unit": "None"}},
			}},
		},
		"OrderValue": total,
		"orderId":    orderID,
	}
	data, _ := json.Marshal(emf)
	fmt.Println(string(data)) // CloudWatch Logs agent extracts the metric automatically
}
```

## Implementation Patterns

- **Structured (JSON) logging by default**: enables Logs Insights queries and metric filters without post-processing — plain unstructured text logs are much harder to query/aggregate at scale.
- **RED/USE method dashboards**: Rate/Errors/Duration for request-driven services, Utilization/Saturation/Errors for resource-driven ones — a standard framework for what to actually put on a dashboard rather than an unstructured pile of graphs.
- **Composite alarms to reduce alert fatigue**: combine correlated signals (e.g. high latency AND high error rate) rather than paging on every individual metric blip.
- **Log group retention policy discipline**: explicitly set retention periods (e.g. 30-90 days for application logs, longer for compliance-mandated logs) instead of the default "never expire," which silently accumulates storage cost indefinitely.
- **EMF for high-cardinality custom metrics**: emit metrics via structured log lines instead of `PutMetricData` calls when publishing many metrics per request, reducing API costs/throttling risk.

## Pros & Cons

**Pros**
- Zero-setup collection from virtually every AWS service, plus straightforward custom metrics/logs from application code.
- Logs Insights gives powerful ad hoc query capability without standing up a separate log aggregation stack (ELK, Splunk).
- Deep native integration with Auto Scaling, Lambda, alarms, and EventBridge for automated reactions to observed conditions.

**Cons**
- Less feature-rich than dedicated observability platforms (Datadog, Honeycomb, Grafana/Prometheus stack) for advanced correlation, high-cardinality metrics, or sophisticated APM — many organizations pair CloudWatch with a third-party tool for deeper analysis.
- Cost can scale significantly with log volume and custom metric cardinality if not managed deliberately (unset retention policies, overly granular metric dimensions).
- Logs Insights query language, while powerful, has its own learning curve distinct from SQL or other more familiar query languages.
- Cross-account/cross-region observability requires deliberate setup (CloudWatch cross-account observability, or centralized logging architectures) — not automatic in multi-account organizations.

## How It Wires With Other Services

```mermaid
flowchart LR
    App["Go App - ECS/Lambda/EC2"] --> CWLogs[CloudWatch Logs]
    App --> CWMetrics[CloudWatch Metrics]
    CWLogs -- metric filter --> CWMetrics
    CWMetrics --> Alarm[CloudWatch Alarm]
    Alarm --> SNS
    Alarm --> ASG[Auto Scaling Group]
    Alarm --> EventBridge
    CWLogs --> LogsInsights[Logs Insights queries]
```

- Every compute service (ECS, Lambda, EC2, EKS via Container Insights) ships logs/metrics to CloudWatch with minimal configuration — the default observability backbone across the entire compute category.
- Alarms are the trigger mechanism for Auto Scaling actions, SNS-based alerting, and EventBridge-driven automated remediation.
- Metric filters bridge unstructured/structured logs into queryable metrics without changing application code to publish them separately.

## Interview Q&A

**Q: Why should application logs be structured (JSON) rather than plain text, especially in a CloudWatch-based observability setup?**
A: Structured logs let CloudWatch Logs Insights parse fields directly for filtering/aggregation (e.g. `filter statusCode >= 500 | stats count() by service`) without brittle regex parsing, and let you define metric filters on specific field values reliably. Plain text logs require regex-based parsing for every query, which is fragile and slower, and makes correlating fields across log lines much harder at scale.

**Q: How would you avoid alert fatigue from CloudWatch Alarms in a service with many interdependent metrics?**
A: Use composite alarms that combine multiple underlying alarms with AND/OR logic, so you only page on-call when a genuinely actionable combination of conditions occurs (e.g. elevated error rate AND elevated latency, rather than paging separately for each), and tune individual alarm thresholds/evaluation periods to avoid firing on transient blips (e.g. requiring N consecutive breaching periods rather than a single data point).

**Q: What's a common CloudWatch cost mistake, and how would you catch it in a code/infrastructure review?**
A: Leaving log group retention set to "never expire" (the default) — logs accumulate indefinitely and silently grow storage costs over time. In review, check that log groups have an explicit, deliberate retention period set (matching actual compliance/debugging needs, e.g. 30-90 days for typical application logs), and check for high-cardinality custom metric dimensions (e.g. including a per-request unique ID as a dimension) which can cause runaway custom metric costs.

**Q: How would you emit a custom business metric (e.g. "orders processed per minute") from a high-throughput Go service without adding significant latency or API cost?**
A: Use Embedded Metric Format (EMF) — emit the metric as part of a structured JSON log line (following the EMF schema) instead of making a separate `PutMetricData` API call per event. CloudWatch's log ingestion pipeline automatically extracts EMF-formatted metrics from the logs, avoiding both the extra network call per metric and PutMetricData's API rate limits.

**Q: What's the difference between a CloudWatch Logs metric filter and CloudWatch Logs Insights, and when would you use each?**
A: A metric filter continuously extracts a numeric metric from incoming log lines matching a pattern (e.g. counting ERROR-level log lines) and turns it into a first-class CloudWatch metric you can alarm on and graph over time — set up once, running ongoing. Logs Insights is for ad hoc, on-demand querying of historical log data (e.g. investigating a specific incident by filtering/aggregating logs from a specific time window) — you don't need to pre-define anything, but the results aren't a continuously updating metric you can alarm on. Use metric filters for known, ongoing monitoring needs; use Logs Insights for exploratory incident investigation.
