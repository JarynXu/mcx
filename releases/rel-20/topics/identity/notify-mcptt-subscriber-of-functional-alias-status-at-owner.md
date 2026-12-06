# 别名所属服务器发状态 NOTIFY：选哪个用户，何时带回 p-id-fa？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.3.5。功能别名所属的 MCPTT 服务器要把所服务别名的状态变化通知给订阅者。别名用 served functional alias ID 标识；订阅者用 handled MCPTT ID 标识。

## 先用别名 ID 找别名，再在别名下按订阅者 ID 找用户记录

别名所属服务器要生成本次状态通知。

先在 §9A.2.2.3.2 的别名清单中，选取 ID 等于 served functional alias ID 的别名记录。再在这条别名记录的用户清单中，选取 MCPTT ID 等于 handled MCPTT ID 的用户记录，把它作为本次所服务的用户记录。即使同一别名下还有其他用户，也不能只按别名匹配就把他们都算作本次选中的用户。（§9A.2.2.3.5；引导段；1)a)–b)、2)a)–b) 及 2) 末句（1)a) 引 §9A.2.2.3.2））

## 用选中的用户记录生成按别名组织的 PIDF 正文，expires 必须有

已按步骤 1)–2) 选出别名记录及其用户清单中的匹配记录。

按 §9A.3.1，根据别名记录中选出的用户记录生成按功能别名组织的 `application/pidf+xml` 正文；该正文的 `<functionalAlias>` 元素必须带 `expires` 属性。这里规定的是 XML 元素的属性，不是要求在 NOTIFY 上设置 SIP 的 `Expires` 头。（§9A.2.2.3.5；3) 引导段（引 §9A.3.1）、3)a)）

## 由 PUBLISH 变更流程调用，且已识别 p-id-fa：沿用同一个值

§9A.2.2.3.3 的接收别名状态变更流程调用本通知流程，并且在那个流程中已识别 handled p-id-fa。

服务器须把这个值填入 NOTIFY 的 PIDF 根元素 `<presence>` 的子元素 `<p-id-fa>`。它是元素，不是 `<functionalAlias>` 的属性。条件满足时不是选填；这一步没有要求在每次状态通知中另造一个标识。（§9A.2.2.3.5；3)b)（调用流程原文指向 §9A.2.2.3.3））

## NOTIFY 用的是已有的状态订阅，带刚生成的正文

服务器已为该订阅者生成按功能别名组织的 PIDF 正文。

针对 §9A.2.2.3.4 建立的订阅，按 TS 24.229 [4] 和 RFC 6665 [26] 发送 SIP NOTIFY，并在请求里带上这份 `application/pidf+xml` 正文。（§9A.2.2.3.5；4) 两句（订阅原文指向 §9A.2.2.3.4））

## 适用边界

这是 §9A.2.2.3.4 建立的状态订阅，不是 §9A.2.2.3.7/.8 的别名解析订阅及通知。后者回答“谁成功激活了这个别名”。本页不据状态通知推断接管成功，也不替缺少匹配记录的情况规定错误响应。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [从订阅方看：为一个用户确认指定别名的激活状态，请求里分别填什么？](subscribe-to-verify-mcptt-user-activation-at-alias-owner.md)
- [收到这类 NOTIFY 后，为用户服务的服务器怎样判读用户条目和 p-id-fa？](update-serving-mcptt-functional-alias-records-after-owner-notify.md)
- [另一类查询：从一个别名找所有成功激活它的用户。](resolve-functional-alias-activators-from-owning-mcptt-server.md)
- [查允许通知的状态订阅怎样建立](receive-functional-alias-user-status-subscription-at-owner.md)
- [查 PUBLISH 怎样处理名单并转入通知流程](apply-functional-alias-publish-to-owner-user-records.md)
