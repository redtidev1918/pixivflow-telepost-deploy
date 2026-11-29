# 当前生产状态

截至 2026-11-29 的运行验收更新（PixivFlow 3.10.1 与 TelePost 2.85.1 已上线）。
业务主题、别名与 target 示例均匿名化；真实身份只从私有配置读取。

## 配置基线与运行证据

| 组件 | 仓库配置基线 | 运行证据边界 |
| --- | --- | --- |
| TelePost | `versions.json`: 2.85.1（[#319](https://github.com/redtidev1918/pixivflow-telepost-deploy/pull/319)） | 11-29 `/health` = 2.85.1 / `a92e112c7ee1`，双 Bot 就绪、两路 inbox 无积压，HTTP 冒烟 4/4、容器内 doctor 24/24 |
| PixivFlow scheduler | `fly/deploy.pixivflow.toml`: 3.10.1 | 11-22 `/health` = 3.10.1 / `c809d10e8339`，256 MiB，空闲自停已观测 |
| TelePress（TelePost 内嵌） | `docker/telepost.Dockerfile`: 0.18.1 | 11-05 `/health` 实测进程内 telepress_version 0.18.1（rich markdown true） |

修改生产前读取实际 pin、镜像、runtime revision 与健康状态；发行、配置与运行版本分别验收。

## 活跃故障、阻断与待核验

- **2026-11-29 TelePost 2.85.1 正式部署 VERIFIED。** [v2.85.1](https://github.com/redtidev1918/TelePost/releases/tag/v2.85.1) 的 8 个 GitHub 产物齐全，PyPI 和 GHCR 匿名读取均返回 HTTP 200。[Fly 部署任务](https://github.com/redtidev1918/TelePost/actions/runs/46214923569) 通过，线上镜像架构摘要为 `sha256:e37d4b4802118fc4c237e95abc6c9155e475517a013bf6aa3a74482cfeef89b0`。Mini App 资源包含投稿历史和审核修复，已恢复的历史归属在部署后仍可读。旧稿若没有可核实归属，仍需从 Telegram 私聊回执核对。
- **2026-11-29 Mini App 手动部署，运行验收 VERIFIED。** [TelePost #404](https://github.com/redtidev1918/TelePost/pull/404) 叠加在 #403 上，提交 `04c42a58bee099677a7ee234a31439117f59baf0` 的 14 项适用 CI 均通过。GitHub 与 VPS Gitea 的 `codex/miniapp-workflow-fixes` 分支指向同一提交。Fly 机实例的镜像摘要为 `sha256:418f2916ec962cdd0c5a1bc6fb917108d19f508d482c3bf42c0f9fa84c630db3`。已从线上页面回读包含两项修复的 Mini App 资源，双 Bot 的直发历史接口均拒绝未认证请求。Telegram 账号内的投稿历史与审核操作仍待验收。
- **2026-11-29 TelePost 2.85.0 部署 VERIFIED。** [#399](https://github.com/redtidev1918/TelePost/pull/399) 的私聊附件建稿功能随 [2.85.0](https://github.com/redtidev1918/TelePost/releases/tag/v2.85.0) 上线，GitHub 8 个产物、PyPI 和 [Fly 部署](https://github.com/redtidev1918/TelePost/actions/runs/46180723364) 均已回读。父发行任务读取 Fly 子任务时收到 HTTP 404，汇总标为失败，Fly 子任务与线上版本已独立核对。真实 Telegram 私聊验收等待测试账号登录，机内 doctor 和 Fly 日志等待 Fly CLI 登录。
- **2026-11-22 超时告警与执行预算。** 当天生产两条路由只有终态汇总地址。
  通用超时告警没有目标，终态汇总则等待同班插画投递收敛。PixivFlow
  [#247](https://github.com/redtidev1918/PixivFlow/pull/247) 启用可选的无进展计时，
  超时时按班次入队告警，由独立通知发送路径出队。未完成执行记为 `execution_timeout`，
  已完成的稿件与可重试投递意图继续按原账本收敛。
- **PixivFlow 配置与只读验收 VERIFIED。** [#313](https://github.com/redtidev1918/pixivflow-telepost-deploy/pull/313)
  固定 3.10.1 / `c809d10e8339`，两班启用连续 15 分钟无进展和总执行 45 分钟上限。
  Fly 保持 256 MiB、10:00 / 11:00，热重载 generation 1 → 2。两个认证通知入口均
  对空文本返回预期的 HTTP 400，没有投递诊断消息。回滚使用旧镜像 3.10.0，
  并恢复 `/app/data/production.json.bak-schedule-budget-20261122`。
- TelePost [#395](https://github.com/redtidev1918/TelePost/pull/395) 区分待发送和已发送回执，
  待发送返回可重试的 HTTP 503。2.84.15 发行、PyPI、自动部署和只读验收 VERIFIED，
  回滚点为 2.84.14 / `9c8752ab`。真实告警与小说提交要等自然周期或实际故障验收。
  Pin 与发行产物已核对，PixivFlow 发布后
  的下载页刷新和独立文档调度失败，与当前 worker 的线上版本核验分开跟踪。
- **2026-11-22 任务错峰，配置回读 VERIFIED，首个自然周期待验收。** 11-01 至
  11-21 两班每天都在北京时间 10:00 受理并成功。11-22 仍在同一分钟受理，
  10:05 插画已入投递队列。10:05 → 10:06 可用内存约 62 → 19 MiB，
  10:07 起 CPU I/O 等待约 97%，只读系统盘持续约 16 MiB/s、99% busy，数据卷
  I/O 很低。同期无 CPU 配额限流、无 OOM kill。内存压力下反复读回文件页是候选
  机制，事发时没有进程级缺页证据。两班同次唤醒是已确认的配置问题。
- 小说在 PixivFlow 的 `pixiv_download` 阶段超出执行预算，未进入 TelePost 审核。
  插画意图保留在 outbox，13:00 worker 到达运行上限，14:57 再次唤醒后原意图
  获 HTTP 201，终态通知获 HTTP 200，TelePost 回读审核已发布。
- [#309](https://github.com/redtidev1918/pixivflow-telepost-deploy/pull/309) 合并（`30fee52`）。
  cron-job.org 下一次排程分别 10:00 / 11:00，Cloudflare 部署 `f12d6186` 下
  10:02 / 11:02（已从 Worker 回读），GitHub 主分支对应 10:35 / 11:35。
  Fly 3.10.0 保持 256 MiB，持久卷配置逐字节回读通过，热重载 generation 1 → 2。
  回滚点为 `/app/data/production.json.bak-stagger-20261122`；回滚卷后同时恢复主时钟、
  Cloudflare 旧配置及 GitHub watchdog。首个自然周期检查触发、可用内存、小说执行、
  投递受理和审核群通知。
- 小说在线阅读补偿：11-02 条目仍为 IN_PROGRESS；TelePress #83、TelePost #380、Deploy #298 的发行、部署及原帖补偿状态须重新核对。配置版本变新不证明补偿完成。
- 隐私清理：GitHub 内部缓存、旧 PR 引用及外部 fork/副本仍需外部验收，禁止宣称全部副本已消除。
- PixivFlow 3.10.0：10-30 记录的下一自然周期候选效果需外部验收。
- 历史 inbox 死信（bot1:8 / bot2:7）在 10-31 记录中仍属遗留问题；11-05 botN health 显示 inbox pending 0 / dead_24h 0，但历史死信计数口径未经机内 doctor 复核。
- 历史条目中的 Pending、KNOWN_DEBT、BLOCKED、人工验收并未因归档自动关闭。涉及相关领域时先检索归档并查后续证据；无法确认的保持 UNKNOWN，不推断通过。

## 回滚

2.85.1 正式部署前验证过的运行镜像为 `registry.fly.io/telesubmit-multi-bot@sha256:418f2916ec962cdd0c5a1bc6fb917108d19f508d482c3bf42c0f9fa84c630db3`（`04c42a5`）。

11-29 Mini App 手动部署前的运行镜像为 `registry.fly.io/telesubmit-multi-bot@sha256:55c1e8aa9595e16d9ccc44f168c7f04219828d5f72d2a6543e2296f5063587de`（`8f32f9d`）。本次直发归属使用可空列的增量迁移，回滚镜像无需还原数据库。

TelePost 2.85.0 的回滚点为 `ghcr.io/redtidev1918/telepost:2.84.15` / `9591b5f52c8b`。按 [升级与回滚](upgrades.md) 核对生产状态与卷备份后操作。

11-05 交接记录的 TelePost 回滚基线为 2.84.13；这是历史记录，执行前核对当前部署、镜像与卷备份，并按 upgrades.md 的正式流程操作。禁止仅凭旧版本号执行回滚。

## 历史与更新规则

[完整历史与原始证据](../archive/production-state-2026-11-03.md) 保留所有原始日期、PR、提交、验收与待办，未删除内容。
按日期、PR、故障关键词检索相关段落；不要默认加载全文。旧链接的章节可在归档中按原标题定位。

本文件是唯一当前摘要，不新增平行 CURRENT.md。新证据更新本页的版本、活跃问题、阻断和回滚基线；已结束事件的详细过程放 docs/archive/，保留证据链接。归档不进入用户导航。
