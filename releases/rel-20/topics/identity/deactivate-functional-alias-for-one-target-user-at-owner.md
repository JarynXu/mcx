# 别名自动停用：谁能触发，服务器删哪个用户的关联？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.3.6。这里停用的是一个功能别名与目标 MCPTT 用户的关联。执行记录操作的是别名所属 MCPTT 服务器。

## 两种触发：管理员从外部发起，或别名所属功能从内部发起

要停用与目标 MCPTT ID 关联的功能别名。

MCPTT 管理员可以从外部触发；所用机制不在本规范范围内。也可以由拥有该别名的 MCPTT 功能因内部事件直接触发，例如该别名关联到期。到期是内部触发的例子，不是唯一条件，也无需同时有管理员操作。（§9A.2.2.3.6；引导段及两种触发 1)–2)，后接服务器处理步骤）

## 按两个 ID 定位：先选别名，再删该别名下的目标用户

上述任一触发成立，MCPTT 服务器处理这次停用。

服务器须在 §9A.2.2.3.2 的别名记录列表中，选出别名 ID 等于所服务别名 ID（served functional alias ID）的条目。再从该条目的用户列表中，删除 MCPTT ID 等于目标 MCPTT ID（target MCPTT ID）的用户条目。若甲、乙都已激活同一别名，本次目标是甲，这一步删甲的关联，不删乙或整个别名。（§9A.2.2.3.6；服务器步骤 1)a)–b) 及其选定语句；步骤 2)a)–b)）

## 删除后针对同一个别名进入状态变更通知流程

已按目标 MCPTT ID 删除该别名下的用户条目。

服务器须针对同一个 served functional alias ID 执行 §9A.2.2.3.5 的状态变更通知流程。步骤 3) 点名的是别名 ID，没有说向刚删除的目标用户直接发送通知；接收者和报文按通知流程判断。（§9A.2.2.3.6；服务器步骤 3)（指向 §9A.2.2.3.5）；与步骤 2)b) 的 target MCPTT ID 对照）

## 适用边界

本节没有定义管理员使用的接口、检测到期的定时器或通知是否送达。它也没有把被停用的目标用户指定为下一步的通知接收者。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查看别名所属端的两层记录，以及到期时间记录在哪一层。](mcptt-functional-alias-owner-procedures-and-user-records.md)
- [进入 §9A.2.2.3.5，查看订阅者和 NOTIFY 正文如何确定。](notify-mcptt-subscriber-of-functional-alias-status-at-owner.md)
- [对照收到 PUBLISH 的另一条删除路径：选定有效期为零时怎样找用户。](apply-functional-alias-publish-to-owner-user-records.md)
