# 跨服务器查 MCPTT 位置：200 OK 之后，谁的位置可以回给谁？

A 请自己的 MCPTT 服务器查询 B、C 的位置。另一服务器的参与 MCPTT 功能收到查询后，**先给入站 SIP MESSAGE 回 200 OK，再分别检查 B、C 是否同意把自己的位置给 A**。即使 B 没授权，A 的服务器也可能已经收到 200；这个响应不是 B 的位置报告。

## 收到请求，先认出谁在查

若因资源不足无法处理，或有拥塞风险，参与功能可以用 SIP 500 拒绝，也可以在 500 中带 `Retry-After`；走拒绝分支就不再执行后续步骤。未这样拒绝时，参与功能须用入站 `P-Asserted-Identity` 中的公共用户标识确定**请求者**的 MCPTT ID，再按 TS 24.229 发送 200 OK。两种身份在业务授权时绑定。见 [TS 24.379 V19.4.0 §13.2.3.3 第 1–3 步及注 1，印刷页 577](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=578)。

## 对名单里的每个目标做什么？

目标取自 `application/resource-lists+xml` 正文中每个 `list/entry` 的 `uri` 属性。以 B 为例：

1. **查共享权限。** 要查的是“B 是否授权向 A 提供 B 的位置”。若没有，便静默跳过 B，对 C 仍须另行判断。本条不规定 B 怎样授权；这也不同于[终端发送报告时的上报验权](mcptt-report-reception.md)。
2. **看是否要向 B 更新位置。** 第 4(ii) 项看两个条件：没有 B 的已存位置，**或**请求中的 `Request.refresh="true"`。第 4(iii) 项另查：有已存位置，但其年龄超过实现选定的阈值。各项条件成立时，须按 [§13.2.3.1 的终端请求格式](mcptt-location-request-to-client.md)向 B 请求即时更新，等待由实现决定的一段时间，收到报告时保存或更新位置。判断资料有多旧和等待多久是两个量。本条没给固定秒数；不能从 `refresh=true` 加上旧数据推算一定发一条还是两条，也没写超时后一定回旧位置。
3. **按请求中的区域筛选。** 若入站位置正文的 `Request` 含本项所述的 `LocationFilter`（`location-info` 的 `anyExt` 扩展），以其 `AreaIdentifier` 中的 `TriggerId` 内容标识区域。`AreaIn=true` 而 B 在区外，或 `AreaIn=false` 而 B 在区内，两种情况下都跳过余下步骤，不据此发 B 的报告。第 4(iv) 项写的是跳过“本过程”的余下步骤，不像第 4(i) 项明说“对该客户端”。不能用过滤条款断言后续名单项一律中止或一律继续。

[第 4(i)–(iv) 项与注 2，印刷页 577](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=578)。请求即时更新不等于已收到新测量。

## 给谁回，回的又是谁？

处理到第 4(v) 项时，参与功能按 TS 24.229 和 RFC 3428 **另发一条 SIP MESSAGE**。这条消息不是最初的 200 OK。

| 在哪里看 | A 查 B 时，里面是什么 |
| --- | --- |
| SIP 请求行的 `Request-URI` | **A 所属参与 MCPTT 功能**的公共业务标识，不是 A 或 B 的终端地址。 |
| `ReportID` 属性 | 复制入站请求的 `RequestID`，用来对应这次查询。 |
| `Report/CurrentLocation` | **B** 的当前位置。位置形式取决于配置和实现，可以是小区标识，不保证有经纬度。 |
| `Report/mcptt-reporting-uri` | **B 的 MCPTT ID**，标明报告说的是谁。 |

位置报告的正文类型是 `application/vnd.3gpp.mcptt-location-info+xml`，根元素是 `location-info`，其中包含 `Report`。见[第 4(v) 项与注 3，印刷页 578](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=579)。A 所属的参与功能收到报告后，[怎样再转给 A](mcptt-report-reception.md)是 §13.2.4.2 的下一段程序；这里完成发送，不等于 A 已收到。若入站请求直接来自 MCPTT 客户端，查[客户端位置查询的三项拒绝和目标选择](mcptt-client-location-request.md)。若线上是向 LMS 发 HTTP POST，应查[一次性位置请求](lms-one-time-location-request.md)。
