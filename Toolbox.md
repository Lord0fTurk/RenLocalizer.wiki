# 🛠️ Toolbox

The Toolbox tab (5th icon in the sidebar) gives you **4 essential tools** to polish your translation. No command line, no complex setup — just click and go.

---

## 🔤 Tool 1: Font Helper & Injector

> **Problem:** Turkish characters (İ, Ö, Ü, Ğ, Ş, Ç) show as `□□□` or `[]` in-game.  
> **Solution:** Two tools work together — **Font Check** scans for hardcoded fonts, **Google Font Injector** downloads and injects Unicode-compatible fonts.

### 🎯 When to use

Your translated game looks like this: `Merhaba, □□□ □□□□?`  
Instead of: `Merhaba, nasılsın?`

### 📋 How to use

```
Step 1  ──▶  Select your game project (should already be loaded)
Step 2  ──▶  Set your target language (e.g., Turkish)
Step 3  ──▶  Click "⚡ Run Font Injector" to check compatibility
Step 4  ──▶  Click "🔽 Google Fonts" to download and inject a compatible font
Step 5  ──▶  Launch the game — characters now display correctly! ✅
```

### 🧠 Google Font Injector

Automatically downloads fonts from Google Fonts (Noto Sans, Inter, Open Sans for Turkish; plus Arabic, Persian, CJK, Cyrillic, Thai, Vietnamese) and injects them using Ren'Py's runtime font hook system. Works even with hardcoded fonts.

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
> **Solution:** This tool extracts recurring terms into a glossary file. For full glossary management (add/delete, import/export, batch translate), use the dedicated **📚 Glossary** sidebar tab.

### 🎯 When to use

- Before starting a large translation project
- You want consistent terminology across the whole game
- Building a reference list for your translation team

### 📋 How to use (Toolbox)

```
Step 1  ──▶  Select your game project
Step 2  ──▶  Click "📚 Run Glossary Extractor" in Toolbox
Step 3  ──▶  Go to the Glossary sidebar tab to view, edit, and manage terms
Step 4  ──▶  Import/export or batch translate empty terms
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

> 💡 **Tip:** Use the **Glossary** sidebar tab (4th icon) for full term management — add terms manually, import from JSON/CSV/XLSX, export, and batch translate empty terms via Google.
