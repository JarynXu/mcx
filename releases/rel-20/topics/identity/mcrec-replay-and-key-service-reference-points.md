# MCRec 的 REC-1 与 REC-2：回放访问和密钥服务

Rel-20 TS 23.280 V20.5.1。只覆盖 REC-1 和 REC-2 的端点、用途及明确写出的要求。

## REC-1：回放客户端获取录制与日志

回放客户端获取元数据或媒体的日志／录制。 REC-1 位于回放客户端与录制服务器之间，供客户端请求和接收日志／录制。原文第一段在说明返回来源时使用 replay server；不据此建立第三个端点。（§7.5.2.29；first paragraph）

## REC-1：校验请求的 MC 访问令牌

回放客户端向录制服务器发请求。 必须使用 TS 33.180 所定义的 MC 访问令牌机制校验请求。能否回放某个用户或组的录制仍是另一项检查，见回放流程。（§7.5.2.29、§10.18.4.2；REC-1 second paragraph、replay procedure step 2）

## REC-2：KMS 向录制服务器提供安全信息

KMS 通过 REC-2 向 MC 录制服务器提供安全相关信息，例如加密密钥。 REC-2 须使用 HTTP-1 和 HTTP-2 参考点传送并路由这些信息。（§7.5.2.31；first and second paragraphs）

## 适用边界

REC-1 除令牌校验外的接口细节不在本文档范围内。REC-2 的 HTTP-1 与 HTTP-2 是 3GPP 参考点名，不是 HTTP 协议版本号。§7.5.2.31 Editor’s note（编辑注）把 REC-2 的规范化交给 TS 33.180；能否用现有 CSC-8 或 CSC-9 实现 REC-2，留待 SA3 研究。此处不认定接口已选定，也不推出密钥格式、密钥生命周期或 HTTP 路径。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [CSC-8、CSC-9、CSC-10 的通用 KMS 接收方和路由](kms-security-information-csc-reference-points.md)
- [回放取录制：按目标用户或组检查权限](../calls/mcrec-recording-replay-fetch.md)
- [MCRec 身份与用户档](mcrec-identity-and-profile-lifecycle.md)
