# yuehu - 开源技术资源导航与镜像站聚合系统

yuehu 是一个专注于技术社区周边资源、镜像站与公益性影视文化存档站点的导航与聚合系统。项目定位为开发者与普通用户提供高质量、可访问的替代性资源入口，解决因网络波动、域名变更或区域性访问限制导致的资源不可达问题。目标用户包括技术文档维护者、开源项目镜像站运营方、以及需要稳定访问特定文化内容站点的终端用户。

## 功能概览

- **资源健康监测**：定期探测已收录站点的 HTTP 状态码与响应时间，自动标记疑似失效节点
- **反向代理模板生成**：基于用户提供的原始 URL 自动生成 Nginx/Apache 反向代理配置片段
- **域名变更追踪**：结合外部 whois 数据与社区反馈，更新站点的最新可用域名
- **分类标签系统**：支持对每个资源站点添加类型标签（影视镜像、技术文档、公益存档等）与人工审核备注
- **RSS 订阅源生成**：为每个分类或标签生成独立的 RSS 订阅地址，便于用户订阅变更通知
- **静态站点导出**：将全部聚合数据导出为纯 HTML + JSON 静态文件，可部署于任何 Web 服务器或 CDN
- **API 查询接口**：提供 RESTful API 支持按域名、标签、健康状态等条件检索资源

## 应用场景

1. **个人开发者自建导航页**：开发者可 clone 本仓库，修改资源列表后生成个人使用的技术导航站，避免每次手动搜索常用镜像站。
2. **社区文档镜像补充**：技术文档项目（如某些语言的中文手册）可将本项目的资源列表嵌入其“相关链接”章节，为用户提供额外的访问通道。
3. **网络受限环境下的资源访问**：在部分网络环境中，某些公益或文化类站点可能被阻断，用户可通过本项目提供的反向代理模板快速搭建本地中转。
4. **站群运营方的状态看板**：若用户同时运营多个资源站点（例如列表中的多个.org域名），可使用本项目的健康监测模块统一查看所有站点的可用性。

## 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/yuehu-org/yuehu.git
cd yuehu

# 2. 安装依赖（Python 3.9+ 推荐）
pip install -r requirements.txt

# 3. 初始化数据库并运行监测任务
python yuehu/cli.py init
python yuehu/cli.py scan --output report.json
python yuehu/cli.py serve --port 8080
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python >= 3.9 | 是 | 核心运行时，用于调度监测任务与API服务 |
| SQLite 3 | 是 | 默认数据库引擎，存储资源元数据与历史状态 |
| curl / wget | 是 | 用于外网探测的回退方案，当requests库失败时调用 |
| Nginx >= 1.18 | 否 | 如需使用自动生成的反向代理模板，建议安装 |
| Redis >= 6.0 | 否 | 可选，用于分布式任务队列（多节点部署时） |
| certbot | 否 | 若为生成的代理模板配置自动HTTPS，需要certbot支持 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | docs/user-guide.md | 如何添加私有资源、如何修改监测频率、如何导出静态站点？ |
| API 参考 | docs/api-reference.md | 资源查询接口的参数格式、认证方式、返回字段含义？ |
| 运维部署 | docs/deployment.md | 如何在 Docker 中运行、如何对接 systemd 定时任务、如何配置 HTTPS？ |
| 贡献规范 | docs/contributing.md | 提交新资源时的审核标准、域名变更的提交流程、PR 模板要求？ |
| 故障排查 | docs/troubleshooting.md | 监测任务报 SSL 错误、部分域名超时、数据库锁问题的处理方法？ |

## 资源列表

当前版本已收录以下原始资源入口。条目按功能倾向分组，但所有 URL 均保留用户提供的原始格式，未做任何规范化处理。

影视镜像与流媒体资源

https://www.39ll.org
aiyingshi.org
boluo-tv.org
byyp.org

音乐与文化类存档

bayin.org

备用入口与技术文档类

chengtian.org

## 项目结构

