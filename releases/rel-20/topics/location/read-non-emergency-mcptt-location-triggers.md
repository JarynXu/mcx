# 怎样读 MCPTT 非紧急位置触发条件：换小区、走多远、登录和越界？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§F.3.3 定义 Configuration 中的 TriggeringCriteria。本页读其 a)–l) 项：配置描述什么情况算触发，不是一次实际上报的记录。

## 容器必需，具体条件按需选；标识写在具体条件上

读取 Configuration 的第 3) 项，用它判断 MCPTT 客户端在非紧急状态下按什么条件上报。

§F.3.3 将 `TriggeringCriteria` 列为必需元素，不等于每类触发都要配。例如 `CellChange` 可选，其中的 `EnterSpecificCell` 也可选；若选择后者，就必须给它的 `TriggerId` 属性赋一个唯一字符串。下列 a)–l) 项中，规范把这个要求写在具体触发条件上，不是让区域形状或整个分类共用一个标识。（§F.3.3；Configuration 3) TriggeringCriteria；a) I)–V) 的 TriggerId；f)、g)、i) I)–III) 的 TriggerId）

## 接入网变化：任意变化和进出指定对象是不同条件

选择 a) 小区、b) 跟踪区、c) PLMN、j) 接入制式或 l) 5G 跟踪区变化。

小区可选任意切换，或用 ECGI 指定进入、离开哪个小区；进入、离开指定 NR 小区用扩展中的 NCGI。跟踪区与 PLMN 各自区分任意变化、进入指定 ID、离开指定 ID；扩展中的 `NR5GTrackingAreaChange` 对应 5G 跟踪区 ID，也有这三种选择。与它们不同，`RatTypeChange/AnyRatTypeChange` 匹配系统间的接入制式变化，不用填写一个小区或区域 ID。（§F.3.3；TriggeringCriteria a) I)–V)、b) I)–III)、c) I)–III)、j) I)、l) I)–III)）

## 广播区域：先看是哪一种区域，再看任意变化或指定进出

选择 d) MBMS 服务区、e) MBSFN 区域或 k) 5G MBSFSA 变化。

`MbmsSaChange` 针对 MBMS 服务区 ID，`MbsfnAreaChange` 针对 MBSFN 区域，扩展中的 `NR5GMbsfsaAreaChange` 针对 5G MBS 频率选择区。三类均可选任意变化、进入指定区域或离开指定区域；也都允许在 `anyExt` 中追加更多指定进入或离开项。注意层级：任意 MBMS 服务区变化是 `MbmsSaChange` 的直接子项，任意 MBSFN 和任意 5G MBSFSA 变化则列在各自的扩展中。（§F.3.3；TriggeringCriteria d) I)–V)、e) I)–V)、k) I)–V)）

## 时间读秒，移动距离读米

配置选用 f) PeriodicReport 或 g) TravelledDistance。

`PeriodicReport` 的值是周期上报的间隔，单位秒；`TravelledDistance` 的值是触发报告的移动距离，单位米。二者是单独列出的可选元素，各自出现时均须带唯一字符串的 `TriggerId`。（§F.3.3；TriggeringCriteria f) PeriodicReport、g) TravelledDistance）

## 信令事件：初次登录、通话、收到配置和功能别名变化都可单独选

配置带 h) McpttSignallingEvent。

`InitialLogOn` 选初次登录；`GroupCallNonEmergency`、`PrivateCallNonEmergency` 分别选非紧急组呼和非紧急私呼；`LocationConfigurationReceived` 选收到位置配置。这四项可选。其 `anyExt` 还分别提供可选的功能别名激活、去激活事件。初次登录和收到配置是两种触发条件，不能据此倒推出“一登录，服务器就要下发配置”。（§F.3.3；TriggeringCriteria h) I)–IV)；h) V) A) FunctionalAliasActivation、B) FunctionalAliasDeactivation）

## 地理围栏：先找到区域定义，再区分进入线和离开线

配置选择 i) GeographicalAreaChange 下的任意地理区域变化、进入指定区域或离开指定区域。

`AnyAreaChange` 要求至少一个带子项的 `GeographicalArea`，可以在本触发条件中，也可以在另一条已启用的触发条件中。`EnterSpecificAreaType` 把 `GeographicalArea` 列为可选；`ExitSpecificAreaType` 则包含按进入项同样定义的区域元素。区域形状可用多边形或椭圆弧（条内指向 TS 23.032 §§5.4、5.7）。若设了非零 `InnerBorderWidth`，向内越过内侧平行线才触发进入；若设了非零 `OuterBorderWidth`，向外越过外侧平行线才触发离开。这时判断的是对应平行线，不是原始轮廓，可避免在轮廓附近来回穿行造成误触发。（§F.3.3；TriggeringCriteria i) I) AnyAreaChange、II) A) x1)–x4)、III) ExitSpecificAreaType）

## 适用边界

不含其后的自适应触发和紧急状态配置。实际何时发送报告要另看 §13.3.4；不能从一个字段的出现推断客户端已经发送了报告。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [区分 Full 替换、Update 增加与移除配置](replace-extend-or-remove-mcptt-location-configuration.md)
- [从配置走到实际发送：终端如何判定上报时机](mcptt-client-decides-when-to-send-location-report.md)
- [查上报内容与最短上报间隔如何配置](configure-mcptt-location-report-fields-and-minimum-interval.md)
- [查自适应时间和距离触发规则](when-adaptive-time-or-distance-triggers-an-mcptt-location-report.md)
