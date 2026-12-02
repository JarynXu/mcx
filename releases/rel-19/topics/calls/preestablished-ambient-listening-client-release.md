# 预建立环境监听：客户端收到 INFO 与媒体释放后的动作

Rel-19 TS 24.379 V19.4.0。只覆盖预建立会话中环境监听结束的客户端动作，区分收到 SIP INFO 和收到媒体面释放指示。

## 收到结束 INFO 时：按缓存角色提示并应答

SIP INFO 的 application/vnd.3gpp.mcptt-info+xml 正文含 `<release-reason>`。 缓存角色为被监听用户时，客户端不得提示环境监听正在终止；为监听用户时，客户端应（SHOULD）提示正在终止。客户端须按 TS 24.229 生成并发送 SIP 200 OK，并遵循 §11.1.6.2.2.5。（§11.1.6.2.2.4；opening, steps 1–4）

## 媒体面确认结束时：保留预建立会话并清理缓存

客户端收到媒体面指示：环境监听呼叫已释放，预建立会话保留（见 TS 24.380 §9.2）。 缓存角色为被监听用户时，客户端不得提示环境监听已经终止；为监听用户时，客户端可（MAY）提示已经终止。客户端须清除缓存的环境监听角色和类型。（§11.1.6.2.2.5；opening, steps 1–3）

## 适用边界

INFO 的 200 OK 只应答信令，不证明媒体已释放。这里不展开媒体面动作或用户主动发起释放的步骤。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=480)。

## 相关主题

- [前一跳：PF 如何把 BYE 正文送进预建立会话的 INFO](preestablished-ambient-listening-terminating-bye.md)
- [按需环境监听的释放分支](ambient-listening-ondemand.md)
