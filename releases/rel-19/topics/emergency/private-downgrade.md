# 紧急私呼取消：降级、告警与失败恢复

TS24.379 V19.4.0的紧急私呼取消链，适用于所列按需/预建立过程；取消紧急优先级是降为普通私呼，不是挂断。

## 先检查客户端取消许可

适用条件：用户请求取消紧急私呼状态。

allow-cancel-private-emergency-call=true才授权；否则停止。成功进入取消流程使用re-INVITE，不用BYE替代。

依据：§6.2.8.3.1.2；11.1.1.2.1.4。

## 拒绝授权：应提示，必须停止

适用条件：MCPTT 用户请求取消进行中的私呼紧急状态，§6.2.8.3.1.2 判定用户未获授权。

客户端应（SHOULD）向用户提示没有取消权限，且须跳过本条余下步骤。

依据：§11.1.1.2.1.4 步骤 1(a)–(b)，[印刷页 426](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=427)。

## 重邀的优先级、SDP 和发送

适用条件：客户端继续执行进行中紧急私呼的取消流程。

须带 Resource-Priority 并按 §6.2.8.3.3 处理；SDP offer 须使用当前已建立的媒体参数；须按所引 TS 24.229 发送 SIP re-INVITE。

依据：§11.1.1.2.1.4 步骤 4、5、7，[印刷页 426](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=427)、[印刷页 427](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=428)。

## 隐式话权与位置 Report

适用条件：继续取消流程且需要隐式话权请求。

须按 §6.4 指示隐式话权请求。若由主叫用户 MCPTT ID 标识的用户配置档中，ruleset 的 allow-location-info-when-talking 为 true，还须加入 application/vnd.3gpp.mcptt-location-info+xml 消息体，在 location-info 根元素中放入 Report。

依据：§11.1.1.2.1.4 步骤 6、6(a)，[印刷页 427](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=428)。

## 呼叫优先级与告警分别处理

适用条件：客户端获准取消紧急私呼。

请求emergency-ind=false并进入MEPP cancel-pending。一起取消告警还须另获授权；取消他人发起的告警携带originated-by，不能清空所有参与者告警。

依据：§6.2.8.3.6、6.2.8.3.8。

## 接收端怎样处理降级 re-INVITE

接收客户端在按需或预建立的已有私呼中收到 SIP re-INVITE；application/vnd.3gpp.mcptt-info+xml 内 mcpttinfo/mcptt-Params/emergency-ind 为 false。

客户端应（SHOULD）提示降为普通优先级私呼，显示消息体 mcptt-calling-user-id 所载 re-INVITE 发送者的 MCPTT ID。alert-ind 为 false 时，另应提示紧急告警已取消。

若消息体还含 originated-by，客户端应显示 originated-by 所载告警发起者 MCPTT ID；该 ID 等于本端接收用户的 MCPTT ID 时，须将紧急告警状态设为 MPEA 1: no-alert。这项状态条件没有再要求 alert-ind 为 false。

客户端须将本私呼 MEPP 设为 MEPP 1: no-emergency。该呼叫 MEPC 原为 MEPC 3: emergency-call-granted 时，还须设为 MEPC 1: emergency-pc-capable；这里保留原文的两个状态标签。MEPP 与 MEPC 不是紧急告警状态 MPEA。

依据：[§11.1.1.2.1.3 步骤 2，印刷页 425](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=426)。

## 成功响应也要检查告警结果

适用条件：收到取消re-INVITE的2xx。

依该分支复位MEPP、MEPC。只有自身MPEA原为cancel-pending、请求没有originated-by、响应没有Warning149时，才据此将自身告警置为no-alert。不能从2xx推断同时请求的告警也已取消。

依据：§11.1.1.2.1.4。

## 拒绝时保留紧急状态

适用条件：取消re-INVITE收到4xx、5xx或6xx。

响应没有mcptt-info MIME body时，MEPP回in-progress，MPEA恢复进入取消过程前的值；有该消息体时，仅已核明确分支为：emergency-ind=true使MEPP回in-progress；alert-ind=true且原请求无originated-by使MPEA回alert-initiated。有消息体但缺相应元素，不能套无消息体规则或自行补false分支。

依据：§11.1.1.2.1.4。

## 服务器授权仍有未决项

适用条件：实现服务器侧紧急私呼取消授权。

正文使用allow-cancel-private-emergency-call，但紧随编辑注仍将使用该配置还是本地策略标为FFS。不能把本版该处写成无争议、完结的服务器授权算法。

依据：§6.3.3.1.13.4。

收到取消 re-INVITE 后由控制 MCPTT 功能执行的流程，见[控制功能怎样处理 re-INVITE](private-emergency-cancellation-controlling-function.md)。

## 证据边界

- 未完整核验Annex G、24.229、24.380、24.484及相关RFC，不提供完整状态机或重试算法。
- §6.2.8.3.6出现MEPPC 3拼写，§11.1.1.2.1.4 注 1 把预建立会话写成与 group call 关联，保留原文，不用该注推断组呼、锚定或部署，保留原文疑义。
- 本页不证明私呼支持imminent-peril；已核该状态的其他条款属于组呼。

## 按需继续

- [../calls/release-signalling](../calls/release-signalling.md)
- [../calls/control-routing-results](../calls/control-routing-results.md)
- [alert-state](alert-state.md)

[ETSI官方TS24.379 V19.4.0](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf)，印刷页89、91、92、93、138、139、425、426、427、461、462；仅本版本。

- [private-upgrade](private-upgrade.md)
