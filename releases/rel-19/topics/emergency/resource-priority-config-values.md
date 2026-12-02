# MCPTT 的 Resource-Priority 从哪项业务配置取值？

TS 24.379 V19.4.0 §6.2.8.1.15；限 MCPTT 客户端执行该取值过程。

## 紧急呼叫

适用条件：判定 MCPTT 紧急组呼、紧急私呼或紧急临时组呼的取值。

客户端须从 MCPTT 业务配置文档的 OnNetwork/emergency-resource-priority 取 resource-priority-namespace 和 resource-priority-priority，作为该 SIP 头字段的命名空间和优先级值。

依据：§6.2.8.1.15 紧急呼叫段第 1、2 项。

## 迫在眉睫危险呼叫

适用条件：判定 MCPTT imminent peril 组呼或临时组呼的取值。

客户端须从 MCPTT 业务配置文档的 OnNetwork/imminent-peril-resource-priority 取 resource-priority-namespace 和 resource-priority-priority，作为该 SIP 头字段的命名空间和优先级值。

依据：§6.2.8.1.15 迫在眉睫危险呼叫段第 1、2 项。

## 普通呼叫

适用条件：判定普通 MCPTT 组呼、私呼或临时组呼的取值。

客户端须从 MCPTT 业务配置文档的 OnNetwork/normal-resource-priority 取 resource-priority-namespace 和 resource-priority-priority，作为该 SIP 头字段的命名空间和优先级值。

依据：§6.2.8.1.15 普通呼叫段第 1、2 项。

## 普通值用于把优先级调回普通

适用条件：由紧急组呼、紧急私呼或 imminent peril 组呼的已调整优先级返回普通优先级。

本条注说明需要普通 Resource-Priority 值；预期 EPS 给出的普通优先级与发起呼叫时不带该头字段所获得的普通优先级相同。这是预期，不是保证。

依据：§6.2.8.1.15 末尾 NOTE。

本条只规定取值来源，不规定固定值、配置缺失时的兜底或 EPS 实际授予结果。imminent peril 取值段未列私呼。

[原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=83) · [结构化记录](resource-priority-config-values.json)
