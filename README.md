<p align="center">
  <img src="assets/header-sage-pixel-v6.png" width="100%" alt="lr / radianceded — 灰绿像素旧城与乌鸦，静态名片" />
</p>

<p align="center">
  苏州大学软件工程本科生，关注 AI Agent 基础设施与高并发后端开发。<br />
  参与过跨会话语义记忆、高并发直播后端、保险垂类 Agent 与真实业务系统的开发与交付。
</p>

<p align="center">
  <a href="https://radianced.cn/profile">Personal Webpage</a>
  &nbsp; · &nbsp;
  <a href="mailto:ranliang939@gmail.com">ranliang939@gmail.com</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/radianceded?tab=repositories">Repositories</a>
  &nbsp; · &nbsp;
  Soochow University · Class of 2028
</p>

<p align="center">
  <a href="#selected-work">Selected Work</a> &nbsp; / &nbsp;
  <a href="#open-source">Open Source</a> &nbsp; / &nbsp;
  <a href="#toolkit">Toolkit</a>
</p>

---

## Selected Work

### 01 · [Semantix](https://github.com/Gnosil/semantix)

**AI Agent 跨会话记忆与语义缓存** · 开源协作（GitHub 800+ stars · Top 1 committer）

让 Agent 在跨会话场景中复用已验证的知识与执行轨迹，减少重复探索与上下文膨胀。

**我的参与** · 确定性记忆切片压缩（精简至动作/路径/验证命令，总长 ≤1.8KB，输出 Token 降 22.9%、成本降 34.8%）、BM25 + 向量双路混合检索（LoCoMo Hit@10 58.9% → 70.0%，默认本地 BM25 按需开启并支持降级）、Fail-Closed 文件依赖校验复用，以及 Codex / dsh / Qoder 等原生记忆插件集成。  
**关注的问题** · 记忆复用的适用边界、前缀缓存稳定性、执行开销与防过期毒化。

