# 在主系统取用户档：用 MC 业务 ID 请求，需要下载时返回该 ID 的全部档

Rel‑20 TS 23.280 V20.5.1（Stage 2）§10.1.4.3.1：用户在自己的主 MC 系统接收业务，已在 IdMS 完成用户认证，终端可安全访问配置管理服务器。

## 客户端携带 MC 业务 ID 请求

满足主系统流程的两项前提。

配置管理客户端向配置管理服务器发送获取 MC 业务用户档请求，包含 MC 业务 ID。（§10.1.4.3.1；前置条件、步骤 1）

## 服务器取档；需要下载时才有全部档这一明确要求

配置管理服务器收到获取请求。

配置管理服务器获取用户档信息，并向客户端发送获取响应。需要下载时，响应包含与该 MC 业务 ID 关联的全部 MC 业务用户档。（§10.1.4.3.1；步骤 2–3）

## 适用边界

本页依据正文。此节未说明怎样判断需要下载、无需下载时的响应字段或具体协议。这里不是网络通知后的更新，也不是伙伴系统迁移。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [主系统配置生命周期](primary-system-configuration-lifecycle.md)
- [网络触发的用户档更新](network-triggered-user-profile-fetch.md)
- [Stage 3：主系统在线配置](primary-ue-online-configuration.md)

[迁移时的另一条路径：伙伴系统取用户档](partner-system-user-profile-retrieval.md)。

[参考：通用取档信息流表](user-profile-retrieval-and-update-information-elements.md)。
