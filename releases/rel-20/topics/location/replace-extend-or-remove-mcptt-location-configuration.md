# MCPTT 位置配置：Full 替换，Update 增补，删旧元素用哪个？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§F.3.3 开头两段。先按位置正文的用途区分配置、请求、报告；只有配置这一支要区分全量替换和增量补充。

## 先认正文：配置、请求、报告在语义上三选一

读取 MCPTT 位置信息 XML 文档。

根元素是 `<location-info>`。§F.3.3 在它的三个业务子元素 `<Configuration>`、`<Request>`、`<Report>` 中只允许出现其中之一。要下发规则，看配置；不要把请求上报或返回报告也读成配置操作。（§F.3.3；首段：根元素和三种业务子元素的互斥关系）

## ConfigScope 是配置的属性：Full 替换，Update 增补

根元素内是 `<Configuration>`，配置给出了 `ConfigScope`。

`ConfigScope` 是 `<Configuration>` 的属性，不是子元素。取值 `Full` 表示这份配置是完整配置，用它替换先前的位置配置；取值 `Update` 表示在先前配置上增补，而不是先清空再装入。（§F.3.3；第二段：ConfigScope 属性、Full 和 Update 的含义）

## 要删除旧配置元素，必须用 Full

先前配置里已有一个元素，现在要去掉它。

须发 `Full` 配置，用希望保留的完整配置替换旧配置。只在 `Update` 中省略该元素，不构成删除。（§F.3.3；第二段：删除配置元素需要 Full 配置）

## 适用边界

这两段讲业务语义，没有给省略 ConfigScope 的情形指定默认值。SIP MESSAGE 的接收条件与终端保存流程另见相关主题。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查终端怎样识别配置消息、保存配置并设置触发条件](mcptt-client-receive-or-request-reporting-configuration.md)
- [查参与 MCPTT 功能下发配置时的 SIP 地址、消息正文和 TriggerId](mcptt-location-reporting-configuration-to-client.md)
- [查同版 XSD 的根结构与属性声明](read-mcptt-location-xml-root-and-core-types.md)
