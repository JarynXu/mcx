# MCPTT 与 MCVideo 用户档：临时组紧急告警的四项权限

**能发告警，不等于能取消告警，也不等于能用告警的临时组建呼。** 先确定是 MCPTT 还是 MCVideo，再按用户要做的事查表。两业务各读自己的用户档。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。每行的 `true` 表示该用户获准做这一行的事，`false` 表示该用户不获准。表中所列功能是为该用户执行相应业务功能的服务器收到指示时所承担的角色。

| 用户要做的事 | 用户档字段 | 指示给谁 | MCPTT 表 / MCVideo 表 |
| --- | --- | --- | --- |
| 激活临时组紧急告警 | `allow-activate-adhoc-group-emergency-alert` | 始发参与功能 | 8.3.2.7-57 / 9.3.2.7-38 |
| 取消临时组紧急告警 | `allow-cancel-adhoc-group-emergency-alert` | 始发参与功能 | 8.3.2.7-58 / 9.3.2.7-39 |
| 接收临时组紧急告警的参加者信息 | `allow-to-recv-adhoc-group-emergency-alert-participants-info` | 终接参与功能 | 8.3.2.7-59 / 9.3.2.7-40 |
| 用该临时组紧急告警所用的临时组建立组呼 | `allow-to-setup-adhoc-group-call-using-emergency-alert-adhoc-group` | 始发参与功能 | 8.3.2.7-60 / 9.3.2.7-41 |

例如，第一行为 `true`、第二行为 `false`，该用户获准激活告警，不获准取消告警。即使第二行也为 `true`，这条表仍没有回答用户能取消哪些告警：不能从这里判断只限自己发出的告警，也不能断言可以取消任意他人的告警。

第三行管**告警**的参加者信息，不是组呼的参加者信息。第四行管用户能否拿**告警所用的组**建呼，不规定谁创建了这个组，不指定建成的呼叫必为紧急呼叫，也不表示激活告警后就自动建呼。这里不决定告警送到哪个组。若问题是[临时组呼的发起、受邀参与或呼叫参加者信息](mcptt-mcvideo-user-profile-adhoc-group-call-permissions.md)，[MCData 的通用紧急告警权限](mcdata-user-profile-emergency-alert-permissions.md)，或[MCVideo 与 MCData 用户档的组紧急目的地](mcvideo-mcdata-user-profile-group-emergency-destination.md)，分别查相应的配置。

## 字段找不到时怎么判断？

- **提纲：** 这四项列在 `ruleset/rule/actions/anyExt`。MCPTT §8.3.2.1 第 11(b)(xxxviii) 项 W、X、Y、Z；MCVideo §9.3.2.1 第 11(b)(xxxiv) 项 L、M、N、O。不在 `OnNetwork` 或 `OffNetwork` 块里，放置位置不能说明实际网络模式。
- **Schema：** §§8.3.2.3、9.3.2.3 在各自的业务命名空间全局声明这四个 `xs:boolean`，没有 `default` 或 `fixed`。`anyExtType` 允许零到多个通配子元素（`processContents="lax"`）。八张取值表都没给缺项默认；看见 `anyExt`、找不到字段或看见其他业务的同名字段，都不能代替本档的明确取值。
- **写档：** §§8.3.2.6、9.3.2.6 要求整档符合对应 Schema，对另列的约束才指定各自的 HTTP 409 条件。这里没有四项专属的 409 或错误短语，HTTP 写档结果也不代表呼叫或告警的 SIP 结果。

MCPTT 表外引 TS 24.379 [9]，MCVideo 表外引 TS 24.281 [28]。这里核的是 TS 24.484 的授权配置。是否激活、取消、实际收到信息或完成建呼，需要相应程序或现场证据；这八张表不能单独回答。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-mcvideo-user-profile-adhoc-group-emergency-alert-permissions.json)
