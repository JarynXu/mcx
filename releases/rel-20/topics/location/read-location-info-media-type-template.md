# MCPTT 位置正文：媒体类型怎么拼，charset 必须带吗？

Rel‑20 TS 24.379 V20.1.0 §F.3.4 是 MCPTT 位置正文的媒体类型注册模板。这一页解释模板各栏；SIP 消息的实际字段收在相关信令主题。

## 区分模板印出的子类型与 SIP 消息里的 Content-Type

查 §F.3.4 的媒体类型名称与子类型两栏。

类型栏写 `Application`；子类型栏原样写作 `vnd.3gpp. mcptt-location-info+xml`，在 `3gpp.` 后有一个空格。不要从模板这一行拼 SIP 头；同版终端接收配置流程使用的拼写见相关主题。（§F.3.4；Media Type Name、Subtype name 两栏）

## 没有必填参数；charset 可选，binary 是编码说明

需要判断一个 MCPTT 位置 MIME 正文有哪些参数。

模板未列必填参数。可选参数 `charset` 的含义与 RFC 7303 §9.1 的 `application/xml` 相同。`binary` 填在 Encoding considerations 栏，不是要加到 Content-Type 的参数。模板还说明该媒体类型不使用压缩。（§F.3.4；Required parameters、Optional parameters、Encoding considerations；Security considerations 末段）

## 接收方遇到不认识的 XML 元素或属性，忽略该项

接收方处理这种 MIME 正文中的 XML，遇到不认识的元素或属性。

模板的互通性说明要求接收方忽略未知元素和未知属性，另指向 RFC 7303 §9.1 的通用 XML 互通性说明。它说的是未知项，不是允许忽略接收流程明确要求的内容。（§F.3.4；Interoperability considerations）

## XML 不含可执行内容，传输保护另有依据

判断媒体类型本身说明了什么，而不是判断某条消息实际上用了何种保护。

模板称内容不含活动或可执行指令。它同时引用 RFC 7303 的通用 XML 安全说明和 RFC 3261 的 SIP 安全说明；协议参数的隐私、完整性保护及认证等机制指向 TS 24.229。媒体类型名称本身不证明一条消息已经受保护。（§F.3.4；Security considerations：XML、SIP、内容特性及保护机制）

## Published specification 栏不是本次核读的版本

在 Rel‑20 这份原文里读到模板的 Published specification 或 Provisional registration 栏。

模板的 Published specification 栏引用 TS 24.379 V13.0.0，Provisional registration 栏填 `N/A`；本页的条款证据仍来自 TS 24.379 V20.1.0。不能凭这两栏把知识归到 Rel‑13，或宣布 IANA 当前已登记。（§F.3.4；Published specification、Provisional registration 两栏）

## 适用边界

模板不是 IANA 注册库的实时记录；它不能证明当前登记状态，也不是一条 SIP 消息示例。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查接收配置时的 Content-Type：application/vnd.3gpp.mcptt-location-info+xml（没有空格）](mcptt-client-receive-or-request-reporting-configuration.md)
- [查终端单发位置报告时，正文和 Content-Type 分别怎么写](send-mcptt-location-report-on-another-request-or-standalone.md)
- [查该位置正文的 XML 根结构](read-mcptt-location-xml-root-and-core-types.md)
