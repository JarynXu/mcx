# 单系统事件上报：谁下发规则，初次注册会不会触发，怎样停止？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.9.3.1、10.9.3.4，仅适用于单一 MC 系统。位置管理服务器（LMS）给规则，位置管理客户端（LMC）按生效规则报位置；取消时，LMS 复用同一个配置流程让 LMC 停报。

## 初始配置和后续更新由 LMS 提供；配置已在用户配置档里时，不必另发

LMS 向 LMC 提供初始位置上报配置，或更新已有配置。

配置告诉客户端需要哪些位置信息、哪些事件触发上报。步骤 1 的方向是 LMS → LMC。位置上报配置可以纳入用户配置档；在这种情况下，不需要再发送这条配置消息。初次注册列在客户端可能的上报条件中，并不是步骤 1 的固定下发时机。（§10.9.3.1；引言和图 10.9.3.1-1 步骤 1：Location Reporting Configuration 的发送方和接收方、步骤 1、注 2：initial configuration (or a subsequent update)；配置已在用户配置档中时 sending of the message is not necessary）

## 可以单独配置一个客户端，也可以一次更新多个；部分更新不抹掉原值

LMS 选择配置消息的接收者，或对生效的配置作后续更新。

可以通过单播承载发给一个指定 LMC，也可以在 MBMS 承载上发组消息，同时更新多个 LMC。不同 LMC 可以拿到不同的上报条件。后续更新可以只带表 10.9.2.1-1 中需要更改的信息元素；没有改变的元素保留原值。（§10.9.3.1；步骤 1：unicast bearer 或 group message over an MBMS bearer、注 3：不同客户端可有不同 criteria；注 4：后续消息可只含待改元素，其他值保留）

## 先有适用的规则，客户端遇到规则所指的事件才按这条流程上报

LMC 遇到由其位置上报配置指定的事件。

客户端触发步骤 3。收到上报配置、初次注册、移动一定距离、经过一定时间、小区变化、MCPTT 话权请求、紧急告警等都是可能的触发条件，不是每台终端都要监听的固定清单。若规则选了初次注册，这里触发的是 LMC 向 LMS 上报，不是 LMS 向 LMC 下发配置。（§10.9.3.1；引言：conditions could include, for example（含 initial registration）、图 10.9.3.1-1 步骤 2（客户端本地的 configured location reporting event）→ 步骤 3；正文步骤 2）

## 报告写服务器指定、客户端又能提供的位置数据

适用的上报事件已经触发，LMC 向 LMS 发送位置报告。

报告内容取两个条件的交集：LMS 指定、LMC 能提供。测量时间、精度、经纬度、速度、方位、高度、ECGI、MBMS SAI 都是原文列出的可选例子，不是每份报告的必填清单。（§10.9.3.1；引言的 can include 示例、图 10.9.3.1-1 步骤 3 及正文步骤 3：identified by the location management server and available to the location management client）

## 收到报告后，LMS 更新的是上报客户端的位置

LMS 收到某个 LMC 的位置报告。

已有该 LMC 的位置，就更新；原先没有，就存下本次报告的位置。若报告携带可选的 MC service UE label，LMS 将该标签与这个 LMC 的位置信息一起存储。步骤 4 描述服务器收报后的动作，不是客户端测量动作。（§10.9.3.1；图 10.9.3.1-1 步骤 4 在 LMS 一侧；正文步骤 4：更新、首次存储及可选 UE label 的随附存储）

## 让已有配置的客户端停报：仍用配置消息，不是请求它再报一次

LMC 已经获得位置上报配置；LMS 要停止该 MC 业务 UE 的事件位置上报。

取消复用位置上报配置的信息流。按本条步骤 1 的原文，LMS 向 LMC 发送“不含任何信息元素”的位置上报配置；步骤 2 是 LMC 停止向 LMS 发送位置信息报告。这是取消流程的专门用法，与日常部分更新时未改元素保留原值不同。这里没有指示服务器清除已存位置，也不规定客户端停止测量。（§10.9.3.4；注、前提、图 10.9.3.4-1 和正文步骤 1、2：先前已获配置；without any information element；server → client，客户端 stop location report）

## 适用边界

这两条不指定初次注册属于哪个协议或服务，不承诺注册成功后下发配置，也不定义测量算法、传输协议或停报后的数据保留策略。取消事件上报不是取消位置订阅，也不是请求即时位置。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [位置配置的数据项与表中取消条件](location-reporting-roles-and-configuration.md)
- [报告标识随接收方如何变化](location-report-identities-by-recipient.md)
- [对照其他触发及触发覆盖的取消](location-report-trigger-and-cancel.md)
- [对照订阅者发起的取消位置订阅](location-subscription-cancel-identities-and-results.md)
- [客户端取消位置上报触发：目标是用户还是组？](client-triggered-location-cancel-for-users-or-groups.md)
- [客户端触发位置上报：按人和按组，为何走不同流程？](client-triggered-location-reporting-by-target.md)
- [单系统按需定位：谁向终端要位置，终端报哪些信息？](on-demand-location-reporting-procedure.md)
