# Healthcare-automation-n8n
# AI-Driven Patient Referral & Triage System (n8n)

This repository contains the architecture and logic for an automated healthcare referral system built using **n8n**.

## 🛠️ The Challenge
Healthcare administrative staff often spend hours manually sorting through patient referrals. This creates a bottleneck in patient care and increases the risk of high-priority cases being overlooked in a crowded inbox.

## 🚀 The Solution
I built an end-to-end automation that:
- **Captures** incoming referral data via Webhooks.
- **Processes** unstructured medical text using **OpenAI (GPT-4o)** to extract key entities (Patient Name, DOB, Clinical Reason).
- **Triages** cases using a custom logic node that assigns a "Risk Score."
- **Routes** high-priority cases to a Slack "Urgent" channel for immediate clinical review.
- **Syncs** all data to a centralized database (Google Sheets/Postgres) for record-keeping.

## 🔧 Technical Features
- **Error Handling:** Includes an Error Trigger node to catch API timeouts and prevent data loss.
- **Data Normalization:** Custom JavaScript nodes to standardize phone numbers and date formats.
- **Human-in-the-loop:** Conditional routing ensures that ambiguous AI outputs are flagged for manual review.

## 📂 Files
- `healthcare_triage_workflow.json`: The export file of the n8n workflow.
