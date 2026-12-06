# 功能别名所属服务器收了 PUBLISH：删谁、给谁续期，接下来通知什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.3.3 步骤 10–14。这里是功能别名所属服务器，不是为用户服务的服务器。进入步骤 10 时，服务器已回 200 OK，且步骤 8、9 的 PIDF 身份核对均未让流程停止。决定增删的是服务器选定的有效期（selected expiration time）。

## 先定位别名，再处理这个别名下的用户

请求通过前置检查，进入所属服务器的记录处理步骤。

在 §9A.2.2.3.2 的功能别名清单内，找出功能别名 ID 等于本次受服务别名 ID（served functional alias ID）的条目。后面的用户名单是这条别名记录自己的名单，不是服务器所有用户的总表。（§9A.2.2.3.3；步骤 10)a)–b) 及认定语句）

## 有效期为零：按原文的 served MCPTT ID 删除一个用户条目

选定有效期为零，已找到本次别名记录。

从该别名的用户名单中删除 MCPTT ID 等于 served MCPTT ID 的用户条目。删的是用户条目，不是整条别名。留意原文用词：步骤 2 从正文识别的是 handled MCPTT ID，步骤 11)a)ii) 却写 served MCPTT ID；本段没有说明两者的映射。（§9A.2.2.3.3；步骤 11)a)i)–ii)；称谓对照步骤 2) 和 12)a)ii)）

## 有效期非零：按 handled MCPTT ID 找用户；没有就新增，再设置到期时间

选定有效期非零，已找到本次别名记录。

在该别名的用户名单中，以 handled MCPTT ID 匹配用户条目。找到就用该条目；找不到则须在同一名单插入一条 MCPTT ID 等于 handled MCPTT ID 的记录，并以新条目作为本次用户条目。两种情况都须按选定有效期设置该条目的到期时间，不是仅在新增时设置。（§9A.2.2.3.3；步骤 12)a)i)–ii)、12)b)i)–ii) 和 12)c)）

## 两个分支之后，都从请求取 p-id-fa 并进入状态通知流程

步骤 11 或 12 的有效期分支走完。步骤 13、14 不属于非零分支。

须从本次 PUBLISH 的 application/pidf+xml 正文取关联值：handled p-id-fa 来自根元素 `<presence>` 的子元素 `<p-id-fa>`，不是用户条目的 id。接着须针对同一个 served functional alias ID 执行 §9A.2.2.3.5 的别名状态变更通知流程。调用该流程不等于已向所有激活者送达通知。（§9A.2.2.3.3；步骤 13)–14)，通知流程指向 §9A.2.2.3.5）

## 适用边界

接管能否获准另见步骤 6。步骤 10–14 没有规定接管时清空其余用户名单，也没规定怎样改写用户记录的 take-over possible 标记；不能把这两种动作当成此处的要求。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看发送侧：发往别名所属端的 PUBLISH 怎样写入 p-id-fa？](publish-mcptt-functional-alias-status-to-owner-body-and-failure-cleanup.md)
- [看接收侧：收到所属端的 NOTIFY 后，为用户服务的服务器何时核对 p-id-fa？](update-serving-mcptt-functional-alias-records-after-owner-notify.md)
- [对照为用户服务的服务器：同样是零有效期，它怎样处理名下已有别名？](reconcile-mcptt-functional-alias-entries-after-publish.md)
- [查所修改记录的数据范围](mcptt-functional-alias-owner-procedures-and-user-records.md)
- [对照状态处理前的 PUBLISH 判定](check-functional-alias-publish-at-owning-mcptt-server.md)
- [查状态改变后通知包含什么](notify-mcptt-subscriber-of-functional-alias-status-at-owner.md)
