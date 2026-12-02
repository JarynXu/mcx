# 预建立会话收到组呼 re-INVITE 时，终接客户端复用哪套流程

TS 24.379 V19.4.0 §10.1.1.2.2.2，Stage 3；预建立会话上的预安排 MCPTT 组呼，限终接 MCPTT 客户端。

## 复用按需预安排组呼的终接客户端程序

客户端在没有关联 MCPTT 呼叫的预建立会话中收到 SIP re-INVITE，或为该 re-INVITE 生成 SIP 响应。 客户端须遵循 §10.1.1.2.1.2。§10.1.1.2.2.2 的注说明，读被引程序时将其中的 SIP INVITE request 按 SIP re-INVITE request 理解。它不要求把线上 re-INVITE 改发为初始 INVITE。（§10.1.1.2.2.2；正文与注；引用 §10.1.1.2.1.2）

## 适用边界

这是客户端接续程序的引用，不是参与功能发出 re-INVITE 或生成上游响应的规则，不覆盖有已关联呼叫时的修改，也不代表收到请求就该自动接听。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=279)。

## 相关主题

- [预建立会话与业务组呼的关系](preestablished-group-association.md)
- [终接侧自动、手动与预建立分支的范围](group-terminating-mode.md)
- [终接侧响应另按角色和分支判断](group-terminating-responses.md)
