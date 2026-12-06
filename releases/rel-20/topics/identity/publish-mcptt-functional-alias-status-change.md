# 功能别名要激活、接管或停用：客户端怎样发 PUBLISH？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.1.2，MCPTT 客户端的功能别名状态变更。先判断是否应发请求，再看 SIP 头和两种正文。发出 PUBLISH 表达请求或继续使用的意愿，不表示服务器已批准变更。

## 用户操作、到期续用、进出区域，都可能触发 PUBLISH

客户端需要表达一项或多项别名状态变更或续用意愿。

用户可请求激活、接管或停用一个或多个别名。另有两类触发：① 按 §9A.2.1.3 收到的 NOTIFY 标明别名为 activated，临近到期时，用户仍有意使用一个或多个别名；② 客户端进入或退出位置区域，触发一个或多个别名激活或停用。为表达这些目的，客户端须按 TS 24.229、RFC 3903、RFC 3856 生成 SIP PUBLISH。原文允许组合目的，但注 3 明确限制同一请求内不能混发激活与停用。（§9A.2.1.2；引导段五种目的及组合、生成请求的主句；注 3）

## 手动停用：按激活原因和该别名的配置判断是否拦下

用户主动要求停用某个别名。

客户端须先找该用户 MCPTT 配置档中该别名对应的条目：在 OnNetwork/anyExt/FunctionalAliasList/entry/anyExt 下查 manual-deactivation-not-allowed-if-location-criteria-met。若下面两项同时成立，即该别名因位置区域触发而激活，且这个标志为 true，客户端须抑制用户请求。抑制发生在客户端，不是服务器拒绝；此时可以提示用户，不是必须显示提示。（§9A.2.1.2；用户请求停用的完整判断段，内引 TS 24.484 的 MCPTT 用户配置档；注 1）

## 请求行指向服务功能，信息体标明用户

客户端构造要发送的 PUBLISH。

Request-URI 须设为服务该用户的发起侧参与 MCPTT 功能的公共服务标识（PSI），不是功能别名。另须带 `application/vnd.3gpp.mcptt-info+xml` 正文，其中 `<mcptt-request-uri>` 填该用户的 MCPTT ID。`P-Preferred-Service` 头须含 MCPTT ICSI：`urn:urn-7:3gpp-service.ims.icsi.mcptt`。（§9A.2.1.2；PUBLISH 头和信息体要求 1)–3)）

## 激活用最大 Expires，停用用零；两种动作不能装入同一个 PUBLISH

客户端请求激活至少一个别名，或请求停用任何别名。

激活时，SIP 的 Expires 头须设为 4294967295（2 的 32 次方减 1）；停用时须设为 0。注 3 明确说不能用同一个 PUBLISH 同时激活和停用。注 5 说明刷新期限时也可能带 PIDF 正文，这点与 RFC 3903 的做法不同；借助该正文，可用单条消息刷新多个别名的激活，或停用多个别名。（§9A.2.1.2；4)–5)、注 2–3；注 5 的刷新说明）

## PIDF 正文写哪些别名、哪台客户端，以及哪个发布标识

PUBLISH 承载按 §9A.3.1 构造的逐用户功能别名信息。

客户端须带 `application/pidf+xml` 正文。步骤 6)a) 要求纳入用户为该 MCPTT ID 请求激活的全部别名；6)b) 要求纳入目标 MCPTT 客户端的 ID。6)c) 禁止在功能别名元素中附带 `status` 和 `expires` 属性；该处元素名原文印为 `<>functionalAlias`，不是可照抄的 XML 标签。根元素 `<presence>` 的子元素 `<p-id-fa>` 须取全局唯一值。这里的 `expires` 属性与前述 SIP Expires 头不是同一项。（§9A.2.1.2；6) 引导句、6)a)–c)、6)e)）

## 获知可接管且决定接管：须写接管指示

客户端已获知可以接管某功能别名，而且打算接管。

客户端须在 PIDF 的 `<status>` 下加 `<take-over>` 子元素，值为 true。可以接管的指示来自 §9A.2.1.3：收到的状态属性为 take-over-possible。注 4 说明该接管指示适用于全部功能别名，不是针对其中一项的独立开关。按本条构造完成后，客户端须按 TS 24.229 发送 PUBLISH；本步骤没有宣告接管成功。（§9A.2.1.2；6)d)、注 4；结尾发送要求）

## 适用边界

本条描述客户端构造和发送 PUBLISH，不是服务器的授权或冲突裁决流程，也没有规定如何计算“临近到期”的提前量。下述手动停用限制针对用户请求，不能直接套给位置触发的停用。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查配置档：进入、退出区域和手动停用标志各写在哪里？](functional-alias-user-profile-location-criteria.md)
- [看 Stage 2 显式激活：谁检查冲突，谁接收结果？](explicit-functional-alias-activation.md)
- [看 Stage 2 接管流程：何时撤销原使用者的别名？](functional-alias-takeover.md)
- [查为什么要先启动状态确定流程](find-mcptt-functional-alias-procedures-and-order-client-status-check.md)
- [查位置条件如何触发这条变更流程](trigger-mcptt-functional-alias-change-on-location-criterion.md)
- [查客户端如何订阅并读取别名状态变化](query-mcptt-functional-alias-status-from-client.md)
