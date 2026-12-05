# 读 MCPTT 的 CurrentLocation：小区、坐标、测量时间和制式变化分别看哪里？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§F.3.3 的语义说明：本页读位置报告中 CurrentLocation 的 a) 至 f) 项。正文有两处同名的 anyExt，先看它属于 CurrentCoordinate 还是 CurrentLocation。

## 小区与广播区域：ECGI 直接读，NCGI 进外层扩展读

需要从 CurrentLocation 区分服务小区、终端可检测的邻区和广播区域。

直接子元素中，`CurrentServingEcgi` 是服务小区的 ECGI；`NeighbouringEcgi` 是可检测邻区的 ECGI，可出现多次。`MbmsSaId` 标识客户端正在使用的 MBMS 服务区域，`MbsfnArea` 标识它所在的 MBSFN 区域。NR 侧的字段位于 `CurrentLocation/anyExt`：`CurrentServingNcgi` 是服务小区的 NCGI，`CL_NeighbouringNcgi` 是可检测邻区的 NCGI，可出现多次，`CL_5GMbsfsaArea` 是终端所在的 5G MBSFSA。这里列出的字段均为可选。（§F.3.3；Report 子项 3) CurrentLocation：a)–d)；f) 的 iv)–vi)）

## 坐标内的扩展：高度、经纬度不确定度和高度不确定度

报告带可选的 `CurrentCoordinate`。

经度和纬度按 TS 23.032 §6.1 编码。若带 `CurrentCoordinate/anyExt`，语义项 A) 列出 `altitude/twobytes`（§6.3）；B) 和 C) 分别列出可选的 `horizontalaccuracy/onebyteunsignedhalfrange`（§6.2，经纬度不确定度）和 `verticalaccuracy/onebyteunsignedhalfrange`（§6.4，高度不确定度）。这不是 CurrentLocation 下放小区与时间的那一层扩展。（§F.3.3；CurrentLocation：e) CurrentCoordinate 的 i)、ii) A)–C)；条内指向 TS 23.032 §§6.1、6.3、6.2、6.4）

## 测量时间与功能别名状态变化：在 CurrentLocation 自己的扩展中

要判断测量发生在何时，或哪次功能别名状态变化触发了测量。

在 `CurrentLocation/anyExt` 中，可选的 `locTimestamp` 表示测量发生的日期和时间，不是报告送达时间；可选的 `FunctionalAlias` 表示触发本次测量的功能别名状态变化，不是当前所有激活别名的清单。（§F.3.3；CurrentLocation：f) 的 i) locTimestamp、ii) FunctionalAlias）

## 跨制式变化：四个值同时标明来源和去向

报告在 `CurrentLocation/anyExt` 携带可选的 `InterRatType`。

从 5G MBS 会话切到 LTE MBMS 承载时用 `5G-MBS-to-LTE-MBMS`；切到 LTE 单播承载时用 `5G-MBS-to-LTE-unicast`。从 LTE MBMS 切到 5G MBS 会话时用 `LTE-MBMS-to-5G-MBS`；切到 5G 单播 PDU 会话时用 `LTE-MBMS-to-5G-unicast`。这些值描述发生了哪一种切换。（§F.3.3；CurrentLocation：f) 的 iii) InterRatType，A)–D) 四种切换方向）

## 运动信息：14 个十六进制数字表示 7 字节

报告在 `CurrentLocation/anyExt` 携带可选的 `CL_BearingAndSpeed`。

14 个十六进制数字表示 7 字节，内容包括终端的方位、水平与垂直速度，以及水平与垂直速度的不确定度。二进制编码指向 TS 23.032 §8.15，备用位须置 0。这里是不确定度随速度一起编码，不是经纬度的 `horizontalaccuracy`。（§F.3.3；CurrentLocation：f) 的 vii) CL_BearingAndSpeed；条内指向 TS 23.032 §8.15）

## 适用边界

这些字段表示报告携带了什么，不规定何时测量、如何选择接入制式或如何加密。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查终端决定上报后，怎样选择 SIP 请求并携带报告](send-mcptt-location-report-on-another-request-or-standalone.md)
- [查另一 MCPTT 服务器请求位置时，PF 怎样构造含 CurrentLocation 的报告](answer-location-request-from-another-mcptt-server.md)
- [查报告的类型、关联值与位置容器](correlate-location-request-and-report-and-identify-reporting-client.md)
