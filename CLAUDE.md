# Project Guidelines for Claude Code

## Databricks Table Query Workflow

### Before Querying Databricks Tables

**IMPORTANT:** Always follow this workflow when working with Databricks tables:

1. **Check the Code Repository First**
   - All table DDLs (Data Definition Language) are available in this code repository
   - Search for table schemas, column definitions, and data types in the codebase before querying
   - Use `Grep` or `Glob` to find table definitions (look for CREATE TABLE statements, schema files, or data models)
   - **Look for partition columns and cluster by columns** in the DDL to optimize queries

2. **Only Query When Necessary**
   - Execute Databricks SQL queries **only** when:
     - You need actual data for analysis
     - The user explicitly asks to look at the data
     - Schema information is not available in the code
   - Do NOT query Databricks unnecessarily just to discover schemas or column names

3. **Write Performant and Optimized Queries**
   - **Always use partition filters** when available (e.g., `WHERE date >= CURRENT_DATE - INTERVAL 7 DAYS`)
   - **Leverage cluster by columns** for efficient data retrieval
   - **Default to subset of data:** Query last 7 days unless absolutely necessary or user explicitly requests full dataset
   - **Avoid full table scans:** Never use `SELECT * FROM table` without filters
   - **Use LIMIT clauses** for exploratory queries (e.g., `LIMIT 100` or `LIMIT 1000`)
   - **Check table properties** in code for partitioning scheme (e.g., PARTITIONED BY, CLUSTER BY)

4. **Workflow Summary**
   ```
   Question about a table → Search codebase for DDL → Find schema/columns/partitions → Use that information

   Need actual data → Check DDL for partitions → Write optimized query with filters → Query Databricks
   ```

### Rationale

- **Efficiency:** Schema information is readily available in code without querying the database
- **Cost Optimization:** Reduces unnecessary Databricks compute usage and data scanned
- **Faster Responses:** Code searches are faster than database queries; filtered queries are faster than full scans
- **Accuracy:** DDL files represent the source of truth for table structure
- **Performance:** Partition pruning and clustering significantly reduce query execution time and cost

### Example Workflow

**Bad Approach:**
```
User: "What columns are in the transactions table?"
→ Immediately query: SELECT * FROM catalog.schema.transactions LIMIT 1
```

**Good Approach:**
```
User: "What columns are in the transactions table?"
→ Search codebase: Grep for "CREATE TABLE.*transactions" or "transactions.*DDL"
→ Find schema definition in code
→ Answer based on code
```

**When to Query - Optimized:**
```
User: "Show me recent transactions"
→ This requires actual data
→ Search code for transactions table DDL to find partition column (e.g., transaction_date)
→ Query Databricks with optimized filter:
   SELECT * FROM catalog.schema.transactions
   WHERE transaction_date >= CURRENT_DATE - INTERVAL 7 DAYS
   ORDER BY transaction_date DESC
   LIMIT 100
```

**Bad Query (avoid this):**
```sql
-- DON'T DO THIS: Full table scan, no filters, no limits
SELECT * FROM catalog.schema.transactions;
```

**Good Query (do this):**
```sql
-- DO THIS: Partition filter, reasonable limit, specific columns
SELECT transaction_id, customer_id, amount, transaction_date
FROM catalog.schema.transactions
WHERE transaction_date >= CURRENT_DATE - INTERVAL 7 DAYS  -- Partition filter
  AND amount > 100  -- Additional filter
ORDER BY transaction_date DESC
LIMIT 100;
```

### Query Optimization Checklist

Before executing any Databricks query, verify:

- [ ] Checked codebase for table DDL and partition/cluster columns
- [ ] Query includes partition filter (default: last 7 days)
- [ ] Query uses LIMIT clause for exploratory analysis
- [ ] Query selects only necessary columns (avoid `SELECT *` when possible)
- [ ] User has explicitly requested full dataset (if not using date filters)

---

---

## Code Organization & Project Structure

### Medallion Architecture Conventions

This project follows the **Bronze → Silver → Gold** medallion architecture:

- **Bronze Layer:** Raw data ingestion, minimal transformation
  - Keep source system structure intact
  - Add metadata columns (`_ingestion_timestamp`, `_source_file`, etc.)
  - File naming: `Load Bronze [Source/Table].py`

- **Silver Layer:** Cleansed and conformed data
  - Apply business logic, data quality rules
  - Deduplicate, standardize formats
  - File naming: `Load Silver [Entity].py`