```
yuehu/
├── cli.py                  # 命令行入口，支持 init/scan/serve/export 子命令
├── requirements.txt        # Python 依赖列表（requests, flask, apscheduler 等）
├── yuehu/                  # 主包目录
│   ├── __init__.py
│   ├── core/               # 核心监测引擎
│   │   ├── checker.py      # 单站点 HTTP 探测与证书指纹提取
│   │   ├── scheduler.py    # 基于 APScheduler 的定时扫描逻辑
│   │   └── db.py           # SQLite 表结构定义与 CRUD 封装
│   ├── api/                # RESTful 模块
│   │   ├── app.py          # Flask 应用工厂，注册 /resources /health 等路由
│   │   └── auth.py         # 可选 API Key 校验（用于私有部署）
│   ├── exporter/           # 静态站点生成
│   │   ├── html_gen.py     # 将资源列表渲染为响应式 HTML 导航页
│   │   └── rss_gen.py      # 为每个分类生成 RSS 2.0 格式 XML
│   ├── proxy_templates/    # 反向代理配置片段
│   │   ├── nginx_proxy.conf.tmpl   # 模板变量：{{domain}}, {{upstream}}
│   │   └── apache_proxy.conf.tmpl
│   └── data/               # 用户提供的原始资源数据
│       ├── seeds.json      # 包含用户给定的 6 个 URL 及人工分类提示
│       └── overrides.yaml  # 用于覆盖自动检测结果的域名别名或备注
├── tests/                  # 单元测试（pytest 框架）
│   ├── test_checker.py
│   └── test_api.py
└── docs/                   # 详细文档（见上一节表格）
```

## 贡献指南

1. **提交新资源条目**：在 `yuehu/data/seeds.json` 的 `resources` 数组后追加新对象，需包含 `url_raw`（按原始格式字符串）、`category`（手动选择分类）及 `source_note`（说明该URL来源渠道）。不得修改已有 URL 的原始字符串形式。
2. **更新失效域名**：若发现用户给定列表中的任一 URL 长期不可访问，请在 `overrides.yaml` 中增加 `redirect_to` 字段（如果确认有新的官方域名），或标记 `status: "suspected_dead"`。提交 PR 时必须附带至少两次不同日期的监测日志。
3. **改进监测性能**：修改 `checker.py` 中的超时参数或并发协程模型时，需确保 `tests/test_checker.py` 中所有包含原 URL（https://www.39ll.org, aiyingshi.org 等六条）的用例仍通过。
4. **文档补充**：更新 `docs/` 下任一 Markdown 文件时，需在文档末尾注明被影响的原始 URL 列表（例如：“本文档中的代理示例适用于 aiyingshi.org 及 bayin.org”）。
5. **发布前验证**：在本地执行 `python cli.py scan --full` 确保六条原始 URL 均被扫描且未因格式化错误被忽略。

## 常见问题

**Q: 为什么资源列表中的 URL 有带 https:// 前缀，有的却是纯域名？例如 https://www.39ll.org 与 aiyingshi.org 格式不同。**  
A: 本项目的核心规则之一是完全保留用户提供的原始字符串。这种差异体现了数据源的原始状态。监测模块在处理时会自动对纯域名尝试 http 与 https 两种协议，并记录最终可访问的协议版本。

**Q: 我部署后运行 `scan` 命令，发现 bayin.org 或 chengtian.org 超时或返回 404，如何处理？**  
A: 首先检查本地网络环境。如果多次重试仍失败，建议查看 `report.json` 中的 `redirect_chain` 字段，可能原始域名已迁移。此时可按照贡献指南第 2 条提交 overrides 更新。项目不会自动删除任何用户给定的原始 URL。

**Q: 可以修改导出静态页面的标题或 Logo 吗？**  
A: 可以。编辑 `exporter/html_gen.py` 中的 `HTML_HEADER` 变量。请注意修改后的页面底部仍需保留“数据依据原始列表：https://www.39ll.org, aiyingshi.org, bayin.org, boluo-tv.org, byyp.org, chengtian.org”声明，因这是本项目的合规要求。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:30:54
