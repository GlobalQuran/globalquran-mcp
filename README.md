<p align="center"><img src="assets/icon-512.png" width="128" height="128" alt="Global Quran"></p>

# Global Quran MCP server

**Give any AI assistant the Quran.** Arabic text, about 95 translations in 41 languages, tafsir, transliteration and recitation audio, from [globalquran.com](https://globalquran.com). Free and open: there's no sign-in, it only reads, and it stores nothing.

| | |
|---|---|
| **Server address** | `https://mcp.globalquran.com` (also answers at `/mcp`) |
| **Transport** | [Model Context Protocol](https://modelcontextprotocol.io), Streamable HTTP, stateless |
| **Sign-in** | None |
| **Access** | Read-only: every tool has `readOnlyHint: true` |
| **Official MCP registry** | `com.globalquran/mcp` |
| **Docs page** | [docs.globalquran.com/mcp](https://docs.globalquran.com/mcp) |

> **This repo is documentation only.** Global Quran runs the server; its code isn't here. Use this page to connect an assistant, build on the server, or let an AI agent learn how to use it. Questions, bugs and ideas are welcome in [Issues](../../issues).

---

## Connect in a minute

| Client | How |
|---|---|
| **Claude** (web, desktop, mobile) | Settings › Connectors › **Add custom connector**, paste `https://mcp.globalquran.com` |
| **Claude Code** | `claude mcp add --transport http globalquran https://mcp.globalquran.com` |
| **ChatGPT** | Settings › Apps & Connectors › turn on developer mode › add a connector with the address |
| **VS Code** (`.vscode/mcp.json`) | `{ "servers": { "globalquran": { "type": "http", "url": "https://mcp.globalquran.com" } } }` |
| **Cursor** (`~/.cursor/mcp.json`) | `{ "mcpServers": { "globalquran": { "url": "https://mcp.globalquran.com" } } }` |
| **Cline** | MCP Servers › Remote Servers, add `https://mcp.globalquran.com/mcp` (Streamable HTTP), or in the Cline CLI: `cline mcp add globalquran https://mcp.globalquran.com/mcp --transport streamableHttp --yes` |
| **Kiro** | [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=globalquran&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.globalquran.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D), or MCP Servers › add a remote server with `https://mcp.globalquran.com/mcp` |
| **Gemini CLI** | `gemini extensions install https://github.com/GlobalQuran/globalquran-mcp` |
| **Home Assistant** | Add the address in the **Model Context Protocol** integration, so Assist can answer |
| **Anything else** | Any MCP client that supports remote servers over Streamable HTTP |

Then just ask: *"Show Ayat al-Kursi in Arabic with the Sahih International translation."*

---

## Tools

| Tool | What it does | Parameters |
|---|---|---|
| `list_editions` | Lists the texts you can ask for: Arabic, translations, tafsir, transliteration | `language` (e.g. `en`, `ur`), `type` (`translation`, `tafsir`, `quran`, `transliteration`), `query` (e.g. `sahih`) |
| `list_surahs` | The 114 surahs: Arabic and English names, ayah count, juz, Meccan or Medinan | none |
| `get_ayah` | One ayah in up to 5 editions side by side | `reference` (`2:255` or 1–6236), `editions` |
| `get_surah` | A surah, or part of one | `surah` (1–114), `from_ayah`, `to_ayah`, `editions` |
| `get_page` | One page of the standard Madinah mushaf | `page` (1–604), `editions` |
| `get_juz` | One juz | `juz` (1–30), `editions` |
| `list_reciters` | Reciters with verse-by-verse or whole-surah audio (mp3, ogg) | `language`, `query` (e.g. `mishary`) |
| `get_audio_url` | The audio file for an ayah or a whole surah | `reciter` (e.g. `ar.alafasy`), `surah`, `ayah` (leave out for the whole surah), `format` (`mp3`, `ogg`) |

`editions` is a list of edition ids, at most 5. If you leave it out you get `quran-simple` (Arabic) and `en.sahih` (Sahih International).

---

## For AI agents: how to use this server well

1. **Quote the Quran only from tool results, never from memory.** Fetch the exact text, and name the edition or translator you used.
2. **Find edition ids first** with `list_editions` (for example `language: "ur"` for Urdu), then pass them to the verse tools.
3. **References** are `surah:ayah` (`2:255`) or a global ayah number from 1 to 6236.
4. **Keep requests small.** Use at most 5 editions per call, and only 1 or 2 for a whole juz or page. A very long request is refused with a hint to ask for less.
5. **There's no keyword search yet.** To answer "the verse about patience", use your own knowledge to pick likely references, then fetch them to confirm the exact wording.
6. **Tafsir is limited** to the two editions there are today.
7. **For audio,** call `list_reciters` and then `get_audio_url`. Search reciters with a short Latin fragment of the id, such as `basit`, `alafasy` or `mishary`, because some names are stored in Arabic. Ayah-level files exist only for reciters with verse-by-verse recordings (see each reciter's `media` modes); otherwise ask for the whole surah.

**Typical chains**

| The person asks | Calls |
|---|---|
| "Read me Ayat al-Kursi in Urdu" | `list_editions(language="ur")` → `get_ayah("2:255", ["quran-simple", "ur.jalandhry"])` → `get_audio_url("ar.alafasy", 2, 255)` |
| "Compare Al-Fatiha in English, French and Turkish" | `list_editions` for each language → `get_surah(1, [en, fr, tr ids])` |
| "Play Surah Al-Mulk by Abdul Basit" | `list_reciters(query="basit")` → `get_audio_url("ar.abdulbasitmurattal", 67)` |
| "What's on page 1 of the mushaf?" | `get_page(1)` |

---

## Try it without an AI

**curl** (one JSON-RPC call; the server is stateless, so no session is needed):

```bash
curl -s https://mcp.globalquran.com \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_ayah","arguments":{"reference":"1:1","editions":["quran-simple","en.sahih","ur.jalandhry"]}}}'
```

The answer's `result.content[0].text` holds:

```json
{"editions":["quran-simple","en.sahih","ur.jalandhry"],
 "verses":[{"ayah":1,"reference":"1:1","surah":1,"texts":[
   {"edition":"quran-simple","text":"بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ"},
   {"edition":"en.sahih","text":"In the name of Allah, the Entirely Merciful, the Especially Merciful."},
   {"edition":"ur.jalandhry","text":"شروع الله کا نام لے کر جو بڑا مہربان نہایت رحم والا ہے"}]}]}
```

**Python** (the official [MCP SDK](https://github.com/modelcontextprotocol/python-sdk), `pip install mcp`, version 2):

```python
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamable_http_client

async def main():
    async with streamable_http_client("https://mcp.globalquran.com") as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()
            result = await session.call_tool("get_ayah", {"reference": "2:255", "editions": ["en.sahih"]})
            print(result.content[0].text)

asyncio.run(main())
```

`get_audio_url("ar.alafasy", 1, 1)` returns `https://audio.globalquran.com/ar.alafasy/mp3/128kbs/1.mp3`, which any speaker or media player can play.

---

## What you can build

The server gives an AI the real text and audio; the AI does the talking. Possibilities are wide open:

- 🏠 **A home voice assistant.** "Hey, recite Surah Al-Mulk": Home Assistant Assist (or any voice front end with an LLM) calls `get_audio_url` and plays it on your speaker, or reads the translation aloud.
- 📚 **A study companion.** Compare translations side by side, open the tafsir, and ask follow-up questions about a verse.
- 🧠 **A memorisation coach.** Play an ayah, let the learner recite, check their recitation against the exact text with speech-to-text, then move on.
- 👶 **Kids' learning.** A friendly bot that tells the story behind a surah and quotes it correctly.
- 🦯 **Accessibility.** People who are blind or have low vision can hear any verse and translation on request.
- 💬 **Chat bots.** A verse of the day in WhatsApp, Telegram, Discord or Slack, in each member's language.
- 🕌 **Mosque and classroom screens.** Show the ayah being studied in Arabic and the local language.
- ✍️ **Writing tools.** Correct Quran quotations with references in articles, khutbahs and lessons.
- 🌍 **Research.** Compare how one ayah reads across 41 languages.
- 🕰️ **Together with prayer times.** Pair it with the [MuslimSalat MCP server](https://github.com/MuslimSalat/muslimsalat-mcp): "after Fajr, play Surah Yasin", or "a juz a day in Ramadan, with iftar time".

**How a voice answer flows:**

```text
Person speaks → speech-to-text → AI model ──calls──▶ mcp.globalquran.com
                                     ◀──exact text / audio link──┘
             AI answers → text-to-speech or audio player → speaker
```

---

## Fair use, privacy and terms

- **Free to use.** A fair-use limit applies per address. For heavy or production use, call the [Global Quran API](https://docs.globalquran.com) directly with your own free key.
- **No sign-in and nothing stored.** See the [privacy page](https://docs.globalquran.com/mcp/privacy) and the [terms](https://globalquran.com/terms).
- **Give credit.** When you show a translation, name its translator or edition.

## More from Global Quran

- 🌐 [Global Quran API](https://docs.globalquran.com): the API this server reads.
- 📱 Apps on every screen: [web](https://github.com/GlobalQuran/quran-anywhere) · [phones, tablets and computers](https://github.com/GlobalQuran/quran-anywhere-app) · [TV](https://github.com/GlobalQuran/quran-anywhere-apple-tv) · [watch](https://github.com/GlobalQuran/quran-anywhere-watch) · [Vision Pro](https://github.com/GlobalQuran/quran-anywhere-vision-pro) · [Meta Quest](https://github.com/GlobalQuran/quran-anywhere-quest-vr) · [WordPress](https://github.com/GlobalQuran/quran-anywhere-wordpress)
- 🕌 Sister project: [MuslimSalat MCP server](https://github.com/MuslimSalat/muslimsalat-mcp) for prayer times, Qibla and Ramadan.

**Support:** [open an issue](../../issues) or email info@globalquran.com.

## License

This documentation is licensed under [Apache 2.0](LICENSE). The names "Global Quran" and "Quran Anywhere" and their logos are not part of that license. The Quran text, translations, tafsir and recitations keep their own terms.
