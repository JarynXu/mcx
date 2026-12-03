# 环境监听：受邀端的容量拒绝与 480 响应

Rel-19 TS 24.379 V19.4.0。限受邀 MCPTT 客户端收到环境监听初始 SIP INVITE 后的容量与资源判断。

## 容量与资源是两条可拒绝的条件

受邀客户端处于第 1 步。 客户端已占用另一会话且同时会话数超过私呼上限 `MaxCall`，或客户端没有足够资源处理该呼叫，满足任一条件即可拒绝 INVITE。两项都不满足时继续后续步骤。（§11.1.6.2.1.2；step 1(a)–(c)）

## 实际拒绝后才选择响应

客户端已在第 1 步拒绝 INVITE。 须向参与 MCPTT 功能返回响应：按 TS 24.229 选择适当拒绝码，并带 §4.4.2 的告警文本；若用户按 TS 24.484 的 `allow-failure-restriction` 获准限制失败原因，也可返回不带告警文本的 SIP 480。响应后跳过本条余下步骤。（§11.1.6.2.1.2；step 2(a)–(b)）

## 适用边界

满足容量或资源条件允许拒绝，并不强制。这里的 480 分支不适用于尚未走到的认证失败，媒体建立和服务器准入另有流程。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=475)。

## 相关主题

- [没有早拒时才可能进入验签分支](ambient-listening-terminating-security.md)
- [按需环境监听的整体流程](ambient-listening-ondemand.md)
- [预建立环境监听的受邀端入口](preestablished-ambient-listening-client-setup.md)
