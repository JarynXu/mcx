# MCPTT 位置上报：平时和紧急时各报什么，两次发送至少隔多久？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§F.3.3：读 Configuration 里两组位置上报参数。它们选的是终端要报什么，不是终端已经测到了什么。

## 先选场景：非紧急和紧急各有一组参数

服务器要在位置配置中说明希望终端上报哪些信息。

非紧急时看 `NonEmergencyLocationInformation`，紧急时看 `EmergencyLocationInformation`。两个配置块本身都可选，正文给两块列出的上报字段相同；每块内的选择用于它自己的场景。（§F.3.3；Configuration 的 1) NonEmergencyLocationInformation 和 2) EmergencyLocationInformation，各自列 a)–j)）

## 要报 LTE 小区、广播区域或坐标，选配置块的直接子元素

在任一场景中选择位置上报内容。

`ServingEcgi` 要求报告服务 LTE 小区的 ECGI，`NeighbouringEcgi` 要求报告邻区 ECGI，后者可重复。`MbmsSaId` 选服务 MBMS 区域标识，`MbsfnArea` 选 MBSFN 区域标识。`GeographicalCoordinate` 选 TS 23.032 §6.1 定义的地理坐标。这五项都可选。（§F.3.3；Configuration 1) a)–e) 和 2) a)–e)；两处 e) 指向 TS 23.032 §6.1）

## 最小发送间隔是下限，不是定时器的上报周期

配置包含非紧急或紧急位置上报参数块。

每个出现的块都必须带 `minimumIntervalLength`，单位是秒。它规定 MCPTT 客户端两次发送位置报告之间至少要等多久。例如值为 30，含义是两次发送至少相隔 30 秒，不是每 30 秒必须发一份。（§F.3.3；Configuration 1) f) 和 2) f)：minimumIntervalLength）

## 要报 NR 小区、5G 广播区域或运动信息，进 anyExt 选

在任一场景中选择扩展的上报内容。

配置块的 `anyExt` 里，`ServingNcgi` 选服务 NR 小区的 NCGI，`NeighbouringNcgi` 选邻区 NCGI，可重复；`NR5GMbsfsaArea` 选 5G MBS 频率选择区域标识，`R_BearingAndSpeed` 选方位与速度。四项均可选。（§F.3.3；Configuration 1) g)–j) 和 2) g)–j)：anyExt 子元素）

## 适用边界

本页按 F.3.3 的语义正文解释字段及其可选、必填和可重复条件，不是 F.3.2 的 XSD 校验规则。触发上报的条件另行配置。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [要替换、增补或删除现有参数，看 Full 和 Update](replace-extend-or-remove-mcptt-location-configuration.md)
- [收到实际报告后，去 CurrentLocation 里读小区、坐标和运动信息](read-current-location-fields-in-mcptt-location-report.md)
- [查非紧急状态下哪些事件可触发上报](read-non-emergency-mcptt-location-triggers.md)
- [查紧急状态的触发配置和事件组](read-mcptt-emergency-location-reporting-triggers.md)
