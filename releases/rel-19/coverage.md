# Release 19：能回答的问题与覆盖边界

本目录仅覆盖所列问题和条件，不是Release 19整版完成声明。主题数量不是完成率，也不代表条款、实现或互通场景的覆盖比例。
“能回答”指可从已列主题找到有来源的条件化答案；“只到条件或接口”指出不能直接跨越的步骤；“尚未建立的结论”是本知识库的边界，不是断言标准没有相关规定。
先选业务，再读链接主题的共同条件、角色、事件、条款和限制。本页只是导航，不替代原主题的shall/should/may、否定条件或源文疑义。
同属Rel19不代表不同规范的精确版本已验证互通。Stage1是需求层，Stage2是架构/信息流层，Stage3是协议层；Stage3片段也不自动构成完整可运行实现。RFC依赖不是Rel19规范。

[业务域目录](domains.json) · [按问题阅读](reading-paths.json) · [全部主题](topics.json) · [来源版本](sources.json)

## MCData数据业务

[查看本域全部主题](topics-mcdata.json)

### SDS：在网发送、会话与回执

- **能回答：**可按控制面/媒体面入口查准入、逐段响应、会话标识与消息标识，以及送达/已读通知的不同证据。
- **只到条件或接口：**MSRP响应、分块接收、standalone收尾及session带内通知只在各页角色和事件条件内成立；来源侧200不是全组送达。
- **尚未建立的结论：**完整MSRP/RFC错误恢复、逐消息可靠性及24.282 V19.7.0与24.582 V19.0.0的完整接口映射、组合互通未建立。

入口：[SDS发送准入与承载选择：控制面阈值不是发送上限](topics/mcdata/sds-transmission-selection.md)；[SDS回执：SIP响应、送达与已读的不同证据](topics/mcdata/sds-disposition-timing.md)；[SDS session 后续使用：会话标识、消息证据与媒体边界](topics/mcdata/sds-session-message-evidence.md)；[SDS媒体确认：CF受理与终端交付分开判断](topics/mcdata/sds-msrp-response-boundary.md)；[Standalone SDS媒体收尾：最后响应与停止发送](topics/mcdata/sds-msrp-standalone-release.md)；[SDS session回执：业务类型与MSRP响应不同](topics/mcdata/sds-session-inband-notification.md)。

所列入口的来源：3GPP TS24.282 V19.7.0；3GPP TS 24.582 V19.0.0。具体Stage、条款及跨源差异以各主题为准。

### 离网SDS：消息与通知各自重发

- **能回答：**可区分TFS1/CFS1消息重发、TFS2/CFS2通知重发、TFS3等待显示及原消息关联。 普通初发另可查目标、conversation与新消息标识、UTC时间及可选回复/应用/处置上下文。
- **只到条件或接口：**仅离网standalone SDS所列信令分支；计数含初发、停止重发不是收到确认，READ仍需相应事件。 初发须通过适用的AllowedSDS守卫；保存SHALL与携带MAY分开，表O不取消目标字段的过程SHALL。
- **尚未建立的结论：**不覆盖完整发现、地址配置、安全、通知聚合或可靠交付；目标状态名称缺口不补成完整路由。

入口：[离网SDS重发：次数上限不是送达确认](topics/mcdata/offnetwork-sds-retransmission.md)；[离网SDS接收：重复消息与已读等待](topics/mcdata/offnetwork-sds-reception-and-read.md)；[离网SDS通知：原消息关联与独立重发](topics/mcdata/offnetwork-sds-notification-retry.md)。 另查[离网SDS：首次发送的目标与关联上下文](topics/mcdata/offnetwork-sds-initial-context.md)。

所列入口的来源：3GPP TS24.282 V19.7.0。具体Stage、条款及跨源差异以各主题为准。

### FD：HTTP与MSRP媒体面分别判断

- **能回答：**可查文件上限、HTTP存入/可用/下载证据，以及MSRP空SEND、分块收尾、服务器先响应、暂存和终端重组。另可查PF条件完成通知、CF直接或条件聚合路由、目标PF及客户端通知交付；普通媒体面FD服务器无预告释放另按类型策略及CF/PF/客户端事件区分BYE、原因与逐段资源收尾。 其他已参与授权用户的媒体FD无预告请求另可查INFO生成、PF条件转发及CF配置授权/释放调用。
- **只到条件或接口：**终端内部下载完成指示不同于PF有条件的完成通知；PF暂存完成不等于终端下载。HTTP调用不能补到媒体面。 路由从实际PF完成事件及完成更新请求起，CF/目标PF各按实际收到与入口守卫执行；不补helper未逐项列出的CF入口字段。 授权者INFO200只表示请求接受，不证明媒体停止、跨段收尾或文件删除。 §11.3延期组文件列表查询同时适用于HTTP与媒体面，但须有PF存储记录；不要求已下载成功，不扩展HTTP下载算法。
- **尚未建立的结论：**媒体面ACK错引、SDP/MIME差异及普通转发中PF如何获知终端完整下载仍未闭合；未给完整文件系统、断点续传或全端交付保证。聚合策略选择、TDC1表的SDS实例范围与FD正文差异、晚到通知、PSI发现、完整事务恢复及客户端专门200/关联算法仍未闭合；NOTE6为容量说明，聚合放行及202不证明全员下载或原主叫已看到结果。

入口：[FD 发送准入：文件上限、单次额度与拒绝来源](topics/mcdata/fd-size-admission.md)；[HTTP 文件分发：文件已存、URL 已通知与下载成功](topics/mcdata/fd-http-file-and-signalling-evidence.md)；[FD 接收决定：自动下载、接受、延期与完成通知](topics/mcdata/fd-download-decision-and-completion.md)；[媒体面 FD：何时能发文件，响应如何触发收尾](topics/mcdata/fd-msrp-start-and-originator-result.md)；[媒体面 FD：服务器 200、转发与暂存分别证明什么](topics/mcdata/fd-msrp-hop-ack-and-storage.md)；[媒体面 FD：收齐文件、信令面完成指示与业务通知](topics/mcdata/fd-media-reception-and-signalling-report.md)。 另查[媒体面FD的服务器主动释放：BYE、原因与逐段资源收尾](topics/mcdata/media-fd-server-release.md)。 另查[媒体面FD：授权参与用户请求无预告释放](topics/mcdata/media-fd-authorized-user-release.md)。

所列入口的来源：3GPP TS24.282 V19.7.0；3GPP TS 24.582 V19.0.0。具体Stage、条款及跨源差异以各主题为准。

### IP Connectivity：建立、隧道与释放

- **能回答：**可查直接双客户端IPCONN的信令准入、端点/锚点参数、条件中继、GRE-in-UDP约束及逐段释放证据。
- **只到条件或接口：**媒体路径不必经过每个信令服务器；200/ACK、隧道建立和应用成功分开。用户主动与服务器无预告释放按各自入口适用。
- **尚未建立的结论：**sport/s-port语法差异、失败探测及逐隧道销毁未闭合；无完整RFC实现或精确版本互通保证，不能搬用SDS的MSRP成功收尾。

入口：[IP Connectivity 的服务器路径与分段响应](topics/mcdata/ipconn-server-path.md)；[IP Connectivity 的媒体协商、应用信息和失败证据](topics/mcdata/ipconn-media-and-success-evidence.md)；[IPCONN媒体路径：隧道建立、逐跳中继与IP交付](topics/mcdata/ipconn-tunnel-and-delivery.md)；[MCData 会话的服务器释放：无预告 BYE、原因与参与者范围](topics/mcdata/session-server-release.md)。

所列入口的来源：3GPP TS24.282 V19.7.0；3GPP TS 24.582 V19.0.0。具体Stage、条款及跨源差异以各主题为准。

### MBMS：公告与监听反馈

- **能回答：**可查按TMGI保存/取消公告、SDP关联、保护验证、listening/not-listening分支及PF身份校验；NOTE5另说明初始映射交集与映射后接收区域。MB2组FD另可查Map/Unmap角色、关联字段和MSRP仍进行时的单播回归。
- **只到条件或接口：**公告与监听仅按24.282 V19.7.0第19章；MB2组FD映射按24.582 V19.0.0第7.4节的终止侧、MSRP/SDP及公告前提。两版本分别取证，公告、监听、映射、业务数据到达分别判断。
- **尚未建立的结论：**§19A multicast join/leave通知仍见独立有限主题；MB2组FD映射不扩为SDS或5GS MBS。完整承载创建、媒体处理、密钥、重传修复、无线检测及端到端交付链未建立，也不保证两个固定快照完整互通。

入口：[MBMS公告与终端监听条件](topics/mcdata/mbms-announcement-and-listening-conditions.md)；[MBMS监听反馈：触发、对象与证据边界](topics/mcdata/mbms-listening-feedback-boundary.md)。 另查[FD MBMS：组到承载的映射与解除](topics/mcdata/fd-mbms-group-bearer-mapping.md)。

所列入口的来源：3GPP TS24.282 V19.7.0。具体Stage、条款及跨源差异以各主题为准。

### 授权、归属、存储、别名及终止

- **能回答：**可按业务对象查服务绑定、设置有效期、归属结果、Message Store对象与文件落点、功能别名结果、HTTP FD取消及延期。
- **只到条件或接口：**各主题只覆盖所列角色、条件与结果；存储确认、PUBLISH 200、NOTIFY、归属及通话参加不可互换。
- **尚未建立的结论：**不把对象存在当作内容已下载；未建立所有跨域、配置schema、存储实现或所有子服务的统一终止算法。紧急变更须另查专门主题。

入口：[MCData 服务授权如何建立绑定：身份来源、并发上限和响应边界](topics/mcdata/service-authorization-binding.md)；[MCData 归属结果：先启动观察，再区分 200、状态与请求关联](topics/mcdata/explicit-affiliation-observation.md)；[对象与文件落点：存入、迁存和重复请求](topics/mcdata/message-store-file-locality.md)；[功能别名结果：PUBLISH 200、NOTIFY 与后续归属](topics/mcdata/functional-alias-state-evidence.md)；[HTTP FD 主叫取消：定位原分发、202与终止结果](topics/mcdata/http-fd-originator-termination.md)；[MCData 会话释放预告：剩余量、TDC3 与延期决定](topics/mcdata/session-release-extension.md)。

所列入口的来源：3GPP TS24.282 V19.7.0。具体Stage、条款及跨源差异以各主题为准。

### 5G MBS：组播接收意愿通知

- **能回答：**可区分两个join与三个leave替代触发、PF目的地址与业务/MBS会话标识，以及绑定成立且含session-id时的媒体意愿指示。
- **只到条件或接口：**仅§19A multicast MBS；join/leave表达接收意愿，不将公告、映射、网络加入或数据接收合成一次成功。无conversation触发与消息session-id关联仍未闭合。
- **尚未建立的结论：**不提供完整MBS公告/监听、下层加入或交付链；mvdata/角色文字、successfully joining前提和相邻listening错引/状态矛盾不裁决，不从意愿报告证明承载完成。

入口：[5G MBS 组播接收意愿：join/leave触发与PF反馈边界](topics/mcdata/mbs-multicast-join-feedback-boundary.md)。

所列入口的来源：3GPP TS24.282 V19.7.0。具体Stage、条款及边界以主题为准。

### 预建立会话上的普通组SDS业务

- **能回答：**可查普通组SDS session的REFER身份、PF准入与有限业务reINVITE和终接结果钩子。
- **只到条件或接口：**已存在预建立会话；REFER200、业务响应与预建立承载身份分别判断。客户端与PF按实际事件处理，不以一段成功证明后段成功。
- **尚未建立的结论：**不补CF分发、完整安全/SIP、资源共享或全端交付；不扩私聊、standalone、FD或紧急过程。

入口：[预建立会话内发起组SDS session：身份、接入与业务结果](topics/mcdata/pre-established-group-sds-use.md)。

固定来源及具体条款以主题为准。

### Ad hoc SDS session：显式列表初建

- **能回答：**可查显式用户列表的客户端、PF与CF有限初建责任，列表/业务身份、各角色配置门槛及成功返回。
- **只到条件或接口：**普通在网按需ad hoc SDS session显式列表；不是私聊或配置组的扩大。缺失配置规则逐角色判断，可选conference动作在媒体步骤之后。
- **尚未建立的结论：**不补完整终接、全员交付、criteria动态确定/修改、预建立、standalone、FD或安全实现。

入口：[Ad hoc组SDS session：显式用户列表如何成为一次组通信](topics/mcdata/adhoc-sds-explicit-list-establishment.md)。

固定来源及具体条款以主题为准。

### 指定他人的独立紧急告警取消

- **能回答：**可查指定他人告警的客户端许可/请求、CF已授权取消分支与接收通知的有限处理。
- **只到条件或接口：**普通配置组、明确另一告警原发起者、无ongoing组通信且无emergency-ind；请求客户端、CF及通知接收者各按条件判断。
- **尚未建立的结论：**不补旧组servercaller、完整PF转交、通知关联、安全或批量取消；不当作SDS/FD通信降级或MCPTT组取消的后续。

入口：[指定他人的MCData紧急告警怎样取消](topics/mcdata/emergency-alert-third-party-cancellation.md)。

固定来源及具体条款以主题为准。

### ad hoc SDS criteria用户集合生命周期

- **能回答：**可查普通在网按需ad hoc SDS服务器criteria查询、结果、持续成员增删及停止职责。
- **只到条件或接口：**CF/PF按各自入口处理，CF增删须ongoing；200先于应用增删，选中用户、邀请对象、参与者和交付结果不同。
- **尚未建立的结论：**不把criteria作为显式列表初建必经步骤；初建15c回指.5而非.6.1未闭合，不覆盖用户主动改criteria、迁移或完整邀请/移除与全员交付。

入口：[ad hoc SDS按条件选人与持续成员变化](topics/mcdata/adhoc-criteria-membership-lifecycle.md)。

固定来源及具体条款以主题为准。

### 普通组 HTTP FD 的控制侧准入与目标选择

- **能回答：**可查 HTTP 分类与 FD SIGNALLING PAYLOAD/group-fd 条件、组文档成功门槛、组配置/成员/发送权限，以及前序通过后的归属目标和出站身份。
- **只到条件或接口：**普通在网本地非重组 HTTP group-fd，按实际 CF 步骤顺序及停止条件读取；前置 MIME/FILEURL 之后才进入组分支，大小与主叫归属门槛仍由既有主题承载。
- **尚未建立的结论：**不把成员资格当发送许可、大小通过或归属；保留 supported-services 量词、元素存在判断和目标回指差异，不替未归属者创建记录，不套媒体面FD、终止或完整下载算法，202不证明交付。

入口：[普通组 HTTP 文件分发：控制侧业务准入与目标身份](topics/mcdata/http-group-fd-controller-admission.md)。

### 私聊媒体面 FD 的 CF 邀请与建会证据

- **能回答：**可查普通单目标媒体面FD的INVITE排队/准入、大小门槛后的唯一目标邀请、出站身份、CF offer/answer方向及正常匹配与暂存200的不同入口。
- **只到条件或接口：**普通在网本地、直接单目标one-to-one媒体面FD，无紧急/迫近危险、Resource-Priority或alert请求；各前序检查未停止才继续，文件大小仍查已有owner。
- **尚未建立的结论：**不搬HTTP202或HTTP-only下载决定到媒体链；§11.2只确认实际caller，保留P-Asserted-Service-Id、request-type复制、角色及跨快照SDS引用/MIME差异，不把CF200当下载完成或完整端到端接通。

入口：[私聊媒体面FD：控制侧邀请与建会响应证据](topics/mcdata/media-fd-private-controller-setup.md)。

### 媒体面 FD 自动接收与终端下载决定

- **能回答：**可查媒体CF缺IE时调用§11.2的自动接收判定，以及终端实际收到媒体FD INVITE后的资源/安全检查、强制接收或用户决定。
- **只到条件或接口：**普通在网、本地、单播私聊或非重组普通组媒体FD；CF缺IE入口与终端已带强制IE入口分别读取，前序准入仍有效，终端接受限定无关联CANCEL。私聊CF关联页仅适用于one-to-one，组caller另据原文。
- **尚未建立的结论：**不把自动接收阈值当发送许可；缺metadata不借HTTP URL回退，不搬TDU2。保留§11.2无括号条件及403/480重叠，不裁决唯一响应算法，不以200证明文件完成或修复ACK媒体引用差异。

入口：[媒体面文件分发：自动接收判定与终端下载决定](topics/mcdata/media-fd-download-decision.md)。

### 普通组媒体 FD 控制侧建立

- **能回答：**可查普通非重组单播组媒体FD的CF前序准入、组配置与权限、大小门槛、归属目标选择、逐成员邀请及响应边界。
- **只到条件或接口：**普通本地在网group-fd，无紧急/迫近危险/alert或Resource-Priority，组优先状态均为false；各段依实际事件和前序未停止条件读取，不借private-only页闭合组链。
- **尚未建立的结论：**不搬HTTP202、FILEURL、默认值或其他组呼门槛；媒体文件上限219与单次额度208分开。正常目标ID匹配200与232入口不合并，不推全组汇聚或完成，保留信令字段、主体及跨快照SDS/MIME差异。

入口：[普通组媒体FD：控制侧准入、逐成员邀请与响应边界](topics/mcdata/media-group-fd-controller-setup.md)。

### MCData ad hoc SDS 用户主动修改

- **能回答：**可查已有按需ad hoc SDS session的名单/criteria替代请求、PF绑定转发、CF修改许可和容量、实际helper及分角色响应。
- **只到条件或接口：**普通本地在网既有按需ad hoc SDS session；按实际角色和事件读取。criteria修改须原本基于用户criteria建立，不把客户端授权当服务器已通过。
- **尚未建立的结论：**不套初建或PF自动delta；保留许可or/and组合、PF名单复制及step6错引，不补净人数、原子替换、全员收敛或失败回滚。200不证明成员全部完成或SDS交付。

入口：[MCData ad hoc SDS：用户主动修改成员或选人条件](topics/mcdata/adhoc-user-participant-update.md)。

### HTTP FD 被叫别名解析与重建

- **能回答：**可查普通本地one-to-one HTTP FD的被叫别名请求、CF前序门槛和单目标解析、300停止以及客户端另建direct-ID请求。
- **只到条件或接口：**客户端、PF、CF和300接收按实际事件分别适用；新direct-ID请求仍重新受PF/CF门槛约束。旧HTTP证据owner排除别名，仅新direct-ID请求实际进入其直接用户/组目标及前序未拒绝等条件时才可关联读取。
- **尚未建立的结论：**300不是202后续或下载完成，不扩大旧HTTP owner范围。保留PF未单列300转发、MIME/请求方法及解析helper边界，不补选人排序、查询XML、安全绑定或重试算法，不套媒体FD或SDS。

入口：[MCData HTTP FD：被叫功能别名解析与单目标重建](topics/mcdata/http-fd-called-functional-alias.md)。

### MCData ad hoc 组身份确定

- **能回答：**可查独立MESSAGE的criteria请求、PF身份和许可、策略转送、CF选人选组及客户端存储返回身份。
- **只到条件或接口：**普通本地在网criteria组确定，客户端/PF/CF及响应按实际事件适用；不预设准入成功，拒绝与成功分支分别判断。
- **尚未建立的结论：**组身份200不证明成员加入、邀请建会、数据发送或安全建立；旧初建/修改/持续成员owner仅用于比较，不拼必经链；保留显式名单接口及未闭合停止规则。

入口：[MCData ad hoc 组确定：按条件取得组身份](topics/mcdata/adhoc-group-determination.md)。

### MCData 组会话状态观察

- **能回答：**可查当前状态或持续通知请求、PF会话映射、CF观察权限及广播拒绝、订阅者NOTIFY和结束观察。
- **只到条件或接口：**普通本地在网；正常客户端订阅限正在参加的非广播会话，广播拒绝及ad hoc成员变化按独立分支读取，不预设全链成功。
- **尚未建立的结论：**不把观察权限、身份、归属、入会和交付混同；结束订阅不等于退组，ad hoc变化不推广所有配置组。不套PTT/Video，也不补RFC状态合并、XML或安全实现。

入口：[MCData组会话状态：订阅权限、通知与结束观察](topics/mcdata/conference-state-observation.md)。

### MCData 离网组紧急告警

- **能回答：**可查本机许可与状态驱动的发起/重传/取消、远端逐用户记录与位置变化、取消ACK及TFE1到期。
- **只到条件或接口：**固定§16.3，每组状态机与逐用户远端记录分别判断；发起、接收、重复、取消、到期各按实际事件，不预设发起成功或ACK到达。
- **尚未建立的结论：**TFE2不套SDS计数或ACK停发；保留TFE1多人FFS、位置条件及CANCEL ACK originator源文差异，不推可靠送达或远端列表改变自身E状态，不移植在网许可。

入口：[MCData离网组紧急告警：本机状态、远端记录与取消](topics/mcdata/offnetwork-group-alert-lifecycle.md)。

### 本地直接 ID 位置查询

- **能回答：**可查同PF管理目标的直接ID请求、身份和请求许可、逐目标分享/刷新/过滤，以及目标报告与关联字段。
- **只到条件或接口：**在网本地直接用户ID列表；客户端请求、PF处理目标及报告各依实际事件，不把后续成功当拒绝或静默忽略的共同前提。
- **尚未建立的结论：**200先于逐目标处理，不证明位置已取得或新鲜；请求许可、分享许可、报告授权分开。不扩功能别名、跨PF、完整持续配置、测量安全或位置触发业务动作。

入口：[MCData按需位置请求：本地目标许可、刷新与报告证据](topics/mcdata/local-location-request.md)。

### 功能别名与组的绑定及解绑

- **能回答：**可查客户端许可和绑定专用激活检查、PF身份及转送、CF同用户组冲突检查与记录创建或移除。
- **只到条件或接口：**在网本用户发起绑定或解绑，各角色依实际请求和响应事件处理；记录动作须前序未停止且request-type匹配，再按binding-ind区分。
- **尚未建立的结论：**保留两组177守卫、178适用范围、分类层级/PSI及200目的地差异，不自行修成互斥算法。成功提示和记录变更不证明激活、停用、组成员变化或媒体交付；不补多组回滚和部分成功。

入口：[MCData功能别名与组绑定：许可、记录变更及响应边界](topics/mcdata/functional-alias-group-binding.md)。

### 本地位置报告配置

- **能回答：**可查当前PF管理的直接ID目标配置请求、身份与许可、逐目标分享、配置下发存储、Full/Update及有限触发入口。
- **只到条件或接口：**在网本地直接ID配置，各角色按实际请求、下发或接收事件处理；正常后续以前序未停止为条件，200先于逐目标分享检查。
- **尚未建立的结论：**200不证明所有目标已应用配置；Update省略不删除旧元素，删除需Full。配置收到不等于立即报告，周期配置删除不关闭其他触发或显式Request；不补完整测量、地理围栏、自适应和全局停报算法。

入口：[MCData本地位置报告配置：许可、替换更新与触发边界](topics/mcdata/local-location-configuration.md)。

### 组地理区域通知与归属入口

- **能回答：**可查PF位置Report授权、区域事件后的通知、客户端处理和PF收到200的有限证据。
- **只到条件或接口：**本地PF服务客户端，实际收到符合Content-Type及Report结构的请求并授权后，发生组区域进入/离开事件才调用通知；客户端接收与PF响应分开。
- **尚未建立的结论：**位置配置或查询不保证产生Report或区域事件；通知200不证明归属完成。保留分类与构造差异，不扩区域测量判定、紧急区域链、跨系统或完整归属状态机。

入口：[MCData组地理区域通知：归属入口与响应证据](topics/mcdata/group-geographic-notification.md)。

### 协商式归属请求的终止侧接收

- **能回答：**可查终止PF权限和投递、客户端按原文入口询问用户，以及接受后按组状态调用归属或撤销的条件。
- **只到条件或接口：**协商请求已实际到达终止PF或目标客户端；命令入口保留原文组列表AND，各事件分别适用，用户接受及对应组状态满足才调用后续归属程序。
- **尚未建立的结论：**许可、交付、用户接受与最终组状态分别判断；组地理区域通知不经用户同意的分支不能套协商入口。不扩完整起始转送、强制模式、批量目标用户、安全或最终组状态机。

入口：[MCData协商式归属请求：终止侧许可与用户决定](topics/mcdata/negotiated-affiliation-reception.md)。

### SDS会话逐消息发送

- **能回答：**可查普通单播one-to-one/组SDS session客户端媒体就绪、逐消息许可与大小、payload至MSRP SEND构造入口。
- **只到条件或接口：**按实际主叫/终接及active/passive事件判断媒体就绪；逐消息发送时许可与大小待检查，通过适用条件后才在已建立MSRP连接构造。
- **尚未建立的结论：**TS24.582 V19.0.0与24.282 V19.7.0仅按所列caller对照，不声称完整互通。排除standalone、离网、FD、IPCONN、MBMS/MBS及ad hoc/预建立额外条件，不提供对端交付证明或完整传输安全重传。

入口：[SDS会话逐消息发送：媒体就绪、许可与构造入口](topics/mcdata/sds-session-send.md)。

### 跨PF位置查询的逐跳责任

- **能回答：**可查请求者PF分派、目标PF逐目标分享检查与刷新、报告回程及客户端配置路由的有限入口。
- **只到条件或接口：**在网直接ID列表，目标位置由不同PF管理；每个handler依实际收到的有效输入和本身守卫适用，拒绝与异常剥离不继承其他角色成功前提。
- **尚未建立的结论：**有效输入不证明必达；请求者PAI映射、完整OR/AND剥离守卫、刷新RequestId映射和配置PAI回程缺失或陈旧四项缺口保留。两个200不证明全部目标定位成功，不借本地owner闭合完整跨PF链。

入口：[MCData跨PF位置查询：逐跳许可、正文边界与报告回程](topics/mcdata/cross-pf-location.md)。

## MCVideo视频业务

[查看本域全部主题](topics-mcvideo.json)

### 在网通话、发送与接收

- **能回答：**可区分私呼、预安排组、chat、广播的信令结果，以及按用户/源的发送与接收控制、单源停止和通话释放。
- **只到条件或接口：**所列普通在网transmission-control及单源接收/停止分支按各页条件读取；SIP 200、发流许可、收流许可、首帧显示不能互作成功，不推广到所有MCVideo模式。
- **尚未建立的结论：**不代表所有会话模式、异常恢复和媒体编解码已覆盖；不得把MCPTT话权或一个源停止扩成整通话结束。

入口：[MCVideo 按需私呼：客户端邀请、应答与接通证据](topics/mcvideo/private-call-client-signalling.md)；[MCVideo预安排组呼：required、最低人数与Unconfirmed成功](topics/mcvideo/prearranged-call-setup-result.md)；[MCVideo普通chat控制侧：资格、初建/已有分支与媒体许可](topics/mcvideo/chat-ondemand-admission.md)；[MCVideo广播媒体角色：发起者发送、接收者Mode0与拒绝反向发送](topics/mcvideo/broadcast-media-roles.md)；[普通在网 MCVideo 发送：入会不等于可发送](topics/mcvideo/participant-transmission-control.md)；[普通在网 MCVideo 接收：按源通知、许可与结束](topics/mcvideo/participant-reception-control.md)；[某个源无人接收：T11到期、停止命令与T3确认](topics/mcvideo/server-stream-idle-termination.md)。

所列入口的来源：3GPP TS24.281 V19.3.0；3GPP TS24.581 V19.2.0。具体Stage、条款及跨源差异以各主题为准。

### 拉取另一客户端视频

- **能回答：**可查A拉B的角色、pull类型、CF双边许可、被叫隐式媒体请求及用户/服务器释放入口。
- **只到条件或接口：**仅普通在网按需one-to-one、使用transmission control；被叫拒绝仍有效，隐式请求不是授予。
- **尚未建立的结论：**不覆盖one-from-server或pull专属完整媒体状态机；未建立隐式请求相对200的独立时序、首帧或同步停止证明。

入口：[向另一客户端拉视频：请求角色与双边授权](topics/mcvideo/video-pull-request-and-authorization.md)；[拉视频的开始与结束：媒体请求、通话成功和释放分开判断](topics/mcvideo/video-pull-start-and-release.md)。

所列入口的来源：3GPP TS24.281 V19.3.0。具体Stage、条款及跨源差异以各主题为准。

### 推送本端视频给另一客户端

- **能回答：**可查 push 会话类型、服务 PSI 与目标、CF 双边权限、被叫提示、可选保存及用户/服务器释放入口。
- **只到条件或接口：**仅普通在网按需 one-to-one、使用 transmission control；私呼 helper 仍保留各自条件，提示、接受、通话成功、媒体许可和实际接收分别判断。
- **尚未建立的结论：**不覆盖 one-to-server、完整 PF 分类/准入或 push 专属媒体状态机；PSI 用途及两类目标字段差异无消解规则，释放错引保留，不证明首帧、文件落盘或同步停止。

入口：[向另一客户端推视频：服务地址、目标与双边权限](topics/mcvideo/video-push-request-and-authorization.md)；[收到推视频邀请：提示、接听、可选录制与释放证据](topics/mcvideo/video-push-observation-and-release.md)。

所列入口的来源：3GPP TS24.281 V19.3.0。具体Stage、条款及跨源差异以各主题为准。

### 普通离网自动私呼

- **能回答：**可查已确定两用户间的自动建立、拒绝、P2/P5到P4的端点事件，以及RELEASE、超时、P1保留标识与P0清理。
- **只到条件或接口：**MONP信令入口；发起端媒体调用角色称谓及clause a.b占位引用保留。自动终接端按原文以terminating MCVideo client调用；RELEASE接收分支不另加originating发送者限制，完整消息分派和鉴权未核。
- **尚未建立的结论：**本项仅自动路径；手动等待、应答、建立前取消及有限本地释放另按手动主题条件读取，不自动继承本项。不是离网组呼或完整发现/安全/媒体控制实现；未闭合发送与接收许可、首帧、双端同步停止或重叠超时优先级。

入口：[离网自动私呼：发起资格、接受与拒绝](topics/mcvideo/offnetwork-private-auto-setup.md)；[离网私呼接通：双方状态和媒体许可缺口](topics/mcvideo/offnetwork-private-media-entry.md)；[离网私呼结束：逐端响应、超时和清除标识](topics/mcvideo/offnetwork-private-release.md)。

所列入口的来源：3GPP TS24.281 V19.3.0。具体Stage、条款及跨源差异以各主题为准。

### 普通离网基本组呼：探测与无需确认加入

- **能回答：**可查探测与超时创建、主动加入和终接无需用户确认的加入判据，以及条件公告回应、本地离开和探测取消。
- **只到条件或接口：**仅既定普通BASIC GROUP CALL、emergency state=false，按S/T各自状态和事件；公告回应另需stored probe response已满足所列条件，不推断初值。
- **尚未建立的结论：**本项仅探测及无需确认加入；S4/S5需用户应答另见独立主题，同组另一BASIC呼叫的条件合并另见独立主题；其他类型/优先级及跨过程调度仍未闭合。probe初值、媒体a.b占位与发送错引保留；S3不证明媒体许可、首帧或全组同步，本地离开不结束全组。

入口：[离网组呼：探测、创建与加入判据](topics/mcvideo/offnetwork-group-probe-and-join.md)；[离网组呼：公告回应与本地离开](topics/mcvideo/offnetwork-group-announcement-and-leave.md)。

所列入口的来源：3GPP TS24.281 V19.3.0。具体Stage、条款及跨源差异以各主题为准。

### 离网组呼终接：需用户应答

- **能回答：**可查S1进入S4/S5、用户接受、拒绝或TFG4超时，以及S6保留身份的有限衔接。
- **只到条件或接口：**普通BASIC GROUP CALL且本地要求用户应答；有无Confirm indication独立决定S5/S4，只有所列S5接受支发送ACCEPT。基本控制S状态与类型控制T状态分别判断。
- **尚未建立的结论：**不补配置默认、并发调度、重新加入或完整媒体状态机；a.b占位保留，ACCEPT收发不证明全组加入、接收许可或首帧。

入口：[离网组呼来话：等待用户、接受与拒绝后的状态](topics/mcvideo/offnetwork-group-user-confirmation.md)。

所列入口的来源：3GPP TS24.281 V19.3.0。具体Stage、条款及边界以主题为准。

### 离网普通组呼：同类型条件合并

- **能回答：**可查同组另一BASIC呼叫的身份差异守卫、较早start time或同时间较小call ID选择，基本控制的存储/媒体调用及TFG6/TFG2重启，以及类型侧字段更新。
- **只到条件或接口：**基本控制S3、类型控制T2各自适用守卫；普通同类型，不按originator ID大小或最后类型变更时间决胜。采用被选呼叫SDP不等于同一呼叫期间任意改流。
- **尚未建立的结论：**跨过程调度/取值、平局兜底、其他类型和优先级、全网收敛未闭合；媒体a.b占位不补号，不以保持S3证明媒体许可或首帧，不把重启TFG6当作从合并时刻给满额时长。

入口：[离网普通组呼合并：选择另一通话与本地切换](topics/mcvideo/offnetwork-group-merge.md)。

所列入口的来源：3GPP TS24.281 V19.3.0。具体Stage、条款及边界以主题为准。

### 普通离网手动私呼：等待与应答

- **能回答：**可查manual commencement发起授权、RINGING等待、终接P5用户接受/拒绝或超时及本地完成；另分P2建立前取消、终接P5/P1接收取消、P4释放及后续P3/P1有限出口。
- **只到条件或接口：**两个已确定用户的普通PRIVATE CALL，MONP而非SIP；逐端状态、call id、模式和事件条件分别判断。用户接受仍留P5，RINGING不启动自行补造的等待算法。
- **尚未建立的结论：**P2取消与P4释放不互补CFP3初始化或清理步骤；取消路径完整重传次数、重叠超时调度、媒体a.b、安全、完整异常分派、双端计时同步和首帧未闭合。自动相关页的适用条件不自动继承到手动模式。

入口：[离网手动私呼：响铃等待、用户应答与有限失败](topics/mcvideo/offnetwork-private-manual-answer.md)。

所列入口的来源：3GPP TS24.281 V19.3.0。具体Stage、条款及边界以主题为准。

### 离网MCVideo组呼：本地授权紧急升级

- **能回答：**可查已在会T2本用户请求且EmergencyCallChange=true时的BASIC到EMERGENCY类型动作、优先级引用、TFG13/TFG14及公告身份字段。
- **只到条件或接口：**仅本地类型控制的正向授权分支；基本控制并行，原发起用户与本次改变者分开。TFG13先启后更新时间，helper Z如何衔接仍未闭合。
- **尚未建立的结论：**不覆盖初始紧急建立、接收传播、降级、迫近危险或完整告警；不承诺完整X时长、配置默认、媒体许可或全组结果。

