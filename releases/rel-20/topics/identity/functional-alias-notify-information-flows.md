# 功能别名通知发给谁？激活名单为空时还要带吗？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.13.2.13、10.13.2.14。这里是服务器之间的功能别名通知请求和响应。M 表示该信息元素必填。

## 请求由控制别名的服务器发出，目的端可为 MC 业务服务器或位置管理服务器

确定 Notify functional alias request 的发送方与接收方。

表前列出两条方向：控制功能别名的 MC 业务服务器 → MC 业务服务器；控制功能别名的 MC 业务服务器 → 位置管理服务器（LMS）。这不是由 MC 业务客户端接收的别名状态通知。（§10.13.2.13；表 10.13.2.13-1 表前两组发送方和接收方）

## 请求必填两个元素：请求订阅的别名、激活该别名的用户 ID 列表

控制别名的服务器向接收服务器发通知请求。

Functional alias 是被请求订阅的功能别名。List of MC service IDs 列出激活该别名的 MC 业务用户 ID，不是订阅通知的用户清单。两行状态均为 M。（§10.13.2.13；表 10.13.2.13-1 Functional alias、List of MC service IDs 两行及 M 状态）

## 名单可以没有成员，但名单这个元素不能省

通知中的激活名单没有任何成员。

请求表把 List of MC service IDs 标为 M，表注又明确允许空列表。空指列表有零个成员，不是说可以省略这个必填元素。（§10.13.2.13；表 10.13.2.13-1 List of MC service IDs 的 M 状态及 NOTE 的 empty list）

## 响应回到控制别名的服务器，响应表仅列一个必填别名

MC 业务服务器或 LMS 对上述功能别名通知作响应。

两条响应方向分别为 MC 业务服务器 → 控制功能别名的 MC 业务服务器、LMS → 控制功能别名的 MC 业务服务器。响应表唯一一行是 Functional alias（M）：它标识请求获取激活用户名单时所针对的那个别名，不是名单本身。该表未列用户名单或结果状态。（§10.13.2.14；表 10.13.2.14-1 表前两条方向、唯一信息元素及其说明）

## 适用边界

两张表给出信息流方向和内容，不规定何时触发通知、是否同时通知两方、使用哪种协议或怎样编码空列表。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [区分服务器间的名单通知与发给客户端的别名状态通知](functional-alias-activation-and-deactivation-information-flows.md)
- [对照查询结果中明写的 Null 与通知请求中允许的空列表](functional-alias-query-information-flows.md)
- [功能别名与组：一个别名能绑几个组，解绑要列什么？](functional-alias-group-binding-information-flows.md)
- [订阅或取消订阅功能别名：谁向谁发，哪些字段必填？](functional-alias-subscribe-and-unsubscribe-information-flows.md)
