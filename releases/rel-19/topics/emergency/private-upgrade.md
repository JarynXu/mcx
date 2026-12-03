# 已有私呼升级紧急：呼叫与告警的不同结果

TS24.379 V19.4.0 Stage3在网、带话权控制的已有私呼；升级程序覆盖按需及预建立会话，不扩展为离网或私呼imminent-peril。

## 升级与告警分别授权

适用条件：用户请求升级已有私呼；客户端MEPC=1。

使用re-INVITE并保持当前SDP媒体参数。紧急私呼须allow-emergency-private-call=true，同时目标规则满足二选一：EmergencyCall/MCPTTPrivateRecipient为LocallyDetermined；或为UsePreConfigured且名单包含目标MCPTT ID。获准后emergency-ind=true、MEPC=2，MEPP不为2时设4，尚未设置的整体emergency state亦设置。同步告警另须allow-activate-emergency-alert=true，且OnNetwork/PrivateEmergencyAlert满足对应本地或预配置目标条件，获准后alert-ind=true、MPEA=2并附规定位置；未请求告警置false。请求但未获准告警不是该条明确的false分支。

依据：§6.2.8.3.1.1、6.2.8.3.1.3、6.2.8.3.2；11.1.1.2.1.5。

## 重邀必带的信息和发送要求

适用条件：MCPTT 用户请求将进行中的在网私呼升级为紧急私呼，客户端执行本条升级流程。

客户端须按所引 TS 24.229 生成并发送 SIP re-INVITE；按 §6.2.8.3.2 填入 application/vnd.3gpp.mcptt-info+xml，须携带 Resource-Priority 并按 §6.2.8.3.3 处理；SDP offer 使用当前已建立的媒体参数。

依据：§11.1.1.2.1.5 开头、步骤 1–3、5，[印刷页 427](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=428)、[印刷页 428](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=429)。

## 预建立会话：预期保留哪两段媒体配置

适用条件：升级重邀在与该私呼关联的预建立会话内发送。

该注预期所提供的 MCPTT 语音媒体流和话权控制实体的媒体级段落与既有预建立会话协商结果一致。该注未要求整份 SDP 逐字相同。

依据：§11.1.1.2.1.5 注，[印刷页 428](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=429)。

## 隐式话权与位置 Report：已有位置时不再补

适用条件：升级重邀需要隐式话权请求。

须按 §6.4 指示隐式话权请求。只有主叫用户 MCPTT ID 对应的用户配置档中，ruleset 的 allow-location-info-when-talking 为 true，且重邀还未包含位置，步骤 4 才要求加入 application/vnd.3gpp.mcptt-location-info+xml，在 location-info 根元素下放入 Report。不据此推断服务器识别或授予话权。

依据：§11.1.1.2.1.5 步骤 4(a)–(b)，[印刷页 428](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=429)。

## 媒体、组合和授权检查

适用条件：控制功能收到emergency-ind=true的升级re-INVITE。

SDP须至少有一条参数及至少一个codec/media format可接受的媒体流，否则488。组合要求不含imminentperil-ind且含alert-ind，不合法则403+Warning150。紧急私呼未授权则403并携emergency-ind=false、alert-ind=false，停止；字段组合合法不是业务授权。

依据：§11.1.1.4.3 步骤1–3；6.3.3.1.17；6.3.3.1.14。

## 紧急优先级头：两项都不满足才拒绝

适用条件：控制功能收到 emergency-ind=true 的升级重邀，前置检查未终止处理；请求带 Resource-Priority 且值为紧急呼叫值。

两项条件都不成立时，控制功能须返回 SIP 403 并停止：请求含获准的 MCPTT 紧急呼叫，或发起人已与该目标处于进行中的紧急私呼状态。第一项按本条原文引用步骤 2；这两项只判断此优先级门槛，不能用来跳过步骤 1–3。

依据：§11.1.1.4.3 步骤 4，[印刷页 458](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=459)。

## 先记当前用户对的状态，再按目标列表转发

适用条件：控制功能收到 emergency-ind=true 的升级重邀，前置检查未终止处理；发起人尚未与该目标处于进行中的紧急私呼状态。

