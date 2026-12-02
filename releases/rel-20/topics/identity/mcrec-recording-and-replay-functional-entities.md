# MCRec 录制、回放、存储和管理的职责

Rel-20 TS 23.280 V20.5.1。限 §§7.4.2.4.1–.4 的录制与回放功能实体职责。

## 回放客户端取回并回放录制

回放客户端处理回放服务。 它是回放服务的应用用户代理，与录制服务器交互，取回已录制的元数据和媒体并回放。（§7.4.2.4.1；functional entity paragraph）

## 录制服务器接收、存储并控制访问

本条描述录制服务器的功能职责。 录制服务器可从 MC 业务服务器及通用服务核心服务器接收、录制与目标用户和组相关的通信元数据和媒体。目标用户和／或组在录制配置中设置，见 Annex A.12 和 §7.4.2.2.2。它将录制安全保存到大容量存储，并控制取回和回放访问；存储安全见 TS 33.180。在信令控制面，SIP AS、HTTP 客户端和 HTTP 服务器功能实体为录制服务器提供支持。（§7.4.2.4.2；functional entity, security, signalling support and target paragraphs）

## 存储可与录制服务器共置

录制媒体和元数据需要保存。 录制信息保存在大容量存储中。存储方案不在本文档范围内；注释允许录制服务器与存储共置。（§7.4.2.4.3；main paragraph and NOTE）

## 录制管理客户端通过 CMC 联系 CMS

录制管理员设置或修改录制目标用户和组。 录制管理客户端是录制管理服务的应用用户代理，经配置管理客户端（CMC）与配置管理服务器（CMS）交互。（§7.4.2.4.4；functional entity paragraph）

## 适用边界

功能实体不等同于独立进程或服务器。录制服务器条款的编辑注将离网上传对该条的影响留待研究，不否定 .5 的独立流程；本页不定义存储实现、回放权限细节或上传结果。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [录制目标配置字段](mcrec-recording-target-configuration.md)
- [回放取件与授权流程](../calls/mcrec-recording-replay-fetch.md)
- [REC-4 传送媒体和元数据](mcrec-service-recording-reference-point.md)
