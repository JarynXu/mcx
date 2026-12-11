# 控制功能收到组呼 INVITE：正文中的请求目标是组，还是用户？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2 定义了控制 MCPTT 功能（CF）处理预安排组呼时所用的术语。以下标识和指示都来自 `application/vnd.3gpp.mcptt-info+xml` 正文。读字段前先看消息方向。

## 入站 INVITE：谁发起、呼叫哪个组

CF 收到发给该组控制功能的 SIP INVITE。

条文说的“入站 INVITE 中的 MCPTT ID”是主叫用户的 MCPTT ID，取自 `<mcptt-calling-user-id>`；“入站 INVITE 中的组标识”取自 `<mcptt-request-uri>`。后者是 XML 元素，不是 SIP 请求行。（§10.1.1.4.2；段首定义 1)、2)）

## 出站 INVITE：被叫用户的标识

条文提到“出站 SIP INVITE 中的 MCPTT ID”。

这里指被叫用户的 MCPTT ID，取自出站正文的 `<mcptt-request-uri>`。同名元素在入站消息里给出组标识，不能按字段名把两端都解释成组。（§10.1.1.4.2；段首定义 2)、3)）

## 183 中的必需组成员指示

某 MCPTT 组的非控制 MCPTT 功能发出 SIP 183（Session Progress）。

条文所说的“必需组成员指示”是该 183 正文的 `<required>` 值为 true。仅看到响应码 183 还不能判断有此指示。（§10.1.1.4.2；段首定义 4)）

## 紧急与紧迫险情是两个元素

CF 读取入站 INVITE 中的紧急或紧迫险情指示。

紧急指示取自 `<emergency-ind>`；紧迫险情指示取自 `<imminentperil-ind>`。这里定义的是指示指哪个元素，没有为省略元素规定默认值。（§10.1.1.4.2；段首定义 5)、6)）

## 适用边界

这些定义限定在本条中，不是对所有 SIP 消息作字段映射；“必需组成员”也不是对收到任意 183 的笼统解释。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [接着看入站 INVITE 的前三项检查](cf-incoming-intake-500-488-403.md)
- [对照：邀请单个用户时出站 INVITE 的 SIP 与正文标识](address-prearranged-group-invite-to-user-at-controlling-function.md)
