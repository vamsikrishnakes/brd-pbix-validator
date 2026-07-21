# BRD ↔ PBIX Validation Agent

A Google Colab notebook that compares a **Business Requirements Document (.docx)**
against a developed **Power BI report (.pbix)** and produces a full validation report.

## What it does
1. Extracts the PBIX data model (tables, columns, DAX measures, relationships, Power Query) and the report layout (pages + visuals).
2. Extracts the BRD text (paragraphs + tables).
3. Uses an LLM (Groq free tier) to produce a requirement-by-requirement validation report:
   coverage summary, gaps, mismatches, and DAX/calculation checks.

## How to run
1. Open `brd_pbix_validator.ipynb` in [Google Colab](https://colab.research.google.com).
2. Get a free Groq API key at https://console.groq.com/keys
3. Run the cells top to bottom and upload your `.docx` and `.pbix` when prompted.

## Note
Uploading documents to Colab/Groq sends their contents to external cloud services.
Do not use with confidential or client data unless permitted by your organization's policy.
