# 三种业务的用户档：谁能改自己的别名，怎样订阅整组配置档？

**改别名要看两份文档。** 在自己的用户档里找 `UserAlias/alias-entry`，在与这份档关联的 **Access Permissions** 文档里查规则。如果该规则含动作元素 `<allow-any-operation-own-data>`，那么这份用户档的用户本人（Principal）**必须获准创建、修改或删除这些别名条目**。动作名称里的 `any` 不是整份用户档的写权限。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。按业务查下表同一行。

| 业务 | 资源依赖 | 编辑授权 | 变更订阅 |
| --- | --- | --- | --- |
| MCPTT | §8.3.2.10 | §8.3.2.11 | §8.3.2.12 |
| MCVideo | §9.3.2.10 | §9.3.2.11 | §9.3.2.12 |
| MCData | §10.3.2.10 | §10.3.2.11 | §10.3.2.12 |

**谁能改哪一项？** 三份 §.11 都规定，用户档的授权与访问策略须符合 OMA XDM Core [2] §5.1.5 和 §5.6.7。上面的编辑权是列明的例外。例外针对 `<UserAlias>` 的 `<alias-entry>` **子元素**，不是父元素、其他档字段或其他用户的档。没有该动作时，这条例外不足以判断准许还是拒绝。能编辑条目不表示某笔写入已成功，也不会据此取得激活或接管功能别名的权限。

**改档会自动改数据库吗？** 各 §.10 只说这项应用用法与**本业务**数据库中的用户档数据及本业务管理对象（MO）相互依赖，没有给出编辑后的回写方向、同步时点或对这两处资源的写权限。

**怎样订阅一个用户的全部配置档？** 各 §.12 把两件事分开写：
- **谁须支持：**首句的主语原写 `User Access Policy Application Usage`。该应用用法须按 §6.3.13.3 的配置管理服务器（CMS）过程支持变更订阅，不是要求用户发起订阅。
- **能订阅什么：**同一用户在同一业务的配置档按 XDM 集合保存。按原文所引 RFC 5875 [11] 的 XCAP URI 约定，**集合 URI 末尾的 `/`** 表示以整个集合为目标。因此，可以订阅某个 MCVideo 用户的全部 MCVideo 用户档，不必把目标写成某一份 `.xml` 文件；这不包括该用户的 MCData 档或其他用户的档。末尾的 `/` 说明订阅范围，不授予订阅权限，也不证明已收到通知。

要找单档，分业务查 [MCPTT 用户档寻址](mcptt-user-profile-xcap-validation.md)或 [MCVideo、MCData 用户档寻址](mcvideo-mcdata-user-profile-xcap-validation.md)。要判断实际订阅、通知和取文，查 [CMC 初订与首个 NOTIFY](cmc-subscription-notify-fetch.md)。要判断功能别名的业务操作，另查[请求把功能别名绑定到组](functional-alias-user-profile-group-binding.md)，不要拿用户别名条目的编辑授权作依据。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](user-profile-alias-entry-access-and-collection-subscription.json)
