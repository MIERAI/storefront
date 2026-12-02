<!-- remedy:begin (generated from incidents; edits inside are replaced on the next update) -->
# Runbook 草稿：storefront/api：observability_gap（SLOMetricAbsent）

> 由 remedy-platform 从 6 个同类事件（类别 `observability_gap`，workload `storefront/api`）生成，事件期间 2026-11-25 – 2026-11-25。**草稿：人审之前不是操作手册。** 标记之间的内容下次更新时会被重新生成，人写的内容放在标记之外。

## 概要

6 个事件，workload `storefront/api`，namespace：storefront-dev, storefront-prod, storefront-staging。告警：SLOMetricAbsent。诊断的类别是 `observability_gap`。平台的确定性检查：目标没有流量（`idle_target`） ×6。定义一侧应做的修改（平台的提案，本页不说明是否已经做了）：在 `storefront/app.yaml` 里退役 SLO：api-availability, api-latency。
<!-- remedy:prose -->

针对 storefront-dev、storefront-prod 和 storefront-staging 命名空间下 workload storefront/api 的 SLOMetricAbsent 告警，平台确定性检查确认了六个目标处于无流量状态。为此提出在 storefront/app.yaml 中退役 api-availability 和 api-latency 两个 SLO 以解决可观测性缺口问题。

（上面一段由模型 qwen3.6:35b 根据本页的事实改写，事实以下面各节为准。）
<!-- remedy:prose-end -->

## 症状

- 告警：SLOMetricAbsent ×6
- 症状类型：sli-absent ×6
- 出现的 namespace：storefront-dev ×2，storefront-prod ×2，storefront-staging ×2
- 共同的标签：`app=api, route=GET /products, severity=ticket`
- 各次不同的标签：`env=dev | prod | staging`; `slo=storefront-api-availability | storefront-api-latency`

## 先查这些（证据查询）

平台对 SLI 缺失的确定性检查（`<namespace>` 换成告警的 namespace，按告警开始的时刻执行；顺序就是判断顺序）：

1. sli_series：`count(http_request_duration_seconds_count{namespace="<namespace>",app="api",route="GET /products"})`
2. target_up：`up{namespace="<namespace>",app="api"}`
3. target_samples：`sum(scrape_samples_scraped{namespace="<namespace>",app="api"})`
4. metric_of_target：`count(http_request_duration_seconds_count{namespace="<namespace>",app="api"})`
5. callers_to_target：`sum(increase(upstream_requests_total{namespace="<namespace>",upstream="api"}[30m]))`
6. caller_metric_exists：`count by (upstream) (upstream_requests_total{namespace="<namespace>"})`
7. caller_metric_exists：`count(upstream_requests_total{namespace="<namespace>"})`
8. sli_series：`count(http_requests_total{namespace="<namespace>",app="api",route="GET /products"})`
9. metric_of_target：`count(http_requests_total{namespace="<namespace>",app="api"})`

诊断里复核成立的查询（出现次数）：

- `absent(http_request_duration_seconds_count{app="api",namespace="<namespace>",route="GET /products"})`（1 次，期望 == 1）
- `absent(http_request_duration_seconds_count{app="api",namespace="<namespace>",route="GET /products"}) == 1`（1 次，期望 == 1）
- `absent(http_requests_total{app="api",namespace="<namespace>",route="GET /products"}) == 1`（1 次，期望 == 1）
- `count by (__name__) ({namespace="<namespace>",__name__=~"http_request_duration_seconds_count"})`（1 次，期望 contains http_request_duration_seconds_count）
- `count by (__name__) ({namespace="<namespace>",__name__=~"http_requests_total.*"})`（1 次，期望 contains http_requests_total）
- `count by (app) (up{namespace="<namespace>"} == 1)`（1 次，期望 >= 2）
- `count by (route) (http_requests_total{namespace="<namespace>"})`（1 次，期望 contains unmatched）
- `group by (app) (http_request_duration_seconds_count{namespace="<namespace>"})`（1 次，期望 !contains app=api）
- `group by (app) ({namespace="<namespace>",__name__=~"http_requests_total.*"})`（1 次，期望 contains web）
- `group by (route) (http_requests_total{namespace="<namespace>"})`（1 次，期望 contains GET /{$}）
- `kube_pod_container_status_last_terminated_reason{namespace="<namespace>",container="api"} == 1`（1 次，期望 contains Error）
- `max(scrape_samples_scraped{namespace="<namespace>",app="api"})`（1 次，期望 == 0）
- …另外 5 条

## 诊断步骤

SLI 缺失（absent）先分清是哪一边的问题——告警 / SLO 的定义，还是应用的导出：

