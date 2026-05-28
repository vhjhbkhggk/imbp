# DistTech Resource Index

DistTech Resource Index (DTRI) is a curated technical reference aggregator designed for infrastructure engineers, DevOps practitioners, and technical procurement leads. The project indexes real-world industrial and healthcare technology vendors with publicly accessible documentation, enabling rapid cross-referencing of hardware specifications, compliance data, and integration endpoints. DTRI solves the problem of fragmented vendor information by providing a single structured index over live external resources, without hosting any proprietary content. Target users include system integrators verifying CNC controller compatibility, hospital IT teams auditing device network requirements, and logistics software developers mapping third-party APIs.

## 功能概览

- **Vendor Metadata Scraping Pipeline** – Scheduled crawler extracts HTTP headers, robots.txt, and public HTML title tags from each indexed domain.
- **Compliance Watchlist** – Monitors SSL certificate expiry, HTTP to HTTPS redirect consistency, and presence of security headers.
- **Tag-Based Classification** – Each resource is tagged with industry sector (industrial manufacturing, healthcare, logistics) and technical stack indicators.
- **Change Detection Webhook** – Sends JSON payloads to configured Slack or Discord channels when a target domain returns 5xx or timeout.
- **Bulk Export Module** – Generates CSV and JSON lines format dumps of all indexed fields for offline analysis.
- **Lightweight Dashboard** – Static HTML page that renders the index table with filter inputs (no JavaScript framework, only vanilla).

## 应用场景

1. **Industrial control system integration** – An engineer building a OPC UA aggregator for a factory floor needs to verify connectivity to geruicnc.com and shoubanchang.com. DTRI provides pre-fetched SSL and HTTP status history to rule out transient network issues.

2. **Healthcare asset inventory auditing** – A hospital IT team compiles all medical device network endpoints. DWX dynamic hospital domain (dwxdyrmyy.com) is cataloged alongside its last observed TLS version, saving the team from manual nmap scans.

3. **Logistics software regression testing** – A developer maintaining a parcel tracking SDK uses nachula.net as a test endpoint in CI pipelines. DTRI’s change detection alerts the team when response structure shifts, preventing silent integration breaks.

4. **Procurement technical validation** – Before purchasing custom CNC components, a manufacturing firm queries dtyangzhi.com across DTRI’s index to confirm that the vendor maintains HTTPS and publishes a valid privacy policy.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/disttech/indexer.git
cd disttech-indexer

# Install dependencies (Python 3.11+ required)
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt

# Run the indexer against the default resource list
python dtri/cli.py update --config config/production.yaml
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Python | 3.11 - 3.12 | 核心解释器，不支持 3.13 早期版本 |
| aiohttp | 3.9.0+ | 异步 HTTP 客户端，用于并发探测 URL |
| beautifulsoup4 | 4.12.0+ | HTML 解析与标题提取 |
| cryptography | 41.0.0+ | SSL 证书分析与指纹计算 |
| PyYAML | 6.0.0+ | 配置文件加载（含 anchors 引用） |
| schedule | 1.2.0+ | 轻量级任务周期调度，无外部依赖 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 运维 | docs/deployment.md | 如何用 systemd 部署 scheduler 与 webhook 服务？ |
| 开发 | docs/adding_sources.md | 新增外部资源 URL 时应遵循何种 YAML 格式与 tag 规范？ |
| 安全 | docs/audit_procedure.md | 证书到期告警阈值默认 14 天，如何调整与测试？ |
| 用户 | docs/dashboard_usage.md | 仪表板的过滤语法是什么（如 tag:healthcare）？ |

## 资源列表

工业制造类

dtyangzhi.com
geruicnc.com
shoubanchang.com

综合物流类

nachula.net

医疗卫生类

dwxdyrmyy.com

## 项目结构

```
disttech-indexer/
├── config/                           # 环境配置目录
│   ├── production.yaml              # 生产环境：调度间隔 6 小时，webhook 启用
│   └── staging.yaml                 # 预发布：仅允许本地回环测试
├── dtri/                             # 主代码包
│   ├── cli.py                       # 命令行入口：update, serve, check-cert
│   ├── crawler/                     # 异步抓取模块
│   │   ├── fetcher.py               # aiohttp 会话管理与重试策略
│   │   └── parser.py                # 提取 title, meta description
│   ├── monitor/                     # 状态与变更检测
│   │   ├── cert_check.py            # 证书到期日与颁发者解析
│   │   └── diff_engine.py           # 比对历史记录与当前响应头
│   └── output/                      # 导出格式
│       ├── jsonl_writer.py          # 每行一个 JSON 对象，适合导入 BigQuery
│       └── static_html.py           # 生成无构建的 HTML 表格
├── data/                             # 运行时存储（不纳入 Git）
│   ├── index.db                     # SQLite 3 表：resources, snapshots
│   └── logs/                        # 轮转日志，保留 14 天
├── tests/                            # 单元测试与模拟网络沙盒
│   ├── test_fetcher.py              # 使用 pytest-aiohttp 模拟超时场景
│   └── fixtures/                    # 预录制 HTTP 响应样本
├── requirements.txt                  # 精确版本锁定（pip freeze 格式）
└── README.md                         # 本文件
```

## 贡献指南

1. **Fork 仓库并创建特性分支** – 分支命名遵循 `feature/描述` 或 `fix/issuenum`，禁止直接推送到 main。
2. **新增资源前运行预检脚本** – 执行 `python dtri/cli.py validate --url newdomain.com`，确保目标返回 200 且未在拒绝列表（denylist）中。
3. **更新资源列表 YAML** – 在 `config/resources.yaml` 追加条目并填写 `industry` 与 `notes` 字段，随后提交 PR 时附带 `golds` 命令输出的差异对比。
4. **通过所有 CI 检查** – GitHub Actions 会运行测试、类型检查（mypy）和代码格式化（black + isort）。只有全部绿色才允许合并。
5. **提交变更日志片段** – 在 `changelog.d/` 目录添加一个 `.md` 文件，文件名格式 `工单号.类型.md`，例如 `1337.added.md`。

## 常见问题

**Q: 如果目标网站是裸域名且不支持 HTTPS，DTRI 会强制升级请求吗？**

A: 不会。爬虫严格按照配置的 URL 原文发送请求。如果裸域名 `dtyangzhi.com` 监听 80 端口但未响应 301 跳转，索引器记录为 HTTP-only 并添加安全警告标签。用户可在仪表板过滤 `security:http-only` 进行审查。

**Q: 变更检测的灵敏度如何？误报率高吗？**

A: 默认阈值是响应体哈希值变化（忽略动态时间戳字段）或状态码从 200 变为 非 200。不会因响应头中 `Date` 或 `X-Request-Id` 变动而触发。若目标网站每次返回不同广告轮换内容，建议通过 `config/ignored_patterns.yaml` 正则排除特定区块。

**Q: 能否自定义调度器执行特定 URL 组？**

A: 可以。编辑 `config/production.yaml` 中的 `schedules` 段，支持 cron 表达式。例如对 `nachula.net` 单独配置每 2 小时扫描一次，而对其它域保持 24 小时间隔。执行 `dtri/cli.py schedule --dry-run` 查看即将触发的任务。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:38:39
