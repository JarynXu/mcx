# 控制功能收到组呼 INVITE：什么时候可以回 500，什么时候必须回 488 或 403？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2：MCPTT 组的控制功能收到发给自己的 SIP INVITE。以下是受理预安排组呼时的前三项检查，以及紧急或紧迫险情指示何时触发请求验证。

## 资源或拥塞：500 是可选拒绝

资源不足导致控制功能无法处理请求，或存在拥塞风险。

控制功能可以用 SIP 500（Server Internal Error）拒绝 INVITE。选择拒绝时，500 可以携带 `Retry-After`；拒绝分支可跳过余下步骤。该条件不要求每次都拒绝，也不要求每个 500 都给出重试时间。（§10.1.1.4.2；步骤 1)）

## 获准的紧急或紧迫险情组呼：本地策略可以选择接受

在步骤 1) 的场景下，来件的紧急或紧迫险情指示为 true，且始发相应组呼的请求已经获准。

注 1 说明控制功能可按本地策略选择接受。紧急组呼始发授权按 §6.3.3.1.13.2 判定，紧迫险情组呼始发授权按 §6.3.3.1.13.5 判定。指示为 true 不等于已经授权，已授权也不等于必须接受。（§10.1.1.4.2；步骤 1) 注 1）

## 媒体检查：须同时满足两个条件

该 INVITE 继续到步骤 2)。

控制功能须检查媒体参数是否可接受，以及 SDP offer 中是否提供 MCPTT 语音编解码器。任何一项不满足，就须用 SIP 488（Not Acceptable Here）拒绝，并跳过余下步骤。（§10.1.1.4.2；步骤 2)）

## Accept-Contact：缺任一指定特征就回 403

该 INVITE 继续到步骤 3)。

若 Accept-Contact 不含 `g.3gpp.mcptt` 媒体特征标签，或不含带指定值 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref` 标签，控制功能须回 SIP 403（Forbidden）并停止后续处理。不是两项都缺才拒绝。（§10.1.1.4.2；步骤 3)a)、3)b)）

## 紧急或紧迫险情元素存在：须验证请求

INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中含有 `<emergency-ind>` 或 `<imminentperil-ind>` 元素。

控制功能须按 §6.3.3.1.17 验证请求。步骤 4) 看的是元素有没有出现，并未要求它的值为 true；这一点不同于步骤 1) 注 1 的策略条件。（§10.1.1.4.2；步骤 4)）

## 适用边界

本页到步骤 4) 为止。通过这些检查不等于组呼已获准建立。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [先区分入站请求中的主叫、组和紧急指示](cf-incoming-intake-users-group-and-progress.md)
- [另一角色：被叫侧参与功能收到组呼邀请时查什么](check-incoming-prearranged-group-invite-at-terminating-participating-function.md)
