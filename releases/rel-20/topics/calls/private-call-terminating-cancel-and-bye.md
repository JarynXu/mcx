# 先接先通私呼没选中本端，收到 CANCEL 或 BYE 时怎样恢复紧急优先级？

在网带话权的按需私呼中，要先看本端**是否已对原 INVITE 发出 200 OK**，以及收到的是取消请求还是已建立对话上的释放请求。先接先通（`first-to-answer`）已由另一客户端接通，是服务器要撤销其他候选对话的一种情况；只看到 CANCEL 或 BYE，并不能判定其他候选已经接通。

**已有对话，原 INVITE 尚未回 200，收到取消该 INVITE 的 CANCEL。** 若是先接先通，客户端可以告知用户来电已取消。若曾在初始 INVITE 的步骤 3b 暂存这通紧急私呼的优先级（MEPP），则必须恢复所存值，再丢弃这个临时值。无论有没有暂存值，本分支都须发两份响应：

| 请求 | 被叫客户端回什么 |
|---|---|
| 本次 CANCEL | 200 OK |
| 被取消的 INVITE | 487 Request Terminated |

这个 200 应答的是 CANCEL，不能当成原 INVITE 已接通。

**已建立的对话收到 BYE。** 若是先接先通，且 BYE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中，`<mcpttinfo>/<mcptt-Params>/<release-reason>` 为 `not selected for call` 或 `authentication of the MIKEY-SAKE I_MESSAGE failed`，客户端须在步骤 3b 曾暂存 MEPP 时恢复旧值。第二个原因值按本版原文拼作 `SAKE`。BYE 分支写的是恢复，没有像 CANCEL 分支那样另列丢弃临时值。

先接先通时，客户端**可以**通知用户呼叫已释放；该可选通知不要求 BYE 带上述两种原因之一。对已建立对话收到的 BYE，客户端还须执行 §11.1.4.2 的释放程序，这一步不限于先接先通。MEPP 是这通**私呼**的优先级；响应码或恢复 MEPP 都不能作为组紧急状态变化的证据。

[旧 MEPP 在处理初始紧急 INVITE 的哪一步保存](private-call-terminating-invite-screening.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§11.1.1.2.1.2 的 SIP CANCEL 段步骤 1–4、SIP BYE 段步骤 1a(i)–2 及注 6；旧值见同条初始 INVITE 步骤 3b。
