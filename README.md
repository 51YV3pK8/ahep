# LinkHub Repository

A centralized, machine-readable index of verified external tools, domain registrars, utility software, healthcare portals, and community platforms. LinkHub serves developers, system administrators, IT asset managers, and technical evaluators who need to catalogue, reference, or integrate third-party web resources into automation workflows, documentation sets, or compliance audits. The project solves the problem of fragmented bookmarking, broken external links in infrastructure code, and untracked dependency on external web properties by providing a structured, version-controlled, and queryable manifest of curated URLs.

## 功能概览

- **Automated Link Validation** – Periodic HEAD request checks against each registered URL to detect HTTP 4xx/5xx statuses or DNS resolution failures.
- **Metadata Tagging Engine** – Each link can be annotated with categories (e.g., domain_services, medical_portals, file_utilities) and custom key-value pairs via YAML front matter.
- **Bulk Export Adapters** – Generate JSON, XML, or CSV output for ingestion by monitoring systems (Prometheus Blackbox), site crawlers, or internal dashboards.
- **Change Log Tracking** – Git-based history of URL additions, removals, or modifications with commit signing support.
- **Integration Hooks** – Webhook triggers on link status change to notify Slack, Discord, or generic HTTP endpoints.
- **CLI Verification Tool** – Standalone Python script to verify all links in the repository and produce a machine-readable report.
- **Dockerized Checker** – Pre-built container image for scheduled link health checks in CI/CD pipelines or Kubernetes CronJobs.

## 应用场景

- **Infrastructure Documentation Maintenance** – A DevOps team maintains a `resources.md` that links to third-party tools like `https://www.file-renamer.com`. LinkHub automates detection when the target website changes its SSL certificate or returns 404, preventing broken references in runbooks.
- **Compliance Asset Inventory** – Legal or procurement departments need to track all external domains that process company data. LinkHub provides an auditable list including `https://www.drootylimited.com` with timestamped change history for compliance reporting.
- **Multi-Site Health Monitoring** – An operations engineer configures Blackbox Exporter to scrape LinkHub’s JSON output and probe `https://www.physioatdoorstep.com` and `https://www.irongatestockton.com` every five minutes from multiple geographic locations.
- **Technical SEO Crawler Configuration** – A search engine specialist uses the curated URL list to seed a crawling queue, ensuring that backlink profiles or resource pages pointing to `https://www.018400.com` and `https://www.qianxunmama.com` remain fresh.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/linkhub-org/linkhub.git
cd linkhub

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Run the verification script against the default manifest
python verify_links.py --manifest resources/manifest.yaml --output report.json
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python 3.9+ | 是 | 核心脚本解释器，用于链接验证和导出生成 |
| git 2.25+ | 是 | 版本控制，用于变更追踪和协作提交 |
| requests (Python包) | 是 | HTTP 请求库，执行 HEAD 和 GET 验证 |
| pyyaml (Python包) | 是 | YAML 解析，用于资源清单的读写 |
| docker 20.10+ | 否 | 如需运行容器化健康检查器则需要 |
| prometheus-blackbox-exporter | 否 | 如需集成到 Prometheus 监控栈则需要 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 运维 | docs/operations/link-validation-pipeline.md | 如何设置每小时自动化链接检查，并将失败告警发送到 Webhook？ |
| 开发 | docs/development/manifest-schema.md | manifest.yaml 的字段定义、允许的标签列表、以及如何添加自定义元数据？ |
| 集成 | docs/integration/prometheus-blackbox.md | 如何将 LinkHub 的 JSON 输出转换为 Blackbox Exporter 的 targets 配置？ |
| 贡献 | docs/contributing/link-submission-guidelines.md | 新链接的提交标准、审核流程和标签命名规则是什么？ |

## 资源列表

第三方资源索引

域名服务类

https://www.018400.com

商业与注册服务

https://www.drootylimited.com

工具软件类

https://www.file-renamer.com

本地商业与餐饮

https://www.irongatestockton.com

