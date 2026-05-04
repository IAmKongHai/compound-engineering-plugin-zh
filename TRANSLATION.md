# 翻译说明

## 目的

本项目为 Compound Engineering Plugin 文档提供简体中文副本，方便中文开发者研究其 agents、skills、工作流和插件结构。

## 来源

- 上游项目：https://github.com/EveryInc/compound-engineering-plugin
- 当前整理目录：`3.4.2/`
- 原始许可：MIT License

## 范围

本次翻译覆盖 `3.4.2/` 下的 Markdown 文档：

- 源 Markdown：178 个
- 中文副本：178 个
- 输出命名：在原文件名后添加 `.zh.md`

例如：

- `3.4.2/README.md`
- `3.4.2/README.zh.md`

## 方法

翻译由 `translate_markdown_zh.py` 批量生成。脚本会：

- 扫描指定目录下的 Markdown 文件
- 跳过已经存在的 `*.zh.md`
- 调用 Groq OpenAI 兼容接口逐文件翻译
- 保留 Markdown 结构、代码块、路径、命令、变量名和模板占位符
- 对空输出和异常过短输出做失败保护

默认配置见 `.env.example`。

## 维护

上游文档更新后，可以重新同步英文原文，然后删除需要重译的对应 `*.zh.md` 文件，再运行：

```bash
set -a
source .env
set +a
python3 translate_markdown_zh.py --root .
```

如果需要强制重译全部中文副本，可先备份或删除现有 `*.zh.md` 文件，再重新运行脚本。

## 校对状态

这些中文文档主要由机器翻译生成，仅做了机械完整性校验。内容尚未逐篇人工精校。如发现问题，建议提交 issue 或 PR。

