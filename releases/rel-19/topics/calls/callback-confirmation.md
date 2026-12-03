# 私呼回呼请求：确认消息不是回呼接通

TS24.379 V19.4.0 §11.1.5 的选定客户端、参与功能及控制功能流程。回呼请求者与稍后拨回的目标用户是两个角色；不把SIP事务成功等同业务确认。

## 原请求端怎样发送、确认并取消回呼请求

### 请求和取消分别检查自己的权限

用户要求客户端发送私呼回呼请求，或发送私呼回呼取消请求。

客户端检查 MCPTT 用户配置档 ruleset 中与动作对应的字段：回呼请求查 allow-request-private-call-call-back，取消查 allow-cancel-private-call-call-back。相应字段缺失或为 false，客户端须通知用户并退出该流程。

依据：§11.1.5.2.1 开头两段，印刷页 [466](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=467)。

### 客户端检查不替代发起参与功能的检查

发起参与功能继续处理回呼类 SIP MESSAGE，进入身份绑定和相应请求权限检查。

发起参与功能另查身份绑定，无绑定或过期时回 404（Warning 141）；回呼请求与取消请求缺少对应许可时分别回 403（Warning 151 或 152）。业务回复不适用这两个请求权限分支。

依据：§11.1.5.3.1 步骤 2a–4，印刷页 [468](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=469)、[469](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=470)。

### MESSAGE 请求地址和正文里的目标身份不是一回事

原请求客户端已成功授权用户发送私呼回呼请求或回呼取消请求。

客户端须按 TS 24.229 和 RFC 3428 生成 SIP MESSAGE。Request-URI 指向服务请求者的参与功能 PSI；目标用户的 MCPTT ID 写在 application/resource-lists+xml 正文的 resource-lists/list/entry 的 uri 属性中。

依据：§11.1.5.2.1 生成段、步骤 4、5，印刷页 [466](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=467)。

### 服务头字段必填，公有用户身份头字段可选

原请求客户端为已授权的私呼回呼请求或取消请求生成 SIP MESSAGE。

客户端须用 P-Preferred-Service 声明 MCPTT ICSI（值为 urn:urn-7:3gpp-service.ims.icsi.mcptt），并在 Accept-Contact 的 g.3gpp.icsi-ref 中使用同一 ICSI，带 require 和 explicit。可在 P-Preferred-Identity 中带公有用户身份。

依据：§11.1.5.2.1 步骤 1–3，印刷页 [466](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=467)。

### 回呼请求带紧急程度和时间，取消分支另有请求类型

原请求客户端为已授权的私呼回呼请求或取消请求填写 application/vnd.3gpp.mcptt-info+xml 正文。

在 §F.1 的 mcpttinfo/mcptt-Params/anyExt 中按动作填写 request-type。回呼请求分支还须把 urgency-ind 设为 low、normal 或 high，并按 §F.1.3 格式写 time-of-request；取消分支在此步骤只列出 private-call-call-back-cancel-request 作为请求类型。普通回呼请求的类型值为 private-call-call-back-request，见 §11.1.5.3.1 步骤 3。§11.1.5.2.1 步骤 6(a)(i) 中该值末尾的引号没有正确闭合，不把该行排版当作可复制的 XML。

依据：§11.1.5.2.1 步骤 6，印刷页 [466](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=467)。 普通请求类型另见 §11.1.5.3.1 步骤 3，印刷页 [469](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=470)。

### 发送之前，原请求端先存记录并设待处理状态

原请求客户端已授权并准备发送私呼回呼请求或取消请求。

客户端须保存带目标 MCPTT ID 的 PCCB requesting client entry：回呼请求设 PCCB-I2: confirm-pending，取消请求设 PCCB-I4: cancel-pending。完成记录后须按 TS 24.229 发送 SIP MESSAGE；发送不代表业务已确认。

依据：§11.1.5.2.1 步骤 7、8，印刷页 [466](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=467)、[467](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=468)。

### 发出的 MESSAGE 收到 4xx、5xx 或 6xx 时清理

原请求客户端收到步骤 8 所发回呼请求或取消请求 SIP MESSAGE 的 SIP 4xx、5xx 或 6xx。

