# 升级聊天组呼时，客户端的 re-INVITE 怎么写 SDP，什么时候要带位置？

MCPTT 用户要求把受限聊天组呼升级为紧急组呼或紧迫险情组呼。客户端通过相应权限检查后，在按需会话或预建立会话内发起 SIP re-INVITE。

**两种会话的请求都须带 SDP offer。** 对按需会话，客户端按 TS 24.229 和本规范 §6.2.1 的补充规定生成 offer（步骤 5）。对预建立会话，客户端按 TS 24.229 生成 offer，须以该会话已协商的参数为基础（步骤 6）。步骤 6 后的注释点出 offer 中的两段：MCPTT 语音流和媒体话权控制实体的媒体级描述段，预期各自与此前协商的对应段相同；这里没有要求整份 SDP 原样照抄。

**隐式话权请求和位置报告有不同的触发条件。** 需要隐式申请话权时，客户端须按 §6.4 作出指示。此时再检查两件事（步骤 7）：

1. 按主叫用户的 MCPTT ID 找到其 MCPTT 用户配置档（见 TS 24.484）；档案中 `<ruleset>` 下的 `<allow-location-info-when-talking>` 是否明确为 `true`？
2. 这条 re-INVITE 是否还没携带位置信息？

两项都成立时，须加入 `application/vnd.3gpp.mcptt-location-info+xml` 正文，根元素 `<location-info>` 内含 `<Report>`。请求已经带了位置，就不满足第 2 项；这不免除对所需隐式话权请求作出指示。

**发送前须带 `Resource-Priority`。** 步骤 8 要求带这个头字段并遵守 §6.2.8.1.2，没有附加会话类型或话权条件。对紧迫险情升级，前面的步骤 4)b) 还针对同一头字段引用 §6.2.8.1.12。原文没有说这两处引用谁覆盖谁，也没有要求构造两个头字段。客户端随后须按 TS 24.229 发送 re-INVITE（步骤 9）。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.2.1.4 步骤 5–9 和步骤 6 后的注释；优先级引用对照步骤 4)b)。

相关：[紧急与紧迫险情升级分别检查什么权限、填写哪种信息正文](chat-group-upgrade-permission-body-and-priority.md)；[发出重邀后如何处理响应及会话内 INFO](chat-upgrade-reinvite-responses-and-session-info.md)。
