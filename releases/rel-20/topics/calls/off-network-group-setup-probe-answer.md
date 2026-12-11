# 在 S2 探测期间收到本组通告，终端怎么加入已有组呼？

在 **S2** 收到 `GROUP CALL ANNOUNCEMENT` 时，先比**组 ID**。它与本机为该呼叫保存的组 ID 相同，客户端就停止 TFG3（探测重传）和 TFG1（等待通告）。

这次不用自己生成呼叫标识。客户端须从通告保存 **SDP、呼叫标识、发起者的 MCPTT 用户 ID、刷新间隔、呼叫开始时间**。然后用这份 SDP 建立媒体会话，以**终止方话权参与者**启动话权控制（TS 24.380 §7.2），按 §10.2.2.4.1.2 启动 TFG6、按 §10.2.2.4.1.1.1 启动 TFG2，进入 **S3**。

本分支没有“等用户按接听”或“先发 `GROUP CALL ACCEPT`”的步骤。那要与[S1 下初次收到来呼通告](off-network-group-setup-incoming-announcement.md)区分；[等不到通告而自行发起](off-network-group-setup-probe-timeout.md)的入口则是 TFG1 到期。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.2.2.4.3.2 步骤 1–12。
