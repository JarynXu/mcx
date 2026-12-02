# 预建立环境监听：发起权限和受邀端入口

Rel-19 TS 24.379 V19.4.0。限使用预建立会话的 MCPTT 环境监听建立；发起端的两项用户档检查按请求类型适用。

## 先按发起方式查用户档

MCPTT 用户请求发起环境监听。 远端发起型查 MCPTT 用户档 `ruleset` 内的 `allow-request-remote-initiated-ambient-listening`，本地发起型查 `allow-request-locally-initiated-ambient-listening`。对应项缺失或为 `false`，客户端须告知请求用户并退出流程。（§11.1.6.2.2.1；opening paragraphs）

## REFER 不走现有对话

请求在预建立会话上建立环境监听，且请求端 MCPTT 客户端已成功授权。 客户端须生成对话外 SIP REFER。REFER 的 `Target-Dialog` 头域标识预建立会话；引用该会话不等于在其 SIP 对话内发送 REFER。（§11.1.6.2.2.1；opening authorization and REFER paragraph、REFER population step 9）

## 受邀端复用按需建立的接收流程

预建立环境监听的受邀端处理多媒体会话建立。 MCPTT 客户端须按 §11.1.6.2.1.2 的受邀端流程处理；本条注释说明它收到含 `Replaces` 的 SIP INVITE。这里的 terminating 指被叫一侧，不指释放会话。（§11.1.6.2.2.2；main paragraph and NOTE）

## 适用边界

本页不展开 REFER 的其他头域、安全上下文、PF 审查或释放流程。生成或收到 SIP 请求不代表媒体已建立。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=477)。

## 相关主题

- [按需环境监听的受邀端流程](ambient-listening-ondemand.md)
- [PF 如何发出目标 INVITE](preestablished-ambient-listening-outbound-invite.md)
- [本地用户请求释放时的客户端流程](preestablished-ambient-listening-client-release-request.md)
