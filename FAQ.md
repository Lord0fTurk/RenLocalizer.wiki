# ❓ Frequently Asked Questions

---

## 🚀 Getting Started

### ❔ Does RenLocalizer modify my original game files?

**No, never.** All translated files are written to `tl/<language>/` inside your game folder. Your original `.rpy` files stay untouched. Delete the `tl/` folder → translation is completely removed.

### ❔ What kind of games can I translate?

Any **Ren'Py visual novel** — the most popular VN engine. Look for a `game/` folder with `.rpy` or `.rpyc` files inside the game directory.

> 🚫 Does NOT work with: Unity, RPG Maker, Unreal Engine, or custom engines.

### ❔ How long does translation take?

| Game size | Lines | ⏱️ Google | ⏱️ AI Engine |
|-----------|-------|-----------|-------------|
| 🟢 Small | ~5,000 | 1–2 min | 3–5 min |
| 🟡 Medium | ~20,000 | 5–10 min | 15–30 min |
| 🔴 Large | ~100,000+ | 20–45 min | 1–3 hours |

### ❔ Can I stop translation mid-way?

**Yes!** Click "⏹ STOP TRANSLATION". Everything translated so far is saved. Lines already in the Translation Memory won't be re-translated when you resume.

### ❔ How do I see the translation in-game?

1. ▶️ Launch the game normally
2. ⚙️ Open **Settings** (main menu or in-game)
3. 🌍 Find the **Language** option
4. ✅ Select your translated language
5. 🎉 All text should now appear in your language

---

## ⚙️ Engines & Configuration

### ❔ Does Google Translate require an API key?

**No.** Google Translate works **for free** with zero setup. Just select it and go. It uses Google's public web translation infrastructure.

### ❔ Why are some lines not translated?

That's intentional — RenLocalizer protects game code:

| Skipped content | Why |
|----------------|-----|
| 🔧 `[variable]` references | Names, numbers, dynamic content |
| 🏷️ `{#tag}` markers | Ren'Py disambiguation tags |
| 🔠 Short ALL_CAPS (`STR`, `DEX`) | Game stat abbreviations (but `SAVE`, `LOAD`, `PLAY` are now whitelisted!) |
| ⚙️ Code parameters | Font names, image paths, color codes |
| 📏 Single characters (`<`, `>`) | UI navigation markers |

> This is **normal and necessary** — translating these would break the game.

### ❔ My AI engine (OpenAI/DeepSeek) returns errors

| Error | Likely cause | Fix |
|-------|-------------|-----|
| 🔴 `401 Unauthorized` | Invalid API key | Check your key in Settings |
| 🔴 `429 Too Many Requests` | Rate limited | Reduce Concurrency, increase Delay |
| 🔴 `Content filtered` | Adult content blocked | Use an **Uncensored** model (Dolphin, Abliterated) |
| 🔴 `400 Bad Request` | Bad model name | Verify the model exists and is spelled correctly |

### ❔ How do I set up Local LLM (Ollama)?

```
1. Install Ollama from ollama.com
2. Open terminal: ollama pull dolphin-3.0  (or any model)
3. In RenLocalizer Settings:
   - Engine → Local LLM
   - URL → http://localhost:11434/v1
   - Model → dolphin-3.0
4. Start translating! 🚀
```

> 🔞 **For adult games, always use "Uncensored" models.** Standard models (Llama, Qwen) will refuse sexual content.

---

## 🛠️ Troubleshooting

### ❔ Game won't start after translation

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| 🔴 "The string has been translated more than once" | Duplicate entries in `tl/` | Delete `tl/` folder, re-translate from scratch |
| 🔴 "Syntax error" in parse | A Ren'Py tag was corrupted | Switch to **Native TLID** mode and re-translate |
| 🟡 Game crashes on launch | Missing font for new characters | Use the **Font Injector** in Toolbox |

### ❔ Turkish characters show as boxes (□□□)

The game's font doesn't support Turkish characters. Use the **Font Injector** tool in the Toolbox tab — it automatically adds compatible fonts.

### ❔ Translation is too slow

Try these settings tweaks:

```
Settings → Performance:
  🔄 Concurrent Threads: 6–8
  ⏱️ Request Delay: 0.2–0.5
  📦 Batch Size: 25–50
  🔁 Aggressive Retry: OFF
```

This gives ~3x speed boost.

### ❔ Memory (RAM) usage is very high

Normal for large games with 50k+ lines. Try:
- Reduce **Batch Size** to 10–15
- Close other applications
- Process the game in smaller chunks (translate half the files at a time)

### ❔ "Could not initialize GLX" on Linux

```bash
# Force software rendering:
QT_QUICK_BACKEND=software ./RenLocalizer.sh
```

---

## ℹ️ General

### ❔ How do I check for updates?

Enable "Check for Updates" in Settings, or click the update button on the Dashboard. RenLocalizer checks GitHub Releases for new versions.

### ❔ Is RenLocalizer portable?

**Yes!** Settings are stored in `config.json` next to the executable. Copy the whole folder to a USB stick — it runs anywhere.

### ❔ How do I report a bug or request a feature?

Open an issue on GitHub:  
👉 [https://github.com/Lord0fTurk/RenLocalizer/issues](https://github.com/Lord0fTurk/RenLocalizer/issues)

📎 **Please include:**
- The log output from the app (use the 📋 Copy Log button)
- Your OS and RenLocalizer version
- What you were doing when the error occurred

### ❔ How do I support the project?

- ⭐ Star on GitHub
- 💬 Spread the word in VN communities
- 💖 Patreon: [https://www.patreon.com/Lord0fTurk](https://www.patreon.com/Lord0fTurk)
