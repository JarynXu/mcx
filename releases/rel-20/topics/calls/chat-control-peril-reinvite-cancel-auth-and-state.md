# 聊天组呼撤销紧迫险情状态时，403 为什么也带 false？获准后改什么？

看 SIP 响应，不能只看 XML。聊天组会话的 re-INVITE 在 `application/vnd.3gpp.mcptt-info+xml` 正文中带 `<imminentperil-ind>false</imminentperil-ind>`，表示**请求撤销**。控制 MCPTT 功能按 §6.3.3.1.13.6 判定权限。

- **未获准（步骤 3）：** 须用 403 (Forbidden) 拒绝来件。按附录 F.1，在响应正文的 `mcpttinfo/mcptt-Params/imminentperil-ind` 中也须填 **`false`**，然后按 TS 24.229 发出 403，跳过后续步骤。这个分支不要求组状态先为 `true`。403 里的 `false` 既不表示成功，也不是对组当前状态的判定。不要套用[紧急组呼撤销](chat-control-reinvite-emergency-cancel-auth-and-cache.md)的返回值。
- **已获准，且组的进行中紧迫险情状态为 `true`（步骤 4a）：** 须检查来件带有 `Resource-Priority`，命名空间是 RFC 8101 的 MCPTT 专用命名空间，级别是**普通优先级 MCPTT 组呼**指定的值。如果缺头域或任一值不符，须执行 §6.3.3.1.8，等**该过程所发 UPDATE 的 200 (OK)** 才继续。检查已通过则不用在这一步等 UPDATE。
- **随后（步骤 4b–c）：** 将组的进行中紧迫险情状态设为 `false`；缓存“该 MCPTT 用户已无尚未结束的紧迫险情组呼”这一信息。前者改组状态，后者记用户状态，不是删除用户 ID 或清除告警。

用词差异：注 3 说的是 *in-progress emergency group state cancellation*。步骤 4 的条件与动作写的是 *imminent peril*，不能据此把撤销对象换成紧急组状态。

后续按成员是否已加入[分发 re-INVITE 或 MESSAGE](chat-control-peril-reinvite-cancel-member-signalling.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.3 步骤 3、4 引句、4a–c、注 3。
