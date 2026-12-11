# 聊天组呼的 re-INVITE 带紧迫险情指示时，控制功能何时拒绝，何时用 UPDATE 修正优先级？

**发起紧迫险情组呼未经授权，控制功能须回 403；进入第 2 步后发现优先级不合要求，须发 UPDATE。** 两者检查的不是同一件事。

本节处理控制 MCPTT 功能收到的、带紧迫险情指示的 SIP re-INVITE。术语定义句写的是入站 **INVITE**，将紧迫险情指示定位到 `application/vnd.3gpp.mcptt-info+xml` 正文的 `<imminentperil-ind>` 元素；标题和紧接着的接收动作写的是 **re-INVITE**。

**第 1 步：发起请求未经授权。** 若按 §6.3.3.1.13.5 判定来件包含未经授权的紧迫险情组呼发起请求，控制功能须拒绝这条 re-INVITE。SIP 403 (Forbidden) 须带符合附录 F.1 的 `application/vnd.3gpp.mcptt-info+xml` 正文，把 `<mcpttinfo>/<mcptt-Params>/<imminentperil-ind>` 的值设为 `false`，按 TS 24.229 发出响应，跳过其余步骤。这里的 `false` 填在 **403 正文**里，不是拒绝所要求的入站指示值。

**第 2 步：核对优先级。** 入口条件按原文顺序是：组的紧急状态为 `false`，且来件的紧迫险情指示为 `true`，或组的紧迫险情状态为 `true`。原文没有用括号指定这组“且／或”的结合顺序。

进入这一步，控制功能须核对来件的 `Resource-Priority` 头。命名空间须是 RFC 8101 规定的 MCPTT 专用命名空间，优先级须是给紧迫险情呼叫指定的级别。刚进入紧迫险情状态和已处于该状态都要检查（步骤 2a 后的注 3）。

缺头或任一取值不合要求时，控制功能须执行 §6.3.3.1.8，把该过程生成的 SIP UPDATE 按 TS 24.229 发给**原 re-INVITE 的发起方**。收到**对这条 UPDATE 的 200 (OK)** 后，才继续其余步骤。这条 200 不是对 re-INVITE 的最终应答。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.3 的定义、接收引句、步骤 1、2 引句、2a i–iii 及紧接 2a 的注 3。上一步见[一般聊天组呼重邀何时转入紧迫险情流程](chat-control-reinvite-priority-check-and-peril-diversion.md)。 优先级核对完成后，见[控制功能怎样按组状态选择需要通知的成员](chat-control-reinvite-imminent-peril-state-and-members.md)。
