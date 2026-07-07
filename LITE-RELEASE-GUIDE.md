# RenLocalizer Lite: Setup, Decoupled Protection & Optimization Guide

Welcome to the **RenLocalizer Lite** user wiki! This guide provides comprehensive instructions for setting up cloud and local translation engines, selecting optimal models, understanding the decoupled placeholder protection systems, and maximizing translation speeds.

---

## 1. Overview of Translation Engines

RenLocalizer Lite supports four major translation endpoints designed to balance cost, privacy, and speed:

| Engine | Setup | Cost | Best For |
| :--- | :--- | :--- | :--- |
| **Google Translate** | Zero configuration. No API keys required. | Free | Fast, generic translation of UI and casual dialogues. |
| **OpenAI (GPT-4o-mini)** | Requires an OpenAI API key. | Very Low | High-quality narrative, nuanced dialogue, and structured output. |
| **DeepSeek (V4-Flash)** | Requires a DeepSeek API key (uses default `deepseek-v4-flash`). | Ultra Low | Economic, high-quality translation at scale. |
| **Local LLM (Ollama/LM Studio)** | Fully offline. Connects to local hosts. | Free | Maximum privacy, uncensored/adult translations, and zero cost. |

---

## 2. Local LLM Setup Guide (Offline Translation)

Running translation engines locally on your GPU guarantees **complete privacy** and prevents cloud bills.

### 2.1 Backend Server Setup
To use a local model, you must have an inference backend running in the background.

