# 预建立私呼 REFER：紧急请求与本次呼叫的 MEPP 状态

TS 24.379 V19.4.0 §11.1.1.2.2.1 步骤 10–11。限在网、带话权的预建立 MCPTT 私呼，由发起客户端执行。

## 想发起紧急私呼，或发起私呼时已处于紧急状态

适用条件：用户请求发起 MCPTT 紧急私呼，或用户正发起 MCPTT 私呼且 MCPTT 紧急状态已设置。

按 §6.2.8.3.1.1 判定该紧急私呼请求是否获授权。获授权时，客户端须遵循 §6.2.8.3.2。未获授权时，客户端宜向用户告知其无权发起 MCPTT 紧急私呼。

依据：步骤 10(a)–(b)，[印刷页 432](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=433)。

## 本次呼叫的 MEPP 2 状态另有入口

适用条件：本次呼叫的 MCPTT 紧急私呼优先级状态为 MEPP 2: in-progress。

客户端须遵循 §6.2.8.3.3。步骤 11 检查的是本次呼叫的优先级状态，与步骤 10 所查的 MCPTT 紧急状态不是同一条件；未把步骤 10 的授权结果写成步骤 11 的附加条件。

依据：步骤 11，[印刷页 432](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=433)。

## 边界

步骤 10(b) 写的是宜告知，未单独规定收到拒绝响应或终止全部发起流程。两步只确定客户端调用哪个过程；不据此证明服务端准入、优先级映射或实际接通。

[普通预建立私呼](preestablished-private-origination.md)和[按需私呼发起](on-demand-private-client-origination-gates.md)各有入口，不替用这里的触发条件。

[来源与版本](../../sources.json) · [结构化记录](preestablished-private-emergency-origination.json)
