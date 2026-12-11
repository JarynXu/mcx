# 控制功能收到组呼 INVITE：组文档何时导致 403，何时要发送已有重组通知的副本？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）收到发给目标组控制功能的预安排组呼 SIP INVITE。以下步骤 5 仅适用于来向组标识关联了组管理服务器（GMS）维护的组文档；这里的组标识取自来向 mcptt-info 正文的 `<mcptt-request-uri>`。

## 取目标组的文档并做初步处理

来向组标识关联了 GMS 维护的组文档。

CF 须按来向组标识向 GMS 取所需的组文档，再按 §6.3.5.2 做初步处理。注 2 把怎样判断 GMS 中存有该组文档留给实现。（§10.1.1.4.2；引导定义 2)、步骤 5)、5)a)、注 2）

## 仅限预配置组用途：403，Warning 167

组文档的 `<list -service>` 元素含 `<preconfigured-group-use-only>`，且值为 `true`。

CF 须以 403 (Forbidden) 拒绝 INVITE，按 §4.4 填写 Warning 文本 `167 call is not allowed on the preconfigured group`，跳过后续步骤。仅凭“这是预配置组”不能得出这条响应。（§10.1.1.4.2；步骤 5)a1)）

## 目标组已经重组：403，Warning 148

来向组标识指向的组已经重组。

CF 须停止处理本次 INVITE，返回 403 (Forbidden)，按 §4.4 填写 Warning 文本 `148 group is regrouped`，并跳过其余步骤。步骤 5)b) 另对基于预配置组的重组规定了通知动作。（§10.1.1.4.2；步骤 5)b)i)–iv)）

## 仅在基于预配置组的重组中，向主叫侧参与功能发送已有通知的副本

目标组已经重组，且该重组基于预配置组。

除上述拒绝外，CF 还须取按 §16.2.4.1 已生成并已发送的通知 SIP MESSAGE，将它的副本发给服务来向主叫用户 MCPTT ID 的参与功能（PF）。这里不是重新生成通知，收件人也不是主叫客户端。（§10.1.1.4.2；引导定义 1)、步骤 5)b)iii)）

## 初步处理已经发出失败响应：停止，不重复发

按 §6.3.5.2 初步处理该请求的结果是已向该 INVITE 发出 SIP 4xx、5xx 或 6xx 响应。

CF 不再执行本条后续步骤。这里检查的是响应已经发出，并未要求再发送同一响应。（§10.1.1.4.2；步骤 5)c)）

## 适用边界

步骤 5)a1) 在该版原文中写作 `<list -service>`（list 后有空格）；此处保留原拼写，不据此断定有效 XML 元素名。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [若请求涉及重组标识，另查存储信息和主叫 constituent group ID](cf-incoming-group-regroup-data-and-constituent-id.md)
- [对照始发参与功能怎样把组呼 INVITE 路由出去](route-on-demand-prearranged-group-invite-at-originating-participating-function.md)