客户端须把匹配目标用户 MCPTT ID 的 PCCB requesting client entry 状态设为 PCCB-I1: no-call-back，删除这条记录并退出流程。原文在本分支没有再限定待确认或待取消状态。

依据：§11.1.5.2.1 步骤 8 后第 1 段，印刷页 [467](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=468)。

### 回呼业务回复必须匹配待确认记录

客户端收到供终接客户端处理的回呼业务回复 SIP MESSAGE；MCPTT 信息正文的 mcptt-calling-user-id 匹配已存的 PCCB requesting client entry，且状态为 PCCB-I2: confirm-pending。

客户端须将该记录设为 PCCB-I3: confirmed。原请求 SIP MESSAGE 的 200 响应不是这里的业务回复。

依据：§11.1.5.2.1 步骤 8 后第 2 段，印刷页 [467](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=468)。

### 取消业务回复必须匹配待取消记录

客户端收到供终接客户端处理的回呼取消业务回复 SIP MESSAGE；MCPTT 信息正文的 mcptt-calling-user-id 匹配已存的 PCCB requesting client entry，且状态为 PCCB-I4: cancel-pending。

客户端须把请求端状态设为 PCCB-I1: no-call-back，并删除与目标用户关联的这条记录。

依据：§11.1.5.2.1 步骤 8 后第 3 段，印刷页 [467](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=468)。

## 发起方参与功能怎样转发回呼 MESSAGE

### 哪些 MESSAGE 走这条流程

SIP MESSAGE 的 Request-URI 为发起方参与功能 PSI，媒体类型为 application/vnd.3gpp.mcptt-info+xml，XML 结构符合本分类条款。

按 MCPTT 信息正文中的 request-type 或 response-type 识别回呼请求、取消请求以及两者各自的业务回复。四类都是 SIP MESSAGE 请求；业务回复不是该事务的 2xx 响应。

依据：§6.3.1.3 发起方参与功能回呼 MESSAGE 分类，印刷页 [96](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=97)。

### 资源不足或有拥塞风险

发起方参与功能收到上述回呼类 SIP MESSAGE，因资源不足无法处理，或存在拥塞风险。

参与功能可拒绝该 MESSAGE，回 SIP 500；可在 500 中加入 Retry-After 并跳过余下步骤。不是一遇到拥塞就必须回 500，也没有要求客户端自动重试。

依据：§11.1.5.3.1 步骤 1，印刷页 [468](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=469)。

### 由来件 P-Asserted-Identity 找主叫

发起方参与功能收到上述回呼类 SIP MESSAGE，未在资源检查处结束处理。

参与功能须根据来件 P-Asserted-Identity 中的公有用户身份确定主叫 MCPTT ID。绑定建立于业务授权；无绑定或已过期时，执行本页前述 404 分支。

依据：§11.1.5.3.1 步骤 2、注 1，印刷页 [468](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=469)。

### 用控制功能 PSI 路由

发起方参与功能收到上述回呼类 SIP MESSAGE，身份绑定检查及适用的请求权限检查未导致拒绝。步骤 3、4 的权限分别针对回呼请求和取消请求，不是业务回复的权限检查。

参与功能须确定为该用户提供回呼业务的控制功能 PSI，按 TS 24.229 和 RFC 3428 生成新 MESSAGE，并将该 PSI 设为 Request-URI。PSI 可以指向主用系统或合作系统的控制功能。若合作系统位于不同信任域，PSI 也可以指向合作系统的入口网关；主用系统可以经自己的出口网关转发。PSI 的确定方法及经出口网关的路由方法不在本规范范围内。

依据：§11.1.5.3.1 步骤 5–7、注 2–6，印刷页 [469](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=470)。

### 正文与头字段各用哪种身份

发起方参与功能为未被拒绝的上述回呼类来件生成出站 SIP MESSAGE，包括业务回复类来件。

参与功能须复制来件的 MCPTT 信息正文和资源列表，将出站 MCPTT 信息正文的 mcptt-calling-user-id 设为查出的主叫 MCPTT ID；出站 P-Asserted-Identity 则须设为发起方参与功能自己的 PSI。

