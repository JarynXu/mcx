# 同一用户的别名怎样绑定多个组？谁发起绑定？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§9A.4.1、9A.4.2.1.1。这里绑定的是同一用户的功能别名与 MCPTT 组，不是让用户加入组。

## 这是在网流程，角色有客户端、参与功能和控制功能

要判断这条功能别名绑定规则适用于哪种 MCPTT 场景。

§9A.4.1 限定在网（on-network），点名发起方 MCPTT 客户端、参与 MCPTT 功能和控制 MCPTT 功能。该段指向的条款号原文是 §9A.2；别把它改写成 §9A.4.2。涉及这三个角色不等于客户端直接向控制功能发起请求。（§9A.4.1；General，第 1–2 段：在网范围、角色与条款交叉引用）

## 同一用户：一个别名可绑多个组，一个组不能同时绑多个别名

为一个 MCPTT 用户判断一组绑定是否合法。

例如，甲可以把别名 A 同时绑定到一组和二组。但甲不能把 A、B 两个别名同时绑到一组。比较对象是同一个用户，不是系统里所有绑定到该组的用户；这条也没要求每个组都必须有别名。（§9A.4.1；General，第 3 段：同一用户的别名与组的数量关系）

## 只能用已激活的别名创建绑定

要把一个功能别名与单个 MCPTT 组或一列组建立绑定。

用于创建绑定的功能别名必须已激活。激活是创建的前提，不是创建的结果，也不表示系统已经替用户建立了绑定。（§9A.4.1；General，第 4 段：Only the activated functional aliases … for creating a binding）

## 用户提出要求，客户端向参与功能发起创建请求

MCPTT 用户在客户端请求把自己的功能别名绑定到组。

MCPTT 客户端针对这名用户发起创建绑定的请求，接收方向是参与 MCPTT 功能（participating MCPTT function）。这里规定的是创建请求的逻辑目标，不说明网络下一跳或最终存储位置，也不确认绑定成功。（§9A.4.2.1.1；Client procedures / General，唯一正文段：触发者、请求目的、发起方和目标功能）

## 适用边界

这两条只给出绑定范围、创建条件和发起方向。不能把同一用户的限制扩大到所有用户，也不能把创建绑定的激活条件直接套到解绑上。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照 Stage 2：绑定和解绑的信息流分别列出哪些组与别名。](functional-alias-group-binding-information-flows.md)
- [查用户配置档里控制绑定请求的规则。](functional-alias-user-profile-group-binding.md)
- [另看别名激活：客户端怎样请求改变别名状态。](publish-mcptt-functional-alias-status-change.md)
- [查客户端怎样提交绑定请求](bind-activated-functional-alias-to-mcptt-groups-from-client.md)
