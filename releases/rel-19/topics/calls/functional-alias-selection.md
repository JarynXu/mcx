# 功能别名私呼：解析、300与重新邀请

TS24.379 V19.4.0，在网按需、带话权控制private/first-to-answer；不包含转接、转发别名流程。

## 区分目标别名与主叫别名

适用条件：在网带话权的按需私呼，始发客户端。

以功能别名为目标时，目标功能别名放在 `resource-lists`。此时始发客户端须在 `mcpttinfo/mcptt-Params/anyExt` 中把 `call-to-functional-alias-ind` 设为 `true`。步骤 14(c)(ii)(A) 不为非别名目标规定 `false` 或缺项值。

步骤 14(c)(ii)(B) 另规定：始发客户端需要在初始 INVITE 中带一个激活的功能别名时，须在同一 `anyExt` 下把 `functional-alias-URI` 设为所用别名的 URI。这个条件不要求目标也是别名。注 3 指向 §9A.2.1.3，说明客户端从哪里得知为一个 MCPTT ID 激活的功能别名。

以上是 [TS 24.379 V19.4.0 印刷页 417](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=418) 的私呼发起分支；[私呼类型和完整消息体位置](on-demand-private-client-origination-gates.md#私呼类型放在哪个消息体)另查。

依据：§11.1.1.2.1.1 步骤9、14c。

## 首应答客户端填写别名

只看在网带话权的首应答呼叫发起。步骤 15(b)(i) 在目标为功能别名时要求把 `anyExt/call-to-functional-alias-ind` 设为 `true`；目标本身仍在步骤 10 的资源列表里。步骤 15(b)(ii) 单独判断客户端是否需要在初始 INVITE 附带一个激活的功能别名，需要时须把同层的 `functional-alias-URI` 设为所用别名 URI。两项不互为前提。注 6 指向 §9A.2.1.3，说明客户端如何得知为一个 MCPTT ID 激活的别名。本步骤不规定非别名目标的默认值或实际选择结果。

依据：[TS 24.379 V19.4.0 印刷页 419](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=420)。[首应答类型和消息体](on-demand-private-client-origination-gates.md#首应答呼叫的类型和扩展字段)另查。

## 查询已激活者

适用条件：业务流程需要解析功能别名。

向别名所属控制功能PSI发SUBSCRIBE，消息体携带目标别名以查询成功激活者，Expires=0。需要持续通知时，注释允许4294967295；PSI发现算法未规定。

依据：§9A.2.2.2.8。

## 普通私呼先选一个用户

适用条件：控制功能处理private，call-to-functional-alias-ind=true，且此前检查未终止流程。

解析无ID时403+Warning145并停止；否则选一个ID，生成300并停止其余步骤。选择由实现决定；300消息体mcptt-request-uri给选中ID，Contact给会话identity。

依据：§11.1.1.4.2 步骤8a。

## 客户端重新邀请

适用条件：普通private按功能别名发起，客户端收到对应控制功能选定目标的300。

使用300消息体mcptt-request-uri中的选中ID（不是Contact会话identity）构造新initial INVITE的resource-lists，移除call-to-functional-alias-ind，以called-functional-alias-URI保留原目标别名。这是继续发起，不能把300当作接听成功或授权豁免。

依据：§11.1.1.2.1.1 收到300分支。

## FTA不套普通私呼单选链

适用条件：控制功能处理first-to-answer，且call-to-functional-alias-ind=true。

解析无ID同样403+145；有ID则将原资源列表的别名URI记录为called-functional-alias-URI，并邀请解析出的ID(s)，不是先按普通private发送300。

依据：§11.1.1.4.2 步骤12。

## 证据边界

- 别名激活并发、完整SUBSCRIBE事务与解析后的密钥处理未在本页完整核验。
- 300段MIME名缺+xml、FTA步骤12b称private request，保留文本异常，不由此生成完整报文模板。

## 按需继续

- [originating-authorization](originating-authorization.md)
- [first-to-answer-selection](first-to-answer-selection.md)
- [../identity/functional-alias](../identity/functional-alias.md)

[ETSI官方TS24.379 V19.4.0](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf)，印刷页251、252、415、417、421、455、456；仅本版本。
