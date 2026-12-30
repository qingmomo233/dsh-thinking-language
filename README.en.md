<div align="center">

[**简体中文**](README.md) | 🌐 English

</div>

# dsh-thinking-language

A DeepSeek Harness plugin that lets you switch the language of the agent's
**thinking/reasoning process** (chain-of-thought). Supports Chinese (Simplified
and Traditional), English, Russian, French, German, Spanish, Arabic, Portuguese
and Japanese, or "auto" to follow the system locale.

## Supported languages

`auto` (follow the system) · `zh-CN` 简体中文 · `zh-TW` 繁體中文 · `en` English ·
`ru` Русский · `fr` Français · `de` Deutsch · `es` Español · `ar` العربية ·
`pt` Português · `ja` 日本語

> The setting only targets the model's internal thinking process; it does
> **not** change the language of the final answer.

## Install

### From the official plugin manager (recommended)

Desktop and web share the same plugin manager:

1. Open the **Plugins** page (sidebar **Plugins**, or **Settings → Plugin
   manager**).
2. Click **Add plugin** and enter:
   ```
   github:qingmomo233/dsh-thinking-language
   ```
   An absolute path to a local plugin directory also works.
3. Finish the installation and enable the plugin; restart Harness if it does
   not take effect automatically.

### Command line

```bash
dsh plugin --profile web add github:qingmomo233/dsh-thinking-language
```

The desktop app manages its own home; use **Add plugin** in the UI there.

## Usage

1. Open **Settings** → **Thinking language**.
2. Pick a language:
   - Choosing a specific language makes the model's thinking process use that
     language.
   - With *Follow the system (auto)* the language is resolved in this order: the
     UI language explicitly chosen in Settings → General → Language, then the
     operating-system locale (host `Intl` plus the `LC_ALL` / `LC_MESSAGES` /
     `LANG` / `LANGUAGE` environment variables), then English.
3. Applies to the **next model call** — no new session is needed; a fresh
   language reminder is appended before every model call.

Language tags match hierarchically: exact id, then region variant, then
language code. `zh`, `zh-Hans`, `zh-CN` map to Simplified Chinese;
`zh-Hant`, `zh-TW`, `zh-HK` map to Traditional Chinese. Extension subtags
(`zh-CN-u-nu-hanidec`) and POSIX modifiers are ignored; only an unrecognised
locale falls back to English.

The setting is stored in the `thinking-language` namespace of the user
settings and persists across restarts.

## Compatibility

Targets **DSH 0.2.2-rc.2 through 0.4.x** (desktop and web) through `engines.dsh`
(`>=0.2.2-rc.2 <0.5.0-0`). The full test suite has been run on **0.4.0-rc.2**;
the host and client APIs of 0.2.2-rc.2, 0.3.0-rc.4, and 0.4.0-rc.1 have been
checked for compatibility.

DSH 0.2.2 and 0.2.3 still use the old settings-namespace allowlist in their
browser API, so settings persist only after running the plugin's bundled patch
(automatic from 0.2.6 onward):

```bash
node <plugin-install-dir>/scripts/patch-apiproxy.mjs --write
```

The script is a detection-only dry run unless `--write` is passed, keeps a
`.bak` backup, and finds both Linux `~/.dsh` and Windows desktop DSH homes; set
`DSH_HOME` to point at a custom home. Restart DSH afterwards.
