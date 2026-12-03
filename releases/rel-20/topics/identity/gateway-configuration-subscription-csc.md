# 配置订阅与通知：MC 网关的 CSC-19 与 CSC-20

Rel-20 TS 23.280 V20.5.1（Stage 2）。限管理服务器与 MC 网关服务器之间的 CSC-19、CSC-20。

## CSC-19：组管理服务器与 MC 网关

CSC-19 连接组管理服务器与 MC 网关服务器。组管理服务器用它处理跨系统共享组配置的订阅与通知，共享这些配置是为了让 MC 业务组呼可以互联。（§7.5.2.20；第 1 段）

## CSC-20：配置管理服务器与 MC 网关

CSC-20 连接配置管理服务器与 MC 网关服务器。配置管理服务器用它处理跨系统共享用户配置的订阅与通知，共享这些配置是为了支持用户在 MC 系统之间迁移。（§7.5.2.21；第 1 段）

## 两条路径各自按服务端点的 SIP 核心判断 SIP-3

CSC-19 和 CSC-20 都列出 SIP-2 和 SIP-3，用于传送和路由订阅或通知相关信令。组管理服务器与其 MC 网关分属不同 SIP 核心时，CSC-19 使用 SIP-3；配置管理服务器与其 MC 网关分属不同 SIP 核心时，CSC-20 使用 SIP-3。（§7.5.2.20、§7.5.2.21；各节第 2 段）

## 适用边界

两个条款列出的是网关侧配置订阅和通知的参考点。它们没有单列同一 SIP 核心的完整路由，也不定义 Stage 3 消息、鉴权或端到端跨系统路径。SIP-2 和 SIP-3 是参考点名，不是 SIP 版本。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [MCX-1：业务服务器协调，不是组或用户配置订阅](mcx-service-coordination-mcx-1.md)
- [管理服务器之间共享配置的 CSC-16 与 CSC-17](cross-system-group-and-user-configuration-csc.md)
- [迁移时终端如何取得和订阅用户配置档](partner-migration-profile.md)
- [互联系统交换信息的保护要求](interconnected-system-exchange-safeguards.md)
