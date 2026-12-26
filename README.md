# ai-automation

Coursework from an AI Automation diploma: n8n workflows that connect forms, email, Google Sheets, an LLM and web scraping, so the manual steps disappear.

These are diploma exercises, not client work.

- **Workshop registration form** - an n8n form takes the registration, writes the row to Google Sheets and sends the attendee a Gmail confirmation.
- **Invoice extraction** - an invoice PDF's text goes to a Groq LLM that returns structured JSON, which is then appended to Google Sheets.
- **Restaurant feedback form** - the responses are scored in JavaScript and two emails go out, one to the customer and one to the restaurant.
- **Daily price tracker** - a scheduled workflow scrapes product pages once a day and records the prices in a sheet.
