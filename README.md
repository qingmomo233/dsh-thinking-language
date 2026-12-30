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
3. 下一次**模型调用**即生效，已有会话无需重开；每次模型调用前都会追加一条语言提醒。

语言标签按「精确 id → 地区变体 → 语言代码」匹配：`zh`、`zh-Hans`、`zh-CN`
映射为简体中文，`zh-Hant`、`zh-TW`、`zh-HK` 映射为繁体中文；扩展子标签
（如 `zh-CN-u-nu-hanidec`）与 POSIX 修饰会被忽略，无法识别时才回退英文。

设置保存在用户设置的 `thinking-language` 命名空间中，重启后保留。

## 兼容性

适配 **DSH 0.2.2-rc.2 至 0.4.x**（桌面端与网页版），通过 `engines.dsh` 声明
`>=0.2.2-rc.2 <0.5.0-0`。已在 **0.4.0-rc.2** 上运行完整测试；0.2.2-rc.2、
0.3.0-rc.4、0.4.0-rc.1 的宿主与客户端 API 已做兼容核对。

DSH 0.2.2 与 0.2.3 的浏览器设置接口仍使用旧的命名空间白名单，需要运行插件
自带的补丁后才能持久化设置（0.2.6 起自动暴露，无需补丁）：

```bash
node <插件安装目录>/scripts/patch-apiproxy.mjs --write
```

脚本默认只做检测；加 `--write` 才会写入并保留 `.bak` 备份。它会自动查找 Linux
的 `~/.dsh` 与 Windows 桌面端的 DSH 目录，也可用 `DSH_HOME` 指定主目录。
修改后重启 DSH。
