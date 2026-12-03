# 在网私呼 re-INVITE：发起侧的请求与响应

Rel-19 TS 24.379 V19.4.0（Stage 3）。限带话权控制的在网既有 MCPTT 私呼。发起侧参与 MCPTT 功能（PF）处理本端服务用户发起的 SIP re-INVITE 及其响应，覆盖按需与预建立会话。

## 资源优先级与容量：两处允许拒绝

收到的请求带 `Resource-Priority` 时，PF 可按 RFC 4412 根据该值拒绝，并跳过后续步骤。资源不足导致无法处理或存在拥塞风险时，第 2 步允许回 SIP 500，回复可带 `Retry-After`。带紧急指示时，注 1 允许 PF 选择接受，不是强制接受。（§11.1.1.3.1.3；请求第 1、2 步与注 1）

## 身份绑定查不到或已过期：须回 404

第 3 步要求 PF 从原文所称 SIP INVITE request 的 `P-Asserted-Identity` 中的公开用户身份查出主叫 MCPTT ID。本条没有另写回查初始 INVITE 的动作。找不到 PUI 与 MCPTT ID 的绑定，或绑定有效期已过时，须回 404，Warning 文本用“141 user unknown to the participating function”，并停止后续步骤。注 2 指出绑定在业务授权时建立。（§11.1.1.3.1.3；请求第 3、3a 步与注 2）

## 未提供 MCPTT 语音编解码器：须回 488

PF 须验证媒体参数。来件未提供 MCPTT 语音编解码器时，须回 488 并跳过剩余步骤。注 3 对预建立私呼来件的语音媒体和媒体话权控制实体的媒体级段落写的是预期与会话原协商相同，不是本步骤明列的额外 488 条件。（§11.1.1.3.1.3；请求第 4 步与注 3）

## 生成出站请求：写主叫 ID，按激活状态处理功能别名

PF 须按 §6.3.2.1.9 生成 re-INVITE，把主叫 MCPTT ID 写入 MCPTT XML 的 `<mcptt-calling-user-id>`。来件含 `<functional-alias-URI>` 时须检查该别名是否为该 MCPTT ID 激活；已激活则沿用来件值，否则在出站请求中不带该元素。（§11.1.1.3.1.3；请求第 5、6、6a 步）

## 按需与预建立：出站 SDP 取值不同

按需会话须加入含既有会话当前媒体参数的 SDP；预建立会话须按 §6.3.2.1.1.2 加入基于此前协商 SDP 的 offer。若 MCPTT 客户端来件带 `Resource-Priority`，出站须按 TS 24.229 带该值。PF 须按 TS 24.229 转发出站请求。（§11.1.1.3.1.3；请求第 7–10 步）

## 响应处理

收到 200 与收到其他不含 SDP 的响应是两条处理分支。

### 收到 200：生成给客户端的 200

PF 须按 §6.3.2.1.5.2 生成 SIP 200 (OK)。按出站 200 所在会话选 SDP answer：按需会话须按 §6.3.2.1.2.1 加入 answer；预建立会话须加入基于该会话先前协商 SDP 的 answer。（§11.1.1.3.1.3；响应第 1–3 步）

### 200 的 Warning、身份与媒体面

PF 须带上入站 200 中收到的 Warning 头字段，将出站 200 的 P-Asserted-Identity 设为自己的公开服务身份（PSI），按 TS 24.229 发给 MCPTT 客户端，并按 TS 24.380 与媒体面交互。（§11.1.1.3.1.3；响应第 4–7 步）

### 其他不含 SDP 的响应：沿信令路径转发

PF 须按 TS 24.229 将响应沿信令路径转发到发起网络，包含原响应携带的任何 MIME 正文。（§11.1.1.3.1.3；响应步骤之后的转发段）

## 适用边界

本条不外推到无话权私呼，不规定其他含 SDP 的非 200 响应如何处理。发送 200 或与媒体面交互，不证明媒体可用。请求第 2 步把 500 的请求称为“SIP INVITE request for originating participating MCPTT function”；不同于第 1、3a、4 步，该步没有写跳过后续步骤。

[请求起始页](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=448) · [响应所在页](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=449)。

## 相关主题

- [被叫侧 PF 处理按需私呼 re-INVITE 的独立规则](ondemand-private-reinvite-terminating-pf.md)
- [客户端收到 re-INVITE 的可选处理](private-reinvite-receive-options.md)
