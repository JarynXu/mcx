# MCData 用户档：用户别名管理与数据发送许可

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCData 用户配置档。

## 创建或删除用户别名

适用条件：allow-create-delete-user-alias 显式取 true 或 false。

true 表示该 MCData 用户获得本地授权，可以创建或删除某位 MCData 用户及其关联用户配置档的别名；false 表示未获这项本地授权。这里不授权创建或删除用户或配置档本身。表前说明对应 TS 24.483 §10.2.14 的 AuthorisedAlias。

依据：§10.3.2.7；表 10.3.2.7-1。

## 发送 MCData 数据

适用条件：allow-transmit-data 显式取 true 或 false。

true 表示该 MCData 用户获准发送数据；false 表示不获准发送数据。表 4 未使用“本地授权”这一措辞，也未点名执行该许可的角色。表前说明对应 TS 24.483 §10.2.24 的 AuthorisedTransmit。

依据：§10.3.2.7；表 10.3.2.7-4。

## 字段位置和缺项

适用条件：查字段位置、类型或缺项。

§10.3.2.1 第 11(b)(i)/(iv) 项列为规则 actions 的直接可选子元素，不在 anyExt 下。§10.3.2.3 声明两者为 xs:boolean，无 default 或 fixed；表 1、4 未规定缺项默认。

依据：§10.3.2.1、§10.3.2.3、§10.3.2.7；表 10.3.2.7-1、10.3.2.7-4。

## 边界

用户别名管理与功能别名激活不是同一操作。不推定别名归本人或他人，不把授权当作实际操作结果，不推定执行方、传输方式、接口、流程或权限组合。

[3GPP 原文（TS 24.484 V20.1.0 ZIP）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)
