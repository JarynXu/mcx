# MCRec 的 REC-4：传送录制媒体和元数据

Rel-20 TS 23.280 V20.5.1。限 MC 服务服务器到录制服务器的 Stage 2 录制参考点 REC-4。

## REC-4 的端点和 SIP 参考点

MC 服务服务器向录制服务器传送录制数据。 REC-4 承载录制目标用户和组的通信会话元数据及媒体。必须使用 SIP-2；两端由不同 SIP 核心网服务时，还必须使用 SIP-3。（§7.5.2.34；first and second paragraphs）

## 会话型 RTP 媒体和元数据用 SIPREC

录制会话型用户通信的 RTP 媒体及相关元数据，例如 MCPTT 或 MCVideo 私呼、组呼。 MC 服务服务器与录制服务器须使用 RFC 7866 的会话录制协议。（§7.5.2.34；RTP and related metadata paragraph）

## 经 MSRP/SIP 承载的 MCData SDS 和 FD 用 MSRP

录制经 MSRP/SIP 会话传送的 MCData 短数据服务（SDS）和文件分发（FD）。 MCData 服务器与录制服务器须使用 RFC 4975 的 MSRP。MCData 服务器可把录制逻辑置于 MSRP B2BUA，原文未要求使用该部署方式。（§7.5.2.34；MCData SDS and FD paragraph）

## 适用边界

本条不规定两端详细录制功能或完整消息序列，不决定录制目标或授权，也不证明某次通信录制成功。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [目标用户私呼的录制架构与流程](../calls/mcrec-target-user-private-call-recording.md)
- [目标组呼的录制流程](../calls/mcrec-target-group-call-recording.md)
- [与 REC-3 配置和 REC-5 组管理参考点的区别](mcrec-cms-and-gms-reference-points.md)
