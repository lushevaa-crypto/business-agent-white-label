# n8n Integration Guide (White-Label)

1. Import `workflow/n8n_workflow_example.json` into n8n (Workflows → Import).
2. Configure credentials:
   - OpenAI: add API key in n8n credentials.
   - Telegram: add bot token in credentials.
3. Edit Webhook node path if needed.
4. Test: POST JSON to your webhook URL (example below).
5. Optional: replace JavaScript calc with Python node to parse Excel file.

Example request (POST) to webhook:
{
  "aov": 420,
  "cogs": 280,
  "orders": 2500,
  "marketing": 15000,
  "fixed_costs": 100000,
  "chatId": 123456789
}
