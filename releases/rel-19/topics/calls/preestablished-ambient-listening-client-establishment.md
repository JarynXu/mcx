# 预建立环境监听：REFER 响应、建立提示与缓存

Rel-19 TS 24.379 V19.4.0。限使用预建立会话的环境监听发起客户端，区分收到 REFER 最终响应和经媒体面建立呼叫。

## 最终 2xx 触发媒体面处理

发起客户端收到 SIP REFER 的最终 2xx。 客户端须按 TS 24.380 与媒体面交互。本地发起型不提示用户正在建立呼叫。该段没有对远端发起型规定对应的进行中提示。（§11.1.6.2.2.1；final 2xx paragraph, steps 1–2）

## 建立后的成功提示按发起方式区分

呼叫已按 TS 24.380 §9.2.2 通过媒体面交互建立。 用户请求本地发起型时，发起客户端不得提示建立成功；用户请求远端发起型时，须提示建立成功。（§11.1.6.2.2.1；call establishment paragraph, steps 1–2）

## 缓存发起类型

发起客户端进入呼叫建立后的处理。 须把已发 REFER 所带的 `ambient-listening-type` 缓存为本次呼叫的环境监听类型。原文把该字段回指到 REFER 填充步骤 8。（§11.1.6.2.2.1；call establishment paragraph, step 4）

## 角色缓存原文的两处不一致

核对发起客户端建立后的角色缓存原文。 3(a) 在 `local-init` 条件下写入被监听方角色；3(b) 写有 `remote-init` 与监听方角色，却仍缩进在带 `local-init` 条件的第 3 步下。本段使用的 `application/vnd.3gpp.mcptt-info+xml` 与 REFER 填充步骤 8(a) 的字面值不同。不能据此把 3(b) 提为独立分支，也不能把两处媒体类型写成相同。（§11.1.6.2.2.1；call establishment steps 3(a)–(b) and 4、REFER population step 8(a)）

## 适用边界

最终 2xx 不等于呼叫已经建立。角色缓存的分支层级和媒体类型拼写在本条正文中存在不一致；不把解释写成标准已经定稿的规则。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=479)。

## 相关主题

- [发起端构造并发送 REFER](preestablished-ambient-listening-client-refer.md)
- [后续释放请求如何使用缓存的角色](preestablished-ambient-listening-client-release-request.md)
- [发起权限与收到 Replaces INVITE 的受邀端](preestablished-ambient-listening-client-setup.md)
