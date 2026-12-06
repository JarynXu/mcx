# 控制功能邀请一个用户加入预安排组呼：INVITE 发给谁，正文写谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.1.1：控制 MCPTT 功能（CF）邀请一个 MCPTT 用户加入会话。本页覆盖触发条件及出站 SIP INVITE 的基本字段和 SDP；不是邀请伙伴组的流程。

## 什么会触发这次邀请

控制功能要邀请一个 MCPTT 用户加入会话。

有两个入口：§10.1.1.4.2 中的动作触发，或收到条文所指的 SIP 403 (Forbidden) 响应。控制功能须按 §6.3.3.1.2 生成 SIP INVITE。这不是收到任意 403 就重发的通用规则。（§10.1.1.4.1.1；段首触发条件；步骤 1)）

## Request-URI 找被叫侧参与功能；P-Asserted-Identity 标识控制功能

控制功能填写出站 INVITE 的 SIP 字段。

Request-URI 须设为与受邀用户关联的被叫侧参与 MCPTT 功能（PF）的公共服务标识（PSI）；该标识可标识主系统或伙伴系统中的被叫侧 PF。P-Asserted-Identity 则须填控制功能自己的 PSI。受邀用户的 MCPTT ID 不填在这个 Request-URI 里。（§10.1.1.4.1.1；步骤 2)、注 1；步骤 3)）

## 跨信任域时，伙伴入口和本方出口是两件事

被叫侧 PF 位于伙伴 MCPTT 系统，且与主系统分属不同信任域。

目的 PSI 可以标识伙伴系统接收主系统请求的入口 MCPTT 网关。主系统也可以把请求经由自己通往伙伴系统的出口 MCPTT 网关路由。前者说明目的标识可指谁，后者说明请求可从哪里出去。规范未规定 CF 如何确定被叫侧 PF 或伙伴入口网关的 PSI，也未规定主系统如何经出口网关路由。（§10.1.1.4.1.1；步骤 2) 注 2 至注 5）

## 正文区分被叫用户、组和主叫用户

控制功能填写出站 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文。

须把 `<mcptt-request-uri>` 设为被叫用户的 MCPTT ID，把 `<mcptt-calling-group-id>` 设为组标识。`<mcptt-calling-user-id>` 在步骤 1) 调用 §6.3.3.1.2 时已写入正文，不是这里的被叫字段。（§10.1.1.4.1.1；步骤 4) a)、b) 及注 6）

## 出站 SDP offer 以始发网络的来件为依据

控制功能给这次 INVITE 加入 SDP offer。

须按 §6.3.3.1.1，以从始发网络收到的 SIP INVITE 中的 SDP offer 为依据构造出站 offer。条文说的是“基于”来件，不要求两个 offer 逐字相同。（§10.1.1.4.1.1；步骤 5)）

## 适用边界

本段给出寻址和正文的填写规则，不规定如何查到相关服务标识，也不保证邀请成功。紧急状态、发送和响应处理见同条后续步骤。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [往前看：始发侧参与功能何时把按需组呼 INVITE 送往控制功能？](route-on-demand-prearranged-group-invite-at-originating-participating-function.md)
- [往后看：被叫侧参与功能收到 INVITE 时检查什么？](check-incoming-prearranged-group-invite-at-terminating-participating-function.md)
- [查发给用户的邀请怎样加紧急或迫近危险标记](set-priority-and-alert-in-user-invite-at-controlling-mcptt-function.md)
- [查用户邀请收到响应后怎样处理](handle-invited-user-183-and-200-at-controlling-mcptt-function.md)
- [对照发给伙伴组的邀请：目标 PSI 和组 ID 分开](invite-partner-hosted-mcptt-group-at-controlling-function.md)
