# MCPTT、MCVideo 与 MCData 用户档：请求把功能别名绑定到组

**`true` 只准许请求，`false` 要求本业务的始发参与功能拒绝该类请求。** 请求的对象是一个特定功能别名，要绑定到一个组或一个组清单。`true` 不表示请求已经发出，也不表示绑定已经完成。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。三种业务各读本业务的用户配置档。

## 在用户档的哪一层？

读 `ruleset/rule/actions/anyExt/allow-functional-alias-binding-with-group`。三份 §.1 都在用户档第 11 项列 `ruleset`；本字段是 `actions` 扩展中可含的布尔动作，不是 `OnNetwork` 内功能别名条目中的字段。它与[功能别名的去电、来电名单](mcptt-mcvideo-user-profile-functional-alias-call-directions.md)回答不同问题：那两份名单指定呼叫对端，本字段给的是请求把别名绑定到组的权限。

| 业务 | TS 24.484 结构提纲 | TS 24.484 取值表 | 表所指过程规范 | TS 24.483 中的 MO 条款 |
| --- | --- | --- | --- | --- |
| MCPTT | §8.3.2.1，11(b)(xxxviii)(Q) | 表 8.3.2.7-56 | TS 24.379 [9] | §5.2.48W11 |
| MCVideo | §9.3.2.1，11(b)(xxxiv)(F) | 表 9.3.2.7-37A | TS 24.281 [28] | §13.2.87A10 |
| MCData | §10.3.2.1，11(b)(xx)(G) | 表 10.3.2.7-21 | TS 24.282 [25] | §10.2.97H |

三份 §.3 各自在本业务命名空间全局声明此元素为 `xs:boolean`，未写 `default` 或 `fixed`。这项声明只给值的类型，不能单独用来判定应采用哪条规则、缺项结果或整档能否写入。提纲第 11 项的规则格式引用 IETF RFC 4745 [13]。三处 MO 名都写 `AllowedFunctionalAliasGroupBinding`。过程、MO 和规则格式都是 TS 24.484 本版的外引；本页未另核这些规范的正文。

## 确认适用动作后，再读布尔值

- **`true`**：为该业务用户服务的始发参与功能据此知道用户获准请求绑定。比如 MCVideo 用户要把特定别名 A 绑定到组 G1、G2，这个值给出提出该请求的权限，不能据此断定 G1、G2 已绑定，也不能推导批量结果如何处理。
- **`false`**：该用户无权提出这种绑定请求；为该用户服务的**始发参与功能**按本业务表指向的过程拒绝这类请求。表没有把拒绝职责交给终接参与功能或组归属系统，也没有据该值指定实际报文、状态码或日志。

三个表都只写了该动作的 `true`、`false` 两行，没给出动作缺项的默认值。没写该动作、没有查到适用规则、没读全用户档，均不能当作已确认配置为 `false`；也不能沿用邻近动作的默认值。三份 §.6 有通用 Schema 校验，没有专为本字段单列 409 条件或短语。写档校验和运行中的绑定请求是两件事。

[别名的地点触发与手动停用](functional-alias-user-profile-location-criteria.md)另查激活条件。[MCPTT 组归属规则](mcptt-user-profile-affiliation-rules.md)和[MCVideo、MCData 组归属规则](mcvideo-mcdata-user-profile-affiliation-rules.md)另管归属与取消归属；不从这项请求权限推断发生了归属、紧急组呼或其它动作。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](functional-alias-user-profile-group-binding.json)
