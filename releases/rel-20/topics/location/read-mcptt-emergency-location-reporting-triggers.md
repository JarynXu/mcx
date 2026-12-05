# MCPTT 客户端处于紧急状态时，哪些变化可以配置成位置上报触发条件？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§F.3.3：只读位置配置 Configuration 第 4)a) 项下的紧急上报条件 I) 至 XII)。这里的“紧急”指 MCPTT 客户端上报时所处的状态。

## 规则容器必带，不等于每种触发都必选

读的是位置 XML 中的 Configuration，而不是 Request 或 Report。

第 4) 项要求 Configuration 包含 `anyExt`；其中必须有 `EmergencyTriggeringCriteria`。正文特别说明，这个紧急规则元素未在 XML schema 中声明。其下 I) 至 XII) 所列触发类别均为可选。下文写“须带 TriggerId”，指相应触发项一旦出现，其 `TriggerId` 属性必须取唯一字符串，并不是必须启用该项。（§F.3.3；Configuration 4) anyExt、4)a) EmergencyTriggeringCriteria；4)a) I)–XII) 各项的可选性；I) A) 的 TriggerId 属性为例）

## 小区：ECGI 与 NCGI 用不同元素

紧急规则含 CellChange。

用 `AnyCellChange` 表示任意小区变化。按指定 ECGI 匹配进入、离开，用 `EnterSpecificCell`、`ExitSpecificCell`；按指定 NCGI 匹配进入、离开，用 `CellChange/anyExt` 下的 `EnterSpecificNRCell`、`ExitSpecificNRCell`。这五个可选触发项各自须带 TriggerId。（§F.3.3；EmergencyTriggeringCriteria I) CellChange：A)–C) 及原文编号 IV)、V) 的 NR 扩展项）

## 跟踪区与 PLMN：分清“任意变更”和“进入／离开指定标识”

要按跟踪区、PLMN 或 5G 跟踪区的变化触发上报。

在 `TrackingAreaChange` 中，`AnyTrackingAreaChange` 匹配任意变化，`EnterSpecificTrackingArea`、`ExitSpecificTrackingArea` 匹配指定跟踪区 ID。换成 `PlmnChange`，相应三项是 `AnyPlmnChange`、`EnterSpecificPlmn`、`ExitSpecificPlmn`，指定的是 PLMN ID。5G 则看 `NR5GTrackingAreaChange`：`Any5GTrackingAreaChange` 匹配任何进入或离开 5G 跟踪区的变化；`EnterSpecific5GTrackingArea`、`ExitSpecific5GTrackingArea` 匹配指定的 5G 跟踪区 ID。三组叶项均为可选，出现时各自须带 TriggerId。（§F.3.3；EmergencyTriggeringCriteria II) TrackingAreaChange A)–C)、III) PlmnChange A)–C)、XI) NR5GTrackingAreaChange A)–C)）

## MBMS 和 MBSFN：追加区域的位置和名字不同

要按 MBMS 服务区域或 MBSFN 区域变化触发上报。

`MbmsSaChange` 的 `AnyMbmsSaChange` 匹配任意 MBMS 服务区域变化；`EnterSpecificMbmsSa`、`ExitSpecificMbmsSa` 匹配指定服务区域 ID，可在 MbmsSaChange 自身的 anyExt 中追加同名的进入、离开项。对 `MbsfnAreaChange`，任意变化项 `AnyMbsfnAreaChange` 本身在该类别的 anyExt 内；直接列出的指定区域项名为 `EnterSpecificMbsfnArea`、`ExitSpecificMbsfnArea`，扩展里可追加的项在本版正文却写作 `EnterSpecificMbsfnSa`、`ExitSpecificMbsfnSa`。不要把两处拼写合一。上述触发项出现时各自须带 TriggerId。（§F.3.3；EmergencyTriggeringCriteria IV) MbmsSaChange A)–E)；V) MbsfnAreaChange A)–E)，特别对照 B)/C) 与 D)/E) 的 Area、Sa 字尾）

