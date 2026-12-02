# 更改录制服务器地址：请求、默认关联和失败明细

TS 23.280 V20.5.1 §§10.18.2.3.3–.4，Stage 2；仅限 CM 客户端与 CMS 的录制服务器地址更新信息流。

## 请求可以修改默认地址、目标地址，或两者

CM 客户端向 CMS 请求更新录制服务器地址。 请求者 MCRec ID 必带。默认地址和变更列表中的 New recording server address 各标 O，表注 1 要求至少包含其中一个信息元素。受影响用户的 MC service ID 和受影响组的 MC service group ID 各标 O；修改目标的新地址时，表注 2 要求至少包含一类。（§10.18.2.3.3；表 10.18.2.3.3-1 及注 1–2）

## 新地址填 0 时，把受影响目标关联到默认地址

变更列表内的 New recording server address 值为 0。 受影响的 ID 须关联至表 A.12-1 录制配置数据中的默认录制服务器地址。0 是这项地址变更的特殊值，不表示删除录制目标。（§10.18.2.3.3；表 10.18.2.3.3-1 New recording server address 行；表 A.12-1（默认地址引用））

## 响应将默认地址与目标地址的失败分开报告

CMS 向 CM 客户端返回地址更新结果。 请求者 MCRec ID 和成功、失败或部分失败的结果字段必带。默认地址字段标 O，只在更新默认地址失败或部分失败时可出现；出现时带其失败原因（该子行标 O）。失败变更列表中的 Recording server address 标 O，只在更改目标用户或组的录制地址失败或部分失败时可出现；出现时，其下的 MC service ID、MC service group ID 和 Failure reason 行都写明随该地址出现，各行状态标 O。（§10.18.2.3.4；表 10.18.2.3.4-1）

## 适用边界

两个列表父行均未标 M 或 O；不自行补设状态。这里不定义授权、传输、重试、回滚或生效顺序，不把地址更新当成录制目标增删。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [录制目标增删使用另一组信息流](mcrec-recording-target-update-fields.md)
- [MCRec 身份与录制管理用户档](mcrec-identity-and-profile-lifecycle.md)
