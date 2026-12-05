# 在网部署图怎么读：一个 PLMN、两个终端，以及两种连线

Rel‑20 TS 23.280 V20.5.1（Stage 2）§9.1 说明部署场景怎样使用第 7 章的功能模型；§9.2.1.1 和图 9.2.1.1-1 给出其中的单 PLMN 在网架构。

## 一个 PLMN 是本图的条件；MC 业务可以是一项，也可以有多项

判断图 9.2.1.1-1 能否代表所有部署时，先区分功能模型与部署场景。

第 9 章把第 7 章的功能模型应用到在网和离网部署，并举出部分可能的变化。本图讲的是在网：一个 MC 系统通过一个公共陆地移动网络（PLMN）提供一项或多项 MC 业务。“一个”修饰的是本图中的网络，不是业务数量，也不是对所有部署给出的上限。（§9.1、§9.2.1.1；§9.1 正文：第 7 章功能模型与部署变化、§9.2.1.1 图前正文：one or more MC services via a single PLMN）

## EPS 与应用服务层之间有媒体线，也有信令线；只有一条信令路径画经 SIP 核心

沿图 9.2.1.1-1 中 EPS 与应用服务层（Application services layer）之间的线逐条看。

按图例，绿色是媒体，红色是信令。图中一条绿线和一条红线直接连接 EPS 与应用服务层；另一条红色路径分两段，连接 EPS、SIP 核心和应用服务层。SIP 核心没有接绿色媒体线，因此不能把它画成这张图的媒体中转站，也不能把每条红线都读成 SIP 核心路径。（§9.2.1.1；图 9.2.1.1-1：Application services layer、SIP core、EPS 三个框及 Media／Signalling 图例）

## 图中 UE 2 的媒体和信令都连到 UE 1，UE 1 再与 EPS 相连

从终端一侧看这张在网图，区分 UE 1 与 UE 2 所连的相邻方。

图在 UE 2 和 UE 1 之间各画一条媒体线和信令线，UE 1 与 EPS 之间也是一绿一红；没有画 UE 2 与 EPS 之间的直接连线。这说明该图怎样表示终端一侧的连接，不表示每台在网终端都必须经过另一台终端。（§9.2.1.1；图 9.2.1.1-1：UE 2、UE 1、EPS 三个框和相邻两段媒体／信令连线）

## 适用边界

图是架构视图，不是组网限制、物理设备清单或呼叫时序。线没有箭头或报文名；不能据此确定请求从哪端发起、选用何种协议，或据一个 PLMN 断言所有功能都由一家机构管理。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [查应用服务层、SIP 核心和 EPS 分别负责什么](../identity/on-network-application-sip-and-bearer-layers.md)
- [查 UE 1 何时是业务终端、何时承担 ProSe 中继](../identity/on-network-ue-relay-roles.md)
- [查共同管理与分别管理的部署场景，不用 PLMN 数量猜管理方](../identity/mc-service-sip-eps-administration.md)
- [查部署模型所用的两类漫游](../identity/choose-the-epc-or-ims-roaming-specification.md)
