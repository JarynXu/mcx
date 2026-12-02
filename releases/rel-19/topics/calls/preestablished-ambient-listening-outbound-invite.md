# 预建立环境监听：发起侧 PF 转发 INVITE

Rel-19 TS 24.379 V19.4.0。适用于预建立环境监听 SIP REFER 的发起侧参与功能（PF）；只覆盖步骤 16–19（含 18a）和后续 INVITE 响应处理。

## 生成并转发 INVITE

本流程进入步骤 16–19。 PF 须按 §6.3.2.1.4 生成 SIP INVITE，加入值为 Auto 的 Priv-Answer-Mode，并以控制功能（CF）的公共服务标识（PSI）为 Request-URI。PF 将 Resource-Priority 核验留给 CF。PF 须按 TS 24.229 转发 INVITE。（§11.1.6.3.1.4；steps 16–19、NOTE 8）

## 从 REFER 复制位置报告

按 §6.4 将 REFER 视为隐式请求给发起客户端授予话权；REFER 含 application/vnd.3gpp.mcptt-location-info+xml MIME 正文，且 `<location-info>` 根下有 `<Report>`；以主叫 MCPTT ID 确定的用户配置档中，`<ruleset>` 的 `<allow-location-info-when-talking>` 为 true。 PF 须把这段 MIME 正文从 REFER 复制到出站 INVITE。（§11.1.6.3.1.4；step 18a, first branch）

## 未复制时用 PF 已有的位置

同一隐式话权请求下未命中复制分支，且 PF 已有发起客户端的位置，主叫配置档的 `<allow-location-info-when-talking>` 为 true。 PF 须在出站 INVITE 加入 application/vnd.3gpp.mcptt-location-info+xml MIME 正文，`<location-info>` 根下含 `<Report>`。（§11.1.6.3.1.4；step 18a, otherwise branch）

## 不转发临时响应

PF 收到出站 INVITE 的 SIP 临时响应。 PF 须丢弃，不转发。（§11.1.6.3.1.4；INVITE provisional-response handler）

## 两类最终响应都进入媒体面处理

PF 收到该 INVITE 的 200 OK，或收到 4xx、5xx 或 6xx。 两类处理段都要求 PF 按 TS 24.380 与媒体面交互；不据此把两类媒体结果视为相同。（§11.1.6.3.1.4；INVITE 200 handler、INVITE 4xx/5xx/6xx handler）

## 适用边界

此处不确定话权已授予或媒体已建立，也不展开 TS 24.380 的媒体面动作。步骤 18 引步骤 7，但本条的 PSI 确定在步骤 8；负响应段引用步骤 21，本条的转发写在步骤 19。两处编号按原文保留。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=486)。

## 相关主题

- [前序：控制功能、私呼权限与 REFER 应答](preestablished-ambient-listening-refer-routing.md)
- [前序：REFER 结构与准入](preestablished-ambient-listening-refer-admission.md)
