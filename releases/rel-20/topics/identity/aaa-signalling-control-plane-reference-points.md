# AAA 信令控制面：AAA-1 与 AAA-2

Rel-20 TS 23.280 V20.5.1（Stage 2）§7.5.3 的 AAA 信令控制面。AAA-1 与 AAA-2 是不同参考点。

## AAA-1：SIP 核心从 SIP 数据库取信令面数据

AAA-1 连接 SIP 数据库与 SIP 核心，用于 SIP 核心从数据库取回信令面数据。该条写明 AAA-1 使用 TS 23.002 定义的 Cx。（§7.5.3.8；第 1 段）

## 某些部署中的 AAA-1 是跨网络接口

在某些部署中，注册器和 SIP 数据库位于 MC 业务提供商网络，注册器查找功能（registrar finder）位于 PLMN 运营商网络，AAA-1 在这种部署中是跨网络接口。这里举的是部署场景，没有把注册器查找功能改成 AAA-1 的接口端点。（§7.5.3.8；第 2 段）

## AAA-2：迁移期间 SIP 注册所用的核心到代理接口

AAA-2 连接 SIP 核心／IMS 与 Diameter 代理，须使用 TS 23.002 定义的 Cx。该条列出的用途是为迁移提供到业务层的认证与安全。（§7.5.3.9；正文及用途条目）

## 适用边界

本页只到参考点的两端、用途及所用 Cx，不指定迁移顺序、Diameter 命令、认证凭据或注册结果；未核验 TS 23.002 中 Cx 的具体版本与条款。不能把 AAA-2 的迁移条件放到 AAA-1 上，也不能直接把这两段当成 CSC-1 用户认证。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [同层信令控制面：SIP-1／2／3](sip-signalling-control-plane-reference-points.md)
- [CSC-1：公共业务核心与用户的身份认证](identity-authentication-csc-1.md)
