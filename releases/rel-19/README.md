# Release 19

本目录仅部分覆盖 MCX Release 19。它按业务问题解释职责、条件、流程与规范依据，不是完整协议实现或互通认证。先查问题所在业务域，再读命中的主题，无须按本页顺序阅读或加载整库。

## 从问题进入

- **找某项行为或响应含义：**从下表选择业务域；域索引列出问题、主题正文、结构化记录及来源。
- **需要连接几个步骤：**查[按问题组织的阅读路径](reading-paths.json)，仅在所列条件满足时继续下一页；相关主题不是必经流程。
- **想判断能回答到哪里：**查[覆盖边界](coverage.md)，区分已能回答的问题、只到条件或接口的部分和尚未建立的结论。机器可读形式见 [coverage.json](coverage.json)。
- **不知道属于哪个域：**查[业务域目录](domains.json)或[全量主题索引](topics.json)。[收录状态](status.json)用于核对已收录页面，不代表 Release 已完成。

| 问题所在领域 | 查什么、注意什么 |
| --- | --- |
| [MCPTT 通话与话权](topics-calls.json) | 私呼、组呼、chat、预建立会话、加入与释放；话权另分普通、优先、多发言者、双话权和有限离网路径。远程请求起呼、环境监听、MBMS公告与5G MBS接收意愿分别查域索引，不互作同一流程；远程改变selected group到组管理域。呼叫控制、话权许可与媒体结果分别判断。 |
| [组管理与 MCPTT 组呼入口](topics-groups.json) | 组文档与XCAP操作、订阅、显式/隐式归属、会议状态，以及广播、ad hoc初建/用户修改/持续选人、预配置重组创建与移除。远程改变selected group也从此域查；远程请求起呼到通话域。文档权限、归属、入会和通话成功分别判断；MCData、MCVideo专有流程回各自业务域。 |
| [MCData 数据业务](topics-mcdata.json) | SDS（单条消息或会话）、FD（HTTP或媒体面）、IP Connectivity、MBMS/MBS、Message Store、功能别名，以及本业务授权、归属、保护、紧急状态和释放。先区分在网/离网及业务类型，再按域索引的问题选页；初建、用户修改、服务器自动变化分别读取。MCData本地直接ID位置请求与配置也在此域，公共Stage 2位置架构另见位置域；控制响应不证明数据交付。 |
| [MCVideo 视频业务](topics-mcvideo.json) | 私呼、预安排组呼、chat、广播、video pull/push、有限离网自动/手动私呼和普通组呼探测、自动或需用户应答的有限加入及BASIC同类型条件合并；本业务授权、归属、会议/组动态观察、发送接收许可、紧急条件和释放。不套用 MCPTT 话权规则；[功能别名私呼](topics/mcvideo/private-call-functional-alias.md)另按权限、目标选择与300重试条件进入。 [独立纯告警取消](topics/mcvideo/standalone-emergency-alert-cancellation.md)另按本人/他人、实际 caller 和回执事件读取，不套 MCPTT 的 ongoing 守卫。 [离网远程推视频](topics/mcvideo/offnetwork-remote-video-push.md)另按三方角色、实际消息与私呼 helper 条件读取，不借在网 push 拼成完整闭环。 |
| [身份、注册与配置](topics-identity.json) | 身份认证、SIP 注册、服务授权、令牌、HTTP 身份、伙伴系统迁移和用户配置取得/更新/切换。各步骤的成功不能互相代替；主系统已注册且已有token时，MCPTT另查[PUBLISH服务授权与设置](topics/identity/mcptt-publish-service-authorization.md)，不以通用安全授权或INVITE绑定检查替代。 |
| [安全与密钥](topics-security.json) | 接入保护、KMS、私呼/组密钥、成员变化、保存清理及信令/媒体保护。取得密钥不等于业务准入或媒体连通；[离网两用户私呼密钥](topics/security/offnetwork-private-key-protection.md)按独立分发与验证入口读取，不套在线登录或组GMK步骤。 |
| [MCX 与 LMR 互通](topics-interworking.json) | IWF 范围、组配置与归属、重组、组呼/私呼、SDS 映射、话权和位置。 [无法抢占时的音频识别](topics/interworking/losing-audio-classification.md)区分 losing audio、通知和实际收音。 [紧急事件选组与告警](topics/interworking/default-emergency-group-selection.md)区分选组、能否发和是否另发。 [紧急呼叫分段优先](topics/interworking/emergency-priority-by-segment.md)区分 LMR 私呼能力、发言 UE 自态和 MCPTT 组态。 [预配置用户重组成形](topics/interworking/preconfigured-user-regroup-formation.md)分发起侧、来源组／实际组及终端确认。 [取消预配置用户重组](topics/interworking/preconfigured-user-regroup-cancellation.md)查实际 D、两向撤销及退归属证据。 [MCPTT 发起互通 first-to-answer](topics/interworking/first-to-answer-mcptt-origin.md)查失败后谁能另发请求、哪一步才建立媒体。 [LMR 发起互通 first-to-answer](topics/interworking/first-to-answer-lmr-origin.md)查 IWF 的参数判断、何时可重来。 [在网增强状态互通](topics/interworking/enhanced-status-on-network.md)查谁请求、谁所在的 IWF 须已归属目标组。 [MCPTT 按条件发起互通 ad hoc 组呼](topics/interworking/adhoc-group-criteria-mcptt-origin.md)查谁选人、发 IWF 请求是否等待被叫回应。 [LMR 按条件发起互通 ad hoc 组呼](topics/interworking/adhoc-group-criteria-lmr-origin.md)区分 IWF 收到的返回、应答和通知。 [MCPTT 按名单发起互通 ad hoc 组呼](topics/interworking/adhoc-group-explicit-list-mcptt-origin.md)查逐 LMR 用户应答、MCPTT 确认超时和未确认通知。 [互通 ad hoc 组呼释放](topics/interworking/adhoc-group-release.md)按释放起点看 IWF 回执方向、资源与临时组终态。[MCPTT 到 LMR 定义组的紧急建呼](topics/interworking/emergency-group-setup-mcptt-to-lmr.md)区分原请求、成员请求和主控；[LMR 发起、组也在 LMR](topics/interworking/emergency-group-setup-lmr-to-lmr.md)看第一条 IWF 请求和逐成员应答；[MCPTT 发起、组也在 MCPTT](topics/interworking/emergency-group-setup-mcptt-to-mcptt.md)查发起配置、LMR 归属粒度和 7/8 回包；[LMR 发起、组在 MCPTT](topics/interworking/emergency-group-setup-lmr-to-mcptt.md)查主叫授权、原应答与可选逐人应答。[互通组迫近危险取消](topics/interworking/imminent-peril-group-state-cancel.md)看清组状态、三笔应答和组播边界；[MCPTT 发起迫近危险组呼](topics/interworking/imminent-peril-group-call-mcptt-origin.md)查指定组、位置许可与 IWF 拒绝；[LMR 普通起呼进入已有迫近危险组](topics/interworking/imminent-peril-group-call-lmr-origin.md)查普通请求和迫近危险应答的配对；[MCPTT 发起取消紧急状态](topics/interworking/emergency-group-state-cancel-mcptt-origin.md)查本人告警、IWF 回执和发起端确认；[LMR 用户取消 MCPTT 定义组的紧急状态](topics/interworking/emergency-group-state-cancel-lmr-origin-mcptt-defined.md)查 server 验权和 1/6 原请求确认；[LMR 用户取消 LMR 定义组的紧急状态](topics/interworking/emergency-group-state-cancel-lmr-origin-lmr-defined.md)查 1/4 和继续条件；[MCPTT 用户取消 LMR 定义组的紧急状态](topics/interworking/emergency-group-state-cancel-mcptt-origin-lmr-defined.md)查 IWF 确认与发起端确认；[LMR 用户取消互通紧急告警](topics/interworking/emergency-alert-cancel-lmr-origin.md)区分 IWF 回执、成员确认和附带清组状态；[MC 用户取消互通紧急告警](topics/interworking/emergency-alert-cancel-mc-origin.md)查发起端回执、IWF 归属粒度与组播确认；[LMR 用户发起互通紧急告警](topics/interworking/emergency-alert-init-lmr-origin.md)查位置不可用、组授权与两种回执；[MC 用户发起互通紧急告警](topics/interworking/emergency-alert-init-mc-origin.md)查三条消息腿、IWF 归属粒度和时序。[互通组广播建呼](topics/interworking/group-broadcast-setup.md)按组定义侧查 IWF 请求、可选成员回执与发起端应答；[组广播在发起者传输结束后的释放](topics/interworking/group-broadcast-release.md)另查接收方确认、IWF 回应和发起端结果；[专为本次广播的预配置重组](topics/interworking/preconfigured-regroup.md#广播结束后谁发起取消重组)按实际 D 托管侧查形成及取消；[已建立的互通私呼话权](topics/interworking/floor-control-owner.md#已建立的私呼里谁裁决话权)按实际控制侧查看打断和各端通知；[传统 LMR 互通能力](topics/interworking/legacy-lmr-capability-boundary.md)先分模拟 FM、数字常规和实际端到端保护。[LMR 发言者标识晚到](topics/interworking/late-talker-id.md)分开初始标识、同次传输更新、归属和通知。[IWF 查询功能别名](topics/interworking/functional-alias-query.md)区分请求身份、查询目标、核权与查询结果。[激活与停用功能别名](topics/interworking/functional-alias-activation-deactivation.md)区分逐项回应、可接管选项和其他共享者通知。[真正发起接管](topics/interworking/functional-alias-takeover.md)再查接管应答、旧持有者撤销及两种同别名共享者通知。Stage 2 信息流不是原生 MCX Stage 3 消息配方。 |
| [位置服务](topics-location.json) | 公共位置获取、报告、订阅、取消、历史补报与传播权限，按各主题Stage和固定来源读取。MCData本地直接ID请求的Stage 3身份、许可与报告入口见[MCData域](topics-mcdata.json)；跨MC/LMR位置到互通域。当前归属、测量时间和报告可用信息分别判断。 [V19.10.1 Stage 2](topics/location/reporting.md)区分配置与上报，公共 [V19.3.0 Stage 3 LMS_Reporting](topics/location/lms-registration-configuration.md)区分注册 201、配置通知发送和独立收件；同页可查 MCLOC client ID 何时保留、初次登录与配置收件怎样作为两个上报触发。不要互当同一流程。两接口的[特性协商与通用 HTTP 错误](topics/location/lms-registration-configuration.md#lms-特性协商与空错误表)按实际方法查。[主动拉取自己的配置](topics/location/lms-own-configuration-request.md)查 GET、授权及实际取到的配置。[个别注册维护](topics/location/lms-registration-maintenance.md)查及时续期、到期和注销。[一次性查询](topics/location/lms-one-time-location-request.md)看请求资源创建和位置到达，同一次查询可有多条通知；若问[位置订阅](topics/location/lms-subscription-notification.md)，先分集合 POST 创建的 401、两种 403 与 201，个别订阅 PUT/DELETE，以及该订阅产生的通知。 [向目标要位置报告](topics/location/lms-location-report-request.md)查回调方向、收件与实际报告，区分坐标或航向速度的请求项、实收内容、历史明细和存量摘要，并查水平与垂直精度能否指定、怎样分别读值；[发布位置报告](topics/location/lms-location-report-publish.md)（[PLMN／跟踪区进出触发](topics/location/lms-location-report-publish.md#plmn-或跟踪区变化先问进入还是退出)）查[功能别名触发](topics/location/lms-location-report-publish.md#功能别名激活或停用何时触发位置报告)、[非紧急通话触发](topics/location/lms-location-report-publish.md#非紧急组呼和私呼什么时候触发位置报告)、[定期上报](topics/location/lms-location-report-publish.md#配置了定期报告就会按周期发位置吗)、[独立行进距离](topics/location/lms-location-report-publish.md#独立行进距离触发和自适应触发有什么不同)及自适应触发、服务小区与邻区、小区进出、[地理围栏进出](topics/location/lms-location-report-publish.md#地理围栏报告里的位置能证明进出吗)、跨制式触发与报告的切换方向、三类广播区域数据与进出触发，以及实际提交与下游通知的区别。 [改另一用户的配置](topics/location/lms-target-configuration-change.md)查请求、许可和目标收件；[覆盖保存与取消恢复](topics/location/trigger-override.md)另读 Stage 2。 |
| [网络策略与 QoS](topics-network-policy.json) | EPS 信令、Rx 重试与 MCData 预建立共享边界、5GS 的 QFI/5QI/ARP、GBR 通知、MCPTT 资源模型和通用 N5 创建、更新、终止及GBR目标变化通知。资源结果不是话权或媒体交付结果；[MCData 预建立共享](topics/network-policy/mcdata-preestablished-resource-sharing-boundary.md)的注册、Rx绑定和执行证据也须分开。 |
| [SIP 路由](topics-signalling.json) | 注册器寻找及用户绑定、对话标识、remote target 与 route set。RFC 基线不等于完整 MCX SIP profile。 |
| [紧急与优先状态](topics-emergency.json) | 通用紧急要求、MCPTT 私呼升级/降级，以及[已建组呼紧急升级](topics/emergency/group-inprogress-upgrade.md)与[取消紧急状态](topics/emergency/group-inprogress-cancel.md)各自的条件入口；没有正在进行的组通话时，已归属用户另查 [DedicatedGroup 独立告警](topics/emergency/standalone-group-alert.md)的请求、分发与确认边界；MCData、MCVideo 的专有告警与取消须回到各自业务域，不跨业务搬用规则。 [独立 MESSAGE 告警取消](topics/emergency/standalone-alert-cancellation.md)另分客户端与 CF 入口；无通话纯取消的 CF caller 未闭合，不接成发起后的必经链。 [已有组呼迫近危险请求与反馈](topics/emergency/group-imminent-request-feedback.md)分别读取升级、取消和状态反馈，保留许可回指及取消入口疑义。 |

## 几类容易选错的入口

- **同样是 re-INVITE，发起侧该用哪份 SDP？** 普通预安排组呼中，先分按需和预建立，查[既有会话更新](topics/calls/prearranged-group-session-update.md)。这是原客户端发来的更新，不是成员重新加入。同类预安排组呼中，若非控制功能处理客户端重入或主动邀请迟入，查[邀请方向与两侧会话身份](topics/groups/noncontrolling-call-entry.md)。

- **已入会，为什么还不能发送？**MCPTT 先看[话权状态所有者](topics/calls/floor-state-ownership.md)；MCVideo 看[会话与媒体许可](topics/mcvideo/session-media-permission-boundary.md)。在网双话权、多发言者和离网仲裁不是同一状态机，分别查[双话权](topics/calls/dual-floor-entry-and-media.md)、[多发言者](topics/calls/multi-talker-admission-and-media.md)和[离网话权入口](topics/calls/offnetwork-floor-entry.md)。
- **收到成功响应，数据真的送到了吗？**已辨认是 TS 23.283 V19.5.0 Stage 2 IWF-2 的组媒体应答或处置通知，先查[组媒体应答与原事务回执](topics/interworking/sds-addressing.md)，不要拿 SDP answer 或 SIP 状态码判送达。IWF 代 LMR 发组 SDS 的目标、接收 IWF 归属与路由责任另见[同页的发起与转发](topics/interworking/sds-addressing.md)。普通在网的原生 Stage 3 SDS 先查[响应、送达与已读](topics/mcdata/sds-disposition-timing.md)；FD先确认HTTP还是媒体面，再按响应所在事务段和角色选页：HTTP查[信令与实际取得文件](topics/mcdata/fd-http-file-and-signalling-evidence.md)，接收决定与已请求的完成更新查[下载与通知](topics/mcdata/fd-download-decision-and-completion.md)；媒体面先分[发送端结果](topics/mcdata/fd-msrp-start-and-originator-result.md)、[逐跳确认与PF暂存](topics/mcdata/fd-msrp-hop-ack-and-storage.md)和[有条件完成报告](topics/mcdata/fd-media-reception-and-signalling-report.md)。需要判断哪些目标完成时，按报告关联、目标及聚合条件读取，不能由CF 202或计时放行推出全员完成；HTTP共享文件何时能删另查[目标集合与可用期守卫](topics/mcdata/fd-file-availability-and-expiry.md)。媒体面SDS仍查[MSRP响应与终端交付](topics/mcdata/sds-msrp-response-boundary.md)。不要把服务器响应、下载、阅读或应用完成合成一个结果。
- **归属、会话名单和通话接受有什么区别？**MCPTT 查[归属结果观察](topics/groups/explicit-affiliation-observation.md)及[会议通知合并](topics/groups/conference-state-merge.md)；MCData、MCVideo 在本业务域中查“归属”和“conference/group dynamic”。PUBLISH 200 或一份成员名单不证明已经参加通话。
- **收到进出区域通知，要改归属还是发告警？** [组地理区域](topics/groups/group-geographic-area-notification.md)按进出发起归属或撤销归属；[紧急告警区域](topics/emergency/emergency-alert-area-notification.md)在进入且用户不处于紧急状态时须启动告警，退出不清除已有状态。两者的 200 都只应答这笔通知。
- **没有组 ID 能发临时组紧急告警吗？** 查[临时组告警发起](topics/emergency/adhoc-group-alert-origination.md)：如何核发起权限、把参与者条件交给服务 PF，以及收到 2xx 后何时改变告警状态。
- **如何撤销自己或别人发起的临时组紧急告警？** 查[临时组告警撤销](topics/emergency/adhoc-group-alert-cancellation.md)：核撤销权限，区分对 SIP 请求的响应和能改变本地状态的结果消息。
- **离网 MCPTT 收到别人发的告警，会让本端进入 E2 吗？** 查[告警状态和转移](topics/emergency/offnetwork-group-alert-state-machine.md)，按组区分本端状态与收件。
- **离网 MCPTT 怎样首发组紧急告警，TFE2 到期发哪一组？** 查[首发的两项许可与本组重发](topics/emergency/offnetwork-group-alert-origination-and-retransmission.md)。
- **离网 MCPTT 收到组紧急告警，何时发 ACK、何时只重启 TFE1？** 查[终接端的两个收件分支](topics/emergency/offnetwork-group-alert-reception.md)。
- **离网 MCPTT 撤销组紧急告警，哪端停 TFE2、哪端停 TFE1？** 查[显式撤销和 CANCEL ACK](topics/emergency/offnetwork-group-alert-explicit-cancellation.md)。
- **没收到离网组紧急告警的撤销报文，什么时候删名单记录？** 查[TFE1 隐式撤销和 TFE2 重发计时](topics/emergency/offnetwork-group-alert-implicit-cancellation-and-timers.md)。
- **撤销请求到了 CF，查谁的权限、清谁的告警？** 查[CF 撤销处理与两类回执](topics/emergency/adhoc-group-alert-cancellation-cf.md)，另区分逐成员通知和组缓存。
- **收到临时组告警撤销通知，会清我自己的告警吗？** 查[临时组告警通知](topics/emergency/adhoc-group-alert-notification-client.md)：区分显示的原发起者、改变本地状态的身份条件，以及回给服务器的 200。
- **临时组紧急告警到了 CF，哪种 403 要带正文？** 查[发起准入、原请求 200 和独立收件通知](topics/emergency/adhoc-group-alert-initial-authorization-cf.md)。
- **原告警发起者的送达报告经过哪个 PF？** 查[报告转发、身份绑定和出站寻址](topics/emergency/adhoc-group-alert-delivery-report-pf.md)。
- **临时组告警转给 CF、再送向终端，两边的地址和 404 怎么分？** 查[PF 的发起侧与终接侧](topics/emergency/adhoc-group-alert-pf-forwarding.md)：找谁、填哪项身份、回哪笔事务。
- **临时组告警要改参与者条件，客户端从哪条消息保存结果？** 查[条件修改](topics/emergency/adhoc-group-alert-participant-criteria-client.md)：区分发出去的请求、PF 发回的 MESSAGE 和对它的 200。
- **修改条件时，PF 在哪边查申请人、在哪边查结果收件人？** 查[参与功能转发](topics/emergency/adhoc-group-alert-participant-criteria-pf.md)，分清两个方向的用户绑定、404 和 SIP 响应。
- **临时组告警修改条件，CF 的 200 与结果 MESSAGE 怎么分？** 查[控制功能处理](topics/emergency/adhoc-group-alert-participant-criteria-cf.md)：先看 ICSI 检查，再看选人、应答和结果地址。
- **条件没改，符合临时组告警条件的人变了？** 查[PF 发起的成员变化](topics/emergency/adhoc-group-alert-pf-membership-change.md)：区分所存名单、CF 对通知的 200 和实际邀请或移出。
- **CF 获知临时组告警的符合者变了，通知谁，谁能看名单？** 查[变化通知、回执和名单](topics/emergency/adhoc-group-alert-ongoing-notifications.md)：把告警 MESSAGE、2xx、参与者名单 MESSAGE 分开。
- **临时组告警要向所有 PF 选人吗，撤警会停组呼吗？** 查[确定参与者和停止确定](topics/emergency/adhoc-group-alert-participant-determination.md)：分清查询、结果和停止，以及各自清哪份缓存。
- **客户端刚归属或恢复覆盖，谁补送已有告警？** 查[未结紧急告警补通知](topics/emergency/late-emergency-alert-notification.md)。CF 只在收到对应通知、且有未结告警的关联组没有进行中通话时按本条发送。
- **会议状态的功能别名放哪？为什么印刷 XSD 会报错？** 查[别名扩展和组呼类型](topics/groups/conference-functional-alias-xml.md)。
- **会议状态的跨侧订阅由谁先发？** 查[控制侧和非控制侧的触发与寻址](topics/groups/conference-peer-subscription-setup.md)。
- **收到对侧的会议状态，谁保存，转给谁？** 查[控制侧和非控制侧的 NOTIFY](topics/groups/conference-peer-notify-forwarding.md)。
- **会议状态订阅退掉，哪一侧还要再终止一段？** 查[控制侧、非控制侧和剩余订阅的判断](topics/groups/conference-subscription-termination.md)。
- **预安排组会话尚未进行，非控制功能怎么发起临时组会话？** 查[控制侧回包与本侧角色](topics/calls/temporary-group-session-initiation.md)；这不是通过 GMS 创建临时组文档，也不是重入已有呼叫。
- **已有预安排组呼，控制功能发来 INVITE 后何时可以发 200？** 查[两种 403 警告、媒体初始化与 ACK 后续](topics/calls/ongoing-group-controller-invite.md)。发出 200 不代表切换已完成。
- **控制功能怎样向伙伴组发 INVITE？收到 403 就改邀成员吗？** 查[出站寻址和控制侧的改邀条件](topics/calls/prearranged-group-controller-invite-fallback.md)。
- **伙伴发出话权 INFO，要不要带位置？** 查[非控制功能如何填组 ID、发言者和位置正文](topics/calls/noncontrolling-floor-info-body.md)。
- **伙伴回了 200，何时等话权 INFO？收到 INFO 又回哪个 200？** 查[控制侧的两个收包入口](topics/calls/partner-group-invite-ok-and-floor-info.md)。
- **预安排组呼尚未进行，为什么可信互助也可能回 403？** 查[控制侧 INVITE 的拒绝与归属名单](topics/calls/prearranged-group-trusted-refusal.md)。同一条 Warning 128 对应两种原因。
- **终端还没回 200，非控制功能能先回 183 或 200 吗？** 查[预安排组呼发起时的上行应答](topics/calls/prearranged-group-upstream-response.md)：组文档、首个 18x、媒体缓冲和必需成员各起什么作用。
- **预安排组呼的 INVITE 涉及重组，为什么回 403/148 或 404/163？** 查[控制侧的三种重组相关拒绝](topics/groups/prearranged-regroup-invite-rejection.md)，包括缺组成组标识和何时发送通知副本。
- **组呼没在进行，客户端怎样取消组迫近危险状态？** 查[独立 MESSAGE、MIG 和通知回执](topics/emergency/group-imminent-state-cancel-without-call-client.md)。
- **组迫近危险取消里，发起和终接参与功能各怎样查身份和回 200？** 查[两次 PF 的处理](topics/emergency/group-imminent-state-cancel-without-call-pf.md)。
- **无组呼时，谁收到取消通知？CF 何时回原请求的 200？** 查[控制功能的许可、缓存和逐成员通知](topics/emergency/group-imminent-state-cancel-without-call-cf.md)。
- **加入已有预安排组呼时，紧急与迫近危险指示怎样改变组状态？** 查[缓存、TNG2 和发给成员的消息](topics/groups/ongoing-group-priority-state.md)。
- **已有预安排组呼回 200，哪些 ACK 才触发后续处理？** 查[200 的两种 Warning、通知收件方及匹配 ACK](topics/groups/ongoing-group-response-warnings.md)，区分已有会话的 123 与有条件的 149。
- **谁配置、索要和上报 MCPTT 位置，参与功能怎么用它？** 查[位置上报的角色、MBMS 与跨 RAT 接收](topics/location/mcptt-location-reporting-roles-and-bearer-use.md)。
- **MCPTT SIP 的小区进出和跨 RAT 变化怎么触发上报？** 查[ECGI／NCGI、扩展位置与 TriggerId](topics/location/mcptt-sip-cell-and-rat-change.md)。
- **任意 MBMS 服务区变化与任意 MBSFN 区域变化的标记放在同一层吗？** 查[两种区域的 SIP 配置对照](topics/location/mcptt-sip-mbms-service-area-and-mbsfn-change.md)。
- **MCPTT SIP 的 5G MBSFSA 进入和退出项可以多配吗？** 查[直接元素和内层扩展](topics/location/mcptt-sip-5g-mbsfsa-change.md)。
- **MCPTT SIP 跟踪区或 PLMN 变化，怎么分别配置进入和退出？** 查[三组触发、5G 扩展与身份字段](topics/location/mcptt-sip-tracking-area-and-plmn-change.md)。
- **MCPTT SIP 的非紧急地理区域什么时候算进入或退出？** 查[区域触发、印刷 XSD 和内外宽度](topics/location/mcptt-sip-geographical-area-change.md)。
- **MCPTT SIP 位置配置要删旧项，ConfigScope 填 Full 还是 Update？** 查[XML 结构和取值语义](topics/location/mcptt-sip-location-configscope.md)。
- **MCPTT SIP 紧急上报触发放在哪，配置的 anyExt 必填吗？** 查[紧急规则的路径和 XSD 与正文的区别](topics/location/mcptt-sip-emergency-triggering-criteria.md)。
- **MCPTT SIP 自适应位置上报怎样判距离和时间？** 查[两次距离比较、定时分支和 RRC_INACTIVE](topics/location/mcptt-sip-adaptive-location-trigger.md)。
- **MCPTT SIP 位置上报的周期和距离怎么配？** 查[秒、米和 TriggerId 的 XML 声明](topics/location/mcptt-sip-periodic-report-and-travelled-distance.md)。
- **哪些通话和别名事件能触发 MCPTT SIP 非紧急位置上报？** 查[四个事件及其 XML 层级](topics/location/mcptt-sip-non-emergency-call-and-functional-alias-triggers.md)。
- **初次登录和收到位置配置，何时是 MCPTT SIP 上报的触发？** 查[两个信令事件和 TriggerId](topics/location/mcptt-sip-initial-logon-and-configuration-received-triggers.md)。
- **MCPTT 位置配置是在 IMS 注册还是业务授权后发？** 查[发送的触发和客户端收件条件](topics/location/mcptt-location-configuration-trigger-and-reception.md)。
- **参与功能向 MCPTT 客户端发位置配置，地址写谁，TriggerId 能沿用吗？** 查[出站配置的字段、发送和保存](topics/location/mcptt-location-reporting-configuration-to-client.md)。
- **MCPTT 客户端发位置配置修改请求，目的地址和目标名单怎么填？** 查[这条 MESSAGE 的头字段和两种正文](topics/location/mcptt-client-send-location-configuration-change.md)。
- **用 SIP 请求改位置上报配置，谁验权，200 后会怎么转发？** 查[配置请求的 194、目标名单与两种授权](topics/location/mcptt-location-reporting-configuration-change.md)。
- **参与功能向目标客户端索要位置，SIP MESSAGE 怎么填？** 查[客户端地址、业务头域和两个正文](topics/location/mcptt-location-request-to-client.md)。
- **MCPTT 客户端发位置查询，名单或别名怎么带，怎么关联报告？** 查[出站请求、RequestId 和可选条件](topics/location/mcptt-client-send-location-query.md)。
- **客户端按别名查位置为什么会被拒，回 200 后查询或报告发给谁？** 查[请求者准入、目标选择和逐目标处理](topics/location/mcptt-client-location-request.md)。
- **跨服务器查位置，200 代表目标同意了吗？** 查[逐目标授权、更新位置和返回报告](topics/location/mcptt-cross-server-location-request.md)。
- **目标客户端收到查询，还是上报条件触发？计时器什么时候等、什么时候重置？** 查[两种发送位置报告的入口](topics/location/mcptt-target-location-request-and-report-trigger.md)。
- **客户端把位置报告附在哪条 SIP 请求，单发目的地址从哪取？** 查[附带或单独发送报告](topics/location/mcptt-client-send-location-report.md)。
- **MCPTT SIP 报告的无线标识放哪层？明文值和 `Normal` 写在哪？三个区域标识能取什么值？** 查[CurrentLocation 的无线字段、内层扩展和值格式](topics/location/mcptt-sip-report-current-radio-areas.md)。
- **MCPTT SIP 报告的方位和速度放在哪，印刷 XSD 为什么不收 14 位十六进制？** 查[报告值、保护分支和字面模式](topics/location/mcptt-sip-report-bearing-and-speed.md)。
- **SIP 报告中的时间是谁的时间，别名和切换字段分别说明什么？** 查[测量时刻、功能别名变化和四种切换方向](topics/location/mcptt-sip-report-measurement-context.md)。
- **SIP 报告一定带经纬度吗？高度、水平误差、垂直误差在哪里？** 查[当前坐标、明文和受保护字段](topics/location/mcptt-sip-report-current-coordinate.md)。
- **参与功能收到 SIP 位置报告，是验权还是转发？** 先看[报告来自客户端还是另一服务器](topics/location/mcptt-report-reception.md)。
- **什么情况下须在出站时移除收到的位置正文？** 查[两种身份条件、两个业务标签和要移除的 MIME 正文](topics/location/mcptt-outgoing-location-body-removal.md)。
- **位置 XML 要忽略未知字段，为什么还会校验失败？** 查[这类正文的接收规则和印刷 XSD](topics/location/mcptt-sip-location-unknown-xml.md)。
- **组呼邀请从哪取位置？** 看[发起参与功能收到 INVITE 或 REFER 后怎样复制或补入报告](topics/groups/originating-location-forwarding.md)。
- **组呼 INVITE 里有位置报告，是否必须存？** 查[客户端带报告与控制端记下位置的区别](topics/groups/invite-location-report.md)；向 LMS 上报是另一笔事务。
- **预安排组呼写了紧急优先级，什么情况下仍须回 403？** 查[控制侧的授权拒绝和 Resource-Priority 检查](topics/groups/prearranged-priority-invite-rejection.md)，分清来话中缺指示与响应中明确写 `false`。
- **终端回了 183、200 或 486，要给谁发确认？** 查[逐成员应答、缓存与订阅者通知](topics/calls/prearranged-group-member-responses.md)。
- **一个参与者退出，会不会结束整场通信？**MCPTT 客户端退出查[组呼参与者退出](topics/calls/group-participant-leave.md)；若非控制功能收到的是控制功能发来的 BYE 或最终拒绝，改查[预安排组呼拆分](topics/calls/prearranged-group-split.md)。MCVideo 查[组成员离开](topics/mcvideo/group-participant-leave.md)；MCData先区分承载与意图：媒体SDS的[授权参与者释放](topics/mcdata/authorized-user-media-release.md)不用于媒体FD。HTTP FD按[原主叫终止](topics/mcdata/http-fd-originator-termination.md)、[服务器停止](topics/mcdata/http-fd-server-stop.md)或[其他授权用户释放](topics/mcdata/authorized-user-http-release.md)选页；一个接收者拒绝或想删除共享文件，另查[可用期与拒绝集合](topics/mcdata/fd-file-availability-and-expiry.md)，不当作原主叫取消。媒体FD服务器主动无预告释放查[逐段BYE与资源收尾](topics/mcdata/media-fd-server-release.md)；其他授权参与者要求无预告释放媒体FD，另查[授权INFO与CF权限判断](topics/mcdata/media-fd-authorized-user-release.md)；该信令入口不证明完整媒体收尾或文件删除，不能从SDS页补齐媒体实现。预告延期还须分服务器与授权者发起，见[HTTP停止/延期条件入口](reading-paths.json)。停止单源、单腿 BYE、整场释放和资源回收分开判断。
- **离网 MCPTT 广播组呼何时提示用户？** 查[发起与首次接收](topics/groups/offnetwork-broadcast-start.md)，从 B1 分发起、终接需确认和终接不需确认。 已在 B3 时，另查[接受、拒绝和等待到期](topics/groups/offnetwork-broadcast-b3-outcomes.md)。 实际收到[同 Call ID 的公告或结束消息](topics/groups/offnetwork-broadcast-matching-messages.md)，各按当前状态查重启或停止哪个计时器。 本地[用户释放或最大时长到期](topics/groups/offnetwork-broadcast-user-release-and-duration-expiry.md)，先区分发起与终接角色。 发起 UE 已在 B2，且本地 [TFB2 到期](topics/groups/offnetwork-broadcast-tfb2-retransmission.md)时，重传公告并保持 B2。
- **离网广播组呼的当前状态没规定怎么处理这个事件？** 查[消息、用户指示和计时器到期的兜底](topics/groups/offnetwork-broadcast-unhandled-events.md)。已有处理规定时，仍按对应条款。
- **离网广播公告多久重传、来电提示等多久？** 查[三个计时器的默认值、上限和配置路径](topics/groups/offnetwork-broadcast-timer-values.md)；实际事件按所在 UE 的角色与状态判断。
- **离网 MCPTT 私呼的 MONP 发往哪里，SDP 怎么写？** 查[共用发送和 SDP 规则](topics/calls/offnetwork-private-monp-and-sdp.md)。发送口不替代接收项，实际建立、应答和释放另按下面的分支。
- **离网私呼设置多少毫秒或秒？** 查 [TFP1–TFP9 的取值与配置来源](topics/calls/offnetwork-private-timer-values.md)；计时器到期分支要按状态和模式判断。
- **普通离网私呼正在进行，本机怎样请求升级？** 查[紧急升级的授权、首发和 TFP1 重传](topics/calls/offnetwork-private-outgoing-emergency-upgrade.md)。到期时看 CFP1 是小于还是等于上限。
- **离网私呼达到最大通话时长，要先发释放消息吗？** 查[基本控制 P4 中 TFP5 到期后的四项动作](topics/calls/offnetwork-private-p4-max-duration.md)。
- **紧急建呼或取消紧急状态重传到限，通话就没有媒体了吗？** 查[基本控制 P4 的两个到限分支](topics/calls/offnetwork-private-p4-emergency-no-response.md)，区分停 TFP5 和 TFP5 自己到期。
- **离网紧急私呼怎样转为普通私呼？** 用户要求取消紧急状态、收到取消消息或确认时查[显式取消与 TFP6 重传](topics/calls/offnetwork-private-explicit-downgrade.md)；Q2 中 TFP8 到期查[隐式降级](topics/calls/offnetwork-private-implicit-downgrade.md)。
- **离网私呼要丢弃消息，还是忽略指示或计时器到期？** 先分[基本呼叫控制 P](topics/calls/offnetwork-private-basic-unhandled-events.md) 和[呼叫类型控制 Q](topics/calls/offnetwork-private-type-unhandled-events.md)：分别核对本机当前状态是否规定了这条事件的处理。
- **离网紧急私呼挂断，和普通私呼重收 ACCEPT，类型控制怎么处理？** 查 [Q2 释放与 Q1 匹配建呼应答](topics/calls/offnetwork-private-type-release-and-accept-ack.md)。如果是 Q2 收到建呼 ACCEPT，查[何时回 ACK、停表及建立媒体](topics/calls/offnetwork-private-q2-matching-accept.md)。 如果收到的反而是同一呼叫的紧急 SETUP REQUEST，查[Q1/Q2 接收端怎样回 ACCEPT](topics/calls/offnetwork-private-incoming-emergency-upgrade.md)。紧急升级时遇到 [REJECT 或 TFP1 到期达上限](topics/calls/offnetwork-private-emergency-upgrade-failure.md)，分别查进入 Q1 或 Q0 的条件。
- **离网新建私呼的媒体无法建立，为什么有时只回 FAILED？** 查[被叫的拒绝原因、标识取值和 TFP7](topics/calls/offnetwork-private-setup-media-failure.md)。
- **离网如何建立并取得本地许可？**MCPTT 已知双用户普通私呼先分模式：手动等待、应答、取消与正常释放查[手动主链](topics/calls/offnetwork-private-manual-answer.md)，自动路径查[基本P与类型Q控制](topics/calls/offnetwork-private-auto-control.md)，自动建立等待中的重传、拒绝和取消另查[P2有限出口](topics/calls/offnetwork-private-auto-setup-exits.md)，自动终接已发ACCEPT后的等待另查[P5重传与失败](topics/calls/offnetwork-private-auto-accept-wait.md)，自动已建呼叫正常释放另按[逐端清理](topics/calls/offnetwork-private-release.md)，组呼则从[普通组呼探测与建立](topics/calls/offnetwork-group-probe-and-start.md)进入，成功建呼后才按条件查[话权竞争](topics/calls/offnetwork-floor-request-contention.md)；已判非抢占的排队与移交另看[逐角色事件](topics/calls/offnetwork-floor-queue-and-handoff.md)，排队后的查询与等待另看[条件出口](topics/calls/offnetwork-floor-queue-query-and-exit.md)；MCPTT参与中遇到同组另一普通BASIC呼叫，另查[有限合并](topics/calls/offnetwork-group-basic-merge.md)，不据此证明话权许可或全网收敛；MCVideo 按模式区分[自动私呼](topics/mcvideo/offnetwork-private-auto-setup.md)、[手动应答、取消与有限释放](topics/mcvideo/offnetwork-private-manual-answer.md)及[普通组呼探测及无需用户确认加入](topics/mcvideo/offnetwork-group-probe-and-join.md)，组呼终接需用户应答时另查[S4/S5](topics/mcvideo/offnetwork-group-user-confirmation.md)，公告回应和本地离开另按[对应条件](topics/mcvideo/offnetwork-group-announcement-and-leave.md)读取，参与中遇到同组另一BASIC呼叫时查[条件合并](topics/mcvideo/offnetwork-group-merge.md)，已在会且本地授权的用户请求另查[有限紧急类型升级](topics/mcvideo/offnetwork-group-emergency-type-upgrade.md)，BASIC在会接收同组同call紧急公告另查[改变者与时间守卫](topics/mcvideo/offnetwork-group-emergency-announcement.md)，返回普通类型另按[用户、END或计时到期入口](topics/mcvideo/offnetwork-group-emergency-downgrade.md)；MCData 先分[离网SDS首次上下文](topics/mcdata/offnetwork-sds-initial-context.md)与[重发](topics/mcdata/offnetwork-sds-retransmission.md)。这些入口不能拼成通用离网实现，也不证明唯一仲裁者或全员接收。
- **5GS 分配成功能否证明业务成功？**先区分[MCPTT Stage 2 资源模型](topics/network-policy/mcptt-5gs-server-resource-request.md)与[通用 N5 Stage 3 授权结果](topics/network-policy/n5-authorization-result-boundary.md)。通用 API 不证明 MCX 已绑定该接口，201、逐流通知和媒体可用性也不是同一证据。[GBR目标变化通知](topics/network-policy/n5-gbr-qos-notification.md)另区分不再保证、恢复保证与受影响流，不等于媒体恢复。已有上下文的[更新](topics/network-policy/n5-session-update.md)与[终止/删除](topics/network-policy/n5-session-termination.md)另按事件读取，响应不等于承载执行完成。

## 读取条件、版本与证据

先读命中主题的正文；需要机器处理时，再读同名 JSON。每条 claim 继承该主题全部 `common_conditions`，并叠加自己的 `conditions`。角色、当前状态、触发事件、例外和证据边界不得在摘取时丢失。

Stage 1 是业务要求，Stage 2 是架构或信息流，Stage 3 是协议程序；它们不能互相替代。各页的 `standard_stage`、固定来源及具体条款决定结论范围。多来源页面按每条 `source_id` 或 `source_references` 追溯，不能把主来源的版本和页码套给其他来源。

本目录同时使用下列固定快照，详细条款、发布者、URL 及核验范围见[来源清单](sources.json)。表中并列不表示已经验证组合互通，也不表示整部规范已经读完。

| 用途 | 固定规范版本 |
| --- | --- |
| 通用、视频及数据业务要求 | TS 22.280 V19.7.0；TS 22.281 V19.0.0；TS 22.282 V19.0.0 |
| 公共架构与位置 | TS 23.280 V19.9.0、V19.10.1，按各主题分别适用，不以较新版本覆盖较旧结论 |
| 公共位置登记、配置与报告接口 | TS 24.283 V19.3.0 Stage 3，LMS_Reporting 注册创建与维护、配置收件、位置报告发布及所列对照 |
| 公共位置查询和订阅接口 | TS 24.283 V19.3.0 Stage 3，LMS_Information 一次性请求、通知与所列订阅操作 |
| MCX/LMR 互通 | TS 23.283 V19.5.0 |
| MCPTT 通话与媒体控制 | TS 24.379 V19.4.0；TS 24.380 V19.1.0 |
| 组文档与 HTTP 身份 | TS 24.481 V19.3.0；TS 24.482 V19.0.0 |
| MCVideo 信令与媒体控制 | TS 24.281 V19.3.0；TS 24.581 V19.2.0 |
| MCData 信令与媒体 | TS 24.282 V19.7.0；TS 24.582 V19.0.0 |
| 安全 | TS 33.180 V19.4.0 |
| 网络策略 | TS 23.501 V19.8.0；TS 23.289 V19.7.0；TS 29.214 V19.3.0；TS 29.514 V19.5.0 |

外部 IETF RFC 只作为各页标明的基线或依赖，本身没有 3GPP Release。Release 19 条款不得静默用于其他 Release；MCData 的[IP Connectivity 版本限制](topics/mcdata/ipconn-media-and-success-evidence.md)还须单独读取，不能推定与 Rel16 兼容。

页面或 Git 提交存在，不证明完整实现验收。来源身份核对、指定条款原文复核、独立复核与使用验证按实际状态区分；[覆盖边界](coverage.md)仍应与命中页一起判断。缺少主题不表示规范没有要求。

## 未闭合或有原文差异时

当前尚未提供完整的注册认证、安全密钥、呼叫/媒体状态机、QoS/承载映射和各服务 off-network 实现知识。下面列出影响使用的差异入口；其他条件化接口和缺口按[覆盖边界](coverage.md)及主题内说明读取，不以常识补成可编码的协议。

- **位置取消与互通端点：**[TS 23.280 V19.10.1 的来源记录](sources.json)保留表 10.9.2.1-1 与 §10.9.3.4 的取消字段措辞差异，不能据此确定完整取消载荷；报告接收者与组目标另查[位置报告](topics/location/reporting.md)。[互通位置订阅](topics/interworking/location-subscription.md)保留反向响应端点的图文冲突。触发覆盖与恢复另见[对应主题](topics/location/trigger-override.md)。
- **令牌和安全：**[令牌响应字段](topics/identity/token-response-obligations.md)不把 TS 24.482 与 TS 33.180 的义务静默合并；[KMS 重定向](topics/security/kms-redirection.md)保留信任边界及疑义。MCData 的 [TLV 信令](topics/mcdata/tlv-signalling-hop-protection.md)与[用户 Data 验证](topics/mcdata/protected-data-client-verification.md)保留 CPK/CSK 差异，[CSK 更新](topics/mcdata/csk-key-download-validation.md)不补齐未核的服务器切换确认和失败恢复时序。
- **MCData 存储与媒体接口：**[存储控制请求](topics/mcdata/message-store-control-request.md)保留指定名单 body 的差异，停用不等于删历史；[IPCONN 隧道](topics/mcdata/ipconn-tunnel-and-delivery.md)保留源端口语法差异，[媒体与结果](topics/mcdata/ipconn-media-and-success-evidence.md)保留失败/销毁接口缺口。TS 24.582 与 TS 24.282 各自已核部分不等于全部接口映射已验证。
- **MCVideo 路由、释放及紧急状态：**[发送仲裁](topics/mcvideo/server-transmission-grant.md)和[接收仲裁](topics/mcvideo/server-reception-permission.md)保留内部路由及编码疑义；[私呼服务器释放](topics/mcvideo/private-call-server-release.md)与[私呼紧急服务器路径](topics/mcvideo/private-emergency-server-path.md)保留错引和未闭合字段，不把信令成功视为全部媒体已停。[Video push](topics/mcvideo/video-push-request-and-authorization.md)保留 PF 分类、PSI 用途与两类目标字段边界，[提示、录制与释放](topics/mcvideo/video-push-observation-and-release.md)不证明首帧或同步停止。
- **MCPTT 仲裁与停止：**[服务器释放后选择](topics/calls/floor-server-release-selection.md)、[优先撤销](topics/calls/floor-preemption-decision.md)保留排队及后继授予的条件缺口；[离网话权入口](topics/calls/offnetwork-floor-entry.md)保留发起者 explicit/implicit 请求差异，[离网停止](topics/calls/offnetwork-floor-release-boundary.md)保留空队列分支未显式列出停止 RTP 的差异，不推导仍可继续发送。双话权的[第二路停止与原主路退出后的接续](topics/calls/dual-floor-stop-evidence.md)仅覆盖列明的服务端分支，不补完整终端 G-bit/Ack 路由。

- **紧急取消授权：**[MCPTT 私呼降级](topics/emergency/private-downgrade.md)保留服务器授权的 FFS，[MCData 私聊取消](topics/mcdata/private-emergency-server-cancellation.md)保留本业务的未决授权及部分接受边界；不把一种业务的规则移到另一种。无ongoing组通信且无emergency-ind时，MCData[指定他人告警取消](topics/mcdata/emergency-alert-third-party-cancellation.md)另按许可、CF处理与通知事件判断，不补组服务器降级缺口。

授权不等于可达，归属不等于参加，会话建立不等于媒体许可，发送或排队不等于交付，单端释放不等于所有参与者同步停止。需要端到端结论时，沿条件化阅读路径逐项取得证据，不能用一个成功码或一个本地状态替代。