*   **Ollama (Recommended):**
    *   Install Ollama from [ollama.com](https://ollama.com).
    *   Start the server and run your model in the console (e.g., `ollama run qwen2.5-coder:7b-instruct`).
    *   In RenLocalizer Lite Settings, set the **Ollama / LM Studio URL** to `http://localhost:11434/v1` (or leave blank to use the default).
*   **LM Studio:**
    *   Install LM Studio from [lmstudio.ai](https://lmstudio.ai).
    *   Download your desired GGUF model and load it.
    *   Go to the "Local Server" tab, select the model, and click **Start Server**.
    *   In RenLocalizer Lite Settings, set the URL to `http://localhost:1234/v1`.

### 2.2 Critical: Choosing Uncensored / Abliterated Models
Visual novels frequently contain adult themes, violence, romance, or taboo slang. 

> [!WARNING]
> Mainstream "Instruct" models (such as base `Llama-3-Instruct` or `Qwen-Instruct`) have strict safety alignments and will refuse to translate adult content, returning errors like *"I cannot assist with this request."* which skips translation of whole dialogue blocks.

To prevent refusals, you **MUST** download and run **Uncensored** or **Abliterated** weights:
*   **Dolphin Series:** (e.g., `dolphin-3.0`, `dolphin-2.9-llama3-8b`) - Trained specifically to be helpful and uncensored.
*   **Abliterated Models:** (e.g., `Llama-3-Abliterated`, `Llama-4-Abliterated`) - surgically modified weights where safety refusal neurons are removed.
*   **Qwen-Uncensored / Qwen-3-Uncensored:** Highly recommended for non-Western target languages (superior multilingual translation accuracy).

---

## 3. Decoupled Placeholder Protection System

RenLocalizer Lite features a completely decoupled protection system for traditional Neural Machine Translation (NMT) and Large Language Models (LLMs). This separation is crucial because NMT and LLMs process text differently.

### 3.1 Google Translate (NMT) Protection Path
*   **Mechanism:** Uses custom Mathematical Unicode Brackets (`⟦RLPHxxxx_N⟧`).
*   **Why it's used:** Google Translate often attempts to translate or phoneticise (transliterate) Latin abbreviation tokens (e.g., changing `VAR0` to Cyrillic `ВАР0`). Mathematical brackets `⟦` (U+27E6) and `⟧` (U+27E7) are treated as immutable mathematical punctuation by Google's translation models and remain completely untouched during translation.

### 3.2 AI & LLM Engines (OpenAI, DeepSeek, Local LLM) Protection Path
*   **Mechanism:** Uses native XML tags (`<ph id="N">[variable]</ph>`).
*   **Why it's used:**
    *   **Tokenizer Compatibility:** Rare Unicode characters like `⟦` and `⟧` break LLM tokenizers, splitting them into multiple subword tokens. This inflates context length and dilutes the model's attention.
    *   **Contextual Awareness:** In traditional systems, variables are hidden entirely (`⟦0⟧`). In the XML path, the model sees the raw variable name inside the XML tag: `<ph id="0">[player_name]</ph>`. This allows the LLM to understand whether the placeholder represents a name, number, or object, enabling it to output correct gender markers, possessive endings, and grammar suffixes (e.g. *"Merhaba [player_name]!"* instead of grammatical mismatch).
    *   **Strict Preservation:** System prompts are configured to instruct the model to respect and bypass content wrapped in `<ph id="N">...</ph>` tags entirely.

---

## 4. Glossary (Term Protection) Systems

RenLocalizer's glossary system is fully integrated into the decoupled protection layers to prevent engines from destroying protected terminology.

### 4.1 NMT Glossary Mode
Glossary terms are converted to Unicode bracket tokens (`⟦RLPH{ns}_G{n}⟧`). Upon response retrieval, they are reconstructed into their defined target translation equivalents.

### 4.2 LLM XML Glossary Mode
*   **Mechanism:** Glossary terms are dynamically mapped to XML tags: `<ph id="G{n}">{original_term}</ph>`.
*   **Why it's superior:** The LLM receives the original term as context and can wrap its translation naturally around the tag.
*   **Alphanumeric Tag Mapping:** The syntax resolver utilizes alphanumeric tag matching (`([A-Za-z0-9_]+)`) inside `restore_renpy_syntax_xml` to guarantee that glossary indices (like `G0`, `G1`) are successfully matched and replaced with their targeted translations.

---

## 5. Specialized Translation Modes (TL Retranslation Mode)

RenLocalizer Lite features an intelligent directory scanner that automatically switches operation modes depending on the selected folder type.

### 5.1 Ren'Py SDK `tl/` Directory Translation
Instead of selecting the root game directory (which triggers a full source `.rpy` extraction and compilation pipeline), you can select a **translations folder** directly.
*   **Trigger Condition:** Select a folder named `tl` (or a specific language folder inside `tl/`, e.g., `game/tl/turkish`).
*   **What it does:** The backend automatically switches to **TL Retranslation Mode**. Instead of decompiling/extracting game files, it parses the existing translation `.rpy` files using the `TLParser` subsystem.
*   **Preservation Rules:**
    *   It **preserves** all dialogue lines that are already translated.
    *   It scans and translates only the empty translation templates (e.g. lines with empty quotes: `new ""`).
    *   It writes the translations in-place directly into your existing translation files.
*   **Use Cases:** Highly recommended when updating a game that has an official/partial translation template, or when you only want to fill in untranslated dialogue gaps without altering custom translations.

---

## 6. Performance Tuning & Optimization

### 6.1 Concurrency (Parallel Requests) & VRAM limits
*   Consumer GPUs (8GB–16GB VRAM) running local models cannot process many requests simultaneously without throttling.
*   **Tuning:** In Settings under **Parallel Requests (Concurrency)**, set the value to **1 or 2**. Lower concurrency avoids GPU VRAM thrashing and timeouts.

### 6.2 Prefix Caching (Speed Up Prompt Prefill)
*   LLMs take time to read system prompt rules before generating answers. Re-reading this prompt for every request slows translations.
*   **Tuning:** RenLocalizer Lite uses static prompt pre-evaluation caching. Keep your **Model Keep-Alive** configuration in Ollama set to infinite (`keep_alive = -1` or `60m`) so the KV (Key-Value) cache of instructions remains loaded in GPU memory. This will speed up translations **by up to 3x**.

---

## 7. Technical Failsafes & Integrity Checkers

### 7.1 XML tag remnant checks
In the event that an LLM returns a corrupted translation or leaks XML tags (such as forgetting to close `<ph>` tags), the pipeline performs a structural check in `_classify_translation_corruption`:
*   If `<ph id=` or `</ph>` is found in the final restored translation, the string is flagged as a `placeholder_remnant` corruption and rejected. The pipeline gracefully reverts to the original source text.

### 7.2 Native GBNF JSON Schema Constraint
For OpenAI, DeepSeek, and Local LLMs, the app passes a strict JSON Schema format constraint payload (`response_format` JSON schema).
*   **How it works:** The backend engine uses **Logit Masking** to force token generation to strictly match the requested JSON format: `{'translations': [{'id': integer, 'translated_text': string}]}`.
*   **Failsafe:** If a custom local server fails on structured output (returns HTTP 400), RenLocalizer dynamically disables the JSON constraint and retries immediately in standard text mode.

---

## 8. Key Features & Settings Explained

RenLocalizer Lite provides multiple optimization and usability features that help maintain consistent translation runs:

### 8.1 Stable Project ID Matching (Smart Cache Persistence)
*   **The Problem:** Traditional translation databases use the game's parent folder name as a unique identifier. When you update a game (e.g. from `MyGame v0.1` to `MyGame v0.2`), the folder name changes, which would normally reset your Translation Memory (TM) cache.
*   **The Solution:** RenLocalizer Lite uses a multi-tier project identifier resolution. It scans `game/options.rpy` for `config.save_directory` or `config.name` first, then inspects executable filenames, and only falls back to directory names if no metadata is found.
*   **Impact:** Your translations automatically persist across game version upgrades without requiring manual database migration.

### 8.2 RPYC AST Parsing (Always-On Fallback)
*   RenLocalizer always reads `.rpyc` files (compiled Ren'Py scripts) side-by-side with raw `.rpy` source scripts.
*   If a game distributor strips the original `.rpy` source code, RenLocalizer can still extract and translate the game dialogue using bytecode decompilation and abstract syntax trees (AST).

### 8.3 Interface Language & Theme Hot-Swapping
*   The application includes **9 UI languages** (English, Turkish, German, French, Spanish, Russian, Persian, Chinese Simplified, and Japanese) and **6 color themes** (Dark, Light, Red, Turquoise, Green, Neon).
*   Switching languages or themes does not require restarting the application; all menus and progress indicators adjust in real-time.
