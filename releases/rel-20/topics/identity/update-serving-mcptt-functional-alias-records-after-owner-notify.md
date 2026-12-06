# 别名所属服务器发来 NOTIFY：何时确认激活，哪些用户的记录要停用？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.2.7 接收 SIP NOTIFY 的段落。为用户服务的 MCPTT 服务器收到符合所引 SIP 规范的 NOTIFY，且请求带有按 §9A.3.1 构造的 application/pidf+xml 正文，表示一个功能别名的信息。以下三条状态规则针对同一个别名，逐个受服务用户匹配本地记录。

## 通知列出用户及激活到期信息：把匹配的待激活记录改为已激活

在 PIDF 的根元素 `<presence>` 下，有一个 `<tuple>` 的 id 指向该受服务用户的 MCPTT ID；这个 tuple 的 `<status>` 含 `<functionalAlias>`，且该元素的 expires 属性指明激活何时到期。

在 §9A.2.2.2.2 的用户清单中找到该 MCPTT ID；若用户名下已有本次别名 ID 的记录，记录未到期且状态为 activating（正在激活），服务器须把状态改为 activated（已激活）。这一步没有要求核对根元素下的 p-id-fa。仅在报文里看见用户名，不足以确认激活。（§9A.2.2.2.7；接收 NOTIFY 的首段；步骤 1)a)–d)，以及其后第二个 a) 下的 i)–iii) 和第一项赋值）

## 确认激活后，下次发布排在剩余有效时段的中点

同一条记录满足步骤 1) 的报文和本地状态条件，须转为已激活。

服务器还须设置“下次发布时间”（next publishing time）：从当前时刻起，再过距该别名激活到期所剩时间的一半。例如当前是 10:00，别名激活到 10:20，则下次发布时间是 10:10。改的是下次发布时间；步骤 1) 没有另行要求把报文的 expires 复制为这条记录的到期时刻。（§9A.2.2.2.7；步骤 1)d)；1) 第二个 a) 下 i)–iii) 后的两项赋值）

## 通知没列出这个用户的别名项：已激活或正在停用的记录立即到期

在 §9A.2.2.2.2 清单中，该受服务用户名下已有本次别名 ID 的记录，记录未到期，状态为 activated（已激活）或 deactivating（正在停用）。

若正文找不到完整的匹配路径，即 `<presence>` 下没有一个同时满足“tuple 的 id 指向该用户”且“tuple/status 下有 functionalAlias”的条目，服务器须改为 deactivated（已停用），并把记录到期时刻设为当前时间。别的用户有 tuple 不影响这个判断。若匹配路径存在，只是 functionalAlias 没带 expires，就不符合这里的“没列出”；步骤 2) 也不要求 p-id-fa。（§9A.2.2.2.7；步骤 2) 首组 a)–c)；正文缺项判据 a)–c) 和随后的赋值 a)–b)；对照 1)d)）

## 通知没列出这个用户的别名项，但记录仍在激活中：先核对 p-id-fa

正文根元素 `<presence>` 下必须有 `<p-id-fa>`。在 §9A.2.2.2.2 清单中，该受服务用户名下本次别名 ID 的记录未到期、状态为 activating，且记录的 activating p-id-fa 等于报文里的 p-id-fa。

若正文也找不到该受服务用户的匹配条目（tuple 的 id 指向该用户，且 tuple/status 下含 functionalAlias），服务器须把这条记录改成 deactivated，并把记录到期时刻设为当前时间。缺少 p-id-fa 或取值不符时，不能仅凭用户未列出就用步骤 3) 结束其待激活状态。（§9A.2.2.2.7；步骤 3) 首句；条目条件原文依次为 a)、b)、d)；正文缺项判据 a)–c) 和赋值 a)–b)）

## 适用边界

这里改的是受服务用户已有、未到期且别名 ID 相符的记录，不是替别名所属服务器改状态。此段没有因 NOTIFY 中出现陌生用户或别名而新建记录的步骤，也没有把缺少 expires 本身当成停用通知。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查记录结构：用户 ID、别名 ID、记录到期时刻和下次发布时间分别指什么？](mcptt-functional-alias-serving-server-roles-and-records.md)
- [查关联标识：服务器发 PUBLISH 时，何时给待激活记录写入 activating p-id-fa？](publish-mcptt-functional-alias-status-to-owner-body-and-failure-cleanup.md)
- [换一个方向：如果订阅的是用户，发出的 NOTIFY 怎样列出该用户的别名？](serve-mcptt-user-functional-alias-subscription-and-notify.md)
- [查为一个受服务用户发起状态确定订阅](subscribe-to-verify-mcptt-user-activation-at-alias-owner.md)
