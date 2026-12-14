🛡️ Automated Data Quality & AI Incident Monitor

An automated data pipeline gatekeeper that validates incoming datasets against deterministic schema, statistical, and temporal rules, then uses structured LLM outputs to diagnose upstream root causes before warehouse ingestion.

🚀 Key Features

• 7-Point Automated Validation Engine: Audits batches for uniqueness (duplicate IDs), completeness (null values), regex format validity, business rule violations (negative amounts), categorical schema drift, timezone-aware temporal anomalies, and statistical outliers (>10x median).
• Pipeline Gatekeeper Scoring: Computes a 0–100% Data Health Score and classifies batches into HEALTHY, WARNING (Quarantine), or CRITICAL HALT.
• AI Root-Cause Diagnosis: Uses Google's gemini-3.5-flash-lite with Pydantic structured schemas to translate raw validation logs into plain-English executive summaries, probable upstream engineering causes (e.g., webhook retries, timezone drift), and actionable SQL/Python fixes.
• Interactive CSV Audit UI: Built with Gradio so data teams can upload any CSV batch and run an instant pre-ingestion audit.

🛠️ Tech Stack

• Language: Python
• Data Validation & Processing: Pandas, Regex, Statistical Outlier Detection
• AI & Structured Outputs: Google GenAI SDK (gemini-3.5-flash-lite), Pydantic
• Web Interface: Gradio

💻 How to Run (Zero-Install via Google Colab)

1. Click the Open in Colab badge at the top of data_quality_monitor.ipynb.
2. Obtain a free API key from Google AI Studio.
3. Run all cells sequentially and enter your GEMINI_API_KEY when prompted.
4. Use the generated Gradio link to test the built-in broken batch or upload your own CSV file.
