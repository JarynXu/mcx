# MCVideo 与 MCData 用户档：对端 KMS URI 与回退条件

MCVideo 的去话回退查 `entry` 是否确知为空；在网来话的回退只写在名单级，查 `uri-entry` 是否确知为空。MCData 的三句回退查各自的 KMS URI 参数是否确知未提供。看到空值、拿不到档案、读到片段或解析失败，不足以替另一个条件作证。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。本页所列 TS 24.483 条号只定位 MO 字段。

## MCVideo 去话：在网按 MCVideo ID，离网按 User-Info-ID

两条都从 `Common/PrivateCall/PrivateCallList` 进入同一个对端条目，不能把一个对端的身份与另一个对端的 KMS 拼起来。

| §9.3.2.7 | KMS URI 对应的身份 | 回退对象 |
| --- | --- | --- |
| `PrivateCallOnNetwork/PrivateCallKMSURI/entry` | 同一 `PrivateCallOnNetwork` 的 `PrivateCallURI` 所带 MCVideo ID | 本句的 `entry` 确知为空，用 MCS 初始配置文档中的 KMS URI |
| `PrivateCallOffNetwork/PrivateCallKMSURI/entry` | 同一 `PrivateCallOffNetwork` 的 `PrivateCallProSeUser` 所带 `User-Info-ID`，不是 `DiscoveryGroupID` | 本句的 `entry` 确知为空，用 MCS 初始配置文档中的 KMS URI |

两条 KMS URI 均对应 TS 24.483 §13.2.38I9 的 `PrivateCallKMSURI`；这不是在网对端 ID 的 §13.2.38I5。离网身份拼法按 [ProSe 标识](mcvideo-mcdata-user-profile-prose-ids.md)核对。

§9.3.2.1 分别写 0..unbounded 个在网、离网条目，并在各自 `PrivateCallKMSURI` 下写 `entry`。§9.3.2.3 也对两类条目分别声明 0..unbounded；在网条目的 `PrivateCallURI` 与离网条目的 `PrivateCallProSeUser` 各同本条的 `PrivateCallKMSURI` 为具名必需项。后者是 `PrivateCallKMSURIEntryType` 包装，内含第二个同名 `PrivateCallKMSURI`，它才用带必需 `uri-entry` 的 `EntryType`。`.3` 没有在外层包装下另列具名 `entry`。保留这两个表面的名字，不把 `.7` 所说的空 `entry` 改成缺外层、空叶、解析失败或两种可用路径。

## MCVideo 在网来话：个人项和名单项分开

§9.3.2.7 用 `OnNetwork/anyExt/IncomingPrivateCallList/PrivateCallURI` 标出可接收私呼的对端 MCVideo ID，指向 TS 24.483 §13.2.87C3。名单级 `anyExt` 下的两层 `PrivateCallKMSURI` 给这些对端身份的 KMS URI。只有这条名单用途明说：其 `uri-entry` 确知为空时，使用 MCS 初始配置文档中的 KMS。它未指定一个名为 `kms` 的配置元素。

个人项在对应 `PrivateCallURI` 的 `anyExt` 下，也写两层 `PrivateCallKMSURI`。原文说，个人项出现的必要条件是该 MCVideo ID 的 KMS URI 不同于名单项的 `uri-entry` 中的 URI。同值不符合条件；不同值不等于必须出现。两项均指向 TS 24.483 §13.2.87C4 的 `MCVideoIDKMSURI`。没有为个人项另写空值或缺项回退，也没有说明 URI 比较算法、比较次序，或先做名单回退再比。不会因地址或身份字段存在便认定来话已发、已收或已获准。

名单的入口在 §9.3.2.1 是 `OnNetwork` 可有的 `anyExt` 里可含的 `IncomingPrivateCallList`。该条把个人项的 `anyExt` 印在 `uri-entry` 后的 “which contains” 下。§9.3.2.3 全局声明 `IncomingPrivateCallList`，其类型的整组 choice 为 1..unbounded，有 `PrivateCallURI`、`PrivateCallProSeUser`、`anyExt` 等备选；`PrivateCallURI` 的 `EntryType` 把必需 `uri-entry` 和可选 `anyExt` 声明为兄弟项。§9.3.2.7 的个人项主语明写 `OnNetwork/anyExt`，同句的名单比较端及下一条名单主语省写外层 `anyExt`。三处字面不合成第二条声明路径，也不从共享类型添写离网来话规则。

## MCData：同名参数按去话、在网来话和文件分发取消分读

三处都是对端 MCData ID 的安全域 KMS URI。对应的 `MCData-ID-KMSURI` 参数确知未提供时，§10.3.2.7 各自指向 MCS UE 初始档 `App-Server-Info/kms-sec`，引用 §7.2.2.1。不能按 Video 的空 `entry`、空 `uri-entry` 或个人项差异规则代答。参数已提供但内容为空，不等于该参数未提供。

| §10.3.2.7 的位置 | 同段说明的角色 | TS 24.483 指向 |
| --- | --- | --- |
| `Common/One-to-One-Communication/One-to-One-Communication-ListEntry` | 配置用户获准向其发起一对一通信的对端 | §10.2.16H |
| `OnNetwork/anyExt/IncomingOne-to-OneCommunicationList/One-to-One-Communication-ListEntry` | 配置用户获准从其接收一对一通信的对端 | §10.2.97C4 |
| `Common/FileDistribution/FD-Cancel-List-Entry` | KMS URI 句仍写配置用户获准向其发起一对一通信的对端 | §10.2.21A |

文件分发条目的相邻 `MCData-ID` 句说的是可取消正在发送或等待发送的文件分发。KMS URI 句却印着上表的一对一发起角色；保留该差异，不把两个句子并成「KMS URI 授予取消权」，也不把此项移出 `FD-Cancel-List-Entry`。它与 `Common/MCDataUserID-KMSURI` 的本用户安全域字段不是一项。

去话的 `Common/One-to-One-Communication` 和来话的 `IncomingOne-to-OneCommunicationList` 在 §10.3.2.1 各自写可配置，配置后各列一条或多条 `One-to-One-CommunicationListEntry`。§10.3.2.3 的两个入口共用同一列表类型：条目 0..unbounded，条目内部整组 choice 1..unbounded，不是每个具名项各 1..unbounded；其中 `MCData-ID-KMSURI` 的 `EntryType` 有具名必需 `uri-entry`，为 `xs:anyURI`。§10.3.2.7 在这两个条目名多印了连字号：`One-to-One-Communication-ListEntry`。这是条文原写与声明的差别，不是别名。文件分发的取消条目也有独立的「§.1 一条或多条、§.3 0..unbounded」，其条目类型的整组 choice 亦为 1..unbounded。局部声明和语义上的缺项分支都不能单独判某整档有效。

本页只读这五处 MO 指向和各自的配置条件，不作可用性或执行判断。两业务 §.6 仍要求符合 Schema，未为此处 KMS URI 另列专门 409。已发布的[按组服务器 URI](mcvideo-mcdata-user-profile-group-server-info.md)另管组字段和初始档 `kms`／`kms-sec` 原写差别；这里不重定义该名字。 [MCPTT 私呼 KMS URI](mcptt-user-profile-private-call-kms-uri.md)不是本页的条件来源。[用户档 XCAP 校验](mcvideo-mcdata-user-profile-xcap-validation.md)另查整档入口。读某次通信还需同一对端、模式和实际使用证据；配置值不是已联系 KMS、验钥、已授权、发送、接收或取消的证明。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-mcdata-user-profile-peer-kms-uri.json)
