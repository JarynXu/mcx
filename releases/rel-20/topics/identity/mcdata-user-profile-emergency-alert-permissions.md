# MCData 用户档：激活、取消紧急告警与任意用户取消权限

**激活和取消各有授权；取消任意用户设备上的在网告警，另查第三项。** 普通取消表只说“取消紧急告警”，没写只可取消自己的，也没给它与第三项的组合规则。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3，MCData 用户配置档 §10.3.2。

| 用户档动作 | `true` 授权什么 | `false` | §10.3.2.7 取值表 |
| --- | --- | --- | --- |
| `allow-activate-emergency-alert` | 该用户获准激活一个紧急告警。 | 用户不获准做该项激活。 | 10.3.2.7-11 |
| `allow-cancel-emergency-alert` | 该用户获准取消一个紧急告警。表没加“自己的”或“在网”的限定。 | 用户不获准做该项取消。 | 10.3.2.7-12 |
| `allow-cancel-emergency-alert-any-user` | 该用户获准取消任一用户的任一 MCData UE 上的任一**在网**紧急告警。原句“任一用户”不只指他人。 | 用户不获准在这项“任一用户、任一设备、在网告警”的范围内取消。 | 10.3.2.7-13 |

三张表的接收方都是**为这个 MCData 用户执行始发参与功能的 MCData 服务器**。这是动作发起者一侧的授权说明，不是让告警对应用户的终接参与功能负责，三个 `false` 行说的是不获准，没写服务器必须发拒绝，也没给错误码。

例如，取消目标是 B 用户的某个在网 MCData 设备，表 10.3.2.7-13 明说这样的目标范围。若同时看到普通取消 `false`、任意用户取消 `true`，保留两张表各自的授权说明。这里没写检查顺序、优先级或哪个值覆盖哪个，也不能据此断定该设备的告警现已取消。表 10.3.2.7-11 的激活许可不替代任何取消许可。

## 查动作设在哪里，没设又怎么读

三项均列于 `ruleset/rule/actions` 下，是直接子项。§10.3.2.1 第 11(b)(xi)、(xii)、(xiii) 项依次列激活、取消、任意用户取消；不在 `OnNetwork/anyExt`，也不是功能别名或组配置条目。§10.3.2.3 分别在 MCData 用户档命名空间全局声明为 `xs:boolean`，没有 `default` 或 `fixed`。三张表只列 `true`、`false`，未规定缺项的取值。确认缺项与已配 `false` 不同；配置只读了一部分时，也不能断定缺项。§10.3.2.6 有通用 Schema 校验，未为这三项列专用 409。

## 外部流程和 MO 查哪里

三张表均指向 TS 24.282 [25] 的相应过程。TS 24.484 本版将激活、取消分别对应到所引 TS 24.483 [4] 的 `AllowedActivateAlert`（§10.2.41）、`AllowedCancelAlert`（§10.2.42）。对第三项，本版明说它不出现在所引 **MCData 用户配置管理对象**中；这是指该对象，不是“整个 TS 24.483 不存在任何相关机制”。这里只定位引用，未核外部过程或 MO 正文。

[组业务与组告警的目的选择](mcvideo-mcdata-user-profile-group-emergency-destination.md)和[紧急一对一通信与私有告警目的](mcvideo-mcdata-user-profile-private-emergency-destination.md)另查目标；不能拿目的字段代替这里的动作权限。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcdata-user-profile-emergency-alert-permissions.json)
