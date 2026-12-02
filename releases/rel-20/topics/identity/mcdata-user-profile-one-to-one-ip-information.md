# MCData 一对一 IP 会话：用地址识别目标用户

TS 24.484 V20.1.0，限 MCData 用户配置档 Common 下的一对一 IP Connectivity。

## 目标地址放在对应 MCData ID 的条目里

适用条件：配置 MCData 用户档 Common 下的一对一通信对象。

路径是 Common/One-to-One-Communication/One-to-One-Communication-ListEntry/MCData-ID/entry/anyExt/IPInformation。entry 的 anyExt 及其中 IPInformation 可选。按文档结构提纲，存在 IPInformation 时有一个或多个 IPInformationListEntry，每条含 IPv4Address、IPv6Address 或 FQDN。

依据：§10.3.2.1 entry 第 5(a)(i) 项；§10.3.2.7 IPInformation 语义段。

## XSD 的地址类型和扩展分支

适用条件：按 §10.3.2.3 理解 IPInformationType 与 IPInformationListEntryType。

IPv4Address 和 IPv6Address 的类型为 xs:token，FQDN 为 xs:anyURI。列表条目类型的 choice 还写有 anyExt 与外部命名空间扩展；不能把结构提纲的三个地址字段误读成 XSD 只接受这三个分支。

依据：§10.3.2.3 IPInformationType、IPInformationListEntryType。

## 请求没显式写 MCData ID 时用它识别目标

适用条件：一对一 IP Connectivity 会话的请求没有显式包含 MCData ID。

MCData 客户端须使用关联目标主机的 IPInformation 来识别目标 MCData 用户。§10.3.2.7 将该字段对应到 TS 24.483 §10.2.16J 的 IPInformation；不据该交叉引用扩展行为。

依据：§10.3.2.7 IPInformation 语义段。

本条未给出多个地址或多个命中时的选择顺序、查找失败处理或地址校验算法。识别目标不等于会话获准或主机可达。

[原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [结构化记录](mcdata-user-profile-one-to-one-ip-information.json)
