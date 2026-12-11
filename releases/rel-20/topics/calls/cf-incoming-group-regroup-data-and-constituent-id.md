# 控制功能收到重组呼叫：何时回 404/163，何时因缺主叫组 ID 回 403？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）收到发给目标组控制功能的预安排组呼 SIP INVITE。来向目标组标识取自 mcptt-info 正文的 `<mcptt-request-uri>`。步骤 6 检查重组存储信息，步骤 6a 检查请求里有没有组成组的标识。

## 用来向组标识查重组存储信息

来向组标识关联步骤 6 所述的用户或组重组（原文 `user or group regroup based on a preconfigured group`）。

CF 须按这个组标识检索已存的信息；步骤 6 未规定存储位置或查询机制。（§10.1.1.4.2；引导定义 2)、步骤 6)、6)a)）

## 找不到该组标识的存储信息：404，Warning 163

组标识属于步骤 6 的重组分支，且没有查到该组标识的存储信息。

CF 须返回 SIP 404 (Not Found)，按 §4.4 填写 Warning 文本 `163 the group identity indicated in the request does not exist`，不再执行后续步骤。注 3 给出一种可能：重组刚移除，客户端在收到移除通知前已经发起呼叫；不能据 404 反推出确切原因。（§10.1.1.4.2；步骤 6)b)i)、注 3）

## 目标是 TGI 或基于预配置组的组重组，来件缺主叫组成组 ID：403

组标识与临时 MCPTT 组标识（TGI）或基于预配置组的组重组标识相关联，且来向 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中缺少 `<mcptt-calling-group-id>`。

CF 须对本次 INVITE 返回 SIP 403 (Forbidden)。注 4 说明，客户端请求建立重组时必须带入组成组的标识；参与功能已把请求直接转到控制功能，并不能弥补该标识缺失。此判断看元素是否存在，不等于查询无记录，也不是把目标组标识当作主叫组标识。（§10.1.1.4.2；步骤 6a)、注 4）

## 适用边界

步骤 6a 没有指定 Warning 163；该文本属于步骤 6)b)i) 的 404 分支。这里没有以核对主叫组成员资格替代元素存在性检查。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [区分 GMS 组文档触发的两种 403 与此处的重组检查](cf-incoming-group-document-and-regroup-rejection.md)
- [对照始发参与功能怎样处理带有关联组标识的请求](route-on-demand-prearranged-group-invite-at-originating-participating-function.md)