- **Gold Layer:** Business-level aggregates, ready for consumption
  - Denormalized for analytics
  - Apply final business rules
  - File naming: `Load Gold [Entity].py`

### Naming Conventions

**Tables:**
- Bronze: `bronze_[source].[table_name]`
- Silver: `silver_[domain].[entity_name]`
- Gold: `gold_[domain].[entity_name]`

**Notebooks/Scripts:**
- Use title case with spaces (matches existing pattern)
- Examples: `Load Bronze Raw.py`, `Load Gold Profile Attribute.py`

**Variables & Functions:**
- Use snake_case for Python: `customer_profile_df`, `load_transaction_data()`
- Use lowercase for SQL: `customer_id`, `transaction_date`

---

## Git & Version Control Best Practices

### Commit Messages

Follow conventional commit format:
```
<type>(<scope>): <subject>

<body>

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
```

**Types:**
- `feat`: New feature or data pipeline
- `fix`: Bug fix or data quality issue
- `refactor`: Code restructuring without behavior change
- `perf`: Performance optimization
- `docs`: Documentation updates
- `test`: Adding or updating tests
- `chore`: Maintenance tasks (dependencies, config)

**Examples:**
```
feat(transunion): Add incremental load for household income data

Implemented watermark-based incremental loading for Transunion
household income tables to reduce full table scans.

- Added last_modified_timestamp tracking
- Reduced processing time by 80%

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
```

### Branch Naming

- Feature branches: `feature/DE-XXX-short-description`
- Bug fixes: `fix/DE-XXX-short-description`
- Hotfixes: `hotfix/DE-XXX-critical-issue`

### Before Committing

- [ ] Code follows project conventions
- [ ] No hardcoded credentials or secrets
- [ ] Removed debug print statements or excessive logging
- [ ] Updated relevant documentation (if applicable)
- [ ] Tested locally (if applicable)

---

## Testing & Data Quality

### Data Quality Checks (Always Include)

For every data pipeline, implement these checks:

```python
# Row count validation
source_count = source_df.count()
target_count = target_df.count()
assert target_count > 0, "Target table is empty!"

# Freshness check
from pyspark.sql.functions import max, current_timestamp, datediff
max_date = df.select(max("date_column")).collect()[0][0]
freshness_days = (datetime.now().date() - max_date).days
assert freshness_days <= 2, f"Data is {freshness_days} days old!"

# Null check on critical columns
null_count = df.filter(col("critical_column").isNull()).count()
assert null_count == 0, f"Found {null_count} null values in critical_column"

# Duplicate check
duplicate_count = df.groupBy("id_column").count().filter("count > 1").count()
assert duplicate_count == 0, f"Found {duplicate_count} duplicate records"
```

### When to Write Tests

- **Unit tests:** For utility functions in `shared/` directory
- **Integration tests:** For critical gold layer pipelines
- **Data validation:** For every Bronze/Silver/Gold load

### Testing Guidelines

- DO NOT write tests unless explicitly asked or for critical business logic
- Focus on data quality checks within pipelines instead of separate test files
- Keep test code simple and maintainable

---

## Error Handling & Logging

### Logging Standards

```python
# Import logging at top of notebook
import logging
logger = logging.getLogger(__name__)

# Use appropriate log levels
logger.info(f"Starting load for table: {table_name}")
logger.warning(f"Data freshness exceeds threshold: {freshness_days} days")
logger.error(f"Failed to load data from source: {error_message}")

# Log key metrics
logger.info(f"Processed {row_count} rows in {duration_seconds}s")
```

### Error Handling Pattern

```python
from datetime import datetime

try:
    # Main pipeline logic
    df = load_data_from_source()
    transformed_df = apply_transformations(df)
    write_to_target(transformed_df)

    logger.info(f"Pipeline completed successfully at {datetime.now()}")

except Exception as e:
    logger.error(f"Pipeline failed with error: {str(e)}")
    logger.error(f"Stack trace: {traceback.format_exc()}")

    # Send alert (if alerting configured)
    send_alert_to_slack(f"Pipeline {dbutils.notebook.entry_point.getDbutils().notebook().getContext().notebookPath().get()} failed")

    # Re-raise to fail the job
    raise
```

### When Pipeline Fails

- Log the error with context (table name, date range, row counts)
- DO NOT silently swallow exceptions
- Include enough detail for debugging without logging PII
- Fail fast (raise exception) rather than continuing with bad data

