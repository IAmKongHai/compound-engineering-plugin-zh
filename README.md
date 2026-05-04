# Compound Engineering Plugin 中文翻译

这是 [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) 的非官方中文翻译整理项目。

本仓库的目的，是方便中文开发者阅读、研究和理解 Compound Engineering Plugin 中的 agents、skills 和相关工作流文档。中文内容主要由机器翻译生成，未逐字人工校对；如中文翻译与英文原文存在歧义，请以上游英文原文为准。

## 内容

- `3.4.2/`：基于 Compound Engineering Plugin `3.4.2` 整理的文档副本
- `*.md`：英文原文
- `*.zh.md`：对应的简体中文翻译副本
- `translate_markdown_zh.py`：批量生成中文 Markdown 副本的脚本
- `TRANSLATION.md`：翻译范围、方法和维护说明
- `NOTICE.md`：来源、授权和免责声明

## 翻译范围

当前已为 `3.4.2/` 下的 Markdown 文档生成中文副本：

- 源 Markdown：178 个
- 中文副本：178 个
- 中文副本命名规则：`README.md` -> `README.zh.md`

## 使用翻译脚本

脚本通过 Groq 的 OpenAI 兼容接口逐文件翻译 Markdown，并跳过已经存在的 `*.zh.md` 文件。

先创建本地 `.env`：

```bash
cp .env.example .env
```

填写本地 `.env` 中的 `GROQ_API_KEY`，然后运行：

```bash
set -a
source .env
set +a
python3 translate_markdown_zh.py --root .
```

真实 `.env` 不应提交到仓库。

## 上游项目

- 原项目仓库：https://github.com/EveryInc/compound-engineering-plugin
- 原项目许可：MIT License

本仓库不是 EveryInc 官方项目，也不代表 EveryInc。原项目的版权、商标、品牌和官方说明均归原作者或相关权利方所有。

## 许可

本仓库保留原项目的 MIT 许可声明。中文翻译和本仓库新增整理内容在不与上游许可冲突的前提下同样按 MIT License 发布。

