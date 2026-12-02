# MCData 用户档里的内容服务器 URI

3GPP TS 24.484 V20.1.0，Release 20，Stage 3。限 MCData 用户配置档的在网块。

## 在网块存在时，扩展中须有一个内容服务器 URI

适用条件：MCData 用户配置档包含 OnNetwork 块。

§10.3.2.1 的提纲允许用户档没有 OnNetwork；有该块时，第 9(i)(i) 要求其 anyExt 含一个 MCDataContentServerURI。§10.3.2.3 将该名称全局声明为 xs:anyURI。不要把全局类型声明当成绝对 URI 语义或基数的来源。

依据：§10.3.2.1 第 9 项和 9(i)(i)；§10.3.2.3 OnNetworkType 扩展的全局元素声明。

## 内容服务器 URI 指向媒体存储，而消息存储用主机名

适用条件：解释 OnNetwork/anyExt 中配置的 MCDataContentServerURI。

§10.3.2.7 要求该值是与 MCData 内容服务器的媒体存储功能关联的绝对 URI，并指向 TS 24.483 §10.2.97A 的同名 MO 元素。相邻的 MessageStoreHostname 标识消息存储功能；它是主机名，Schema 类型为 xs:string，本段指向 TS 24.483 §10.2.97E。两项不能当作同一个字段。

依据：§10.3.2.3 相邻两个全局元素的类型；§10.3.2.7 anyExt 语义段 a)(i) 与 b)(i)。

## 边界

区分业务功能，不据此要求部署在不同主机。字段不授予消息存储权限，也不证明端点可达、上传成功或消息已持久化。

消息存储授权和主机名见[MCData 用户档消息存储](mcdata-user-profile-message-store-authorization.md)。TS 24.483 的条款号为本版外引，未用它扩展协议行为。

[原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcdata-user-profile-content-server-uri.json)
