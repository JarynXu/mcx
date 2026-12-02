# 预建立环境监听：发起端 REFER 字段

Rel-19 TS 24.379 V19.4.0。限已由请求端客户端授权、使用预建立会话的 MCPTT 环境监听请求。

## Request-URI 标识已有会话

发起客户端构造 REFER。 Request-URI 须设为服务本用户的 MCPTT 服务器上标识该预建立会话的 PSI；不是目标用户的 MCPTT ID。须带 `Refer-Sub: false`、`Supported: norefersub` 和 `Require: multiple-refer`。P-Preferred-Identity 可带公开用户标识；P-Preferred-Service 须用 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`。（§11.1.6.2.2.1；REFER population steps 1–6）

## Refer-To 指向单目标资源列表

发起客户端填充目标和呼叫类型。 Refer-To 使用指向 `application/resource-lists+xml` 的 `cid` URL，Content-ID 按该步设为此 URL。资源列表内只放一个 `entry`，其 `uri` 用目标用户的 MCPTT ID，并扩展 `body` 参数。该参数带 `application/vnd.3gpp.mcptt-info`（本段原文拼写），其中 `session-type` 为 `ambient-listening`，`ambient-listening-type` 按本地或远端发起请求分别为 `local-init` 或 `remote-init`，并在该参数中带 `Priv-Answer-Mode: Auto`。（§11.1.6.2.2.1；REFER population steps 7, 8(a)–(b)）

## 何时携带预建立会话的 SDP

预建立会话的 SDP 缺少媒体级话权控制段，或该呼叫需要端到端安全。 目标条目的 `body` 参数须携带含预建立会话 SDP 参数的 `application/sdp`，按 TS 24.229 和 §6.2.1 处理。（§11.1.6.2.2.1；REFER population step 8(c)）

## 隐式话权与位置信息

根据发起类型应用 §6.4。 本地发起按隐式话权控制条件处理；远端发起按隐式请求把话权授给受邀客户端的条件处理。按 §6.4 要请求隐式话权时，SDP 须带隐式话权请求；在此前提下，呼叫方用户档的 `allow-location-info-when-talking` 为 `true` 时，还须携带 `application/vnd.3gpp.mcptt-location-info+xml`，其 `location-info` 根下含 `Report`。（§11.1.6.2.2.1；REFER population steps 8(d)–(f)）

## REFER 发向 MCPTT 服务器

发起客户端已构造该 SIP REFER。 须按 TS 24.229 发向 MCPTT 服务器。（§11.1.6.2.2.1；send paragraph after REFER population）

## 适用边界

本页不规定密钥上下文生成，也不把客户端发送 REFER 当成 PF 授权、对端接收 INVITE 或媒体建立。Target-Dialog 的用途见发起权限主题。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=478)。

## 相关主题

- [发起权限、对话外 REFER 与 Target-Dialog](preestablished-ambient-listening-client-setup.md)
- [PF 如何识别和核验 REFER 入参](preestablished-ambient-listening-refer-admission.md)
- [PF 发出目标 INVITE 的流程](preestablished-ambient-listening-outbound-invite.md)
