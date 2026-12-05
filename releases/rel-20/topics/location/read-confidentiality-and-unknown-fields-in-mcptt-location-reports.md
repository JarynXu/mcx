# MCPTT 位置报告：哪些字段标 Normal，哪些要带密文？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§F.3.3 允许加密 Report/CurrentLocation 子元素的内容。对下列已携带的字段，是否要求保密决定其表示方式；不是每份报告都必须加密。

## 不要求保密：LTE 小区、广播区域和运动信息用明文

报告携带以下字段，且不要求保密。

在 `CurrentLocation` 下，`CurrentServingEcgi/Ecgi` 和 `NeighbouringEcgi/Ecgi` 分别放服务小区、邻区的 ECGI；`MbmsSaId/SaId` 放客户端使用的 MBMS 服务区域 ID；`MbsfnArea/MbsfnAreaId` 放所在 MBSFN 区域的值。四个路径都是外层元素的 `type="Normal"`，内层放明文。`CL_BearingAndSpeed` 则在其自身标 `type="Normal"`，自身的值不加密。（§F.3.3；Report/CurrentLocation 保密分支 1)、1a)i)–iv)、1b)）

## 不要求保密：扩展分支按原文列出四种字段

按照 1c) 读取 `CurrentLocation/anyExt`，且不要求保密。

四个外层元素的 `type` 均为 `Normal`。`CurrentServingNcgi/Ncgi` 与 `CL_NeighbouringNcgi/Ncgi` 分别放服务小区、邻区的明文 NCGI；`CL_5GMbsfsaArea/NR5GMbsfsaAreaId` 放终端所在 5G MBSFSA 区域的明文值。1c) 还明确列出 `MbmsSaId/SaId`，表示客户端使用的 MBMS 服务区域 ID；这与 1a) 的同名字段均按原文保留，不据此要求在两层各发送一次。（§F.3.3；Report/CurrentLocation 保密分支 1a)iii)、1c)i)–iv)）

## 不要求保密：精度和经纬度一样，分别标记

报告携带 `CurrentCoordinate` 中以下字段，且不要求保密。

五个字段各自标 `type="Normal"`。按 1d) 的写法，`longitude`、`latitude` 的明文值在各自的 `three-bytes`；`altitude` 的在 `twobytes`；`horizontalaccuracy`、`verticalaccuracy` 的在各自的 `onebyteunsignedhalfrange`。不是在 `CurrentCoordinate` 上统一设一个标记。（§F.3.3；Report/CurrentLocation 保密分支 1d)：五个坐标字段及其值子元素）

## 要求保密：给列出的每个已携带字段分别放入 EncryptedData

要求保密，且报告携带 2a) 或 2b) 列出的字段。

2a) 列出八项：`CurrentServingEcgi`、`NeighbouringEcgi`、`MbmsSaId`、`MbsfnArea`、`CL_5GMbsfsaArea`、`CurrentServingNcgi`、`CL_NeighbouringNcgi`、`CL_BearingAndSpeed`。2b) 列出 `CurrentCoordinate` 的五项：`longitude`、`latitude`、`altitude`、`horizontalaccuracy`、`verticalaccuracy`。每个已携带的所列字段都标 `type="Encrypted"`，并包含 `xenc:EncryptedData`（命名空间 `http://www.w3.org/2001/04/xmlenc#`）。这里不是把整个 `Report` 换成一块密文。（§F.3.3；Report/CurrentLocation 保密分支 2)、2a)、2b)、2c) 首句）

## 密文必有；内容类型、算法和密钥标识不一定写在报告里

解析上述字段中的 `xenc:EncryptedData`。

密文在必有的 `CipherData/CipherValue`。三项可以省略：第一，`EncryptedData` 的大写 `Type` 属性，如携带则为 `http://www.w3.org/2001/04/xmlenc#Content`（不是外层小写的 `type`）；第二，`EncryptionMethod`，如携带则其 `Algorithm` 为 `http://www.w3.org/2009/xmlenc11#aes128-gcm`；第三，`KeyInfo`，如携带则其 `KeyName` 放 Base64 编码的 XPK-ID。按注 2，未携带的可选项所表达的信息，由发送方和接收方通过其他方式获知；省略不等于没有加密。（§F.3.3；Report/CurrentLocation 保密分支 2c)i)–iv)；NOTE 2）

## 未识别的 XML 元素或属性：接收方忽略该项

接收方在此位置 XML 中遇到自己不认识的元素或属性。

接收方忽略未知元素，也忽略未知属性。这个规则针对不认识的项；它没有说可以忽略已知字段的必备内容，例如上述密文的 `CipherValue`。（§F.3.3；NOTE 2 后的 XML 接收方处理规则；保密分支 2c)iv)）

## 适用边界

本段规定字段在 XML 中怎么写，不规定何时策略要求保密，也不是密钥分配或完整安全规程。分支中列出某字段，不等于报告必须携带该字段。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查 CurrentLocation 各字段的含义和两个 anyExt 的层次](read-current-location-fields-in-mcptt-location-report.md)
- [查位置报告关联哪次请求、是哪个客户端在上报](correlate-location-request-and-report-and-identify-reporting-client.md)
