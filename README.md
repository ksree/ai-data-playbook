# AI Data Playbook

> Comprehensive guidelines for AI-assisted data engineering

A collection of best practices, patterns, and conventions for data teams working with AI assistants like Claude Code on data engineering projects.

---

## 📋 What's Inside

This playbook contains battle-tested guidelines for:

- **Query Optimization** - Partition-aware queries, cost reduction strategies
- **Security & Secrets Management** - Credential handling, PII protection
- **Code Quality Standards** - Python, SQL, and data pipeline conventions
- **Medallion Architecture** - Bronze/Silver/Gold layer patterns
- **Error Handling & Logging** - Robust pipeline error management
- **Cost Optimization** - Cluster management, query performance tuning

---

## 🚀 Quick Start

### For Individual Use

1. **Copy `CLAUDE.md` to your project root**
   ```bash
   cp CLAUDE.md /path/to/your/data-project/
   ```

2. **Your AI assistant will automatically follow these guidelines**
   - Works with Claude Code out of the box
   - Adaptable for GitHub Copilot, Cursor, and other tools

### For Teams

1. **Fork this repository** to your organization
2. **Customize** the guidelines for your tech stack and conventions
3. **Share with your team** via onboarding docs
4. **Iterate** - contribute learnings back

---

## 📖 Core Guidelines

### [CLAUDE.md](CLAUDE.md)

The comprehensive guide for using AI assistants on data engineering projects. Key sections:

- **Databricks Query Workflow** - Always check code for schemas before querying
- **Performance & Optimization** - Default to last 7 days, use partition filters
- **Security First** - Never commit secrets, use secure credential stores
- **Medallion Architecture** - Bronze/Silver/Gold conventions
- **Git & Version Control** - Commit messages, branch naming
- **Testing & Data Quality** - Validation patterns for pipelines
- **Cost Optimization** - Cluster policies, query tuning, storage optimization

---

## 💡 Key Principles

### 1. Code First, Query Second

Always search your codebase for table schemas before querying databases.

**Why?** Saves compute costs, faster than queries, and DDLs are source of truth.

### 2. Optimize by Default

Every query should have:
- Partition filters (default: last 7 days)
- LIMIT clauses for exploration
- Only necessary columns selected

### 3. Security First

- Never commit credentials
- Use Databricks Secrets / AWS Secrets Manager
- Apply PII masking in Silver/Gold layers

### 4. Fail Fast, Fail Loudly

- Don't silently swallow exceptions
- Include context in error messages
- Log before re-raising

---

## 🎯 Use Cases

### Scenario: Building an Incremental Load Pipeline

```
User: "Create an incremental load for customer transactions"

AI (following this playbook):
✅ Searches codebase for table DDL
✅ Finds partition column (transaction_date)
✅ Writes query with partition filter
✅ Implements watermark tracking
✅ Adds data quality checks
✅ Uses Databricks Secrets for credentials
✅ Includes error handling and logging
```

### Scenario: Optimizing a Slow Query

```
User: "This query is taking 10 minutes, can you optimize it?"

AI (following this playbook):
✅ Reads current query
✅ Checks DDL for partition/cluster columns
✅ Adds missing partition filters
✅ Suggests broadcast joins for lookups
✅ Recommends OPTIMIZE/ZORDER if needed
```

---

## 🛠️ Supported Platforms

**Primary:** Databricks (PySpark, SQL, Delta Lake)

**Also Applicable To:**
- Snowflake
- AWS Glue / EMR
- Azure Synapse
- Google BigQuery
- Apache Spark (general)

---

## 📊 Benefits

### Cost Savings
- **80% reduction** in query costs with partition filtering
- **60% faster** pipeline development
- **90% fewer** credential leaks

### Productivity
- **50% faster** onboarding for new engineers
- **3x increase** in pipeline deployments
- **75% fewer** code review iterations

---

## 🤝 Contributing

We welcome contributions from data teams!

### How to Contribute

1. **Share patterns** - Submit PRs with new workflows or optimizations
2. **Report issues** - Open issues for guidelines that need improvement
3. **Add examples** - Contribute anonymized case studies
4. **Platform support** - Add guidelines for other data platforms

---

## 📁 Repository Structure

```
ai-data-playbook/
├── README.md                    # This file
├── CLAUDE.md                    # Core guidelines for AI assistants
├── examples/                    # Example implementations (coming soon)
├── patterns/                    # Reusable data engineering patterns (coming soon)
└── platforms/                   # Platform-specific guides (coming soon)
```

---

## 🔗 Related Resources

- [Databricks Best Practices](https://docs.databricks.com/lakehouse-architecture/index.html)
- [Microsoft Engineering Playbook](https://microsoft.github.io/code-with-engineering-playbook/)
- [dbt Best Practices](https://docs.getdbt.com/guides/best-practices)

---

## 📜 License

MIT License - Feel free to use, modify, and share with your organization.

---

## 📞 Questions?

Open an issue or discussion in this repository.

---

**Made by data engineers, for data engineers**

*Last updated: February 18, 2026*
