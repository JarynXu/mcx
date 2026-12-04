# 跨系统按组重组：给伙伴列哪些组，伙伴的答复代表什么？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.2.2.12–10.2.2.13：在网按组重组时，两台组管理服务器之间的请求与响应。

## 请求：列出归目标组管理服务器管的组成组

一台组管理服务器向目标组管理服务器发送按组重组请求。

请求表只列一个必填字段 MC service group ID list，内容是归目标组管理服务器的组成组 ID。它不是新临时组的 ID，也不是用户 ID 列表。（§10.2.2.12；10.2.2.12-1、MC service group ID list）

## 响应：一个接受或拒绝的结果，加一份组成组列表

伙伴系统的组管理服务器返回重组响应。

Result 和 MC service group ID list 都必填。前者表示伙伴组管理服务器接受还是拒绝重组；后者列出该服务器给出的组成组 ID。表中没有给每个组分配单独的结果，也没把拒绝写成省略列表的条件。（§10.2.2.13；10.2.2.13-1、Result、MC service group ID list）

## 适用边界

这里的 Result 只表示伙伴系统的组管理服务器接受或拒绝本次重组。它不是每个组成组各自的结果，也不能单独证明整个临时组已建成。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [客户端与组管理服务器之间：如何请求重组，何时返回临时组 ID](regroup-and-teardown-client-server-flows.md)
- [另一种接收方：组管理服务器怎样通知 MC 业务服务器](group-creation-regroup-teardown-server-notifications.md)
- [按组重组通知和响应：哪一方必须给出优先级和安全级别？](regroup-notification-and-response-levels.md)
- [拆除临时组：组管理服务器怎样通知另一台服务器或组管理客户端？](regroup-teardown-notification-and-response.md)
