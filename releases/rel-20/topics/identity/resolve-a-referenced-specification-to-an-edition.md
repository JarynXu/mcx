# TS 23.280 引用另一份规范时，该看哪一版？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§2 规定如何读正文中的引文：被正文引用的条文构成本规范的规定。先看引用条目是否指明具体版本，再看被引文件是否属于 3GPP。

## 指定了日期、版次或版本号，就用所指的那一版

引用条目用发布日期、版次、版本号等标识了具体版本（specific reference）。

后续修订不适用于这处引用。例如 [23] 指 GSMA IR.92 v10.0，即使另有新版，也不能用新版替代；[22] 引用的是标有 2010 年 4 月的 IETF RFC 5245。（§2；specific reference 的识别条件与 subsequent revisions 规则、[22] RFC 5245（2010 年 4 月）；[23] GSMA IR.92 v10.0）

## 未指定具体版本，就用最新版；3GPP 文件限于同一 Release

引用属于 non-specific reference。

一般规则是采用被引文件的最新版本。若被引文件是 3GPP 文件（含 GSM 文件），则在引用方所属的同一 Release 内取最新版本。例如 [9] 只列出 3GPP TS 23.228，在这里须查它的 Rel‑20 最新版，不能改取其他 Release，也不能照抄引用方的 V20.5.1 作为被引文件的版本号。（§2；non-specific reference 的 latest version 规则；3GPP document（含 GSM）的 same Release 限定、[9] TS 23.228 未指定版号）

## 适用边界

§2 给的是选版规则，不是发布清单。仅凭 [9] 不能断言 TS 23.228 的具体版本号、发布时间或 Rel‑20 已冻结。要回答被引规范实际规定了什么，需另查该规范的对应版本和条款；这里没有核验其原文。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [§9.4 如何在漫游正文中使用 [9] TS 23.228 和 [17] TS 23.401](choose-the-epc-or-ims-roaming-specification.md)
- [§10.1.6.1 如何按 MCPTT、MCVideo、MCData 分别指向用户配置档规范](partner-migration-connectivity-profile-references.md)
- [查共用架构和各业务规范的分工](find-common-architecture-service-specifications-and-access-scope.md)
