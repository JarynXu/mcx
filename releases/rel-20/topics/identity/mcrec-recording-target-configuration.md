# MCRec 录制配置：目标、服务器地址和订阅范围

Rel-20 TS 23.280 V20.5.1，Annex A.12 与表 A.12-1，涵盖在网和离网录制配置。

## 录制配置由谁维护

维护 MC 录制配置。 配置保存于 CMS，只能由录制管理员经 CSC-4（CMC–CMS）或离线经 CSC-11（CMC–CMS）修改。可能触发对控制面元数据或媒体面传输进行日志和录制的 MC 服务器使用它。MC service UE 离网时，若 CSC-11 到 CMS 可用，可以配置参数。（§A.12；opening paragraphs 1–2）

## 目标条目存在与删除的含义

表 A.12-1 有对应 MC service ID 或 MC service group ID 的条目。 该 ID 的所有通信均须录制；要停止为该 ID 录制，须删除对应条目。（§A.12；recording target configuration paragraph、Table A.12-1）

## 默认地址与按目标地址的分布

在表 A.12-1 查录制服务器地址。 默认地址在 UE 列是 (Y)，在 MCS server 与 CSC server 列均为 Y。目标用户或组的 ID 和对应录制服务器地址（SIP URI）在三列均为 Y。地址可按单个 ID、按一组 ID 分配，若 MC 系统只用一台服务器也可全局分配；表未展示全部选项。（§A.12；recording server address paragraph、Table A.12-1、NOTE 3）

## CMC 只能订阅匹配的目标条目

MC service 用户的 CMC 要确认是否是录制目标并取得服务器地址。 正文限定为匹配自己的业务 ID 和组 ID；表注 1 明列自身业务 ID（MCPTT、MCData、MCVideo）和离网业务组 ID，注 2 要求离网录制的离网组 ID 对 CMC 可见。CMS 通知须携带订阅的业务 ID 和／或业务组 ID，以及对应服务器地址。CMC 不可订阅默认地址条目。（§A.12；opening paragraph 2、Table A.12-1、NOTEs 1–3）

## 临时组按本地策略录制

目标是 ad hoc group。 该组不得在此配置中可见，须按本地策略录制。（§A.12；NOTE 4）

## 临时重组的录制由 MC 业务服务器动态处理

组重组或预配置重组产生临时组。 组重组和预配置重组不在此配置中可见。组重组中只要至少一个构成组是录制目标，或用户重组中至少一名组成员是录制目标，临时组就须录制。MC 业务服务器依据本地策略动态处理。（§A.12；NOTE 5）

## 适用边界

表项规定录制范围，不证明某次通信已录制。表中 UE 对默认服务器地址标 (Y)，不表示 CMC 可订阅该项；其他空白也不推断为默认值或禁止。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [录制管理员怎样修改目标](mcrec-recording-target-update-procedure.md)
- [默认地址在地址更新消息中的引用](mcrec-recording-server-address-update-fields.md)
- [区分用户配置档中的管理和回放权限](mcrec-recording-replay-profile-authorizations.md)