入口：[离网MCVideo组呼：已在会用户请求紧急升级](topics/mcvideo/offnetwork-group-emergency-type-upgrade.md)。

所列入口的来源：3GPP TS24.281 V19.3.0。具体条款及边界以主题为准。

### 离网MCVideo组呼：BASIC在会接收紧急公告

- **能回答：**可查T2且保存BASIC收到同组同call紧急公告时，同改变者与不同改变者两分支的时间守卫、类型/优先级更新及计时器调用。
- **只到条件或接口：**同改变者须公告时间严格更新；不同改变者step2b不继承step1或2a时间比较。TFG13只保留helper调用，不借本地升级配置或不同call合并。
- **尚未建立的结论：**不覆盖初建T0、T1/T3其他接收、转发确认、降级或告警；不证明完整配置时长、媒体许可、所有状态或全组传播。

入口：[离网组呼：BASIC参与者收到紧急类型公告](topics/mcvideo/offnetwork-group-emergency-announcement.md)。

所列入口的来源：3GPP TS24.281 V19.3.0。具体条款及边界以主题为准。

### 离网MCVideo组呼：紧急类型降级

- **能回答：**可查T1用户明确降级、T1接收END、T1的TFG13到期三类独立入口，及明确降级后T2的TFG11重发；区分自身、原始发起者及接收改变者字段来源。
- **只到条件或接口：**用户资格和配置只用于明确用户降级，不限制END接收或TFG13到期；小于上限只限制重启TFG11。保留END关联、安全依赖以及helper中的PRIORITY ENDED命名差异。
- **尚未建立的结论：**不证明完整接收鉴权、配置默认、重放策略、全组同步、媒体释放或用户紧急告警取消；T2仍是普通组呼类型，不等于整通呼叫结束。

入口：[离网MCVideo紧急组呼：谁触发降级，以及降级结束什么](topics/mcvideo/offnetwork-group-emergency-downgrade.md)。

所列入口的来源：3GPP TS24.281 V19.3.0。具体条款及边界以主题为准。

### 在网TC私呼：功能别名目标

- **能回答：**可查别名初始目标、客户端/O-PF权限字段、CF条件查询与目标选择、300业务目标及重试。
- **只到条件或接口：**普通在网按需TC单一别名，角色按各自事件判断；300 target与Contact分开，不把解析成功当终接接受。
- **尚未建立的结论：**查询互配缺口、激活生命周期、完整发现/安全/SIP及媒体许可未闭合；不继承直接ID私呼页排除别名的条件。

入口：[在网私呼拨功能别名：权限、目标选择与 300 重试](topics/mcvideo/private-call-functional-alias.md)。

固定来源及具体条款以主题为准。

### 独立 MCVideo 紧急告警取消

- **能回答：**可查本人或他人取消的许可与对象字段、PF/CF 实际调用入口、指定告警缓存，以及本人回执和接收者通知的不同状态动作。
- **只到条件或接口：**本系统在网预安排组、请求用户已授权且已归属、无 ongoing 组会话且不携 emergency-ind；这是本页范围，CF 的 alert-ind=false 分派本身不要求 ongoing 会话。各角色与授权结果分别判断。
- **尚未建立的结论：**不从 MCPTT 移植 ongoing 守卫或权限字段；保留取消授权、通知/回执生成错引和 client-id 构造匹配缺口，不补完整路由、组状态取消、re-INVITE 或全员同步。

入口：[独立紧急告警取消：本人、他人及不同成功证据](topics/mcvideo/standalone-emergency-alert-cancellation.md)。

### 离网远程发起 MCVideo 视频推送

- **能回答：**可查请求者 A、实际 caller B、接收者 C 的控制消息、TRYING、私呼调用、结果通知与实际通话端释放责任。
- **只到条件或接口：**固定本版离网单用户到单用户、已授权角色的事件接口；各端按实际收到消息或用户事件读取。调用私呼 helper 不抹去 P0/P1、用户指示、授权、模式及关联守卫。
- **尚未建立的结论：**不将 TRYING 当接通、NOTIFY 当首帧或完整失败通知，也不把 A 的请求权当远程释放权；随机 call identifier 关联、存储恢复、TRYING 编码和失败触发缺口保留，不借在网 push 或未核媒体/配置来源闭合。

入口：[离网远程推视频：三方请求、接通通知与释放边界](topics/mcvideo/offnetwork-remote-video-push.md)。

## MCPTT通话与话权

[查看本域全部主题](topics-calls.json)

### 在网MCPTT通话与普通话权

- **能回答：**可按私呼、组呼、chat及预建立入口查准入、应答、参加/移除、释放，并区分终端、服务端接口与仲裁者的话权状态。
- **只到条件或接口：**普通话权的请求、排队、授予和媒体计时按各自入口读取；入会不等于可发声。
- **尚未建立的结论：**不提供完整SIP/RFC或全部话权状态机；multi-talker有限服务端路径另列，完整准入、排队后继及端到端控制仍未闭合；dual floor、audio cut-in完整控制链未覆盖。

入口：[在网按需私呼：被叫客户端的拒绝、应答和取消](topics/calls/private-client-acceptance.md)；[组呼建立门槛：归属、required应答与最少人数](topics/calls/group-acknowledged-start.md)；[预建立会话承载普通组呼：REFER 寻址、响应与独立通知](topics/calls/preestablished-group-association.md)；[按需 chat 组呼入口：新建与加入都从组 ID 的 initial INVITE 开始](topics/calls/chat-ondemand-entry.md)；[话权状态归谁：客户端、服务器接口与呼叫仲裁分开读取](topics/calls/floor-state-ownership.md)；[入会与请求话权：SIP 成功、接收媒体和发送许可分别判断](topics/calls/floor-participant-entry-request.md)；[服务器授予后的媒体计时：T20 重传、T1 静默与 T2 超时撤销](topics/calls/floor-server-media-timers.md)。

所列入口的来源：3GPP TS24.379 V19.4.0；3GPP TS24.380 V19.1.0。具体Stage、条款及跨源差异以各主题为准。

### 普通预安排组呼的会话内更新

- **能回答：**发起侧收到客户端 re-INVITE 后何时可回 500、何时必须回 488；按需与预建立模式各以哪份 SDP 构造出站 offer，下游 2xx 或 403 如何回复客户端。
- **只到条件或接口：**NOTE 2 的两段媒体预期只适用于已关联组会话的预建立会话。两种响应都引用媒体面交互，本条不报告交互结果。
- **尚未建立的结论：**不据此判断初建、重新加入、紧急组呼状态、话权或语音已通。

