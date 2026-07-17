# 📥 Installation Guide

Getting RenLocalizer up and running takes less than a minute.

---

## 🪟 Windows (Recommended)

```mermaid
graph LR
    A[Download ZIP] --> B[Extract]
    B --> C[Run .EXE]
    C --> D[✨ Ready!]
```

1. 🖱️ Go to the [Releases page](https://github.com/Lord0fTurk/RenLocalizer/releases)
2. 📦 Download the latest `RenLocalizer_vX.X.X_Windows.zip`
3. 📂 Extract to any folder (Desktop, Program Files, USB stick — works anywhere)
4. 🚀 Double-click `RenLocalizer.exe`

> Windows Defender might show a warning — just click **"Run anyway"**. This is an open-source project, 100% safe.

---

## 🐧 Linux

### 🥧 Option A — AppImage (Recommended)

```bash
chmod +x RenLocalizer-Linux-x64.AppImage
./RenLocalizer-Linux-x64.AppImage
```

### 🐍 Option B — From Source

```bash
git clone https://github.com/Lord0fTurk/RenLocalizer.git
cd RenLocalizer
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python run_lite.py
```

### 🔧 Linux Troubleshooting

| Problem | Solution |
|---------|----------|
| ❌ "Could not initialize GLX" | `QT_QUICK_BACKEND=software ./RenLocalizer.sh` |
| ❌ Missing emoji/icons | `sudo apt install fonts-noto-color-emoji` (Ubuntu) or `sudo dnf install google-noto-color-emoji-fonts` (Fedora) |

---

## 🍎 macOS

```bash
git clone https://github.com/Lord0fTurk/RenLocalizer.git
cd RenLocalizer
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 run_lite.py
```

---

## ✅ First Launch Checklist

When the app opens, you'll see:

```
┌─────────────────────────────────────────────────┐
│ 🏠 | ⚙️ | 📋 | 🛠️     ← Sidebar navigation      │
│                                                   │
│  ┌────── Project Setup ──────┐                    │
│  │ 📁 Browse Folder          │ ← Click here!      │
│  │ 🎮 Browse EXE File        │                    │
│  └────────────────────────────┘                    │
│                                                   │
│  ⚡ [████████████████████] System Ready           │
└─────────────────────────────────────────────────┘
```

> 💡 **Portable-friendly:** All settings are saved in `config.json` next to the executable. Copy the whole folder to a USB stick and run it anywhere.

---

## ➡️ Next: [[Quick-Start]]
