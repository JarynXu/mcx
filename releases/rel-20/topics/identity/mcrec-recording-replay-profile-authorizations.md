# MCRec 用户配置档：录制管理与回放授权范围

Rel-20 TS 23.280 V20.5.1，Annex A.11 及表 A.11-1，仅适用于在网录制管理和回放的用户配置档。表中的终端列合列录制管理 UE 与回放 UE。

## 配置档从哪里取

维护或使用录制管理／回放用户配置档。 CMS 保存配置档，录制服务器从 CMS 获取。表 A.11-1 的数据可通过 CSC-11 参考点离线配置。（§A.11；opening、Table A.11-1）

## 三个实体都有哪些基础字段

按表的字段标记读取。 MCRec ID、配置档状态和所属任务关键组织在终端、录制服务器、CMS 三列均标 Y；配置档名称只在终端和 CMS 列标 Y。（§A.11；Table A.11-1, identity, name, status and organization rows）

## 谁可被设为录制目标

用户已获准在其组织内设置和修改录制目标。 目标用户和目标组各有一套授权。对每个已授权类别，必须从全组织、全组织但排除列表、只允许列表三套参数中选且只选一套。用户列表用 MC service ID，组列表用 MC service group ID；表对具体的“全组织”布尔值和两种列表的 ID 行在终端与 CMS 列标 Y。（§A.11；Table A.11-1, recording user and group target rows、NOTEs 1–2）

## 谁的录制可被回放

用户已获准回放其组织内用户或组的录制。 回放用户录制和回放组录制各有一套授权。每个已授权类别也必须从全组织、全组织但排除列表、只允许列表三套参数中选且只选一套。用户列表用 MC service ID，组列表用 MC service group ID；表对具体的“全组织”布尔值和两种列表的 ID 行在终端、录制服务器、CMS 三列标 Y。（§A.11；Table A.11-1, replay user and group rows、NOTEs 3–4）

## 配置了列表就不能留空

使用表中受注 5 约束的排除列表或仅允许列表。 各子项可有零个或多个，但一旦包含该列表，列表整体不得为空。（§A.11；Table A.11-1、NOTE 5）

## 适用边界

本表定义配置数据与分布，不代替对具体录制目标的请求授权流程。空白单元格不作为否定授权或默认值。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [回放请求如何检查目标范围](../calls/mcrec-recording-replay-fetch.md)
- [录制目标的实际更新流程](mcrec-recording-target-update-procedure.md)
- [MCRec ID 与用户档生命周期](mcrec-identity-and-profile-lifecycle.md)

[CSC-1：公共业务核心与用户的认证方向](identity-authentication-csc-1.md)。
