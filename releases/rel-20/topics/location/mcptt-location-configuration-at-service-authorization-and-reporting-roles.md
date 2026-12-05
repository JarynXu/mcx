# MCPTT 位置配置何时下发？先分清业务授权、下发规则和终端上报

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.1、§13.2.1。这里的双方是参与 MCPTT 功能（participating MCPTT function，下称 PF）和 MCPTT 客户端。PF 下发规则或请求位置；终端向 PF 上报。

## PF 需要位置信息时，在业务授权成功时配置客户端

PF 需要获取位置信息。

§13.1 把配置时点写为业务授权成功时（upon successful service authorization）。客户端用配置中的信息建立筛选条件，判断何时须把位置报告发给 PF。授权成功是这里的时点；若省略“PF 需要位置”这个前提，就会误读成每次授权成功都要下发。（§13.1；首段：PF 需要位置、业务授权成功、配置用于设置上报条件）

## 按规则上报和按显式请求上报，是两条路径

客户端按收到的配置判断应当上报，或 PF 显式要求它发送位置报告。

两种情形下客户端都会向 PF 上报。配置规定以后遇到什么条件要报；显式请求是 PF 另行要求客户端发一份报告。§13.2.1 因此将 PF 的动作分为三类：配置终端的位置上报、请求终端上报它自身的位置、接收终端发来的位置报告。这是职责清单，不是每次取位置都依次走完三步。（§13.1、§13.2.1；§13.1 第 1 至 3 段：配置条件和显式请求、§13.2.1 三项：配置、请求终端自身的位置、接收报告）

## PF 用位置信息判断是否使用 MBMS 承载

PF 使用获得的位置信息作承载判断。

PF 据位置信息判断是否使用 MBMS 承载，具体流程指向本规范 §14。收到位置报告不等于一定选用 MBMS。（§13.1；第 4 段：是否使用 MBMS bearers，指向 §14）

## LTE MBMS 与 5G MBS 共存时，PF 用跨制式信息判断变化后的接收方式

LTE MBMS 与 5G MBS 共存。

PF 使用位置信息中包含的跨无线接入技术信息（inter-RAT information），判断制式变化后如何接收 MCPTT 业务。本段给出判断用途，没有指定必须切换到哪种承载。（§13.1；末段：共存条件、信息取自位置数据、判定的是 inter-RAT change 后的业务接收方式）

## 适用边界

本条给出的时点是“业务授权成功”，没有把它写成 IMS SIP 注册或向位置管理服务器（LMS）的 HTTP 注册。共用位置架构中的 LMS/LMC 流程见相关主题。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [另看 Stage 2：单系统中，LMS 何时提供规则，初次注册何时可能触发终端上报](single-system-event-location-reporting-and-cancellation.md)
- [另看 Stage 2：LMS 按需向 LMC 取位置时，报告中包含哪些数据](on-demand-location-reporting-procedure.md)
- [查 PF 下发配置的 SIP MESSAGE 与字段](mcptt-location-reporting-configuration-to-client.md)
