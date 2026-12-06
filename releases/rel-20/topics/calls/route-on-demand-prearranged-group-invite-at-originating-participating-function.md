# 按需组呼到了始发参与功能：何时找控制功能，何时走重组流程？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.1。对象是收到始发侧按需预安排组呼 INVITE 的参与 MCPTT 功能（PF）；收到的 mcptt-info 正文中 `<session-type>` 为 `prearranged`，且处理已到组标识分流处。

## 先看 associated-group-id 是否存在，不是看组 ID 字符串长什么样

PF 要判断来向请求的 `<mcptt-request-uri>` 表示哪类组标识。

没有 `<associated-group-id>` 时，此处的组标识既不是临时 MCPTT 组标识（TGI），也不是基于预配置组的重组标识。存在该元素时，组标识属于这两类之一，走重组分支。判断依据是元素有无；被分类的是 `<mcptt-request-uri>` 中的标识。（§10.1.1.3.1.1；两段以是否包含 associated-group-id 起首的分支条件）

## 无关联组元素：按组找控制功能，找不到就返回 404 并停止

来向 INVITE 没有 `<associated-group-id>`。

PF 须确定与该组标识关联的控制 MCPTT 功能（CF）的公共服务标识（PSI）。无法识别该 CF 时，须拒绝请求，返回 404 (Not Found)，Warning 按 §4.4 携带 `142 unable to determine the controlling function`，不再执行后续步骤。（§10.1.1.3.1.1；无 associated-group-id 分支步骤 1)）

## 跨信任域时，PSI 可以标识伙伴入口，本系统另可经出口发出

无关联组元素，PF 能确定目标 PSI。

注 6 说明 PSI 可以标识主系统或伙伴系统中的 CF。若 CF 在不同信任域的伙伴系统，PSI 也可以标识伙伴系统的入口 MCPTT 网关；主系统可经自己的出口 MCPTT 网关路由该 SIP 请求。不是说每个跨系统呼叫都必须经过两个网关。怎样确定 CF 或伙伴入口网关的 PSI、主系统怎样经出口路由，均不在本规范范围内。（§10.1.1.3.1.1；无 associated-group-id 分支注 6–10）

## 无关联组元素：生成新 INVITE，以 CF 的 PSI 为 Request-URI

普通分支已识别控制功能，PF 构造出向 INVITE。

PF 须按 §6.3.2.1.3 生成 INVITE，把 Request-URI 设为控制功能的 PSI。这里保留原文交叉引用：此分支步骤 3) 写的是 “determined in step 8”，而确定 PSI 的动作写在本分支步骤 1)；不把编号差异解释成另一次寻址。（§10.1.1.3.1.1；无 associated-group-id 分支步骤 1)–3)）

## 无关联组元素：哪两个应答模式头不能复制？主叫身份和 SDP 怎么填？

PF 在普通分支生成出向 INVITE。

即使来向请求带有 Answer-Mode 或 Priv-Answer-Mode，也不得从来向拷贝这两个头。出向 `application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcptt-calling-user-id>` 须填主叫用户的 MCPTT ID。须按 §6.3.2.1.1.1 带上基于客户端来向 SDP offer 的新 offer。（§10.1.1.3.1.1；无 associated-group-id 分支步骤 4)a)、4)b)、5)、6)）

## 有关联组元素：改用重组专用的 INVITE 构造条款

来向 INVITE 含 `<associated-group-id>`，`<mcptt-request-uri>` 标识 TGI 或基于预配置组的重组。

PF 须按 §6.3.2.1.10 生成 INVITE，按 §6.3.2.1.1.1 带上基于客户端来向 SDP offer 的 offer，再按 TS 24.229 转发 INVITE。不要把无关联组元素分支中的 §6.3.2.1.3 当作此分支的构造依据。（§10.1.1.3.1.1；有 associated-group-id 分支步骤 1)–3)）

## 适用边界

本条规定发出哪类请求，不给出查找控制功能或网关地址的算法。Request-URI 是信令目标，不是下一物理跳；SDP offer 基于来向 offer，也不等于逐字转发或媒体已建立。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照客户端到参与功能的首段寻址，不要把它和参与功能发往控制侧的寻址混在一起。](start-on-demand-prearranged-group-invite-at-originating-mcptt-client.md)
- [查参与功能收到的组标识最初位于哪个正文字段。](compose-on-demand-prearranged-group-invite-body-at-client.md)
- [查路由前隐式归属的条件和失败结果](trigger-implicit-affiliation-for-originating-on-demand-prearranged-group-call.md)
- [查非 TGI 分支怎样处理别名、优先级和位置](forward-alias-resource-priority-and-location-in-originating-group-invite.md)
- [查向控制侧发出 INVITE 后怎样处理响应](handle-originating-on-demand-group-invite-response-at-participating-function.md)
