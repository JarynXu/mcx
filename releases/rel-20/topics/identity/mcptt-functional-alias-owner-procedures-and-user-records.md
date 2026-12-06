# 别名所属服务器：从哪个别名找到哪些用户？接管标志和到期时间记在哪一层？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§9A.2.2.3.1–.2。别名所属服务器按「功能别名 → 用户」维护记录；为用户服务的服务器是反方向，见相关主题。

## 收到状态变更、收到状态订阅、发出变更通知，是三个动作

在别名所属的 MCPTT 服务器上查找功能别名状态流程。

清单前三项分开列出：① 接收功能别名状态变更；② 接收对功能别名状态的订阅；③ 发送功能别名状态变更通知。清单说明服务器负责哪些动作，不是规定三个动作每次依次发生。（§9A.2.2.3.1；General：流程清单第 1–3 项）

## 资格检查与别名解析不属于同一项

需要区分别名资格变更检查和别名解析。

清单第④项是功能别名资格变更检查（原文：modification of functional alias eligibility check procedure），不是说一做检查就停用别名。第⑤、⑥项是一收一发：服务器接收对别名解析的订阅；服务器发送别名解析通知。不要把这两项同②、③的状态订阅和状态变更通知混写。（§9A.2.2.3.1；General：流程清单第 4–6 项；与第 2–3 项对照）

## 先按别名 ID 找条目，再按 MCPTT ID 找该别名下的用户

需要定位别名所属服务器维护的一条用户记录。

服务器须维护功能别名条目列表。每条别名记录含功能别名 ID 和用户条目列表。别名 ID 在外层列表中唯一标识别名记录；MCPTT ID 在该别名的用户列表中唯一标识用户记录。这不是说一个别名只能对应一个用户。（§9A.2.2.3.2；Stored information：首段、别名条目 1)–2)、用户条目 1)）

## 接管标志和到期时间跟着用户记录，不是整个别名各存一个值

已按某个功能别名和 MCPTT ID 找到内层记录。

每条用户记录须维护三项：MCPTT ID、接管是否可能的指示（take-over possible indication）、到期时间（expiration time）。即便两人激活同一个别名，读其中一人的标志和时间也要看那个人的记录；有这个字段不等于已经发生接管。（§9A.2.2.3.2；Stored information：用户条目引导句及 1)–3)）

## 适用边界

这里是流程清单和逻辑记录。它不规定数据库表或索引，也不说明一次请求是否获准、接管是否完成或到期后怎样处理。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照为用户服务的服务器：先查用户，再查别名。](mcptt-functional-alias-serving-server-roles-and-records.md)
- [查状态：服务用户的服务器怎样确认这个用户是否激活某个别名？](subscribe-to-verify-mcptt-user-activation-at-alias-owner.md)
- [查解析：服务侧怎样向别名所属服务器查一个别名的激活者？](resolve-functional-alias-activators-from-owning-mcptt-server.md)
- [查别名所属端怎样判定 PUBLISH](check-functional-alias-publish-at-owning-mcptt-server.md)
- [查别名所属端怎样改记录](apply-functional-alias-publish-to-owner-user-records.md)
