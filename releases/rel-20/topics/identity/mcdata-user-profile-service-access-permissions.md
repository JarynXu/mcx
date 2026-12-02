# MCData 用户档：启停其他用户或 UE 的服务接收

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCData 用户配置档。见 §10.3.2.1 11(b)(xiv)/(xv)、§10.3.2.3、表 10.3.2.7-14/-15。

## 其他 MCData 用户

适用条件：allow-enable-disable-user 显式为 true 或 false。

true 表示该 MCData 用户获本地授权，可以启用或停用其他 MCData 用户接收 MCData 服务；false 表示该用户未获这项本地授权。表前说明指出，该元素不在所引 TS 24.483 的 MCData 用户配置档配置管理对象中。

依据：§10.3.2.7；表 10.3.2.7-14。

## 其他 MCData UE

适用条件：allow-enable-disable-UE 显式为 true 或 false。

true 表示该 MCData 用户获本地授权，可以启用或停用其他 MCData UE 接收 MCData 服务；false 表示该用户未获这项本地授权。表前说明指出，该元素不在所引 TS 24.483 的 MCData 用户配置档配置管理对象中。

依据：§10.3.2.7；表 10.3.2.7-15。

## 两个字段的位置和默认值

适用条件：判断字段位置、声明或缺项。

第 11(b)(xiv)/(xv) 项把两字段列为规则 actions 的直接可选子元素，不在 anyExt 下。§10.3.2.3 声明为 xs:boolean，无 default / fixed；两表未规定缺项默认。

依据：§10.3.2.1、§10.3.2.3；表 10.3.2.7-14、10.3.2.7-15。

## 边界

本地授权不是执行结果，也不等于离网授权。不推定执行角色、流程、权限组合或缺项默认。TS 24.483 的结论只限表前点名的管理对象。

[3GPP 原文（TS 24.484 V20.1.0 ZIP）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)
