# 一个别名被谁激活了？所属服务器怎样向订阅者发送解析结果？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.3.8。功能别名所属服务器把解析结果通知订阅者：订阅者是收件方，成功激活所查询别名的 MCPTT 用户是通知内容。

## 按所查询的别名 ID 选外层记录

别名所属服务器要通知订阅者：哪些 MCPTT 用户成功激活了所查询的功能别名。

在 §9A.2.2.3.2 规定的功能别名条目列表中，选取功能别名 ID 与本次请求的别名 ID（requested functional alias ID）相等的条目。不从发起订阅的用户 ID 反查。（§9A.2.2.3.8；引导句；1)a)–b)）

## 在该别名下取用户记录，不按某个订阅者的用户 ID 再筛一次

步骤 1) 已匹配所查询的别名。步骤 2) 称外层记录为 served functional alias information entry。

该别名记录的用户列表中，任一 MCPTT 用户条目都是这一步所考虑的用户条目（served MCPTT user information entry）。例如同一条别名记录下有甲、乙两条用户记录，两条都符合这一层的选取条件；本步没有要求用户 ID 等于订阅者的 ID。（§9A.2.2.3.8；2) 关于用户条目归属及 served MCPTT user information entry 的整句）

## 用选中的名单生成按别名组织的 PIDF，经原解析订阅发出

服务器已选到别名记录及其用户条目，要返回解析结果。

服务器须按 §9A.3.1，用该别名记录中的这些用户条目生成表示单个别名信息的 `application/pidf+xml` 正文。针对 §9A.2.2.3.7 建立的解析订阅，按 TS 24.229 [4] 和 RFC 6665 [26] 发送 SIP NOTIFY，请求中须带刚生成的这份正文。这里不另建订阅，也不是对 SUBSCRIBE 的 200 响应正文。（§9A.2.2.3.8；3) per-functional alias 信息与 §9A.3.1；4) 关于 §9A.2.2.3.7 订阅及 MIME 正文的两句）

## 适用边界

不要与 §9A.2.2.3.5 的按用户状态通知混用：该节专门规定了 expires 和有条件回填 p-id-fa；本节没有重复这两条要求。不能由此认定解析通知必带或禁带这两个字段。正文格式仍见 §9A.3.1。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [从查询方看，服务器如何向别名所属端发起反查？](resolve-functional-alias-activators-from-owning-mcptt-server.md)
- [这份名单从哪来：别名所属端怎样按别名保存用户条目？](mcptt-functional-alias-owner-procedures-and-user-records.md)
- [对照状态通知：何时只选定一名用户，何时须回填关联标识？](notify-mcptt-subscriber-of-functional-alias-status-at-owner.md)
- [查哪条订阅对应这类反查通知](receive-functional-alias-resolution-subscription-at-owner.md)
- [查按别名的 PIDF 正文格式](read-mcptt-functional-alias-pidf-by-user-or-by-alias.md)
