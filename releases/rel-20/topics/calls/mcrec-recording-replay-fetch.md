# MCRec 获取录制：请求、授权与应答

Rel-20 TS 23.280 V20.5.1。回放 UE 与录制服务器通过 REC-1 执行回放取件流程；§10.18.4.1 将接口定义指向 §7.5.2.29。

## 取件前的终端和用户档条件

回放 UE 已完成初始引导与初始 UE 配置。回放用户已通过 IdMS 的用户认证和服务授权，并已从 CMS 取回自己的用户档。录制服务器持有该用户档的最新副本。（§10.18.4.2 图 10.18.4.2-1 前的四项前提）

## UE 请求，服务器按目标检查权限

回放用户通过 UE 内的回放客户端，经 REC-1 向录制服务器发送 Get recording request。服务器根据请求者的 MCRec ID 核查其能否回放指定用户或组的录制。这是图中步骤 2 的服务器侧检查，不能用此前 IdMS 的业务授权代替。（§10.18.4.1 总则；§10.18.4.2 图 10.18.4.2-1、正文步骤 1–2）

## 授权通过后发送应答

按步骤 3，授权通过后，录制服务器向回放 UE 发送 Get recording response。图中画了这个应答方向，没有画未授权分支。（§10.18.4.2 图 10.18.4.2-1、正文步骤 3）

## 适用边界

此处不定义两个消息的内容和格式，也未规定未授权响应。收到响应不等于证明已取得完整录制内容或已播放。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [目标用户私呼录制](mcrec-target-user-private-call-recording.md)
- [目标组呼录制](mcrec-target-group-call-recording.md)
- [MCRec ID 与用户档生命周期](../identity/mcrec-identity-and-profile-lifecycle.md)
- [区分 REC-1 的访问令牌校验与本流程的目标回放授权](../identity/mcrec-replay-and-key-service-reference-points.md)
