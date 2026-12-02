# 按需私呼如何发起？首应答和紧急私呼在客户端查什么？

TS 24.379 V19.4.0，Rel-19 Stage 3。在网带话权控制的按需 MCPTT 私呼及首应答呼叫；始发客户端，限 §11.1.1.2.1.1 导语及步骤 1–10、12–13、14(a)–(b)、14(c) 开头及 (i)、(ii)(A)–(D)、15 开头、(a)、(b)(i)–(iii) 及注 6、16–17。

- **起点与请求目标。** 用户请求建立私呼，或客户端接受转接或转发请求：客户端须依 TS 24.229 的 UE 始发会话程序及本节补充要求生成初始 SIP INVITE。Request-URI 须采用服务该 MCPTT 用户的参与 MCPTT 功能的公共业务标识（PSI），不是被叫用户 ID。
- **首应答。** 用户请求首应答时，若用户配置档 `ruleset` 中的 `allow-request-first-to-answer-call` 缺失或为 `false`，客户端须告知用户并退出本规程。这不是普通私呼的通用门槛；`true` 也不保证建呼成功。
- **紧急私呼。** 用户请求紧急私呼，或正在发起私呼且 MCPTT 紧急状态已设置，客户端按 §6.2.8.3.1.1 看授权。获准时，须遵循 §6.2.8.3.2；未获准时，宜告知用户没有发起紧急私呼的权限。步骤 3(b) 没写退出或降为普通私呼，也没写继续发送。

## 初始 INVITE 的身份和业务字段

- **`P-Preferred-Identity` 可省略。** 若带此头，内容是 TS 24.229 所述的公共用户标识（PUI）。
- **Contact 必带两项。** `g.3gpp.mcptt` 和 `g.3gpp.icsi-ref`，后者的值为 MCPTT ICSI。标签按 RFC 3840。
- **Accept-Contact 必带两项要求。** 要求 `g.3gpp.mcptt`，也要求取 MCPTT ICSI 值的 `g.3gpp.icsi-ref`。两项各带 `require` 和 `explicit`，按 RFC 3841。
- **P-Preferred-Service 必带业务标识。** 值为同一 MCPTT ICSI，编码按 TS 24.229，头字段按 RFC 6050。`Preferred` 不表示可省略。

这里的 MCPTT ICSI 指 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。这些是始发客户端生成请求的要求，不证明对端收到了请求或选择了哪条分支。

## 被叫目标放在哪里？

初始 INVITE 的 Request-URI 指向服务主叫的参与功能。被叫目标另放在 `application/resource-lists+xml` 消息体，按 RFC 5366；客户端在建立下面两类呼叫时都须带这个消息体。

| 要建立的呼叫 | 消息体里的目标 |
| --- | --- |
| 私呼（非首应答，步骤 9） | 一名受邀 MCPTT 用户的 MCPTT ID，或要呼叫的一个功能别名。 |
| 首应答呼叫（步骤 10） | 候选 MCPTT 用户的 MCPTT ID 列表，或要呼叫的一个功能别名。 |

每一类呼叫都在对应的两种目标写法中选一种。目标为功能别名时，客户端另按私呼的步骤 14(c)(ii)(A) 或首应答的步骤 15(b)(i) 标明。查[功能别名的处理](functional-alias-selection.md)、[转发触发时目标 ID 从哪里来](forwarding-client-reorigination.md)或[目标人数规则](private-call-procedure-scope-and-first-to-answer-targets.md)。仅凭这个消息体，不能判断谁实际振铃、谁最后接通。

## SDP 和隐式话权

**步骤 12：** 初始 INVITE 须带 SDP offer，按照 TS 24.229 及 §6.2.1 的补充要求，并包含所提议的 media-floor control entity 的媒体流。

**步骤 13：** 需要隐式话权控制时，客户端须遵循 [§6.4 的条件](implicit-floor-request.md)。在这个分支内，用主叫 MCPTT ID 标识的用户配置档中，`ruleset/allow-location-info-when-talking` 为 `true`，且该 INVITE 尚未包含位置信息，客户端就须加上 `application/vnd.3gpp.mcptt-location-info+xml` 消息体，在 `location-info` 根元素下包含 `Report`。

在需要隐式话权控制时，即使不满足这两个位置条件，也仍须遵循 §6.4；也不能反推其他场合禁止携带位置。[无话权控制的私呼](without-floor-control.md)有单独的改写规则。这里不判断媒体是否协商成功、话权是否授予或位置是否实际送达。

