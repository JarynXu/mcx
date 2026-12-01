# 动态重组：谁有权发送请求，哪一方读取这项授权？

看**发请求的用户在对应业务里的用户档**。MCPTT、MCVideo、MCData 都用 `allow-regroup`，但一个业务里的许可不代替另一个业务的。它回答“这个用户在本地有没有权**发出动态重组请求**”，不回答“重组做成了吗”。

| 适用规则里的值 | 值表指示哪一方 | 告诉它什么 |
| --- | --- | --- |
| `true` | 为该用户执行**始发参与功能**（originating participating function）的本业务服务器 | 该用户在本地获准发送动态重组请求。 |
| `false` | 为该用户执行**参与功能**（participating function）的本业务服务器 | 该用户没有发送该请求的本地授权。 |

三张表在 `false` 行都没有写“始发”，也没有写“终结”。不要给这一行补方向，或把它解释成服务器必须发某种拒绝响应。即便配置为 `true`，也不能据此判断请求是否已发、是否获批、哪些组被重组、成员归属是否改变。

## 到哪里查

三种用户档都允许在 `ruleset/rule/actions` 下直接写 `allow-regroup`，不用放进 `anyExt`。下列“结构项”定位各业务的第 11(b) 项；“取值表”给出上面的两行。最后一列是表前说明指往 **TS 24.483 [4]** 的管理对象，不是请求程序。

| 用户档 | 结构项 | TS 24.484 V20.1.0 取值表 | TS 24.483 的 `AllowedRegroup` |
| --- | --- | --- | --- |
| MCPTT | §8.3.2.1，11(b)(xxviii) | 8.3.2.7-28 | §5.2.48D |
| MCVideo | §9.3.2.1，11(b)(xxvii) | 9.3.2.7-26 | §13.2.68 |
| MCData | §10.3.2.1，11(b)(viii) | 10.3.2.7-8 | §10.2.94 |

**没写这个字段怎么办？** §8.3.2.3、§9.3.2.3、§10.3.2.3 都把它声明为 `xs:boolean`，没有 `default` 或 `fixed`；三张表也没有给出缺项值。确认规则里没有这项，只能说这几处原文没有替它给值，不能按 `false` 处理。**请求怎么发？** 三张表都指向 **TS 24.481 [5]**；本条没有据此补写消息或审批流程。

如果问题是[查询指定用户归属的组、请求变更或建议 MCData 组归属](mcdata-user-profile-affiliation-request-permissions.md)，或[请求创建广播组](user-profile-broadcast-group-creation-requests.md)，查各自字段，不用动态重组授权代答。MCPTT 私呼来话字段的导语也印了表 28；它的实际取值见[私呼来话表 48](mcptt-user-profile-private-call-any-peer.md)，不要套用到重组上。

若要查重组形成后[临时组由谁管理、何时解散](../groups/dynamic-regrouping-temporary-group-management.md)，查 TS 22.280 的在网业务要求，不用用户档值推断。要查[按用户重组的建组和自动名单更新](../groups/user-regroup-formation-and-member-list-updates.md)，见同一标准 §6.6.4。

依据：[3GPP TS 24.484 V20.1.0（Release 20，Stage 3）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源记录](../../sources.json) · [结构化记录](user-profile-dynamic-regroup-request-permission.json)
