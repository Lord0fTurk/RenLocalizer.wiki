# ⚡ Quick Start — Your First Translation in 5 Minutes

Follow these 4 simple steps to translate any Ren'Py game.

---

## 🎯 Step 1 — Select Your Game

| Button | What it does | Best for |
|--------|-------------|----------|
| **📁 Browse Folder** | Opens folder picker | Full game directory with `game/` inside |
| **🎮 Browse EXE File** | Opens file picker | Game executable, RenLocalizer finds the folder |

> ✅ **Supported:** Any Ren'Py game (`.rpy` or `.rpyc` files).  
> 🚫 **Not supported:** Unity, RPG Maker, or other engines.

```
📂 MyGame/                  ← Pick this folder
   ├── game/
   │   ├── script.rpy       ← Text is here
   │   ├── screens.rpy
   │   └── ...
   └── MyGame.exe           ← Or pick this file
```

---

## 🌐 Step 2 — Pick Engine & Languages

On the Dashboard, find the **"Translation Engine & Languages"** card:

| Setting | Recommended | Notes |
|---------|-------------|-------|
| **Engine** | 🌐 Google Translate | Free, no API key needed |
| **Source Language** | 🤖 Auto-detect | Or pick the game's original language |
| **Target Language** | 🇹🇷 Turkish | Or whatever you're translating to |

> 🆕 **First time?** Just leave Google Translate selected. It works immediately with zero setup.

---

## 🚀 Step 3 — Start the Translation

Hit the big glowing button:

```
⚡ 【START TRANSLATION →】
```

The pipeline shows its progress in real-time:

| Stage | Icon | What's happening |
|-------|------|-----------------|
| ✅ Validating | 🔍 | Checking game files |
| 📦 UnRPA | 📂 | Extracting compressed archives |
| 📁 Generating | 📁 | Creating `tl/<lang>/` folder structure |
| 🔍 Parsing | 📖 | Scanning `.rpy` and `.rpyc` files |
| 🌍 Translating | 🌐 | Sending text to translation engine |
| 💾 Saving | 💾 | Writing translated files |
| ✅ Completed | 🎉 | Done! Check the summary |

---

## 🎮 Step 4 — Play Your Translated Game

1. 📁 The translated files are in `tl/<language>/` inside your game folder
2. ▶️ Launch the game normally
3. ⚙️ Go to **Settings → Language**
4. 🌍 Select your new language
5. 🎉 **Enjoy!**

---

## 📊 Translation Times (Approximate)

| Game size | Lines | Google Time | AI Engine Time |
|-----------|-------|-------------|----------------|
| 🟢 Small | ~5,000 | 1–2 min | 3–5 min |
| 🟡 Medium | ~20,000 | 5–10 min | 15–30 min |
| 🔴 Large | ~100,000+ | 20–45 min | 1–3 hours |

> 💡 **Tip:** You can minimize the app and keep working. Translation runs in the background.

---

## 🤔 Something not working?

| Problem | Quick Fix |
|---------|-----------|
| ❌ Translation won't start | Check game path — make sure `game/` folder exists |
| ❌ Google Translate is slow | Settings → raise "Concurrent Threads" to 6–8 |
| ❌ API error (AI engines) | Check your API key in Settings → AI Configuration |
| ❌ Game doesn't show translation | Did you switch the language in Ren'Py settings? |

> 📖 For more help, see the [[FAQ]] page.
