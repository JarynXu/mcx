# 预配置重组：拒绝、移出用户、返回授权结果，各要带谁的 ID？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.15.2.13–.17。五张表区分三件事：拒绝重组操作、从重组组中移出一个用户，以及向客户端返回重组请求的授权结果。M 表示必填；O 表示可选，还要看本行是否附带条件。

## 拒绝重组：两个方向都带组 ID 和拒绝原因，只有发给客户端的表还列请求人 ID

MC 业务服务器发出预配置重组拒绝（preconfigured regroup reject）。

发给 MC 业务客户端时，三项必填：重组请求人的 MC 业务 ID、重组组的 MC 业务组 ID、拒绝重组操作的原因。发给另一台 MC 业务服务器时，表中只有后两项，均必填；没有单列重组请求人的 ID。这里的组 ID 指重组组，不是提供配置的组。（§10.15.2.13、§10.15.2.14；表 10.15.2.13-1 的三个 M 行及表前方向；表 10.15.2.14-1 的两个 M 行及表前方向）

## 移出用户：请求指明要移出谁、从哪个重组组移出

MC 业务服务器向 MC 业务客户端发预配置用户重组的移除请求。

MC service ID 是待移出用户的 ID；MC service group ID 是要把他移出的那个重组组的 ID。两项都是 M。这不是拒绝原重组请求，也不是要求解散整个组。（§10.15.2.15；表 10.15.2.15-1 表前方向；MC service ID、MC service group ID 行）

## 移除响应返回待移出用户的 ID 和操作结果，响应表不列组 ID

MC 业务客户端向 MC 业务服务器回送移除响应。

这张表只列两个必填项：待移出用户的 MC service ID，以及这次移除操作的 Result。请求表单列了重组组 ID，响应表没有；不能把响应中的用户 ID 读成原重组请求人的 ID。（§10.15.2.15、§10.15.2.16；表 10.15.2.16-1 的 MC service ID、Result 两行及表前方向；对照表 10.15.2.15-1 的组 ID 行）

## 授权返回：主叫 ID 和授权结果必填；授权成功还必须带用于本次组呼的组 ID

MC 业务服务器向 MC 业务客户端发送 preconfigured regroup request return。

MC service ID 指主叫方；Authorization result 说明授权成功或失败。这两项均为 M。第一行 MC service group ID 是要与预配置重组组呼关联的组 ID，可由组呼发起方提供，也可由服务器分配。该行虽标 O，说明却要求授权成功时必须出现；对失败，表中没有写“不得出现”。授权成功不是已建立组呼。（§10.15.2.17；表 10.15.2.17-1 表前方向及 MC service ID、第一处 MC service group ID、Authorization result 行）

## 同名的第二个组 ID 是配置来源，不随授权成功转为必填

同一份授权返回中有两行名称都叫 MC service group ID。

第二行标识从哪个 MC 业务组取得配置，标为 O，没有附第一行的成功必带条件。判断字段时要看 Description：一个 ID 关联本次组呼，另一个 ID 指向配置来源。不能用配置来源 ID 代替授权成功时必带的组呼 ID。（§10.15.2.17；表 10.15.2.17-1 两处 MC service group ID 的 Status 和 Description）

## 适用边界

这里只核对信息流的方向、角色和字段。表中未列某个字段，不等于规定传输层一律不得携带相关信息；这些表也不定义拒绝原因码或呼叫建立时机。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [对照组管理客户端的重组响应：那里明确写了失败时不得带临时组 ID，不能套到这里的授权返回](regroup-and-teardown-client-server-flows.md)
- [如果要拆除整个临时组，而不是移出一名用户，另查组管理服务器的拆组通知](regroup-teardown-notification-and-response.md)
- [取消预配置重组：请求和响应各填谁的 ID，结果针对什么操作？](preconfigured-regroup-cancel-information-flows.md)
- [预配置重组：请求带哪两个组 ID，响应里的用户 ID 指谁？](preconfigured-regroup-request-and-response-information-flows.md)
- [预配置重组：新组从哪里取配置，哪些已有组不能直接合并？](preconfigured-regroup-scope-and-configuration-source.md)