[浏览源码 →](https://github.com/Gnosil/semantix) &nbsp; · &nbsp; [查看我的提交 →](https://github.com/Gnosil/semantix/commits/main/?author=radianceded)

<br />

### 02 · [GoliTube](https://github.com/radianceded/GoliTube)

**Go 高性能直播弹幕后端系统** · 个人项目 · `Go · Gin · WebSocket · Redis · Kafka · MySQL`

从零构建并完成压测调优的实时弹幕后端，覆盖海量长连接治理、跨实例广播、异步幂等落库与高可用容灾。

**核心设计** · 256 有界队列单写协程与慢连接淘汰、连接令牌桶 + Redis Lua 固定窗口双层限流；保持 Kafka `acks=all` 同步确认不变，实现 Producer 按分区合批、消费端 3 分区并行批量写库与不可重试 DB 错误降级逐条剥离死信、房间级下行合包（50 条/20ms），以及事务提交后切换随机版本号隔离并发旧值回填。  
**压测与验证** · 同机压测下 2,000 TPS 多房间 P99 从 34.7s 降至 138ms（0 缺失、0 积压）；千人热点单房间投递从 4.1 万/秒升至 15.5 万/秒（P99 57.8s → 114ms），单机稳定维持 15,000 长连接；MySQL 停服恢复后积压自动补存且 0 重复。

[浏览源码 →](https://github.com/radianceded/GoliTube) &nbsp; · &nbsp; [在线体验 →](https://radianced.cn/) &nbsp; · &nbsp; [压测报告 →](https://github.com/radianceded/GoliTube/blob/main/docs/loadtest-report-20261122.md)

<br />

### 03 · Baoduile

**保险垂类 Agent 应用** · 实习项目 · 私有仓库

面向保险业务中的复杂单据解析、结构化校验与长期记忆召回，提升垂类 AI 应用的准确率与稳定性。

**我的参与** · VLM + OCR 协同解析与代码层 Schema/证据绑定校验（字段准确率 83.3% → 89.7%）；Embedding 进程内 LRU+TTL 缓存与最小堆 TopK 筛选优化；「向量 → LIKE → 最近记录」三级降级与并行画像召回（Embedding 全量故障注入下主对话成功率 100%）。  
**关注的问题** · 强事实场景防幻觉、检索退化与外部模型故障下的可用性兜底。

<sub>PRIVATE REPOSITORY / 仅展示项目概要</sub>

<br />

### 04 · [Gathere](https://github.com/radianceded/Gathere)

**公平聚会选址工具** · 个人项目

结合参与者位置与出行方式，检索候选地点并比较通勤成本，让多人聚会选址更公平。

**核心能力** · 地图检索、路线规划，以及综合通勤时间与公平性差值的排序。  
**接入方式** · FastAPI、MCP Server 与聊天插件。

[浏览源码与文档 →](https://github.com/radianceded/Gathere)

<br />

---

## Open Source

<sub>CONTRIBUTIONS / 代码、实验与产品改进</sub>

### 已合并 / Merged

| Project | Contribution | PR |
| :--- | :--- | :--- |
| [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | 为 `~/.agents/skills` 同步增加按技能选择开关，解耦内外目录并补齐跨文件与数据库失败补偿 | [#20356](https://github.com/CherryHQ/cherry-studio/pull/20356) |
| [prometheus/client_golang](https://github.com/prometheus/client_golang) | 顺序微基准迁移到 Go 1.24 `b.Loop`（多协程用例保留 `b.N`），统一 `benchstat` 命名 | [#2114](https://github.com/prometheus/client_golang/pull/2114) |
| [zzet/gortex](https://github.com/zzet/gortex) | 修正 `claude-sonnet-5` 模型价格配置及对应费用统计单测 | [#786](https://github.com/zzet/gortex/pull/786) |

<details>
<summary><strong>进行中 / Open PRs</strong> — 展开查看 golang-migrate、OpenViking、AgentScope 与 GoFr</summary>

| Project | Proposed contribution | PR |
| :--- | :--- | :--- |
| [golang-migrate/migrate](https://github.com/golang-migrate/migrate) | 增加 `-database-env` 选项，从指定环境变量读取数据库连接 URL，减少命令行参数中的凭据暴露 | [#1461](https://github.com/golang-migrate/migrate/pull/1461) |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 修复删除后的摘要刷新，以及 Windows 辅助文件 URI 路径处理 | [#6201](https://github.com/volcengine/OpenViking/pull/6201) · [#5531](https://github.com/volcengine/OpenViking/pull/5531) |
| [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) | 为 RealtimeAgent 增加上下文用量观测、后台压缩检查点、工具结果限长与重连恢复 | [#2838](https://github.com/agentscope-ai/agentscope/pull/2838) |
| [gofr-dev/gofr](https://github.com/gofr-dev/gofr) | 在 gRPC 指标标签中记录状态码 | [#4349](https://github.com/gofr-dev/gofr/pull/4349) |

</details>

状态与 Stars 核对于 2026-12-05。此处仅展示 Stars ≥ 1,000 的公开仓库贡献；[PR 详情清单](docs/open-source.md) 按同一门槛筛选，并区分已合并、进行中与已关闭未合并的记录。

<br />

---

## Toolkit

<sub>LANGUAGES / TOOLS / MIDDLEWARE</sub>

<p>
  <img src="https://img.shields.io/badge/Go-43554F?style=flat-square&amp;logo=go&amp;logoColor=E3E7E2" alt="Go" />
  <img src="https://img.shields.io/badge/Python-43554F?style=flat-square&amp;logo=python&amp;logoColor=E3E7E2" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-43554F?style=flat-square&amp;logo=typescript&amp;logoColor=E3E7E2" alt="TypeScript" />
  <img src="https://img.shields.io/badge/MySQL-43554F?style=flat-square&amp;logo=mysql&amp;logoColor=E3E7E2" alt="MySQL" />
  <img src="https://img.shields.io/badge/Redis-43554F?style=flat-square&amp;logo=redis&amp;logoColor=E3E7E2" alt="Redis" />
  <img src="https://img.shields.io/badge/Kafka-43554F?style=flat-square&amp;logo=apachekafka&amp;logoColor=E3E7E2" alt="Kafka" />
  <img src="https://img.shields.io/badge/Docker-43554F?style=flat-square&amp;logo=docker&amp;logoColor=E3E7E2" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-43554F?style=flat-square&amp;logo=git&amp;logoColor=E3E7E2" alt="Git" />
</p>

<br />

---

## Contribution Map

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/radianceded/radianceded/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/radianceded/radianceded/output/github-snake.svg" />
  <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/radianceded/radianceded/output/github-snake.svg" width="100%" />
</picture>