依据：§11.1.5.3.1 步骤 8–11，印刷页 [469](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=470)。

### 声明 MCPTT 服务并发送

发起方参与功能为未被拒绝的上述回呼类来件生成出站 SIP MESSAGE，包括业务回复类来件。

参与功能须在 Accept-Contact 中加入 g.3gpp.mcptt 和 g.3gpp.icsi-ref=urn:urn-7:3gpp-service.ims.icsi.mcptt，两项都带 require 与 explicit；须在 P-Asserted-Service 中加入该 ICSI，并按 TS 24.229 发送 MESSAGE。

依据：§11.1.5.3.1 步骤 12–15，印刷页 [469](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=470)、[470](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=471)。

### 把事务结果回给客户端

发起方参与功能收到该出站回呼 SIP MESSAGE 的响应。

收到 SIP 2xx 时须生成 SIP 200 并回给 MCPTT 客户端；收到 4xx、5xx 或 6xx 时须转发错误。原文 2xx 段引用步骤 13，但明确发送在步骤 15。此处只说明 MESSAGE 事务结果，不表示业务回呼确认或通话接通。

依据：§11.1.5.3.1 步骤 15 后两段，印刷页 [470](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=471)。

## 目标端怎样处理回呼请求和取消

### 收到回呼请求：保存请求者记录

目标客户端收到供终接客户端处理的回呼请求 SIP MESSAGE。

目标客户端须用来件 MCPTT 信息正文的 mcptt-calling-user-id 作为请求者 MCPTT ID，保存目标端记录、待回呼状态、urgency-ind 和 time-of-request，并通知用户。此处原文把目标端的 private-call-pending 写作 PCCB-I2。

依据：§11.1.5.2.2 首段步骤 1、2，印刷页 [467](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=468)。

### 收到取消请求：查目标端记录再删除

目标客户端收到供终接客户端处理的回呼取消 SIP MESSAGE。按来件 mcptt-calling-user-id 找到关联记录，且原文所称状态为 PCCB-R2: private-call-pending。

目标客户端须将状态设为 PCCB-R1: no-call-back，并删除该请求者的目标端记录。取消段写 PCCB-R2，上一段却将保存的待回呼状态写成 PCCB-I2。本页保留差异，不把两者当作可互换的状态码。

依据：§11.1.5.2.2 取消请求段，印刷页 [467](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=468)。

### 另发业务回复：类型取决于来件

目标客户端处理该节所述回呼请求或取消 SIP MESSAGE。

目标客户端须另发 SIP MESSAGE，Request-URI 指向服务目标用户的参与功能 PSI，资源列表写来件 mcptt-calling-user-id 的 MCPTT ID。MCPTT 信息正文的 response-type 按来件分别设为 private-call-call-back-response 或 private-call-call-back-cancel-response。共同回复步骤不把删除记录写成发送取消回复的前提。回复类型也不证明实际删过记录或通话已建立。

依据：§11.1.5.2.2 共同回复步骤 1–8，印刷页 [467](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=468)、[468](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=469)。

## 私呼回呼怎样履行，两端各在何时清理

### 目标端用记录中的身份手动拨回

目标 MCPTT 用户决定履行私呼回呼。

目标 MCPTT 客户端须用终端保存的 PCCB target client entry 中的请求者 MCPTT ID，向原请求客户端以手动起呼模式（manual commencement）发起私呼。有话权控制走 §11.1.1.2.1.1 或 §11.1.1.2.2.1；无话权控制走 §11.1.2.2。

依据：§11.1.5.2.3 首段及第 1、2 项，印刷页 [468](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=469)。

### 原请求端发送建呼 200 后清理已确认记录

原回呼请求客户端按 §11.1.1.2.1.1、§11.1.1.2.2.1 或 §11.1.2.2 发出本次回呼私呼建立请求的 SIP 200 (OK) 响应，且与目标用户关联的 PCCB requesting client entry 处于 PCCB-I3: confirmed。

原请求客户端须把该记录的请求端状态设为 PCCB-I1: no-call-back，并删除与目标 MCPTT 用户关联的这条请求端记录。这里是发出私呼建立的响应，不是发送或收到回呼业务 MESSAGE 的 200。

