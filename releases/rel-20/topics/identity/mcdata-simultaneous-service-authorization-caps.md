# MCData 同时能有多少项业务授权：用户档与业务配置

TS 24.484 V20.1.0，Rel-20 Stage 3，限在网 MCData 用户配置档与 MCData 业务配置。

## 用户档的上限

适用条件：读取某位 MCData 用户的在网用户配置档。

OnNetwork/anyExt/user-max-simultaneous-authorizations 表示该 MCData 用户可同时拥有的业务授权数上限。§10.3.2.1 9(i)(v) 允许包含该元素，§10.3.2.3 将它声明为 xs:positiveInteger，没有默认或固定值。

依据：§10.3.2.1、§10.3.2.3、§10.3.2.7。

## 业务配置的上限

适用条件：读取 MCData 在网业务配置。

on-network/anyExt/max-simultaneous-authorizations 表示一位 MCData 用户可同时拥有的业务授权数上限，并非服务全体用户的授权总额。§10.4.2.1 在网 4(d) 将它列在可选 anyExt 下，§10.4.2.3 声明 xs:positiveInteger，没有默认或固定值。

依据：§10.4.2.1、§10.4.2.3、§10.4.2.7。

## 边界

两字段都数同时存在的业务授权，不数通话、数据传输或别名激活。所引条款未规定缺项业务默认、并用规则、优先取哪一个或取较小值，也未规定运行期如何执行。

别名激活次数另见 [MCData 在网功能别名配置](mcdata-on-network-functional-alias-config.md)。

[3GPP 原文（TS 24.484 V20.1.0 ZIP）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)
