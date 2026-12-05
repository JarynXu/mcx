# 位置报告怎么对上原请求？哪些字段说明是谁上报、为何上报？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§F.3.3，限 `<Request>`、`<Report>` 的字段语义及报告的三个直接子元素。下文的 RequestId、ReportId 是本条语义段落的拼写。

## RequestId 对应 ReportId：先认是哪一次请求

客户端用 `<Request>` 索取位置，收到与该请求对应的报告。

请求用 RequestId 标识；对应报告在 ReportId 属性中带回同一个值，供请求方关联。这个值关联请求与报告，不是上报客户端的身份。（§F.3.3；`<Request>` 段末句和 `<Report>` 段起句：RequestId 与 ReportId 的关系）

## 刷新决定是否要求立即更新，过滤器限制哪些目标可以报告

请求方希望查询的位置信息立即更新，或只希望收到符合筛选条件的目标位置。

`<Request>` 可带布尔属性 refresh 表示要求立即更新位置；也可在 anyExt 中携带位置过滤器。存在过滤器时，只有通过筛选的被请求客户端，其位置才报告给发起客户端。原文在介绍过滤器时写 locationFilter，随后说明作用时写 LocationFilter。（§F.3.3；`<Request>` 段：refresh 属性、anyExt 和过滤器）

## ReportType 描述是否处于紧急情况；TriggerId 对应已触发的规则

需要区分客户端发报告时的状态和这份报告列出的触发条件。

ReportType 的两个值是 Emergency 和 NonEmergency，说明客户端是否在紧急情况下发送报告。报告还可带零个、一个或多个 TriggerId 子元素；每个值来自已经触发的规则的 TriggerId 属性。报告类型不是触发规则标识。（§F.3.3；`<Report>` 段的 ReportType 说明；子项 1) TriggerId）

## mcptt-reporting-uri 区分上报客户端，CurrentLocation 承载位置

解读 `<Report>`，特别是同一个请求触发多个不同目标的多份位置响应时。

mcptt-reporting-uri 标识上报的 MCPTT 客户端，一般可选；同一请求触发针对不同客户端的多份位置响应时，该元素必需。CurrentLocation 是承载位置信息的必需子元素。必需的是这个容器，不等于这里指定某一种坐标值必填。（§F.3.3；`<Report>` 子项 2) mcptt-reporting-uri 和 3) CurrentLocation 的起句）

## 适用边界

这是字段含义，不是完整 XSD 声明。尤其不能把语义段落中的大小写直接当作序列化规则，也不能从这里推定报告会在多少秒内返回。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查客户端怎样指定查询目标并构造请求](mcptt-client-request-position-by-user-list-or-activated-alias.md)
- [查第 13 章报告发送步骤中的关联字段和触发标识写法](send-mcptt-location-report-on-another-request-or-standalone.md)
- [查同版 XSD 的请求和报告声明](read-mcptt-location-xml-root-and-core-types.md)
- [查 CurrentLocation 可携带哪些位置字段](read-current-location-fields-in-mcptt-location-report.md)
