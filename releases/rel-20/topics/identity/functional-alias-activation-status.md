# 功能别名的激活或停用：系统要能告诉用户什么？

MCX 业务系统须能把功能别名的**激活或停用状态**告知 MCX 用户。R-5.9a-025 举了三个例子：**已接受**（accepted）、**待处理**（pending）、**已拒绝**（rejected）。条文没有规定只有这三种状态，也没有规定每次操作都得依次经过它们。

例如，“值班调度”的停用显示为“待处理”。你知道的是这次停用还在等结果，不能据此断定该用户已经停用这个别名。想知道这名用户**现在激活了哪些别名**，要看[获授权用户的状态查询](functional-alias-interrogation-and-authorization.md)，而不是把一次操作的状态当成当前别名清单。

R-025 要求的是系统**能提供告知机制**。它只写了告知 MCX 用户，没写每次都要向请求者或所有共用者推送，也没规定消息格式和送达时限。[多人激活时须通知哪些共用者](functional-alias-sharing-and-takeover.md)和[哪些条件会自动激活或停用](functional-alias-definition-and-activation-rules.md)各有自己的条款。

**依据：**[3GPP TS 22.280 V20.2.0](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) §5.9a.2 R-5.9a-025，印刷页 24。第 5 章是在网和离网共用的 Stage 1 要求（页 12）。规范性表 A.1（MCPTT，页 71）、B.1（MCVideo，页 82）、C.1（MCData，页 93）均直接列出 R-5.9a-025，因此三种业务都适用。[来源记录](../../sources.json) · [结构化记录](functional-alias-activation-status.json)
