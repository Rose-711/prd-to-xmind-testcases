# prd-to-xmind-testcases

将 PRD / 需求文档转换为可导入 XMind 的 Markdown 测试用例大纲。

这个 skill 适合测试工程师在阅读需求后快速生成结构化测试点，输出结果可通过 XMind 的 Markdown 导入能力转换为思维导图。

## 功能特性

- 支持从 PRD / 需求文档生成 XMind 测试用例大纲
- 支持 `.docx`、`.pdf`、`.txt`、`.md` 等常见需求文档格式
- 按功能 / 模块拆分测试点，便于评审和补充
- 默认覆盖正向、反向、边界值、等价类、场景法、状态流转等测试设计方法
- 当需求涉及接口或用户明确要求接口测试时，可参考接口测试规范补充请求参数、响应、错误码、鉴权、权限、幂等、并发等场景
- 当用户明确要求性能测试时，可参考性能测试规范补充指标、基线、压测场景、瓶颈、降级等场景
- 输出为 XMind 可导入的 Markdown 文件

## 目录结构

```text
prd-to-xmind-testcases/
├── .gitignore
├── LICENSE
├── README.md
├── SKILL.md
├── references/
│   ├── api-testcases-standard.md
│   ├── general-testcases-standard.md
│   ├── performance-testcases-standard.md
│   ├── testcase-structure.md
│   └── xmind-outline-format.md
└── requirements/
    └── README.md
```

## 目录说明

| 路径 | 说明 |
| --- | --- |
| `SKILL.md` | Skill 的核心说明文件，定义触发场景、输入方式、工作流和输出要求。 |
| `references/testcase-structure.md` | 测试用例思维导图层级结构规范。 |
| `references/xmind-outline-format.md` | XMind Markdown 导入格式规范。 |
| `references/general-testcases-standard.md` | 通用功能测试设计规范。 |
| `references/api-testcases-standard.md` | 接口测试设计规范。 |
| `references/performance-testcases-standard.md` | 性能测试设计规范。 |
| `requirements/` | 本地临时放置 PRD / 需求文档的目录。不要提交真实业务需求文档。 |

## 安装到 Codex

将本仓库复制到 Codex 的用户级 skills 目录。

Windows:

```text
C:\Users\<你的用户名>\.codex\skills\prd-to-xmind-testcases
```

macOS / Linux:

```text
~/.codex/skills/prd-to-xmind-testcases
```

复制后保持如下结构：

```text
~/.codex/skills/prd-to-xmind-testcases/SKILL.md
~/.codex/skills/prd-to-xmind-testcases/references/
~/.codex/skills/prd-to-xmind-testcases/requirements/
```

安装完成后重启 Codex，使新 skill 生效。

## 安装到其他支持 Skill 的 AI 工具

如果你的工具支持本地 skill / rule / instruction 目录，可以将整个 `prd-to-xmind-testcases` 目录复制到对应的用户级 skill 目录。

关键要求：

- `SKILL.md` 必须保留在 skill 根目录
- `references/` 必须与 `SKILL.md` 同级
- 不要只复制 `SKILL.md`，否则测试规范文件无法被读取

## 使用方式

### 方式一：读取 requirements 目录中的需求文档

将需求文档放入 `requirements/`，然后在 Codex 中输入：

```text
读取 requirements 里的需求文件，生成 XMind 测试用例
```

如果 `requirements/` 下有多个需求文档，Codex 应先列出候选文件，让你选择后再生成。

### 方式二：指定任意本地文件路径

```text
根据 D:\需求文档\订单管理PRD.md 生成 XMind 测试用例
```

支持的输入格式：

- `.docx`
- `.pdf`
- `.txt`
- `.md`

### 方式三：直接粘贴需求正文

```text
根据下面这段 PRD 生成 XMind 测试用例：
...
```

## 示例指令

```text
读取 requirements 里的需求文件，生成测试用例
```

```text
根据 requirements 目录下的 PRD 生成思维导图测试用例
```

```text
根据这份 PRD 生成 XMind Markdown 格式的测试用例
```

```text
按接口测试维度，基于这份 PRD 生成测试用例
```

```text
按性能测试维度，基于这份需求生成测试点
```

## 输出格式

默认输出 Markdown 文件，结构类似：

```markdown
# 测试用例-产品名

## 登录模块

### 用户登录

#### 正向-正确账号密码登录成功
- 步骤：输入正确账号和密码，点击登录
- 预期：登录成功并进入首页

#### 反向-错误密码登录失败
- 步骤：输入正确账号和错误密码，点击登录
- 预期：提示账号或密码错误，不进入首页
```

XMind 导入后会转换为：

```text
中心主题：测试用例-产品名
一级分支：登录模块
二级分支：用户登录
三级分支：正向-正确账号密码登录成功 / 反向-错误密码登录失败
子节点：步骤 / 预期
```

## XMind 导入方法

1. 保存 skill 生成的 `.md` 文件
2. 打开 XMind
3. 选择 `文件` -> `导入` -> `Markdown`
4. 选择生成的 `.md` 文件
5. 确认导入

注意：XMind 不支持将普通 `.txt` 文本直接导入为大纲，也不建议依赖复制粘贴纯文本生成思维导图。

## 测试设计规范

默认会参考 `references/general-testcases-standard.md`，覆盖：

- 正向测试
- 反向 / 异常测试
- 边界值
- 等价类
- 场景法
- 状态与流程
- 权限和数据隔离场景，视需求内容补充

当用户明确要求接口测试，或 PRD 明确涉及接口返回、上传、同步、调用方兼容等内容时，可参考 `references/api-testcases-standard.md`。

当用户明确要求性能测试时，可参考 `references/performance-testcases-standard.md`。

## 隐私与安全建议

公开仓库不要提交真实业务 PRD、客户资料、内部接口文档或生成的测试用例结果。

推荐做法：

- `requirements/` 只保留 `README.md`
- 本地使用时再临时放入 PRD
- 生成的 `.md`、`.xlsx`、`.csv`、`.xmind` 文件不要提交到公共仓库
- 如需提供示例，使用脱敏的 demo PRD

本仓库已提供 `.gitignore`，默认忽略 `requirements/` 下除 README 外的所有文件。

## 当前限制

- 当前版本主要是提示词型 skill，没有内置自动校验脚本
- 不会自动保证 XMind Markdown 层级完全无误，建议生成后快速检查标题层级
- 不会自动导出 Excel、CSV 或 OPML
- 对复杂 PRD，建议先让 Codex 输出“识别到的模块清单”，确认无遗漏后再生成完整测试用例

## 建议的工作流

1. 放入或指定 PRD
2. 先让 Codex 识别功能模块、业务规则、字段约束、状态流转、权限点、接口影响点
3. 确认模块没有遗漏
4. 再生成 XMind Markdown 测试用例
5. 导入 XMind 后人工补充项目特有细节

## License

MIT License. See [LICENSE](LICENSE).

