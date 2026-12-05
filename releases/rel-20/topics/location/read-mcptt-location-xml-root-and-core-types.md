# MCPTT 位置 XML 怎么读：根元素、三种正文和标识符的确切拼写

Rel‑20 TS 24.379 V20.1.0（Stage 3）§F.3.1、§F.3.2。本页读 XSD 的根元素和三种核心类型；“必填、可选、可重复”均指这里的模式声明。

## 先认根元素和命名空间

要识别 MCPTT 位置信息 XML，而不是读取 SIP 报头。

§F.3.1 说明本附录定义位置信息的 XML 模式和 MIME 类型。§F.3.2 把根元素命名为 `location-info`；目标命名空间为 `urn:3gpp:ns:mcpttLocationInfo:1.0`。局部元素默认带命名空间（`qualified`），局部属性默认不带（`unqualified`）。读元素要认命名空间和本地名，不要把示例前缀当成元素名的一部分。（§F.3.1、§F.3.2；F.3.1 定义范围、F.3.2：xs:schema 的 targetNamespace、elementFormDefault 和 attributeFormDefault；全局元素 location-info）

## 根节点写的是可重复的选择组，不是整份 XML 只能出现一次的 choice

只按 F.3.2 判断根节点的内容模型。

`location-info` 的 `xs:choice` 标为 `minOccurs="0"`、`maxOccurs="unbounded"`。选项有 `Configuration`、`Request`、`Report`，另有外部命名空间通配项和 `anyExt`。一次选择取一个选项，整组却可重复；不能从单词 choice 推出一份文档只能出现一个业务子元素。业务上的互斥要求须另读语义条款。（§F.3.2；location-info / xs:complexType / xs:choice 及其五个选项）

## 配置的 ConfigScope 是属性，TriggeringCriteria 是子元素

正在读 `Configuration` 的 `tConfigurationType`。

按序列，`NonEmergencyLocationInformation` 和 `EmergencyLocationInformation` 都可省略；`TriggeringCriteria` 自身须出现一次。属性 `ConfigScope` 枚举 `Full`、`Update`，未标为必填，也没有声明默认值。未写属性不等于 XSD 自动填入 Full。（§F.3.2；tConfigurationType 的 sequence、TriggeringCriteria 和 ConfigScope 属性枚举）

## 请求的关联号是 RequestId；refresh 可选

正在读 `Request` 的 `tRequestType`，或核对区域过滤类型。

请求属性 `RequestId` 是必填字符串，`refresh` 是可选布尔值。请求类型的子序列列出外部命名空间通配项和可选的 `anyExt`；`LocationFilter` 是另行声明的全局元素，不是该序列中按名列出的直接子元素。它使用的 `tLocationFilterType` 先列字符串 `AreaIdentifier`、再列布尔值 `AreaIn`，这两项在该类型中均须出现。（§F.3.2；tRequestType / RequestId、refresh 及扩展项；全局 LocationFilter 与 tLocationFilterType）

## 报告用 ReportID，不是把 RequestId 的前半段换成 Report

正在读 `Report` 的 `tReportType`，需要区分属性与子元素。

XSD 中，`ReportID` 是可选的字符串属性（结尾是大写 ID），`ReportType` 是必填属性，值为 `Emergency` 或 `NonEmergency`。子序列里，`TriggerId` 可出现零次或多次，`mcptt-reporting-uri` 可省略，`CurrentLocation` 须出现一次。要求有这个容器，不等于每份报告都要有某一特定坐标。涉及流程条文或语义段的不同拼写时，应分别标出出处。（§F.3.2；tReportType / xs:sequence 和 ReportID、ReportType 属性声明、枚举）

## 适用边界

XSD 描述结构，不单独决定一次业务过程允许发送哪些内容。根节点选择组的可重复性不是混发配置、请求、报告的业务授权。此处未验证整份模式或任何实现。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查配置作为 SIP 消息到达或由授权终端发起时怎样处理](mcptt-client-receive-or-request-reporting-configuration.md)
- [查请求方怎样填写目标、请求关联号和可选区域筛选](mcptt-client-request-position-by-user-list-or-activated-alias.md)
- [查终端位置报告何时随其他 SIP 请求发送、何时单发](send-mcptt-location-report-on-another-request-or-standalone.md)
- [查配置的语义：完整替换、追加和删除](replace-extend-or-remove-mcptt-location-configuration.md)
- [查请求、报告和关联值在语义段落中的写法](correlate-location-request-and-report-and-identify-reporting-client.md)
- [查该 XML 的媒体类型与注册模板](read-location-info-media-type-template.md)
