# 取消历史位置上报：谁要写请求人 ID，哪个响应会确认取消范围？

Rel‑20 TS 23.280 V20.5.1（Stage 2），在网位置管理。取消的是历史位置上报。LMC 是位置管理客户端，LMS 是位置管理服务器。读这些表先看发送方和接收方，再分请求与响应：即使箭头相同，字段也不相同。

## LMC → LMS 的请求：上报者和要求取消的人都要写

LMC 向 LMS 发历史位置上报取消请求。

有两行同名的 MC service ID，都是 M（必填）。第一行写上报位置的 MC 业务用户，第二行写请求取消的 MC 业务用户。取消类型（Cancellation type）是 O（可选）；表中举例区分从上报 LMC 取消、从 LMS 取消、从两者取消。没有把这三个例子定义为封闭枚举，也没有给省略时的默认值。（§10.9.2.15；表 10.9.2.15-1 两行 MC service ID（M）及 Cancellation type（O））

## 另外两种请求都要上报者 ID，请求人一行却不同

LMS 向 LMC 发请求，或 MC 业务服务器向 LMS 发请求。

两表中的上报者 MC 业务 ID 都必填。LMS → LMC 的请求只有这一项。MC 业务服务器 → LMS 的请求另列请求取消的用户 ID，在这个方向标 O（可选）；而 LMC → LMS 请求里的请求人 ID 是必填。两表都没列取消类型。（§10.9.2.15；表 10.9.2.15-2 全表：上报者 ID（M）、表 10.9.2.15-3 全表：上报者 ID（M）、请求人 ID（O））

## LMC → LMS 的响应：只有上报者的身份列表

同样是 LMC 发给 LMS，这次发送的是历史位置上报取消响应，不是请求。

唯一信息元素是 MC service ID list（M）。列表列的是上报位置的那名用户的业务身份，例如其 MCPTT、MCData、MCVideo ID，不是取消请求人列表。这张表没有单列 Response 或取消类型。（§10.9.2.16；表 10.9.2.16-1 唯一一行：MC service ID list（M）及其描述）

## LMS → LMC 的响应：明确确认从哪一侧取消

LMS 向位置管理客户端返回取消响应。

上报者的 MC 业务 ID 和 Response 都必填。Response 确认从上报 LMC 取消、从 LMS 取消，还是从上报 LMC 和 LMS 两者取消。它不是原请求中可选的 Cancellation type 字段；六张表中，只有这一张响应表列出这种范围确认。（§10.9.2.15、§10.9.2.16；表 10.9.2.16-2 两行：上报者 ID（M）、Response（M）、对照表 10.9.2.15-1 的 Cancellation type（O）及表 10.9.2.16-1、10.9.2.16-3 的响应字段）

## LMS → MC 业务服务器的响应：只有一个上报者 ID

响应的接收方是 MC 业务服务器，不是位置管理客户端。

唯一信息元素是上报者的单个 MC 业务 ID（M），不是 LMC → LMS 响应的 ID 列表。表中没有单列请求人、Response 或取消类型；不能从这个 ID 读出确认的是上报 LMC、LMS 还是两者。（§10.9.2.16；表 10.9.2.16-3 全表：MC service ID（M）；对照表 10.9.2.16-1、10.9.2.16-2）

## 适用边界

这两条说的是取消历史位置上报，不是取消位置订阅；不能据此认定设备或服务器里已经保存的位置记录随之删除。六张表给出信息元素，没有定义删除策略、默认取消类型、成功码或处理时限。表号不是固定执行顺序。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [区分：取消位置订阅时，哪些响应要按用户返回结果？](location-subscription-cancel-identities-and-results.md)
- [区分：LMC 不上报时，什么条件控制保存位置？](location-reporting-roles-and-configuration.md)
- [历史位置状态：查报告条数和测量时段，不是取回坐标](location-history-status-requests-and-reports.md)
- [取回已存位置：怎样选报告，怎样识别上报人和测量时间？](stored-location-history-request-and-report.md)
