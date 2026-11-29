# MCPTT 用户获准请求私呼回叫，也能撤回请求吗？

不一定。甲请乙方便时给甲回电，是**请求回叫**；甲要撤回这个请求，是**取消回叫请求**。查甲的 MCPTT 用户配置档，两件事看两个字段：

| 要判断的权限 | 规则中的字段 | 显式值的含义 |
| --- | --- | --- |
| 提出私呼回叫请求 | `allow-request-private-call-call-back`（表 38） | `true`：该用户获准请求；`false`：未获准请求 |
| 撤回私呼回叫请求 | `allow-cancel-private-call-call-back`（表 39） | 按表题和两行对照，`true`：该用户获准撤回；`false`：未获准撤回 |

例如，甲的第一项为 `true`、第二项为 `false`，甲获准发请求，但未获准撤回。若第二项没写，第一项的值不能补给它。撤回请求不是取消一通尚未建立的私呼，也不是把正在通的电话挂掉。要查收件人应得到什么提示，看 [Stage 1 的回叫要求](../calls/private-call-callback-request.md)；要查取消原呼叫，看[建立前取消与通话中挂断](../calls/private-call-user-termination.md)。

**为什么表 39 的英文看起来有三个动作？** 表前写 `<allow-cancel-private-call-call-back >`（右尖括号前有空格）；表题、§8.3.2.1 的字段和 §8.3.2.3 的元素名都没有这个尾空格。`true` 行写作 “cancel a private call call-back cancel”，比对应的 `false` 行多一个 `cancel`。这里按字段名、表题和 `false` 行把它读作“获准撤回回叫请求”。这是上下文解读，不是标准另定义了“取消撤回”。

**字段位置、缺项和引用。** §8.3.2.1 第 11(b)(xxxviii) 项将两字段列为 `ruleset/rule/actions/anyExt` 的可选 A、B 项。§8.3.2.3 分别声明为全局 `xs:boolean`，都没有 `default` 或 `fixed`；表 38、39 没有缺项行，因此不能据此把未写判成准许或拒绝。表前分别指向 TS 24.483 [4] 的管理对象 `AllowedCallBackRequest`（§5.2.48P）和 `AllowedCallBackCancelRequest`（§5.2.48Q）。取值行指向 TS 24.379 [9] 的呼叫程序；这两表没有指定某个服务器功能、具体消息或拒绝码。

依据：[3GPP TS 24.484 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，Release 20，Stage 3，§8.3.2.1、§8.3.2.3、§8.3.2.7 表 8.3.2.7-38、8.3.2.7-39 · [来源记录](../../sources.json) · [结构化记录](mcptt-user-profile-private-call-callback-permissions.json)
