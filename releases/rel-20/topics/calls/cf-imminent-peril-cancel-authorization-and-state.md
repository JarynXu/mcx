# 取消组呼的紧迫险情：CF 何时回 403，何时更新组状态和用户缓存？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.8。控制 MCPTT 功能（CF）处理预安排组呼的 SIP re-INVITE；收到的 `application/vnd.3gpp.mcptt-info+xml` 消息体把 `<imminentperil-ind>` 设为 `false`。

## 无撤销权限：回 403 并结束本流程

按 §6.3.3.1.13.6 判定，该紧迫险情组呼撤销请求未获授权。 CF 须以 SIP 403 (Forbidden) 拒绝收到的 re-INVITE。响应按附录 F.1 携带 `application/vnd.3gpp.mcptt-info+xml` 正文，`<mcpttinfo>` 内的 `<mcptt-Params>` 包含值为 `false` 的 `<imminentperil-ind>`。CF 按 TS 24.229 发送 403，跳过本节剩余步骤。这个 `false` 随拒绝响应发出，不表示组状态已经清除。（§10.1.1.4.8；步骤 2)a)–d)）

## 获准撤销且组内险情正在进行：清除组状态

按 §6.3.3.1.13.6 判定，撤销紧迫险情呼叫的请求已获授权，且该组进行中的紧迫险情状态为 `true`。 CF 须把该组进行中的紧迫险情状态设为 `false`。撤销的对象是险情状态；这一步没有要求释放组呼。（§10.1.1.4.8；步骤 3) 及 3)a)）

## 用户缓存记录的对象是这名用户

按 §6.3.3.1.13.6 判定，撤销紧迫险情呼叫的请求已获授权，且该组进行中的紧迫险情状态为 `true`。 CF 须在缓存中记录：该 MCPTT 用户不再有尚未撤销的紧迫险情组呼。这里没有要求清空该组其他用户的缓存。（§10.1.1.4.8；步骤 3) 及 3)b)）

## 本版原文的入口措辞

本节开头以 `<imminentperil-ind>=true` 引出流程，但步骤 2) 和 3) 明文检查 `false`；这里保留这两个撤销分支各自的条件。

## 适用边界

撤销已获授权但组内紧迫险情状态不是 `true` 时，不能由步骤 3) 推定返回哪个状态码。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查撤销成功分支中两类成员各收什么请求](cf-imminent-peril-cancel-notifications.md)
- [查上一条款何时把请求转入本流程](cf-reinvite-imminent-peril-routing-and-warning-149.md)
- [对照发起客户端何时生成撤销请求](cancel-in-progress-imminent-peril-at-prearranged-group-client.md)
