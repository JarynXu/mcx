# MCPTT 客户端如何订阅组动态数据？为什么 Expires 为 0 有两种含义？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.1.6。这里订阅的是某个 MCPTT 组的动态数据，不是申请加入或退出该组。

## Request-URI 指向服务，正文指明目标组

MCPTT 客户端要发起对某个组动态数据变化的订阅。

客户端须生成初始 SIP SUBSCRIBE。Request-URI 填服务于该用户的发起侧参与 MCPTT 功能的公共服务标识（PSI）；不是填组 ID。目标组的 MCPTT 组 ID 写在 application/vnd.3gpp.mcptt-info+xml 正文的 `<mcptt-request-uri>` 元素中。P-Preferred-Service 头须携带 MCPTT 的 ICSI：urn:urn-7:3gpp-service.ims.icsi.mcptt。（§9.2.1.6；初始 SUBSCRIBE 引言及 1)–3)）

## 过滤通知范围和声明接受的数据类型是两件事

客户端构造初始 SUBSCRIBE。

客户端须带 application/simple-filter+xml 正文，用目标组 ID 指明对 presence 事件包通知内容的逐组限制（见 §9.3.2）。另须在 Accept 头中列入 application/pidf+xml。前者限定想看哪个组的通知信息，后者声明可接收的正文类型。（§9.2.1.6；初始 SUBSCRIBE 6)、7)）

## 初始请求：0 表示只取当前状态

初始 SUBSCRIBE 要区分一次查询与持续接收。

只取当前状态时，Expires 必须设为 0；既要当前状态、又要后续通知时，必须设为 4294967295。注 1 说明后一个数是该头字段的最大值，不是服务器已经承诺的有效期。（§9.2.1.6；初始 SUBSCRIBE 4)、注 1、5)）

## 已有订阅：在对话内续订或退订，0 表示退订

客户端要续订或取消已有订阅。

客户端须生成对话内的 SIP SUBSCRIBE，并在 Accept 头中列入 application/pidf+xml。要当前状态和后续通知时，Expires 必须设为 4294967295；要退订时则必须设为 0。因此不能只凭数值 0 判断用途，还要区分这是初始请求还是对已有订阅的操作。（§9.2.1.6；对话内 SUBSCRIBE 引言及 1)–3)、注 2）

## 从 NOTIFY 的 PIDF 正文确定对应组的数据

客户端收到 SIP NOTIFY，其中包含 application/pidf+xml 正文，且正文按 §9.3.1 给出逐组动态数据信息。

客户端须从正文确定正文中所指 MCPTT 组的动态数据。这里的判断依据是通知正文，不是先前请求里的有效期或过滤条件。（§9.2.1.6；收到 SIP NOTIFY 的末段）

## 适用边界

本条规定客户端怎样构造请求和读取通知，不给出服务器实际授予的订阅时长。过滤条件和动态数据的结构分别引用 §9.3.2、§9.3.1，本页不展开。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看 Stage 2 的客户端订阅、通知与取消流程](group-dynamic-data-client-procedures.md)
- [查客户端怎样判定组归属状态](mcptt-client-determines-user-group-affiliation.md)
