# 私呼转发后，新 INVITE 填哪个被叫？转发序号和两份清单怎么维护？

接到转发请求后，客户端按新目标发 INVITE，但要留下“从哪一跳转来”的记录。两份清单区分转发原因，序号却跨两份清单连续计数。

**适用范围：** Rel‑20，TS 24.379 V20.1.0，Stage 3。在网、按需建呼、有话权控制；角色为发起侧 MCPTT 客户端。

### 用户发起从 0 起，转发时递增

用户请求发起私呼时，客户端须把 `forwarding-sequence-number` 设为 0。接受转发再发起时须递增；第一次转发为 1，此后即时和其他转发共用总次数，不各自从 1 计数。

### 新目标和继承的开始方式

**条件：** 接受执行私呼转发。

新 INVITE 的资源清单把来信 mcptt-info 的 `mcpttinfo/mcptt-Params/anyExt/forwarding-target-id` 用作被邀请用户的 MCPTT ID；`Priv-Answer-Mode` 沿用被转发通话的值。须将 `call-to-functional-alias-ind` 设为 false。这个指示描述本跳寻址，不抹去此前使用的别名。

### 按原因向一份清单追加一条记录

**条件：** 收到用于终止侧私呼转发的 SIP MESSAGE，并按所带 `forwarding-reason` 分支。

immediate：在 `forwarding-immediate-list` 追加条目；no-answer 或 manual-input：在 `forwarding-other-list` 追加条目。条目含被转发用户的 MCPTT ID，并在 `anyExt` 中记录本跳序号；后一类还须在入站消息有 `forwarding-reason` 时把该原因原值写入。不能把其他值自动划入后一类。

### 每跳记录中哪些数据来自入站 MESSAGE

**条件：** 转发原因命中 immediate、no-answer 或 manual-input，正在追加相应条目。

来信提供哪项，就在新增条目的 `anyExt` 中保留哪项：`forwarded-by-mcptt-id`、`forwarded-by-functional-alias`、`forwarding-target-orig-id`（原目标）、`forwarding-target-is-functional-alias`（原目标是否为别名）、`forwarding-target-id`。不是把未给的标识补成本机身份。

### 两份清单随请求发送，暂存到最终响应

**条件：** 接受转发后发起新私呼。

发起客户端须将 `forwarding-immediate-list` 和 `forwarding-other-list` 都缓存到收到该 INVITE 的最终响应。新 INVITE 的 mcptt-info 内使用 `session-type=private`；`anyExt` 包含 `call-forwarding-ind=true` 和这两份清单。只有需要给出活动别名时才写 `functional-alias-URI`；只有用户申请应用优先级时才写 `user-requested-priority`。

### 恢复原被叫别名，而不是拿新目标 ID 顶替

**条件：** 接受转发；收到的 MESSAGE 的 `anyExt` 含 `forwarding-target-is-functional-alias`，且其值为 true。

须在新 INVITE 的 mcptt-info 的 `anyExt` 中写 `called-functional-alias-URI`，其值取来信的 `forwarding-target-orig-id`。该值记录原别名；资源清单内本次被邀用户仍按 `forwarding-target-id` 取值。

**另查：** [私呼业务寻址与 SIP 路由](on-demand-private-originating-invite.md)；[转接如何带 Replaces](on-demand-private-originating-answer-mode-transfer.md)；[480 后等不到转发通知如何应答](on-demand-private-originating-responses.md)。

这里只处理主叫接到转发请求后的建呼字段。不用 183 临时响应提前清空清单，也不从本条推断被叫是否接受转发。步骤 14C c(iv) 在 forwarding-target- orig-id 的连字符后多排一空格；并列的 b(iv) 和 e(ii)F 均写 forwarding-target-orig-id。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§11.1.1.2.1.1（发起客户端）。[结构化记录](on-demand-private-originating-forwarding.json)