1. SLI 的选择器现在有没有序列：有 → 告警已经恢复，没有缺口。
2. 目标有没有被抓取（`up`）：没有 up 序列或全是 0 → ServiceMonitor / 端口 / pod 的问题（应用 / 部署一侧）。
3. 目标导出这个指标但标签值对不上：选择器里的某个标签在回看窗口之前有这个值、现在没有，且正好出现了一个新值 → 标签改名（例：路由改了），改 SLO 的 matchers（定义一侧）；新值不止一个或没有新值 → 人看。
4. 目标完全没有这个指标：看**调用方的出站指标**（例：`upstream_requests_total{upstream="<目标>"}`）。
   - 调用方在、调用目标的次数为 0 → 没有流量：SLO 看的是没人走的路径（例如服务已经从请求路径上退出），退役 SLO 或只保留在有流量的环境（定义一侧）。按请求计数的指标在第一次请求之后才出现，重启之后到下一次请求之前又会消失。
   - 调用次数 > 0 → 请求到了、计数没出来：埋点 / registry 的问题（应用一侧）。
   - 看不到调用方的指标 → 分不开，人看。

注意：不要把**调用方自己的**序列（例如 web 的 `route="GET /{$}"`、`app="web"`）当成目标的标签改了——去掉 `app` 之后查到的是别的服务。

这些事件的检查结果：目标没有流量（`idle_target`） ×6。

诊断（AI）当时的说法，仅供对照——它们的证据复核成立，但不等于结论正确；和上面的确定性检查不一致时以检查为准：

- The alert is caused by an observability_gap where the metric label 'app' has changed from 'api' to 'web', so the alert selector no longer matches the existing series.（1 次）
- The api pods are running but not exporting the expected metric labels (route=GET /products) because they have crashed and restarted recently, losing the in-memory label series that only appear after the first request.（1 次）
- The api pods are up and scraped, but each scrape returns 0 samples. The api exports no metrics, including http_request_duration_seconds for GET /products. This is an instrumentation or scrape problem, not a lack of traff…（1 次）
- The api pods are up, but their /metrics endpoint now exports zero samples. http_requests_total for GET /products existed within the last 2h and has since disappeared, while the web caller still sends upstream requests. T…（1 次）
- The metric `http_request_duration_seconds_count` is absent for the `api` app because the Prometheus scrape target configuration or the metric's label set has changed (specifically the `app` label is missing or incorrect)…（1 次）
- The metric label 'route' value for the /products endpoint has changed from 'GET /products' to 'GET /{$}' (or similar wildcard), causing the specific alert selector to fail while traffic continues.（1 次）

诊断（AI）当时排除的方向（同样仅供对照）：

- Resource or memory changes: the pods are up and not restarting
- Rolling back or scaling out: there was no image change and the pods are not saturated
- bad_deployment: No image change or pod restarts observed in the recent change window.
- no_traffic: The target is running and exporting metrics (app="web"), so traffic exists but labels don't match the alert selector.
- no_traffic: The target is up and other metrics exist; the absence is specific to the route label which is transient.
- no_traffic: The target likely receives traffic (other metrics exist), but the specific metric for the SLO is missing its expected labels.

## 修法

- 定义一侧（平台的确定性检查给出的修改）：在 `storefront/app.yaml` 里退役 SLO：api-availability, api-latency

## 确认修好

- `count(ALERTS{alertname="SLOMetricAbsent",alertstate="firing",slo=~"storefront-api-availability|storefront-api-latency"}) or vector(0)` == 0（3d 内持续 1h）

## 这些事件

| 事件 | 开始（UTC） | namespace | 诊断 | 类别 | 结果 |
|---|---|---|---|---|---|
| inc-20261125-ff6a9b | 2026-11-25 01:11 | storefront-staging | AI claude-sonnet-5-5 | observability_gap（0.60）；检查：idle_target | report-only |
| inc-20261125-87a8ae | 2026-11-25 01:13 | storefront-staging | AI claude-sonnet-5-5 | observability_gap（0.70）；检查：idle_target | report-only |
| inc-20261125-aa0cd2 | 2026-11-25 02:11 | storefront-prod | AI qwen3.6:35b | observability_gap（0.90）；检查：idle_target | report-only |
| inc-20261125-5dbba6 | 2026-11-25 02:11 | storefront-prod | AI qwen3.6:35b | observability_gap（0.90）；检查：idle_target | report-only |
| inc-20261125-da7397 | 2026-11-25 02:11 | storefront-dev | AI qwen3.6:35b | observability_gap（0.90）；检查：idle_target | report-only |
| inc-20261125-be3830 | 2026-11-25 02:13 | storefront-dev | AI qwen3.6:35b | observability_gap（0.95）；检查：idle_target | report-only |

每个事件的报告（`<事件>.md`）和完整记录（`.incident.json` / `.ai.json` / `.obsgap.json`）在使用方的报告目录 / 数据仓库里，按事件 id 查找；这里不放链接（可能不公开）。
<!-- remedy:end -->
