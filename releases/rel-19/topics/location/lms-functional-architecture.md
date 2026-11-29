# LMS 是独立服务，还是 MC 业务服务器的一部分？

**Rel‑19 把位置管理服务器（LMS）与 MCPTT、MCData、MCVideo 等业务服务器定义为不同的逻辑角色。** 图 5.2-1 画的是应用平面上谁与谁交互，不规定 LMS 要独立进程、容器、主机或域名，也不能据此推定 LMS 必须放进某个业务服务器。查规范分工不用抓包；判断一套系统如何部署，要看该系统的部署与服务配置。

依据：**3GPP TS 24.283 V19.3.0，Rel‑19，Stage 3** 的[§§5.1–5.2，印刷页 13–14](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=14)。§5 明说功能模型以 TS 23.280 [3] 的 Stage 2 架构为基础；本页只核 TS 24.283 的定义，不用该引用补协议或部署要求。

## LMS 与谁交互？

| 参考点 | LMS 的逻辑对端 | 怎样分辨 |
| --- | --- | --- |
| CSC-14 | **LMC**，位置管理客户端 | LMC 可以在终端（UE）或调度台等设备上。LMC 与 LMS 交互，办理登记、获取业务授权、请求、接收和上报位置。LMS 处理 LMC 的位置报告与查询；查询所需的位置可能已存，也可能还需取得。 |
| CSC-15 | **MC 业务服务器**，如 MCPTT、MCData、MCVideo | 业务服务器**作为获授权的 LMC** 时，LMS 处理它对待取得或已存位置的请求，也与其交互，取得并保存 MC 业务客户端已报给该业务服务器的位置。承担这个角色不使业务服务器变成 LMS，也不证明它已经登记或获准执行某一操作。 |
| CSC-22 | **另一 LMS** | LMS 可向其他 LMS 请求位置，也可向它提供位置。这里区分的是逻辑 LMS，不按 IP、域名或进程计数。 |
| CSC-24 | **配置管理服务器（CMS）** | 规范列了这个参考点，却没有定义它使用的协议。LMS 与 CMS 的这段交互不是 LMS 向 LMC 下发位置配置的回调。 |
| IWF-4 | **互通功能（IWF）** | LMS 可向 IWF 请求位置，也可向它提供位置。是否支持这个参考点、某次跨系统请求怎样走，另查[互通的 IWF-4 及其可选性](../interworking/scope.md#iwf-1-到-iwf-4-各连什么位置接口可不可以没有)。 |

[图 5.2-1、§§5.2、5.3.1、5.3.2 起始，印刷页 14](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=15)；[§5.3.2 续文、§§5.4.2–5.4.7，印刷页 15](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=16)。

**KMS（密钥管理）没画在这张图里。** §5.3.2 仍说 LMS 按需要与 KMS、CMS 交互，取得所需的功能参数。不能把 KMS 接到图中只连 CMS 的 CSC-24，也不能由图省略 KMS 得出“LMS 不与 KMS 交互”。这里没说每笔位置请求都访问 KMS 或 CMS；不把这句话当成密钥流程。

§5.4.7 另列为位置管理服务提供信令控制面支持的 **HTTP-1、HTTP-2、HTTP-3** 参考点，图 5.2-1 未画出它们。它们是参考点名，不是三个 HTTP 版本，也不是对 CSC-14、CSC-15 等每项操作的协议指定。按实际信令功能区分这两条 CSC 参考点上的 HTTP 与 SIP 用法，读[TS 23.280 V19.10.1 的参考点规则](reporting.md#两种参考点不要只按-sip-或-http-认消息)。

## 业务服务器要位置，就等于它也向 LMS 注册吗？

不等于。看同一版的操作表：**`LMS_Reporting` 的 `RegistrationRequest` 消费者列的是 LMC**；**`LMS_Information` 的 `LocationInfoRequest` 发起方可为 LMC、MC 业务服务器、IWF 或另一 LMS**。后一个操作的程序标题写 `LocationRequest`，不是另一类注册。操作表说明谁可以作为请求端，不保证身份已核验或请求获准。看到一笔业务服务器的查位置请求，不能因此判它走过 LMC 的 `LMS_Reporting` 注册，也不能据这张表判所有网络实体都不受登记或授权约束。[表 6.1-1，印刷页 16](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=17)；[表 6.3.2.1-1、§6.3.2.2.1，印刷页 24](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=25)。

要判断终端客户端是否已登记、是否收到配置，另查 [LMC 注册与配置回调](lms-registration-configuration.md)；问组动态数据、初次注册与位置上报触发，查[位置报告和组目标](reporting.md)；问一笔报告是否已提交给 LMS，查[位置上报](lms-location-report-publish.md)。

## 另一 LMS，还是同一 LMS 换了服务实例？

CSC-22 的对端是**另一逻辑 LMS**。§7.1.10 和 §7.2.10 的 HTTP 重定向说的是**同一 LMS 内**换到另一服务实例。若核实按这两节发生重定向，换实例并不构成 CSC-22。只看到 307/308 或目标主机名变化，不能据此判当前与目标是同一或不同逻辑 LMS，也不能判重定向完成或得到了位置。要查一次性位置查询为何向负责目标的另一 LMS 另发请求，按[一次性位置请求的目标选择](lms-one-time-location-request.md#我问了哪些人哪些位置可以给我)读该程序，别套用重定向。[§5.4.4，印刷页 15](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=16)；[§7.1.10，印刷页 60](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=61)；[§7.2.10，印刷页 72](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=73)。

### 回调的 307 和 308 会改写原地址吗？

**不能凭一次重定向认定原回调地址被改写。** §7.1.10 和 §7.2.10 把业务请求、通知和回调都纳入上面的同一 LMS 实例规则。如果 HTTP 服务器将本次请求重定向到同一 LMS 的另一服务实例，307（临时）或 308（永久）的 `Location` 头必须给出**这次的目标 LMS 服务实例 URI**。这两个小节没有规定写回注册、请求或订阅保存的回调地址；不因 308 的名称就永久改地址。原回调的接收方按具体过程是 LMC 或其他请求客户端。这两节没有说明这样的接收端怎样对应所写的 LMS 实例。[§7.1.10，印刷页 60](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=61)；[§7.2.10，印刷页 72](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=73)。

这版 OpenAPI 的四个回调 **POST** 都列了 307 和 308，分别引用 `TS29571_CommonData.yaml` 的同号应答。两种重定向与下表另列的成功应答不是同一件事。

| 查哪笔回调 | 附录用哪个字段找原地址 | 同一回调在该附录另列的成功应答 |
| --- | --- | --- |
| [A.2 配置通知 `locationConfiguration`，印刷页 74](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=75) | `locationConfigUri` | 204，无正文 |
| [A.2 索要报告 `locationRequest`，印刷页 74–75](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=75) | `locationRequestUri` | 200，正文是 `MCUELocation`；不套用其他回调的 204 |
| [A.3 一次性查询通知 `locationRequestResponse`，印刷页 90](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=91) | `locationNotificationUri` | 204，无正文；请求体是 `LocationNotification`，204 文案仍称配置收件 |
| [A.3 订阅通知 `subscriptionNotification`，印刷页 91](https://www.etsi.org/deliver/etsi_ts/124200_124299/124283/19.03.00_60/ts_124283v190300p.pdf#page=92) | 此处字面为 `subscriptionResponseUri`；§7.2.5.2.2 用 `locationNotificationUri` | 204，无正文；不借重定向消除回调地址的写法差别 |

例如，配置通知原本按注册中的 `locationConfigUri` 发出。匹配的 307 或 308 即使给了 `Location`，也不确认目标 LMC 已收到配置，更不证明配置已生效。注册创建的 201 中，`Location` 则表示**新注册资源 URI**。确认这次发往哪里、目标是否收到以及是否有后续应答，要对上实际回调与对应端点；单独的重定向码或截取不到头，不能补出目标或认定送达失败。两条重定向规定将其他细节指向 TS 29.500；这里不补自动跟随、重发、凭据转交或不同写法互认的规则。

要核具体收件码、回调地址或内容差异，分开读[配置通知](lms-registration-configuration.md)、[索要报告](lms-location-report-request.md)、[一次性通知](lms-one-time-location-request.md)和[订阅通知](lms-subscription-notification.md)。

[结构化条件](lms-functional-architecture.json) · [来源清单](../../sources.json)
