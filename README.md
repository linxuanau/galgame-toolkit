# Galgame Toolkit

这是一个面向 Codex 的简体中文技能，用于查找 Galgame 和视觉小说的发行入口、匹配汉化补丁、自制中文补丁，以及解包本地游戏资源。

## 功能

- 核对游戏原名、发行版本、平台和语言，查找官方或授权的购买、下载和试玩入口。
- 查找对应版本的汉化补丁，核对安装位置、补丁覆盖范围和回退方式。
- 找不到适配补丁时，从本地原文开始翻译，按章节与路线记录进度，核对分支、占位符、字体和实际加载。
- 解压普通及分卷压缩包，识别游戏引擎资源包，按需提取 CG、立绘、背景、音频或脚本。

## 在 Codex 中使用

把仓库克隆到本地，或解压发布包。用 Codex 打开包含本 README 的目录，保留 `.agents` 目录，然后在消息中输入 `$galgame-toolkit` 和任务描述。

- `$galgame-toolkit 帮我找《游戏名》的官方下载入口，以及适配 Steam 版的简体中文补丁。`
- `$galgame-toolkit 给我提供的本地游戏制作汉化补丁，先验证菜单、序章和第一个选项，再按路线继续。`
- `$galgame-toolkit 从这个本地游戏文件夹提取 CG，本体与 DLC 分开保存，保留画面差分。`

需要在其他项目中使用时，可把 `.agents/skills/galgame-toolkit` 整个目录复制到该项目的 `.agents/skills/`，或复制到用户主目录下的 `.agents/skills/`。 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills)

检索入口和补丁需要联网。自行汉化和提取需要本地游戏或可读的资源文件，具体工具取决于引擎和游戏版本。

## 仓库文件

- [SKILL.md](.agents/skills/galgame-toolkit/SKILL.md) 存放任务处理流程。
- [agents/openai.yaml](.agents/skills/galgame-toolkit/agents/openai.yaml) 定义 Codex 中的显示名称、简介和示例提示词。

## 许可证

本仓库采用 [MIT 许可证](LICENSE)。
