<div align="center">

🌐 **简体中文** | [English](README.en.md)

</div>

# dsh-thinking-language

一个 DeepSeek Harness 插件，用于切换智能体**思考过程（推理 / 链式思考）的语言**。
支持中文（简/繁）、英文、俄语、法语、德语、西班牙语、阿拉伯语、葡萄牙语、日语，
也可以选择「跟随系统（自动）」。

## 支持的语言

`auto`（跟随系统） · `zh-CN` 简体中文 · `zh-TW` 繁體中文 · `en` English ·
`ru` Русский · `fr` Français · `de` Deutsch · `es` Español · `ar` العربية ·
`pt` Português · `ja` 日本語

> 该设置只影响模型的内部思考过程，**不会改变**最终回答的语言。

## 安装方式

### 通过官方插件管理器安装（推荐）

桌面端与网页版使用同一套插件管理器：

1. 打开 **插件** 页面（侧栏「插件」，或「设置 → 插件管理」）。
2. 点击 **添加插件**，在输入框中填入：
   ```
   github:qingmomo233/dsh-thinking-language
   ```
   也可以填写本地插件目录的绝对路径。
3. 按提示完成安装并启用；如未自动生效，重启 Harness 即可。

### 命令行安装

```bash
dsh plugin --profile web add github:qingmomo233/dsh-thinking-language
```

桌面端由应用自身管理主目录，请使用界面中的「添加插件」。

## 使用说明

1. 打开 **设置** → **思考语言**。
2. 选择思考语言：
   - 选择具体语言后，模型的思考过程将使用该语言。
   - 选择「跟随系统（自动）」时，语言按以下顺序确定：设置里明确选过的界面语言 →
     操作系统语言（`Intl` 以及 `LC_ALL` / `LC_MESSAGES` / `LANG` / `LANGUAGE`
     环境变量）→ 英文。
3. 开启**新会话**后生效；指令在每次组装提示词时求值。

语言标签按「精确 id → 地区变体 → 语言代码」匹配：`zh`、`zh-Hans`、`zh-CN`
映射为简体中文，`zh-Hant`、`zh-TW`、`zh-HK` 映射为繁体中文；扩展子标签
（如 `zh-CN-u-nu-hanidec`）与 POSIX 修饰会被忽略，无法识别时才回退英文。

设置保存在用户设置的 `thinking-language` 命名空间中，重启后保留。

## 兼容性

适配 **DSH 0.4.0-rc.1**（桌面端与网页版），通过 `engines.dsh` 声明 `^0.4.0-rc.1`。
