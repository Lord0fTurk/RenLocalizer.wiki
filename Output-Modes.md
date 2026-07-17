# 📦 Output Modes: Standard vs Native TLID

RenLocalizer can produce translations in **two different formats**. Your choice affects game performance and compatibility.

---

## 🎯 Quick Decision Guide

| Your situation | 🏆 Pick this mode |
|---------------|-------------------|
| 🆕 First translation ever | **Standard** (bulletproof) |
| 🎮 Small/medium game (< 50k lines) | **Standard** (works perfectly) |
| 🏟️ Large game (> 50k lines) | **Native TLID** (much faster) |
| 🏗️ Sandbox / simulation game | **Native TLID** (dynamic text overload) |
| 🔞 Adult game | **Standard** (more tested) |

---

## ✨ Mode 1: Standard (Strings.json + Runtime Hook)

The default mode. **Every line** goes through a runtime hook that intercepts text display and swaps it with the translation.

```
┌──────────┐     ┌──────────────┐     ┌───────────┐
│ Game     │ ──▶ │ Runtime Hook │ ──▶ │ Translated│
│ displays │     │ (looks up in │     │ text      │
│ text     │     │ strings.json)│     │ appears   │
└──────────┘     └──────────────┘     └───────────┘
```

✅ **Pros:**
- Works with every Ren'Py game
- Catches ALL text — dialogs, UI, menus, screens
- Most battle-tested mode (years of use)

⚠️ **Cons:**
- Slight performance overhead on every text display
- Full runtime hook is ~1,035 lines of code
- Can cause stutter in games with 100+ text renders per frame

---

## ⚡ Mode 2: Native TLID (Experimental)

**Dialog** is written directly as Ren'Py translation blocks (`translate turkish start_52f47bbf:`). **UI text** still uses a lightweight runtime hook.

```
┌──────────┐     ┌──────────────────┐     ┌───────────┐
│ Game     │ ──▶ │ Ren'Py's native  │ ──▶ │ Translated│
│ displays │     │ translation      │     │ dialog    │
│ dialog   │     │ system (built-in)│     │ appears   │
└──────────┘     └──────────────────┘     └───────────┘

┌──────────┐     ┌────────────────────────────┐     ┌───────────┐
│ Game     │ ──▶ │ Ren'Py's native             │ ──▶ │ Translated│
│ displays │     │ translation system          │     │ dialog    │
│ dialog   │     │ (matches TLID blocks)       │     │ appears   │
└──────────┘     └────────────────────────────┘     └───────────┘

┌──────────┐     ┌────────────────────────────┐     ┌───────────┐
│ Game     │ ──▶ │ Auto-exported              │ ──▶ │ Translated│
│ displays │     │ translate strings: blocks  │     │ UI text   │
│ UI text  │     │ (Ren'Py native, no hook)   │     │ appears   │
└──────────┘     └────────────────────────────┘     └───────────┘
```

✅ **Pros:**
- **Pure native speed** — no Python code runs during gameplay
- Dialog uses Ren'Py's own optimized C-level lookup
- UI text uses built-in `translate strings:` system
- Zero memory overhead, zero scripts
- Works perfectly for ~90% of games

⚠️ **Cons:**
- Dynamic Python {variable} texts and runtime-concatenated strings (quest + "(?)" buttons) may not be captured
- Some games define UI text in Python data structures — these are extracted but shouldn't miss in most cases
- If parts of the interface stay untranslated, switch to **Standard mode**

---

## 🔬 Technical Differences

| Aspect | Standard Mode | Native TLID Mode |
|--------|--------------|------------------|
| 📄 **Dialog format** | `strings.json` entries | `translate turkish start_<hash>:` blocks |
| 📄 **UI text format** | `strings.json` entries | Auto-exported `translate strings:` blocks |
| 🔌 **Runtime hook** | ~1,035 lines (full hook) | ❌ None — pure native |
| 🐍 **Python compat** | Python 3 only | Python 2 + 3 (no scripts) |
| 🧪 **Maturity** | Years of production use | New in v2.8.8 |
| 🏎️ **Performance** | Baseline | ⚡ Fastest (zero overhead) |
| 📋 **Screen harvesting** | ✅ Yes | ❌ Not needed (native) |
| 🔄 **Template matching** | ✅ Yes | ❌ For dynamic {variable} texts |
| 🌍 **RTL support** | ✅ Built-in | ✅ Ren'Py handles it |
| 🔗 **Dynamic/concatenated text** | ✅ Handled | ⚠️ May miss some |

---

## 🔄 Switching Modes

You can switch between modes **anytime**. Just:

1. ⚙️ Open **Settings → Output Mode**
2. 🔘 Click **Standard** or **Native TLID**
3. 🚀 Start translation again

> 💡 **Existing translations are preserved.** Only newly processed lines use the new format. To fully switch, clear the Translation Memory first.

---

## ⚠️ Known Limitation

**Python-defined UI text** (quest logs, schedules, dynamically generated screen text) may not be fully translated in Native TLID mode. These texts are stored in Python variables like:

```python
default quests = {
    "main_1": {"name": "Main Story", "objective": "Visit the coffeeshop"}
}
```

Ren'Py's native `translate strings:` system cannot match Python f-string interpolated text. If you notice untranslated screen text or menu labels, switch to **Standard mode** — its runtime hook handles these edge cases better.

> 🔄 **Switch anytime:** Settings → Output Mode → Standard → re-translate.