---

## Security & Secrets Management

### Credential Management (CRITICAL)

**NEVER commit:**
- Passwords, API keys, tokens
- Connection strings with credentials
- `.env` files with secrets
- Database usernames/passwords

**ALWAYS use:**
```python
# Databricks Secrets for credentials
username = dbutils.secrets.get(scope="production", key="mysql_username")
password = dbutils.secrets.get(scope="production", key="mysql_password")

# Connection strings
jdbc_url = f"jdbc:mysql://{host}:{port}/{database}"
df = spark.read.format("jdbc") \
    .option("url", jdbc_url) \
    .option("user", username) \
    .option("password", password) \
    .load()
```

### PII Handling

- Apply masking/hashing for PII in Silver/Gold layers
- Use row-level security where appropriate
- Document which tables contain PII in comments
- Follow data classification policies

```python
# Example: Hashing emails in Silver layer
from pyspark.sql.functions import sha2, col

silver_df = bronze_df.withColumn(
    "email_hash",
    sha2(col("email"), 256)  # SHA-256 hash
).drop("email")  # Drop raw email
```

---

## Documentation Standards

### When to Add Documentation

**ALWAYS document:**
- Complex business logic or data transformations
- Non-obvious partition/clustering strategies
- Data quality assumptions or constraints
- Breaking changes to schemas

**DON'T document:**
- Obvious code (e.g., `# Load data` before reading a file)
- Self-explanatory variable names
- Standard patterns already well-known

### Docstring Format (for utility functions only)

```python
def merge_demographic_data(profile_df, demographic_df, join_key="email_hash"):
    """
    Merge profile and demographic dataframes using fuzzy matching.

    Args:
        profile_df: DataFrame with profile data (must include join_key)
        demographic_df: DataFrame with demographic attributes
        join_key: Column name to join on (default: email_hash)

    Returns:
        DataFrame with merged profile and demographic data

    Raises:
        ValueError: If join_key not found in both dataframes
    """
    # Implementation
```

### Inline Comments

Use inline comments for:
- Non-obvious business rules: `# Per DE-1234: Exclude test accounts with email domain @fluent-test.com`
- Performance optimizations: `# Broadcast small lookup table to avoid shuffle`
- Data quality decisions: `# Allow nulls here since legacy data lacks this field`

---

## Cost Optimization Guidelines

### Cluster Management

- **Use cluster policies** defined in DAB (Databricks Asset Bundles)
- **Enable auto-termination:** 15-30 minutes for dev, 10 minutes for production jobs
- **Prefer Job Clusters** over Interactive Clusters for scheduled pipelines
- **Use Spot Instances** for non-critical batch jobs (60-80% cost savings)

### Query Optimization (reinforcing earlier section)

```python
# GOOD: Partition pruning + broadcast join
small_lookup = spark.table("small_lookup").cache()
result = large_fact_df \
    .filter(col("date") >= "2026-02-11")  # Partition filter
    .join(broadcast(small_lookup), "key")  # Broadcast join

# BAD: Full table scan + shuffle join
result = large_fact_df.join(large_dim_df, "key")
```

### Storage Optimization

- **Use Delta Lake OPTIMIZE:** Run weekly on frequently queried tables
- **Enable Auto Optimize:** For streaming or frequent append workloads
- **Z-Ordering:** Apply on high-cardinality filter columns

```sql
-- Run during maintenance window
OPTIMIZE gold_customer.customer_360 ZORDER BY (customer_id, signup_date);

-- Clean up old versions (after 30 days)
VACUUM gold_customer.customer_360 RETAIN 720 HOURS;
```

---

## Tool Usage & Workflow Preferences

### When to Use Task Tool vs Direct Tools

**Use Task tool (subagent) when:**
- Open-ended exploration requiring 5+ search/read operations
- Complex codebase investigation across multiple directories
- Research tasks with uncertain scope

**Use Direct tools (Grep/Glob/Read) when:**
- You know exactly what to search for
- Simple 1-3 file operations
- Fast lookups (schemas, specific functions)

### Parallel Execution

**ALWAYS run tools in parallel when:**
- Multiple independent file reads
- Multiple grep searches in different directories
- Multiple bash commands with no dependencies

**Example:**
```python
# GOOD: Single message with parallel tool calls
- Read file1.py
- Read file2.py
- Grep for "pattern" in dir1

# BAD: Sequential messages waiting for each result
- Read file1.py (wait)
- Read file2.py (wait)
- Grep for "pattern" (wait)
```

