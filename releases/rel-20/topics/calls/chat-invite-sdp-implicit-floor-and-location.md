# 发起或加入按需聊天组呼时，初始 INVITE 何时带 SDP、隐式话权请求和位置报告？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.1。MCPTT 用户要发起或加入按需聊天组呼，客户端已通过本条入口检查，进入构造初始 SIP INVITE 的流程。

**SDP offer 是必带项，位置报告不是。** 客户端须按 TS 24.229 编写 SDP offer，遵守 §6.2.1 的补充规定，把 offer 放入初始 INVITE（步骤 14）。

需要隐式申请话权时，客户端须按 §6.4 标明请求（步骤 15）。位置规则是这一步的**子项**：用主叫用户的 MCPTT ID 找到其 MCPTT 用户配置档，若 `<ruleset>` 下的 `<allow-location-info-when-talking>` 为 `true`，客户端还须加入 `application/vnd.3gpp.mcptt-location-info+xml` 正文，在 `<location-info>` 根元素中放入 `<Report>`（步骤 15a）。单看配置值为 `true`，不能断定这条 INVITE 必须带位置报告。

客户端构造完毕，须按 TS 24.229 发出 INVITE（步骤 16）。发送是独立的一步，不以需要隐式申请话权为条件。

## 适用边界

步骤 15a 规定的是本次隐式话权请求何时必须附位置报告，未规定其他流程是否允许另行传输位置。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.1。

相关：[初始 INVITE 发出后，客户端如何处理应答与 INFO？](chat-invite-responses-and-session-info.md)；[对照：预安排组呼的初始 INVITE 正文](compose-on-demand-prearranged-group-invite-body-at-client.md)。
