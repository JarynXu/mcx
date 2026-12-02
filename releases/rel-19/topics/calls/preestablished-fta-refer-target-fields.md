# 预建立 FTA 的 REFER：目标条目、别名与优先级

TS 24.379 V19.4.0 §11.1.1.2.2.1 步骤 9。限在网、带话权的预建立会话，发起 MCPTT 客户端构造 first-to-answer（FTA）的 SIP REFER。

## 逐项写直接 ID，或只写一个被叫别名

适用条件：客户端填充本次 FTA 的 resource-lists 正文。

直接呼叫用户时，每个目标 MCPTT ID 写一个 entry；呼叫功能别名时，只写一个 entry。两种写法都把目标放入 entry 的 uri，并在其 SIP URI 头部加名为 body 的字段。body 中的 MCPTT 信息须将 session-type 设为 first-to-answer；注 4 要求转义以下 URI 头参数中的非 ASCII 字符。

依据：§11.1.1.2.2.1 步骤 9 开头、9(b)(i) 与注 4。

## 被叫别名、主叫别名和优先级各有触发条件

适用条件：客户端填充第 9(b)(ii) 的 anyExt。

用功能别名作为被叫目标时，须将 call-to-functional-alias-ind 设为 true；本子步未规定直接 ID 目标须填 false。主叫客户端需要把已激活别名随本次 REFER 发出时，才须写 functional-alias-URI。用户请求应用优先级时，须把用户给的值写入 user-requested-priority。三项互不替代。

依据：§11.1.1.2.2.1 步骤 9(b)(ii)(A)–(C) 与注 4A。

## 已协商 SDP 没有媒体话权控制节时才由步骤 9(a) 加 SDP

适用条件：预建立会话的 SDP 缺少媒体话权控制实体的媒体级节。

URI 的 body 须携带预建立会话的 SDP。如果需要隐式话权控制，且原会话不是以隐式话权请求建立，所携 SDP 须含隐式话权请求。步骤 9(a) 没有步骤 8(c)(i) 的端到端安全这一独立加 SDP 条件。

依据：§11.1.1.2.2.1 步骤 9(a)；8(c)(i) 仅作对照。

## 边界

这里只描述客户端填充规则；不把单别名写法当成 O-PF 放行或接通的保证。步骤 9 的信息体媒体类型原文不带 +xml；不据此推断接收端行为。

服务端单 entry 分类检查见[预建立私呼与 FTA 发起](preestablished-private-origination.md)；普通私呼字段见[步骤 8 的主叫和被叫别名](preestablished-private-functional-alias.md)。

[原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=433) · [来源与版本](../../sources.json) · [结构化记录](preestablished-fta-refer-target-fields.json)
