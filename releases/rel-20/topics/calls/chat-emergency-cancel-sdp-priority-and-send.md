# 撤销聊天组紧急状态时，re-INVITE 必须带哪些 SDP 和优先级信息？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.3。MCPTT 用户要求撤销聊天组正在进行的紧急状态，客户端已通过权限检查，正在构造发出的 SIP re-INVITE。

按需会话和预建立会话**都要带 SDP offer**，区别在于用什么参数。按需会话中的 offer 须遵守 TS 24.229 及 §6.2.1 的补充规定（步骤 4）。预建立会话中的 offer 也遵循 TS 24.229，但必须以该会话已协商的参数为基础（步骤 5）。

注 1 专指预建立会话中的两段媒体描述：MCPTT 语音流的描述段和媒体话权控制实体的描述段，预期与已有会话协商的一样。这不是要求整份 SDP 逐字不变。

无论走哪条分支，客户端都须加入 `Resource-Priority` 头字段，遵守 §6.2.8.1.2，再按 TS 24.229 发出 re-INVITE（步骤 6、7）。

## 适用边界

步骤 6 引用专门程序处理优先级，没有在本步骤给出固定的 Resource-Priority 取值。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.3。

相关：[用户权限及本人或他人告警的填写规则](chat-emergency-cancel-permission-and-alert-body.md)。

发出请求后，见[怎样按响应更新组、组呼和告警状态](chat-emergency-cancel-responses-and-session-info.md)。