控制功能须缓存该发起人与该目标已进入进行中的紧急私呼状态。同一分支内，只有 alert-ind=true 且告警经 §6.3.3.1.13.1 授权，才须缓存发起人已向该目标发送紧急告警。缓存先于发送重邀，不证明下游接受；本条未规定失败后怎样回滚缓存。

依据：§11.1.1.4.3 步骤 5(a)–(b)，[印刷页 458](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=459)、[印刷页 459](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=460)。

## 下游重邀的目标来自 resource-lists

适用条件：控制功能收到 emergency-ind=true 的升级重邀，且前置检查未终止处理。

控制功能须按 §11.1.1.4.5 向入站重邀的 application/resource-lists+xml 所列 MCPTT 用户发送 SIP re-INVITE。步骤 6 不继承步骤 5 的“尚未进入紧急状态”条件。

依据：§11.1.1.4.3 步骤 6，[印刷页 459](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=460)。

## 控制功能怎样构造出站升级重邀

控制功能因 §11.1.1.4.3 的动作进入 §11.1.1.4.5，处理出站紧急私呼升级。 [印刷页 461](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=462)。

### 生成重邀：来件有正文才复制

控制功能须按 §6.3.3.1.9 生成 SIP re-INVITE。收到的重邀含 application/vnd.3gpp.mcptt-info+xml 时，须把该正文复制到出站重邀。（§11.1.1.4.5 导语、第 1、2 步）

### 获准升级：出站 emergency-ind=true

条件：收到的重邀含按 §6.3.3.1.13.2 判定获准的紧急私呼请求。

控制功能须把出站 MCPTT 信息正文中的 emergency-ind 置为 true。（§11.1.1.4.5 第 3 步及 3(a)）

### 告警请求获准：执行告警程序

条件：收到的重邀含按 §6.3.3.1.13.2 判定获准的紧急私呼请求；来件告警指示为 true，且按 §6.3.3.1.13.1 判定告警获准。

控制功能执行 §6.3.3.1.12。紧急私呼和告警须分别满足各自的授权条件。（§11.1.1.4.5 第 3 步及 3(b)）

### 来件未指示告警，或请求告警但未获准

条件：收到的重邀含按 §6.3.3.1.13.2 判定获准的紧急私呼请求；来件未包含告警指示，或告警指示为 true 但按 §6.3.3.1.13.1 判定告警未获准。

控制功能须把出站 alert-ind 置为 false。这里规定的是出站赋值，不能反推前置校验允许缺少 alert-ind。来件已有 false 时，本分支不另规定改写。（§11.1.1.4.5 第 3 步及 3(c)）

### 获准时写紧急私呼优先级；重邀发向核心网

收到的重邀包含获准的紧急私呼请求时，控制功能须按 §6.3.3.1.19 加入取紧急私呼值的 Resource-Priority 头字段；本步骤不提供固定优先级数字。按第 5 步，须按 TS 24.229 将重邀发向核心网。第 4 步原文把授权判定指向“第 2 步”，但第 2 步是正文复制；原文引用保留。（§11.1.1.4.5 第 4、5 步）

### 出站重邀的 200 OK：缓存 Contact

条件：收到该出站 SIP re-INVITE 的 SIP 200 OK。

控制功能须缓存该响应的 Contact 头字段所载的 contact。§11.1.1.4.5 不附加“尚未向发起端发送 SIP 响应”条件；这个条件属于 §11.1.1.4.3 向发起端构造 200 OK 的分支。（§11.1.1.4.5 响应段）

第 3(b)、3(c) 步原文称 SIP INVITE。本条导语规定出站升级重邀，不据此加入一次初始 INVITE 或查找它的步骤。

## 接收端不重新选择应答模式

接收客户端在按需或预建立的已有私呼中收到 SIP re-INVITE；application/vnd.3gpp.mcptt-info+xml 内 mcpttinfo/mcptt-Params/emergency-ind 为 true。

客户端应（SHOULD）提示要升级为紧急私呼，并显示同一消息体的 mcptt-calling-user-id 所载紧急私呼发起者 MCPTT ID。若 alert-ind 为 true，还应显示紧急告警提示及相关信息。客户端须将本私呼的 MEPP 设为 MEPP 2: in-progress；不以显示或 alert-ind 为前提。

