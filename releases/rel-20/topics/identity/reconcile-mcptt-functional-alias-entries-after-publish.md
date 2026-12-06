# PUBLISH 通过校验后：怎样更新功能别名，哪些变化要转给别名所属服务器？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.2.3 步骤 10–17。为用户服务的 MCPTT 服务器已通过前置检查，候选有效期已确定。先按用户取旧清单的副本，再构造候选清单；两份清单的差异决定要为哪些别名调用后续流程。

## 先按 MCPTT ID 找到用户，留一份变更前的清单

服务器处理已通过前置检查的客户端 SIP PUBLISH。

在 §9A.2.2.2.2 的用户记录清单里，选 MCPTT ID 等于本次服务对象 ID 的记录。复制其中的功能别名条目清单；下文的“旧清单”指这份副本，不是 PUBLISH 里的别名，也不是随后要写回的候选清单。（§9A.2.2.2.3；步骤 10)a)–b)、11)）

## 有效期非零，旧记录未过期且本次列出：续期，必要时转为正在激活

“列出”指别名 ID 出现在 PUBLISH 的 PIDF 正文（application/pidf+xml）的 `presence/tuple/status/functionalAlias` 路径下，属性名为 `functionalAliasID`。

候选有效期非零时，把每个未过期且列出的旧条目复制到候选清单，到期时刻一律改为“当前时间 + 候选有效期”。只有旧状态为 deactivating 或 deactivated 时，还须把状态改为 activating，并把 activating p-id-fa 设为本次 PUBLISH 的 PIDF 根元素 `<presence>` 的子元素 `<p-id-fa>` 值。其余旧状态在本分支不重写状态或 activating p-id-fa。（§9A.2.2.2.3；步骤 12)、12)a)i)–iii)）

## 有效期非零，旧记录未过期但本次没列：先复制，不是一律删除

候选有效期非零；旧清单里有该别名且记录未过期，但 PUBLISH 没有列出其 ID。

仍须把旧条目复制进候选清单。旧状态为 activated 或 activating 时，把副本改为 deactivating，到期时刻改为“当前时间 + 两倍 timer F”。否则这一分支只复制，不重设到期时刻。（§9A.2.2.2.3；步骤 12)b)i)–ii)）

## 有效期非零，旧记录不存在或已过期：仅为本次列出的别名新建

旧清单没有该别名，或虽有旧记录但已经过期，且 PUBLISH 列出了该 ID。

新建候选条目，不沿用过期条目的状态：设为 activating，到期时刻为“当前时间 + 候选有效期”，activating p-id-fa 取 PIDF 根元素 `<presence>` 下的 `<p-id-fa>`。若旧条目已过期且本次未列出，12)a)–c) 都不会把它加入候选清单。（§9A.2.2.2.3；步骤 12)a)–b) 的未过期限定；12)c)i)–ii) 的成员条件及随后 i)–iv) 的赋值）

## 有效期为零：旧清单里每个条目都转为正在停用

候选有效期为零，改走步骤 13)，不套用非零分支的“报文列出了谁”筛选。

逐个复制旧清单中的所有别名条目，状态设为 deactivating，到期时刻设为“当前时间 + 两倍 timer F”。这一步没有排除已过期的旧条目，也不会因为某个新 ID 出现在报文里就给它新建记录。零的是候选有效期，不是把所有条目的到期时刻设为现在。（§9A.2.2.2.3；步骤 13)、13)a)i)–iii)）

## 写回候选清单后，只为四种新旧组合调用所属服务器方向的流程

服务器用候选清单替换该用户记录中存储的别名清单；判断时仍然拿旧副本与候选清单逐项对照。

对本次服务的 MCPTT ID，逐个别名判断是否须执行 §9A.2.2.2.6。候选状态是 activating 时，三种旧情况满足条件：① 没有旧条目；② 有旧条目但已过期；③ 旧条目未过期且为 deactivating 或 deactivated。候选状态是 deactivating 时，第四种组合是：④ 旧条目未过期且为 activated。例如，旧状态为 activating、尚未过期且本次未列出的条目，可以在本地转为 deactivating，却不满足第 ④ 项；不能把“状态变了”当作转发条件。（§9A.2.2.2.3；步骤 14)、15)a)–d)；示例交叉步骤 12)b)）

## 最后取出本次发布的 p-id-fa，再进入通知流程

完成旧清单替换和按别名判断转发的步骤之后。

服务器从本次 PUBLISH 的 application/pidf+xml 正文中，取 `<presence>` 根元素的 `<p-id-fa>` 子元素，识别本次处理的 p-id-fa。随后须针对本次服务的 MCPTT ID 执行 §9A.2.2.2.5 的状态变化通知流程。逐项转发的条件在步骤 15)，步骤 17) 没有要求至少一项转发后才能进入通知流程。（§9A.2.2.2.3；步骤 16)–17)）

## 适用边界

这些步骤更新本服务器的记录并调用后续流程。activating 是正在激活，deactivating 是正在停用，均不表示别名所属服务器已批准动作；这里也不证明客户端已收到通知。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查用户服务端保存哪些字段：状态、到期时刻、标识之间有什么区别？](mcptt-functional-alias-serving-server-roles-and-records.md)
- [对照客户端：激活、停用与续用怎样写进同一类 PUBLISH 请求？](publish-mcptt-functional-alias-status-change.md)
- [对照客户端：怎样订阅用户或别名的状态？](query-mcptt-functional-alias-status-from-client.md)
- [回看入站发布的校验顺序和 200 的边界](check-functional-alias-publish-at-serving-mcptt-server.md)
- [查怎样向订阅者通报列表变化](serve-mcptt-user-functional-alias-subscription-and-notify.md)
- [查服务端如何向别名所属端发布变更](route-functional-alias-publish-from-serving-mcptt-server.md)
