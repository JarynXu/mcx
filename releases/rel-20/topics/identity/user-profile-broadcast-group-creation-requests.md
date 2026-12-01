# MCPTT、MCVideo、MCData：谁能发送广播组创建请求？

这两项配置回答的是：**当前业务的用户有没有本地授权，向系统发出创建某类广播组的请求？** 不回答组是否已经建好，也不授予在组里发话、发送视频或数据的权限。

| 要请求创建的对象 | 在该用户的业务配置档里查 |
| --- | --- |
| 组广播组（group-broadcast group） | `allow-create-group-broadcast-group` |
| 用户广播组（user-broadcast group） | `allow-create-user-broadcast-group` |

在适用规则里，`true` 表示有权发送**该类**创建请求，`false` 表示没有这项本地授权。例如，同一条 MCData 规则里第一项是 `true`、第二项是 `false`，用户可以请求创建组广播组，不能据这条规则请求创建用户广播组。即使有权发送，也不说明请求已经发出、服务器已接受或组已存在。

## 按业务核对

六张取值表都把“发送创建请求”的程序指向 TS 24.481 [5]。下表后两列先写 TS 24.484 的取值表，再写表前说明指向的 TS 24.483 [4] `Authorised` 条款；两者不要混用。

| 用户档 | 组广播组：取值表 → 管理对象条款 | 用户广播组：取值表 → 管理对象条款 |
| --- | --- | --- |
| MCPTT | 8.3.2.7-36 → §5.2.46 | 8.3.2.7-37 → §5.2.48 |
| MCVideo | 9.3.2.7-31 → §13.2.18 | 9.3.2.7-32 → §13.2.20 |
| MCData | 10.3.2.7-2 → §10.2.33 | 10.3.2.7-3 → §10.2.35 |

## XML 写在哪里？空缺怎么读？

两项都是 `ruleset/rule/actions` 可直接包含的子元素，不在 `anyExt` 下。MCPTT 见 §8.3.2.1 第 11(b)(xxxvi–xxxvii) 项，MCVideo 见 §9.3.2.1 第 11(b)(xxxii–xxxiii) 项，MCData 见 §10.3.2.1 第 11(b)(ii–iii) 项。各自的 §8.3.2.3、§9.3.2.3、§10.3.2.3 均把两项分别声明为 `xs:boolean`，没有 `default` 或 `fixed`。六张表也没有规定缺项值。只见其中一项时，另一项不能视为同值，也不能当作显式 `false`。

**有两处原文多一个空格。** MCPTT §8.3.2.1 第 11(b)(xxxvi) 项、MCVideo 表 9.3.2.7-31 的表前说明都印为 `allow-create-group-broadcast- group`。各业务 Schema 和这三张组广播组表的表题用的是无空格的 `allow-create-group-broadcast-group`，不是两个不同的 XML 字段。

若要查在网业务对[临时广播组的创建与发送](../groups/temporary-broadcast-group-creation-and-transmission.md)有什么要求，另按 TS 22.280 V20.2.0 §6.6.3。

要查 MCPTT 广播组分几层，见[组广播与用户广播的层级数](mcptt-common-broadcast-hierarchy-config.md)；层级数不是用户的建组请求权限。

依据：[3GPP TS 24.484 V20.1.0（Release 20，Stage 3）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源记录](../../sources.json) · [结构化记录](user-profile-broadcast-group-creation-requests.json)