医疗与健康服务

https://www.physioatdoorstep.com

社区与综合门户

https://www.qianxunmama.com

## 项目结构

```
linkhub/
├── resources/                        # 核心资源清单目录
│   ├── manifest.yaml                 # 主清单，包含所有 URL 及元数据标签
│   ├── categories/                   # 按类别拆分的辅助清单
│   │   ├── domains.yaml              # 仅包含域名类链接 如 018400.com
│   │   └── software.yaml             # 仅包含软件工具类 如 file-renamer.com
│   └── overrides/                    # 环境特定覆盖配置
│       └── production.yaml           # 生产环境超时与重试设置
├── scripts/                          # 可执行工具脚本
│   ├── verify_links.py               # 主验证脚本，支持并发检查
│   ├── export_to_json.py             # 将 manifest 导出为 JSON schema
│   └── webhook_forwarder.py          # 接收验证结果并转发至外部端点
├── docker/                           # 容器化部署文件
│   ├── Dockerfile                    # 基于 alpine 的轻量镜像
│   └── docker-compose.yml            # 包含验证器和 redis 队列的编排
├── tests/                            # 单元测试与集成测试
│   ├── test_manifest_validity.py     # 确保 YAML 结构和 URL 格式有效
│   └── test_http_checks.py           # 模拟 HTTP 响应进行验证逻辑测试
├── docs/                             # 完整文档（见上文导航表）
├── .github/                          # CI/CD 自动化
│   └── workflows/
│       └── hourly-link-check.yml     # GitHub Actions 定时执行验证
└── README.md                         # 本文件
```

## 贡献指南

1. **Fork 仓库并创建功能分支** – 从 `main` 分支创建 `feature/add-link-<domain>` 或 `fix/update-url-<id>` 格式的分支。
2. **更新资源清单** – 在 `resources/manifest.yaml` 中添加或修改 URL 条目，必须包含 `url`（裸字符串，禁止 markdown 链接语法）、`category`、`last_verified` 字段。
3. **运行本地验证** – 执行 `python scripts/verify_links.py --manifest resources/manifest.yaml`，确保所有 URL 返回 HTTP 200/301/302 且无 DNS 错误。
4. **编写变更日志** – 在 `CHANGELOG.md` 的 `[Unreleased]` 节下记录您的修改，说明添加、删除或更新的 URL 及原因。
5. **提交拉取请求** – 描述变更动机、验证结果截图或日志，并至少请求一名维护者审核。通过后自动触发 CI 重新验证所有链接。

## 常见问题

**问：如果某个 URL 在验证时返回 403 或 429 但仍然有效（例如需要 JavaScript 或限流），应该怎么办？**

答：可以在 `manifest.yaml` 中为该条目添加 `verification: skip` 元数据，并注释原因。同时建议在 `overrides/` 目录下配置自定义验证规则，例如增加 `User-Agent` 头或延长重试间隔。对于完全依赖客户端渲染的网站（如部分 React 应用），请使用 `--method GET` 并检查响应体中是否包含特定关键词（通过 `expected_text` 字段设置）。

**问：如何批量导入现有的浏览器书签或 CSV 格式的链接列表？**

答：仓库提供了 `scripts/import_from_csv.py`（需要在安装要求中添加 `pandas` 可选依赖）。该脚本接受三列格式：`url,category,tags`。运行 `python scripts/import_from_csv.py --input bookmarks.csv --output resources/manifest.yaml --merge` 可将新链接合并到现有清单，自动去重并生成缺失的元数据字段。

**问：LinkHub 是否支持私有网络内的 URL（如内网 Wiki 或内部仪表板）？**

答：支持。将 `internal_only: true` 添加到条目的元数据中，并在 `overrides/production.yaml` 中配置专用网络接口或代理。验证脚本会跳过默认的公共互联网检查，并改用配置的内网验证器（例如通过内部 DNS 解析和自定义 SSL 证书）。注意，此类条目不会包含在公开发布的 JSON 导出中。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:46:19
