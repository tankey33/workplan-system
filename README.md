# Intranet Weekly Workplan & Timesheet System / 内网周计划与工时管理系统

## 中文说明

面向企业内网环境的周计划与工时管理系统，支持团队成员日常工时填报、周计划制定、进度追踪与多维度汇总统计，兼顾内网离线部署与数据安全脱敏规范。

### 核心特性

- **周计划管理**：支持按周创建、分配与跟踪工作任务，清晰记录计划工时与实际进展。
- **工时填报与统计**：提供便捷的每日/每周工时录入界面，自动汇总项目与个人工时分布。
- **内网轻量部署**：基于本地数据库（SQLite WAL 模式）与轻量 Web 服务，无需外部依赖即可在内网稳定运行。
- **数据备份与日志**：内置本地备份目录与运行日志管理，保障业务数据可追溯与可恢复。

### 目录结构约定

```text
workplan-system/
├── config/          # 配置文件目录（实际运行配置 *.json 已忽略，仅保留模板）
├── data/            # 本地数据库与运行数据目录（已忽略）
├── backups/         # 数据库自动备份目录（已忽略）
├── logs/            # 系统运行日志目录（已忽略）
├── .env             # 环境变量文件（已忽略）
├── .gitignore       # Git 忽略规则
└── README.md        # 项目说明文档
```

### 脱敏原则

- **严禁提交真实业务数据**：所有数据库文件（`*.db`、`*.db-wal`、`*.db-shm`）、`data/` 与 `backups/` 目录均不纳入版本控制。
- **严禁提交敏感配置与密钥**：包含内网地址、账号凭证、API Key 等信息的 `config/*.json` 与 `.env` 文件必须通过 `.gitignore` 排除，仓库中仅提供脱敏后的示例配置。
- **日志与个人隐私保护**：`logs/` 目录及测试数据中不得包含真实员工姓名、工号、邮箱或内网 IP 等敏感标识，对外展示均使用匿名化或占位符数据。

### 相关文档

- 技术文章与详细设计说明：[内网周计划与工时管理系统设计实践](https://github.com/tankey33/love/blob/main/blog/posts/workplan-system.md)

---

## English

An intranet-oriented weekly workplan and timesheet management system designed for team task planning, daily/weekly time tracking, and progress reporting, built with lightweight local deployment and strict data desensitization practices.

### Core Features

- **Weekly Workplan Management**: Create, assign, and track weekly tasks with planned vs. actual effort records.
- **Timesheet Logging & Aggregation**: Streamlined time entry for individuals and projects with automated summary reporting.
- **Lightweight Intranet Deployment**: Runs on a local SQLite database (WAL mode) with minimal dependencies for reliable offline/intranet operation.
- **Backup & Logging**: Dedicated local backup and logging directories to ensure data recoverability and auditability.

### Directory Structure Conventions

```text
workplan-system/
├── config/          # Configuration directory (runtime *.json files are ignored)
├── data/            # Local database and runtime data (ignored)
├── backups/         # Database backup directory (ignored)
├── logs/            # Application logs directory (ignored)
├── .env             # Environment variables file (ignored)
├── .gitignore       # Git ignore rules
└── README.md        # Project documentation
```

### Desensitization Principles

- **No Production Data in Git**: All database files (`*.db`, `*.db-wal`, `*.db-shm`), `data/`, and `backups/` directories are excluded from version control.
- **No Secrets or Sensitive Configs**: Runtime `config/*.json` and `.env` files containing internal URLs, credentials, or keys are ignored via `.gitignore`; only sanitized templates should be committed.
- **Privacy & Anonymization**: Logs (`logs/`) and sample datasets must not contain real employee names, IDs, emails, or internal IP addresses.

### Related Documentation

- Technical Blog Post: [workplan-system.md](https://github.com/tankey33/love/blob/main/blog/posts/workplan-system.md)
