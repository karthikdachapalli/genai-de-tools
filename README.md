# 🤖 GenAI-Powered Data Engineering Tooling

A collection of Python tools that integrate Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG) to automate repetitive data engineering tasks — including SQL generation, data quality report writing, pipeline documentation, and schema explanation.

## Tools Included

| Tool | Description |
|---|---|
| `sql_generator` | Natural language → SQL query generator with schema context |
| `dq_reporter` | Auto-generates human-readable data quality reports from DQ check results |
| `doc_assistant` | RAG-powered assistant that answers questions about your pipeline documentation |
| `schema_explainer` | Explains database schemas in plain English for non-technical stakeholders |
| `pipeline_documenter` | Generates README-style documentation from Python pipeline code |

## Architecture

```
User Query / Pipeline Output
           │
           ▼
    [Context Builder]
    • Load schema / docs / DQ results
    • Chunk and embed (RAG)
    • Retrieve relevant context
           │
           ▼
    [LLM API — Claude / GPT]
    • Structured prompt construction
    • Response parsing
    • Output formatting
           │
           ▼
    [Output]
    SQL queries / Reports / Docs / Explanations
```

## Tech Stack

| Component | Technology |
|---|---|
| LLM API | Anthropic Claude / OpenAI GPT |
| Embeddings | sentence-transformers |
| Vector Search | FAISS (local) |
| Language | Python 3.11 |
| Config | YAML + .env |

## Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/genai-de-tools.git
cd genai-de-tools

python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Add your API key
cp .env.example .env
# Edit .env → ANTHROPIC_API_KEY=your_key_here

# Generate SQL from natural language
python src/generators/sql_generator.py \
  --schema config/schemas/delivery_schema.yaml \
  --query "Show me the top 5 carriers by on-time delivery rate last month"

# Generate a DQ report
python src/generators/dq_reporter.py --results data/dq_results.json

# Ask the doc assistant a question
python src/rag/doc_assistant.py \
  --docs docs/ \
  --question "How does the SLA classification logic work?"
```

## Example Outputs

### SQL Generator
**Input:** *"Show monthly on-time delivery rate by region for the last quarter"*

**Output:**
```sql
SELECT
    d.month_name,
    r.region_name,
    COUNT(*)                                                AS total_deliveries,
    ROUND(
        SUM(CASE WHEN f.sla_status = 'ON_TIME' THEN 1 ELSE 0 END)::NUMERIC / COUNT(*), 4
    )                                                       AS on_time_rate
FROM fact_deliveries f
JOIN dim_date    d ON f.order_date_id = d.date_id
JOIN dim_regions r ON f.region_id    = r.region_id
WHERE f.order_date_id >= CURRENT_DATE - INTERVAL '3 months'
GROUP BY 1, 2
ORDER BY d.month_name, on_time_rate DESC;
```

### DQ Reporter
**Input:** JSON DQ check results  
**Output:** Markdown report with plain-English summaries, highlighted issues, and recommended actions

---

*Portfolio project demonstrating practical GenAI integration into data engineering workflows.*
