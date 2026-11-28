# MCVideo 与 MCData 用户配置档：同组 GMS、IdMS 和 KMS URI

**先辨业务，再对同一模式、同一个组。** MCVideo 组 KMS 的后备句写“entry 为空”。MCData 组 KMS 的后备句写“参数缺失”，还引用了本版初始档未具名声明的 `kms-sec`。两个条件和后备来源不能互换。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。MCVideo §9.3.2、MCData §10.3.2 各自的用户配置档；初始档对照限同版本 §7.2.2.1/.3。TS 24.483 [4] 和编辑注里的外部引用只作定位。

## 先找组，再找三个 URI

| 业务 | 在网或离网模式中的组 | 同组 ID | 同组联系字段 |
| --- | --- | --- | --- |
| MCVideo | `MCVideoGroupInfo` | `MCVideo-Group-ID` | `GMS-Serv-Id`、`IdMS-Token-Endpoint`、`GroupKMSURI` |
| MCData | `MCDataGroupInfo` | `MCData-Group-ID` | `GMS-App-Serv-Id`、`IdMS-Token-Endpoint`、`GroupKMSURI` |

模式分别是该业务档的 `OnNetwork`、`OffNetwork`。组 ID 和三个联系字段是同组的独立子项，不走 [MCPTT](mcptt-user-profile-group-server-info.md) 的 `entry/anyExt/GroupServerInfo`，也不取另一个组、另一业务或另一模式的值。

两份 §.1 提纲各写在网、离网模式各零或一个；有该模式时列一个或多个组。在网每组三端点可含，离网每组则直接列三项。两份 §.3 中，各自 OnNetworkType、OffNetworkType 的 choice 为 0..unbounded，组元素分别引用本业务**同一个组类型**。该类型的组 ID 是必需子项，三个端点均为 `minOccurs="0"`。出现的组 ID 或联系字段用本业务的 `EntryType`：必需的 `uri-entry` 为 `xs:anyURI`，另有可选内容。不要拿这个局部可选次数改写离网提纲，也不要从用途里的后备句推某份空配置或缺项能通过完整校验。两份 §.6 保留通用 Schema 要求，未为这三个端点的空或缺项另列具名 409。

## GMS 与 IdMS 不使用同一条后备句

各自 §.7 在 `uri-entry` 的用途下列出同组联系项：

| 联系对象 | MCVideo 在网／离网：TS 24.483 引用 | MCData 在网／离网：TS 24.483 引用 |
| --- | --- | --- |
| 托管同一组的 GMS | `GMS-Serv-Id`，§13.2.47／§13.2.97 | `GMS-App-Serv-Id`，§10.2.51／§10.2.107 |
| 同一组的 IdMS 令牌端点 | `IdMS-Token-Endpoint`，§13.2.50／§13.2.100 | `IdMS-Token-Endpoint`，§10.2.54／§10.2.110 |

GMS 的四条对应句都未写 entry 空或参数缺失的后备。不能用这个沉默断定全系统没有其他联系途径。IdMS 的四条都写 `If the entry element is empty`：使用 MCS UE 初始配置文档中 **`idms-auth-endpoint` 和 `idms-token-endpoint`**。只写令牌字段会漏掉原句所列的认证端点。原句没有在此定义怎样识别空 entry；不要把整个参数缺失、`uri-entry` 的空字串、不可见片段、格式错误或联系失败当同一条件。

## MCVideo 与 MCData 的 KMS 条件怎样区分？

- **MCVideo**：在网、离网 `GroupKMSURI` 是用于联系对应 `MCVideo-Group-ID` 所关联 KMS 的 URI。两条都写 `If the entry element is empty`，此时使用 MCS 初始配置文档中的 KMS URI，未在这两句点名初始档字段。各自只指 TS 24.483 §13.2.50D、§13.2.100C。
- **MCData**：在网、离网 `GroupKMSURI` 是该 `MCData group identity (MCData Group ID)` 所属安全域的 KMS URI。两条都写 `If this parameter is absent`，指向 MCS UE 初始配置文档 `App-Server-Info` 下的 `kms-sec`，引用本版 §7.2.2.1。各自另指 TS 24.483 §10.2.54A、§10.2.110A。记录只露出部分，不能确认参数缺失；看到一个已存在但空或无效的参数，也不是这句所写的缺失。

如已确认 MCVideo 对应 entry 为空，只读 MCVideo 的空项句；如已确认 MCData 对应参数缺失，只读 MCData 的缺项句。后备句不证明文档已经接纳、联系已成功、已注册、入组或获得密钥。

## MCData 指向的 kms-sec 能改读为 kms 吗？

不能从本版这几处得出这个替代。§10.3.2.7 的组 KMS 后备句原写 `<App-Server-Info>/<kms-sec>`。同节编辑注说：这个元素还需要补述，初始配置 `AppServerInfo` 节点下也还要补对应的 `KMSSEC`。编辑注中的 CR#0055（TS 23.280，S6-170728）仅为引用，不能把注当成已定义的字段或勘误。

同版 §7.2.2.1 的初始档提纲和 §7.2.2.3 的 `App-Server-Info` 局部 Schema 具名列的是 `kms`，不是 `kms-sec`。这个对照不证明扩展位置存在或不存在、两个名字可互换，或实际应当用何值。也不把 MCVideo 私呼或 MCData 用户、单对单、文件分发同类字样移到组规则。

[两业务的组归属规则](mcvideo-mcdata-user-profile-affiliation-rules.md)和[功能别名的位置规则](functional-alias-user-profile-location-criteria.md)另解决状态问题，并不是组服务器 URI 的后备。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-mcdata-user-profile-group-server-info.json)