后续步骤须接受重邀、按会话类型构造 SDP 应答并向 MCPTT 服务器发送 SIP 200 OK；之后按所引 TS 24.380 与媒体面交互。重邀不改变既有 answer-mode，不是一次新的人工接听。

依据：§11.1.1.2.1.3 步骤1、5–9及注1。

## 成功响应使用既有会话的当前媒体参数

适用条件：控制功能收到下游重邀的 SIP 200 OK，且尚未向发起重邀的 MCPTT 客户端发送 SIP 响应。

控制功能须按 §6.3.3.2.3 生成新的 200 OK，用既有会话当前的媒体参数应答入站重邀的 SDP offer。若入站重邀的 alert-ind=true 且告警经 §6.3.3.1.13.1 判定为未授权，按 §4.4 在该 200 OK 的 Warning 头中加入“149 SIP INFO request pending”。随后按 TS 24.380 与媒体面交互，按 TS 24.229 向发起客户端发送响应。

依据：§11.1.1.4.3 收到 SIP 200 OK 后的步骤 1–5，[印刷页 459](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=460)。

## 客户端分别确认呼叫和告警

适用条件：请求客户端收到本次升级2xx，且MEPC为2或3。

设MEPP=2、MEPC=3。MPEA原为2且响应不含Warning149才设MPEA=3；不能从升级2xx推断告警一起成功。

依据：§11.1.1.4.3 成功响应；6.2.8.3.4；11.1.1.2.1.5。

## 带 Warning 149 的 200 OK 收到 ACK 后

适用条件：控制功能收到对发给发起端的 SIP 200 OK 的 ACK，且该 200 OK 带有 Warning 149 SIP INFO request pending。

控制功能须执行 §6.3.3.1.18。对原请求 alert-ind=true 且告警未获准的分支，须在已有 SIP 对话内向发起客户端发 INFO，填入 emergency-ind=true、alert-ind=false。此结果不是拒绝紧急私呼升级。

依据：§11.1.1.4.3 ACK 段；6.3.3.1.18，[印刷页 459](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=460)。

## 其他无 SDP 的 SIP 响应沿原路转发

适用条件：控制功能收到此升级流程的其他 SIP 响应，且响应不含 SDP。

控制功能须按 TS 24.229 沿信令路径向发起网络转发响应及其携带的 MIME 消息体。本段不规定其他含 SDP 响应的处理，也不把已单列的 200 OK 重构分支改成透传。

依据：§11.1.1.4.3 末段，[印刷页 459](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=460)。

## 客户端解释特定INFO

适用条件：客户端收到本优先级私呼内Info-Package为g.3gpp.mcptt-info且关联mcptt-info+xml消息体至少设置alert-ind、imminentperil-ind、emergency-ind之一的INFO，且MPEA=2。

据alert-ind=false转MPEA=1、true转MPEA=3。不能把任意INFO当作告警确认。

依据：§11.1.1.4.3 ACK分支；6.3.3.1.18；6.2.8.3.7。

## 升级失败保留既有状态

适用条件：本次升级收到4xx/5xx/6xx，且MEPC为2或3。

MEPC退为1，仅MEPP原为4才退为1；原请求alert-ind=true时MPEA退为1。此分支没有清空既有MEPP=2、挂断原呼叫或清除全部紧急状态的步骤，不套用取消紧急失败的恢复规则。

依据：§6.2.8.3.5；11.1.1.2.1.5。

## 证据边界

- §11.1.1.2.1.5末段将INFO会话写成group，而§6.2.8.3.7明确private；§11.1.1.4.3/4.5授权步骤交叉引用有编号异常，保留疑义。
- 取消授权FFS属于§6.3.3.1.13.4，不扩成升级授权FFS，也不能用升级规则消除取消FFS。
- Annex G、TS24.229/24.380/24.484、INFO完整RFC及位置内容未全部核验；不提供完整状态机、超时重试或媒体算法。

## 按需继续

- [取消紧急私呼时控制功能的不同授权与转发条件](private-emergency-cancellation-controlling-function.md)
- [private-downgrade](private-downgrade.md)
- [alert-state](alert-state.md)
- [../calls/control-routing-results](../calls/control-routing-results.md)

[ETSI官方TS24.379 V19.4.0](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf)，印刷页88、89、90、91、92、137、138、141、142、143、425、426、427、428、458、459、461；仅本版本。
