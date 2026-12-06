# 按需预安排组呼：参与功能怎样回 200、映射会话标识，或转交错误？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.1。处理方是服务主叫的参与 MCPTT 功能（PF）；它处理对本流程前述 SIP INVITE 的响应，再向主叫客户端回包。客户端收到回包后的动作另查。

## 收到 2xx 后，由参与功能生成给客户端的 200

参与功能收到针对该 INVITE 的 SIP 2xx。

须按 §6.3.2.1.5.2 生成 SIP 200 (OK)，并按 §6.3.2.1.2.1 加入 SDP answer。若收到的 2xx 包含 `<MKFC-GKTPs>`，生成的 200 不得带上该元素。注 13 说明，此时始发客户端使用单播媒体传输；不是说整个组都改用单播。（§10.1.1.3.1.1；2xx 分支步骤 1) 为 void；步骤 2)、注 13、步骤 3)）

## Warning 取自收到的 200，P-Asserted-Identity 标识参与功能

进入 2xx 分支，构造发往 MCPTT 客户端的 SIP 200 (OK)。

须带上从入站 SIP 200 收到的 Warning 头字段，并把出站 P-Asserted-Identity 设为参与功能自身的公共服务标识（PSI）。若入站 SIP 200 的 P-Answer-State 带有应答状态，须把该状态写入出站 SIP 200 的同名头。分支入口写的是 2xx，这几处字段来源写的是 200。（§10.1.1.3.1.1；2xx 分支引导句、步骤 4)、5)、6A)）

## 会话标识取映射关系，不要求照抄整个 Contact

参与功能向客户端生成成功响应；收到的 SIP 200 的 Contact 头提供了 MCPTT 会话标识。

须在生成的响应里包含与该入站会话标识相映射的 MCPTT 会话标识。步骤 6) 点名的是入站 Contact 和两侧标识的映射，没有要求两个标识的字面值相同或不同。（§10.1.1.3.1.1；2xx 分支步骤 6)）

## 成功分支：按条件完成隐式归属，再回 200 并启动会话定时器

参与功能正在处理上述 INVITE 的 2xx 响应。

若本流程先前执行过 §9.2.2.2.12，须按 §9.2.2.2.13 完成隐式归属。接着须按 TS 24.229 将 200 发给 MCPTT 客户端，按 TS 24.380 与媒体面交互，并按 RFC 4028 启动 SIP 会话定时器。后三项不是以执行过隐式归属为条件。（§10.1.1.3.1.1；2xx 分支步骤 7)–10)）

## 收到 4xx、5xx 或 6xx：转交错误，按条件取消隐式归属

参与功能收到针对同一 INVITE 的 SIP 4xx、5xx 或 6xx。

须按 TS 24.229 生成 SIP 响应，带上入站错误响应中的 Warning 头字段，再按 TS 24.229 转交 MCPTT 客户端。若本流程先前调用了 §9.2.2.2.12，还须执行 §9.2.2.2.14 的取消流程，不走成功分支的 §9.2.2.2.13。（§10.1.1.3.1.1；4xx／5xx／6xx 分支步骤 1)–4)）

## 适用边界

本节分别列出 2xx 和 4xx／5xx／6xx；没有在这两段中给出 3xx、无响应或 ACK 的路由规则。响应中的会话标识映射不能单独确定后续请求的网络下一跳。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查成功和失败分支分别更新哪一条归属记录。](../groups/complete-or-cancel-implicit-mcptt-group-affiliation.md)
- [查响应到达主叫客户端后，该客户端怎样处理 2xx 或特定 403。](handle-on-demand-prearranged-group-invite-outcome-at-originator.md)
- [查客户端按需重入时，会话标识写进哪个请求字段。](rejoin-on-demand-prearranged-mcptt-group-session-with-initial-invite.md)
- [对照最初何时会执行隐式归属](trigger-implicit-affiliation-for-originating-on-demand-prearranged-group-call.md)
- [查这一 INVITE 如何构造和选路](route-on-demand-prearranged-group-invite-at-originating-participating-function.md)
