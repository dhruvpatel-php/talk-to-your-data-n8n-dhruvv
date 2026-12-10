# Talk to Your Data: AI Chatbot for Google Sheets (n8n + OpenAI)

A no-code / low-code AI agent built on **n8n** that lets you ask questions about a Google Sheet in plain English and get answers instantly. Instead of writing formulas or pivot tables, you just chat: *"What is the total spend for Paid Search?"*


<img width="548" height="523" alt="image" src="https://github.com/user-attachments/assets/b6ff7e43-fb94-4bea-b49b-be15400a17cc" />



<img width="697" height="887" alt="image" src="https://github.com/user-attachments/assets/3f86d9c5-f883-49b8-9b6a-4e950afb62e4" />




## Features

- Natural-language Q&A over Google Sheets data
- AI agent (LangChain-based) that decides when and how to read the sheet
- Conversation memory, so follow-up questions work ("and for last month?")
- Built-in chat UI, which can be made public or embedded on a website
- Easy to adapt to other data sources (Airtable, Notion, SQL databases)

## Architecture

```
User message
     |
     v
Chat Trigger  -->  AI Agent  <--  OpenAI Chat Model (LLM)
                     |   ^
                     |   +------  Window Buffer Memory
                     v
          Google Sheets Tool ("Analyze Data")
                     |
                     v
                Answer in chat
```

| Node | Purpose |
|---|---|
| Chat Trigger | Receives the user's chat message |
| AI Agent | Reasons over the question and calls tools |
| OpenAI Chat Model | LLM used by the agent (configurable, e.g. `gpt-4.1-mini`) |
| Google Sheets Tool | Reads rows from the connected spreadsheet |
| Window Buffer Memory | Stores recent chat history |

## Tech Stack

n8n, OpenAI API, Google Sheets API (OAuth2), LangChain agents, JSON workflow

## Example Questions

- What is the total spend across all campaigns?
- Show spend for Paid Search only.
- How did ad spend change month over month?
- Which campaigns have the best conversion rate?
- What is the cost per lead for each channel?

## Setup

1. **Run n8n**: use [n8n Cloud](https://n8n.io) or self-host:
   ```bash
   docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
2. **Import the workflow**: Workflows, then Import from File, and choose the workflow `.json` file.
3. **Add credentials**
   - OpenAI: create an API key and add billing funds.
   - Google Sheets: connect via OAuth2.
4. **Connect your sheet**: select your own spreadsheet in the *Analyze Data* node. Row 1 should hold column names, with data below it.
5. **Test**: click *Open Chat* and ask a question.
6. **Go live**: toggle the workflow to *Active*. Optionally enable *Make Chat Publicly Available* on the trigger node.

## Notes and Limitations

- Best suited to small and medium sheets (around 100 rows), since rows are passed to the model.
- Each question consumes OpenAI API tokens, so set usage limits if the chat is public.
- A public chat link exposes the sheet's data. Do not use it with sensitive data without authentication.
- Never commit API keys or credentials to the repository.

## Credits

Based on the n8n community "Talk to your data with Google Sheets" workflow template, customized and documented by me.

## License

MIT

## Demo URL:
   https://rococo-sunburst-4c800d.netlify.app/
