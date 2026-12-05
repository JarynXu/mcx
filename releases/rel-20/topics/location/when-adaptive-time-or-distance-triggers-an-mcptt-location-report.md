# 自适应位置上报：移动多远才重报？不动时等多久？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§F.3.3，Configuration 的第 3) 项是非紧急状态的位置上报触发条件。本页只读其中的 m) AdaptiveTrigger：从上次发送报告算起，满足距离条件就可以先报；未按距离发出，则到指定时间上报。

## 先找两个基准：上次发送的时间、上次发送时的位置

非紧急配置的 TriggeringCriteria 在 anyExt 中使用了可选的 AdaptiveTrigger。

AdaptiveTrigger 一旦出现，必须带 TriggerId 属性，取值须为唯一字符串。它的子元素均可选。MinPeriod 是两次报告发送之间的最短等待时间，不因移动而缩短；取非负整数，单位为秒，省略取 0。MinDistance 是距离触发的门槛，比较当前位置和上次发送报告时的位置，不累计沿途里程；单位为米，显式填写须为正整数，省略按无穷大处理，不是 0 米。（§F.3.3；Configuration 3) TriggeringCriteria 的 m) AdaptiveTrigger、I) MinPeriod、II) MinDistance）

## 距离判据分两次：先超过，稍后复核仍达到

MCPTT 客户端检测到当前位置与上次发送报告时的位置相距超过 MinDistance。

从这次检测起等 PersistencePeriod，再用更新后的位置与同一个基准位置比较。如果距离仍至少为 MinDistance，就按距离发送位置报告。第一次判断是大于，复核是大于或等于；标准写的是到时复核，不是要求证明这段时间里每一刻都在门槛外。PersistencePeriod 以秒为单位，取非负整数，省略取 0。（§F.3.3；AdaptiveTrigger：II) MinDistance、III) PersistencePeriod）

## 距离未触发时按时间发；先发出的那份报告开启下一轮

上次位置报告已发出，自适应触发器在等待下一份报告。

以发出上次报告的时刻为零点。距离上报最早可在 MinPeriod + PersistencePeriod 秒后发出，但仍须满足距离条件。若没有按距离发出，则在 MinPeriod + PersistencePeriod + AdditionalTime 秒后按时间上报。AdditionalTime 须为正整数，单位为秒，省略取 1。两种触发谁先到就由谁发；发送后重置触发器，以本次实际发送时刻作为下一轮时间起点。（§F.3.3；AdaptiveTrigger：III) PersistencePeriod、IV) AdditionalTime 及其后的 NOTE 1）

## RRC_INACTIVE 不是唯一条件：UE 还须正在接收 MBS 流量

UE 处于 RRC_INACTIVE 状态并正在接收 MBS 流量。

这时适用四个可选的同名变体：RRC_INACTIVE_MinPeriod、RRC_INACTIVE_MinDistance、RRC_INACTIVE_PersistencePeriod、RRC_INACTIVE_AdditionalTime。它们分别沿用前述最短等待时间、距离门槛、复核等待时间和额外等待时间的语义及行为。（§F.3.3；AdaptiveTrigger：V) 至 VIII)，各项均限定 UE 在 RRC_INACTIVE 状态接收 MBS 流量）

## 适用边界

这里只解释自适应触发器的字段、时间起点和判据。不规定定位采样频率或测距方法。紧接 m) 的第 4) 项开启紧急状态触发配置，不是 AdaptiveTrigger 的子项。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [要增补或移除旧配置元素，应该用 Full 还是 Update？](replace-extend-or-remove-mcptt-location-configuration.md)
- [触发上报后，客户端怎样把报告发出去？](send-mcptt-location-report-on-another-request-or-standalone.md)
- [查非紧急状态的其他触发类型](read-non-emergency-mcptt-location-triggers.md)
- [查紧急条件中如何引用自适应触发](read-mcptt-emergency-location-reporting-triggers.md)