依据：§11.1.5.2.3 发送 200 段，印刷页 [468](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=469)。

### 拨回端收到建呼 2xx 后清理待回呼记录

拨回的目标客户端按 §11.1.1.2.1.1、§11.1.1.2.2.1 或 §11.1.2.2 收到本次回呼私呼建立所用 SIP INVITE 或 SIP REFER 的 SIP 2xx，且与原请求用户关联的 PCCB target client entry 处于 PCCB-R2: private-call-pending。

目标客户端须把目标端状态设为 PCCB-R1: no-call-back，并删除与原请求 MCPTT 用户关联的这条目标端记录。两端各自按本端事件与记录判断，不由媒体接通、双方同时清理或普通 MESSAGE 事务确认来触发。

依据：§11.1.5.2.3 接收 2xx 段，印刷页 [468](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=469)。

## 控制功能怎样检查并转发 MESSAGE

### 哪些 MESSAGE 送交控制功能

SIP MESSAGE 的 Request-URI 为控制功能 PSI，MCPTT 信息媒体类型与 XML 结构符合分类条款。

按正文中的 request-type 或 response-type 分为回呼请求、回呼取消请求、业务回复。业务回复一类包含回呼回复和取消回复两种。三类在 SIP 层都是 MESSAGE 请求。

依据：§6.3.1.3 控制功能分类，印刷页 [96](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=97)、[97](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=98)。

### 无法处理或有拥塞风险时可回 500

控制功能收到上述回呼类 SIP MESSAGE，因资源不足无法处理，或存在拥塞风险。

控制功能可回 SIP 500，可在其中加入 Retry-After。未在此步拒绝则继续处理。

依据：§11.1.5.4 步骤 1，印刷页 [470](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=471)。

### 两个 403 分支检查的内容不同

控制功能收到上述回呼类 SIP MESSAGE，未在处理资源检查处拒绝。

Accept-Contact 不含声明 MCPTT ICSI 的 g.3gpp.icsi-ref 时，须回 403 并停止。若通过此检查，来件没有 application/resource-lists+xml 正文，或所有 list 中的 entry 合计超过 1 个，须回 403 并停止，Warning 头字段的警告文本须为「145 unable to determine called party」。该步没有给出正文存在但 entry 为 0 时的专门处理。

依据：§11.1.5.4 步骤 2、3，印刷页 [470](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=471)、[471](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=472)。

### 资源列表的目标 ID 写入 MCPTT 正文

控制功能继续为上述回呼类来件生成出站 SIP MESSAGE，来件资源正文列出目标用户 ID。

控制功能须按 TS 24.229 和 RFC 3428 生成 MESSAGE，复制来件 MCPTT 信息正文，将资源正文中的目标 MCPTT ID 写入出站 MCPTT 信息正文的 mcptt-request-uri。这是正文里的目标标识，不是 SIP Request-URI。

依据：§11.1.5.4 步骤 4、7、8，印刷页 [471](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=472)。

### SIP Request-URI 指向目标用户的终接功能

控制功能生成出站 SIP MESSAGE，目标用户关联的终接参与功能已确定。

控制功能须把 Request-URI 设为对应终接参与功能的 PSI。该 PSI 可标识主用或合作 MCPTT 系统的终接参与功能。若该功能在不同信任域的合作系统，PSI 可标识合作系统入口网关，主用系统也可经自己的出口网关转发。怎样确定 PSI 或经出口网关转发不在本规范范围内。

依据：§11.1.5.4 步骤 9、注 1–5，印刷页 [471](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=472)。

### 出站服务字段与控制功能自身身份

控制功能为通过检查的上述回呼类来件生成出站 SIP MESSAGE。

Accept-Contact 须包含 g.3gpp.mcptt 和声明 MCPTT ICSI 的 g.3gpp.icsi-ref，两项都带 require 与 explicit。P-Asserted-Service 须写 MCPTT ICSI，P-Asserted-Identity 须用控制功能自己的 PSI。控制功能须按 TS 24.229 发送 MESSAGE。

依据：§11.1.5.4 步骤 5、6、10–12，印刷页 [471](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=472)。

