# ⚙️ Settings & Translation Engines

The Settings panel (2nd icon in the sidebar) groups everything into clean, themed sections. Here's what each setting does — no jargon, just plain answers.

---

## 🖥️ Section 1: Interface & System

| Setting | Options | What it does |
|---------|---------|-------------|
| 🌐 **UI Language** | EN, TR, DE, ES, FR, RU, FA, ZH-CN | Changes the app interface instantly |
| 🎨 **Theme** | Dark, Light, Red, Turquoise, Green, Neon | Visual style — pick your vibe |
| 🔄 **Auto Update Check** | On / Off | Checks for new versions on startup |

---

## 📦 Section 2: Output Mode & Translation Memory

### 🎯 Output Mode — Which one is right for you?

| Mode | Best for | How it works |
|------|----------|-------------|
| ⚡ **Native TLID (Recommended — Default)** | 🏆 Most games, best performance | Dialog → native Ren'Py `translate` blocks. UI → auto-export `translate strings:` blocks. Pure native, zero scripts. |
| ✨ **Standard (Strings.json)** | ✅ Games with complex dynamic UI | All text → `strings.json` → runtime hook replaces it in-game |

> 💡 **Native TLID** is now the default — faster, native, zero overhead. Switch to **Standard** if some dynamic screen text stays untranslated.

📖 **Detailed comparison:** [[Output-Modes]]

### 💾 Translation Memory (TM Cache)

| Control | What it does |
|---------|-------------|
| ✅ **TM Cache ON** | Remembers every translated line — never sends the same text twice |
| 🧹 **Clear TM Cache** | Deletes all cached translations — forces a fresh start |

> 💡 **Keep TM Cache ON.** It saves API calls, speeds up re-runs, and prevents rate limits.

---

## ⚡ Section 3: Performance & Connection

| Setting | What it controls | ⭐ Recommended |
|---------|-----------------|---------------|
| 🔄 **Concurrent Threads** | Parallel translation requests | `4`–`8` (higher = faster, but more rate limits) |
| ⏱️ **Request Delay** | Pause between requests | `0.3`–`1.5` seconds (lower = faster) |
| 📦 **Batch Size** | Lines per request | `10`–`50` |
| 🌐 **Multi-Endpoint** | Uses multiple Google servers | ✅ **ON** (safer) |
| 🔁 **Aggressive Retry** | Retries failed lines | ❌ **OFF** (slows things down) |
| 📖 **RPYC Reader** | Reads compiled `.rpyc` files | ✅ **ON** (finds hidden text) |

> ⚡ **Quick speed boost:** Set Threads = 6, Delay = 0.3, Batch = 25. That's 3x faster than defaults.

---

## 🤖 Section 4: AI Engine Configuration

### 🌐 Google Translate (Default — No Setup Needed!)

| Field | Value |
|-------|-------|
| ✅ **API Key** | **Not required** — leave blank! |
| 💡 How it works | Uses Google's free web translation (13 mirror servers) |

> 🔥 **Best for:** Fast, free translations. Perfect for most games.

### 🧠 OpenAI (GPT-4o-mini)

| Field | What to enter |
|-------|--------------|
| 🔑 **API Key** | Your OpenAI API key (`sk-...`) |
| 📝 **Model** | `gpt-4o-mini` (cheap) or `gpt-4o` (quality) |
| 🔗 **Base URL** | Leave blank for OpenAI. Use OpenRouter URL for alternatives |

> 🎯 **Best for:** High-quality narrative translation. Great for story-heavy games.

### 🐋 DeepSeek

| Field | What to enter |
|-------|--------------|
| 🔑 **API Key** | Your DeepSeek API key |
| 📝 **Model** | Auto-set to `deepseek-v4-flash` |
| 🔗 **Base URL** | `https://api.deepseek.com/v1` (auto-filled) |

> 💰 **Best for:** Budget-friendly AI translation. Very cheap per token.

### 💻 Local LLM (Ollama / LM Studio)

| Field | What to enter |
|-------|--------------|
| 🔗 **Server URL** | `http://localhost:11434/v1` (Ollama) or `http://localhost:1234/v1` (LM Studio) |
| 📝 **Model Name** | The model you downloaded (e.g., `dolphin-3.0`) |

> 🔒 **Best for:** Maximum privacy. All translation runs on your own GPU.  
> ⚠️ **Adult content?** Use **Uncensored** models like `dolphin`, `abliterated`, or `qwen-uncensored`. Standard models will refuse.

### 📖 LibreTranslate

| Field | What to enter |
|-------|--------------|
| 🔗 **Server URL** | Your self-hosted LibreTranslate instance |
| 🔑 **API Key** | Optional |

> 🏗️ **Best for:** Self-hosted translation. Run your own server with Docker.

---

## ⚡ Section 5: Advanced AI Tuning

| Setting | Range | What it does |
|---------|-------|-------------|
| 🌡️ **Temperature** | `0.0`–`2.0` | Lower = consistent, Higher = creative. Start at `0.3` |
| 📏 **Max Tokens** | `64`–`32768` | Max output length per translation. `4096` is fine |
| ⏱️ **AI Timeout** | `5`–`600` sec | How long to wait before retrying |
| 📦 **AI Batch Size** | `1`–`10000` | Lines per AI request. `10`–`20` works well |
| 🔁 **AI Retry Count** | `0`–`20` | Times to retry on failure. `3` is safe |
| 🔄 **AI Concurrency** | `1`–`20` | Parallel AI requests. `2`–`4` recommended |
| ✍️ **Custom System Prompt** | Any text | Tell the AI how to behave. Keep it in English |

> 💡 **Default values work for most users.** Only tweak if you know what you're doing or if quality needs improvement.
