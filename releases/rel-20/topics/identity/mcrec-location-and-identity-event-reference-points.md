# MCRec 的 REC-6 与 REC-7：位置和身份事件

Rel-20 TS 23.280 V20.5.1。限位置管理服务器、身份管理服务器到录制服务器的 Stage 2 用户事件参考点。

## REC-6 传送位置管理用户事件

位置管理服务器（LMS）与录制服务器之间使用 REC-6。 LMS 经 REC-6 向录制服务器发送与位置管理有关的用户事件。REC-6 须使用 HTTP-1 和 HTTP-2 两个参考点。（§7.5.2.40；first and last paragraphs）

## REC-7 传送身份管理用户事件

身份管理服务器（IdMS）与录制服务器之间使用 REC-7。 IdMS 经 REC-7 向录制服务器发送与身份管理有关的用户事件。REC-7 须使用 HTTP-1 和 HTTP-2 两个参考点。（§7.5.2.41；first and last paragraphs）

## 适用边界

两条都把服务器显式发送或转送与经 HTTP 代理提供副本的取舍列为实现选项，不在 3GPP 范围内。这里不定义事件清单、投递时序或授权；不沿用其他 REC 参考点的目标用户／组条件。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [REC-3 配置与 REC-5 组管理参考点](mcrec-cms-and-gms-reference-points.md)
- [REC-4 录制数据接口](mcrec-service-recording-reference-point.md)
- [REC-1 回放与 REC-2 密钥服务](mcrec-replay-and-key-service-reference-points.md)
