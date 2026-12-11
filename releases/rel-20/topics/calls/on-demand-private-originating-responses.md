# 按需私呼发出 INVITE 后，183、200、300 和带转发警告的 480 分别怎么处理？

183 只表示会话正在建立；300 要按响应给出的用户重发初始 INVITE；带指定警告的 480 触发等待转发 MESSAGE。收到 200 OK 时，哪些必须通知、哪些只供显示，也要分清。

**适用范围：** Rel‑20，TS 24.379 V20.1.0，Stage 3。在网、按需建呼、有话权控制；角色为发起侧 MCPTT 客户端。

### 183：可提示进展

**条件：** 收到该 INVITE 的 183 Session Progress。

发起客户端可向邀请方用户提示建呼进展。该步骤没有把 183 当成已接通的通知。

### 200：媒体面交互与建呼成功通知

**条件：** 收到该 INVITE 的 200 OK。

客户端须按 TS 24.380 与媒体面交互；若后续适用的先接先通 `I_MESSAGE` 验证失败，按失败分支释放并跳过余下步骤。凡继续本流程的客户端都须通知用户呼叫已建立。若紧急私呼状态为 MEPC 2 或 3，在通知前还须执行 §6.2.8.3.4。无需先收到 `P-Answer-State` 才能作建呼成功通知。

### 200：P-Answer-State 和被叫标识都是可选显示

**条件：** 已到达 200 OK 的用户通知步骤，未走验签失败退出分支。

收到 `P-Answer-State` 头时，可告知用户 Unconfirmed 或 Confirmed。仅当原 INVITE 为先接先通且 200 OK 的 mcptt-info 的 `mcpttinfo/mcptt-Params` 带 `mcptt-called-party-id` 时，可显示该值。两者都不是强制显示，且都不能替代安全分支的验签。

### 300：资源清单改用响应给的用户 ID，仍保留原被叫别名

**条件：** 收到该 INVITE 的 300 Multiple Choices。

按本条及 TS 24.229 重新生成初始 INVITE：从响应的 mcptt-info 消息体取 `mcptt-request-uri` 中的 MCPTT ID 作被邀用户，在新请求的 `application/resource-lists+xml` 写入该 ID。新请求的 mcptt-info 的 `anyExt` 不得带 `call-to-functional-alias-ind`；须将 `called-functional-alias-URI` 设为初次建立私呼时 INVITE 使用的目标功能别名 URI。不是把该用户 ID 填进新请求的 SIP `Request-URI`。

### 480 的指定警告：先等转发 MESSAGE

**条件：** 收到 480 Temporarily Unavailable，警告文字为 `175 call is forwarded`。

若在客户端实现决定的时限内收到私呼转发 SIP MESSAGE，须执行 §11.1.9.2.2；若等不到，客户端须构造并发送报告失败的 SIP MESSAGE。不能用普通 480 推定通话被转发，也不能从本条给出固定的等待秒数。

### 等不到通知：向服务主叫的参与功能发失败 MESSAGE

**条件：** 收到带 `175 call is forwarded` 的 480，且直到客户端实现决定的时限仍未收到用于转发的 SIP MESSAGE。

按 TS 24.229、RFC 3428 生成 MESSAGE：`Request-URI` 指向服务主叫的参与 MCPTT 功能的 PSI，资源清单的 list/entry 的 uri 是此前被叫的 MCPTT ID。`P-Preferred-Service` 须带 MCPTT ICSI（`urn:urn-7:3gpp-service.ims.icsi.mcptt`）；`Accept-Contact` 须带值为同一 ICSI 的 `g.3gpp.icsi-ref` 及 require、explicit；`P-Preferred-Identity` 可携带公共用户身份。mcptt-info 的 `mcpttinfo/mcptt-Params/anyExt` 须填 response-type=`forwarding-private-call-response`、`forwarding-call-outcome=fail`，然后按 TS 24.229 发出。

### 4xx、5xx、6xx：紧急私呼状态有条件地走失败过程

**条件：** INVITE 收到 4xx、5xx 或 6xx，且紧急私呼状态为 MEPC 2 或 MEPC 3。

客户端须执行 §6.2.8.3.5。本条另列带指定转发警告的 480，没有说该特例取消按紧急状态判断的规则。

### 会话中收到 INFO：按 Request-URI 识别适用过程

**条件：** 收到 SIP INFO 请求，其 `Request-URI` 含能标识一通进行中会话的 MCPTT session ID。

客户端须执行 §6.2.8.3.7。这里的 INFO 是新到的请求，不是初始 INVITE 的临时或最终响应。

**另查：** [新 INVITE 的路由和业务寻址](on-demand-private-originating-invite.md)；[先接先通验签失败的释放原因和状态](on-demand-private-originating-keying.md)；[收到转发请求后的新 INVITE](on-demand-private-originating-forwarding.md)。

本页仅核对主叫客户端。并列给出 480 和 4xx 的条件，不补写标准未给的优先级。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§11.1.1.2.1.1（发起客户端）。[结构化记录](on-demand-private-originating-responses.json)
