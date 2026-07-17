# 🛠️ Toolbox

The Toolbox tab (4th icon in the sidebar) gives you **3 essential tools** to polish your translation. No command line, no complex setup — just click and go.

---

## 🔤 Tool 1: Font Helper & Injector

> **Problem:** Turkish characters (İ, Ö, Ü, Ğ, Ş, Ç) show as `□□□` or `[]` in-game.  
> **Solution:** This tool adds Turkish-compatible fonts to your game.

### 🎯 When to use

Your translated game looks like this: `Merhaba, □□□ □□□□?`  
Instead of: `Merhaba, nasılsın?`

### 📋 How to use

```
Step 1  ──▶  Select your game project (should already be loaded)
Step 2  ──▶  Set your target language (e.g., Turkish)
Step 3  ──▶  Click "🔤 Run Font Injector"
Step 4  ──▶  Launch the game — characters now display correctly! ✅
```

### 🧠 How it works

The tool scans your game for all font references (`gui.text_font`, `style.*.font`, `{font=...}` tags, `FontGroup()`, etc.) and injects font override scripts that support your target language's character set.

> ⚠️ **Backup recommended.** This tool modifies game files (but always safely).

---

## 🩺 Tool 2: Ren'Py Lint Doctor

> **Problem:** Game crashes after translation with "Duplicate translation" or syntax errors.  
> **Solution:** This tool runs Ren'Py's built-in lint checker and reports issues.

### 🎯 When to use

- Game won't start after translation
- "The string X has been translated more than once" error
- Random crashes during gameplay
- You want to check for errors before distributing

### 📋 How to use

```
Step 1  ──▶  Select your game project
Step 2  ──▶  Click "🩺 Run Ren'Py Lint"
Step 3  ──▶  Read the diagnostic output in the log
Step 4  ──▶  Fix reported issues, re-translate if needed
```

### Common Errors & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| 🔴 `duplicate string` | Same `old "text"` appears twice | Clear TM and re-translate |
| 🔴 `invalid syntax` | A Ren'Py tag was corrupted | Switch to Standard output mode |
| 🟡 `unreachable code` | Not translation-related | Safe to ignore |

> 📝 **Requirement:** Ren'Py SDK must be installed on your system for lint to work.

---

## 📚 Tool 3: Glossary Extractor

> **Problem:** Character names, locations, and proper nouns keep getting translated.  
> **Solution:** This tool extracts all recurring terms into a glossary file — protect them in one place.

### 🎯 When to use

- Before starting a large translation project
- You want consistent terminology across the whole game
- Building a reference list for your translation team

### 📋 How to use

```
Step 1  ──▶  Select your game project
Step 2  ──▶  Click "📚 Run Glossary Extractor"
Step 3  ──▶  Find the glossary.json file in the project root
Step 4  ──▶  Edit it to add translations for each term
```

### 📄 Glossary File Format

```json
{
  "Ethan": "Ethan",
  "Elena": "Elena",
  "Redwood City": "Kızıltaş Şehri",
  "The Blackwood Company": "Karaorman Şirketi"
}
```

### 💡 Pro Tips

| Tip | Why |
|-----|-----|
| ✅ Keep character names **unchanged** | They're proper nouns |
| ✅ Translate place names | "Redwood City" → "Kızıltaş Şehri" |
| ✅ Add game-specific terms | "Mana", "HP", "Quest" — whatever is unique |
| ❌ Don't add common words | "Hello", "Goodbye" — let the engine handle these |

> 🔄 The glossary is checked during translation. Terms in the glossary will **never** be translated differently.
