# MCVideo 与 MCData 用户档：XCAP 身份、文件名与预选校验

**先分用户、档索引和档名。** XCAP 的用户目录对应本业务的 ID，`INDEX` 指目录下的一份档，`ProfileName` 是档名字段。查错误时还要分清三个条件：根的 `XUI-URI` 不同、文件名不符合命名句、同一用户目录下出现重复预选。三者都有 409，不能仅凭状态码判是哪一种。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。MCVideo §9.3、MCData §10.3 的用户档。OMA、RFC 和其他 3GPP 规范只作本版参考定位，不用于补运行流程。

## URL 中哪个位置识别用户，哪个位置识别档？

§9.3.1、§10.3.1 均以用户已认证为前提。各用本业务 MCVideo ID 或 MCData ID 定 XCAP 用户，档保存在 users 树的该用户目录（XDM collections）。AUID 分别是 `org.3gpp.mcvideo.user-profile` 和 `org.3gpp.mcdata.user-profile`（各 §.2.2）。客户端访问模板原写：

- MCVideo §9.3.1A：`CMSXCAPROOTURI/org.3gpp.mcvideo.user-profile/users/sip:MCVIDEOID/mcvideo-user-profile-INDEX.xml`
- MCData §10.3.1A：`CMSXCAPROOTURI/org.3gpp.mcdata.user-profile/users/sip:MCDATAID/mcdata-user-profile-INDEX.xml`

`INDEX` 是该档索引，`user-profile-index` 区分集合中哪一份档。两份 §.2.1 都要求各自根带 `XUI-URI` 与 `user-profile-index`；§.2.3 分别声明必需 `xs:anyURI` 和 `xs:unsignedByte`。档名与 `ProfileName` 值匹配是 §.1 的句子，§.2.1 仍把这个元素写成可选，§.2.7 说明其 `token` 值是档名。名字与索引不是同一个字段；不补省略时的值，也不创造专用于 `ProfileName` 的 409。

## XUI 不合与文件名不合要看哪两句？

- **XUI**：各 §.2.6 比较同一业务同一目标档根的 `XUI-URI` 值与 Document URI 的 **XUI 值**，不是与整条 URI、档索引或展示名比较；该句未给 URI 规范化算法。不等时 XDMS 须返回 HTTP 409 Conflict 并含 XCAP `constraint-failure`；若有 `phrase`，建议写 `Wrong User Profile URI`。
- **文件名**：各 §.2.6 的命名句与诊断自身、§.1A 的访问模板及 §.2.8 的例子不是同一写法。以下四个位置各保原印：

| 字面所在处 | MCVideo | MCData |
| --- | --- | --- |
| §.2.6 命名句 | `mcvideouserprofile<profileindex>.xml` | `mcdatauserprofile<profileindex>.xml` |
| §.2.6 建议诊断中的格式 | `mcvideo-user-profile-<profile-index>.xml` | `mcdata-user-profile-<profile-index>.xml` |
| §.1A 访问模板的末段 | `mcvideo-user-profile-INDEX.xml` | `mcdata-user-profile-INDEX.xml` |
| §.2.8 的索引 9 示例 | `mcvideo-user-profile-9.xml` | `mcdata-user-profile-9.xml` |

文件名不符合各自 §.2.6 该命名约束时，XDMS 同样须返回 HTTP 409 Conflict 和 `constraint-failure`。若有 `phrase`，建议用该段文档名不符合格式的诊断，其中的连字符格式如表。不要据本版这些差异认定某一种实现必接受或拒绝、两个名字是别名，或有固定校验先后。根值或实际所比 XUI 不明、只看见 409，也不能证明某一分支。

## 预选看元素是否出现，不看布尔值

`Pre-selected-indication` 是各自根的可选元素（§.2.1）。Schema 的具名类型分别是 `mcvideoup:emptyType` 和 `mcdataup:emptyType`，各自定义为空的复杂类型。根的 1..unbounded choice 是整组选项的出现次数，不是为该标记单列的范围；MCData §10.3.2.7 却印 `mcdataup:empty Type`，不另立第二类型。§.2.7 说看元素的**出现**，出现表示该档被指定为预选；不是填 true 或 false，不是启用 Status，也不证明终端实际选用。局部空类型不决定任意完整档能否接纳。

- **同一用户目录已知只有一份档**：§.2.6 允许省略标记，§.2.7 说已确认未标记时该档默认预选。即使目录确知唯一，片段未见标记、标记状态未知也不等于已确认省略。
- **同目录有多份**：§.2.6 原写只有一份档应含标记；§.2.7 未标记的该档不是被指定的预选。不能把“眼下只看见一份”当成目录已知唯一，也不据多份都未见标记推选第一档或专门错误。

## 重复预选的错误用哪一份档的名字？

在同一业务、同一用户目录的多份档语境，另一个带标记档已存在时，§.2.6 写 XDMS 须返回 HTTP 409 Conflict，含 XCAP `constraint-failure`。判断重复要核对已存在的带标档与所讨论的另一份带标档；一份已有带标档不证明发生了第二笔写入或任意未带标更新会拒绝。

有 `phrase` 时，建议以 `Pre-selected User Profile Indication already exists in:` 加**已有带标记档**的档名内容，不是新档名或索引。诊断在原文印 `<Profile-Name>`，结构、Schema 和 §.2.7 对档名字段写 `<ProfileName>`。保留两个地方的字面，不引入第二字段、缺省回显、原子切换、并发次序或实际终端选用。

[MCPTT 用户档校验](mcptt-user-profile-xcap-validation.md)另有自己的条款。[初始档](initial-ue-config-xcap.md)、[业务配置校验](mcvideo-mcdata-service-config-validation.md)、[UE／服务器配置格式](mcvideo-mcdata-ue-server-config-formats.md)和[组服务器 URI](mcvideo-mcdata-user-profile-group-server-info.md)不是这两个业务的用户档校验分支。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-mcdata-user-profile-xcap-validation.json)
