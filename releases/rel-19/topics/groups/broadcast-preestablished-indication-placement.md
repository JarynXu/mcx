# 预建立会话发起广播组呼时，广播标志放在哪里

TS 24.379 V19.4.0 §6.2.8.2，Stage 3；MCPTT 用户发起广播组呼，本页只核通过预建立会话发起的预安排组呼。

## broadcast-ind 放在 Refer-To URI 的 body 参数里

预安排组呼通过预建立会话发起。 MCPTT 客户端须按附录 F.1 在 application/vnd.3gpp.mcptt-info+xml MIME 正文中设置 broadcast-ind=true，并将这份正文放入 Refer-To 头字段所含 SIP URI 的 headers 部分，参数名为 body（hname）。这里指定的是 Refer-To 内部正文的位置，不是 SIP 消息的直接 MIME 正文。（§6.2.8.2；步骤 2；引用附录 F.1）

## 适用边界

本页只定位客户端发起时的广播标志，不扩展到整条 REFER 构造、URI 转义或 CF 准入与终端接听。按需发起的标志位置和已核信令步骤见链接。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=89)。

## 相关主题

- [对照按需分支的直接 MIME 正文与信令流程](broadcast-ondemand-signalling.md)
