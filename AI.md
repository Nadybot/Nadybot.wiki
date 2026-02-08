# AI

Starting with Nadybot 7, we offer integrations with any OpenAI-API compatible AI chatbot. This means pretty much all chatbots out there. Initially, this means we can offer 2 services:

1. A `!translate`-command that can translate back and forth between >100 languages
2. An `!ai`-command that people can use to chat with a chatbot.

The hardest bit is probably configuring the chatbot-APIs

## Translation-command

The new `!translate`-command[1] can be used to translate between a very long list of languages. There are 3 ways of calling it:

1. `!translate <from>..<to> <text>`, e.g. `!translate de..en Ich komme leider ein wenig später, weil meine Katze noch zum Arzt muss` for translating from German to English
2. `!translate <from> <text>`, e.g. `!translate de Katzenohrentätowierungspostleitzahlenumstellungsproblematik`[2] for translating from German to the default language
3. `!translate <text>`, e.g. `!translate No hay nada que no exista` for translating into the default language while trying to auto-detect the source language.

If you want to know which languages are supported, use `!translate languages` to get a list with the language codes and the full name of the corresponding language.

> **Caveat**: Because `!translate <text>` cannot work if the first word consists of two letters, you can prefix the text with a dash (`-`), like `!translate -an wen geht das?`

Use `!settings change default_language` to set the default language to translate into to something else than English.

## The AI chat

### Configuration

In order to use the AI chat, you will usually need 3 things:

1. An API to call
2. An API-token for authentication
3. A model to chat with

Nadybot has several common and free options as value suggestions for the API, but you can use any that's compatible with the OpenAI protocol.

When using a custom API, make sure to give the part up until (but not including) the `/chat/` of the API-URL. Or, alternatively, everything up to `/models`. Google, for example, gives the following URL for their services: `https://generativelanguage.googleapis.com/v1beta/openai/models`. That means: Nadybot needs `https://generativelanguage.googleapis.com/v1beta/openai` as the URL of the API.

Because the market is currently very fluid, and most companies have their own APIs that don't implement the full OpenAI-API, it can happen that Nadybot doesn't work with their API. Drop me a bug report, and I'll see how I can make it work anyway.

Next is the API-token. Depending on the API you're using, there are several ways to obtain a token, and because it's currently *the hype*, it doesn't make any sense to write down here how to obtain a token, because it would be obsolete by the time I pressed save. A lot of companies offer a free chat on their homepage, but no free API-access, with OpenAI and Anthropic being the most prominent ones.
Groq, while being controversial due to its association with Elon Musk's companies, offers generous free plans for models other than Groq itself. Google offers a free API token for some of their models, and so does OpenRouter. You can also set up your own API with vLLM, llama.cpp, or ollama and use these, but that's of course a bit more complicated than just using someone else's.
In order to set the token, use `!settings save ai_api_token thisismysuperlongtoken`

Once you have your token saved, you have to choose a model. You can do that directly from the configuration dialogue, as Nadybot will automatically query all available and supported models. This option can take a while if a provider supports many models (like OpenRouter).

### Chatting

In order to chat with your model, simply use `!ai <text>`. The conversation context is not preserved between reboots, and not shared for direct tells. Whether to share it between all public channels is a setting that's on by default. Keep in mind that sharing the conversation could expose information you didn't intend to share with others.

Most chat AIs use Markdown for communicating with the bot. Because Nadybot is limited by whatever Anarchy Online supports, it means we have to parse markdown and convert it to AO-parseable markup. That sounds easy, but for things like tables, it's currently not possible, so depending on the model you're chatting with, your output could look weird. We'll try to make this experience better over time, but the current state of things is that it might look awkward.

---
[1] Previously, this was in a separate package that utilized a non-legal wrapper for Google Translate

[2] Yes, that word exists and means: The problem you get when postal codes change and your cat still has the old one tattooed in – which happened in Germany in 1993