### 下游 2xx 要生成上游 200，错误则转发

控制功能收到出站回呼 SIP MESSAGE 的 2xx、4xx、5xx 或 6xx 响应。

收到 2xx 时须生成 SIP 200 并转发给发起参与功能；收到 4xx、5xx 或 6xx 时须向该功能转发错误。SIP 事务结果不等于业务回呼确认，更不等于通话已接通。

依据：§11.1.5.4 步骤 12 后两段，印刷页 [471](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=472)。

## 终接参与功能怎样把 MESSAGE 交给客户端

### 哪些 MESSAGE 送交终接参与功能

SIP MESSAGE 的 Request-URI 为终接参与功能 PSI，MCPTT 信息媒体类型和 XML 结构符合分类条款。

按 MCPTT 信息正文中的 request-type 或 response-type 识别回呼请求、取消请求和两者各自的业务回复。这四类业务消息在 SIP 层都是 MESSAGE 请求。

依据：§6.3.1.3 终接参与功能回呼分类，印刷页 [96](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=97)。

### 终接端也可因拥塞拒绝

终接参与功能收到上述回呼类 SIP MESSAGE，因资源不足无法处理，或存在拥塞风险。

终接参与功能可回 SIP 500；可在该响应中加入 Retry-After 并跳过余下步骤。

依据：§11.1.5.3.2 步骤 1，印刷页 [470](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=471)。

### 用正文中的目标 ID 查公有用户身份

终接参与功能收到上述回呼类 SIP MESSAGE，未在资源检查处结束处理。

终接参与功能须用来件 MCPTT 信息正文中的 mcptt-request-uri（目标 MCPTT ID）查该 ID 与公有用户身份的绑定。无绑定须回 SIP 404；有绑定则继续。这里不从 P-Asserted-Identity 取目标 ID。

依据：§11.1.5.3.2 步骤 2、3，印刷页 [470](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=471)。

### 向客户端发 MESSAGE：请求地址是公有用户身份

终接参与功能找到目标 MCPTT ID 的绑定，继续处理上述回呼类 SIP MESSAGE。

按 §6.3.2.2.11 生成出站 MESSAGE。Request-URI 设为目标 MCPTT ID 对应的公有用户身份；P-Asserted-Identity 设为终接参与功能自身的 PSI。转带来件已有的 Accept-Contact 和 Reject-Contact 及其标签、值和参数，正文按 §6.3.2.2.9 填充。

依据：§11.1.5.3.2 步骤 4；§6.3.2.2.11，印刷页 [125](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=126)、[126](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=127)、[470](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=471)。

### 保留 P-Asserted-Service 的原文差异

核对终接参与功能生成和发送该 SIP 请求时的 P-Asserted-Service。

步骤 5 要把 MCPTT ICSI 写入 P-Asserted-Service，但称该出站请求为 INVITE。相邻步骤 4 和 6 均写 MESSAGE，步骤 6 要求按 TS 24.229 发送 MESSAGE。保留这处差异，不据此推断另发 INVITE，也不把该段当作无歧义的报文模板。

依据：§11.1.5.3.2 步骤 4–6，印刷页 [470](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=471)。

### 将客户端事务响应转发给控制功能

终接参与功能收到出站 SIP MESSAGE 的 2xx、4xx、5xx 或 6xx 响应。

终接参与功能须将收到的响应转发给控制功能。此处是转发收到的 2xx，不是由终接参与功能重新生成 SIP 200，也不是业务回呼回复。

依据：§11.1.5.3.2 步骤 6 后两段，印刷页 [470](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=471)。

## 证据边界

- 目标接收段写PCCB-I2而相邻取消/履行段用PCCB-R2，保留本版标签疑义；本页用语义状态，不据此补全Annex G状态机。
- 未完整收录所有取消竞态、失败重试与媒体步骤；字段说明不是完整报文模板。

## 按需继续

- [private-client-acceptance](private-client-acceptance.md)
- [commencement-selection](commencement-selection.md)
- [without-floor-control](without-floor-control.md)

[ETSI官方TS24.379 V19.4.0](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf)，印刷页 96–97、125–126、465–471；仅本版本。