入口：[预安排组呼更新：发起侧收到 re-INVITE 后，以哪份 SDP 为准？](topics/calls/prearranged-group-session-update.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 预安排组呼拆分与非控制侧保留

- **能回答：**非控制功能收到控制功能的 BYE 或最终 SIP 拒绝后，何时请求媒体面切到控制模式、何时回 200、何时向哪些参与者发 NOTIFY。
- **只到条件或接口：**保留与否引用组呼释放策略。切换及其完成顺序在本条界定；媒体内部过程不在本页。NOTIFY 对组成组的例外不是实际状态证据。
- **尚未建立的结论：**不证明整组释放、实际媒体恢复、成员归属变化或通知送达，不代替控制功能的 TNG3 和释放条目。

入口：[预安排组呼拆分：非控制侧何时保留呼叫？](topics/calls/prearranged-group-split.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 预安排组会话未在进行时的临时组会话发起

- **能回答：**可区分参与功能来话、发往控制功能的 INVITE 和逐成员邀请；控制侧回 2xx 与其他最终响应，非控制功能采用不同角色。
- **只到条件或接口：**邀约只限由该非控制功能托管的本组成员；第 8 项的连接关系及响应/请求标签保留原版措辞。
- **尚未建立的结论：**不是完整线上报文、超时回退或媒体内部过程；控制侧 2xx 不证明成员接听。

入口：[临时组会话发起：控制侧回 2xx 或其他最终响应后怎么走？](topics/calls/temporary-group-session-initiation.md)。

固定来源及具体条款以主题为准。

### 已有预安排组呼接收控制侧邀请

- **能回答：**区分媒体与特征检查、紧急组态的 Warning 166、缺互助关系的 Warning 128；区分生成与发出 200，以及 ACK 后的发言者 INFO、媒体切换和上游 conference 订阅。
- **只到条件或接口：**限已有预安排组呼接到控制功能的专用 INVITE。缓存 INVITE 的 Contact 条件保留本版歧义；媒体面仅到本条所述指示、状态反馈和时序。
- **尚未建立的结论：**不是客户端重入或原会话尚未进行时的临时组会话发起。收到 200 或 ACK 不证明语音已通。

入口：[已有预安排组呼：收到控制侧 INVITE，何时拒绝，何时切换媒体模式？](topics/calls/ongoing-group-controller-invite.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 控制侧发往伙伴组的 INVITE 与 403 改邀

- **能回答：**可查请求行、PAI 和 XML 正文分别指向谁；收到 403 后如何判断是否改邀、人数上限检查什么。
- **只到条件或接口：**控制功能发往伙伴组非控制功能的专用 INVITE；403 须对应同一请求。须同时核本地策略、Warning 128、名单首部和名单正文。
- **尚未建立的结论：**不从非控制侧的某条回包规则推出控制侧已经满足改邀条件；不推断网关发现、名单处理算法或互通结果。

入口：[预安排组呼：控制功能如何寻址，收到 403 后何时改邀成员？](topics/calls/prearranged-group-controller-invite-fallback.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 非控制功能发话权 INFO 的字段和位置条件

- **能回答：**区分两个 ACK 入口、两个组标识、发言者字段与位置报告；确认无新位置何时仍须发话权 INFO。
- **只到条件或接口：**两个 ACK 入口都查当前发言者缓存。位置另查已有、尚未向 CF 发送或位置有变、主叫配置允许；三项都成立才触发本步骤的附带要求。
- **尚未建立的结论：**不从 XML 的组 ID 推断 SIP 请求行会话 ID，不把每位发言者绑定到 Report，不推断 CF 已实收、保存或授予话权。

入口：[非控制功能发话权 INFO：组标识、发言者和位置分别怎么填？](topics/calls/noncontrolling-floor-info-body.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 控制侧收到伙伴 INVITE 的 200 或话权 INFO

- **能回答：**何时与媒体面交互、向非控制功能订阅或等待话权 INFO；如何用请求行会话 ID 与正文的受邀组 ID 核对同一会话，以及对哪笔请求回 200。
- **只到条件或接口：**INVITE 的 200 须对应伙伴目标组的专用 INVITE；实收 INFO 须携带话权请求，且临时组会话正在进行、正文标识的组受邀加入该会话。
- **尚未建立的结论：**不推断未匹配 INFO 的处理、等待超时、此前必经某份 200 或 ACK、实际授予话权或媒体已通。

入口：[控制侧收到伙伴组的 200 或话权 INFO，各自怎么处理？](topics/calls/partner-group-invite-ok-and-floor-info.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 预安排组呼尚未进行时的互助拒绝

- **能回答：**可查控制侧专用 INVITE 的第 4、5 步：缺互助、可信互助且支持所引程序时取成员成功或失败，以及是否还走第 6 步。
- **只到条件或接口：**限非控制功能的该条来话路径；用 P-Asserted-Identity 找主系统，用正文 mcptt-request-uri 找组。P-Refused-URI-List 取该组的归属成员，不是逐成员的拒绝记录。
- **尚未建立的结论：**不覆盖后续 183/200、成员邀约、外部 Stage 2 程序、传输或送达；回 403 不能单凭状态码判断互助关系。

入口：[预安排组呼尚未进行：控制侧 INVITE 的 403 何时带归属名单？](topics/calls/prearranged-group-trusted-refusal.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 新发起预安排组呼：非控制功能的上行应答

- **能回答：**可查成员邀约前是否回 183、收到两类首个 18x 或首个终端 200 后怎样回应，以及全体受邀终端拒绝时如何选码。
- **只到条件或接口：**仅限控制侧专用 INVITE 且收件侧预安排组呼未在进行。必需终端的 200 或带指定 Warning 196 的 3xx 至 6xx 是上行 200 的等待条件；NOTE 4 另划出未获全体必需终端肯定应答的边界。
- **尚未建立的结论：**不推出整组准入、实际收听、通用超时或条件相交时的优先级；不展开所引规范的媒体处理或拒绝码算法。

入口：[预安排组呼尚未进行：非控制功能何时向控制功能回 183 或 200？](topics/calls/prearranged-group-upstream-response.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 预安排组呼的成员邀请：逐终端处理响应

- **能回答：**可查每份 183 的缓存与 PRACK、每份 200 的 ACK、缓存、会话定时器和通知，以及某终端拒绝后清哪一方的临时响应。
- **只到条件或接口：**非控制功能已向该成员发 INVITE。100rel 限定 PRACK，订阅关系限定 NOTIFY 收件人；最终拒绝的缓存另有上游入口条件。
- **尚未建立的结论：**不从某成员的响应直接推出上游响应、组呼已建立或特定定时器时长。

入口：[预安排组呼：非控制功能收到成员的 183、200 或拒绝后做什么？](topics/calls/prearranged-group-member-responses.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 优先话权：撤销而非完整交接

- **能回答：**可查同时协商queueing与mc_priority、有效pre-emptive且策略选revoke的有限分支，队首、T3/T8、旧RTP及G-bit=0终端停止请求。
- **只到条件或接口：**撤销通知、接口转态与终端实际停止分开；队首不等于Granted，媒体组件停止请求不等于已完成。
- **尚未建立的结论：**已协商queueing范围下的下一位Granted与单话权超时交接未闭合；不覆盖override without revoke、dual floor或multi-talker的完整流程。

入口：[优先请求：何时触发撤销，为什么队首仍不等于获权](topics/calls/floor-preemption-decision.md)；[撤销传递：服务端宽限、终端停止请求与交接证据](topics/calls/floor-revoke-observation.md)。

所列入口的来源：3GPP TS24.380 V19.1.0。具体Stage、条款及跨源差异以各主题为准。

### Multi-talker：有限服务端准入、授予与逐人退出

- **能回答：**可查未满额且在允许名单时的接口转交、并发Granted列表/SSRC、已获准RTP处理，以及逐人Release、T1断流和满额优先撤销。
- **只到条件或接口：**固定TS24.380 V19.1.0 Stage3，在网已配置multi-talker的普通组；仲裁者实际收到请求、容量及有效优先级分别判断。满额撤销选择最低优先级许可者并将新请求排队，不是立即Granted；其他talker独立退出。
- **尚未建立的结论：**全部准入、同优先级择人、排队后继、配置互通及完整端到端控制仍未闭合。pending中的其他人Release与T1出口差异保留；不推全组停发、混音/解码或接收端已听到，也不覆盖dual floor或audio cut-in。

入口：[多talker：容量、授予列表与媒体分发](topics/calls/multi-talker-admission-and-media.md)；[多talker：逐人退出与满额撤销](topics/calls/multi-talker-release-and-revoke.md)。

所列入口的来源：3GPP TS24.380 V19.1.0。具体Stage、条款及跨源差异以各主题为准。

### 双话权：保留原发言者的第二路

- **能回答：**可查策略选择同时发言后的 D 仲裁、G-bit 授予、第二路媒体接收集合，以及 T11、T12 和 Release 三种退出。 原主路先退出时另可查 G 的条件接续与 D Terminate；另可区分 D 内部 call release 两阶段动作，不代表完整信令层释放。 同一已获准overriding者再次请求已经到达D时，可查有限Granted回应及接口转交边界。
- **只到条件或接口：**限普通在网组呼所列抢占条件；区分基本 G 与双话权 D，按事件保留计时器条件、通知顺序及接收集合。服务器请求不证明终端已收到或停止。 原主路退出接续保留 D 是否在用、计时器及待处理内容的条件，不将 Terminate 当作新的 Granted。
- **尚未建立的结论：**不覆盖完整终端 G-bit/Ack 路由、接口G/D选择、重发Granted完整回程、其他请求者处置、配置 N7、安全或混音；原文未列的 G-bit 不补默认值。身份与 SSRC 指向差异、接口事件归属及 D 释放后继续发言的解释边界仍未闭合，不推导剩余时长转移或显式资源重绑定。

入口：[双话权：保留原发言者的第二路许可与媒体](topics/calls/dual-floor-entry-and-media.md)；[双话权：第二路停止与原主路退出后的接续](topics/calls/dual-floor-stop-evidence.md)。

所列入口的来源：3GPP TS24.380 V19.1.0。具体Stage、条款及跨源差异以各主题为准。

### 普通离网MCPTT组呼

- **能回答：**可查每组状态机的PROBE、超时发起/加入已有呼叫、用户应答与Confirm mode、周期公告、本端退出和忽略窗口。 话权另可查终接者初始化、silence 请求、T201/C201 竞争与本地许可，以及无排队释放、取消和呼叫停止。 普通BASIC到BASIC合并另可查身份与时间排序守卫、所选SDP与本地话权调用、TFG6/TFG2及独立类型信息存储。
- **只到条件或接口：**呼叫控制按 TS 24.379 V19.4.0，有限 O 话权路径按 TS 24.380 V19.1.0，各自条件不可省略；话权要求离网呼叫已成功建立。本地状态或已发送消息不是全员一致的证明。 合并的S3与T2各自检查完整守卫；话权重启仅到24.379引用接口，不证明旧许可延续或取得新许可。
- **尚未建立的结论：**不覆盖离网私呼、广播、类型变化、普通BASIC有限合并以外的合并、完整 ProSe、安全或话权排队实现；发起者隐式与显式请求入口差异保留，本端退出不等于全组结束。不能与离网 MCVideo 自动私呼合成一个状态机。 跨状态机调度、时钟异常、配置细节及合并后全网收敛未闭合。

入口：[离网MCPTT组呼：先探测，已有则加入、超时则发起](topics/calls/offnetwork-group-probe-and-start.md)；[离网MCPTT组呼：用户接受、确认消息与周期公告](topics/calls/offnetwork-group-acceptance-and-announcement.md)；[离网MCPTT组呼：本端退出、忽略窗口与最大时长](topics/calls/offnetwork-group-local-leave.md)；[离网话权入口：组呼参与者与临时仲裁者](topics/calls/offnetwork-floor-entry.md)；[离网请求竞争：重试、计数复位与本地取得话权](topics/calls/offnetwork-floor-request-contention.md)；[离网停止边界：空队列释放、静默与呼叫退出](topics/calls/offnetwork-floor-release-boundary.md)。 另查[离网MCPTT普通组呼合并：选择另一呼叫与本地切换](topics/calls/offnetwork-group-basic-merge.md)。

所列入口的来源：3GPP TS24.379 V19.4.0；3GPP TS 24.380 V19.1.0。具体Stage、条款及跨源差异以各主题为准。

### 离网 MCPTT 组呼的 MONP 消息字段

- **能回答：**查 PROBE、ANNOUNCEMENT、ACCEPT 的必带与可选字段，以及两种组呼模式结束消息各六个必带字段。可区分原发起用户、最后更改呼叫类型的用户和发件 UE。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §15.1.2.1、§15.1.3.1、§15.1.4.1、§15.1.14.1 和 §15.1.15.1 的消息定义和字段表。
- **尚未建立的结论：**不覆盖发送守卫、接收处理、编码或报文构造。不把字段可选当成消息发送规则，不从模式结束推断整通呼叫释放、告警撤销、话权或媒体结果。

入口：[离网 MCPTT 组呼：探测、公告、接受与模式结束的 MONP 字段](topics/calls/offnetwork-group-monp-message-contents.md)。

### 离网 MCPTT 组呼：显式紧急降级

- **能回答：**区分发起资格、重发计数判断与接收端 T1→T2；紧急模式结束后普通组呼仍在进行。
- **只到条件或接口：**只按 TS 24.379 V19.4.0 §10.2.3.4.8.1–.3 所列角色与本端状态判断。
- **尚未建立的结论：**仅说明本端呼叫类型控制。紧急模式结束不等于整通组呼释放、告警撤销或全体 UE 已完成降级。不推断接收校验、其他状态、编码或重发配置值；不覆盖迫近危险模式、隐式降级、在网或 MCVideo。

入口：[离网 MCPTT 组呼：显式结束紧急模式后，本端怎样回到普通组呼？](topics/calls/offnetwork-group-emergency-explicit-downgrade.md)。

### 离网 MCPTT 组呼：显式迫近危险降级

- **能回答：**区分发起资格、重发计数判断和接收端的 T3→T2；结束的是迫近危险模式。
- **只到条件或接口：**按 TS 24.379 V19.4.0 §10.2.3.4.8.4–.6 的角色、本端状态及事件判断。
- **尚未建立的结论：**这是本端呼叫类型控制，不证明整通组呼结束、告警撤销或其他 UE 已降级。本文不规定编码、接收校验或重发间隔与上限的具体值，不覆盖紧急模式、在网或 MCVideo。

入口：[离网 MCPTT 组呼：显式结束迫近危险模式后，本端怎样回到普通组呼？](topics/calls/offnetwork-group-imminent-peril-explicit-downgrade.md)。

### 离网 MCPTT 组呼：隐式优先级结束

- **能回答：**判断 T1/T3 各看哪个计时器、两条如何进入本端 T2、最后类型变更人按谁记录。
- **只到条件或接口：**按 TS 24.379 V19.4.0 §10.2.3.4.8.8/.9（印刷页 406）分别核对本端状态和哪个计时器到期。
- **尚未建立的结论：**两条都未列发送 END、等待 ACK 或释放整通组呼。只判断本端类型控制，不证明其他 UE 已降级、组告警已撤销或媒体状态。不推断计时器数值、编码或其他状态。

入口：[离网 MCPTT 组呼：哪个计时器到期会隐式结束特殊模式？](topics/calls/offnetwork-group-implicit-downgrade.md)。

### 离网 MCPTT 组呼：类型控制释放与无处理规则的事件

- **能回答：**确认进入或留在 T0 的条文动作，按当前状态和事件区分丢弃消息、忽略用户指示及忽略到期。
- **只到条件或接口：**TS 24.379 V19.4.0 §10.2.3.4.10 的触发句有歧义，不能据此判定 T1/T2/T3 单独触发或释放指示不受状态限制；.11 明确是 T0 加用户释放或拒绝指示；.12 按当前状态与具体事件判断是否未定义处理。
- **尚未建立的结论：**仅描述本地类型控制，不证明基本呼叫控制、媒体或其他 UE 完成释放；不把未知类型、字段不匹配、格式错误或重复本身当作 .12 的通用守卫。

入口：[离网 MCPTT 组呼：类型控制怎样清理，未规定的事件怎样处理？](topics/calls/offnetwork-group-type-release-and-unhandled-events.md)。

### 离网 MCPTT 组呼：S6 与 S7 再起呼

- **能回答：**判断离开或拒绝后，同组起呼是复用保存的会话信息进入 S3，还是重新探测进入 S2。
- **只到条件或接口：**TS 24.379 V19.4.0 §10.2.2.4.5.3/.6：收到本地用户起呼指示且同组 ID 匹配，再按 S6 或 S7 分流。
- **尚未建立的结论：**组 ID 匹配不等于另查呼叫 ID。两支不推类型状态机 T 转移、已获得话权、远端状态或端到端媒体。S7 进入 S2，不是进入 S3。

入口：[离网 MCPTT 组呼：退出或拒绝后，再对同组起呼会怎样？](topics/calls/offnetwork-group-restart-after-release.md)。

### 离网 MCPTT 组呼：基本呼叫控制的无处理规则事件

- **能回答：**按本端基本呼叫控制 S 的当前状态与具体事件，区分丢弃 MONP 消息、忽略用户指示、忽略计时器到期。
- **只到条件或接口：**TS 24.379 V19.4.0 §10.2.2.4.7.1–.3：当前基本呼叫控制状态中未为收到的特定消息、指示或计时器到期规定处理。
- **尚未建立的结论：**不把未知类型、字段不匹配、格式错误或重复消息单独当作无处理规则的条件；忽略一次到期不等于停止或重设计时器。不据本条推断类型控制 T、呼叫释放、媒体或远端结果。

入口：[离网 MCPTT 组呼：基本呼叫控制怎样处理未规定的事件？](topics/calls/offnetwork-group-basic-unhandled-events.md)。

### 离网 MCPTT 组呼：呼叫类型 T 的记录与状态

- **能回答：**区分基本控制 S 与类型控制 T，定位四项保存信息、发消息时的下层指示和 T0–T3 的含义。
- **只到条件或接口：**TS 24.379 V19.4.0 §10.2.3.1/.2/.3.1–.4，仅针对本端离网组呼类型控制 T；优先级指示在发送消息时。
- **尚未建立的结论：**这里只定位 T 的状态含义、保存项和给下层的优先级指示；不据此补写触发、计时、TS 24.483 具体值、下层执行或远端状态。并行不等于互不联动。

入口：[离网 MCPTT 组呼：呼叫类型状态机 T 记录什么？](topics/calls/offnetwork-group-call-type-control.md)。

### 离网 MCPTT 组呼：隐式降级时长计算

- **能回答：**查 TFG13、TFG14 怎样用各自的组配置时长减去自最后类型变更以来已过的时间。
- **只到条件或接口：**TS 24.379 V19.4.0 §§10.2.3.4.1.1–.2：区分两个配置叶节点和各自允许的最后类型变更时间来源。
- **尚未建立的结论：**不从这两条补出字段缺失、负剩余时间、时钟偏差或回拨的处理；此处规则只计算时长，计时器何时启动及到期怎样改状态另查。

入口：[离网 MCPTT 组呼：隐式降级计时器从哪个时间点算？](topics/calls/offnetwork-group-implicit-downgrade-timer-calculation.md)。

### 离网 MCPTT 组呼：T0 发起探测时的类型选取

- **能回答：**按保存的紧急状态、用户发起的类型、用户档案与组配置，判断 T0 怎样保存类型与对应优先级。
- **只到条件或接口：**TS 24.379 V19.4.0 §10.2.3.4.2：本端 T0 收到发起组呼探测的用户指示；按每条明确条件判断。
- **尚未建立的结论：**只写本端 T 的记录。未满足某条特殊呼叫前提不等于自动选普通呼叫；未规定配置缺失后的默认、优先级数值、探测是否已发送、基本控制 S 转移或呼叫已建立。

入口：[离网 MCPTT 组呼：用户发起探测时，T0 怎样选呼叫类型？](topics/calls/offnetwork-group-type-selection-on-user-probe.md)。

### 离网组呼类型控制：探测回复

- **能回答：**按公告类型与已保存类型判断 T0 进入 T1、T2 或 T3 的条件，以及变更记录和计时器的来源。
- **只到条件或接口：**仅 TS 24.379 V19.4.0 §10.2.3.4.3：本端 T0，收到作为探测回复的组呼公告。
- **尚未建立的结论：**本条不规定未命中三项条件如何处理，不判定 S 状态、整组呼叫是否建立或媒体是否已接通。公告需要或不需要用户确认时另查 §10.2.3.4.4/.5。

入口：[离网 MCPTT 组呼：探测收到公告后，T0 怎样切换？](topics/calls/offnetwork-group-probe-response-type-control.md)。

### 离网组呼类型控制：需要用户确认时收到公告

- **能回答：**查收到公告后怎样保存类型和优先级、怎样记录变更，以及为什么仍留在 T0。
- **只到条件或接口：**TS 24.379 V19.4.0 §10.2.3.4.4：本端空闲、T0，已收到组呼公告且需要 MCPTT 用户确认。
- **尚未建立的结论：**本条不要求启动降级计时器，也不说明用户已确认或接受、基本呼叫控制 S 的状态、组呼已建立或媒体已接通。不从本条推断未知 Call type IE 的处理。

入口：[离网 MCPTT 组呼：收到需要用户确认的公告，仍留在 T0](topics/calls/offnetwork-group-announcement-awaiting-user-confirmation.md)。

### 离网组呼类型控制：无需用户确认时收到公告

- **能回答：**查公告中的哪些字段先被记录，以及各类型对应的优先级、是否规定启动计时器和目标 T 状态。
- **只到条件或接口：**TS 24.379 V19.4.0 §10.2.3.4.5：本端空闲、T0，已收组呼公告且无需 MCPTT 用户确认。
- **尚未建立的结论：**本条不规定未知或缺失 Call type IE 的处理，不证明基本呼叫控制 S 的状态、整组呼叫已建立、媒体已接通或用户已接受。

入口：[离网 MCPTT 组呼：收到无需用户确认的公告，T0 怎样切换？](topics/calls/offnetwork-group-announcement-without-user-confirmation.md)。

### 离网组呼类型控制：本端接受或发送后切换

- **能回答：**区分本端两种触发条件，并按保存的类型判断启动哪个计时器和进入哪个 T 状态。
- **只到条件或接口：**仅 TS 24.379 V19.4.0 §10.2.3.4.6：T0，用户已接受需要确认的呼叫，或者客户端在基本呼叫控制的 TFG1 到期时已发公告。
- **尚未建立的结论：**仅看提示、收到公告或 TFG1 到期不足以命中本条。本条不规定重设保存的类型、优先级或变更记录，也不证明基本呼叫控制 S 的状态、其他端已建立呼叫或媒体已接通。

入口：[离网 MCPTT 组呼：用户接受或本端发出公告后，T0 怎样切换？](topics/calls/offnetwork-group-call-started-type-control.md)。

### 离网组呼类型控制：始发用户要求升级

- **能回答：**区分适用状态、对应授权叶、写入本端变更记录，以及计时器和 T 状态的变化。
- **只到条件或接口：**TS 24.379 V19.4.0 §10.2.3.4.7.1 步骤 1、2。T2 可接收两类升级指示，T3 只列请求升为紧急；各分支各查对应用户档叶。
- **尚未建立的结论：**本页不判断未命中两条分支时的处理、公告构造或发送、对端是否接收或切换。公告另列为后续步骤，不能把两条本地分支的配置条件套给它。

入口：[离网 MCPTT 组呼升级：本端在什么条件下切换类型？](topics/calls/offnetwork-group-originating-user-local-upgrade.md)。

### 离网组呼类型控制：同一变更者的新公告

- **能回答：**查同一变更者、更晚时间时，何时只记新时间，何时改本端类型、计时器和 T 状态。
- **只到条件或接口：**TS 24.379 V19.4.0 §10.2.3.4.7.2 第 1 步，T1/T2/T3 且匹配进行中组、保存呼叫标识、同一变更者，公告时间更晚。
- **尚未建立的结论：**本页不规定变更者不同、时间未更新或组／呼叫标识不匹配时如何处理，不从本地更新判断对端、完整呼叫建立、媒体或报文生成。

入口：[离网 MCPTT 进行中组呼：同一变更者的新公告怎样更新类型？](topics/calls/offnetwork-group-same-changer-newer-announcement.md)。

### 离网组呼类型控制：公告记录的最近变更者不同

- **能回答：**分别查变更记录更新、类型切换、计时器和 T 状态，区分只有同类型分支才明写的时间条件。
- **只到条件或接口：**TS 24.379 V19.4.0 §10.2.3.4.7.2 第 2 步：T1/T2/T3、组和呼叫 ID 匹配、最近变更者不同。
- **尚未建立的结论：**本页不推导未命中条件时的处理，不给出报文构造、对端状态、媒体或是否成功建立整组呼叫的结论。

入口：[离网 MCPTT 组呼：公告记录的最近变更者与本端不同时，怎样更新？](topics/calls/offnetwork-group-different-changer-announcement.md)。

### 普通离网话权：条件排队与移交观察

- **能回答：**可按逐角色状态查非抢占判定、排队能力与开关、排位匹配、队首授予、用户接受、匹配RTP观察，以及所列重试与取消事件。
- **只到条件或接口：**呼叫已成功建立；普通请求仍须另判非抢占。排位更新、current/candidate调整、Granted、用户接受和旧仲裁者收到RTP各按自身事件，不能合为一次成功。
- **尚未建立的结论：**Queue Position的User ID/Queued User ID冲突、T233表与实际启动入口差异保留；O:queued查询与所列等待出口另见独立主题，仍未闭合队列导入/排序、T204全状态、配置、安全或全员唯一持权。

入口：[离网话权排队与移交：收到授予、用户接受和首包观察](topics/calls/offnetwork-floor-queue-and-handoff.md)。

所列入口的来源：3GPP TS24.380 V19.1.0。具体Stage、条款及跨源差异以各主题为准。

### 离网排队后：查询与条件出口

- **能回答：**可查O:queued排位查询、回复匹配、T204/C204有限重试及到限出口，并区分Deny、他人授予、媒体更新与T203超时重申请。
- **只到条件或接口：**普通离网呼叫已建立，逐角色状态/事件/身份条件分别适用；字段254/255的语义不能自动变成本地退出动作，计数含初发。
- **尚未建立的结论：**current/candidate字段差异及出口未列的清理保持；不覆盖完整状态机、T204全状态、排序/导入、在网Ack或调度员取消移植，不证明远端已移除排队者。

入口：[离网排位查询与等待失效：重试后是否还在排队](topics/calls/offnetwork-floor-queue-query-and-exit.md)。

所列入口的来源：3GPP TS24.380 V19.1.0。具体Stage、条款及边界以主题为准。

### 离网 MCPTT 私呼的共用 MONP 和 SDP

- **能回答：**查 MONP 发送地址、UDP 目的端口与 TTL，接收项缺口、IPv6 条件，以及 SDP 的会话层、语音、话权、RTCP 和条件性 offer 密钥属性。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §11.2.1.1.1–.2；RFC 和 TS 24.380 只作本条引用的接口。
- **尚未建立的结论：**未定 MONP 接收端口、用户地址发现、媒体实际可建、密钥验证和话权许可；不复写自动、手动或释放状态机。

入口：[离网 MCPTT 私呼：MONP 发往哪里，SDP 要写什么？](topics/calls/offnetwork-private-monp-and-sdp.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 私呼的 MONP 消息字段

- **能回答：**查建呼、响铃、确认、释放与取消紧急模式的 MONP 消息字段，区分 ACCEPT ACK、RELEASE ACK 和 EMERGENCY CANCEL ACK 各自的含义。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §15.1.5.1 至 §15.1.13.1 的九张消息表和各自定义。
- **尚未建立的结论：**不决定发送时机、字段取值、状态结果或资源清理；不覆盖其他消息、字节布局、SDP 内部或密钥材料。

入口：[离网 MCPTT 私呼：建呼、响铃、释放与取消紧急模式的消息字段](topics/calls/offnetwork-private-monp-message-contents.md)。

### 离网 MCPTT 私呼的九个计时器取值

- **能回答：**查 TFP1–TFP9 的单位、默认值、表列上限、UE 初始或业务配置叶节点，以及各行列出的事件。
- **只到条件或接口：**限 TS 24.379 V19.4.0 表 B.3.2-1；在 P2 区分自动与手动建呼，Q2 的隐式降级另查呼叫类型控制流程。
- **尚未建立的结论：**不从空白、短横线或计数上限推定运行参数；未验证部署值、节点缺失处理或完整紧急私呼流程。

入口：[离网 MCPTT 私呼：TFP1 至 TFP9 取什么值，从哪一份配置读？](topics/calls/offnetwork-private-timer-values.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网紧急私呼中 TFP8 到期后的隐式降级

- **能回答：**Q2 中 TFP8 到期时，本机按已保存的 answer SDP 建立媒体会话，设置普通私呼每包优先级，改写保存的呼叫类型并进入 Q1。
- **只到条件或接口：**限离网 MCPTT 私呼的本地呼叫类型控制。用户主动取消及其匹配确认只用于区分触发事件。
- **尚未建立的结论：**不从 Q1 推定用户发过取消消息、两端同步、媒体已送达或呼叫已释放；本条不列优先级数值。

入口：[离网紧急私呼：TFP8 到期后，客户端怎样转为普通私呼？](topics/calls/offnetwork-private-implicit-downgrade.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网紧急私呼主动取消紧急状态

- **能回答：**查谁能发起取消、何时先进入 Q1，TFP6 如何重传或到限，匹配 ACK 的媒体动作，以及另一端 Q1/Q2 怎样回取消 ACK。
- **只到条件或接口：**仅本机离网紧急私呼的显式取消相关 Q 入口。发起守卫、重传比较、ACK 匹配、接收端字段和 Q2 专属动作各按自己的事件。
- **尚未建立的结论：**Q1 不证明收到 ACK；Q0 不证明 P、媒体或远端的状态。隐式 TFP8 到期和释放整通呼叫另查。

入口：[离网 MCPTT 紧急私呼：主动取消紧急状态后，两端各怎么处理？](topics/calls/offnetwork-private-explicit-downgrade.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 私呼的类型控制：Q2 释放和 Q1 建呼确认

- **能回答：**Q2 收到用户释放指示或 RELEASE 时的停表、所存值清理与 Q0；Q1 收到对应同标识的建呼 ACCEPT 时的 ACK 字段、发送及留在 Q1。
- **只到条件或接口：**限离网本地 MCPTT 客户端的类型控制；Q2 停 TFP1 以其在运行为条件，TFP8 不带此限定；Q1 的 .7A 按匹配 ACCEPT 处理。
- **尚未建立的结论：**不能拿 Q 代替基本控制 P，也不能从状态或已发 ACK 推断媒体终止、对端完成、跨状态机顺序或其他不匹配事件的处理。

入口：[离网 MCPTT 私呼：Q2 怎样处理呼叫释放，Q1 何时回 ACCEPT ACK？](topics/calls/offnetwork-private-type-release-and-accept-ack.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 私呼：从本机发出紧急升级请求和重传

- **能回答：**查 Q1 怎样核授权、生成并保存紧急 offer、重设主被叫 ID、决定 User location IE 及启动计时；查 Q2 在 TFP1 到期时如何用未达上限的 CFP1 重传。
- **只到条件或接口：**限本机的呼叫类型控制。首发要求 Q1、本机用户指示和授权为 true；重传要求 Q2、TFP1 到期且加一前 CFP1 小于上限。
- **尚未建立的结论：**发出升级请求和进入本机 Q2 不证明对端接受或媒体建立；不把普通私呼 P2、Q2 到限和接收端分支拼成一套规则。

入口：[离网 MCPTT 私呼：本机怎样发起紧急升级，何时重发？](topics/calls/offnetwork-private-outgoing-emergency-upgrade.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 紧急私呼 Q2 的建呼接受

- **能回答：**查匹配 ACCEPT 应答如何保存、ACK 三项字段与每次回送、TFP1/TFP8 的不同条件、媒体建立条件，以及为何仍在 Q2。
- **只到条件或接口：**限本机 Q2 且对同标识建呼请求的 ACCEPT 已收到。媒体按所收的应答 SDP 正文判定，不按重复次数或 I_MESSAGE 验签分支判断。
- **尚未建立的结论：**不推其他呼叫标识的处置、正文比较算法、P 状态、对端收到 ACK、包送达或安全/话权已建。Q1 和 TFP8 到期另查。

入口：[离网 MCPTT 紧急私呼：Q2 收到匹配的 ACCEPT 后怎样处理？](topics/calls/offnetwork-private-q2-matching-accept.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 私呼：基本控制 P4 的最大通话时长出口

- **能回答：**查本机 P4 中 TFP5 到期后的四项动作：结束本机媒体、启动 TFP7、释放类型控制状态机、进入 P1。
- **只到条件或接口：**只在本机基本控制 P4 且 TFP5 自己到期时适用。停止 TFP5、收到 RELEASE 或 Q2 中 TFP8 到期属于其他分支。
- **尚未建立的结论：**本分支没有释放报文发送或 ACK 等待；不能据此判断对端媒体、设备实际配置时长或指定目标 Q 状态。

入口：[离网 MCPTT 私呼：最大通话时长到期，P4 怎样终止媒体？](topics/calls/offnetwork-private-p4-max-duration.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网紧急私呼：P4 中建呼与取消紧急状态未获响应

- **能回答：**按 TFP1/CFP1 或 TFP6/CFP6 区分两种重传到限，查基本控制从 P4 退出时启动和停止的计时器、释放对象及目标状态。
- **只到条件或接口：**限本机 P4，相应计时器到期，且相应计数器等于其上限。
- **尚未建立的结论：**进入 P1 不证明媒体已终止、呼叫标识已清除或对端已退出；P 的动作与并行的 Q 分支分开。

入口：[离网 MCPTT 私呼：紧急建呼请求或取消紧急状态未获响应，P4 何时退出？](topics/calls/offnetwork-private-p4-emergency-no-response.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 紧急私呼的升级拒绝与到限

- **能回答：**查 Q2 收到匹配拒绝和重传到限的不同出口，以及 Q1/Q2 接收端遇到媒体不可建时填三项标识、选 Reason 并回拒绝。
- **只到条件或接口：**限本机呼叫类型控制；本端接收的 REJECT、TFP1 到期及对端接收升级请求分别按自己的守卫读。
- **尚未建立的结论：**不从发送 REJECT 推出送达，也不从 Q0 推出 P 或媒体状态。附录计数概要不替代到期守卫；接收侧媒体可建时另查回 ACCEPT 的分支。

入口：[离网 MCPTT 紧急私呼升级失败：收到拒绝和重传到限有什么不同？](topics/calls/offnetwork-private-emergency-upgrade-failure.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网私呼中收到紧急升级请求：接收端回 ACCEPT

- **能回答：**查媒体可建时接收端怎样保存 SDP 和主被叫 ID、填 ACCEPT 四个字段，原在 Q1 或 Q2 时分别怎样处理优先级、计时器和呼叫类型。
- **只到条件或接口：**只限收到同一呼叫标识、类型为紧急私呼的 SETUP REQUEST，且该请求 SDP 声明的媒体会话可以建立。
- **尚未建立的结论：**可建不等于已建；本机回 ACCEPT 不证明对端收到、回 ACK 或开始传媒体。

入口：[离网 MCPTT 私呼：通话中收到紧急升级请求，怎样回 ACCEPT？](topics/calls/offnetwork-private-incoming-emergency-upgrade.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 私呼基本控制的未规定事件

- **能回答：**本机 P 状态对具体事件没有规定处理时：丢弃收到的 MONP 消息，忽略来自 MCPTT 用户的指示，或忽略该计时器的这次到期。
- **只到条件或接口：**看的是当前 P 对这条事件有无规定；例如收到 RINGING 留在 P2 已是明确处理。并行的 Q 按自身规则判断。
- **尚未建立的结论：**一个分支的标识不匹配、消息重复或格式异常均不足以认定这条消息该丢；P 的处置也不等于整个客户端状态或计时器发生某项变化。

入口：[离网 MCPTT 私呼：基本控制 P 何时丢弃消息、忽略用户指示或计时器到期？](topics/calls/offnetwork-private-basic-unhandled-events.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 私呼类型控制的未规定事件

- **能回答：**当前 Q 对实际 MONP 消息、MCPTT 用户指示或计时器到期没有规定处理时，分别丢弃消息、忽略指示、忽略这次到期。
- **只到条件或接口：**限离网本地 MCPTT 私呼的呼叫类型控制。已有事件处理分支优先核对；P 基本控制和广播组呼按各自条款判断。
- **尚未建立的结论：**不因错标识、重复、格式异常或缺条目认定规范没有处理；不从忽略一次事件推出回复、状态迁移、计时器操作或整台客户端状态不变。

入口：[离网 MCPTT 私呼：当前 Q 状态没有这条事件的处理规则，怎么办？](topics/calls/offnetwork-private-type-unhandled-events.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 私呼：新呼叫媒体建不起来时的拒绝

- **能回答：**查不同呼叫标识的新请求怎样生成 REJECT、三个标识从哪里取、限制通知的哪两个条件改变 Reason，以及发出后 TFP7 和 P0/P1 怎么处理。
- **只到条件或接口：**本机在 P0 或 P1，收到的 SETUP REQUEST 标识异于所存值，且其 SDP 声明的媒体会话无法建立。限制通知只改变原因字段，不取消回复。
- **尚未建立的结论：**不从本条补出同标识处理、用户配置默认值、指定的限制请求字段或对端状态；验签失败和进行中紧急升级各查对应条款。

入口：[离网 MCPTT 私呼：新建呼叫的媒体无法建立，被叫怎样拒绝？](topics/calls/offnetwork-private-setup-media-failure.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 普通离网MCPTT自动私呼

- **能回答：**可查已知双用户普通自动私呼的发起、自动接受、列明验签失败及基本P/类型Q各自完成事件。 已建呼叫另可查用户释放、RELEASE/ACK正常确认、各端本地清理及P1定时清标识。 发起端P2另可查TFP1/CFP1小于或等于上限、匹配拒绝及用户取消到P3；不闭合取消对端或后续P3算法。 自动终接已发ACCEPT后的P5等待另可查TFP4一般重传与等于上限失败；两入口重叠，不补调度、媒体清理或Q0转换。
- **只到条件或接口：**固定24.379 V19.4.0 PRIVATE CALL、自动模式且发起关联紧急状态false；位置IE按本业务守卫，媒体/话权仅到所引接口。P5因RTP进P4不等于Q0进Q1。 正常释放按基本P与类型Q各自状态和事件，Q0或ACK不证明媒体和所有资源已清理。
- **尚未建立的结论：**MONP接收port TBD及8809 messages措辞、发现/配置、安全和话权内部许可未闭合；不覆盖手动、紧急、完整重传/取消/释放，也不与组呼、在网私呼或MCVideo拼成同一状态机。

入口：[离网MCPTT自动私呼：建立、终接等待与两种控制状态](topics/calls/offnetwork-private-auto-control.md)。 另查[普通离网MCPTT私呼：已建呼叫的释放与本地清理](topics/calls/offnetwork-private-release.md)。 另查[普通自动离网MCPTT私呼：建立等待中的重传、失败与取消](topics/calls/offnetwork-private-auto-setup-exits.md)。 另查[普通自动离网MCPTT私呼：接受响应的重传与等待失败](topics/calls/offnetwork-private-auto-accept-wait.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。具体Stage、条款及边界以主题为准。

### 普通离网MCPTT手动私呼

- **能回答：**可查自动优先后的手动发起资格、两端等待、人工接受/拒绝及超时Reason、P/Q独立完成与接受后TFP4重传/失败。 另按各自状态事件查建立取消、终接收RELEASE、已建正常释放确认及P/Q清理。
- **只到条件或接口：**普通已知双用户、非紧急PRIVATE CALL；按端点、模式和实际状态事件读取。用户接受不等于两端已完成，P的RTP完成不补Q转换；TFP4重叠入口保留。
- **尚未建立的结论：**无ACK重传、竞态调度、完整安全、配置取得、媒体/话权许可和TFP4调度仍未闭合；旧自动主题不能自动成为手动后续流程。

入口：[普通离网MCPTT手动私呼：等待、人工应答与控制完成](topics/calls/offnetwork-private-manual-answer.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。具体条款及边界以主题为准。

### 远程请求另一用户发起普通 MCPTT 私呼

- **能回答：**可查 A 请求 B 向 C 起呼时的角色、请求许可、PF/CF 控制消息路由、B 的实际按需私呼调用及结果返回；A=C 且起呼成功时另有免发结果条件。
- **只到条件或接口：**主系统在网普通按需私呼；角色和 request/response 分支分别适用，B 本地策略选择按需后才调用相应起呼过程。A、B、C 不要求是三个不同身份。
- **尚未建立的结论：**不把控制 MESSAGE 的 200 当作 C 已接听或媒体可听；私呼 helper 仅到本页所列调用契约，排除预建立、组呼、紧急、ambient listening 及优先级/接续覆盖，不把相关私呼页串成完整实现。

入口：[远程请求私呼：谁发起、拨给谁、结果回给谁](topics/calls/remotely-initiated-private.md)。

### 按需环境监听的建立与释放

- **能回答：**可查单目标按需环境监听的两类角色映射、客户端/PF/CF准入、自动接续、200及Unconfirmed反馈、实际释放能力和CF释放责任。
- **只到条件或接口：**在网单一目标，两端不采用预建立会话且不经跨系统网关；local-init与remote-init为替代类型，各角色按实际请求、响应或释放事件读取。
- **尚未建立的结论：**不是普通远程私呼或紧急升级；自动接续不等于人工同意或跳过鉴权，200不保证音频成功。保留SDP回指、角色缓存排版、释放原因与重复响应段疑义，不补完整媒体或唯一释放状态机。

入口：[按需环境监听：角色、准入、建立反馈与释放责任](topics/calls/ambient-listening-ondemand.md)。

### MCPTT MBMS 公告与监听反馈

- **能回答：**可查MBMS首次公告、同TMGI更新和显式取消、客户端缓存/条件认证、监听及暂停报告、PF身份核验与媒体接口。
- **只到条件或接口：**固定§14 MBMS，公告接收、映射/取消、无线条件和RAN暂停按各自事件适用；不要求所有报告者处于组呼，report-suspension仅控制所列暂停报告。
- **尚未建立的结论：**不覆盖5G MBS、完整映射或承载激活，不将公告/报告当入会或音频成功；保留TGMI字段、缓存安全顺序和异常身份边界，不保证PF必切单播。

入口：[MCPTT MBMS：公告、监听与暂停反馈](topics/calls/mbms-announcement-listening-feedback.md)。

### MCPTT MBMS 的 MuSiK 下发与确认

- **能回答：**查下发的发起方和适用条件，以及 PF 如何根据是否收到 200 OK 判定结果。
- **只到条件或接口：**限 PF 拟通过 MBMS 向客户端发送受保密保护的话权信令；未收到 200 OK 时的单播规定只适用于该客户端和本次 MuSiK 涉及的组。
- **尚未建立的结论：**不由 200 OK 推断后续组播或音频到达；不由无应答推断拒绝，不由单播推断关闭保护或其他成员切换。客户端接收不在本条范围。

入口：[MCPTT MBMS 的 MuSiK 由谁下发，何时算成功？](topics/calls/mcptt-mbms-musik-download.md)。

### MCPTT 换接入时的会话锚定与 STI

- **能回答：**查 E-UTRAN 与 UE 到网络中继之间的两个切换方向、SCC AS 锚点和路径位置、远端 UE 能力、静态和动态 PS to PS STI 来源。
- **只到条件或接口：**仅 §14A.1，限支撑正在进行的 MCPTT 私呼或组呼的 SIP 会话；根据远端 UE 当前如何接入和决定改用什么接入判断方向。
- **尚未建立的结论：**这一页不规定切换门限或算法，也不把锚定当作切换成功或媒体零中断的证明。两个方向的执行步骤各有专页。

入口：[MCPTT 已有 SIP 会话换接入时，锚在哪，STI 从哪取？](topics/calls/mcptt-service-continuity-anchor-and-sti.md)。

### MCPTT 通话从 E-UTRAN 改经中继

- **能回答：**查 PC5 中继发现、选择与直连，目标腿 IMS 注册与会话转移的顺序，以及成功后由谁发监听报告、可注销哪个地址。
- **只到条件或接口：**报告要求目标侧正在用 MBMS 承载分发 MCPTT 内容；可选注销要求源接入仍连接。SCC AS 的过程引用 TS 24.237 §10.3.2。
- **尚未建立的结论：**不含中继转回 E-UTRAN 的反向流程，也不以发起注册、转移或发送报告推断媒体零中断。

入口：[MCPTT 通话从 E-UTRAN 转到中继时，终端怎样注册、转移会话和注销旧地址？](topics/calls/mcptt-service-continuity-from-eutran-to-relay.md)。

### MCPTT 通话从中继改用 E-UTRAN

- **能回答：**查在网目标腿 IMS 注册、连接 EPC 时的 P-CSCF option II、复用的会话转移步骤和 SCC AS 责任，以及后续上报与注销的条件。
- **只到条件或接口：**步骤 6、7 都要求会话转移成功；监听报告另需目标侧用 MBMS 承载分发 MCPTT 内容，源地址可选注销另需原中继接入仍连接。
- **尚未建立的结论：**不回引正向中继发现、选择、直连或目标中继腿注册；不规定拆除中继链路的时机，也不据发起或上报证明媒体无中断。

入口：[MCPTT 通话从中继改用 E-UTRAN，何时注册、上报和注销？](topics/calls/mcptt-service-continuity-from-relay-to-eutran.md)。

### MCPTT 5G MBS 初始会话公告

- **能回答：**PF 怎样生成 MBS 初始公告，以及广播、组播、通用子信道、多载波与 LTE 共存各要求哪些信息。
- **只到条件或接口：**区分服务器向客户端提供 5G MBS 业务的条件与 4G/5G 共存条件；其余 SIP 步骤依 §14.2.2.2 与术语映射。
- **尚未建立的结论：**流程的公告项数量、信息块叫法及部分字段可选性与印刷版 XSD 写法有别。这里不裁决两者差异，不证明客户端加入、监听或媒体送达。

入口：[MCPTT 首次公告 5G MBS 会话时，参与功能要告诉客户端什么？](topics/calls/mbs-initial-session-announcement.md)。

### MCPTT 5G MBS 会话公告的更新与撤销

- **能回答：**查参与功能怎样更新或撤销已发 5G MBS 公告，何时保留会话 ID、频率、GPMS、SDP，以及纯撤销的省略条件。
- **只到条件或接口：**TS 24.379 V19.4.0 §14B.2.2.1、.3、.4；5G 信息块按 §L.3.4 术语映射引用 MBMS 步骤，共存的 LTE 信息块直接用 MBMS 步骤。
- **尚未建立的结论：**不猜 5G QCI 或暂停报告字段，不把混合报文写成必带或禁带 GPMS/SDP；发送不证明终端撤告、确认或媒体停止。

入口：[MCPTT 5G MBS：更新和撤销公告时，哪些值不能改？](topics/calls/mbs-session-announcement-update-and-cancellation.md)。

### MCPTT 5G MBS 的监听与撤公告状态回报

- **能回答：**查 PF 怎样区分两种报告、核身份绑定，以及怎样解释即将删除或不再即将删除。
- **只到条件或接口：**只核 TS 24.379 V19.4.0 的接收端 §14B.2.3 和其监听流程映射；状态解释与可选媒体处置分开。
- **尚未建立的结论：**不把报告当成实际删除、恢复或送达；不裁决本版字段名和计数类型差异，也不涵盖组播加入。

入口：[MCPTT 5G MBS：参与功能怎样处理监听和即将删除报告？](topics/calls/mbs-listening-and-de-announcement-reception.md)。

### MCPTT 客户端接收 5G MBS 会话公告

- **能回答：**查区域元素、会话 ID、公告替换、存储及清理，区分 5G 和共存 LTE。
- **只到条件或接口：**限 §14B.3.2 接收及明确回引；必须分别判断公告项和共享 SDP 的关联条件。
- **尚未建立的结论：**不补空节点处理、默认全域或发收端协调策略；不以缓存动作推断认证、无线加入或数据送达。

入口：[MCPTT 5G MBS：客户端收到公告后保留、替换还是丢弃？](topics/calls/mbs-session-announcement-reception.md)。

### MCPTT 客户端上报 5G MBS 撤公告状态

- **能回答：**查客户端何时报告即将删除或不再即将删除、SIP MESSAGE 中各状态的 ID 和计数。
- **只到条件或接口：**限 §14B.3.3.1 的撤公告发送条件和 §14B.3.3.2 的撤公告构造，分开看条款为两组写明的条件。
- **尚未建立的结论：**不补重叠条件的优先级、错误回指的修正、XML 的兼容编码或终端实际检测到删除。

入口：[MCPTT 5G MBS：客户端何时发 deleting 和 not-deleting？](topics/calls/mbs-de-announcement-client-report.md)。

### MCPTT 客户端上报 5G MBS 监听状态

- **能回答：**查两种正在监听、三种未在监听的上报入口及 SIP MESSAGE 构造指向。
- **只到条件或接口：**按 §14B.3.3.1 两个条件块分支判断。进入服务区的组播加入通知、各分支的历史状态及公告撤销条件不能互换。
- **尚未建立的结论：**不补无线阈值或通用状态去重，不据发报告证明无线加入、服务端接收或媒体到达。

入口：[MCPTT 5G MBS：客户端何时上报正在监听或未在监听？](topics/calls/mbs-listening-status-client-report.md)。

### MCPTT multicast MBS 接收意愿

- **能回答：**可查multicast MBS意愿通知的替代触发、公告PSI、身份及条件会话字段、PF绑定核验和媒体通知，以及与监听报告的区别。
- **只到条件或接口：**固定§14B multicast而非broadcast；客户端各事件与PF接收分别适用，不要求所有报告者已有组呼。helper成功条件和session-id要求仍独立保留。
- **尚未建立的结论：**不替代无线加入、组呼建立或MBMS。保留leave回指、无conversation身份与helper成功条件边界；false报告标志不等于禁止，不补缺失默认值或统一发送策略，不以MESSAGE证明音频接收。

入口：[MCPTT 5G MBS：组播接收意愿与反馈边界](topics/calls/mbs-multicast-reception-intention.md)。

### 远程发起组呼请求与结果

- **能回答：**可查A/B/G身份、请求分支许可和归属、服务器转送、B实际起呼入口及结果MESSAGE。
- **只到条件或接口：**在网远程组呼控制，各角色按实际请求或响应事件分别适用；请求许可和B归属不套结果分支。预建立仅在政策及可用会话条件满足时调用。
- **尚未建立的结论：**控制200不是起呼outcome或媒体成功；保留正文条件helper、路由及预建立不可用FFS边界，不补回退或完整媒体。结果生成、A接收结果、A收到请求错误为不同事件。

入口：[远程发起组呼：请求权限、远端归属与起呼结果](topics/calls/remotely-initiated-group.md)。

### 预建立会话上的私呼与 FTA 发起

- **能回答：**可查直接ID私呼/FTA的REFER构造、PF身份和目标检查、业务许可、业务INVITE以及结果和有限安全交接。
- **只到条件或接口：**在网既有预建立会话、普通带话权直接ID业务；客户端、O-PF和CF按各自请求或响应事件适用，拒绝与安全失败不继承成功前提。
- **尚未建立的结论：**REFER成功提示与实际业务INVITE、媒体结果分别判断；保留自动应答字段值、FTA筛选及失败接口差异。不覆盖完整终接、密码媒体实现、释放或承载删除。

入口：[预建立会话上的私呼与FTA发起：业务准入、REFER提示和后续结果](topics/calls/preestablished-private-origination.md)。

### 私呼终接的承载选择与应答

- **能回答：**可查终接业务准入、普通自动/手动承载选择、Unconfirmed、FTA替换及客户端接听拒绝事件。
- **只到条件或接口：**在网直接ID带话权普通私呼或所列FTA；以T-PF实际收到业务INVITE及本页全部条件为入口，预建立会话是否合用仍须检查。各响应和失败事件分别适用。
- **尚未建立的结论：**主叫REFER成功不保证进入本页；普通自动200、手动re-INVITE与FTA Replaces不互代。不扩完整CF赢家选择、普通私呼强制应答/紧急、转发、安全及媒体实现。

入口：[私呼终接的承载选择：Unconfirmed、手动邀约与FTA替换](topics/calls/private-termination-bearer-selection.md)。

### 在网与离网私呼规程：话权和首应答目标范围

- **能回答：**按联网和话权区分规程，并查普通私呼和首应答分别向几个 MCPTT 用户发起。
- **只到条件或接口：**TS 24.379 V19.4.0 §11.0 为概述；§11.1.1.1 人数规则限在网带话权。
- **尚未建立的结论：**人数指 MCPTT 用户，不据此换算终端或 SIP 地址；这里不推赢家算法、首应答消息、会话实际建立或其他 Release。

入口：[MCPTT 私呼规程怎么分？普通私呼和首应答呼叫有几个目标？](topics/calls/private-call-procedure-scope-and-first-to-answer-targets.md)。

### 在网按需私呼：始发客户端入口及两项授权判定

- **能回答：**可查何时生成初始请求、其目标是谁的 PSI，首应答缺项或 false 的出口，以及紧急私呼获准和未获准的分支。 可区分初始 INVITE 可选的身份字段与三个必需的业务字段。 还可区分普通私呼与首应答的被叫目标消息体，查 SDP offer、隐式话权分支的补报条件，以及主叫请求开始模式的头字段、私呼类型、别名字段和用户请求的应用优先级；还可查首应答的 session-type、别名和请求优先级，以及发送前的紧急规程触发。
- **只到条件或接口：**TS 24.379 V19.4.0，Rel-19 Stage 3。在网带话权控制的按需 MCPTT 私呼及首应答呼叫；始发客户端，限 §11.1.1.2.1.1 导语及步骤 1–10、12–13、14(a)–(b)、14(c) 开头及 (i)、(ii)(A)–(D)、15 开头、(a)、(b)(i)–(iii) 及注 6、16–17。
- **尚未建立的结论：**不展开转接或转发过程、服务端首应答选择、紧急程序细节或后续信令；不推断实际送达或建呼结果。

入口：[按需私呼如何发起？首应答和紧急私呼在客户端查什么？](topics/calls/on-demand-private-client-origination-gates.md)。

### 按需私呼和首应答：主叫收到 183 或 200 OK 之后做什么？

- **能回答：**分清 183 的可选进度提示、200 OK 触发的媒体面义务、可显示的被叫 ID 与必须通知的建呼结果。
- **只到条件或接口：**TS 24.379 V19.4.0，Rel-19 Stage 3，在网带话权的按需私呼或首应答呼叫，限发出初始 SIP INVITE 的 MCPTT 客户端。 §11.1.1.2.1.1，收到对该 INVITE 的 SIP 183 后步骤 1，以及 SIP 200 OK 后步骤 1、4–5；印刷页 420–421。
- **尚未建立的结论：**不展开 200 OK 的步骤 2–3，不由状态码或用户提示推断报文处理已完成、媒体已经可用或话权已授予。TS 24.380 仅为所引程序。

入口：[按需私呼和首应答：主叫收到 183 或 200 OK 之后做什么？](topics/calls/on-demand-private-client-invite-progress-and-media.md)。

### 私呼转接：未预告控制与预告咨询

- **能回答：**可查A/B/C控制身份和许可、未预告新呼与结果，以及预告的新建/已有咨询、标识交接和成功后释放入口。
- **只到条件或接口：**主系统在网直接ID转接，按各claim模式与实际事件读取；六条未预告责任仍有显式模式守卫，预告新咨询和已有咨询条件分别判断。
- **尚未建立的结论：**咨询200不是转接success，保持/取回不是释放；RFC5359仅为有限外部依赖。initial应答的元素存在与既有re-INVITE的true守卫不同。不补完整C端Replaces、跨系统、功能别名或媒体实现。

入口：[私呼转接：未预告控制与预告咨询交接](topics/calls/private-call-transfer.md)。

### 预建立会话收到组呼 re-INVITE 时，终接客户端复用哪套流程

能回答：预建立会话还没有关联 MCPTT 呼叫时，终接客户端收到预安排组呼 re-INVITE，应按哪一节处理？

只到条件或接口：TS 24.379 V19.4.0 §10.1.1.2.2.2，Stage 3；预建立会话上的预安排 MCPTT 组呼，限终接 MCPTT 客户端。

尚未建立：这是客户端接续程序的引用，不是参与功能发出 re-INVITE 或生成上游响应的规则，不覆盖有已关联呼叫时的修改，也不代表收到请求就该自动接听。

[预建立会话收到组呼 re-INVITE 时，终接客户端复用哪套流程](topics/calls/preestablished-prearranged-group-client-termination.md)

### 预建立环境监听的 REFER 怎样检查主叫、被叫和授权

能回答：参与 MCPTT 功能收到预建立环境监听 REFER 后，哪些条件分别返回 404/141、403/145 与 403/154？

只到条件或接口：TS 24.379 V19.4.0 §11.1.6.3.1.4，Stage 3；限始发参与 MCPTT 功能收到预建立会话的环境监听 SIP REFER 时，本节入口与步骤 2–7。

尚未建立：本页不判定步骤 1 对资源不足或拥塞的处理（其中原文使用 INVITE），也不覆盖步骤 8 起的路由、媒体或发起结果。规范在步骤 5–6 和步骤 7 所用媒体类型写法不同，本页保留差异；不推导未列的条目数、类型或布尔值分支。

[预建立环境监听的 REFER 怎样检查主叫、被叫和授权](topics/calls/preestablished-ambient-listening-refer-admission.md)

### 预建立会话的环境监听 REFER：控制功能、私呼权限与应答

能回答：发起侧 PF 如何定位环境监听控制功能、检查私呼权限并应答 REFER？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。适用于预建立会话中收到环境监听 SIP REFER 的发起侧参与功能（PF），仅涵盖步骤 8–15。

尚未建立：步骤 10 同时写到拒绝 REFER 和对 INVITE 返回响应；步骤 11 写到拒绝 INVITE。按原文记录，不据此确定两处实际应答的事务。REFER 的 200 OK 不表示下游 INVITE 已成功或监听已建立。

[预建立会话的环境监听 REFER：控制功能、私呼权限与应答](topics/calls/preestablished-ambient-listening-refer-routing.md)

### 预建立环境监听：发起侧 PF 转发 INVITE

能回答：预建立环境监听的 REFER 应答之后，发起侧 PF 怎样发 INVITE、带位置并处理响应？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。适用于预建立环境监听 SIP REFER 的发起侧参与功能（PF）；只覆盖步骤 16–19（含 18a）和后续 INVITE 响应处理。

尚未建立：此处不确定话权已授予或媒体已建立，也不展开 TS 24.380 的媒体面动作。步骤 18 引步骤 7，但本条的 PSI 确定在步骤 8；负响应段引用步骤 21，本条的转发写在步骤 19。两处编号按原文保留。

[预建立环境监听：发起侧 PF 转发 INVITE](topics/calls/preestablished-ambient-listening-outbound-invite.md)

### 预建立环境监听：终接侧 PF 把 BYE 的信息送入 INFO

能回答：控制功能发送环境监听 BYE 后，终接侧 PF 怎样把信息送到已有预建立会话的客户端？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。适用于参与功能（PF）收到控制功能发来的环境监听 SIP BYE，且 MCPTT 会话 ID 指向与该 PF 已有预建立会话的用户。

尚未建立：本条未为缺少指定 MIME 正文的 BYE 定义 INFO 分支，也未在此规定 INFO 的失败处理。不要把本分支读成向客户端转发 BYE、拆除预建立对话或确认音频已停止。

[预建立环境监听：终接侧 PF 把 BYE 的信息送入 INFO](topics/calls/preestablished-ambient-listening-terminating-bye.md)

### 预建立环境监听：客户端收到 INFO 与媒体释放后的动作

能回答：客户端收到环境监听结束 INFO 后要回什么？何时提示已结束并清理缓存？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。只覆盖预建立会话中环境监听结束的客户端动作，区分收到 SIP INFO 和收到媒体面释放指示。

尚未建立：INFO 的 200 OK 只应答信令，不证明媒体已释放。这里不展开媒体面动作或用户主动发起释放的步骤。

[预建立环境监听：客户端收到 INFO 与媒体释放后的动作](topics/calls/preestablished-ambient-listening-client-release.md)

### 预建立环境监听：客户端主动请求释放

能回答：用户主动结束预建立会话上的环境监听时，客户端用什么判断能否继续释放？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。适用于 MCPTT 客户端收到用户请求，准备释放在预建立 MCPTT 会话上运行的环境监听呼叫。

尚未建立：此处只覆盖客户端用户请求；不代替收到 INFO 或媒体面释放指示时的步骤。不能仅凭监听角色、SIP 消息类型或某个 200 OK 断言允许释放。

[预建立环境监听：客户端主动请求释放](topics/calls/preestablished-ambient-listening-client-release-request.md)

### 预建立环境监听：发起权限和受邀端入口

能回答：预建立会话上的环境监听，发起端查哪项权限，受邀端收什么请求？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。限使用预建立会话的 MCPTT 环境监听建立；发起端的两项用户档检查按请求类型适用。

尚未建立：本页不展开 REFER 的其他头域、安全上下文、PF 审查或释放流程。生成或收到 SIP 请求不代表媒体已建立。

[预建立环境监听：发起权限和受邀端入口](topics/calls/preestablished-ambient-listening-client-setup.md)

### 预建立环境监听：发起端 REFER 字段

能回答：预建立环境监听的发起客户端怎样构造并发送 SIP REFER？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。限已由请求端客户端授权、使用预建立会话的 MCPTT 环境监听请求。

尚未建立：本页不规定密钥上下文生成，也不把客户端发送 REFER 当成 PF 授权、对端接收 INVITE 或媒体建立。Target-Dialog 的用途见发起权限主题。

[预建立环境监听：发起端 REFER 字段](topics/calls/preestablished-ambient-listening-client-refer.md)

### 预建立环境监听：REFER 响应、建立提示与缓存

能回答：预建立环境监听收到 REFER 的 2xx 后，何时提示用户，何时缓存角色和类型？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。限使用预建立会话的环境监听发起客户端，区分收到 REFER 最终响应和经媒体面建立呼叫。

尚未建立：最终 2xx 不等于呼叫已经建立。角色缓存的分支层级和媒体类型拼写在本条正文中存在不一致；不把解释写成标准已经定稿的规则。

[预建立环境监听：REFER 响应、建立提示与缓存](topics/calls/preestablished-ambient-listening-client-establishment.md)

### 预建立环境监听：发起端的端到端安全上下文

能回答：预建立环境监听需要端到端安全上下文时，发起端负责什么？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。限预建立环境监听需要建立端到端安全上下文时的发起 MCPTT 客户端。

尚未建立：本段把密钥机制交给 TS 33.180；不据此定义 UID 派生、消息字段编码、I_MESSAGE 在 REFER 中的位置或受邀端验证结果。

[预建立环境监听：发起端的端到端安全上下文](topics/calls/preestablished-ambient-listening-client-security-context.md)

### 按需环境监听：发起端的端到端安全上下文

能回答：按需环境监听需要端到端安全上下文时，发起端给谁加密 PCK，使用哪些标识？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。限按需环境监听的发起 MCPTT 客户端需要建立端到端安全上下文的分支。

尚未建立：本段不规定 UID 派生算法、签名的具体载荷字段或受邀端验证结果。预建立会话的安全上下文另见对应主题；按需条文明列 KMS URI，不构成对另一分支使用该 URI 的禁止或许可。

[按需环境监听：发起端的端到端安全上下文](topics/calls/ondemand-ambient-listening-client-security-context.md)

### 环境监听：受邀端验证并解封安全材料

能回答：环境监听的受邀端收到携带 MIKEY-SAKKE 的 INVITE 时，如何验签、解封和处理失败？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。受邀 MCPTT 客户端收到环境监听初始 INVITE，未在第 1 步拒绝并进入第 3 步，且 SDP offer 的 `a=key-mgmt` 属性的 `mikey` 值包含 MIKEY-SAKKE I_MESSAGE。

尚未建立：无上述 SDP 属性时的处理不由本步给出。预建立会话的受邀端有单独的入口，回指本条流程不代表每个带 Replaces 的 INVITE 都带密钥消息。

[环境监听：受邀端验证并解封安全材料](topics/calls/ambient-listening-terminating-security.md)

### 环境监听：受邀端的容量拒绝与 480 响应

能回答：环境监听受邀端何时可因容量或资源拒绝 INVITE，何时可用不带 Warning 的 480？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。限受邀 MCPTT 客户端收到环境监听初始 SIP INVITE 后的容量与资源判断。

尚未建立：满足容量或资源条件允许拒绝，并不强制。这里的 480 分支不适用于尚未走到的认证失败，媒体建立和服务器准入另有流程。

[环境监听：受邀端的容量拒绝与 480 响应](topics/calls/ambient-listening-terminating-capacity-rejection.md)

### 环境监听：受邀端自动启动与角色缓存

能回答：环境监听受邀端继续处理 INVITE 时，怎样启动会话并缓存本端角色和发起类型？

只到条件或接口：Rel-19 TS 24.379 V19.4.0。限受邀 MCPTT 客户端处理初始环境监听 INVITE，且请求未在前序步骤被拒绝，流程到达以下相应步骤。

尚未建立：只说明自动启动入口和本地缓存，不把启动动作当成媒体已建立、话权已授予或其他参与方状态。此页不规定未识别类型的默认角色。

[环境监听：受邀端自动启动与角色缓存](topics/calls/ambient-listening-terminating-commencement-and-cache.md)

### 在网按需私呼 re-INVITE：被叫侧参与功能怎样处理

能回答：已有带话权控制的在网按需 MCPTT 私呼收到 re-INVITE 时，被叫侧参与功能如何决定拒绝、发给客户端或回送响应？

只到条件或接口：Rel-19 TS 24.379 V19.4.0（Stage 3）。限已建立且带话权控制的在网按需 MCPTT 私呼，被叫侧参与 MCPTT 功能（PF）收到 SIP re-INVITE。

尚未建立：本条不适用于预建立会话，不外推到无话权控制的私呼，不规定其他带 SDP 的非 200 响应怎样处理。向客户端发请求、和媒体面交互或转发 200，都不单独证明媒体已可用。

[在网按需私呼 re-INVITE：被叫侧参与功能怎样处理](topics/calls/ondemand-private-reinvite-terminating-pf.md)

### 在网私呼 re-INVITE：发起侧的请求与响应

能回答：已有带话权控制的在网 MCPTT 私呼中，发起侧参与 MCPTT 功能怎样处理 re-INVITE 请求和响应？

只到条件或接口：Rel-19 TS 24.379 V19.4.0（Stage 3）。限带话权控制的在网既有 MCPTT 私呼。发起侧参与 MCPTT 功能（PF）处理本端服务用户发起的 SIP re-INVITE 及其响应，覆盖按需与预建立会话。

尚未建立：本条不外推到无话权私呼，不规定其他含 SDP 的非 200 响应如何处理。发送 200 或与媒体面交互，不证明媒体可用。请求第 2 步把 500 的请求称为“SIP INVITE request for originating participating MCPTT function”；不同于第 1、3a、4 步，该步没有写跳过后续步骤。

[在网私呼 re-INVITE：发起侧的请求与响应](topics/calls/private-reinvite-originating-pf-request.md)

### 远程请求私呼：可选优先级、接续模式和预建立起呼

能回答：远程请求私呼时，优先级与接续模式怎样从控制 MESSAGE 传到 INVITE 或 REFER？预建立分支何时起呼、何时不提示？

只到条件或接口：Rel‑19 TS 24.379 V19.4.0（Stage 3）在网远程请求私呼。A 是请求用户，B 是收到请求并起呼的远端用户，C 是被邀请的用户。

尚未建立：只核请求端可选字段及远端起呼时的处理，不重述基本权限、服务器路由或结果回送。可带头域不等于保证优先权或已经接通；不推定预建立会话不足时自动退回按需，也不替规范决定两个优先级元素写法的关系。

[远程请求私呼：可选优先级、接续模式和预建立起呼](topics/calls/remotely-initiated-private-options.md)

### 临时组接入正在通话的组：为什么用 SIP INFO 转交当前发言者信息

能回答：组成组已有发言者时，谁把信息交给临时组，谁决定能否继续说？为何用 INFO，包名和正文类型怎么区分？

只到条件或接口：Rel‑19 TS 24.379 V19.4.0（Stage 3）资料性附录 J。§J.1 给出这个 SIP INFO 包的 IANA 注册资料和设计理由；实际构造消息的程序另见 §6.3.4.1.3。

尚未建立：这里不证明 IANA 登记状态或实际部署结果。转交请求不等于授予话权；正文类型需区分包说明、示例与消息构造程序。此包的发送时点不适用于所有 SIP INFO。

[临时组接入正在通话的组：为什么用 SIP INFO 转交当前发言者信息](topics/signalling/floor-request-info-package.md)

### 紧急呼叫获准，但告警被拒：客户端怎样从 SIP INFO 得知实际结果？

能回答：紧急呼叫与随附告警的结果能否只看 200 OK？迫近危险组呼遇到正在进行的紧急组呼时，谁用哪个 INFO 包告诉客户端？

只到条件或接口：Rel‑19 TS 24.379 V19.4.0（Stage 3）资料性附录 J 解释 g.3gpp.mcptt-info 的用途和登记信息：呼叫获准不等于随附告警也获准。

尚未建立：按资料性登记说明解释这两种情况，不把它当作独立的操作规程；不从发出 INFO 推断客户端已收到或媒体已接通，不据此确认 IANA 登记状态。

[紧急呼叫获准，但告警被拒：客户端怎样从 SIP INFO 得知实际结果？](topics/signalling/mcptt-info-package-emergency-indications.md)

## 组管理与MCPTT组呼入口

[查看本域全部主题](topics-groups.json)

### 组文档、归属及会议状态

- **能回答：**可查文档/节点操作、XCAP校验与并发、订阅，以及MCPTT组呼入口、显式/隐式归属和会议状态合并。
- **只到条件或接口：**文档权限、成员、归属、入呼权限分别判断；Stage3组文档与业务归属按各自来源，RFC会议合并按订阅版本解释。
- **尚未建立的结论：**不是完整schema/RFC实现或跨域部署算法；归属确认不证明呼叫接受，会议通知不是媒体到达。MCData/MCVideo专有归属须查各自域。

入口：[组文档操作：先选资源层级，再选 HTTP 方法](topics/groups/resource-operations.md)；[XCAP 并发修改：ETag 与 412](topics/groups/conditional-update.md)；[显式归属服务器记录：两侧建立、刷新与通知确认](topics/groups/explicit-affiliation-server-state.md)；[显式归属结果：先订阅状态，再用NOTIFY关联请求](topics/groups/explicit-affiliation-observation.md)；[参与者通知合并：全量、增量与版本断档](topics/groups/conference-state-merge.md)。

所列入口的来源：3GPP TS24.379 V19.4.0；3GPP TS 24.481 V19.3.0；IETF RFC 4825（May 2007）；IETF RFC4575（2006-08）。具体Stage、条款及跨源差异以各主题为准。

### 会议状态里的功能别名及印刷 XML schema

- **能回答：**定位用户 endpoint 内的功能别名扩展、读组呼类型决定的别名来源、核对 use 和 MIME 表题的印刷差异。
- **只到条件或接口：**限 TS 24.379 V19.4.0；W3C 只解释元素声明、简单内容和 URI 类型。
- **尚未建立的结论：**不由 XSD 编译结果推出实际 SIP 实例拒绝，不裁定 ad hoc 的兼容写法，不推断新版或实际互通。

入口：[MCPTT 会议状态里的功能别名放哪？怎样读印刷 XSD？](topics/groups/conference-functional-alias-xml.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0；W3C XML Schema Part 1 / Part 2（外部语言规则）。

### 会议状态订阅：控制与非控制功能如何建立两段

- **能回答：**按 CF 的两个触发与逐目标守卫判断何时送出订阅，区分 NCF 的客户端首订入口、两侧请求行和 XML 字段。
- **只到条件或接口：**限 TS 24.379 V19.4.0 的 conference 事件包。首个请求仍须按角色与收件入口判断；NCF 本条首订不是已有预安排组呼收到 ACK 的入口。
- **尚未建立的结论：**不把请求发出或请求期限当订阅成功；不从发送与收件字段的字面差异推出改写、拒绝或实际互通。

入口：[MCPTT 会议状态双向订阅：控制侧和非控制侧何时发 SUBSCRIBE？](topics/groups/conference-peer-subscription-setup.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 会议状态通知：控制与非控制功能怎样保存和转发

- **能回答：**对照收到对侧 NOTIFY 后的操作、各自转发给谁、本地生成的触发，以及两侧通知的业务标识和参与者正文。
- **只到条件或接口：**限 TS 24.379 V19.4.0 的对应订阅和各角色入口。CF 的其他已订阅参与者与 NCF 的已订阅客户端不同，本地生成另看角色触发。
- **尚未建立的结论：**不从转发推出已收到、从 user 列表推出收件人、从已有缓存推出版本合并或完整快照。

入口：[MCPTT 收到对侧的会议状态 NOTIFY：谁保存，转给谁？](topics/groups/conference-peer-notify-forwarding.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 会议状态订阅：控制与非控制功能的退订和到期

- **能回答：**按角色分清收到终止请求与本地计时器到期，判断剩余订阅、哪一段继续终止和 200 对应哪笔请求。
- **只到条件或接口：**TS 24.379 V19.4.0 的 MCPTT conference 事件包。CF 批量终止要求正在进行的临时组通话且无剩余订阅；NCF 不把 CF 发起项计入剩余。
- **尚未建立的结论：**不由一次 200 推出另一段已终止、NOTIFY 已到或组呼已释放。RFC 6665 仅核退订与刷新对照。

入口：[MCPTT 会议状态退订：最后一条订阅结束后，谁关掉下一段？](topics/groups/conference-subscription-termination.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0；IETF RFC 6665（外部 SIP 事件订阅规则）。

### 预安排组呼：非控制功能的重入与迟入

- **能回答：**区分客户端侧重入和非控制功能主动邀请；可确定成功响应 Contact 的身份来源、加入通知的订阅者，以及上游订阅的临时会话身份。
- **只到条件或接口：**重入复用控制侧程序只限面向客户端；迟入复用非控制侧邀请程序，缓存最终拒绝另看上游专用 INVITE 启动条件。
- **尚未建立的结论：**不确定恢复覆盖的通知机制、某次邀请结果或后续 ACK、BYE 的逐跳路由。

入口：[预安排组呼：非控制功能何时处理重入，何时主动邀请？](topics/groups/noncontrolling-call-entry.md)。

固定来源及具体条款以主题为准。

### 在网MCPTT按需广播有限信令

- **能回答：**可查普通GMS组无活跃会话时，客户端请求、O-PF转发、CF邀请与有限响应接续。
- **只到条件或接口：**固定24.379 V19.4.0，保留§4.12版本限制；终接Answer-Mode与本端设置/许可按AND(OR)组合。各角色独立检查，Unconfirmed200不等于全员接听。
- **尚未建立的结论：**不覆盖完整广播组创建层级、已有会话加入、预建立广播、重组/紧急/远程、完整失败和媒体/话权内部实现。

入口：[在网广播组呼：按需请求、邀请与接续证据](topics/groups/broadcast-ondemand-signalling.md)。

固定来源及具体条款以主题为准。

### 离网 MCPTT 广播组呼的发起与首次接收

- **能回答：**查起呼公告的字段和发送、终接存值条件、是否提示用户及首次进入 B2 或 B3。 查 B1 至 B4 的本端状态及 B3 的确认边界。
- **只到条件或接口：**TS 24.379 V19.4.0 的 B1 发起或收到呼叫标识不匹配的广播公告。TFB2 仅在所列发起入口启动，TFB3 只在要求本地用户确认的所列收件分支启动。
- **尚未建立的结论：**未覆盖 B3 后的动作、重复公告、重传或释放。不据发出公告或本端入态证明其他 UE 收件、已获话权或已收音。

入口：[离网 MCPTT 广播组呼：怎样发起，收件后要等人确认吗？](topics/groups/offnetwork-broadcast-start.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 广播组呼的 B3 等待出口

- **能回答：**查本地接受、拒绝和 TFB3 到期分别启动或停止哪些计时器，进入 B2 还是 B4。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §10.3.2.4.3–.5，终接客户端已在 B3；三条均启动 TFB1，只有接受分支建立媒体会话并启动终接话权控制。
- **尚未建立的结论：**未覆盖 B4 内部处理、B2 释放、用户动作与计时到期争用、实际媒体与对端确认。

入口：[离网 MCPTT 广播组呼：等用户时，接受、拒绝和超时分别去哪里？](topics/groups/offnetwork-broadcast-b3-outcomes.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 广播组呼的同标识公告与结束消息

- **能回答：**查 B2/B4 收匹配公告怎么刷新 TFB1，以及 B2/B4 和 B3 收匹配 END 各清什么、停哪个计时器。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §10.3.2.4.8/.10/.12/.13，实际来消息的 Call identifier 匹配本端已存标识并处在条款指定状态。
- **尚未建立的结论：**未覆盖不同标识、计时到期、终接用户主动退出、其他终端实际收件或全组退出。

入口：[离网 MCPTT 广播组呼：Call ID 匹配时，公告与结束消息各做什么？](topics/groups/offnetwork-broadcast-matching-messages.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 广播组呼的用户释放与最大时长到期

- **能回答：**查发起与终接两端在 B2 接到用户释放指示，或 TFB1 在相应状态到期时，谁发 END、停哪些计时器、最后进入哪个状态。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §10.3.2.4.6/.7/.11；区分角色和实际本地触发。终接 UE 到期适用于 B2 或 B4；发起 UE 到期分支仅列 B2。
- **尚未建立的结论：**不说明其他 UE 是否收件、一起退出或实际清理成功；同标识 END 的接收和 TFB2 到期重发不属于这四条。

入口：[离网 MCPTT 广播组呼：用户退出或最大时长到期，谁发送结束消息？](topics/groups/offnetwork-broadcast-user-release-and-duration-expiry.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 广播组呼的 TFB2 到期重传

- **能回答：**查发起 UE 怎样按已存的五项取值生成并重发公告、重启 TFB2 并保持 B2。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §10.3.2.4.9；发起 UE 已在 B2，本地 TFB2 到期。
- **尚未建立的结论：**发送不证明其他 UE 收件。本条未列重启 TFB1，不定义计时器竞态、具体周期或完整消息格式。

入口：[离网 MCPTT 广播组呼：发起端 TFB2 到期怎样重传公告？](topics/groups/offnetwork-broadcast-tfb2-retransmission.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 广播组呼的未规定事件处理

- **能回答：**查当前状态没有规定处理时，何时丢弃收到的 MONP 消息，何时忽略用户指示或计时器到期。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §10.3.2.4.14.1–.3；规范在当前状态未规定对该具体事件的处理。
- **尚未建立的结论：**不根据 Call ID 不匹配、消息重复、格式异常或本库缺页判定是否适用；不覆盖已有处理的分支。

入口：[离网 MCPTT 广播组呼：当前状态没规定怎么处理这个事件，怎么办？](topics/groups/offnetwork-broadcast-unhandled-events.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 离网 MCPTT 广播组呼的三个计时器取值

- **能回答：**查 TFB1、TFB2、TFB3 各自的默认值、最大值、UE 初始配置叶节点，以及表中列出的启动、正常停止和到期动作。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §B.3.3 表 B.3.3-1；计时器表是概要，按角色与状态处理事件需另查 §10.3.2.4。
- **尚未建立的结论：**不据表给出最小值、叶节点缺失行为或运行值；不将 TFB1 启动限定为终接端。

入口：[离网 MCPTT 广播组呼：TFB1、TFB2、TFB3 各设多少秒，从哪里取值？](topics/groups/offnetwork-broadcast-timer-values.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 显式名单初建 MCPTT ad hoc 组呼

- **能回答：**可查客户端、PF、CF 和受邀客户端的独立资格、显式名单与实际组/会话身份、逐成员邀请，以及上游应答与被叫确认的区别。
- **只到条件或接口：**单一主系统普通在网按需初建，显式 MCPTT ID 列表，无已有 ad hoc group ID 或告警后续；各角色按事件与前序判断，发起端不处于会触发优先呼叫的 emergency 状态。
- **尚未建立的结论：**不套预安排组呼 required/最少人数门槛，不把名单、隐式归属或 Unconfirmed200当全员确认；保留显式名单成功响应 criteria 字段来源缺口，不补完整媒体、安全、失败回滚或 criteria 过程。

入口：[显式名单建立 ad hoc 组呼：资格、邀请与应答证据](topics/groups/adhoc-explicit-list-establishment.md)。

### MCPTT ad hoc 按条件选人与持续变化

- **能回答：**可查 criteria 初建的实际调用入口、CF本地选人或PF查询、独立名单结果、持续增删通知及停止确定的状态责任。
- **只到条件或接口：**单主系统普通在网按需 criteria 初建，各角色前序准入仍适用；PF查询列表是可选选择。结果快照、增删通知与释放策略触发的停止是不同事件，不共同继承成功。
- **尚未建立的结论：**不把criteria变成显式名单初建的必经后续，也不修复旧页响应字段来源缺口；保留req-type/resp-type差异、增员历史OR条件及多PF结果边界，不补全局原子替换、实际criteria算法或完整释放。

入口：[按条件建立 ad hoc 组呼：选人、持续变化与停止](topics/groups/adhoc-criteria-membership-lifecycle.md)。

### 用户修改进行中的 ad hoc 组呼

- **能回答：**可查用户名单动作或criteria修改、PF身份绑定、CF修改许可与容量、被调用邀请/移除/确定接口，以及修改事务响应。
- **只到条件或接口：**单一主系统普通在网按需进行中会话；各角色按实际事件读取。criteria修改须会话原本按用户指定criteria建立，不能与名单修改同时请求。
- **尚未建立的结论：**不将初建或PF自动delta条件套入手动修改，不把200当全员接听或原子替换；保留宽泛释放回指、邀请helper范围措辞、历史标记维护和失败回滚缺口。

入口：[用户修改 ad hoc 组呼：名单动作、条件更新与响应证据](topics/groups/adhoc-user-participant-update.md)。

### 预安排组呼 INVITE 的重组相关拒绝

- **能回答：**可区分已被重组的 GMS 组、预配置重组记录查不到、缺组成组标识三种情况；可查何时把之前的通知 MESSAGE 发副本、发给哪个参与功能。
- **只到条件或接口：**限控制 MCPTT 功能收到的组呼 INVITE 和正文中的身份；5(b)、6、6a 各有入口条件。
- **尚未建立的结论：**不从 404 判定实际删除，不自加 6a 的 Warning 或完整失败处理，不推断消息已到客户端。

入口：[控制侧处理重组相关组呼 INVITE：何时回 403/148、404/163 或缺字段的 403？](topics/groups/prearranged-regroup-invite-rejection.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 预安排组呼 INVITE 的紧急与迫近危险拒绝

- **能回答：**可区分未获授权的两种优先组呼请求，查明哪一种 403 须带迫近危险指示 false；可按头部值、来话指示是否缺失、组的对应状态判断第 12 步。
- **只到条件或接口：**限控制功能收到的组呼 INVITE。引用的授权判断、紧急拒绝构造和响应发送程序只列出处。
- **尚未建立的结论：**显式 false 不是元素缺失；没有组状态证据，不能仅凭 Resource-Priority 或一个 403 认定原因，未触发该分支也不代表已准入。

入口：[预安排组呼 INVITE 的紧急与迫近危险检查：何时回 403？](topics/groups/prearranged-priority-invite-rejection.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 预安排组呼发起侧：参与功能复制或补入位置报告

- **能回答：**区分按需 INVITE 与预建立 REFER 两个入口；判断主叫配置、隐式话权、来话报告和已有位置如何决定 O-PF 的出站 INVITE。
- **只到条件或接口：**按需第 7 步另以 §F.3 正文类型和尚未复制为条件；隐式话权第 9/18a 步先看收到的报告，再看 O-PF 是否已有发起者位置。
- **尚未建立的结论：**不推断位置全局剥离、合并覆盖、现场测位或 CF 实存；不把按需重组分支、私呼及对话内更新并入本题。

入口：[预安排组呼：发起参与功能何时复制位置，何时用已有位置补报告？](topics/groups/originating-location-forwarding.md)。

### 组呼 INVITE 中的位置报告：发端与控制端

- **能回答：**判别控制端收到的正文类型与 Report 位置，比较预安排和 ad hoc 组呼的位置步骤；对照按需预安排发起端何时须带报告。
- **只到条件或接口：**CF 的条件是实际收到指定正文并处理到该步；隐式话权与主叫用户配置为 true 是客户端第 16(a) 步的条件，不移入控制端。
- **尚未建立的结论：**不据此认定实存、留存期限、测位、转发或报告来源。缺少该报告不是这两步规定的拒呼理由。

入口：[组呼 INVITE 带位置报告：控制功能必须记下位置吗？](topics/groups/invite-location-report.md)。

### 加入已有预安排组呼时的紧急与迫近危险状态

- **能回答：**区分已在进行的组呼收到 INVITE 时的用户缓存、告警授权守卫、组状态置位和 TNG2。查 re-INVITE、MESSAGE 的目的方及哪笔 200 触发媒体交互。
- **只到条件或接口：**第 15(f)/(g) 各有来话、组状态和收到应答的条件；迫近危险还要求该组的进行中紧急状态为 false。
- **尚未建立的结论：**不补 false/true 检查的状态快照或互斥规则，不把发给各类成员的消息当作实收、完整媒体或原邀请方应答的证据。

入口：[加入已有预安排组呼：紧急与迫近危险如何改变组状态？](topics/groups/ongoing-group-priority-state.md)。

### 加入已有预安排组呼时的 200、Warning 与 ACK

- **能回答：**控制功能为何回 200 加 123；告警与迫近危险分别满足哪些条件时须带 149；200 和入会通知各发给谁。
- **只到条件或接口：**15(k)/(l) 明写 re-INVITE，条款入口和 15(i) 写 INVITE；只有与上述带 149 的同一 200 匹配的 ACK 才触发 §6.3.3.1.18。
- **尚未建立的结论：**不从 149 推出整个请求失败、INFO 已送达、Warning 头排列或两种请求称谓的统一解释。

入口：[加入已有预安排组呼：200 中的 Warning 123、149 和后续 ACK](topics/groups/ongoing-group-response-warnings.md)。

### 预配置组重组创建与成员通知

- **能回答：**可查客户端创建、O-PF授权与480处理、CF逐NCF请求及响应条件、NCF/T-PF通知和客户端保存归属。
- **只到条件或接口：**在网预配置组重组创建，各角色按实际入口处理；预配置材料是业务前提，不代表CF此次具备处理能力或任一检查已通过。
- **尚未建立的结论：**创建200不证明全员已收到通知或通话已建立；保留全200与非2xx条件边界，不补完整重试、补偿移除、进行中通话合并或安全实现。

入口：[预配置组重组创建：授权、分层响应与成员通知](topics/groups/preconfigured-regroup-creation.md)。

### 预配置重组移除与退归属

- **能回答：**可查用户/O-PF/CF移除入口、group与user分支、NCF/T-PF通知以及终端本地退归属责任。
- **只到条件或接口：**既有group或user regroup按实际类型处理；用户请求和CF自主决定为替代入口，各角色按已识别的实际事件适用，不套group创建专用前提。
- **尚未建立的结论：**200不证明全端清理或媒体释放；保留分类要求与构造字段、T-PF正文类型及响应helper差异，不补完整移除报文或全局越权许可。创建失败补偿另按创建页条件。

入口：[预配置重组移除：用户请求、服务器决定与退归属](topics/groups/preconfigured-regroup-removal.md)。

### 预配置用户重组创建

- **能回答：**可查指定用户名单、O-PF授权与480、CF按T-PF分组及任一200、T-PF条件通知和客户端归属。
- **只到条件或接口：**在网预配置user regroup创建，各角色按实际入口分类；配置前提不代替CF处理能力检查，T-PF逐用户通知保留从已存信息知道尚未收到通知的条件。
- **尚未建立的结论：**不套group regroup全部NCF200门槛；任一T-PF200不证明全员送达或建会，不补超时、补偿、重复通知或密钥实现。

入口：[预配置用户重组创建：指定用户、局部成功与通知](topics/groups/preconfigured-user-regroup-creation.md)。

### 远程改变 selected group

- **能回答：**可查A/B/G身份、请求许可、PF/CF转送、条件归属确认、B选组及结果接收。
- **只到条件或接口：**在网远程选组，各角色按请求、响应或错误事件分别适用；B只在正文列明的归属条件满足或字段不存在时改组选组。归属依匹配p-id的NOTIFY判断。
- **尚未建立的结论：**控制200不证明选组成功，outcome success不证明起呼或媒体。字段存在且false不能当不存在；授权取值、资格helper身份、分类层级及观察依赖顺序差异均保留，不补默认结果或回滚。

入口：[远程改变selected group：按人授权、归属确认与选组结果](topics/groups/remote-selected-group-change.md)。

### MCPTT 组地理区域通知

- **能回答：**查客户端收到组地理区域进出通知后把 200 发给谁、何时发起归属或撤销归属。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §12.1.1.4 的在网客户端收件；按明确的 group-geo-area-ind 值执行 §9.2.1.2，界面提示可选。
- **尚未建立的结论：**通知回执不是归属结果、选组、参呼或释放证据；不含区域判定、服务器构造或 MCData 的同名字段流程。

入口：[进出 MCPTT 组地理区域：通知回执与组归属](topics/groups/group-geographic-area-notification.md)。

### 预建立会话发起广播组呼时，广播标志放在哪里

能回答：MCPTT 通过预建立会话发起预安排广播组呼时，broadcast-ind 是 SIP 消息的直接正文，还是 Refer-To 的一部分？

只到条件或接口：TS 24.379 V19.4.0 §6.2.8.2，Stage 3；MCPTT 用户发起广播组呼，本页只核通过预建立会话发起的预安排组呼。

尚未建立：本页只定位客户端发起时的广播标志，不扩展到整条 REFER 构造、URI 转义或 CF 准入与终端接听。按需发起的标志位置和已核信令步骤见链接。

[预建立会话发起广播组呼时，广播标志放在哪里](topics/groups/broadcast-preestablished-indication-placement.md)

## 身份、注册与配置

[查看本域全部主题](topics-identity.json)

### 身份、注册、令牌与用户配置

- **能回答：**可区分客户端登记、用户认证、SIP注册、服务授权，查令牌刷新、伙伴系统及配置取得/更新的选定边界。
- **只到条件或接口：**配置更新含Stage2信息流，认证/HTTP按对应规范；24.482与33.180的token字段义务差异保留。
- **尚未建立的结论：**未提供完整OIDC/RFC、安全实现或跨版本统一token模板；配置存储确认不证明所有通话即时同步。

入口：[原生客户端认证：注册、授权码与令牌分别做什么](topics/identity/native-authentication.md)；[SIP 注册之后：服务范围、令牌校验与身份绑定](topics/identity/service-authorization.md)；[刷新 access token：不能借刷新扩大授权](topics/identity/token-refresh.md)；[令牌响应字段：两个 Rel19 规范版本不能静默合并](topics/identity/token-response-obligations.md)；[用户配置更新：通知取回与客户端提交](topics/identity/profile-update.md)。

所列入口的来源：3GPP TS 23.280 V19.9.0；3GPP TS24.482 V19.0.0；3GPP TS33.180 V19.4.0。具体Stage、条款及跨源差异以各主题为准。

### MCPTT PUBLISH服务授权与设置

- **能回答：**可查主系统已注册且已有token时，授权加设置PUBLISH的保护、并发上限、身份绑定及客户端/服务器反馈。
- **只到条件或接口：**默认保护与139/140调用层次分别判断；用户上限存在时不再同时取服务上限。绑定先于RFC处理，200先于后续模式/profile/隐式归属处理。
- **尚未建立的结论：**不覆盖完整REGISTER、外部IdM/token校验、配置取得或原子回滚；服务授权不替代具体通话权限、归属或媒体许可。

入口：[MCPTT注册后的服务授权：PUBLISH、身份绑定与设置结果](topics/identity/mcptt-publish-service-authorization.md)。

固定来源及具体条款以主题为准。

### MCPTT服务设置观察

- **能回答：**可查同用户本端或其他客户端的SUBSCRIBE/NOTIFY设置观察、服务器身份检查、变化通知与文档缓存。
- **只到条件或接口：**主系统在网，各角色按实际请求、通知或缓存事件适用；首次读取与既有dialog操作分开，同用户ID不替代认证。
- **尚未建立的结论：**initial0读取、dialog0退订与PUBLISH0撤销不同；无正文与零entity不可合并。RFC4354是外部Informational依赖，仅按所列范围读取，不提供设置修改权限或完整SIP状态机。

入口：[MCPTT 服务设置观察：同用户多客户端的查询与通知](topics/identity/mcptt-service-settings-observation.md)。

## 安全与密钥

[查看本域全部主题](topics-security.json)

### 保护层次与密钥生命周期

- **能回答：**可查组密钥验证、用户切换时材料保存/隔离、私呼与组保护、信令/媒体保护边界。 TS 33.180 V19.4.0 的 KMS 应答另分 HTTP 成功和实际正文：KmsKeyProv 可含零个或多个用户密钥集；有匹配材料才判断签发 KMS、用户 UID 和周期。
- **只到条件或接口：**安全专题说明所列条件下的密钥及保护责任；多发言者安全片段仅解释保护/混音限制，不等于完整多发言者控制。
- **尚未建立的结论：**不提供完整密码编码、KMS部署、擦除算法或所有安全失败映射；取得密钥不代表归属、通话或发流获准。 完整正文为零与正文未见不同；证书、TrK/InK 更新和外层字段不能证实已取得这一用户的密钥集，也不证明客户端验收、储存、启用或媒体成功。

入口：[组密钥下发：收到GMK之前要验证什么](topics/security/group-key-distribution.md)；[UE密钥生命周期：保存、换用户与失效清理](topics/security/ue-key-lifecycle.md)；[在网私呼：PCK 分发完成不等于通话获准](topics/security/private-key-distribution.md)；[多发言者与预配置重组：服务器混音和组密钥前提](topics/security/group-call-media-boundaries.md)；[KMS 应答：怎样判断是否返回这位用户的密钥](topics/security/kms-provisioning.md)。

所列入口的来源：3GPP TS33.180 V19.4.0。具体Stage、条款及跨源差异以各主题为准。

### 离网两用户私呼密钥与保护

- **能回答：**可查普通离网MCPTT/MCVideo私呼的直接UE密钥分发、接收验证及媒体/控制保护材料关系。
- **只到条件或接口：**发现可选；分发、验签、业务应答、媒体许可各有独立入口，不从在线登录/REGISTER推定离网认证步骤。
- **尚未建立的结论：**不覆盖MCData、组GMK、完整呼叫状态机、配置或媒体实现；9.4.4回指差异不据此补齐控制实现。

入口：[离网私呼的密钥分发、验证与保护边界](topics/security/offnetwork-private-key-protection.md)。

固定来源及具体条款以主题为准。

## MCX与LMR互通

[查看本域全部主题](topics-interworking.json)

### MCX与LMR互通

- **能回答：**可查IWF边界、组配置/归属、重组、组呼/私呼、SDS地址映射、话权过滤与位置的信息流。 已辨认 TS 23.283 V19.5.0 IWF-2 组 standalone SDS 媒体应答、MCData server→实际代理 IWF 的处置通知或双向通用处置通知时，可按 §10.8.2.9、§10.8.2.6 或 §10.8.2.3 区分所选参数、通知的两种用户身份和被报告的原事务。 §10.8.9 区分 IWF 代 LMR 发组 SDS 的 group ID、接收 IWF 归属和 IWF-2 两方向身份；§10.8.5 按实际目的地址判服务器何时须向 IWF 路由。 §10.8.2.2 单人 IWF-2 standalone 请求另可查两方向用户 ID、两项必带标识各自的保留值和应用消费条件。 §10.5.2.15/.16 单播 stop/resume 可查两向表述、指定通信与客户端、Source identifier 的媒体复用条件。 §10.5.2.13/.14 区分 IWF 查询的对象、报告的队列位置、同笔实际要求确认及实况话权。 §10.8.8 的 MCData 发起组 SDS 区分控制面与媒体面的接收侧措辞、同组归属，以及可代报和实际转发收件。 §10.8.3/.4 与 §7.4.2 区分客户端和 IWF 的接口、IWF-2 的 SDS 功能子集与信令协议依据。 §10.11.4.2.1/.2 的按需位置查两条步骤 7、本地与跨 IWF 报告、反向步骤 6 及同方向通知的区别。 §10.11.1–.3 的当前发言者位置：MCPTT 与 LMR 发言时各查谁的隐私、常规和可选位置提供对象、实际承载与收件。 §10.5.2.1–.4 区分普通话权的请求优先级、获授时长、可选拒绝原因和实际要求确认。 §10.5.2.8–.11 区分空闲、交还、他人获授与撤销的身份、状态、可选申请权限及确认。 §10.2.1.1–.7 区分通用 IWF 重组申请、临时组通知、撤组通知及各自应答的字段和结果。 §10.2.1.8–.9 核组配置查询的两方向、条件必带字段和 Result 的失败原因，区分反向拉取图的 provision 字面及主动提供。 §10.2.1.10–.13 核 IWF‑1 主动提供的双方向、配置来源和处理结果，以及订阅的主系统方向、可选服务选择器和独立结果。 §10.2.1.14–.15 核 IWF‑1 组配置通知的主系统方向、两个可选项至少带其一及独立通知结果。 §10.3.5.2 步骤 7 与 .3 步骤 5 区分本通话权参与方、后续同组呼叫的至少一人归属条件和按需媒体。 §10.9.1 区分 IWF 可作安全网关、解除 MC 加密时的组密钥义务和转码后的 LMR 保护范围。 §10.2.2.5 已核临时组重组信令的条件拦截、两侧组标识转换和预配置重组的适用边界。 §10.3.7.2.1/.2 已核组成组重组的持续、IWF／MCPTT 客户端的参与终点及客户端停服的可选后果。 §10.3.7.3.1/.2 已核组成组重组取消的发起侧、授权／应答、可选确认及退归属的区别。 §10.3.3.7.2/.3 已核晚加入在两个定义侧的请求、应答、实际加入及话权状态收发。 §10.3.3.8.2/.3 已核预安排互通组呼的原生／IWF 释放腿、两处顺序边界及各端点资源状态。 §10.5.6/.8 已核 MCPTT 侧主控的本地筛选与转交、拒绝的请求对象、占用的归属接收对象及实收边界。 §10.5.5/.7 已核 LMR 主控下的本地拒绝、IWF 三种结果、同组额外占用通知及受话端证据。 §§7.2–7.4 区分 IWF 四个参考点、IWF-4 可选支持及 §10.2.1.1 组管理信息流字面，未把应用面图当部署。 §10.4.1.2/.3 已核 IWF-1 私呼建呼的被叫寻址、请求与应答可选条件、媒体参数和结果边界。 §8.1 区分互通的 MCPTT／MCData 用户组标识、信令与媒体期间可映射及 MC 功能别名映射的条件。 §10.1.2.4/.5 已核 LMR 定义组的显式／隐式消息腿，以及 IWF 应答、取消权限与实际本地归属状态的差别。 §10.1.2.2/.3 已核 MC 定义组的策略缓存、用户／代理状态、取消的可选动作及 GMS/IWF 两条消息腿。 §10.3.6.1–.3 已核取消归属后的单用户组呼退出：区分两种组定义侧、原生与 IWF 腿、实际离开和移除。 §10.1.2.1 已核同组代理归属后的个人请求、重复信令与 IWF 限制；代理未归属时区分个人办理归属与呼叫接纳的必要条件。 §10.3.5.8–.10 已核进行中 chat 的两种加入和回覆盖：分发送／接收、媒体建立方、现有话权状态及可选通知。 §10.3.5.4/.5 已核整通 chat 释放的双向 IWF 消息、可选原生应答、实际加入人数与资源／归属状态。 §10.1.1.1–.5 已核 IWF‑1 双向归属／取消字段、发起者与代理注、逐组结果和仅请求的业务类型。 §10.4.3.1/.2 已核手动私呼的早期结果与可选重试、接受后的两腿应答、图文差异及媒体面事实。 §10.2.2.2/.3 已核 MC 发起时的临时组信息创建、保存和级别条件，两支的各条通知及应答，以及 .3 的 MC service server 可拒绝边界。 §10.4.4.1–.3 已核已建互通私呼的三种释放发起方、结束请求寻址、两处实际应答因果和独立双腿、通知与逐端资源。 §10.3.7.2.1/.2 已核组成组重组的早期配置与安全信息方向、MCPTT 发起的两项订阅、D 与配置来源、两支 server 查组和筛选已归属接收成员。 §10.12.1.1／.2.1–.3 已核透明 LMR 安全消息的四方向、两项身份角色、面向客户端的类型条件、双向前提及内容转发边界。 §10.11.4.2.4.1/.2 已核互通位置取消的两种发起、两支的 LMS 许可检查与 MC 发起支的 IWF 可检查、双编号 7 的独立应答及相应订阅状态。 §10.11.4.2.3.1/.2 已核创建位置订阅的本地与互通腿、两支的 LMS 许可检查与 MC 发起支的 IWF 可检查、应用节点及正向两个 7 的应答差别；反向步骤 6 的图文冲突保留。 §10.1.2.1 已核 LMR 首末成员事件与逐人报告可混用、同组 IWF ID 配置与本次代表归属识别、实际代理归属后的视同及 IWF 自身身份的代表请求。 §10.8.2.4/.5/.7/.8 已核 IWF‑2 组 SDS 请求的方向与面、承载相关表项、两条始发腿的各项保留值约定和四表应用标识条件。 §10.6.1.1–.4 已核紧急与迫近危险 IWF‑1 建呼四表的类别字段、告警与位置项、隐式话权的不同注、同形应答与普通组呼对照。 §10.5.4 已核不能通知旧电台时的请求、仲裁、授予／提示以及 NOTE 3 的双条件授回与当时参与者路由。 §10.5.1 的组呼例编号与分条不一致；按组归属／定义侧和伙伴过滤配置选 §10.5.5–.8，覆盖与私呼另选。 §10.3.3.6 按发话侧区分加密组呼的媒体转发、话权状态与输入／出向保护条件。 §10.17.2.1–.3 已核 IWF ad hoc 组呼建呼的请求应用优先级、主叫别名和位置、双表 LMR 应用专用数据及其独立条件。 §10.5.2.17 的通用双向发言者 ID 更新可独立读表；保留其当前获权者角色、媒体复用条件及与 Floor Taken 的区分。 §10.3.5.1 的 IWF chat 模型适配是可能性；.2/.3 的身份与协议转换只按跨系统并经过 IWF 的信令读。 §10.6.3.1 已核两种迫近危险操作的总则：MCPTT 定义组的全代理与逐归属者、LMR 定义组的 IWF→server 逐已归属 MCPTT 成员。 §3.1 可独立查互通组两侧的成员构成与任一侧定义、一个或多个 LMR 系统的互通关系、IWF 职责及 LMR 用户的术语边界。 §10.1.2.2 前言可独立查 MC 定义互通组重组时已归属成员自动归属临时组，以及适用条件与实际状态的取证区别。 §10.2.2.1 与 .2/.3 的相关首段可查 IWF 的三项对等角色、MC 发起的组成组 GMS 与两条请求的不同内容。 §10.14.1 与 §10.14.3.1 可查 IWF 功能别名的可选特性、支持时用户的三项能力及管理过程的角色寻址用途，不以能力代实际操作。 §10.3.7.1 三条注可查预配置组重组的专用或替代配置来源、IWF 与相关用户档案的要求及两端知悉合适重组的范围。 §10.2.3.1–.5 可查互通组配置的使用方、配置方向与主动提供或拉取的发起方，并区分各示例的主系统、本属、成员和服务中用户档案，及实际送达证据。 §10.15.2.3/.4 可单查 first-to-answer 互通取消的两向信息流、请求双方与应答被叫的必带 ID；不以原呼叫发起侧、抓包缺项或同被叫 ID 代消息类型、配对、实收或清理。 §10.3.1 可查互通组建呼与整通释放按定义侧、实际全员代理或逐人归属的请求粒度；LMR 定义组保留总则的 IWF 目标字面，与预安排建呼已归属者及释放本通参与者的步骤分别读。 §10.3.8.1 可单查预配置用户重组的本属与托管许可；区分参与者本属、实际组托管、发起、某腿拟重组名单和实际归属，不按托管触发 NOTE 2。 Annex A 与 §2 可查 LMR 侧 TETRA、P25 研究和铁路互通的资料入口、同 Release 引用边界及本版发布措辞；不据名单判实际能力或当前发布状态。 §10.6.2.1 与 §10.6.2.3.3/.3.4 可对读 LMR 定义组紧急状态取消的发起方和组呼结束边界。同一例的 IWF 请求与应答反向，同一方向在不同例中可分别是请求或应答；不改写总则的目标字面。 §3.1、§3.2 可查本规范与 TR 21.905 对同一术语或缩写的逐项优先规则，§2 定位 [1]；不判 TR 收录项或其他规范的用法。 §10.15.2.1/.2 可单查已辨认的 IWF First-to-answer 通用建呼请求或应答，不限起呼侧；请求查被叫身份表注，应答读双方必带 ID 和选定媒体项，不从未列 Result 判实际成败。 §4 可查其他 LMR 技术的符合性条件；§6 和 §9 未识别业务关系和功能模型的部署应用，不能据此判具体产品兼容或现场拓扑。
- **只到条件或接口：**TS23.283 V19.5.0 Stage2；IWF前的本地选中不等于最终Granted，互通MCData范围为SDS。
- **尚未建立的结论：**不代表IWF内部实现、LMR协议编码、全部SIP或媒体互通测试；不能直接当原生MCX Stage3消息配方。 SDP answer、请求的回执类型、方向或会话 ID 都不能替代关联原事务的实际处置通知，也不证明终端送达、已读、未收到或全组完成。

入口：[LMR 互通：IWF 的规范边界](topics/interworking/scope.md)；[归属信息流：服务类型与逐组结果](topics/interworking/affiliation-results.md)；[互通私呼释放：发起方与确认次序](topics/interworking/private-release.md)；[互通SDS：地址映射与代理回执](topics/interworking/sds-addressing.md)；[组话权本地过滤：通过预选不等于最终授予](topics/interworking/floor-filtering.md)。

所列入口的来源：3GPP TS 23.283 V19.5.0。具体Stage、条款及跨源差异以各主题为准。

### IWF 预配置重组：陈旧 PTT 的拒绝与补发

- **能回答：**IWF 预配置重组的两种陈旧 PTT：重组进行中呼叫构成组 A，或取消后呼叫实际组 D。查规则不要求日志；判断运行分支须核对实际目标、重组状态、漏收通知及成员条件。
- **只到条件或接口：**§§10.3.7.5.1、10.3.7.6.1 的 D 由 IWF 管理；进行中要求终端已归属 A，取消后只要求是原构成组 A 的成员。呼叫拒绝、补发、确认与实际归属分开核对。
- **尚未建立的结论：**两种拒绝都不表示呼叫建立或授予话权，不补 SIP 状态码；取消确认不证明已退归属、删配置或重组再次拆除。

入口：[预配置重组](topics/interworking/preconfigured-regroup.md#漏收重组通知后按下-ptt)。

### IWF 预配置重组：构成组新归属后加入已有重组

- **能回答：**查 TS 23.283 V19.5.0 Stage 2。「原为成员、尚未归属」且 A 参与进行中的预配置重组，核实本次新归属 A 后，再按两种参与方查加入 D。查规范不需要抓包。
- **只到条件或接口：**比对客户端与 IWF 侧的既有配置和安全条件、A 由哪一侧定义及实际报文方向；客户端确认可选且组播不回，不替代另笔 server→IWF 应答。IWF 侧步骤 5 图写 user、正文写 IWF，均为 server 动作。
- **尚未建立的结论：**组员、配置、请求已发或单笔应答不等于实际 D 归属；用户或 A 的定义侧不决定 D 所有者。D 有进行中呼叫和实际晚加入须另证，不推出 Stage 3 状态码、话权或媒体。

入口：[构成组新归属后的预配置重组](topics/interworking/preconfigured-regroup.md#构成组刚归属怎样加入正在进行的预配置重组)。

### 预配置重组广播：结束后谁发起取消

- **能回答：**查 TS 23.283 V19.5.0 Stage 2 §10.3.4.6：专为本次广播形成临时 D，广播结束后谁发起取消，查规则无需抓包。
- **只到条件或接口：**按 D 托管侧选支。MCPTT 分支查客户端注册、许可、用户成员和图示归属、配置/安全、IWF 实际归属与构成组托管，最后由客户端发起取消；IWF 分支查两客户端和 MCPTT server 所属构成组，最后由 IWF 发起取消。
- **尚未建立的结论：**P 不是 D，结束应答不证明重组撤销生效。子流程框和回指不证明逐跳应答、自动拆除、媒体/配置清除或原生 SIP；普通层级组广播、非广播重组、陈旧 PTT 与已有 D 的补归属各选自己的入口。

入口：[预配置重组广播：结束后谁发起取消](topics/interworking/preconfigured-regroup.md#广播结束后谁发起取消重组)。

### 互通自动私呼：哪一笔应答之后能走到媒体建立？

- **能回答：**TS 23.283 V19.5.0 Stage 2，主叫已选自动；查哪一端报告、哪一笔转发、是否另发请求及媒体建立，不需要先有抓包。
- **只到条件或接口：**MCPTT 主叫看 IWF→server→MCPTT 客户端；LMR 主叫看 MCPTT 客户端→server→IWF。步骤 5/6 是各自匹配应答；接受替代参数可另发，不以旧应答判新尝试。两个步骤 6 的正文回指与步骤 7 的媒体节点分开。
- **尚未建立的结论：**只见别名解析、支持一种媒体类型、参数不变、发送响应或成功码，不足判媒体已建立、首包/收音、已获话权或已释放；不推出 SIP/RTP 细节，不套手动振铃、用户接受或已建释放。

入口：[互通自动私呼](topics/interworking/private-automatic.md)。

### MCPTT 发起、组定义在 LMR：IWF 两向请求怎么对？

- **能回答：**可查 TS 23.283 V19.5.0 Stage 2 中 MCPTT 发起、LMR 定义互通组的两组请求与应答、按归属发送的粒度和主控。查规范无需抓包。
- **只到条件或接口：**看实际发起者、组定义、MCPTT 已归属成员和 IWF 接入授权与身份映射。§10.6.2.2.4 的 MCPTT server→IWF 步骤 3 对 IWF→server 步骤 8；逐已归属 MCPTT 成员的 IWF→server 步骤 4 对反向步骤 7。NOTE 5 不要求步骤 8 等所有逐人应答。组定义在 LMR 则 LMR 主控。
- **尚未建立的结论：**保留 §10.6.2.1 端点字面差异，并仅对照同为 MCPTT 发起但组定义在 MCPTT 的 .2.2（配置前提及 server→IWF 归属粒度不同）。响应名、紧急或隐式话权指示不证明全员建呼、媒体、告警或授话权；不补 LMR 内部、SIP、失败或紧急状态取消。

入口：[MCPTT 发起、组定义在 LMR：IWF 两向请求怎么对？](topics/interworking/emergency-group-setup-mcptt-to-lmr.md)。

### LMR 发起、组也定义在 LMR：谁先发请求，谁回结果？

- **能回答：**查 TS 23.283 V19.5.0 Stage 2 中 LMR 发起、LMR 定义互通组的第一跳 IWF 请求、逐已归属 MCPTT 用户的链及结果。查规则无需抓包。
- **只到条件或接口：**§10.6.2.2.3 以实际发起和组定义、既有归属、IWF 接入和授权、组/用户映射为前提。IWF→MCPTT server 是步骤 1，按已归属 MCPTT 用户发；通过客户端 2/3 后，server→IWF 的 4 按各自 1 配对。LMR 为主控。信令到达和 Result 看同一事务/端点，不需要媒体；判断实际媒体另需证据。
- **尚未建立的结论：**保留图中 4a 在 3b 前及 §10.6.2.1 的端点差异。同组 ID 和相同主叫 ID 不能单独配对应答；一次 Result 不证明全员成功、RTP 或话权。不套 MCPTT 发起的初始双向腿或 NOTE 5；不展全组失败、等待规则、LMR 内部、SIP 或取消。

入口：[LMR 发起、组也定义在 LMR：谁先发请求，谁回结果？](topics/interworking/emergency-group-setup-lmr-to-lmr.md)。

### MCPTT 发起、组也定义在 MCPTT：何时发 IWF 请求，回包能证明什么？

- **能回答：**查 TS 23.283 V19.5.0 Stage 2 中 MCPTT 发起且组也由 MCPTT 定义时，发起端配置、主叫许可、IWF 请求粒度及回包与实际媒体的区别。查规则无需抓包。
- **只到条件或接口：**§10.6.2.2.2 指定紧急组或所选组紧急行为二选一，主叫授权另判。步骤 7 server→IWF 随已有 LMR 代理归属或逐名实际归属发送；IWF→server 应答 8 与发起端应答 10 分开。NOTE 6/8 定时序边界，9 向已归属 MCPTT 成员发请求，11 媒体另证。由 MCPTT 系统主控。
- **尚未建立的结论：**组或主叫相同不等于同笔事务。Result 可拒绝，响应名字或实际单跳收件不能证明下游媒体、全员收件、告警或话权。图示不定全员等待或失败算法；不扩到 LMR 内部、SIP、IWF 优先级实现及紧急状态取消。

入口：[MCPTT 发起、组也定义在 MCPTT：何时发 IWF 请求，回包能证明什么？](topics/interworking/emergency-group-setup-mcptt-to-mcptt.md)。

### LMR 发起、组定义在 MCPTT：原请求和逐人请求怎么区分？

- **能回答：**查 TS 23.283 V19.5.0 Stage 2 的 LMR 发起、MCPTT 定义紧急互通组；能区分主叫归属/授权、原请求和逐人请求。查规则无需抓包。
- **只到条件或接口：**§10.6.2.2.1 步骤 1 IWF→server，由 9 server→IWF 回应。步骤 2 区分主叫个人和 IWF 代理归属，步骤 3 仍查主叫。仅主叫之外有已归属 LMR 用户且收到其逐人归属才走反向请求 7 及应答 8；NOTE 5 定 9 的边界，步骤 10 媒体另证。组定义在 MCPTT 时由 MCPTT 系统主控。
- **尚未建立的结论：**本支不从概述补单代理 7。应答名、同组同主叫、实际单跳收件均不能证明全员成功、媒体或话权。不补 LMR 内部、IWF 优先级动作、失败等待、SIP、整体释放或紧急状态取消。

入口：[LMR 发起、组定义在 MCPTT：原请求和逐人请求怎么区分？](topics/interworking/emergency-group-setup-lmr-to-mcptt.md)。

### 互通组的迫近危险状态怎么取消？谁的应答算数？

- **能回答：**查 TS 23.283 V19.5.0 §10.6.3.4 互通组迫近危险状态的明确取消、MCPTT server 承载动作和三笔信令。仅挂断不会清组状态；查规则无需抓包。
- **只到条件或接口：**组在 MCPTT 内仍处于该状态且支持优先承载；client 1 曾发起，其用户取消授权另核。4 清组状态、5 调承载。6/7 按实际 LMR 归属，与组播不回 ACK 的 8/10、发起端 2/11 分开。6 和 8 在 5 后可换序，11 在 5 后不等 7 或 10；IWF 即使不支持该类组呼也回 7。
- **尚未建立的结论：**同组同取消者不足以匹配逐人成员腿。实际信令收件、组员应用、承载和媒体结果各需证据。不把告警取消、整体释放、晚加入、话权、原生 Stage 3 或 IWF 内部优先级补入本支。

入口：[互通组的迫近危险状态怎么取消？谁的应答算数？](topics/interworking/imminent-peril-group-state-cancel.md)。

### MCPTT 发起迫近危险互通组呼：IWF 可以拒绝吗？位置能给谁？

- **能回答：**查 TS 23.283 V19.5.0 §10.6.3.2 MCPTT 用户起呼、MCPTT 定义互通组的迫近危险建呼与位置传播判断。查规范无需抓包。
- **只到条件或接口：**发起端已配置指定迫近危险组，另一 MCPTT 客户端及至少一名 LMR 用户已归属，IWF 获准且映射已配。主叫起呼许可、对其他 MCPTT 用户和 IWF 的位置披露判断分开。7/8 是 IWF 腿，9 是成员腿；10 在 5 后、11 前并看继续条件。IWF 不支持可拒绝建呼，不搬取消的应答规则。
- **尚未建立的结论：**IWF 表隐式话权 NOTE 的客户端→服务器与表题双向信息流要分读，不从步骤 2 的可选字段推 7。NOTE 7 不保证 IWF 拒绝后成功，实际信令、位置传播、话权和媒体各有证据；不推出 LMR 内部、IWF 优先级或 SIP。

入口：[MCPTT 发起迫近危险互通组呼：IWF 可以拒绝吗？位置能给谁？](topics/interworking/imminent-peril-group-call-mcptt-origin.md)。

### LMR 普通组呼遇到已有迫近危险状态：为什么 IWF 收到不同类型的应答？

- **能回答：**查 TS 23.283 V19.5.0 §10.6.3.3 中 LMR 普通组呼进入已处迫近危险状态的 MCPTT 互通组。查规范无需抓包。
- **只到条件或接口：**IWF 不跟踪该组状态，步骤 1 发普通请求，MCPTT server 在 2 识别已有状态。原 1/5 的回复类型是迫近危险；已归属 MCPTT 3/4 与带额外逐人归属条件的 LMR 3a/4a 分开，组播只免 MCPTT 的 4；6 为媒体，MCPTT 主控。
- **尚未建立的结论：**不可给 5 套普通应答字段或其他分支时序。实际单跳收件不需要媒体也不替代目标收件或媒体。不把普通起呼当新设/取消迫近危险组状态，不补完整 LMR、IWF 优先级、失败行为或 Stage 3。

入口：[LMR 普通组呼遇到已有迫近危险状态：为什么 IWF 收到不同类型的应答？](topics/interworking/imminent-peril-group-call-lmr-origin.md)。

### MCPTT 定义的互通组取消紧急状态：会清告警吗？谁确认？

- **能回答：**查 TS 23.283 V19.5.0 §10.6.2.3.2：MCPTT 用户明确请求取消 MCPTT 定义互通组的进行中紧急状态。只有同一请求另指定，才一并清发起者本人的告警。结束通话不自动清组状态，查规范无需抓包。
- **只到条件或接口：**组有进行中紧急状态，另有 MCPTT 客户端已归属。IWF 已接入并获准互通，组和用户身份映射已配置，发起者另验本组取消权限。步骤 4 清组状态、5 调承载、6/7 是 IWF 腿、8 面向 MCPTT 成员；NOTE 5 说发起端应答 9 可在 4 后按继续呼叫的条件发生。
- **尚未建立的结论：**IWF 请求告警指示可选，响应表无 Result；不能用 IWF 实收或 client 1 应答替全组已应用或媒体结果。只取消告警、不改组状态，不走本支。不套迫近危险取消的 5 后/成员 ACK，也不涵盖 LMR 定义或发起的其他取消、整体释放或 Stage 3。

入口：[MCPTT 定义的互通组取消紧急状态：会清告警吗？谁确认？](topics/interworking/emergency-group-state-cancel-mcptt-origin.md)。

### LMR 用户取消 MCPTT 定义组的紧急状态：谁验权，谁回 IWF？

- **能回答：**查 TS 23.283 V19.5.0 §10.6.2.3.1：LMR 用户发起的是取消 MCPTT 定义互通组现有紧急状态的请求。只有同一请求另指定，才一并清发起者本人的告警。挂断不清组状态，查规范无需抓包。
- **只到条件或接口：**组仍处紧急状态，已有 MCPTT 客户端归属。IWF 已接入并获准互通，且已配置组和用户身份映射；server 另验 LMR 发起者的本组取消权限。1 是 IWF 向 server 请求，步骤 3 清组状态，4 调承载，5 面向成员；6 是 server 回原 IWF 请求，NOTE 4 允许在 3 后发，不固定等 4、5。
- **尚未建立的结论：**紧急告警取消请求即使另带清组状态指示，也查 §10.6.5.1，不走本支。仅凭两项取消目标不能判定请求类型。迫近危险、LMR 定义组、MCPTT 用户发起或整体释放另查。IWF 回执不证明成员实收、LMR 侧结果或媒体停止；不从总则补反向 IWF 请求或逐人扇出。

入口：[LMR 用户取消 MCPTT 定义组的紧急状态：谁验权，谁回 IWF？](topics/interworking/emergency-group-state-cancel-lmr-origin-mcptt-defined.md)。

### LMR 用户取消 LMR 定义组的紧急状态：IWF 回执要等什么？

- **能回答：**查 TS 23.283 V19.5.0 §10.6.2.3.3：LMR 用户对 LMR 定义互通组发起组紧急状态取消请求。挂断不清组状态，需获授权者明确取消。查规范无需抓包。
- **只到条件或接口：**对应 MCPTT 组仍处紧急状态，已有 MCPTT 客户端归属；IWF 已接入并获准互通，组和用户身份映射已配置。步骤 1 IWF 向 server 请求，2 调承载，3 面向已归属成员；4 回原 IWF 请求，NOTE 3 是在 1 后并按继续呼叫条件，不固定等 2、3，也不是无条件应答。
- **尚未建立的结论：**紧急告警取消请求即使另带清组状态指示，也查 §10.6.5.1，不走本支。正文未列验权、清组状态的具体操作或成员 ACK；IWF 回执不证明成员实收、LMR 侧结果或媒体停止。总则逐人说法和 IWF→IWF 字面不改写，不由图单箭头定请求数。MCPTT 发起、组定义在 MCPTT、迫近危险或整体释放另查。

入口：[LMR 用户取消 LMR 定义组的紧急状态：IWF 回执要等什么？](topics/interworking/emergency-group-state-cancel-lmr-origin-lmr-defined.md)。

### MCPTT 用户取消 LMR 定义组的紧急状态：发起端确认等哪一笔？

- **能回答：**查 TS 23.283 V19.5.0 §10.6.2.3.4：MCPTT 用户对 LMR 定义互通组发起的组紧急状态取消请求。挂断不清组状态，需获授权用户明确取消。查规范无需抓包。
- **只到条件或接口：**对应 MCPTT 组仍处紧急状态，另一 MCPTT 客户端已归属；IWF 已接入并获准互通，组和用户身份映射已配置。IWF 的 4 回原 3；server 的 7 回原 2。NOTE 5 是 7 在匹配的 4 后并按继续呼叫条件，不固定等 5、6，不是无条件应答。
- **尚未建立的结论：**紧急告警取消请求即使另带清组状态指示，也查 §10.6.5.2，不走本支。NOTE 3 不展开 IWF 怎样验权或清状态；LMR 可拒绝，但未定失败回包、Result 或成员 ACK。不从 4/7 推 LMR 接受、成员实收或媒体停止，不从总则或单箭头定请求数。LMR 发起、组定义在 MCPTT、迫近危险、整体释放另查。

入口：[MCPTT 用户取消 LMR 定义组的紧急状态：发起端确认等哪一笔？](topics/interworking/emergency-group-state-cancel-mcptt-origin-lmr-defined.md)。

### LMR 用户取消互通紧急告警：两种回执怎样区分？

- **能回答：**查 TS 23.283 V19.5.0 §10.6.5.1：LMR 用户发起互通紧急告警取消，组可定义在 MC 或 LMR。同一告警请求还可附带清组状态，主请求类型不变。查规范无需抓包。
- **只到条件或接口：**LMR 用户此前经 IWF 成功发起告警；步骤 1 仍针对 IWF 曾代表该用户成功送出告警请求的同一组。IWF 已掌握组信息且配置两类身份映射，图中两个 MC service 客户端已归属；LMR 用户显式或隐式归属是可能动作，不是必需。2 回原 1，3 面向已归属成员，NOTE 3 允许 2、3 任一先。5 只回收到的 3，组播呼叫场景不发 5，不跳过 IWF 的 2 或成员处理。
- **尚未建立的结论：**不从附带指示或 IWF 回执推出组状态或本人告警已清、成员收件或全员通知。总表第二个 MCPTT ID 标 O，取消他人时须带该 ID；不是本节的第三方授权。原请求为组状态取消、MC 用户发起的告警取消、原生 Stage 3 另查；不补 LMR 内部、拒绝、重试或固定消息数。

入口：[LMR 用户取消互通紧急告警：两种回执怎样区分？](topics/interworking/emergency-alert-cancel-lmr-origin.md)。

### MC 用户取消互通紧急告警：发起端何时确认，服务器向 IWF 发几条？

- **能回答：**TS 23.283 V19.5.0 §10.6.5.2：MC 用户原请求是互通紧急告警取消。组可定义在 MC 或 LMR；原请求可附清组状态，主请求类型不变。查规范无需抓包。
- **只到条件或接口：**client 1 此前已成功发起告警且仍处紧急状态，client 2 已归属；IWF 已掌握互通组并配置组与用户映射。步骤 2 对原告警组解析组 ID、查成员归属；此场景有已归属成员本属在 IWF，IWF 必须参与。3 回原 2；4/5 是独立 IWF 腿，按实际代理归属一条或 server 实收逐人归属逐条发；NOTE 3 让 3、4 任一先。6/8 为成员腿，组播只省 8。
- **尚未建立的结论：**server 发 3 不保证 client 1 实收或重置；可选指示不证明复制到 IWF 或组态已清。IWF 回 5 或成员回 8 不证明另一边实收、全员应用或媒体状态。不以成员名单猜 IWF 粒度，不补混合、拒绝或重试规则。原请求是组紧急状态取消、LMR 发起告警或者原生 Stage 3 另查。

入口：[MC 用户取消互通紧急告警：发起端何时确认，服务器向 IWF 发几条？](topics/interworking/emergency-alert-cancel-mc-origin.md)。

### LMR 用户发起互通紧急告警：位置不可用怎么报，谁回确认？

- **能回答：**TS 23.283 V19.5.0 §10.6.4.1：LMR 用户发起互通告警，组可定义在 MC 或 LMR。步骤 2 缺位置时要明确指示，不等同位置字段省略。查规范无需抓包。
- **只到条件或接口：**组已在管理服务器定义、两个 MC service 客户端已归属；IWF 已接入并获准互通，掌握组信息并配置组与用户身份映射。步骤 3 另查代表该 LMR 用户的 MC service 用户 ID 对指定组的告警权限。4 回原 IWF 请求 2，5/7 是成员腿。仅 MC 定义组在步骤 8 条件下隐式归属，NOTE 4 最早在 3 后、最迟在 7 后立即；一次代理配置用 IWF ID，不按个人登记。
- **尚未建立的结论：**IWF 总表 Location O 不取消本支缺位置指示；不补编码或推成员侧已有实际位置。确认不保证实际送达、授权结果、组态、用户紧急状态或媒体。只告警且未请求紧急呼叫，不会把组置为进行中紧急状态；同时请求也不证明已建呼。不搬告警取消的组播 ACK、紧急建呼、MC 发起告警或 Stage 3 的规则。

入口：[LMR 用户发起互通紧急告警：位置不可用怎么报，谁回确认？](topics/interworking/emergency-alert-init-lmr-origin.md)。

### MC 用户发起互通紧急告警：发起端、IWF 和成员分别回哪一笔？

- **能回答：**TS 23.283 V19.5.0 §10.6.4.2：MC 用户发起互通紧急告警，组可定义在 MC 或 LMR；发起端位置对 server 不可用时，步骤 5 向 IWF 明确指示，不以可选 Location 缺失代替。查规范无需抓包。
- **只到条件或接口：**组已在管理服务器定义，两个 MC service 客户端已归属；IWF 已接入并获准互通，掌握互通组且配置组与用户映射。步骤 3 解析组并查成员归属及发警者对所指组的告警权限；本场景有已归属成员本属 IWF，IWF 必须参与。4 回 2、6 回 5、9 回各自收到的 7。IWF 实际代理归属发一条，已逐人送归属则经 IWF 发给每名已归属 LMR 成员。
- **尚未建立的结论：**NOTE 3 的 5/7 可任一先，10 仅是 client 1 未归属紧急组时在 3 后的隐式归属；不套 LMR 发起的组定义、代理身份或时限。回执不证明反向实收、授权结果、真实位置、成员通知或组态；只告警且未请求紧急呼叫不置组紧急，同时请求也不证明建呼。组播 ACK 不搬取消例外。

入口：[MC 用户发起互通紧急告警：发起端、IWF 和成员分别回哪一笔？](topics/interworking/emergency-alert-init-mc-origin.md)。

### 互通组广播建呼：哪一侧负责，接收端必须回包吗？

- **能回答：**查 TS 23.283 V19.5.0 Stage 2：MCPTT 用户发起含 IWF 的层级组广播，按广播组定义侧查建呼请求、接收端应答和回主叫。查规范无需抓包。
- **只到条件或接口：**两支都以子组 A 已有非 MCPTT 紧急的 MCPTT 组呼和主叫在另一子组 X 为前提。MCPTT 定义由 server 发步骤 6a/6b，IWF 回执随实际代理或逐人归属；LMR 定义走 3 与反向 5a/5b，接收端 7a/7b 可选。两支分别由 server 回主叫 9 或 8，媒体另证。
- **尚未建立的结论：**不把无回话当无建呼信令、回主叫当全员收件，不由图位置补等待人数、失败/重试、实际媒体或话权。所引既有子组释放不等于本次广播结束或重组；LMR 起呼、LMR 内部、本次释放和原生 SIP 不在本页。

入口：[互通组广播建呼：哪一侧负责，接收端必须回包吗？](topics/interworking/group-broadcast-setup.md)。

### 互通组广播结束：哪一笔释放应答才回到发起端？

- **能回答：**查 TS 23.283 V19.5.0 Stage 2 中已进行的互通层级组广播：发起者结束传输后，哪一笔应答才确认这次广播结束。查规则无需抓包。
- **只到条件或接口：**按广播组定义侧选支。MCPTT 定义支 server 分别发接收端 3a、IWF 3b；5a/5b 回各腿，IWF 按实际代表或逐人归属，另以 6 回发起者。LMR 定义支 server 与 IWF 的 3/4 分别是原发起和反向接收请求；接收端 6 及 server 的 7 后，IWF 的 7a 回原腿并触发 server 给发起端的 8。
- **尚未建立的结论：**图示或某一腿的回执不证明全员收件、LMR 通知、RTP 实际停止或各端资源已清；不猜 6 的全员等待、失败或提前条件，也不拿建呼可选应答替终止。建呼时的旧子组释放、预配置重组撤销、私呼、紧急组状态取消和原生 SIP 均不是本页的过程。

入口：[互通组广播结束：哪一笔释放应答才回到发起端？](topics/interworking/group-broadcast-release.md)。

### 互通私呼已建立：实际控制侧、话权通知和媒体怎么判？

- **能回答：**TS 23.283 V19.5.0 Stage 2：一通已建立、启用话权的互通私呼内，谁转交请求、谁裁决，哪一笔是授予、占用、撤销或拒绝。查规范无需抓包。
- **只到条件或接口：**LMR 实际控制例起初 MCPTT 持有，按 1/2、3/4、5/6 和打断 9/10、拒绝 11/12 读；MCPTT server 控制例起初空闲，Granted 2 与 IWF Taken 3、撤销 8 与经 IWF 授予 9 各按独立 NOTE，可前可后。
- **尚未建立的结论：**不靠发起侧、现在的说话者、拒绝发件人或组归属决定私呼主控。保存 .9 拒绝及媒体 7a 的图文差别；请求、授权、各端实收和实际媒体分开。不补优先级算法、原生 SIP/RTCP、组过滤或整通释放。

入口：[互通私呼已建立：实际控制侧、话权通知和媒体怎么判？](topics/interworking/floor-control-owner.md#已建立的私呼里谁裁决话权)。

### LMR 发言者标识晚到：什么时候更新，谁会收到？

- **能回答：**用 TS 23.283 V19.5.0 Stage 2 查传统模拟 FM 的 LMR 起呼：先报哪个 ID，实际传输开始后才取得发言者标识时，谁通知谁。查规则无需抓包。
- **只到条件或接口：**按实际互通组定义侧，MCPTT 支 7/8 初始、9 得知、10/11/12 更新，8 和 12 分别核其他已归属 LMR 用户以及实际逐人归属。LMR 定义支 6/7 初始、8 得知、9/10 更新，按实际已归属 MCPTT 用户；保存步骤 9 Floor Taken 和 10 回称 Update。
- **尚未建立的结论：**不把标识变化当释放／重授、普通建呼、实体换人、媒体或全组实收；不从初次通知反推后续或只有代理时的更新。晚加入、位置隐私或一般话权另查；不补 LMR 内部、阶段 3、缺失／迟到恢复或媒体映射。

入口：[LMR 发言者标识晚到：什么时候更新，谁会收到？](topics/interworking/late-talker-id.md)。

### IWF 查询功能别名：查谁的别名，还是查别名对应谁？

- **能回答：**IWF 归属用户主动查某 MC service 用户激活的别名，或按一个别名反查对应 MC service ID 及状态。查规范无需抓包。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2：请求者 ID 必选，两个目标字段各可选；MC service server 核权后取结果。匹配的响应中发起者 ID 和 Query result 必选，目标回显可选；发出与实际收件各核。
- **尚未建立的结论：**不以仅有请求者 ID 默认查自己，不补两个目标同现的规则、错误码或最终收件。查询不证明唯一所有权、接管、订阅、用户名/通讯录、用户配置或 SIP/HTTP 编码。

入口：[IWF 查询功能别名：查谁的别名，还是查别名对应谁？](topics/interworking/functional-alias-query.md)。

### IWF 功能别名：激活、停用和逐项结果

- **能回答：**IWF 归属用户激活或停用功能别名时，查请求者 ID、别名列表、服务器核权和逐项回应。查规范无需抓包。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2：激活查配置、冲突、授权和共享限额；停用查 server 已订阅存储、该用户停用权限及本人已激活。步骤 4 的拟变更列表和逐项结果分开；步骤 5 另发给同别名的其他共享对象。
- **尚未建立的结论：**应答不证明整单成功或其他对象实收，可接管不是完成接管；停用表未列状态枚举，不补未激活分支、错误码、超时、跨别名原子性或原生协议。实际接管和查询各另查。

入口：[IWF 功能别名：激活、停用和逐项结果](topics/interworking/functional-alias-activation-deactivation.md)。

### IWF 功能别名接管：应答、旧持有者撤销和共享者通知

- **能回答：**IWF 归属用户已决定接管一个被用别名时，查一笔接管请求、原应答、旧持有者撤销和共享者通知。查规范无需抓包。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2：可接管选项与实际请求不同，server 查授权和冲突。步骤 3 面向旧 MC service client 1，非对照表 server→IWF；5 回本次请求的 accepted/rejected；6/7 各按同一别名和原生用户/IWF 归属用户区分。
- **尚未建立的结论：**未从应答或通知推其他消息实收、网关同实例或唯一/持续持有；不把可接管选项当已接管，不补线上字段、错误码、收件排序或 Stage 3。

入口：[IWF 功能别名接管：应答、旧持有者撤销和共享者通知](topics/interworking/functional-alias-takeover.md)。

### IWF 排队取消：请求者、目标、管理员与确认

- **能回答：**查 IWF 排队取消请求、取消应答、管理员或控制服务器取消通知及通用话权确认各自的用途、身份和字段。查规则无需抓包。
- **只到条件或接口：**限 TS 23.283 V19.5.0 Stage 2 IWF↔MCPTT floor control server；目标列表属于取消请求，原发起者属于应答，管理员身份属于通知，确认只在收到的控制消息实际要求时使用。
- **尚未建立的结论：**不因发送、应答、通知或确认推具体目标已移出队列，也不补 Stage 3 状态/编码。排队位置、占用者释放或撤销、全呼叫释放另查。

入口：[排队取消的三类消息和确认](topics/interworking/floor-signals.md#排队取消的三类消息和确认)。

### MCPTT 发起互通 First-to-answer：怎样看应答、重试与媒体建立？

- **能回答：**MCPTT 用户经 IWF 发起 first-to-answer 时，查被叫范围、授权、IWF 应答、替代参数与媒体建立。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.15.3.1。核前提和同次 3→4→5，再看成功才继续的媒体步骤；失败的替代参数可接受时，客户端可另发新请求，用户可选择结束；不能把旧应答当成功。
- **尚未建立的结论：**不从媒体支持、SDP answer、被叫 ID 或通用取消表推接通、选中谁、清理其他分支、SIP 行为或 LMR 内部传输。

入口：[MCPTT 发起互通 First-to-answer：怎样看应答、重试与媒体建立？](topics/interworking/first-to-answer-mcptt-origin.md)。

### LMR 发起互通 First-to-answer：IWF 何时能按新参数重来？

- **能回答：**LMR 发起互通 first-to-answer，查初始 IWF 请求、被叫接收许可、实际两腿应答和 IWF 重来条件。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2。实际步骤 5 到 IWF 后按返回参数判断：变化且可接受时 IWF 可重从 1；原文分别写不可接受则失败、无变化继续 6，两者重叠时未给优先次序。继续流程不等于媒体已建立。
- **尚未建立的结论：**保留相邻方向开场/图注、重来消息名和话权主体字面。无变化不确认成功，不从通用取消表推出本次实际清理、SIP 或选中候选。 候选名单不证明逐候选发出，本段未定等待时限或超时分支。

入口：[LMR 发起互通 First-to-answer：IWF 何时能按新参数重来？](topics/interworking/first-to-answer-lmr-origin.md)。

### 在网增强状态互通：谁请求分享，哪一侧查 IWF 归属？

- **能回答：**区分 MCData 用户和 IWF 代 LMR 用户向 MCData 组请求分享在网增强状态；查接收者所在 IWF 的归属。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2。两方向 IWF 都是对等 MCData server；核接收 IWF 对同一目标组的实际归属。LMR 起始的 client 1 与接收 2…n 分开；不把接收归属条款外推给发起 IWF。
- **尚未建立的结论：**不推发起 IWF 免归属、实例必同/必异、已接收或逐人送达。TS 23.282 基础过程与预设值仅回指；不套普通 SDS、离网或线级协议。

入口：[在网增强状态互通：谁请求分享，哪一侧查 IWF 归属？](topics/interworking/enhanced-status-on-network.md)。

### MCPTT 按条件发起互通 ad hoc 组呼：谁选人，何时发 IWF 请求？

- **能回答：**MCPTT 主叫按条件找 MCPTT 和 LMR 用户时，由 MCPTT server 定名单；Step 4 后可发 IWF 请求，不等本侧 7a/7b。区分 IWF 应答、主叫应答、成员与媒体。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2。只核 §10.17.3.1 及 IWF-1 请求/应答字段。通知给发起用户为可选；其他获授权且已配置的接收者按 MCPTT 用户迟到加入或离开触发。成员须已确认且已加入；LMR 确认通知不适用。
- **尚未建立的结论：**不套 LMR 发起、显式名单逐用户发送或限时应答。未闭合 LMR 选人/邀请、Step 10 等待或聚合、ID 有效期或原生信令；IWF 成功和通知都不是实际媒体证据。

入口：[MCPTT 按条件发起互通 ad hoc 组呼：谁选人，何时发 IWF 请求？](topics/interworking/adhoc-group-criteria-mcptt-origin.md)。

### LMR 按条件发起互通 ad hoc 组呼：谁选人，IWF 收到哪一步？

- **能回答：**LMR 用户通过 IWF 按条件起呼，MCPTT server 授权并定邀请名单；在同次呼叫中区分 3 返回、8 建呼应答、9 通知和 10 媒体/话权资源。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.17.3.2。IWF 作为 MCPTT client，1/8 的字段仅核 IWF-1；Step 8 Result 与实际 IWF 收件分开。Step 7 被叫响应、Step 9 通知、IWF 收件和 LMR 终端实际状态均需分辨。
- **尚未建立的结论：**不按画图顺序推 Step 8 等齐/无需等待、9 的触发/载荷、逐人加入或媒体到达。TS 23.379 §10.19.3.1.1 仅回指；不套 MCPTT 发起、显式名单超时、释放或原生 SIP。

入口：[LMR 按条件发起互通 ad hoc 组呼：谁选人，IWF 收到哪一步？](topics/interworking/adhoc-group-criteria-lmr-origin.md)。

### MCPTT 按名单发起互通 ad hoc 组呼：逐个回什么，确认超时算谁？

- **能回答：**MCPTT 显式名单建呼：每个 LMR 用户一组 4a/b；区分网关 Result 与 MCPTT 的建呼确认时限和两种通知。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.17.3.5。只有发起者要求确认、必需 MCPTT 在配置时限内没确认齐才读所述继续/放弃、未齐告知。另可列时限内未确认请求的所有 MCPTT 用户；不报告 LMR 用户未确认。该名单脱离前述条件的单独触发未在本节定义。
- **尚未建立的结论：**不从单个 IWF 4b、Step 5/6 发件或图示顺序推全员确认、具体关联键、等待规则、实际接收或媒体。TS 23.379 仅回指，不移植按条件或原生 Stage 3 行为。

入口：[MCPTT 按名单发起互通 ad hoc 组呼：逐个回什么，确认超时算谁？](topics/interworking/adhoc-group-explicit-list-mcptt-origin.md)。

### 互通 ad hoc 组呼如何释放：谁发请求，组何时消失？

- **能回答：**按本次释放从 MC 或 LMR 侧发起分流，区分授权、双向请求、回执、用户通知与实际结束。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.17.3.3/.4；释放应答表只 IWF→server，不套反向 Step 7。只有 MC 侧分支 Step 3 明说临时组消失，不从 LMR Step 9 的资源释放图猜组状态。
- **尚未建立的结论：**不闭合 LMR 触发条件、反向应答字段、TS 23.379 回指、SIP 或完整终端清理；不以应答、通知或单端清理推全组完成。

入口：[互通 ad hoc 组呼如何释放：谁发请求，组何时消失？](topics/interworking/adhoc-group-release.md)。

### 传统 LMR 互通：模拟 FM 和数字常规系统能传什么？

- **能回答：**按实际传统 LMR 类型区分本地组／用户表示、互通可用流程、可能的身份与优先指示，以及模拟与数字常规 E2EE 的差别。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.13.1/.2；模拟 FM LMR 用户与 MC 用户之间不能 E2EE，某些数字常规可支持。可复用紧急流程不证明本地有优先指示；位置和 SDS 只是有限功能。
- **尚未建立的结论：**不由 TIA-603-D、P25 或 Type 99 标签推实际合规或启用；不规定频率/音调/本地用户识别、通知等待或端到端实施。IWF 映射和分段加密不证终端状态。

入口：[传统 LMR 互通：模拟 FM 和数字常规系统能传什么？](topics/interworking/legacy-lmr-capability-boundary.md)。

### 预配置用户重组：MCPTT 与 IWF 怎样建组？

- **能回答：**按实际发起角色与实际新组由谁托管区分预配置用户重组成形；核来源组与新组、用户列表、两次 IWF 方向、可选终端确认与实际归属。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.3.8.1/.2.1/.2.2 与 .3.2.14/.15。请求两种列表只取一个，用户重组取 MCPTT ID list；IWF 发起的列表只列本属 MCPTT 系统的拟重组用户，不是全员名单。只有 MCPTT 发起分支 Step 9 正文写把客户端与 IWF 归属进实际新组。完成后按各自 NOTE2 的显式取消指针。
- **尚未建立的结论：**不由 IWF Result、客户端确认或图的顺序断等待全员、实际收件、个人归属、取消已执行或已建呼；不套组成组／原生 SIP，TS 23.280 是配置指针。

入口：[预配置用户重组：MCPTT 与 IWF 怎样建组？](topics/interworking/preconfigured-user-regroup-formation.md)。

### 预配置用户重组：MCPTT 与 IWF 怎样取消？

- **能回答：**按实际取消起方和 D 的组 ID 分流；查 MCPTT 侧验权、终端通知与可选确认、IWF 两向请求和应答、Step 9 的图文差异。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.3.8.3.1/.2、IWF-1 表 10.3.2.16-1/.17-1。已形成 D 后显式取消；组播取消请求不回该客户端确认。MCPTT 起方的 8 与 IWF 起方的 5 反向，MCPTT 起方的 10 另回 client 1。
- **尚未建立的结论：**不以来源组、呼叫结束、应答发出或收到某条 Result 判本次已取消、各端已收到/确认或各个用户已经退归属。两支未定义全部确认门槛或 SIP 映射，不能裁 Step 9 图文对 IWF 的适用结果。

入口：[预配置用户重组：MCPTT 与 IWF 怎样取消？](topics/interworking/preconfigured-user-regroup-cancellation.md)。

### 互通紧急呼叫：哪一段有紧急优先？

- **能回答：**查紧急私呼到 LMR 的分段优先，或不跟踪组紧急的 LMR 当前发言 UE 与 MCPTT 紧急组发言的不同条件。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.6.2.6/.7。LMR 明确不支持私呼紧急处理才命中该项负规则；组呼的 MCPTT 段看发言和组紧急，LMR 限制看不跟踪组紧急及发言 UE 自态。这两条里，只有私呼条文明列 LTE EPS。
- **尚未建立的结论：**不从另一侧优先、能力/组配置、指示、告警或说话者之外的 UE 状态推出实际抢占、已应用优先、QoS 值或媒体送达；不补其他承载。

入口：[互通紧急呼叫：哪一段有紧急优先？](topics/interworking/emergency-priority-by-segment.md)。

### 互通紧急事件：选哪个组，要不要另发告警？

- **能回答：**按 MCPTT profile 或 IWF/相连 LMR 分选组，区分是否还发告警、目标组配置与实际用户授权。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.6.2.5。IWF 代表映射到 MCPTT 的用户执行的紧急行为须符合所引 TS 23.379。组上发告警需同一实际目标 MC service 组在组管理系统配置告警，执行可用 LMR 和 MCPTT 两侧正确配置或 IWF 运行时处理。
- **尚未建立的结论：**默认组配置、下游组 ID、IWF 互通许可或组启用告警均不证最初选择、用户权限、已发送、组态或分段优先。不填回退、实现字段和协议。

入口：[互通紧急事件：选哪个组，要不要另发告警？](topics/interworking/default-emergency-group-selection.md)。

### LMR 用户不能被抢占时，losing audio 是什么？

- **能回答：**查 LMR 系统里用户不能被抢占时 IWF 对音频的识别，区分 §10.5.4 的新话者通知、旧端继续发与听到的新旧语音。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.6.2.4 回指 §10.5 适于紧急与非紧急。只有满足 §10.5.4 本例的组定义、主控、会话、允许双发和不能通知旧发言者前提才看其步骤；NOTE 2 按配置安排媒体接收者。
- **尚未建立的结论：**不由 losing audio 推已丢包、停止发语音、RTP 字段或实际接收/播放；不因 IWF 方向、Floor Taken 或接收名单猜全员收音、混音、立即授回或媒体优先。

入口：[LMR 用户不能被抢占时，losing audio 是什么？](topics/interworking/losing-audio-classification.md)。

### 互通组更换语音编解码：许可、应答与媒体怎么分？

- **能回答：**查互通组共用 LMR 语音编解码与 IWF 转码的区别，以及更换的四个前提、组许可和请求／应答的角色与必带项。只查规范或一条消息无需整笔往返。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.7.1–.3。server 向所有已归属 MCPTT 客户端发步骤 3；客户端 4 与 server 回 IWF 的 5 不同。后续媒体见步骤 6，首次使用时间不在范围内。
- **尚未建立的结论：**同组 ID、客户端接受、IWF Result 或图的顺序不能证明全员接受、实收、媒体已换或何时首用。未定汇总、超时、回退或 Stage 3 编码。

入口：[互通组更换语音编解码：许可、应答与媒体怎么分？](topics/interworking/codec-reconciliation.md)。

### 预配置组重组被拒绝：谁拒绝，原因回给谁？

- **能回答：**组名单形成请求遭拒时，可按本次由 MCPTT 或 IWF 发起，查权限、拒绝方向、两条所报原因和拒绝表。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.3.7.4.1/.2；MCPTT 发起的 IWF 步骤 5 与客户端步骤 6 各自核，IWF 发起则看 server 查自己托管的组并确定本次所请至少一组已被另一流程重组，以及反向步骤 3。IWF-1 表 10.3.2.18‑1 拒绝含拟形成组 ID D 和 Reject reason。
- **尚未建立的结论：**不由 D 或原因推出配对、具体冲突组、客户端／IWF 实收、以前重组结束或新组建成。不套形成或取消 Result，未核线级映射。

入口：[预配置组重组被拒绝：谁拒绝，原因回给谁？](topics/interworking/preconfigured-group-regroup-rejection.md)。

### IWF 组呼的 join、leave 和 release：用户 ID 指谁？

- **能回答：**区分 IWF‑1 join、leave、非广播 release 的请求与应答及用户 ID 的角色；核相同身份对、字段必带与注释条件。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.3.2.1/.8–.13。Join SDP offer/answer、代理条件、隐式话权及特定 chat 步骤；leave 单用户；release 请求的可选发起者与应答的必带目标。
- **尚未建立的结论：**字段共现、方向、应答名及静态身份不证明本次匹配、实收、话权、组归属、参加或整组释放。不补报文编码、超时或终端程序。

入口：[IWF 组呼的 join、leave 和 release：用户 ID 指谁？](topics/interworking/group-call-operation-elements.md)。

### IWF 私呼振铃与结束：两个用户 ID 分别指谁？

- **能回答：**查 IWF‑1 私呼振铃、结束请求和结束应答；区分原私呼主被叫、应答方及同一身份对下的不同消息。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §10.4.1.1/.4–.6。振铃指示可选且面向主叫；结束请求附加应用数据可选；实际匹配的结束应答只确认对应腿。
- **尚未建立的结论：**不由字段或网关方向推出已接听、应用处理、所有确认已收、资源释放或 SIP/LMR 线级实现。

入口：[IWF 私呼振铃与结束：两个用户 ID 分别指谁？](topics/interworking/private-call-ringing-and-end-elements.md)。

### 互通预安排组呼：哪一端发起，哪条应答才对应？

- **能回答：**按原主叫与组定义侧选四支；辨别原启动、逐用户、原主叫回包和普通 IWF 请求／应答字段。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §§10.3.3.1–.5，结合 .3.1 及 .3.2.1–.3。组归属与实收按分支，图文端点差异保留。
- **尚未建立的结论：**不从信令证明 LMR 内部通知、全员实收、实际话权、加密或媒体；不补 SIP、等待、失败状态机。

入口：[互通预安排组呼：哪一端发起，哪条应答才对应？](topics/interworking/prearranged-group-setup.md)。

### LMR 加密互通：密钥归谁控制，媒体怎么走

- **能回答：**区分私呼、业务组和临时组的密钥机制、组织密钥控制／访问、零或多组 IWF 媒体处理能力，及 LMR 格式媒体的承载端点。
- **只到条件或接口：**TS 23.283 V19.5.0 Stage 2 §5.1(a–f)、§5.2；用户密钥配置／传递内容只在 (f) 所说的部署前提下，§7.4.1 只对照 IWF-1 两端。
- **尚未建立的结论：**不据架构断密钥已可用、组已解密、媒体已收或格式已转换。TS 23.379 仅指针；不补依赖原文、实际密钥处理、算法或线级编码。

入口：[LMR 加密互通：密钥归谁控制，媒体怎么走](topics/interworking/lmr-encrypted-interworking-architecture.md)。

## 位置服务

[查看本域全部主题](topics-location.json)

### MCPTT 位置上报的角色与承载用途

- **能回答：**区分参与功能的配置、索要和收件，与客户端按配置或明确请求上报；查位置在 MBMS 与跨 RAT 接收判断中的用途。
- **只到条件或接口：**是否使用 MBMS 按 §14；LTE MBMS 和 5G MBS 共存时，参与功能使用位置信息中的跨 RAT 信息来判断变化后如何接收业务。
- **尚未建立的结论：**没有具体承载选择算法，不能从位置报告推出已选承载或已经收到业务。LMC 向 LMS 的 HTTP 流程另查。

入口：[MCPTT 位置上报：参与功能和客户端各做什么，位置用在哪里？](topics/location/mcptt-location-reporting-roles-and-bearer-use.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 非紧急小区与跨 RAT 触发

- **能回答：**查任意小区变化、特定 ECGI/NCGI 进出和跨 RAT 空标记；区分直接、两个层次的 anyExt 与报告方向值。
- **只到条件或接口：**限非紧急 MCPTT SIP 位置配置的 CellChange、RatTypeChange 与同版 XML 类型对照。
- **尚未建立的结论：**不将直接 ECGI 次数套给 NR 扩展，不推设备校验、实际报告或方向必带。

入口：[MCPTT SIP 非紧急位置上报：小区变化与跨 RAT 触发](topics/location/mcptt-sip-cell-and-rat-change.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 非紧急 MBMS 服务区与 MBSFN 区域变化触发

- **能回答：**查两个任意变化标记的层级、指定进出与追加区域的写法，以及各自的区域编号范围和 TriggerId。
- **只到条件或接口：**只查非紧急 MCPTT SIP 的两种区域触发配置。
- **尚未建立的结论：**不由区域值或配置推断终端收了几项、报告已发或已到达；不当作 5G MBSFSA 或 HTTP 字段。

入口：[MCPTT SIP 非紧急位置上报：MBMS 服务区与 MBSFN 区域变化](topics/location/mcptt-sip-mbms-service-area-and-mbsfn-change.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 非紧急 5G MBSFSA 变化触发

- **能回答：**查任意变化和指定进出分别放在哪一层、怎样增加指定项，以及区域值和 TriggerId 的写法。
- **只到条件或接口：**只看非紧急 MCPTT SIP 的 5G MBSFSA 触发配置。
- **尚未建立的结论：**不把额外配置项看成新的区域事件，不推设备接收限制、实际报告或 HTTP／紧急字段。

入口：[MCPTT SIP 非紧急位置上报：5G MBSFSA 变化](topics/location/mcptt-sip-5g-mbsfsa-change.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 非紧急跟踪区和 PLMN 变化触发

- **能回答：**查跟踪区、PLMN、5G 跟踪区三类任意变化与指定进出；区别直接容器、5G 扩展、身份内容与 TriggerId。
- **只到条件或接口：**只看非紧急 MCPTT SIP XML 的这三个配置分支。
- **尚未建立的结论：**不从印刷 XSD 推现网标识位宽、设备校验或报告发送，不套用紧急或 HTTP 字段。

入口：[MCPTT SIP 非紧急位置上报：跟踪区和 PLMN 变化](topics/location/mcptt-sip-tracking-area-and-plmn-change.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 非紧急地理区域变化触发

- **能回答：**查任意区域变化、进入和退出的结构，配置区域在哪里定义，非零内外宽度使哪条线生效。
- **只到条件或接口：**只在非紧急 TriggeringCriteria 的地理区域变化项。保留 F.3.3 称可选与 F.3.2 未写 minOccurs 等差异。
- **尚未建立的结论：**不推缺项互通、形状竞争、实际跨界/上报，也不套用紧急配置或 LMS HTTP。

入口：[MCPTT SIP 的非紧急地理区域触发：任意变化、进出和边界宽度](topics/location/mcptt-sip-geographical-area-change.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 位置配置的 XML 结构与 Full/Update

- **能回答：**查 location-info 的命名分支、配置必有的 TriggeringCriteria、ConfigScope 的大小写、替换、追加与删除边界。
- **只到条件或接口：**仅 TS 24.379 V19.4.0 的 SIP 位置 XML；ConfigScope 可省略但未写入 XSD 默认，规则动作按显式取值读。
- **尚未建立的结论：**不补缺省动作、同键合并或覆盖，不将 LMS HTTP 的 FULL/UPDATE 带入这里。

入口：[MCPTT SIP 位置配置：Full 和 Update 分别怎么处理？](topics/location/mcptt-sip-location-configscope.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 紧急位置上报规则的 XML 层级与必填要求

- **能回答：**找普通与紧急触发规则各自的 XML 路径，区分可选的紧急位置信息块及正文与 XSD 的两处出入。
- **只到条件或接口：**仅按 TS 24.379 V19.4.0 的 Configuration；定位紧急触发容器与其声明，不展开触发子项。
- **尚未建立的结论：**各项配置不能证明客户端的紧急状态、实际收件结果或报告发送时间。

入口：[MCPTT SIP 紧急位置上报规则放在哪？正文和 XSD 怎么读？](topics/location/mcptt-sip-emergency-triggering-criteria.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 非紧急自适应位置触发

- **能回答：**查距离的首次发现和复查、时间分支、复位起点、MBS 与 RRC_INACTIVE 条件，并按原文区分参数默认值、字段拼写和两层 TriggerId。
- **只到条件或接口：**只看非紧急 MCPTT SIP 位置配置的自适应规则。
- **尚未建立的结论：**不推完整验证、状态迁移、相同时间的分支仲裁、实际发包与接收。

入口：[MCPTT SIP 非紧急位置上报：自适应时间和距离触发](topics/location/mcptt-sip-adaptive-location-trigger.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 非紧急周期和行进距离触发

- **能回答：**查周期的秒数、行进距离的米数、整数内容和唯一 TriggerId；用直接声明排除错误的同名正整数类型。
- **只到条件或接口：**只到 MCPTT SIP 非紧急位置配置中两个独立可选的直接子元素。
- **尚未建立的结论：**不规定设备怎样处理零或负值，不从配置推出实际发送时刻或距离算法。

入口：[MCPTT SIP 非紧急位置上报：周期和行进距离](topics/location/mcptt-sip-periodic-report-and-travelled-distance.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 非紧急通话与功能别名上报触发

- **能回答：**查组呼、私呼、别名激活和停用各自的触发条件、XML 层级，以及空内容和 TriggerId 要求。
- **只到条件或接口：**仅适用普通 MCPTT SIP 位置配置；不把别名激活与停用合成一个事件。
- **尚未建立的结论：**不能由配置判断具体 SIP 报文、别名操作权限、事件已发生或报告已发。

入口：[MCPTT SIP：哪些通话和功能别名事件可以触发非紧急位置上报？](topics/location/mcptt-sip-non-emergency-call-and-functional-alias-triggers.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 初次登录和收到配置的上报触发

- **能回答：**查两个可选信令事件、必填 TriggerId，分别判初次登录、实际收配置和报告发送。
- **只到条件或接口：**这里只看非紧急 SIP 位置配置的 InitialLogOn 和 LocationConfigurationReceived；采用相符规则且事件发生才判这项触发。
- **尚未建立的结论：**不从 REGISTER/200、业务授权或 LMS 注册推出初次登录，不从配置发出或收到推出即时或实际报告。

入口：[MCPTT SIP 的两个上报触发：初次登录与收到位置配置](topics/location/mcptt-sip-initial-logon-and-configuration-received-triggers.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT 位置配置的业务授权触发和 SIP 收件

- **能回答：**查何时发位置配置，怎样区别 IMS 注册与 MCPTT 业务授权，客户端收到哪些字段才按 ConfigScope 处理并启动计时器。
- **只到条件或接口：**参与功能需要位置且业务授权成功时，才有 §13.1 这条触发；收件看 Accept-Contact、Content-Type 和 Configuration 正文三项。
- **尚未建立的结论：**不从 IMS REGISTER/200 或 LMS HTTP 201 推 SIP 配置已发，不从计时器启动推实际报告；不补默认、合并或 ACK。

入口：[MCPTT 业务授权后何时发位置配置，客户端收到配置后做什么？](topics/location/mcptt-location-configuration-trigger-and-reception.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 参与 MCPTT 功能向目标客户端发位置上报配置

- **能回答：**查 SIP MESSAGE 中目标 PUI、发送方 PSI、接收者 MCPTT ID、可选请求者身份、两个服务头域和两个正文，以及 TriggerId 的复用与发送后保存。
- **只到条件或接口：**参与功能可用此方法配置；采用时按所列必填和可选字段构造，触发条件子元素定义 TriggerId 时才在此处处理该属性。
- **尚未建立的结论：**不从 §13.2.2 推定注册触发、TriggerId 的唯一范围、保存须等成功应答或设备已应用。

入口：[参与功能向 MCPTT 客户端发位置上报配置：四处身份、TriggerId 与保存](topics/location/mcptt-location-reporting-configuration-to-client.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT 客户端构造位置上报配置修改请求

- **能回答：**查客户端的 P-Preferred-Service、Accept-Contact、可选首选身份、请求者服务方 PSI、目标名单及 Configuration。
- **只到条件或接口：**获准的 MC 用户要求替换或修改一个或多个目标配置时，由其客户端构造并发送。名单和配置为两种 MIME 正文；目的地址与名单里的目标 ID 分开。
- **尚未建立的结论：**客户端发出请求不证明业务授权、参与功能已经验权或目标收到新配置。

入口：[MCPTT 客户端怎样发 SIP 位置配置修改请求？](topics/location/mcptt-client-send-location-configuration-change.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 通过 SIP 请求替换或修改 MCPTT 位置上报配置

- **能回答：**查客户端 403/194、缺失 TriggerId 的分配、转发给配置管理方时怎样填写单目标名单和原请求者身份。
- **只到条件或接口：**两种入口均先回 200 再逐目标处理。客户端请求的本地目标验是否准许共享位置；从服务器收请求验是否准许替换或修改上报配置。
- **尚未建立的结论：**不从 200 或转发断言配置已改变，不套用查询位置的 403/193 或 HTTP LMS 的配置规则。

入口：[SIP 请求修改 MCPTT 位置上报配置：谁验权，何时转发？](topics/location/mcptt-location-reporting-configuration-change.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 参与 MCPTT 功能向目标客户端请求位置

- **能回答：**查出站 SIP MESSAGE 的目标客户端 URI、正文的用户 MCPTT ID、两种服务头域和两种 MIME 正文。
- **只到条件或接口：**在参与功能需要目标客户端上报位置时使用。功能别名只是查找用户的办法；查到别名不改写必填身份。
- **尚未建立的结论：**不从这条出站构造规则推断刷新时机、refresh 必填、客户端已收到或已上报。

入口：[参与功能向 MCPTT 客户端索要位置：SIP MESSAGE 的地址、头域和正文](topics/location/mcptt-location-request-to-client.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT 客户端构造位置查询请求

- **能回答：**查客户端的服务头、请求者服务方 PSI、名单或一个已激活别名、RequestId 与可选的刷新和区域过滤。
- **只到条件或接口：**客户端选目标按 §13.3.3.2，接收方的名单 MIME 检查另按 §13.2.3.2；正文写查询 Request，Report 的 XSD 拼法另核。
- **尚未建立的结论：**不以别名绕过收件条件，不替规范补固定过滤 XML 布局、默认、实际刷新或结果。

入口：[MCPTT 客户端怎样发位置查询：目标、RequestId 和可选条件](topics/location/mcptt-client-send-location-query.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 参与 MCPTT 功能接收客户端位置查询

- **能回答：**按顺序查 500、404/141、403/192 和 403/193，区分 200、目标选择和位置共享；查发给目标管理方 PSI 的查询或发给请求者 PUI 的报告。
- **只到条件或接口：**名单或激活别名确定目标后，远端查询副本的名单只列当前目标；本地按被查用户对请求者的授权、位置更新条件和区域过滤决定后续处理。
- **尚未建立的结论：**200 不证明已取得位置。未规定两种目标选择同时出现时的优先级、如何确定远端 PSI、固定刷新或等待时长，亦不据发送断言报告已送达。

入口：[客户端查 MCPTT 位置：何时拒绝、何时转发查询，位置报告发给谁？](topics/location/mcptt-client-location-request.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 参与 MCPTT 功能处理跨服务器位置查询

- **能回答：**查清谁发起查询、200 与逐目标共享许可的先后、何时向目标请求更新、如何按区域筛选，以及返回报告的地址与被查身份。
- **只到条件或接口：**未在资源或拥塞分支拒绝时先回 200；共享许可针对每一对被查用户与请求者。区域不匹配会跳过后续步骤。
- **尚未建立的结论：**200 不证明任何人同意、已取得位置或收到报告；条款未规定固定等待时间、刷新次数、经纬度或超时回退。

入口：[跨服务器查 MCPTT 位置：200 OK 之后，谁的位置可以回给谁？](topics/location/mcptt-cross-server-location-request.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 目标 MCPTT 客户端收到位置查询或命中报告触发

- **能回答：**查入站查询的三个条件、报告发送与计时器重置，以及事件触发时怎样等到期和判断。
- **只到条件或接口：**显式查询需实际收到合规的 Request；事件分支以触发发生、计时器正在运行及到期仍有触发为真为所列条件。
- **尚未建立的结论：**不推计时器未运行时的事件发送规则、报告线格式、新测量或送达。

入口：[MCPTT 客户端何时发位置报告：收到查询还是命中上报条件？](topics/location/mcptt-target-location-request-and-report-trigger.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT 客户端构造并发送位置报告

- **能回答：**查已有其他 SIP 请求时如何附报告、单独 MESSAGE 的配置来源地址和媒体标签、关联标识及计时器；区分按上报配置填写的 F.3 正文和 P-Access-Network-Info 头里可另带的位置信息。
- **只到条件或接口：**有其他用途的请求和没有其他请求是两支；仅同一报告由位置查询触发时按本条抄 RequestID 到 ReportID。
- **尚未建立的结论：**不从字段构造推完整 XML、已测量、已送达或已转发，不替配置未收到补备用地址。

入口：[MCPTT 客户端怎样发位置报告：随其他请求，还是另发 MESSAGE？](topics/location/mcptt-client-send-location-report.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 位置报告中的服务小区、邻区和广播区域

- **能回答：**定位服务小区、可重复的邻区和广播区域，对照明文值、Normal 标记、MbmsSaId 两处写法和 XSD 的内层扩展；核对 SaId 与 MbsfnAreaId 的整数范围，以及 NR5GMbsfsaAreaId 的印刷模式。
- **只到条件或接口：**限 TS 24.379 V19.4.0 的 Report；Normal 只用于无需保密且已包含的无线字段。W3C 附录 F 只用于解释印刷 XSD 的字符串模式。
- **尚未建立的结论：**字段缺省不证明探测结果，外层名称不证明明文；XSD 的匹配结果不决定线上发什么，也不证明接收设备如何处理。

入口：[MCPTT SIP 位置报告里，服务小区、邻区和广播区域各看哪个字段？](topics/location/mcptt-sip-report-current-radio-areas.md)。

所列入口的来源：3GPP TS24.379 V19.4.0；W3C XML Schema Part 2 附录 F（外部正则语法依据）。

### MCPTT SIP 位置报告的方位和速度编码

- **能回答：**定位 Report/CurrentLocation/anyExt 中的可选运动值，分清七字节编码、印刷 XSD 的内层字段和模式、正文的保护条件。
- **只到条件或接口：**限 TS 24.379 V19.4.0 F.3；XML Schema 正则语法只用于读印刷模式。
- **尚未建立的结论：**不解码各速度分量，不能凭局部结构校验推断设备收件或修正报文。

入口：[MCPTT SIP 位置报告里的方位和速度放在哪，怎么读 XSD？](topics/location/mcptt-sip-report-bearing-and-speed.md)。

所列入口的来源：3GPP TS24.379 V19.4.0；W3C XML Schema Part 2 附录 F（外部正则语法依据）。

### MCPTT SIP 位置报告的测量时间、功能别名变化和跨系统切换方向

- **能回答：**从报告中区分测量与收件时间，解释功能别名变化的正文语义和 URI 类型，按四个枚举还原切换方向。
- **只到条件或接口：**限 TS 24.379 V19.4.0 的 SIP 位置 XML，三个字段均为可选项。
- **尚未建立的结论：**条文未给出激活／停用到 URI 的编码规则，也不从字段遗漏认定没有发生变化。

入口：[MCPTT SIP 位置报告：何时测量，哪个别名事件触发，网络从哪切到哪？](topics/location/mcptt-sip-report-measurement-context.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 报告的经纬度、高度与位置不确定度

- **能回答：**判断报告有无坐标、经纬度怎样排列，高度与两种不确定度放在哪里，以及明文和受保护内容属于哪个字段。
- **只到条件或接口：**区分 F.3.3 的正文约束、F.3.2 的 XSD 结构和 TS 23.032 的编码引用。
- **尚未建立的结论：**不把编码整数当度或米，不把 three-bytes 和 threebytes 当作两个可互换的 XML 名称。

入口：[MCPTT SIP 报告一定有经纬度吗？高度和误差放在哪？](topics/location/mcptt-sip-report-current-coordinate.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 参与 MCPTT 功能接收 SIP 位置报告

- **能回答：**区分终端上报验权与服务器报告转给查询者；按事件找两个区域程序，辨清报告标识、报告者和经纬度。
- **只到条件或接口：**客户端获准上报后按需使用。另一服务器来报时，除正文类型和根中有 Report 外，还要同时有 ReportID 属性和 mcptt-reporting-uri 子元素。
- **尚未建立的结论：**通用 XSD 通过不代表转发条件齐备。不能从 Report 推出带有坐标、已保存或请求端实收；不从报告者 URI 推出转发目的。

入口：[参与 MCPTT 功能收到位置报告：何时验权，何时转给请求端？](topics/location/mcptt-report-reception.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### 参与 MCPTT 功能移除出站 SIP 请求的位置正文

- **能回答：**哪两种身份条件可择一满足，哪两个 Accept-Contact 标签必须同时出现，以及含哪类元素的位置正文须从出站请求移除。
- **只到条件或接口：**P-Asserted-Identity 分支看“不关联本 PF 服务的用户”，mcptt-info 正文分支看“由本 PF 服务”。两项择一后，仍须满足标签和位置正文条件。
- **尚未建立的结论：**仅有 Report 不能触发本条。这里没有规定拒绝 SIP 请求、返回状态码或未命中时默认保留正文。

入口：[参与 MCPTT 功能什么时候必须从出站 SIP 请求中移除位置正文？](topics/location/mcptt-outgoing-location-body-removal.md)。

所列入口的来源：3GPP TS24.379 V19.4.0。

### MCPTT SIP 位置 XML 的未知项与宽松校验

- **能回答：**区分接收方怎样对待未知项、XSD 的命名空间和位置约束，以及已知日期时间或必填属性出错的情况。
- **只到条件或接口：**限 TS 24.379 V19.4.0 Annex F.3；W3C XML Schema Part 1 §3.10 只用来解释通配符。
- **尚未建立的结论：**不以忽略未知项替代 XML 语法和已知字段校验，不以 XSD 对照推出设备接受、SIP 状态或转发。

入口：[MCPTT SIP 位置 XML：接收方怎样处理未知元素和属性？](topics/location/mcptt-sip-location-unknown-xml.md)。

所列入口的来源：3GPP TS24.379 V19.4.0；W3C XML Schema Part 1 §3.10（外部 XSD 通配符依据）。

### 位置采集、订阅与历史

- **能回答：**可查配置触发/按需采集、按当前归属用户的订阅、通知、取消及恢复报告后的历史补报。
- **只到条件或接口：**相关采集、订阅和历史流程限TS23.280 V19.9.0所列单MC系统Stage2场景；报告可用信息不保证新测量或精度，位置传播权限单独判断。
- **尚未建立的结论：**不覆盖完整定位算法、配置IE/Stage3编码、历史容量/保留/删除策略或每次移动都被记录的保证。

入口：[位置采集：配置触发与按需上报](topics/location/report-acquisition.md)；[位置订阅：动态组目标、通知与取消](topics/location/subscription-lifecycle.md)；[恢复位置上报后：历史补报与取消](topics/location/history-recovery.md)；[位置：传播权限与保护要求](topics/location/privacy.md)。

所列入口的来源：3GPP TS 22.280 V19.7.0；3GPP TS 23.280 V19.9.0。具体Stage、条款及跨源差异以各主题为准。

### LMS 是独立服务，还是 MC 业务服务器的一部分？

- **能回答：**可查 LMS 与 LMC、MC 业务服务器、另一 LMS、CMS 和 IWF 的逻辑分工、五个参考点及 KMS 在图文中的区别。可区分网络实体发起位置查询、LMC 登记，以及同一 LMS 内换实例。 可查配置、索要报告、一次性或订阅位置通知四种回调的 307/308 及本次 Location 的含义。
- **只到条件或接口：**限 TS 24.283 V19.3.0 §§5–6 的所列图、角色及操作表。CSC-24 接 CMS，但本文不定义该参考点所用协议。KMS/CMS 按需交互，HTTP-1/2/3 为未在应用平面图列出的控制面参考点名。另一个 LMS 是 CSC-22 的对端；§§7.1.10、7.2.10 限同一 LMS 内另一服务实例。 两套 API 的同一 LMS 重定向都包含通知／回调；附录分别列出重定向与该笔回调的成功应答。
- **尚未建立的结论：**不由功能图、域名变化、重定向码或调用者名称认定物理部署、是否已登记或授权、某次交互、位置实收、其他规范正文或各操作的协议用途。 不由 Location 改写原回调地址，也不推定自动跟随、凭据转交、实际收件或新的接收方角色。

入口：[LMS 是独立服务，还是 MC 业务服务器的一部分？](topics/location/lms-functional-architecture.md)。

### V19.10.1：配置从哪来，初次注册何时触发上报

- **能回答：**区分 TS 23.280 V19.10.1 Stage 2 的配置下发、终端上报触发及相关参考点。可判断主系统 SIP 注册成功是不是发配置的证据。
- **只到条件或接口：**限 TS 23.280 V19.10.1 Stage 2。单 MC 系统内，LMS 提供初始规则或更新；走消息分支则 LMS 发给 LMC，可单播或用 MBMS 组消息。适用用户档已经包含这份配置时不用另发。适用规则确实配置了初次注册或收到配置，且同一 LMC 的对应事件实际发生，才按该事件上报 LMS 指定且可取得的信息。实际 SIP 层注册由信令 UA 向 SIP 核心做；可选第三方注册是对 MC 业务服务器。CSC‑14 的 LMC/LMS 用 HTTP‑1/HTTP‑2 参考点；CSC‑15 的 LMS 与业务服务器之间仅组动态数据订阅/通知用 SIP‑2，其他信令用 HTTP‑1/HTTP‑2。参考点名称不是 HTTP 版本，也不排除条款所列 MBMS 组配置。
- **尚未建立的结论：**不把初次注册命名为 IMS SIP、LMS HTTP 登记或 MC 业务授权，也不把它当作自动推配置触发。只见 SIP 注册、LMS 发出配置或某个状态码，不证明目标实收、上报、HTTP 登记、配置时限或 Stage 3 方法。没有把 V19.9.0 原有采集或订阅换版。

入口：[位置报告与组目标：SIP 注册与位置配置边界](topics/location/reporting.md)。

### LMS HTTP 注册与配置回调

- **能回答：**可查同一 LMC 的 LMS_Reporting 注册资源创建、配置通知方向和收件证据。 同页可查重启、失去 LMS 业务授权或出厂重置时 MCLOC client ID 是否保留；查规范无需抓包。 同页可查初次登录和配置收件两个 signallingEvent 如何作为上报触发，以及如何识别触发项的 ID 和删除。 还可查 configScope 当前的 FULL、UPDATE 与 A.2 的未来扩展字符串。
- **只到条件或接口：**限 TS 24.283 V19.3.0 Stage 3。注册看实际同一 LMC→LMS 注册集合 POST（/lms-reporting/v1/registrations）的匹配 201 Location。发送看 LMS 实际另发独立的 ConfigurationNotify POST，目的为已注册 LMC 的 locationConfigUri，正文为 LocationConfiguration。收件看这笔回调的实际匹配 LMC 204，或该 LMC 实收这份配置的独立证据。已能独立核实回调不要求同一份日志含此前的 201。 §4.3.2：同 LMC 首次使用分配；获授权、无授权且 UE 开机、关机或重新上电时保留；出厂重置 NOTE 不保留。ID 是实例，不是注册资源 URI 或 MC 业务身份。 按生效配置和紧急／非紧急状态选择事件；定义 triggerId 的子项已有有效值要复用，否则分配新的唯一值。移除旧项需应用 FULL，UPDATE 省略不是删除。 configScope 可选，不指定默认；匹配字符串形状不是已有配置动作，复用 triggerId 也不是合并规则。
- **尚未建立的结论：**LMS 可在注册成功分支发起配置通知，条款不规定每次必推、首次下发期限或两事务到达顺序。发送不确认收件；匹配回调 204 不证明配置已执行或已报位置。IMS REGISTER、其他事务的 201/204、配置 GET 的 200 不替代回调。不把本笔 HTTP 注册、配置回调映射为另版 Stage 2 上报事件，也不以此闭合续期／注销、订阅或报告上送。 不用实例同值确认授权、旧注册存续或实际网络操作；不从 UE 规则推网络实体保存、从报告格式推注册字段通用前缀、UUID 版本或拒绝码。 不以 SIP／LMS 注册、配置出站或 204 代事件和采用证据；不推本次回调新加入的触发必然在该次收件求值，也不由孤立 ID 推网络发送、失败重试或固定时限。 不给未知字符串定固定响应、回退或动作，不从类型校验判整份报文有效、实际已采用或解决同名项冲突。

入口：[LMS 注册与位置配置回调：201 和 204 各确认什么？](topics/location/lms-registration-configuration.md)。

### LMS 两类 API：HTTP 版本、JSON 正文与自定义头

- **能回答：**可查 LMS_Reporting 与 LMS_Information 的共同 HTTP/2 要求、规定正文的 JSON 内容类型及必选／可选自定义头的支持区别。
- **只到条件或接口：**限 TS 24.283 V19.3.0 §§7.1.2、7.2.2。v1 是 API 版本，HTTP-1/2/3 是参考点名；JSON 仅针对本规范定义的 HTTP 正文，按具体操作判是否有正文。
- **尚未建立的结论：**不要求无正文消息补 JSON 或头，不把必选头的支持解释为每条消息必发送，也不补引用规范的字段清单、外部错误类型、兼容回退或实况协议。

入口：[LMS 两类 API：HTTP 版本、JSON 正文与自定义头](topics/location/lms-registration-configuration.md#lms-两类-api-用哪个-http-版本)。

### LMS 两类 API：特性协商与通用 HTTP 错误

- **能回答：**查 TS 24.283 V19.3.0 Stage 3：LMS_Reporting、LMS_Information 都没有本版特性号或值，空本地应用错误表不免通用 HTTP 错误。查规则无需抓包。
- **只到条件或接口：**§7.1.7/.8、§7.2.7/.8：通用机制与本服务已定义项分开；通用错误按实际 HTTP 方法及引用表的必选状态码判定。注册 POST 的令牌失败 401、订阅 POST 的目标全空 403 Warning 按独立操作条件解释。
- **尚未建立的结论：**不另造 0、空串、第三 API、每方法全量码表、统一 Warning、错误正文或重试；不据空表判断设备能力、认证或实际下游。§7.1.7.1 名与所在 LMS_Reporting 的差异不能单独改适用范围。

入口：[LMS 两类 API：特性协商与通用 HTTP 错误](topics/location/lms-registration-configuration.md#lms-特性协商与空错误表)。

### LMS 两类 API：TLS、认证身份与服务器 PSI 名单

- **能回答：**查两套 LMS API 的 LMC 发送要求、LMS 如何确定认证身份、认证和授权所引规范，以及获准的 MC 业务服务器名单记录什么。
- **只到条件或接口：**TS 24.283 V19.3.0 §§7.1.9、7.2.9。TLS 一句的主语是 LMC；LMS 处理请求时确定发送者，授权时用这一认证身份。
- **尚未建立的结论：**TLS 已建、名称已知或 PSI 在名单里均不能证明这笔请求获准。两条安全小节没给名单匹配或失败应答，也没确定 IWF 和另一 LMS 是否在同一名单中。

入口：[LMS 两类 API：TLS、认证身份与服务器 PSI 名单](topics/location/lms-registration-configuration.md#lms-怎样识别-http-请求的发送者)。

### LMS_Information 订阅创建与通知收件

- **能回答：**查 TS 24.283 V19.3.0 Stage 3 的 LMS_Information 订阅创建、发通知和收件。查规范无需已有抓包。 创建授权还可分别查 401、两种 403 Warning 与 201；先核是集合 POST，不因相同 Warning 路由到个别订阅 PUT。
- **只到条件或接口：**实际创建看同一 LMC→LMS 订阅集合 POST 对应的 LMS 201 Location。判断实际通知时，另查 LMS→该订阅方 LMC 的 LocationInfoNotify HTTP POST；目标按正文和表核对该订阅请求的 locationNotificationUri（A.3 另有差异），LocationNotification 的 subscriptionID 因订阅通知时必带，并要和本订阅相符。收件看该 LMC 实收这笔通知，或该 LMC 对这笔 POST 的实际匹配收件应答。不要求同一份记录也有历史创建的 201；同用户、同 URI、只有出站、中间节点状态或不同事务的 201/204 不证明这次实收。匹配的错误响应不是收件确认。 §6.3.2.4.2 的应答写 201，表 7.2.5.2.3.1-2 和 Annex A.3 写 204；A.3 订阅回调表达式引用 subscriptionResponseUri，正文、回调表和请求 schema 给 locationNotificationUri，同一 schema 未定义前一字段。不设别名或 URI 回退，也不要求实现接受两个成功码。 POST 入口检查身份凭据、目标数组是否三类全空、配置是否准许订阅；通过后才创建。201 发出后另按一次性流程 §6.3.2.2.2 步骤 6–11 解析和授权逐目标，发起者查目标与目标分享分开。
- **尚未建立的结论：**创建不证明后续仍有效、通知已发或已收；收件不证明应用使用、显示或新测量，也不证明 LMS 收到 LMC 的应答。不套 Stage 2、LMS_Reporting 注册/配置、SIP 组动态订阅、一次性查询或终端上报；不闭合更新、取消或到期竞态。 非空目标后来被过滤不等于入口全空；不从 201、断言身份头或 schema 的字段存在检查推实际位置、全部授权或网络回程。不借一次性流程的 refresh。

入口：[位置订阅的 201，和位置通知的收件应答有什么区别？](topics/location/lms-subscription-notification.md)。

### 同一个别位置订阅：更新、取消与到期

- **能回答：**查 TS 24.283 V19.3.0 Stage 3 的 LMS_Information 同一个别订阅的更新、取消和到期。问规范不必先有抓包。
- **只到条件或接口：**判断实际事务时，核同一个别订阅 ID/资源、LMC→LMS 的 PUT 或 DELETE 和同一笔实际 LMS 应答，不从同名用户、通知 URI 或孤立状态码推断。PUT 是完整 LocationSubscriptionRequest 替换，不是只送 expTime/PATCH；流程和表回 204，A.3 另列带 LocationSubscriptionRequest 的 200。具体 401/403 只按已核实的更新拒绝条件读。DELETE 先核身份和权限；获准后找不到资源 404，找到删除后 204，不给未获准设固定状态码。反复发通知的界线只按生效 expTime 或 LMS 实收退订消息；实收与获准删除不是同一事实。 §7.2.3.4.2 单数 /subscription/{subscriptionID}、A.3 复数 /subscriptions/{subscriptionId} 及创建表 Locationn / lms-location-information 与流程/API 的 Location、lms-information 要分别读。DELETE 表 n/a M 1 与 A.3 无 requestBody 并存；不猜别名、拼接、回退、兼容码或载荷。
- **尚未建立的结论：**实际匹配 PUT/DELETE 应答不证明 GET 读回、业务进展、以后通知已送或实际端点实收。迟到不证明界线后发；不判并发/拒绝退订的排空、物理删除或其他订阅、注册、终端上报已停。不要用 Stage 2、LMS_Reporting、位置回调或另一订阅的结果代替。

入口：[同一订阅已创建：更新、取消和到期](topics/location/lms-subscription-notification.md)。

### 向 LMS 查一次位置：201 之后，谁的位置到了请求端？

- **能回答：**LMC 向 LMS 一次性 POST /requests。查操作、目标许可、返回位置或新测量的规则无需抓包。 可区分一次性查询的历史选项、目标上游报告的历史明细及状态、请求端实际收到的通知类型。
- **只到条件或接口：**匹配创建 201 仅证请求资源；实际到达看同一次查询发给请求端 LMC 的独立通知和目标条目。仅 refresh=true 明触发另向目标 LMC 要报告，测量时刻要另核。 A.3 的请求端 MCUserLocation.locationInfo 引用 LocationInfo，不是包含历史明细和摘要的 MCUELocation；未给后两项的通知映射。
- **尚未建立的结论：**不把组名单当作当前归属，不从缺席目标推出拒绝、末条通知或新测量；不把重复订阅、LMS_Reporting 或 IWF Stage 2 当作一次性查询。 不从通知条目数判历史已转送、完整或新测；不凭字段未声明判历史不存在或禁止扩展。

入口：[一次性查询](topics/location/lms-one-time-location-request.md)。

### 向 LMS 上报位置：收到 201，能确认到哪一步？

- **能回答：**TS 24.283 V19.3.0 Stage 3。查 LMC 正式向 LMS 发布位置的路径、触发、鉴权和结果，不需要先有抓包。 该页也查 adaptiveTrigger 的两次距离判断、计时分支及适用的 RRC_INACTIVE 变体。 还可区分发布报告里的服务小区、检测到的邻区和配置的小区进出触发。 可查任意跨 RAT 变化的上报触发，以及可选字段 interRatType 的四个已定义方向。 还能区分 MBMS 服务区、MBSFN 区和 5G MBS 频率选择区的报告字段及对应触发。 PLMN 与跟踪区：分别查任意变化对象、指定进入或退出名单，按变化时的状态和实际方向判断，不把 Tac 字面或位置报告 ID 当进出证据。 独立 travelledDistance 另有内层整数米值及触发 ID，不借 adaptiveTrigger 的距离基准与比较规则；最短间隔（整数秒）不是定期报告周期；触发、发送和接受分别看。 定期 periodicReport：查两层对象、整数秒周期与触发 ID；周期不等于最短间隔，不证明每周期实际发布或被 LMS 接受。 地理围栏：按实进实出、两套字段拼法和 geoAreas 形状引用读取；报告位置或根层 ID 不证明本项跨界、发送或接受。 功能别名信令触发：激活、停用对象与实际状态变化分别查；报告根别名 URI 和触发 ID 不是同一类证据。 非紧急组呼与私呼：分别查实际呼叫类别和 MC UE 当时生效的状态分支，不从晚报状态、呼叫建立消息或报告触发 ID 补实际通话。
- **只到条件或接口：**事件分支看计时器和到期时仍为真的触发；索要报告看 LMC 实收。另核同一 /locationreports POST 的实际 LMS 应答。实例 ID 不是认证身份，发布 201 不等于另一笔索要报告的回包。 组合触发需已适用；以最近发报告时所在位置为参照，初查超过门槛、延时复查至少达门槛。未按距离发时按上次报告起算三个时间参数。变体同时要求 RRC_INACTIVE 和实际接收 MBS。 小区触发核真实变化、同一 LMC 当时的生效配置、对应 MC UE 在变化发生时的紧急或非紧急状态；指定进出另核方向和对应类型的名单。 判断跨 RAT 触发看同一 LMC 在切换时的生效规则及实际变化；解读方向须知道两端的制式与传输方式。 读报告的区域与配置的进出规则分开；按同一 LMC 当时的状态、实际变化和方向查适用项。
- **尚未建立的结论：**报告 201 是成功提交；不以它确认持久化、实际转送、应用使用或新测量。区分创建 Location 字面、307/308 重定向和回调地址；不规定未运行计时器分支、重试去重或发布后到达其他 LMC。 adaptiveTrigger 参数不替代 minimumReportInterval 的事件发布检查；不推最短等待/复查的竞争、缺省启用整个触发、报告已发送/送达/接受或有新测量。 不能从后续报告发送时的 reportType 倒推变化时的终端状态；只有服务小区样本、邻区列表或匹配触发 ID 时，不据此确认真实进出、已发布或 LMS 已接纳。 不把跨 RAT 事件等同于有对应的命名方向，也不把 A.2 的扩展字符串当成本版新增值。 单个区域值或选择项不证明进出、媒体收件或该次报告获接纳。保留 MBMS 服务区字段的印刷和 A.2 类型差异，不定兼容规则。

入口：[LMC 发布位置报告](topics/location/lms-location-report-publish.md)。

### LMS 注册续期与注销：哪次更新赶在到期前？

- **能回答：**TS 24.283 V19.3.0 Stage 3，LMS_Reporting 个别 LMC 注册。查完整 PUT、到期与 DELETE 的规则无需抓包。 §4.2 另区分其他 MC 业务全退出、注册到期和按本地策略与配置延续以查找遗失终端。
- **只到条件或接口：**实际核同一注册与生效 expTime、LMS 是否截止前收到成功更新、返回的更新结果和该笔应答。PUT 先查资源再验令牌；DELETE 先验身份和注销权限再查资源。 “其他业务全退出”只说明可自动结束，不能单凭一项退出或一次 SIP 注销判断；找回终端的条款不改变到期前无成功续期就须隐式注销的规则。
- **尚未建立的结论：**出站、终端晚收、孤立 2xx/4xx 和缺日志均不能单独定连续有效或已注销；不建立晚到复活、竞争调度、配置回调排空、实际数据清除或订阅状态。 不从概要定本地默认策略、延续时长、免续期或实际资源仍有效。

入口：[LMS 个别注册维护](topics/location/lms-registration-maintenance.md)。

### LMS 改另一用户的位置配置：怎么知道改动到了哪一步？

- **能回答：**查 TS 24.283 V19.3.0 Stage 3 请求改另一用户配置的 HTTP 方法、接收方、许可和应答边界，无需先有抓包。
- **只到条件或接口：**POST /lms-information/v1/configrequest 的入站 mcServiceId 指目标 B。LMC 凭全部适用 Bearer 令牌识别 A，任何一项校验失败回 401 停止；过程 200 在目标许可之前。获准成功才按策略生成另笔 ConfigurationNotify，正文识别发起方 A，发送到 B 已注册 LMC 的 locationConfigUri。匹配的目标回调 204 或实际收件证据仅确认收件。
- **尚未建立的结论：**保留过程 200、API/附录 201、响应体、网络发起方与 history 字段差异。不从请求应答、收件或孤立事件判断目标已执行、已报告或续期。该接口未定义临时到期、取消恢复、多终端分配或完整网络方响应，不借 Stage 2 覆盖/取消流程或注册/订阅 expTime 补入。

入口：[LMS 改另一用户的位置配置：怎么知道改动到了哪一步？](topics/location/lms-target-configuration-change.md)。

### LMS 向目标 LMC 要位置：这笔回调拿到了报告吗？

- **能回答：**查 TS 24.283 V19.3.0 Stage 3 的 LMS→已注册目标 LMC 位置报告请求，含地址、请求双方身份、可选历史与回调应答判断。不用先有抓包。 还可查历史明细请求的时间范围、测量条目、存量摘要与 A.2 结构。 同页也查索要坐标时键的出现与真假／空值、以及报告是否确含坐标。 还可查航向与速度的请求选择项、本次报告和历史事件的取值位置，以及查询通知的独立证据。 同页查坐标请求能否指定精度、报告里水平与垂直精度分别如何取值。 同页查 LTE／NR 的服务小区和邻区选择项及报告字段。
- **只到条件或接口：**LMS 可以自行发起，POST 目标登记的 locationRequestUri，正文 LocationRequest。requestedMcServiceId 是被要求上报的用户，从 LMC 发起时 requestingMcServiceId 指发起者。看 LMS 实收实际匹配 200 和 MCUELocation 正文；印刷表写 204，只确认请求收件。 历史条目读对应事件的 locTimestamp 和 locationData。请求起点取严格更新，终点取严格更早；摘要的 storedReports 和最早／最新已存时刻不是实际条目，也不是请求界线。 coordinate 的键出现才按该字段选择；false/null 不等于省略。实际对上目标应答及报告内容，选 currentCoordinate 分支应有地理坐标数据；小区数据、历史坐标和当前测量分开。 bearingAndSpeed 的请求键出现表示索要；报告选查 currentCoordinate 内实际的值。本次报告和历史事件各有自己的 locTimestamp，另外收到的通知则按目标条目的 locationInfo 查。 精度读同一坐标对象的对应轴，可选 Accuracy 以米计；coordinate 选择坐标，不指定精度门槛。 四个小区选择键按出现判，报告的服务小区标识与邻区列表分开；邻区请求键少 h，报告键有 h。
- **尚未建立的结论：**保留请求者文字、历史字段及 200/204 差别。出站或孤立码不确认报告；收件不保证重置计时器、独立发布、新测量、全部历史、LMS 存储或通知查询者。不套用上游 /requests、配置回调、设备能力或另一事务的状态码。 A.2 的直接数组与印刷表的 locationHistoryEvent 包装、事件与摘要基数分别读；不以摘要、缺字段或 204 推取回完整历史、清缓冲、独立发布或上游交付。 不因请求、状态码或不完整捕获证明已取得坐标，也不从字段推请求或分享许可、GPS、精度或新测量。保留同版坐标/精度名和 OpenAPI 约束写法，不补其引用的坐标结构。 不从选择项、空值、历史另一条或其他事务填补本次结果，不从缺字段推出静止或固定应答，不解释 TS 29.572 类型内部编码。 缺轴不补默认值，不拿高度、小数位数、其他报告或通知补精度，不规定印刷拼法的兼容规则。 不认两种拼法互换，不由请求、空列表、邻区值、另一笔应答或单个样本推服务小区、能力或切换。

入口：[LMS 向目标 LMC 要位置：这笔回调拿到了报告吗？](topics/location/lms-location-report-request.md)。

### LMC 怎样主动拉取自己的位置配置？

- **能回答：**查 TS 24.283 V19.3.0 Stage 3 LMC 怎样主动 GET 自己的位置配置，含地址、业务授权、应答和到达证据。查规则不用抓包。
- **只到条件或接口：**LMC 可以按需向 LMS 的 /lms-reporting/v1/configurations 发 GET，不等推送，不指定目标 ID 或 GET 正文；需要 LMS 注册背景及本操作的全部适用 Bearer 和业务授权。获准回匹配 200 及一份适用 LocationConfiguration；未获业务授权回 401，要确认取到配置须另核发起端实收正文。
- **尚未建立的结论：**保留一般 MCLOC client ID 要求与 GET 未指定专用位置、资源及响应说明误写、共享字段同版差异。不由 200、出站或重定向断言最新配置、已保存并生效、推送或跨用户更新成功。不定无配置错误、GET 网络方等价入口或并发时序。

入口：[LMC 怎样主动拉取自己的位置配置？](topics/location/lms-own-configuration-request.md)。

## 网络策略与QoS

[查看本域全部主题](topics-network-policy.json)

### EPS/5GS QoS与MCPTT用途

- **能回答：**可区分QFI/5QI/ARP、GBR通知，及MCPTT语音和MCPTT-4/9的5QI65与SIP-1的69；按部署选择SIP core或服务器资源模型。
- **只到条件或接口：**MCPTT用途固定TS23.289 V19.7.0 Stage2；服务器模型区分客户端/锚点参数，客户端确认早于资源请求与分配结果。
- **尚未建立的结论：**通用N5 Stage3授权输入与结果另列，仍未建立MCX实际接口绑定、完整可运行N5/Rx/N33请求、PCC到QFI/包过滤器及UPF执行链或语音质量验收；不保证与23.501 V19.8.0等快照的组合互通。

入口：[5GS QoS：QFI、5QI 与 ARP 分别决定什么](topics/network-policy/5gs-qos-model.md)；[GBR 无法保障时：通知不等于立即释放](topics/network-policy/5gs-notification-control.md)；[MCPTT 语音进 5GS：语音 QoS 与 SIP 信令的边界](topics/network-policy/mcptt-5gs-voice-qos-scope.md)；[MCPTT 服务器请求单播资源：端点与完成证据](topics/network-policy/mcptt-5gs-server-resource-request.md)。

所列入口的来源：3GPP TS 23.289 V19.7.0；3GPP TS 23.501 V19.8.0。具体Stage、条款及跨源差异以各主题为准。

### 通用N5：AF上下文与资源结果

- **能回答：**可查IP类型PDU会话的AF上下文创建、UE地址及绑定输入、媒体组件/流过滤器、应用标识优先关系、服务拒绝，以及201、订阅、成功/失败资源通知和204的不同证据。
- **只到条件或接口：**固定TS29.514 V19.5.0 Stage3，AF已获使用服务授权，限普通单播、单接入和所列基本创建/通知。成功通知只覆盖所报告流；正常通知204是接收确认，不把所有不可接受POST都强制解释为204。
- **尚未建立的结论：**不等于MCX已绑定该API；完整安全、schema、过滤语法、session binding、PCC/SMF执行及UPF转发未建立。未验证MCX SDP到全部字段、PCC到QFI/包过滤器的完整链；201、资源通知均不能证明业务权限、话权或媒体交付，失败也不等于全会话释放。

入口：[N5授权请求：应用、媒体和流如何区分](topics/network-policy/n5-af-session-input.md)；[N5授权结果：201与资源分配通知分别证明什么](topics/network-policy/n5-authorization-result-boundary.md)。

所列入口的来源：3GPP TS 29.514 V19.5.0。具体Stage、条款及跨源差异以各主题为准。

### 通用 N5：已有 AF 会话的更新与终止

- **能回答：**可查 PATCH 修改媒体与门控、会话级订阅全量替换和移除、更新拒绝，以及 POST 删除、PCF terminate 通知和条件资源清理请求。
- **只到条件或接口：**固定 TS 29.514 V19.5.0 的普通 IP、单播、单接入及已有上下文；更新页要求支持 PatchCorrection。200/204、终止确认、上下文删除和 PCC/SMF 清理分别判断。
- **尚未建立的结论：**Retry-After 正文与表格强度差异不裁决；完整 schema、RFC 合并语义、全部错误/特性和下游执行未建立。通用 API 不证明 MCX 媒体绑定、QFI 映射、UPF 已执行或媒体已停。

入口：[N5 会话更新：媒体变更、订阅替换与生效证据](topics/network-policy/n5-session-update.md)；[N5 会话终止：删除请求、PCF 通知与资源清理](topics/network-policy/n5-session-termination.md)。

所列入口的来源：3GPP TS 29.514 V19.5.0。具体Stage、条款及跨源差异以各主题为准。

### MCData预建立共享：支持、绑定与执行

- **能回答：**可区分SIP-core与直接Rx路径、逐流Resource-Share应答、ResShare特性交集、IP-CAN绑定和方向共享键，并判断AAA、停止共享及AF终止的有限证据。
- **只到条件或接口：**MCData限普通在网SDS预建立用途；Rx限所列AF/PCRF语境，P-CSCF规则不直接套给PF。注册UE绑定不替代IP-CAN绑定，支持共享不证明独立媒体资源。
- **尚未建立的结论：**24.229的头语法/映射/触发、29.212/213的共享执行和完整绑定未闭合；不提供完整共享实现、N5/5GS适配或媒体交付保证。

入口：[MCData 预建立共享资源：SIP 支持、Rx 绑定与完成证据](topics/network-policy/mcdata-preestablished-resource-sharing-boundary.md)。

所列入口的来源：3GPP TS24.282 V19.7.0；3GPP TS 29.214 V19.3.0。具体Stage、条款及跨源差异以各主题为准。

### N5：GBR目标变化与流范围

- **能回答：**可区分QOS_NOTIF订阅、PCF获知目标不再保证或恢复保证后的报告，以及qncReports和Flows内两层省略范围。
- **只到条件或接口：**固定TS29.514 V19.5.0普通IP、单播、单接入；恢复是GBR目标又可保证，不是资源分配结果。无MediaComponentVersioning时省略flows才按全会话解释；Flows项省略fNums仅该组件全部流。
- **尚未建立的结论：**不覆盖方向、替代QoS、内容版本或完整QoS测量、SMF检测执行链。204只确认通知，PATCH可选；不证明QFI绑定、MCX媒体恢复或交付。

入口：[N5 GBR 目标通知：不再保证、恢复保证与受影响流](topics/network-policy/n5-gbr-qos-notification.md)。

所列入口的来源：3GPP TS 29.514 V19.5.0。具体Stage、条款及边界以主题为准。

## SIP路由

[查看本域全部主题](topics-signalling.json)

### SIP注册器与对话路由

- **能回答：**可区分注册器寻找/绑定责任与RFC3261的对话标识、remote target和route set。
- **只到条件或接口：**注册器模型是TS23.280 V19.9.0 Stage2；对话规则为RFC基线，RFC本身没有3GPP Release。
- **尚未建立的结论：**不覆盖完整MCX SIP profile、事务匹配、连接复用、负载均衡亲和、故障切换或注册状态复制。

入口：[SIP 路由：寻找注册器与保存用户绑定](topics/signalling/registrar-routing.md)；[SIP 对话内请求：标识、目标与路由集](topics/signalling/dialog-routing.md)。

所列入口的来源：3GPP TS 23.280 V19.9.0；IETF RFC 3261（June 2002）。具体Stage、条款及跨源差异以各主题为准。

## 紧急与优先状态

[查看本域全部主题](topics-emergency.json)

### 紧急状态、告警与优先变更

- **能回答：**可区分Stage1紧急状态要求与MCPTT/MCData/MCVideo已覆盖的升级、本人取消、告警和服务器结果。
- **只到条件或接口：**业务、对象与入口分别适用；紧急优先级取消不是BYE，200、Warning149、INFO、ACK也不是同一结果。
- **尚未建立的结论：**不把一种业务的组/私呼规则移到另一种；取消授权FFS、错引和部分状态路径仍保留，不代表完整紧急媒体、远程取消或所有优先模式已覆盖。

入口：[紧急告警、状态与组通信](topics/emergency/alert-state.md)；[已有私呼升级紧急：呼叫与告警的不同结果](topics/emergency/private-upgrade.md)；[紧急私呼取消：降级、告警与失败恢复](topics/emergency/private-downgrade.md)；[私聊 SDS 紧急取消：权限未决说明与部分接受结果](topics/mcdata/private-emergency-server-cancellation.md)；[私呼本人取消：通话、告警与用户状态分开处理](topics/mcvideo/private-emergency-client-cancellation.md)。

所列入口的来源：3GPP TS 22.280 V19.7.0；3GPP TS24.281 V19.3.0；3GPP TS24.282 V19.7.0；3GPP TS24.379 V19.4.0。具体Stage、条款及跨源差异以各主题为准。

### 已建MCPTT组呼取消紧急状态

- **能回答：**可查普通按需预安排已建组呼取消in-progress emergency的客户端、PF、CF责任，许可/拒绝及本人、他人或不取消告警的替代分支。
- **只到条件或接口：**固定24.379 V19.4.0 Stage3，各角色和事件独立；响应、下游通知与用户告警状态不是单一全局成功。
- **尚未建立的结论：**不覆盖私呼、chat、广播、预建立、离网或完整组状态机；不是Stage1要求的直接实现证明，也不是退出或释放通话。

入口：[通话中取消组紧急状态：授权、拒绝与告警结果](topics/emergency/group-inprogress-cancel.md)。

固定来源及具体条款以主题为准。

### 已建MCPTT组呼升级紧急状态

- **能回答：**可查普通已建按需预安排组呼升级紧急的客户端/PF/CF权限、组状态与alert字段，以及响应、INFO和失败反馈。
- **只到条件或接口：**各角色按独立事件与状态检查；客户端许可、CF许可与告警成功不合并为全局前提。
- **尚未建立的结论：**不覆盖初始紧急起呼、chat/广播/预建立/离网或完整组状态机；不与私呼、Stage1或组取消拼成必经链。

入口：[已有组呼升级紧急：权限、组状态与告警反馈](topics/emergency/group-inprogress-upgrade.md)。

固定来源及具体条款以主题为准。

### 独立 MCPTT 组紧急告警

- **能回答：**可查 DedicatedGroup 独立告警的客户端许可与目标、PF 绑定检查、CF 独立授权与通知，以及 MEA 响应和成员提示的证据边界。
- **只到条件或接口：**主系统在网、目标非 ad hoc 既有组无正在进行的通话，发起者已归属；各角色权限及事件独立适用，不把原请求 2xx、CF 接收指示和全员接收混为一项结果。
- **尚未建立的结论：**不覆盖 UseCurrentlySelectedGroup 的构造缺项、隐式归属、取消、跨系统或完整 SIP/保护/失败恢复；独立指示的身份回指差异保留，不推导组呼建立或用户已读。

入口：[独立组紧急告警：MESSAGE 发起、分发与确认边界](topics/emergency/standalone-group-alert.md)。

### 独立 MESSAGE 取消 MCPTT 组告警

- **能回答：**可查本人或指定他人告警取消的请求字段、PF 身份检查、CF 实际分派与指定缓存清理，以及请求者和通知接收者的状态条件。
- **只到条件或接口：**各角色分别进入；CF 的明确取消分支要求组已有 ongoing 通话且存在未结告警，客户端与接收者不共同继承这两个守卫。仅取消告警，不附带 emergency-ind=false 的组状态取消。
- **尚未建立的结论：**无通话纯告警取消的 CF caller 未闭合，不能由客户端可发起就跳入 helper；取消授权回指、通知收件人范围和接收指示身份差异保留，不证明全组同步、通话释放或完整互通。

入口：[独立 MESSAGE 取消组告警：本人、他人与结果条件](topics/emergency/standalone-alert-cancellation.md)。

### 已有组呼的迫近危险请求与反馈

- **能回答：**可查已有按需预安排组呼的客户端许可及MIG/MIGC、PF转送、CF实际分派与状态动作，以及发起端响应/INFO和参与端更新。
- **只到条件或接口：**在网按需预安排既有组呼，各角色按实际事件读取；升级与取消分别适用，客户端许可不替代CF许可，组emergency=false仅用于明确列出的分派守卫。
- **尚未建立的结论：**不套初始建会、独立告警或通话释放；保留CF许可回指、取消helper入口及失败false反馈缺口。INFO200不受状态转换的MIGC守卫限制，也不证明原请求获准或全员一致。

入口：[已有组呼的迫近危险请求：升级、取消与状态反馈](topics/emergency/group-imminent-request-feedback.md)。

### 未在通话的预安排组：客户端取消迫近危险状态

- **能回答：**查发起许可回指、MESSAGE 地址及身份字段、发起端 MIG 3/1/2，以及通知端的正文条件、状态更新与回 200。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §10.1.6 的无通话在网状态取消；发起和收通知分开。
- **尚未建立的结论：**不将 6.2.8.1.A 替成其他条款，不补缺省授权、SIP 超时、服务端程序或全员同步。

入口：[没有进行中的组呼，MCPTT 客户端怎样取消组迫近危险状态？](topics/emergency/group-imminent-state-cancel-without-call-client.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 未在通话的组：发起和终接参与功能处理迫近危险取消

- **能回答：**按命名入口分清 PAI 的主叫 PUI、正文的组身份或目标 MCPTT ID，查身份失败、发送字段和两笔响应。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §10.1.6.3 两个 PF；每角色按实际来话和对应本侧请求的实际响应进入。
- **尚未建立的结论：**不推拒绝后仍转送、CF 决策、全员接收、通话释放或另一个响应事务成功。

入口：[无组呼时取消迫近危险状态：发起 PF 和终接 PF 怎样分工？](topics/emergency/group-imminent-state-cancel-without-call-pf.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### 未在通话的组：控制功能取消迫近危险状态

- **能回答：**查 CF 的 ICSI 门槛、两个许可回指、置组状态和清触发者缓存、为归属成员发通知和处理不同响应。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §10.1.6.4.1.1 和所列局部 helper；命名条件、许可、继续处理和实际下游响应分别读取。
- **尚未建立的结论：**不补节号、全员送达、状态同步、呼叫释放、错误聚合或回滚。

入口：[无组呼时取消迫近危险状态：控制功能何时拒绝、给谁发通知？](topics/emergency/group-imminent-state-cancel-without-call-cf.md)。

所列入口的来源：3GPP TS 24.379 V19.4.0。

### MCPTT 紧急告警区域通知

- **能回答：**查客户端什么时候发起紧急告警、退出后为何不清除已设置状态、200 回给谁。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §12.1.1.6 的在网客户端收件；进入且用户未处于紧急状态才必须调用告警发起流程。指定 MIME 和标记值只约束第 1 项。
- **尚未建立的结论：**不以区域通知的 200 证明告警成功，不由退出触发告警取消或无通话组状态取消。未展开区域判定、服务器构造与完整告警流程。

入口：[进出 MCPTT 紧急告警区域：何时发告警，离开会不会清状态](topics/emergency/emergency-alert-area-notification.md)。

### MCPTT 未结紧急告警补通知

- **能回答：**查新归属或恢复覆盖时，CF 对哪个关联组检查未结告警和无通话条件，以及通知里的原发起者、目标用户与组身份。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §12.1.3.4 的在网 CF。以 CF 实际收到通知为入口；归属侧调用不替代本条的发送条件。
- **尚未建立的结论：**不推断恢复覆盖的检测和通知机制、完整路由发现、旧位置回放、终端送达或缓存清除。

入口：[MCPTT 紧急告警补通知：新归属或恢复覆盖后 CF 何时发送？](topics/emergency/late-emergency-alert-notification.md)。

### MCPTT 客户端发起临时组紧急告警

- **能回答：**查哪项用户权限决定能否发起、服务 PF 的 PSI 与正文组 ID 怎样区分、发起端怎样编码参与者条件和位置，以及响应改变哪一个状态。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §12.1A.1.1 的在网客户端。只有当前为 AH-MEA 2 时，本条才要求收到 2xx 转到 AH-MEA 3。
- **尚未建立的结论：**不把 2xx 当成成员收件、成组或通话接通；不从失败转换推断清除整体紧急状态，不补服务器分发、取消或超时规则。

入口：[MCPTT 临时组紧急告警：客户端怎样发，2xx 改哪一个状态？](topics/emergency/adhoc-group-alert-origination.md)。

### MCPTT 客户端撤销临时组紧急告警

- **能回答：**谁有权请求撤销、代撤如何区分原告警用户与本次客户端，以及什么结果会让客户端清除告警和整体紧急状态。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §12.1A.1.2；分清收到的独立 MESSAGE 和本请求的 SIP 错误响应，按各自前态、字段及关联条件解释。
- **尚未建立的结论：**不把 2xx 当成撤销成功，不把错误正文显式 false 当成没有该元素，不擅自等同原文两种待撤销状态名；不从代撤请求推断本用户的最终状态。

入口：[MCPTT 临时组紧急告警：谁能撤销，什么消息才会改变客户端状态？](topics/emergency/adhoc-group-alert-cancellation.md)。

### MCPTT 客户端收到临时组紧急告警或撤销通知

- **能回答：**客户端宜显示什么，如何选择显示的原发起者，何时必须置为 AH-MEA 1，以及 200 (OK) 回给谁。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §12.1A.1.3 的指定通知。状态转换须为撤销通知，且 originated-by 中的 MCPTT ID 等于接收用户的 ID。
- **尚未建立的结论：**显示可用的备用字段不是清状态的条件。200 (OK) 不是已读，也不是其他撤销请求的处理结果；本条不规定清整体紧急状态或服务器如何选收件人。

入口：[MCPTT 临时组告警通知：客户端显示谁，何时清自己的告警？](topics/emergency/adhoc-group-alert-notification-client.md)。

### MCPTT 客户端修改临时组告警的参与者条件

- **能回答：**修改请求的目的地、组身份与请求类型写法，位置是否必带，以及客户端从哪条消息存回来的组身份和条件。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §12.1A.1.5–§12.1A.1.6。发送与接收各按自己的触发事件；收到 PF 发来的指定 MESSAGE 才适用本条的保存要求。
- **尚未建立的结论：**存的是条件，不是最终成员名单；本页不规定服务端授权、转发或重算，不用 SIP 200 (OK) 推断条件已被所有对端应用。

入口：[MCPTT 临时组告警：客户端怎样修改参与者条件，从哪条消息存结果？](topics/emergency/adhoc-group-alert-participant-criteria-client.md)。

### MCPTT 参与功能转发临时组告警条件修改

- **能回答：**PF 怎样查申请人的身份和权限、何时可改条件、怎样按目标用户绑定送回修改结果，以及哪个 404 还需要 Warning 141。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §12.1A.2.7–§12.1A.2.8；§6.3.2.2.11 只交代发给终端的目标地址和断言身份。
- **尚未建立的结论：**不增补未获修改权限的拒绝码；去程事务成功不代表成员名单变化或结果送达，回程不照搬去程错误处理。

入口：[MCPTT 临时组告警：PF 怎样转发参与者条件修改，两个方向的 404 有何区别？](topics/emergency/adhoc-group-alert-participant-criteria-pf.md)。

### MCPTT 控制功能处理临时组告警条件修改

- **能回答：**CF 怎样拒绝或选人，原修改事务 200 与缓存、结果 MESSAGE 的先后，以及结果里用户、组、PF 身份如何区分。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §12.1A.3.7；§6.3.3.1.20 限结果构造，§12.1A.3.3/.4 只标引用入口。
- **尚未建立的结论：**不证明所有告警已送达，不替规范规定返回条件的值来源或补齐 MESSAGE 与下层 INVITE 回指，不套用 §12.1A.3.6。

入口：[MCPTT 临时组告警：CF 修改参与者条件，200 和结果 MESSAGE 各确认什么？](topics/emergency/adhoc-group-alert-participant-criteria-cf.md)。

### 临时组告警：PF 发起成员变化通知

- **能回答：**条件不变、符合用户有增减时，PF 如何组包并更新所存名单，CF 怎样区分 403/187、403/195 与 200，以及这条通知为何不能证明成员或终端告警状态已改变。
- **只到条件或接口：**§12.1A.2.6/.3.6 分别引用 §17.3.5.2.1 和 §17.4.5.2.1；保留所引组呼程序中的会话、字段和手动参与历史条件。
- **尚未建立的结论：**不从独立告警推断有进行中的组呼，不把 req-type 自动视作 resp-type；区别于客户端主动修改参与者条件。

入口：[MCPTT 临时组告警：符合条件的用户变了，PF 怎样通知 CF？](topics/emergency/adhoc-group-alert-pf-membership-change.md)。

### 临时组告警：CF 的变化通知、回执与名单权限

- **能回答：**谁收到 true 或 false，CF 缓存哪两份名单，哪些用户获准接收名单，以及名单从哪条 SIP MESSAGE 取得。
- **只到条件或接口：**限 TS 24.379 V19.4.0 §12.1A.3.3；按 §6.3.3.1.11/.23 构造告警，按 §6.3.3.1.13.10/.24 判定名单接收权限并构造名单 MESSAGE。
- **尚未建立的结论：**不以 SIP 2xx 证明用户确认，不补全回执等待和重发，也不补造 §12.1A.3.4 的条件取值步骤；不把告警通知当组呼成员操作。

入口：[MCPTT 临时组告警：谁收到变化通知，谁能看名单？](topics/emergency/adhoc-group-alert-ongoing-notifications.md)。

### 临时组告警：确定参与者和停止确定

- **能回答：**CF 何时可本地选人、何时向 PF 查询；撤销获准后 CF/PF 如何停止确定，组缓存何时另清。
- **只到条件或接口：**§12.1A.2.4/.2.5、§12.1A.3.4/.3.5 引用组呼的确定或停止过程；§12.1A.3.1、.3.2、.3.7 仅跟到相关调用点。
- **尚未建立的结论：**不要求先建组呼或查询全网 PF，不改写 SIP INVITE 回指；查询 200 不是名单，停止 200 不表示组呼结束。

入口：[MCPTT 临时组告警：谁确定参与者，撤警时停什么？](topics/emergency/adhoc-group-alert-participant-determination.md)。

### 临时组告警：发起及终接 PF 转发

- **能回答：**两边怎样查身份和找到下一跳，哪边的 404 要带 Warning 141，正文哪些复制或改写，以及两个方向收到 2xx 的区别。
- **只到条件或接口：**TS 24.379 V19.4.0 §12.1A.2.1/.2.2；§6.3.2.2.11/.9 只作发往终端的构造依赖。
- **尚未建立的结论：**不以位置正文为 200 前提，不补齐终接位置类型或已复制安全字段的处理，不从事务应答推定发起者收件结果或全组送达。

入口：[MCPTT 临时组告警：PF 怎样转给 CF，又怎样找到接收终端？](topics/emergency/adhoc-group-alert-pf-forwarding.md)。

### 临时组告警：终接 PF 转发送达报告

- **能回答：**能区分以 PF PSI 为目的地址的报告请求、正文中的绑定查询键、缺绑定的 404，以及报告发往哪个客户端。
- **只到条件或接口：**TS 24.379 V19.4.0 §12.1A.2.3。转发按本条复制联系人选择头及正文；出站 2xx 的处理仅引用 TS 24.229。
- **尚未建立的结论：**第 4(b) 项的入站请求行与开头和第 2 项不能直接对应；不替标准选取修正字段，不把转发或事务响应当作全组收件或已读。

入口：[临时组紧急告警：PF 怎样把送达报告转给原发起客户端？](topics/emergency/adhoc-group-alert-delivery-report-pf.md)。

### 临时组紧急告警：CF 发起准入与两类回执

- **能回答：**能区分资源拥塞、Accept-Contact 403、发起未授权的 403、false 转撤销，以及获授权后的临时组身份、200、缓存与独立收件通知。
- **只到条件或接口：**TS 24.379 V19.4.0 §12.1A.3.1；授权和收件通知各有同版构造条款。参与者确定、撤销和持续增减仅跟到调用入口。
- **尚未建立的结论：**不把收件通知解释成全员送达，不把第 5(b)(i) 项的入站 INVITE 改成 MESSAGE，也不补写有效组身份的接受判据。

入口：[临时组紧急告警：CF 何时允许发起，200 和收件通知各带什么？](topics/emergency/adhoc-group-alert-initial-authorization-cf.md)。

### 临时组紧急告警：CF 撤销、收件与缓存

- **能回答：**能区分两种 403、请求人取消权限、按人清未决告警、逐成员撤销通知、原请求 200、独立收件 MESSAGE 和组缓存条件。
- **只到条件或接口：**TS 24.379 V19.4.0 §12.1A.3.2；授权与两类出站 MESSAGE 构造有同版引用；原请求 200 按 TS 24.229。停止确定仅指向 §12.1A.3.5 入口。
- **尚未建立的结论：**不以原事务 200 或业务收件证明全组收到，不把清某人的未决告警当作清组缓存或结束通话。

入口：[临时组紧急告警撤销：CF 查谁的权限、清谁的告警、回几条消息？](topics/emergency/adhoc-group-alert-cancellation-cf.md)。

### MCPTT 离网组紧急告警：首发与 TFE2 重发

- **能回答：**能查 E1 的两个许可、存组与状态、发告警入 E2，及 E2 的 TFE2 到期怎样按已存组重发并继续计时。
- **只到条件或接口：**TS 24.379 V19.4.0 §12.2.3.1–.2；消息表和 MONP 传输为同版引用。位置以有请求为前提且可选。
- **尚未建立的结论：**不以发出消息证明远端收到，不覆盖终接 TFE1、取消或计时器参数，不把计时上限当重发次数上限。

入口：[MCPTT 离网组紧急告警：何时首发，TFE2 到期重发哪一组？](topics/emergency/offnetwork-group-alert-origination-and-retransmission.md)。

### MCPTT 离网组紧急告警：终接确认与 TFE1 刷新

- **能回答：**按收到的发起用户 ID 是否已在名单分支；查 ACK 的三个身份、位置、TFE1 启动或重启和本机状态。
- **只到条件或接口：**TS 24.379 V19.4.0 §12.2.3.3–.4；关联入站位置可选、ACK 格式与 MONP 发送。
- **尚未建立的结论：**不补缺位置默认处理，不把已存分支没有 ACK 步骤写成通用禁令，不覆盖取消和 TFE1 到期。

入口：[MCPTT 离网组紧急告警：什么时候回 ACK，什么时候只重启 TFE1？](topics/emergency/offnetwork-group-alert-reception.md)。

### MCPTT 离网组紧急告警：显式撤销与 CANCEL ACK

- **能回答：**查本端 E2 用户撤销的配置和 TFE2，以及对已登记用户收 CANCEL 的移除、ACK、TFE1 和状态。
- **只到条件或接口：**TS 24.379 V19.4.0 §12.2.3.5–.6，按各自角色状态、用户指示或收报事件，构造及传输用同版引用。
- **尚未建立的结论：**不纠正 §12.2.3.6 第 2(c) 的报文名，不补未知发起者或隐式撤销处理，不从发送推断全组已清或结束通话。

入口：[MCPTT 离网组紧急告警：谁发撤销，接收端清哪条记录？](topics/emergency/offnetwork-group-alert-explicit-cancellation.md)。

### MCPTT 离网组紧急告警：隐式撤销与 TFE1、TFE2

- **能回答：**没收到 CANCEL 时，哪个已存用户的记录会到期、本端是否改变状态；两个定时器的配置路径、默认值、最大值及起停事件。
- **只到条件或接口：**TS 24.379 V19.4.0 §12.2.3.7：本组在 E1 或 E2，与已存 ID 关联的 TFE1 到期；表 B.3.4-1 区分收件侧和发件侧。
- **尚未建立的结论：**本地移除名单项不确认远端已撤销或全组已清；计时参数不规定重发次数，也不证明设备的实配值。

入口：[MCPTT 离网组紧急告警：TFE1 到期清谁，TFE2 到期发什么？](topics/emergency/offnetwork-group-alert-implicit-cancellation-and-timers.md)。

### MCPTT 离网组紧急告警：按组查看 E1 和 E2

- **能回答：**查 E1/E2 的定义、图中的主要转移与原状态环、状态机关联信息，以及组呼和私呼的引用注。
- **只到条件或接口：**TS 24.379 V19.4.0 §12.2.2.2、§12.2.2.3 及图 12.2.2.2-1；区分本 UE 的发件、收件和到期事件。
- **尚未建立的结论：**概览不替代具体步骤的准入条件；不补 E1 下 TFE2 到期处理，也不从引用注推出通话状态变化。

入口：[MCPTT 离网组紧急告警：本端什么时候切换 E1 和 E2？](topics/emergency/offnetwork-group-alert-state-machine.md)。

### MCPTT 私呼的 Resource-Priority：何时填紧急值或普通值

能回答：客户端在什么条件下给 MCPTT 私呼的 SIP 请求填紧急或普通 Resource-Priority？

只到条件或接口：TS 24.379 V19.4.0 §6.2.8.3.3；限调用本条辅助过程的 MCPTT 客户端。

尚未建立：本条有两个分别陈述的 if，不规定二者同时成立时的执行顺序、覆盖关系或兜底。具体取值见 §6.2.8.1.15；本页不推断固定数字、服务器受理或实际优先级。

[MCPTT 私呼的 Resource-Priority：何时填紧急值或普通值](topics/emergency/private-call-resource-priority.md)

### MCPTT 的 Resource-Priority 从哪项业务配置取值？

能回答：普通、紧急与 imminent peril 呼叫分别从哪个 OnNetwork 节点读取 Resource-Priority？

只到条件或接口：TS 24.379 V19.4.0 §6.2.8.1.15；限 MCPTT 客户端执行该取值过程。

尚未建立：本条只规定取值来源，不规定固定值、配置缺失时的兜底或 EPS 实际授予结果。imminent peril 取值段未列私呼。

[MCPTT 的 Resource-Priority 从哪项业务配置取值？](topics/emergency/resource-priority-config-values.md)

### 预建立组呼：用 re-INVITE 判断优先呼叫结果

能回答：预建立会话收到 re-INVITE，客户端如何区分组呼、紧急告警和实际紧急级别？

只到条件或接口：TS 24.379 V19.4.0 §6.2.8.1.16；客户端在已发 SIP REFER 指向的预建立会话中收到 re-INVITE，且该 REFER 请求紧急组呼或 imminent peril 组呼。

尚未建立：状态和元素条件限本条。缺省指示不通用于其他 SIP 消息或分支，也不证明媒体已建立；注中的未归属只是一例。

[预建立组呼：用 re-INVITE 判断优先呼叫结果](topics/emergency/preestablished-priority-group-call-reinvite-result.md)

### 收到紧急私呼释放请求：哪些状态要复位

能回答：紧急私呼正在建立或进行中，收到释放请求时怎样处理 MEPC、MEPP 和 MPEA？

只到条件或接口：TS 24.379 V19.4.0 §6.2.8.1.18；限紧急私呼正在建立或进行中，且 MCPTT 会话收到释放请求。

尚未建立：本条不定义 MEPC 3 分支、全局紧急状态清除或取消紧急优先级的流程。注给出 TS 24.380 §9.2.2 的预建立释放作为可适用情形，未将本条限定为预建立会话。

[收到紧急私呼释放请求：哪些状态要复位](topics/emergency/private-emergency-call-release-reset.md)

### 优先组呼收到释放请求：复位范围与状态编号冲突

能回答：紧急或 imminent peril 组呼在建立中或进行中收到释放请求，哪些状态要复位？原文怎样标记 granted？

只到条件或接口：TS 24.379 V19.4.0 §6.2.8.1.17，印刷页 84；限 MCPTT 组会话正在建立或进行中，且收到紧急组呼或 imminent peril 组呼的释放请求。

尚未建立：本条的 granted 状态编号与相邻条款冲突，不能据此把 MEGC 3 或 MIGC 3 写成无歧义的触发条件，也不能把步骤 3、4 的复位扩大到该组的优先级或紧急告警。注给出 TS 24.380 §9.2.2 的预建立会话释放为可适用情形，不将本条限定于该路径。

[优先组呼收到释放请求：复位范围与状态编号冲突](topics/emergency/priority-group-call-release-reset.md)

### 优先 ad hoc 组呼：紧急发起与 2xx 状态处理

能回答：发起紧急 ad hoc 组呼时，客户端带哪些指示、写哪些状态？紧急或 imminent peril 请求收到 2xx 后如何处理？

只到条件或接口：TS 24.379 V19.4.0 §§6.2.8.1.21–.22，印刷页 85–86，Stage 3；限 MCPTT 客户端处理紧急或 imminent peril ad hoc 组呼。

尚未建立：本页不重述 §6.2.8.1.24 授权规则、§6.2.8.1.25 的 imminent peril 发起，或失败响应与预建立会话后续处理。2xx 下的本条状态更新不单独证明端到端媒体已建立，不把 ad hoc 组呼指示当作独立告警。

[优先 ad hoc 组呼：紧急发起与 2xx 状态处理](topics/emergency/priority-adhoc-group-call-origin-and-2xx.md)

### 优先 ad hoc 组呼授权与 imminent peril 发起

能回答：客户端如何区分两类优先 ad hoc 组呼的发起权限？获准后何时写入 imminent peril 指示？

只到条件或接口：TS 24.379 V19.4.0 §§6.2.8.1.24–.25，印刷页 86–87，Stage 3；限 MCPTT 客户端从用户收到紧急或 imminent peril ad hoc 组呼的发起请求。

尚未建立：用户档字段层级按 §6.2.8.1.24 的措辞记录，未核 TS 24.484 的完整 XML 路径或规则冲突处理。未满足状态条件时，§6.2.8.1.25 未指定拒绝响应或改走其他流程。不把发起授权等同于建呼成功。

[优先 ad hoc 组呼授权与 imminent peril 发起](topics/emergency/priority-adhoc-call-authorization-and-imminent-origination.md)

### 预建立 ad hoc 组呼：re-INVITE 怎样报告发起结果

能回答：SIP REFER 请求优先 ad hoc 组呼后，re-INVITE 中哪些指示会改变呼叫状态或组状态？

只到条件或接口：TS 24.379 V19.4.0 §6.2.8.1.26，印刷页 87，Stage 3。客户端已发 SIP REFER 请求紧急或 imminent peril ad hoc 组呼，并在该 REFER 指向的预建立会话中收到 SIP re-INVITE。

尚未建立：这里只解释该 re-INVITE 的三条分支。缺少指示时的处理不通用于其他请求和响应；原文未说明其余元素组合的行为，也不以状态更新证明媒体可用。

[预建立 ad hoc 组呼：re-INVITE 怎样报告发起结果](topics/emergency/preestablished-priority-adhoc-call-origination-result.md)

### 优先临时组呼收到 SIP 失败响应后怎样复位

能回答：紧急或迫在眉睫危险的 MCPTT 临时组呼收到 SIP 4xx、5xx 或 6xx 时，客户端怎样复位？

只到条件或接口：TS 24.379 V19.4.0 §6.2.8.1.23，Stage 3；MCPTT 客户端收到优先临时组呼 SIP 请求的 4xx、5xx 或 6xx 响应。范围只含紧急与迫在眉睫危险临时组呼。

尚未建立：条款以 or 连接两种分支，未规定两种呼叫状态同时命中时的优先级。条款中的 MIAG 编号冲突不据此更正；不将规则推广到 3xx、超时、重试、媒体或组呼释放。

[优先临时组呼收到 SIP 失败响应后怎样复位](topics/emergency/priority-adhoc-group-call-negative-response.md)

### 收到优先临时组呼释放请求时怎样复位

能回答：MCPTT 组会话仍在进行或正在建立时，收到紧急或迫在眉睫危险的临时组呼释放请求，要清除哪些状态？

只到条件或接口：TS 24.379 V19.4.0 §6.2.8.1.27，Stage 3；限在正在进行或建立的 MCPTT 组会话中收到紧急或迫在眉睫危险临时组呼释放请求。

尚未建立：原文列的是优先临时组呼的组状态和呼叫状态，不据此推断释放整个组会话、清除用户级紧急状态或指定 SIP 方法。表述冲突保留，不替实现选择匹配码。

[收到优先临时组呼释放请求时怎样复位](topics/emergency/priority-adhoc-group-call-release-states.md)

### 谁决定是否发送组的迫在眉睫危险状态取消请求

能回答：MCPTT 用户要求取消组正在生效的迫在眉睫危险状态时，客户端依据什么决定要不要发请求？

只到条件或接口：TS 24.379 V19.4.0 §6.2.8.1.28，Stage 3；MCPTT 客户端收到本端 MCPTT 用户提出的取消请求，目标是组当前正在生效的迫在眉睫危险状态。

尚未建立：本节不规定本地策略的完整条件、取消请求的构造、拒绝反馈或服务器处理。决定发送不等于组状态已清除，也不等于取消告警、释放呼叫或退出组。

[谁决定是否发送组的迫在眉睫危险状态取消请求](topics/emergency/imminent-peril-group-state-cancel-authorization.md)

### 紧急私呼降级：控制 MCPTT 功能怎样处理 re-INVITE

能回答：收到取消私呼紧急状态的 re-INVITE，控制 MCPTT 功能何时回 488、403 或 200？告警状态怎样处理？ 控制 MCPTT 功能怎样构造降级发出的 re-INVITE，何时写 alert-ind、普通私呼优先级或缓存 Contact？

只到条件或接口：Rel-19 TS 24.379 V19.4.0（Stage 3）。限 §11.1.1.1 所述带话权控制的在网私呼，控制 MCPTT 功能收到 SIP re-INVITE，MCPTT 信息正文（application/vnd.3gpp.mcptt-info+xml）中的 emergency-ind 为 false。本条的告警指示是同一正文中的 alert-ind。

尚未建立：本条区分取消私呼的紧急状态和取消紧急告警。它不规定挂断、缓存实现、授权算法或媒体已可用；涉及的授权按所引条款判断。§11.1.1.4.4 第 4 步的 403 不能套用该条第 3 步的响应正文。其他含 SDP 的非 200 响应不由末段转发规则规定。 §11.1.1.4.6 第 3(b)、3(c) 步原文写 SIP INVITE，第 3(b)(ii) 步写 SIP request；本页不据此引入独立的初始 INVITE，也不为入站 alert-ind 缺失或为 true 的情形增设重写规则。

[紧急私呼降级：控制 MCPTT 功能怎样处理 re-INVITE](topics/emergency/private-emergency-cancellation-controlling-function.md)

## 阅读结果时仍须分开的证据

授权不等于可达；归属不等于参加；会话建立不等于媒体许可；发送/转发/排队不等于交付；收到或下载不等于阅读与应用完成；单端释放不等于所有参与者同时停止。完整的端到端结论需要各阶段对应证据，不能用一个响应码或一个状态替代。

## 既有 MCPTT 私呼收到 re-INVITE：优先级检查与身份提示

能回答：既有私呼收到 re-INVITE，客户端可以检查什么、可以显示谁的 ID 或别名？

只到条件或接口：TS 24.379 V19.4.0 §11.1.1.2.1.3。终接 MCPTT 客户端收到既有在网带话权私呼会话的 SIP re-INVITE，适用于按需与预建立会话。

尚未建立：三步均为 MAY，不继承步骤 1、2 的紧急指示条件。步骤 3 原文写 incoming SIP INVITE，在本条指既有会话 re-INVITE。优先级处理不在本规范范围内。

[既有 MCPTT 私呼收到 re-INVITE：优先级检查与身份提示](topics/calls/private-reinvite-receive-options.md)

## 预建立私呼 REFER：主叫别名与被叫别名是两件事

能回答：复用预建立会话发起私呼时，目标写在哪里？主叫携带别名与以别名为被叫，各写哪个字段？

只到条件或接口：TS 24.379 V19.4.0 §11.1.1.2.2.1 步骤 8。限在网、带话权的预建立普通私呼，由发起客户端构造 SIP REFER。

尚未建立：不套用步骤 9 的 first-to-answer，不覆盖转接、转发及其 called-functional-alias-URI 分支。不从这几个字段推服务器授权、目标解析结果、对端 MIME 兼容或实际接通。

[预建立私呼 REFER：主叫别名与被叫别名是两件事](topics/calls/preestablished-private-functional-alias.md)

## 预建立 FTA 的 REFER：目标条目、别名与优先级

能回答：复用预建立会话发起 FTA 时，如何写目标列表、目标别名、主叫别名和应用优先级？

只到条件或接口：TS 24.379 V19.4.0 §11.1.1.2.2.1 步骤 9。限在网、带话权的预建立会话，发起 MCPTT 客户端构造 first-to-answer（FTA）的 SIP REFER。

尚未建立：这里只描述客户端填充规则；不把单别名写法当成 O-PF 放行或接通的保证。步骤 9 的信息体媒体类型原文不带 +xml；不据此推断接收端行为。

[预建立 FTA 的 REFER：目标条目、别名与优先级](topics/calls/preestablished-fta-refer-target-fields.md)

## 预建立私呼 REFER：紧急请求与本次呼叫的 MEPP 状态

能回答：预建立 MCPTT 私呼的 REFER 在什么条件下走紧急流程？本次呼叫的 MEPP 状态又触发什么？

只到条件或接口：TS 24.379 V19.4.0 §11.1.1.2.2.1 步骤 10–11。限在网、带话权的预建立 MCPTT 私呼，由发起客户端执行。

尚未建立：步骤 10(b) 写的是宜告知，未单独规定收到拒绝响应或终止全部发起流程。两步只确定客户端调用哪个过程；不据此证明服务端准入、优先级映射或实际接通。

[预建立私呼 REFER：紧急请求与本次呼叫的 MEPP 状态](topics/calls/preestablished-private-emergency-origination.md)
