# 强制自动接听和普通自动接听用哪个头？已接受转接时怎么带 Replaces？

同样看到 Auto，先看它在哪个 SIP 头里，再查请求是谁发起的。转接时还要把原通话的开始方式和用于替换对话的值区分开。

**适用范围：** Rel‑20，TS 24.379 V20.1.0，Stage 3。在网、按需建呼、有话权控制；角色为发起侧 MCPTT 客户端。

### 用户提出的开始方式

**条件：** MCPTT 用户发起私呼。

用户要求强制被叫自动开始时，须发 `Priv-Answer-Mode: Auto`。没有要求强制时，用户要求自动则发 `Answer-Mode: Auto`，要求手动则发 `Answer-Mode: Manual`。本步骤没有为未提出方式的请求指定其中一个默认头。

### 远端发起请求指定的开始方式

**条件：** 本次私呼由收到的远端发起请求触发，方式按 §11.1.7.2.2 读取。

远端请求强制自动开始时，须发 `Priv-Answer-Mode: Auto`。未请求强制时，远端请求自动或手动，分别发 `Answer-Mode: Auto` 或 `Answer-Mode: Manual`；远端触发本身不等于强制自动。

### 转接 MESSAGE 中有替换值才复制到 SIP 头

**条件：** 客户端接受执行私呼转接，且来信的 mcptt-info 消息体在 `mcpttinfo/mcptt-Params/anyExt` 中含 `replaces-header-value`。

须把该元素的值原样放进新 INVITE 的 SIP Replaces 头。这里不是把 Replaces 当成 mcptt-info 的出站 XML 字段，也不是由本步骤自行构造对话标识。

### 接受转接后的专门字段

**条件：** 客户端因接受私呼转接请求而发起私呼。

须复制被转接通话的 `Priv-Answer-Mode` 值。另在 mcptt-info 的 `mcpttinfo/mcptt-Params` 设置 `session-type=private`，在 `anyExt` 写 `call-transfer-ind=true`；需要带活动功能别名时填写 `functional-alias-URI`，用户申请应用优先级时填写 `user-requested-priority`。若呼叫请求源自远端发起请求，还须带 `remotely-initiated-call-request-ind=true`。

**另查：** [初始 INVITE 的路由和被叫名单](on-demand-private-originating-invite.md)；[转发分支的字段和序号](on-demand-private-originating-forwarding.md)。

本页描述主叫在 INVITE 中请求或复制什么，不证明被叫实际以该方式开始。转接与转发是两个触发条件。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§11.1.1.2.1.1（发起客户端）。[结构化记录](on-demand-private-originating-answer-mode-transfer.json)
