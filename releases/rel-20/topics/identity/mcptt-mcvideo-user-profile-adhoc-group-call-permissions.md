# MCPTT 与 MCVideo 用户档：临时组呼的六项权限

**先问用户要做什么，再找负责读这项授权的服务器功能。** 同一个人在临时组呼中，发起呼叫、受邀参加、接收参加者信息、修改参加者信息，查的是不同字段。尤其容易读反的是**受邀参加**：MCPTT 和 MCVideo 的表都把这条指示给始发参与功能，不是终接参与功能。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3，MCPTT §8.3.2.7、MCVideo §9.3.2.7。选定用户的业务档后查下表。每行的 `true` 表示**该用户获准做这一行的事**，`false` 表示**不获准做这一行的事**。指示对象是为该用户执行所列本业务功能的服务器。

| 用户要做的事 | 用户档字段 | 指示给谁 | MCPTT 表 / MCVideo 表 |
| --- | --- | --- | --- |
| 请求一通临时组呼 | `allow-adhoc-group-call` | 始发参与功能 | 8.3.2.7-61 / 9.3.2.7-42 |
| 参加自己受邀的临时组呼 | `allow-adhoc-group-call-participation` | 始发参与功能 | 8.3.2.7-62 / 9.3.2.7-43 |
| 请求紧急（emergency）临时组呼 | `allow-emergency-adhoc-group-call` | 始发参与功能 | 8.3.2.7-63 / 9.3.2.7-44 |
| 请求紧迫危险（imminent peril）临时组呼 | `allow-imminent-peril-adhoc-group-call` | 始发参与功能 | 8.3.2.7-64 / 9.3.2.7-45 |
| 接收临时组呼的参加者信息 | `allow-to-recv-adhoc-group-call-participants-info` | 终接参与功能 | 8.3.2.7-65 / 9.3.2.7-46 |
| 修改临时组呼的参加者信息 | `allow-to-modify-adhoc-group-call-participants-info` | 控制功能 | 8.3.2.7-66 / 9.3.2.7-47 |

**例：** 用户档允许接收参加者信息，却不允许修改。终接参与功能得到的是“该用户可接收”，控制功能得到的是“该用户不可修改”。这两个值不能回答用户能否参加呼叫，受邀参与要另读第二行；也不能证明服务器已发出信息或用户已经收到。修改的是**参加者信息**，不能直接当作增删组成员、移出参会人或改变媒体的命令。

## 发起呼叫，还是操作告警？

第一行只写“请求一通临时组呼”，没有限定为“非紧急”。第三、四行分别针对两种具名呼叫。若第一行为 `false`、第三行为 `true`，可以分别报告两项值；这几张表没有规定组合优先级，不能断言服务器最终放行还是拒绝。

相邻的 MCPTT 表 8.3.2.7-57 至 -60、MCVideo 表 9.3.2.7-38 至 -41 另管四件事：激活紧急告警、取消告警、接收**告警**参加者信息、使用**告警的临时组**建立呼叫。不要把紧急呼叫权限当作告警权限，或据它决定用哪个组建呼。多方同时讲话是[另一项 MCPTT 配置](mcptt-on-network-adhoc-multi-talker-config.md)；[私呼媒体保护](mcptt-mcvideo-user-profile-private-call-media-protection.md)也不在六项之内。

## XML 怎么查？缺项怎么算？

- **提纲：** 两份用户档均把六项列在 `ruleset/rule/actions/anyExt`，不是 `OnNetwork` 或 `OffNetwork` 的子项。MCPTT §8.3.2.1 第 11(b)(xxxviii) 项的 R–V、AA；MCVideo §9.3.2.1 第 11(b)(xxxiv) 项的 G–K、P。XML 的层次本身不说明某次通信的网络模式。
- **Schema：** §§8.3.2.3、9.3.2.3 在两个业务各自的命名空间将这六个字段全局声明为 `xs:boolean`，没有 `default` 或 `fixed`。各自的 `anyExtType` 用允许零到多个元素的 `xs:any`，`processContents="lax"`。找到 `anyExt` 不等于六项都在；没有字段也不能按 `false` 处理。这十二张表都没有给缺项指定默认值。
- **写档与呼叫分开：** §§8.3.2.6、9.3.2.6 要求整份用户档符合本业务 Schema，另对 根元素的 `XUI-URI` 属性值与文档 URI 中的 XUI 不一致等条件规定 XDMS 返回 HTTP 409。这里没有六项权限专属的 409 或错误短语；用户没有某项呼叫权限也不是写档失败。

TS 24.484 的两组取值表分别外引 TS 24.379 [9]（MCPTT）、TS 24.281 [28]（MCVideo）的呼叫程序。这里只核了用户档正文，不能据这些表给出 SIP 请求、响应码、实际参会结果或媒体状态。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-mcvideo-user-profile-adhoc-group-call-permissions.json)
