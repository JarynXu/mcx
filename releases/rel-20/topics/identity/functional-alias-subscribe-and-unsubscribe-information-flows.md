# 订阅或取消订阅功能别名：谁向谁发，哪些字段必填？

Rel‑20 TS 23.280 V20.5.1（Stage 2）在网功能别名订阅与取消订阅的四张信息流表。下文的“必填”指表中标为 M 的信息元素。

## 订阅时既要指定别名，也要选择一次或连续通知

MC 业务服务器或位置管理服务器（LMS）是请求方。两者都向负责控制该功能别名的 MC 业务服务器发请求，不是先经一方再转给另一方。

请求有两个必填项：Functional alias 标明要订阅哪个别名；Subscription type 标明要一次通知（one-time notification）还是连续通知（continuous notification）。表中没有通知间隔字段。（§10.13.2.11；表 10.13.2.11-1 前的两个请求方向；Functional alias、Subscription type 两个 M 行）

## 订阅响应报告请求成败，不是别名的激活状态

负责控制该别名的 MC 业务服务器向 MC 业务服务器或 LMS 返回订阅响应。

Functional alias 和 Status 都必填。前者标明所请求订阅的别名，后者说明这次订阅请求成功或失败；成功不表示通知已经送达。（§10.13.2.12；表 10.13.2.12-1 前的两个响应方向；Functional alias、Status 两个 M 行）

## 取消订阅时，请求表只列别名

MC 业务服务器或 LMS 向负责控制该别名的 MC 业务服务器发取消订阅请求。

唯一列出的信息元素是 Functional alias，必填，指要取消订阅的那个别名。与订阅请求不同，这张表不列 Subscription type，不需要按这张表重选一次或连续通知。（§10.13.2.15；表 10.13.2.15-1 前的两个请求方向；Functional alias 是唯一数据行，状态为 M）

## 取消订阅响应也返回别名和请求结果

负责控制该别名的 MC 业务服务器向 MC 业务服务器或 LMS 返回响应。

两项必填：Functional alias 指请求取消订阅的别名；Status 指该请求成功或失败。原文用词有一处不一致：节标题和表题写 Unsubscribe functional alias response，表前一句却写 subscribe functional alias response；别名字段的说明写的是取消订阅。这不是另一次订阅成功的凭据。（§10.13.2.16；节标题、表前方向说明与表 10.13.2.16-1 的表题；Functional alias、Status 两个 M 行）

## 适用边界

四张表规定信息流的参与方和字段，不规定连续通知的频率、通知何时送达或具体协议编码。取消的是对别名的订阅，不是要停用该别名。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [订阅对象如果是“别名配置更新”，另看配置订阅流程](functional-alias-configuration-subscription.md)
- [要停用别名而不是取消订阅，查看激活与停用请求](functional-alias-activation-and-deactivation-information-flows.md)
- [功能别名与组：一个别名能绑几个组，解绑要列什么？](functional-alias-group-binding-information-flows.md)
- [功能别名通知发给谁？激活名单为空时还要带吗？](functional-alias-notify-information-flows.md)
