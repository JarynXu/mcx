# 协商变更 MCPTT 组归属：目标是谁，200 OK 又确认了什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§9.2.1.4、9.2.1.5 描述协商模式下的两个客户端：一端发变更请求，另一端收到请求后征求确认。这里的组归属不是组呼接通。

## 外层地址指向发起方的服务，内层字段指明目标用户

本端 MCPTT 用户要求客户端向另一名 MCPTT 用户发送协商方式的归属变更请求。

客户端必须生成 SIP MESSAGE。其 `Request-URI` 填服务于本端用户的发起侧参与 MCPTT 功能的公共业务标识（PSI）；目标用户的 MCPTT ID 则填在 `application/vnd.3gpp.mcptt-info+xml` 消息体的 `<mcptt-request-uri>` 元素。本版本不支持用这项流程同时请求多名目标用户；这不是限制只能变更一个组。（§9.2.1.4；条首注；请求触发段及 MESSAGE 项 1)、2)）

## 发端另带业务标识和变更命令

发起客户端构造上述 SIP MESSAGE。

它必须在 `P-Preferred-Service` 头中携带 MCPTT 的 ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，另附 `application/vnd.3gpp.mcptt-affiliation-command+xml` 消息体（格式引用附录 F.4），并按 TS 24.229 的规则发送。前一个 XML 消息体标识目标用户，这一个携带变更命令。（§9.2.1.4；MESSAGE 项 2)–5)）

## 目标客户端先回 200 OK，发起端凭 2xx 只报告送达

目标客户端收到 SIP MESSAGE：`P-Asserted-Service` 头中有上述 MCPTT ICSI，且命令消息体中 `<affiliate>` 下有待加入组清单、`<de-affiliate>` 下有待退出组清单。

目标客户端必须回复 200 (OK)，再就两份清单征求确认。发起客户端若收到针对该 MESSAGE 的 SIP 2xx 响应，必须向本端用户提示请求已送达目标用户的一个 MCPTT 客户端。发起时使用 `P-Preferred-Service`，接收判定看 `P-Asserted-Service`；送达不代表目标用户已同意。（§9.2.1.4、§9.2.1.5；§9.2.1.4 末段（收到 2xx）；§9.2.1.5 接收条件 1)、2) 及动作 1)、2)）

## 只对已接受清单中需要改变状态的组行动

客户端已就待加入和待退出的组征求确认，得到两份被接受的清单；用户接受了这次请求。

按 §9.2.1.2 办理：对被接受的待加入清单，只为客户端尚未归属的组执行归属；对被接受的待退出清单，只为客户端已归属的组执行解除归属。两项操作都逐组判断；不能拿收到的原始清单直接执行。（§9.2.1.5；接收后的动作 2)、3)a)、3)b)）

## 适用边界

本页不把送达当成用户同意或状态已变更，也不替服务器侧推断鉴权、转发和最终结果。命令 XML 的完整结构见附录 F.4，不在这两条中展开。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看 Stage 2：协商变更时主系统和目标用户分别决定什么](negotiated-remote-affiliation-change-target-approval.md)
- [查客户端怎样用 PUBLISH 变更目标用户的组归属](mcptt-client-publish-group-affiliation-change.md)