## 主叫请求怎样开始私呼

步骤 14(a)–(b) 适用于 MCPTT 用户正在发起私呼。始发客户端按 RFC 5373 在初始 INVITE 写入下表对应的头字段：

| 主叫对被邀客户端的请求 | 须带的头字段 |
| --- | --- |
| 强制自动开始 | `Priv-Answer-Mode: Auto` |
| 未请求强制自动，且请求自动开始 | `Answer-Mode: Auto` |
| 未请求强制自动，且请求手动开始 | `Answer-Mode: Manual` |

这两项步骤未规定没提出模式请求时用哪个头，也未规定其他头字段禁止出现。这里说的是主叫怎么写请求，[被叫怎样选择开始方式](commencement-selection.md)另看接收侧条款。

## 私呼类型放在哪个消息体

步骤 14(c) 要求为私呼的初始 INVITE 加 `application/vnd.3gpp.mcptt-info+xml` 消息体。其中 `mcpttinfo/mcptt-Params/session-type` 取 `private`；同一 `mcptt-Params` 下的 `anyExt` 承载扩展字段。[查两种别名字段的条件](functional-alias-selection.md)：一个指示呼叫目标是功能别名，一个在客户端需要时给出所用激活别名的 URI。被叫目标仍由步骤 9 的 `application/resource-lists+xml` 承载。

### 应用优先级和接收的被叫别名

- 用户请求应用优先级时，客户端须把用户给出的值写入初始 INVITE 的 `mcpttinfo/mcptt-Params/anyExt/user-requested-priority`。步骤 14(c)(ii)(C) 只规定请求值怎么写，不代表优先级已授予。
- 收到的 SIP MESSAGE 在 `application/vnd.3gpp.mcptt-info+xml` 的 `mcpttinfo/mcptt-Params/anyExt` 下已有 `called-functional-alias-URI` 时，客户端须把该值复制到初始 INVITE 同类型消息体的同名、同层字段。步骤 14(c)(ii)(D) 不要求每次起呼都先收到 MESSAGE，也没有规定缺项默认。

## 首应答呼叫的类型和扩展字段

发起首应答呼叫时，步骤 15 要求始发客户端在初始 INVITE 带 `application/vnd.3gpp.mcptt-info+xml` 消息体。其 `mcpttinfo/mcptt-Params` 内，`session-type` 取 `first-to-answer`，同级还带 `anyExt`。[首应答的两项别名条件](functional-alias-selection.md#首应答客户端填写别名)在步骤 15(b)(i)–(ii)；目标列表仍由步骤 10 的资源列表承载。这里不由报文构造判断[服务端最终选择](first-to-answer-selection.md)。

步骤 15(b)(iii) 还有一个独立条件：首应答用户请求了应用优先级时，客户端须把用户给出的值写入 `mcpttinfo/mcptt-Params/anyExt/user-requested-priority`。这是请求值，不是已经授予的优先级。

## 检查紧急状态，再发送 INVITE

步骤 16：紧急私呼状态为 `MEPC 2: emergency-pc-requested` 或 `MEPC 3: emergency-pc-granted`，或者该私呼的紧急私呼优先级状态为 `MEPP 2: in-progress`。任一项成立，客户端都须遵循 §6.2.8.3.3。本节这里只交代何时转入该程序。

步骤 17：客户端走到发送步骤时，须按 TS 24.229 把 SIP INVITE 发向 MCPTT 服务器。不要求上面的紧急状态成立。发出请求不表示收到响应或建呼。

不展开转接或转发过程、服务端首应答选择、紧急程序细节或后续信令；不推断实际送达或建呼结果。 查[规程范围与目标人数](private-call-procedure-scope-and-first-to-answer-targets.md)、[服务端首应答选择](first-to-answer-selection.md)或[转发引发的客户端重发起](forwarding-client-reorigination.md)，各按其条件读。

收到对初始 INVITE 的响应后，[183 的进度提示和 200 OK 的媒体面动作](on-demand-private-client-invite-progress-and-media.md)另查。

依据：[TS 24.379 V19.4.0 §11.1.1.2.1.1 导语、步骤 1–10、12–13、14(a)–(b)、14(c) 开头及 (i)、(ii)(A)–(D)、15 开头、(a)、(b)(i)–(iii) 及注 6、16–17，印刷页 415–420](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=416)。
