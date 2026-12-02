# 停用或重新启用 MC service UE：四张信息流表

3GPP TS 23.280 V20.5.1 §§10.19.1、10.19.2.1–.4，Stage 2；限已授权的终端管理和信息流字段。

## 停用的是指定终端的 MC 业务

适用条件：有权限的 MC service 用户远程管理另一用户的指定 MC service UE。

可暂时停用该终端，原因消失后可重新启用。停用期间，MC service 服务器须阻止与该终端关联的全部入向和出向 MC 业务通信，直到重新启用。

依据：§10.19.1 正文。

## 停用请求按两段链路区分目标用户字段

适用条件：Admin 客户端向 UE Management 服务器发送停用请求，或该服务器向目标 UE Management 客户端发送停用请求。

请求者 MC service ID 和目标 MC service UE ID 必带。目标用户的 MC service ID 标为 O，但在 Admin 客户端到 UE Management 服务器这一段，表注要求必带。

依据：§10.19.2.1 表 10.19.2.1-1。

## 停用响应带目标用户和终端，成功失败二选一

适用条件：目标 UE Management 客户端向 UE Management 服务器，或该服务器向请求方 Admin 客户端返回停用响应。

目标用户的 MC service ID 和 MC service UE ID 必带；Success result 与 Failure result 两项各标 O，但表注要求只出现其中一项。Failure result 还给出失败原因。该段导语写的是表 10.19.2.4-1，实际停用响应表题编号是 10.19.2.2-1。

依据：§10.19.2.2 表 10.19.2.2-1。

## 重新启用请求没有单列目标用户 ID

适用条件：Admin 客户端到 UE Management 服务器，或该服务器到目标 UE Management 客户端，传递重新启用请求。

请求者的 MC service ID 与目标 MC service UE ID 均须带。本请求表未单列目标用户的 MC service ID。

依据：§10.19.2.3 表 10.19.2.3-1。

## 重新启用响应用一个必带 Result

适用条件：目标 UE Management 客户端向 UE Management 服务器，或该服务器向请求方 Admin 客户端返回重新启用响应。

目标 MC service UE ID 与表示成功或失败的 Result 均必带。不要套用停用响应表的两项可选结果字段。

依据：§10.19.2.4 表 10.19.2.4-1。

§10.19.1 的编辑注标明参考点、信息流和流程仍在完善。此处不规定 Stage 3 端点、停用整台设备、实际送达或步骤和重试；两段信息流不表示要原样转发同一报文。

另读：[按用户查询关联的 MC service UE ID](mc-service-ue-id-retrieval.md)

[原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip) · [结构化记录](mc-service-ue-disable-reenable-information-flows.json)
