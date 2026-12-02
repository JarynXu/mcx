# 录制管理与回放终端的初始配置

Rel-20 TS 23.280 V20.5.1，Annex A.10、表 A.10-1，限在网录制管理／回放 UE 的初始配置数据。

## 初始数据在引导时交给终端客户端

录制管理 UE 和／或回放 UE 执行引导。 表中数据交给适用的身份管理、配置管理和回放客户端，用于连接 MC 系统。可经 CSC-11 离线配置，也可用其他方式，例如设备管理流程给终端上的录制或回放客户端预配。（§A.10；opening paragraphs、Table A.10-1）

## 按实际使用的接入网络包含连接数据

终端准备经接入网访问 MC 服务器。 只有使用 3GPP 网络访问时才包含 PDN 连接信息：HPLMN ID、可选 VPLMN ID、MC 通用核心服务 PDN 和 MC 身份管理服务 PDN；两类 PDN 都列 APN 和接入凭据。只有使用非 3GPP 接入访问时才包含该接入的连接信息，细节不在本规范范围内。（§A.10；Table A.10-1, connectivity rows、NOTEs 1–2）

## 录制服务器地址只出现在含回放客户端的终端配置

读取表中的应用面服务器标识。 表列身份管理服务器和配置管理服务器的 URI，并列录制服务器的 URI。按注 3，录制服务器参数仅在此 UE 含回放客户端时才可存在。（§A.10；Table A.10-1, application plane server identity rows、NOTE 3）

## 终端标签可选

读取运行所需的配置字段。 录制管理和回放 UE 标签为可选参数。（§A.10；Table A.10-1, operational information row、NOTE 4）

## 适用边界

这是 UE 引导配置，不是用户档授权或录制目标配置；服务器 URI 不确定协议、消息格式或已连接状态。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [引导之后的 MCRec 身份与用户档](mcrec-identity-and-profile-lifecycle.md)
- [回放取录制的前置条件](../calls/mcrec-recording-replay-fetch.md)
- [作为另一份配置的用户授权档](mcrec-recording-replay-profile-authorizations.md)
