# MCPTT 私呼的 Resource-Priority：何时填紧急值或普通值

TS 24.379 V19.4.0 §6.2.8.3.3；限调用本条辅助过程的 MCPTT 客户端。

## 填紧急取值

紧急私呼状态为 MEPC 2 或 MEPC 3，且本次紧急私呼请求获 §6.2.8.3.1.1 授权；或者本次呼叫的紧急私呼优先级状态为 MEPP 2。

客户端须在 SIP 请求中加入 Resource-Priority 头字段，填入 §6.2.8.1.15 为紧急 MCPTT 私呼指定的取值。

## 填普通取值

本次取消紧急私呼的请求获 §6.2.8.3.1.2 授权；或者本次呼叫的紧急私呼优先级状态为 MEPP 1 或 MEPP 3。

客户端须在 SIP 请求中加入 Resource-Priority 头字段，填入 §6.2.8.1.15 为普通 MCPTT 私呼指定的取值。

本条有两个分别陈述的 if，不规定二者同时成立时的执行顺序、覆盖关系或兜底。具体取值见 §6.2.8.1.15；本页不推断固定数字、服务器受理或实际优先级。

[普通、紧急和 imminent peril 的配置取值](resource-priority-config-values.md)。

依据：[§6.2.8.3.3，印刷页 90](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=91)。

[已有私呼升级](private-upgrade.md) · [取消紧急私呼状态](private-downgrade.md) · [预建立私呼的紧急发起](../calls/preestablished-private-emergency-origination.md)
