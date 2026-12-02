# 在网按需私呼：被叫客户端的拒绝、应答和取消

TS24.379 V19.4.0 §11.1.1.2.1.2，带话权控制的在网按需私呼及明确标示的 first-to-answer 分支。本页以被叫客户端为主，另标出注 1 的参与 MCPTT 功能选择；不覆盖完整服务器授权或 SIP 核心流程。

## 先处理资源和准入拒绝

适用条件：被叫收到初始 SIP INVITE。

客户端已占用另一会话且同时会话数超过私呼上限 MaxCall、资源不足，或有本规范范围外的原因时，可以拒绝。并发等于 MaxCall 不满足第一项；若没有上述原因，继续执行后续步骤。

若客户端在步骤 1 已拒绝，客户端须向参与 MCPTT 功能回复：按所引 TS 24.229 选用适当的拒绝码，并按 §4.4.2 带警告文本；若用户按 allow-failure-restriction 获准限制失败原因，也可选择回复不带警告文本的 SIP 480。回复后跳过本条款余下步骤。

初始 INVITE 含 application/vnd.3gpp.mcptt-info+xml 消息体，其中 emergency-ind 为 true。 参与 MCPTT 功能可以选择接受该请求。这是注 1 对服务器角色的说明，不是被叫客户端必须接受或撤销拒绝的规则。

依据：[§11.1.1.2.1.2 步骤 1–2、注 1，印刷页 422](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=423)。

## 紧急私呼的显示与 MEPP 状态

被叫客户端处理初始 SIP INVITE 并到达步骤 3；application/vnd.3gpp.mcptt-info+xml 消息体中的 mcpttinfo/mcptt-Params/emergency-ind 为 true。

客户端应向用户显示这是 MCPTT 紧急私呼，并显示该消息体的 mcptt-calling-user-id 所载发起人 MCPTT ID。 `alert-ind` 为 `true` 时，客户端应向 MCPTT 用户显示紧急告警的提示和相关信息。

会话以 session-type 为 first-to-answer 建立时，客户端须先暂存当前 MEPP 状态。只要满足步骤 3 入口条件，客户端就须将本私呼的 MEPP 设为 MEPP 2: in-progress，不限首应答。置位不等于接通。 注 2 解释暂存的原因：被叫可能不是最终选中的首应答端，因此需要能恢复原状态。具体取消条件见本页后文，不能把暂存当作已恢复。

依据：[§11.1.1.2.1.2 步骤 3、注 2，印刷页 422](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=423)。

## 收到MIKEY时先验证，失败不能继续应答

适用条件：SDP的a=key-mgmt携带MIKEY-SAKKE I_MESSAGE。

取发起用户身份、转换UID并验签。认证失败须返回488和Warning136；验签成功才解封PCK并取PCK-ID。共享密钥是保护前提，不等于被叫已接受业务。

依据：§11.1.1.2.1.2 步骤4。

## 被叫可以显示哪些来呼信息

这里是步骤 6、7、7A–7C 的可选动作。不要把这些提示与步骤 3 的紧急私呼显示建议混为一谈。

- 客户端可检查 `Resource-Priority`。有该头字段时，可按所引 TS 24.229 作进一步处理；本规范不定义那些处理。
- 客户端可显示邀请方的 MCPTT ID。若提供了邀请方的功能别名，也可显示别名。
- 若提供 `forwarding-immediate-list`、`forwarding-other-list` 里的信息，客户端可据此显示转发历史。本条未规定缺项处理、列表顺序或两张表必须同时存在。
- 若初始 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 消息体含 `remotely-initiated-call-request-ind`，客户端可提示此次来呼源于远程发起呼叫请求。步骤 7C 没有写该元素的取值条件；不从提示推出接通或媒体状态。

依据：[§11.1.1.2.1.2 步骤 6、7、7A–7C，印刷页 423](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=424)。

## first-to-answer有单独忙和未答规则

适用条件：session-type为first-to-answer。

通知用户且不得转发此呼叫。用户正忙于其他通话时返回486并停止；在客户端实现决定的时限内未答时返回480并停止，不能捏造统一秒数。

依据：§11.1.1.2.1.2 步骤8。

## 手动应答区分拒绝、转发与振铃

适用条件：已按模式规则进入手动私呼过程。

用户拒绝为480+Warning110；请求手动转发为480+Warning175，随后转入转发流程；这两支均停止本节后续处理。其余生成180；发送最终200时遵循自动模式所用的200构造规则，含会话计时器和SDP等要求。180不证明呼叫已完成。

依据：§6.2.3.2.1; 6.2.3.1.1。

## 最终应答前取消分别响应两个请求

适用条件：已有对话，收到取消该INVITE的CANCEL，且尚未向INVITE发送200。

向CANCEL回复200，向INVITE回复487；若此前保存了临时MEPP状态则恢复并丢弃临时值。不能将CANCEL的200当作INVITE被接受。

若会话是 `first-to-answer`，客户端还可向 MCPTT 用户提示呼叫已取消。对两个请求的响应义务不取决于是否提示。

依据：[§11.1.1.2.1.2 CANCEL 分支，印刷页 424](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=425)。

## 已建立对话收到 BYE

若会话是 `first-to-answer`，步骤 1(a) 才检查指定释放原因。BYE 含 application/vnd.3gpp.mcptt-info+xml 消息体，其中 mcpttinfo/mcptt-Params/release-reason 为 not selected for call 或 authentication of the MIKEY-SAKE I_MESSAGE failed。 步骤 3(b) 确实暂存过 MEPP 时，客户端须恢复到此前暂存的 MEPP 值。BYE 这一步没有重复规定丢弃暂存值。

步骤 1(b) 与 1(a) 同级，首应答的客户端可通知用户呼叫已释放；不能把恢复状态的原因和暂存条件套给通知。所有进入此 BYE 分支的客户端都须遵循 §11.1.4.2。

注 6 说明了首应答清理场景：服务器已与另一客户端建立私呼，需要取消或释放其余客户端的对话。这不是其他 BYE 场景的前置条件。

依据：[§11.1.1.2.1.2 BYE 分支及注 6，印刷页 424–425](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=425)。

## 证据边界

- Answer-Mode和Priv-Answer-Mode的模式选择另见 commencement-selection；不能从发送方请求自动接听推断任意呼叫均被接受。
- 未核 TS24.229、TS24.380 的完整依赖与全部转发/转接流程；不构造完整消息模板。
- MaxCall及失败原因限制的配置文档未新增核验；first-to-answer的密钥生成特殊分支未完整收录。

## 按需继续

- [commencement-selection](commencement-selection.md)
- [../security/private-key-distribution](../security/private-key-distribution.md)
- [../identity/service-authorization](../identity/service-authorization.md)
- [../interworking/private-manual](../interworking/private-manual.md)

[ETSI 官方 TS24.379 V19.4.0](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf)，印刷页71、72、422、423、424、425；仅本版本。

前置授权见[主叫参与功能](originating-authorization.md)与[被叫参与功能](terminating-authorization.md)；跨节点200含义见[控制功能响应](control-routing-results.md)。这些是各自角色的条件，不能合并成只看状态码的判断。

- [callback-confirmation](callback-confirmation.md)
