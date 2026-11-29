# MCPTT SIP 位置配置：Full 和 Update 分别怎么处理？

**在 MCPTT 的 SIP 位置 XML 里，`ConfigScope="Full"` 用整份配置替换原配置；`ConfigScope="Update"` 是在原配置上追加。要删除既有配置元素，条文要求用 `Full`。** 这些是 TS 24.379 V19.4.0 附录 F.3.3 的取值和语义。

## 先分正文分支，再看配置字段

根是 `<location-info>`。`<Configuration>`、`<Request>`、`<Report>` 是 F.3.2 的同层 `xs:choice` 选项；F.3.3 写这三种已命名元素不能并列。XSD 另列了扩展选项；这不等于任意扩展都符合客户端的配置收件条件。

选 `<Configuration>` 时，`tConfigurationType` 的序列先列可选的 `<NonEmergencyLocationInformation>`、可选的 `<EmergencyLocationInformation>`，再列必须有的 `<TriggeringCriteria>`。前两个都省略，仍须有 `<TriggeringCriteria>`。

## 缺属性或同名项怎么办？

`ConfigScope` 是 `<Configuration>` 的 **XML 属性**。F.3.2 把它的字符串值列为 `Full` 和 `Update`，大小写如上。此声明没写 `use`，按 XSD 的通常规则为可选；声明没有 `default` 或 `fixed`。属性可省略不等于省略时会选 `Full` 或 `Update`。F.3.3 没有为省略另定动作，也没规定 `Update` 碰到同一个键或同一个触发 ID 时怎样合并、覆盖或去重。

要查收到配置后何时保存并设置触发与计时器，见[客户端的 SIP 收件处理](mcptt-location-configuration-trigger-and-reception.md)；要查参与功能发配置时的头字段和正文，见[配置发送](mcptt-location-reporting-configuration-to-client.md)。[LMS HTTP 的 JSON `configScope`](lms-registration-configuration.md)用另一份规范的 `FULL`、`UPDATE`。不能把这两个大写值填入这里的 XML 枚举。

依据：[TS 24.379 V19.4.0 F.3.2 根元素与 tConfigurationType，印刷页 748](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=749)；[F.3.3 开头的配置语义，印刷页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)。
