# 给定功能别名，怎样查出哪些用户激活了它？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§10.13.7：在网 MC 业务中，授权用户以功能别名为查询条件，找出激活该别名的 MC 业务用户。

## 输入是一个或多个别名，输出要找的是激活者

授权的 MC 业务用户想知道谁激活了一个或多个指定的功能别名。

查询人的 MC 业务客户端向 MC 业务服务器发送 active functional alias information usage query request，带上待查别名。查的是激活这些别名的用户，不是哪些人有资格激活，也不是某名用户激活了哪些别名。（§10.13.7；首段、步骤 1；图 10.13.7-1 步骤 1 客户端到服务器的请求）

## 先检查请求人的查询权限，获准后才查激活者

MC 业务服务器收到反查请求。

服务器检查发起请求的 MC 业务用户是否获准执行这次查询。若获准，服务器查找激活了待查别名的 MC 业务用户信息。这里核验的是查询人的权限，不是逐一核验结果名单中的用户。（§10.13.7；步骤 2 的查询授权条件及检索对象；图 10.13.7-1 步骤 2 的服务器内部处理框）

## 服务器把用户信息返回查询客户端

服务器已按待查别名取到相应的 MC 业务用户信息。

MC 业务服务器向发起查询的 MC 业务客户端发送 active functional alias information usage query response，内含 MC 业务用户信息。这是发给查询方的一次响应，不是对激活者的状态通知。（§10.13.7；步骤 3 的响应、内容和接收方；图 10.13.7-1 步骤 3 的服务器到客户端箭头）

## 适用边界

本节说明成功查询的流程；未指定无查询权限时的响应或状态码，也不规定传输协议。无人激活某别名时怎样表示结果，见反查的信息流表，而不是从失败分支推断。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [查看按别名反查的请求、响应字段和无人激活时的 Null 结果](functional-alias-query-information-flows.md)
- [反过来，给定用户 ID，查这名用户已激活的功能别名](active-functional-alias-user-query-procedure.md)
- [自动激活功能别名：服务器何时激活，何时可以改分给另一人？](automatic-functional-alias-activation.md)
- [自动停用功能别名：谁触发，先通知谁，再存什么？](automatic-functional-alias-deactivation.md)
- [功能别名接管：谁能提出，何时撤销原使用者的别名？](functional-alias-takeover.md)