## 5G MBSFSA：类别在扩展中，类别内部还可以有扩展

要匹配任意、指定或追加的 5G MBSFSA。

先在紧急规则的 anyExt 中找 `NR5GMbsfsaAreaChange`。该类别直接列出的 `EnterSpecific5GMbsfsaArea`、`ExitSpecific5GMbsfsaArea` 匹配进入、离开指定区域。任意变化项 `Any5GMbsfsaAreaChange` 在该类别内部的 anyExt 中；这里也可追加同名的指定进入、离开项。每个实际配置的触发项须带 TriggerId。（§F.3.3；EmergencyTriggeringCriteria X) NR5GMbsfsaAreaChange；A) 内层 anyExt、B)/C) 指定区域、D)/E) 追加区域）

## 周期和移动距离：一个按秒，一个按米

需要定期上报，或按已移动的距离触发上报。

`PeriodicReport` 的值是上报间隔，单位为秒；启用后须周期发送位置报告。`TravelledDistance` 的值是触发上报的移动距离，单位为米。两项均可选，出现时各自须带 TriggerId。它们不是下面那个自适应组合触发器。（§F.3.3；EmergencyTriggeringCriteria VI) PeriodicReport；VII) TravelledDistance；对照 XII) AdaptiveTrigger）

## 紧急状态下，非紧急呼叫也可成为触发事件

紧急规则中配置了 McpttSignallingEvent。

该项列出四种可选事件：`InitialLogOn` 是初次登录；`GroupCallNonEmergency`、`PrivateCallNonEmergency` 是非紧急组呼、非紧急私呼；`LocationConfigurationReceived` 是收到位置配置。出现的事件项各自须带 TriggerId。“非紧急”修饰这两种呼叫，不改变客户端采用紧急上报规则的前提。（§F.3.3；EmergencyTriggeringCriteria VIII) McpttSignallingEvent A)–D)）

## “任意地理区域变化”仍须有区域定义，但不一定在本项

地理变化由 GeographicalAreaChange 下的可选项触发。

`AnyAreaChange` 出现时，至少一个带子元素的 `GeographicalArea` 必须存在：可放在本触发项，也可放在另一个当前启用的触发项。只匹配指定区域时，`EnterSpecificAreaType` 在进入该区时触发，`ExitSpecificAreaType` 在离开时触发，各自包含对应区域定义。这三个触发项出现时各自须带 TriggerId。（§F.3.3；EmergencyTriggeringCriteria IX) GeographicalAreaChange A)–C)；区域定义的结构由 B) 指向 Configuration 第 3) 项）

## 紧急自适应触发沿用非紧急规则的参数含义

紧急规则的 anyExt 中配置了可选的 AdaptiveTrigger。

它组合时间与距离来触发紧急位置上报。对应元素及子元素的含义和行为与非紧急 `TriggeringCriteria` 下的 `AdaptiveTrigger` 相同。查参数和计算规则应读同条第 3)m) 项，不另设一套紧急算法。（§F.3.3；EmergencyTriggeringCriteria XII) AdaptiveTrigger 明文回指非紧急 TriggeringCriteria 的对应元素、子元素；对应 3)m)）

## 适用边界

触发条件说明何事引起上报，不列出报告要带哪些位置字段，也不表示终端已进入紧急状态或已发出报告。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查整份位置配置的替换、增补与删除](replace-extend-or-remove-mcptt-location-configuration.md)
- [查触发之后，终端何时能发送位置报告](mcptt-client-decides-when-to-send-location-report.md)
- [查紧急上报的数据项及最短间隔](configure-mcptt-location-report-fields-and-minimum-interval.md)
- [查自适应时间和距离规则的定义](when-adaptive-time-or-distance-triggers-an-mcptt-location-report.md)
