# AI Lead Recovery Agent 📈

This project is an AI-powered automation system built using n8n.

## What it does
- Captures incoming leads via webhook
- Uses AI to analyze lead intent
- Classifies leads (Hot  Warm  Cold)
- Decides whether follow-up is needed
- Stores lead data in Google Sheets
- Sends WhatsApp follow-up messages automatically

## Tech Stack
- n8n
- Ollama  Llama 3
- Google Sheets
- Twilio WhatsApp API

## How to use
1. Import the workflow JSON into n8n
2. Add your own credentials
3. Replace placeholders like
   - YOUR_SHEET_ID
   - ACCOUNT_SID
   - phone numbers
4. Run the workflow

## Use Case
Helps businesses recover leads automatically and improve conversion rates.