# 紧急私呼和一对一通信：用户档里的两项权限

**字段同名，许可不完全相同。** MCData 一项权限管两件事：发起紧急一对一通信，或升级已有的普通优先级一对一通信。将紧急通信降为普通优先级，要查另一项。MCPTT、MCVideo 各有两张表，只写**请求紧急私呼**和**取消这通私呼的紧急优先级**。取消优先级不是挂断。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。以下读取该用户适用的业务用户档。表中的 `true` 表示获准做该格所列动作；`false` 表示不获准。

| 业务 | `allow-emergency-private-call` | `allow-cancel-private-emergency-call` |
| --- | --- | --- |
| MCPTT | 请求紧急私呼。表 8.3.2.7-13。 | 取消紧急私呼中的紧急优先级。表 8.3.2.7-15。 |
| MCVideo | 请求紧急私呼。表 9.3.2.7-12。 | 取消紧急私呼中的紧急优先级。表 9.3.2.7-14。 |
| MCData | 发起紧急一对一通信，**或升级**普通优先级的一对一通信；`false` 对两种操作都表示不获准。表 10.3.2.7-24。 | 将紧急一对一通信降为普通优先级的一对一通信。表 10.3.2.7-25。 |

MCPTT、MCVideo 的四张表都把许可指示给**为该用户执行本业务始发参与功能的服务器**。MCData 两表只写用户获准或不获准，未指定服务器角色。不要把 MCData 的升级动作补进另两种业务的用户档释义；也不能据此判它们不支持升级。要查 MCPTT 带话权私呼的业务能力，另读[紧急私呼状态的 Stage 1 要求](../calls/emergency-private-call-state.md)。

例如，MCData 用户想升级已有的普通优先级一对一通信，不必去找“取消紧急优先级”的字段。先查发起／升级一项。即使配为 `true`，也只知道这项许可；实际升级是否成功、怎样确认，要看对应过程和此次通信的证据。后续降级的许可不能从前一项推出。

## 两个字段放在哪里？

| 业务 | 用户档层次 | §.1 中的项目 |
| --- | --- | --- |
| MCPTT、MCVideo | `ruleset/rule/actions` 直接子元素 | §8.3.2.1、§9.3.2.1 的 11(b) xiii、xv |
| MCData | `ruleset/rule/actions/anyExt` 的子元素 | §10.3.2.1 的 11(b)(xx) I、J |

三份 §.3 均将这两个字段全局声明为 `xs:boolean`，不带 `default` 或 `fixed`。六张表未给缺项的默认，也未给出两项许可的组合规则。缺项不等于明写 `false`。

## 对应哪个管理对象和过程？

| 业务 | 本版表前所引 TS 24.483 [4]（按两字段顺序） | 两表所指的过程 |
| --- | --- | --- |
| MCPTT | §5.2.27 `Authorised`；§5.2.28 `CancelPriority` | TS 24.379 [9] |
| MCVideo | §13.2.38P `Authorised`；§13.2.38Q `CancelPriority` | TS 24.281 [28] |
| MCData | §10.2.42A `AllowedEmergencyPrivateCall`；§10.2.42B `AllowedCancelEmergencyPrivateCall` | TS 24.282 [25] |

这里仅定位这些引用。六张表没有规定拒绝报文或状态码。 [MCPTT 紧急私呼与告警的目的](mcptt-user-profile-private-emergency-destination.md)和 [MCVideo、MCData 紧急私用的目的](mcvideo-mcdata-user-profile-private-emergency-destination.md)另查接收方。降级或取消紧急优先级不等于撤销告警或取消用户的紧急状态。[私呼发起与受邀参加](mcvideo-user-profile-private-call-origin-and-participation.md)和[私呼媒体保护](mcptt-mcvideo-user-profile-private-call-media-protection.md)也各有独立许可。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](user-profile-private-emergency-action-permissions.json)
