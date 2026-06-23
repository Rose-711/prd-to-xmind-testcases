# 需求文档目录

这个目录用于本地临时放置 PRD / 需求文档，方便通过 skill 读取并生成 XMind 测试用例。

## 支持格式

- `.docx`
- `.pdf`
- `.txt`
- `.md`

## 使用示例

将需求文档放到本目录后，在 Codex 中输入：

```text
读取 requirements 里的需求文件，生成 XMind 测试用例
```

如果目录中有多个文档，应先列出候选文件并确认要处理哪一个。

## GitHub 提交注意事项

不要把真实业务 PRD、客户资料、内部接口文档或生成的测试用例提交到公共仓库。

本仓库的 `.gitignore` 默认忽略 `requirements/` 下除本 README 外的所有文件。
