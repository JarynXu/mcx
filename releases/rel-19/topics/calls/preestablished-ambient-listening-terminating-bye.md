# 预建立环境监听：终接侧 PF 把 BYE 的信息送入 INFO

Rel-19 TS 24.379 V19.4.0。适用于参与功能（PF）收到控制功能发来的环境监听 SIP BYE，且 MCPTT 会话 ID 指向与该 PF 已有预建立会话的用户。

## 在既有对话中发 INFO

收到的 BYE 含 application/vnd.3gpp.mcptt-info+xml MIME 正文。 PF 须按 TS 24.229 与 RFC 6086 生成 SIP INFO，把 Info-Package 设为 g.3gpp.mcptt-info，复制 BYE 中该 MIME 正文的内容，并在预建立会话的对话内按 TS 24.229 向目标 MCPTT 客户端发送 INFO。（§11.1.6.3.2.3；step 1(a)–(d)）

## INFO 获得 2xx 后的处理

PF 收到它发出的上述 SIP INFO 的 SIP 2xx 响应。 PF 须执行 §11.1.3.2.2.2 指定的处理。本条提供该引用，不在此展开被引过程。（§11.1.6.3.2.3；post-step SIP INFO 2xx paragraph）

## 适用边界

本条未为缺少指定 MIME 正文的 BYE 定义 INFO 分支，也未在此规定 INFO 的失败处理。不要把本分支读成向客户端转发 BYE、拆除预建立对话或确认音频已停止。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=487)。

## 相关主题

- [预建立环境监听：发起侧 INVITE](preestablished-ambient-listening-outbound-invite.md)
- [按需环境监听另走 BYE 处理](ambient-listening-ondemand.md)
- [通用释放信令：INFO 应答后的处理](release-signalling.md)
