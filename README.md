# ai-lead-gen-agent
Autonomous AI Lead Gen &amp; Researcher Agent This repository contains a production-ready, event-driven AI workflow built on n8n. The system automates deep corporate prospecting, targeted tech-stack analysis, and hyper-personalized cold outreach generation—transforming a manual, hours-long business development .
# AI-Powered Lead Generation & Company Research Agent

An intelligent, autonomous backend automation system built in n8n that processes incoming webhook requests to research target organizations and dynamically script personalized outreach.

## 🚀 How It Works
1. **Webhook Capture:** Receives a company name and website domain payload securely via a POST request.
2. **AI Intent Core:** A Google Gemini-driven agent dynamically orchestrates processing paths based on incoming criteria.
3. **Deep Web Research:** Utilizes the Tavily Search API and an autonomous Website Scraper tool to analyze company value propositions, product launches, and underlying software infrastructure.
4. **Data Sync:** Structured data pipelines aggregate findings and update external sheets seamlessly.

## 🛠️ Tech Stack & Integrations
* **Workflow Engine:** n8n (Node-Based Automation Framework)
* **LLM Engine:** Google Gemini Chat Model
* **Search Infrastructure:** Tavily API & Custom Web Scrapers
* **Data Layer:** REST Webhooks / JSON Data Pipelines

## 📋 Sample Request Payload (POST)
```json
{
  "company_name": "Tesla",
  "website": "tesla.com"
}1
