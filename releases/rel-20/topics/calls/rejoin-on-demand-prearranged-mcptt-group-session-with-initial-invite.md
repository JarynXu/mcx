# 按需重入预安排组呼：初始 INVITE 的 Request-URI 填什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.4.1。对象是按需重入进行中预安排组会话的 MCPTT 客户端。

## 两种触发，生成的都是初始 INVITE

客户端收到 MCPTT 用户重入进行中会话的请求，或因从无覆盖区返回而触发重入。

满足其中之一，客户端须按 TS 24.229 [4] 的 UE 始发会话流程及本条补充规定生成初始 SIP INVITE，而不是 re-INVITE。注释说，本规范不规定客户端通过什么方式获知自己是否已从无覆盖区返回；并未要求用户请求和覆盖恢复同时发生。（§10.1.1.2.4.1；首段及其 NOTE）

## 重入时，请求行指向要重新加入的会话

客户端按 §10.1.1.2.1.1 构造初始 INVITE，执行步骤 10)。

普通发起时，Request-URI 填服务该用户的参与 MCPTT 功能的公共服务标识（PSI）。按需重入仍沿用该流程，但步骤 10) 改为：Request-URI 须包含待重入 MCPTT 会话的标识 URI。（§10.1.1.2.4.1；末段对 §10.1.1.2.1.1 步骤 10) 的补充；对照该步骤及注 1）

## 正文仍用组标识，不随 Request-URI 改成会话标识

同一份重入 INVITE 按继承的 §10.1.1.2.1.1 步骤 14)b) 构造组呼信息正文。

重入条款修改的是步骤 10)，不是步骤 14)b)。请求行的 Request-URI 标识此次要重入的会话；正文中的 `<mcptt-request-uri>` 仍填组标识。两处名字相近，指代的对象不同。（§10.1.1.2.4.1；末段对 §10.1.1.2.1.1 的继承；对照其步骤 10)、14)b)）

## 适用边界

本条说明怎样构造重入请求，不规定后续 ACK 的目标或网络下一跳，也不证明重入成功。若在预建立会话内重入，适用 §10.1.1.2.4.2。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照普通初始 INVITE 的 Request-URI 和公共服务标识。](start-on-demand-prearranged-group-invite-at-originating-mcptt-client.md)
- [看组标识在 INVITE 正文里的位置。](compose-on-demand-prearranged-group-invite-body-at-client.md)
- [查按需会话怎样离开组呼](leave-prearranged-mcptt-group-call-or-receive-bye-at-client.md)
- [查预建立会话重入时使用哪个 URI](rejoin-prearranged-group-call-with-refer-in-pre-established-session.md)
