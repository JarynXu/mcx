# MCVideo 用户档：限制私呼失败原因通知的权限

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCVideo 用户配置档的 allow-failure-restriction。 表 10 面向为该用户执行始发参与功能的 MCVideo 服务器。

- `true`：该用户获准按 TS 24.281 限制私呼失败原因的通知。
- `false`：该用户未获准作这项限制。不表示失败原因一定会发送。
- 元素缺项：表 10 未规定取值。该元素可以列在规则 `actions` 内，Schema 声明为 `xs:boolean`，也未规定默认值。

表前写明对应 TS 24.483 §13.2.38L 的 `FailRestrict`。这里只核表 10 及其引用，不由许可判断一次实际通知是否发生。若要查[私呼发起或开始方式的许可](mcvideo-user-profile-private-call-origin-and-participation.md)，走相邻主题；[MCPTT 的同名字段](mcptt-user-profile-private-call-failure-restriction.md)另按它的表读。

依据：[TS 24.484 V20.1.0 官方原文 ZIP](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)；§9.3.2.1 第 11(b)(xi) 项、§9.3.2.3、§9.3.2.7 表 9.3.2.7-10。
