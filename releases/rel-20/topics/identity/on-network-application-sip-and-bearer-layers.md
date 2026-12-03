# 在网架构：应用服务、SIP 核心与 EPS

Rel-20 TS 23.280 V20.5.1（Stage 2）。§9.2.1 的在网架构模型以一个 MC 系统通过单一 PLMN 提供一个或多个 MC 业务为范围。

## 应用服务层包含业务功能与公共支撑

区分 MC 业务功能与给它提供支撑的功能。

应用服务层包含一个或多个 MC 业务的应用功能；需要的支撑功能归入公共服务核心。（§9.2.1.2.1；正文）

## 公共服务核心包含四种管理服务及 HTTP 信令实体

查看应用服务层中的公共服务核心。

四种公共服务实体是配置管理服务器、组管理服务器、身份管理服务器和密钥管理服务器。其信令控制实体是 HTTP 代理和 HTTP 服务器。这里的公共服务核心不等于 SIP 核心或 EPS。（§9.2.1.2.2；两项实体列表）

## MC 业务服务器承载具体业务的应用功能

查看应用服务层中的具体 MC 业务。

MC 业务服务器具备该业务的应用功能；具体功能由相应 MC 业务的技术规范定义。公共管理服务器与具体业务服务器是不同的功能角色。（§9.2.1.2.3；实体列表）

## SIP 核心负责联系地址和业务选择

查看在网架构模型中的 SIP 核心。

SIP 核心处理联系地址绑定、URI 解析和应用业务选择。信令控制实体包括本地入站／出站代理、注册器查找实体和注册器／应用业务选择实体。（§9.2.1.3；正文与实体列表）

## EPS 提供有 QoS 的承载

查看在网架构模型中的 EPS。

EPS 提供点对点和点对多点承载服务，并支持 QoS。此处只说明 EPS 提供什么，不说明 SIP 核心与业务服务器谁控制承载。（§9.2.1.4；正文）

## 适用边界

这里说明功能分工，不规定这些功能须各自部署为进程、容器或设备。未核图中的接口连线，不据此推断承载由哪一层控制，也不把单一 PLMN 模型外推到所有部署场景。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [SIP-1、SIP-2 和 SIP-3 的接口两端](sip-signalling-control-plane-reference-points.md)
- [HTTP 代理和服务器的参考点](http-signalling-control-plane-reference-points.md)
- [KMS 的密钥管理参考点](kms-security-information-csc-reference-points.md)

[在网架构的 UE 1、UE 2 与中继角色](on-network-ue-relay-roles.md)。

[MC 业务层、SIP 核心与 EPS 由谁管理](mc-service-sip-eps-administration.md)。

[由谁通过 Rx 控制承载](rx-bearer-control-deployment.md)。
