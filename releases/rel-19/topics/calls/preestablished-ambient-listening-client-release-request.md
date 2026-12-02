# 预建立环境监听：客户端主动请求释放

Rel-19 TS 24.379 V19.4.0。适用于 MCPTT 客户端收到用户请求，准备释放在预建立 MCPTT 会话上运行的环境监听呼叫。

## 先核对该呼叫收到的释放能力

用户发起释放。 客户端须检查该呼叫的 Feature-Caps 是否收到 g.3gpp.mcptt.ambient-listening-call-release。允许查找的消息为收到的 SIP INVITE，或本端发出 SIP INVITE 或 SIP REFER 后收到的 SIP 200 OK。未收到该指示，须跳过剩余步骤；收到则须执行 §6.2.5.2 的动作。（§11.1.6.2.2.3；opening, steps 1–2）

## 释放程序成功后再处理提示和缓存

§6.2.5.2 的过程成功。 缓存角色为被监听用户时，客户端不得提示环境监听已终止；角色为监听用户时，可以提示已终止。客户端须清除缓存的环境监听角色和类型。（§11.1.6.2.2.3；post-success steps 1–3）

## 适用边界

此处只覆盖客户端用户请求；不代替收到 INFO 或媒体面释放指示时的步骤。不能仅凭监听角色、SIP 消息类型或某个 200 OK 断言允许释放。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=480)。

## 相关主题

- [通用释放信令：§6.2.5.2 所述动作](release-signalling.md)
- [收到释放 INFO 与媒体面指示时的客户端处理](preestablished-ambient-listening-client-release.md)
- [发起侧 PF 在 REFER 应答中提供该能力](preestablished-ambient-listening-refer-routing.md)
