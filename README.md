# Automated Market Research and Report Pipeline

An n8n workflow. Send a topic to a Telegram bot, and an LLM agent researches it and sends back a short, sourced market brief.

> **Status (December 2026):** tested end to end in n8n 1.123 with mock Telegram, news and model services, including model
> failure and long reports. Not yet run with live services; the Wikipedia tool is untested.

**Built with:** n8n, Telegram Bot API, a Hugging Face hosted LLM, Google News RSS, Wikipedia

## How it works
```
Telegram message -> Read request -> Is it a topic? -> Say it has started -> Research agent -> Split long report -> Send report
                                          |                                   |- Hugging Face model
                                          `-> Send help                       |- news_search (Google News)
                                                                              `- wikipedia
```
- **The agent decides what to search.** It runs its own news queries, reads the results, then writes the brief.
- **It must cite sources.** The prompt bans invented figures and links, and says when a point rests on a headline alone.
- **It handles problems.** Invalid messages get a help reply, model failures get an apology, and long reports are split to fit
  Telegram's 4,096-character limit.

## Set it up (about 30 minutes)
1. **n8n:** create a workflow, open the menu at the top right, choose *Import from file* and pick `workflow.json`.
2. **Telegram:** message **@BotFather**, send `/newbot`, and copy the token. In n8n, add it as a *Telegram API* credential, then
   select it in all four Telegram nodes.
3. **Hugging Face:** create an access token that can call Inference Providers. In n8n, add an *OpenAI* credential with the token
   as the API key and `https://router.huggingface.co/v1` as the Base URL. Select it in *Hugging Face model*.
4. **Test:** click *Execute workflow* and send your bot `/research electric scooters in India`.
5. When it works, activate the workflow.

If the model is not available to you, choose another in *Hugging Face model*; it must support tool calling. The Telegram trigger
needs a public HTTPS address: n8n Cloud has one, a copy running on your own computer does not.

## Limits
- News results are headlines and links, not full articles, so check important claims at the source.
- Anyone who finds the bot can use it and spend your model credits. Turn it off when you are not demonstrating it.

**Never upload tokens.** `workflow.json` contains none.
