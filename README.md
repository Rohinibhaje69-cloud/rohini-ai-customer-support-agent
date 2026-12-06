# rohini-ai-customer-support-agent
Auto-replies to Gmail support emails using n8n + OpenAI + Pinecone
# Rohini AI Insights - Customer Support Email Agent

Automatically replies to customer support emails on Gmail.
Built with n8n + OpenAI + Pinecone RAG.

## How It Works

Gmail Trigger -> AI Agent (GPT-4.1) -> Pinecone Vector Store -> Gmail Reply

1. Checks Gmail every minute
2. Fetches the correct course info from Pinecone
3. Sends an automatic, polite reply to the customer

## Courses Covered

- AI-101 - Production AI Agents & n8n Workflow Automation - Rs 14999 - 8 Weeks
- DA-202 - Enterprise Data Analytics & BI - Rs 18500 - 12 Weeks
- SE-303 - Software Engineering & Backend Foundations - Rs 22000 - 16 Weeks
- GEN-404 - Generative AI & LLM Application Engineering - Rs 19999 - 10 Weeks

## Tools Used

- n8n
- OpenAI GPT-4.1
- Pinecone Vector Store
- Gmail API

## Setup

1. Download `workflow.json` from this repo
2. Go to n8n -> Import from File
3. Connect your Gmail, OpenAI, and Pinecone credentials
4. Activate the workflow

## Note

This workflow contains no API keys or passwords.
You will need to connect your own credentials after importing.

## Contact

-**Name:** Rohini Bhaje
-**Role:** Data Analyst | Associate Data Analyst
-**Location:** Bhandara, Maharashtra
-**Email:** bhajerohini@gmail.com
-**LinkedIn:** https://www.linkedin.com/in/rohini-bhaje-ba5371295/
