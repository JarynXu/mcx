# 预建立私呼 REFER：主叫别名与被叫别名是两件事

TS 24.379 V19.4.0 §11.1.1.2.2.1 步骤 8。限在网、带话权的预建立普通私呼，由发起客户端构造 SIP REFER。

## 被叫目标是单个 entry 的 uri

适用条件：客户端按步骤 8 构造普通私呼 REFER。

resource-lists/list 下须有一个 entry，uri 写被叫用户的 MCPTT ID 或被叫功能别名。该 entry 的 SIP URI 通过名称为 body 的 URI 头字段携带 MCPTT 信息；其中 mcpttinfo/mcptt-Params/session-type 须为 private。注 2 说明以下 SIP URI 头参数中的非 ASCII 字符要转义；注 2A 指向步骤 8(c)(ii)(C) 的目标别名标记。

依据：§11.1.1.2.2.1 步骤 8 开头、8(c)(ii)(A)、注 2 / 2A，[印刷页 429](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=430)、[印刷页 430](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=431)。

## 主叫要随请求携带已激活别名

适用条件：发起客户端需要在本次 REFER 里携带主叫使用的已激活功能别名。

须把该别名 URI 写到 mcpttinfo/mcptt-Params/anyExt/functional-alias-URI。该条件不取决于被叫目标是否为别名。注 3 指向 §9A.2.1.3 的已激活别名获知过程。

依据：§11.1.1.2.2.1 步骤 8(c)(ii)(B)、注 3，[印刷页 430](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=431)。

## 被叫目标本身是功能别名

适用条件：本次私呼使用功能别名作为目标。

须把 mcpttinfo/mcptt-Params/anyExt/call-to-functional-alias-ind 设为 true。不要求主叫同时携带自己的别名；本子步未规定直接 ID 目标须写 false。

依据：§11.1.1.2.2.1 步骤 8(c)(ii)(C)，[印刷页 430](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=431)。

## 边界

不套用步骤 9 的 first-to-answer，不覆盖转接、转发及其 called-functional-alias-URI 分支。不从这几个字段推服务器授权、目标解析结果、对端 MIME 兼容或实际接通。
步骤 8(c)(ii) 的原文媒体类型写作 application/vnd.3gpp.mcptt-info，未带 +xml；保留本条字面写法，不据此推断接收端规则。

直接 MCPTT ID 的预建立发起流程见 [预建立私呼与 FTA](preestablished-private-origination.md)。按需初始 INVITE 的字段见 [功能别名选择](functional-alias-selection.md)。
