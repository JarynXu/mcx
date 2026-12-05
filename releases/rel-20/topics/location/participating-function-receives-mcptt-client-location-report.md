# PF 收到终端位置报告：先查上报权限，再按区域事件处理

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.2.4.1：参与 MCPTT 功能（PF）收到来自 MCPTT 客户端的位置报告。本条处理终端上报，不是另一台服务器转发报告。

## 识别与授权：两项都匹配，才按收到的 MCPTT ID 核查

PF 收到 SIP 请求。其 Content-Type 是 application/vnd.3gpp.mcptt-location-info+xml，且同类型 MIME 正文的根元素 `<location-info>` 中含有 `<Report>`。

PF 须依据收到的 MCPTT ID 核查该用户是否获准发送位置报告。仅凭 MIME 类型不能把请求认作报告，还得看正文中的元素。条文写的是 SIP 请求，不限于 SIP MESSAGE。（§13.2.4.1；接收条件 1)、2)；then 分支的上报授权）

## 报告带触发事件标识，不保证带坐标

PF 处理来自终端的报告；使用位置信息的前提是该 MCPTT 用户获准上报。

条末注说明：终端报告的 `<Report>` 含触发事件标识（event triggering identity），也可以含位置信息。这里没有说每份报告都带经纬度。用户获准上报时，PF 须按需使用位置信息。（§13.2.4.1；获授权后的步骤 1)；条末 NOTE：事件标识与可含的位置信息）

## 同是进入或离开区域，区域类型决定后续条款

MCPTT 用户获准上报；客户端已经进入或离开相应区域。

进入或离开紧急告警区域（emergency alert area）时，PF 须执行 §6.3.2.4.1；进入或离开组地理区域（group geographic area）时，PF 须执行 §6.3.2.4.2。两项各有自己的条件，不是每收到一份位置报告就依次执行两项流程。（§13.2.4.1；获授权后的步骤 2)：紧急告警区域；步骤 3)：组地理区域）

## 适用边界

这里核查的是该 MCPTT 用户能否发送位置报告，不是他人能否查询其位置。本条没有指定从哪个头字段或正文元素取得用于这项核查的 MCPTT ID。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [按需上报的上一端：目标终端收到位置请求后做什么](mcptt-target-client-receives-location-information-request.md)
- [同版角色说明：按配置上报、显式请求以及 PF 使用位置的场景](mcptt-location-configuration-at-service-authorization-and-reporting-roles.md)
- [查终端怎样构造这份报告](send-mcptt-location-report-on-another-request-or-standalone.md)
