# 聊天组呼中，收到发给非控制功能的 INVITE，服务器一定要交出控制权吗？

不一定。请求指定的是组的**非控制 MCPTT 功能**，并不说明接收服务器已经按这个角色运行。先看该聊天组呼是否正在进行。

| 收到这条 SIP INVITE 时 | 服务器怎么处理 |
|---|---|
| 没有正在进行的聊天组呼 | 服务器**须执行** §10.1.2.5.1.2 的流程。它可以作为非控制功能启动并邀请 MCPTT 用户；须进入流程，不等于一定接纳请求或成功邀请用户。 |
| 聊天组呼已在进行，接收服务器正担任控制功能 | 控制功能**可以**按 §10.1.2.5.1.3 切到非控制模式。收到 INVITE 本身不强制让出控制权。 |

**反向切换看 BYE 的来源。** 服务器已在非控制模式，收到**控制 MCPTT 功能**发来的 SIP BYE，须按 §10.1.2.5.1.4 处理转回控制模式。是否释放组呼、媒体如何处理，要看该条的具体条件，不能仅凭这条 BYE 判定媒体必然切换。

这页讲接收方。要看发出这条 INVITE 时怎样区分功能地址与组标识，见[控制功能给组成组的邀请](chat-control-invite-to-constituent-ncf.md)。若处理的是预安排组呼而非聊天组呼，见[预安排组呼的角色选择](ncf-terminating-mode-selection.md)。

本流程接下来查：[没有进行中的组呼：准入检查](chat-ncf-initial-invite-admission.md)；[已有组呼：并入准入](chat-ncf-ongoing-join-admission-and-priority.md)；[收到 BYE：拆分组呼](chat-ncf-split-ongoing-call-on-bye.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.5.1.1 第 1–4 段。
