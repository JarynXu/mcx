# MC service UE ID 查询：授权者怎样查用户对应的设备 ID

3GPP TS 23.280 V20.5.1 §10.20，Stage 2；限获授权的 MC service 用户通过 UE Management Admin 客户端发起的 UE ID 查询。

## 请求携带发起人和目标用户

适用条件：授权的 MC service 用户通过 MC service UE Management Admin 客户端发起查询。

客户端将查询请求发给 MC service UE Management 服务器。请求的两项必带信息是发起人的 MC service ID 与目标用户的 MC service ID 列表；后者不是 UE ID 列表。

依据：§10.20.1 流程范围；§10.20.2.1 表 10.20.2.1-1；§10.20.3 步骤 1。

## 服务器逐请求检查是否有权查询这些目标

适用条件：MC service UE Management 服务器收到管理员客户端的查询请求。

服务器检查请求者是否有权查目标 MC service ID 对应的 UE ID。注说明该服务器怎样从 MC service 服务器取得 UE ID 由实现决定。

依据：§10.20.3 步骤 1 后的 NOTE、步骤 2。

## 成功响应须带目标列表

适用条件：服务器返回查询结果。

响应必带请求者的 MC service ID 与成功或失败结果。目标 MC service ID 列表标为 O，但表注要求结果为成功时必须存在。列表里每项目标用户的 MC service ID 必带；其下每个 UE ID 必带，可附人可读描述。原表没有在中间的 UE ID list 行另标状态。

依据：§10.20.2.2 表 10.20.2.2-1 及表注；§10.20.3 步骤 3。

这不是分配 UE ID 或读取实时在线会话的流程，不规定协议端点、权限策略、逐目标失败返回或失败时列表必然缺失。

[原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip) · [结构化记录](mc-service-ue-id-retrieval.json)

[终端 ID 与终端标签的区别](mc-service-ue-id-and-label.md)。