### File Operations

- **ALWAYS prefer Edit over Write** for existing files
- **NEVER create new files** unless explicitly required or clearly necessary
- **Read before Write/Edit:** Always read the target file first

---

## Code Quality Standards

### Python Style (PEP 8)

- **Indentation:** 4 spaces (not tabs)
- **Line length:** Max 120 characters (Databricks notebooks)
- **Imports:** Group in order: standard library, third-party, local modules
- **Naming:**
  - Classes: `PascalCase`
  - Functions/variables: `snake_case`
  - Constants: `UPPER_SNAKE_CASE`

```python
# Good
from datetime import datetime
import pandas as pd
from pyspark.sql.functions import col, when

MAX_RETRY_ATTEMPTS = 3

def load_customer_profile(start_date, end_date):
    """Load customer profiles for date range."""
    pass
```

### SQL Style

- **Keywords:** UPPERCASE (`SELECT`, `FROM`, `WHERE`)
- **Tables/columns:** lowercase with underscores
- **Indentation:** Align SQL clauses for readability

```sql
-- Good
SELECT
    customer_id,
    transaction_date,
    SUM(amount) AS total_amount
FROM gold_customer.transactions
WHERE transaction_date >= '2026-02-11'
    AND status = 'completed'
GROUP BY customer_id, transaction_date
ORDER BY total_amount DESC;
```

### Code Review Checklist

Before marking work as complete:

- [ ] Code follows project naming conventions
- [ ] No hardcoded values (use widgets/parameters)
- [ ] Partition filters applied to queries
- [ ] Data quality checks included
- [ ] Error handling implemented
- [ ] Logging added for key steps
- [ ] No secrets committed
- [ ] Unnecessary comments removed
- [ ] Code is readable and maintainable

---

## Communication & Workflow

### Response Style

- Be concise and direct
- No emoji unless explicitly requested
- Reference files as `[filename](filepath)` for clickability
- Avoid phrases like "let me" or "I'll" - just do it

### Before Making Changes

- **Read the code first** before suggesting modifications
- **Understand existing patterns** in the codebase
- **Ask clarifying questions** if requirements are ambiguous
- **Propose approach** for significant changes (use EnterPlanMode for complex tasks)

### What to Avoid

- **Over-engineering:** Don't add unnecessary abstractions or complexity
- **Premature optimization:** Don't optimize unless there's a known performance issue
- **Unsolicited refactoring:** Only refactor when asked or clearly necessary
- **Breaking changes:** Avoid backwards-incompatible changes without discussion
- **Scope creep:** Stick to the requested task

---

## Project-Specific Notes

### Data Sources

- **Fig:** Primary customer demographic data
- **Transunion:** Credit and financial attributes
- **Minion:** Ad campaigns, clicks, conversions
- **Census:** Geographic and demographic insights
- **MySQL:** Legacy transactional data

### Key Medallion Layers

- **Bronze:** `bronze_[source]` - Raw ingestion from source systems
- **Silver:** `silver_[domain]` - Cleansed, deduplicated, conformed
- **Gold:** `gold_[domain]` - Analytics-ready, business-level aggregates

### Shared Utilities

- Located in `/shared/` directory
- Common functions for data quality, transformations, connections
- Import as: `from shared.utils import function_name`

---

## Quick Reference

### Common Commands

```bash
# Deploy Databricks Asset Bundle (DAB)
databricks bundle deploy -t dev

# Run specific job
databricks jobs run-now --job-id <job-id>

# List running clusters
databricks clusters list

# View job runs
databricks jobs list-runs --job-id <job-id>
```

### Useful Spark Patterns

```python
# Read Delta table with time travel
df = spark.read.format("delta") \
    .option("versionAsOf", 5) \
    .table("gold_customer.customer_360")

# Write with partition overwrite
df.write.format("delta") \
    .mode("overwrite") \
    .option("replaceWhere", "date = '2026-02-18'") \
    .saveAsTable("gold_customer.transactions")

# Efficient deduplication
from pyspark.sql.window import Window
from pyspark.sql.functions import row_number

window = Window.partitionBy("id").orderBy(col("timestamp").desc())
deduped_df = df.withColumn("rn", row_number().over(window)) \
    .filter("rn = 1") \
    .drop("rn")
```

---

**Document Version:** 1.0
**Last Updated:** February 18, 2026
**Next Review:** Quarterly or when major patterns change
