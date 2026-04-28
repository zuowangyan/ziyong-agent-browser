# 🌐 Agent Browser 技能（中文版）

基于 Rust 的高速无头浏览器自动化 CLI 工具，让 AI Agent 能够通过命令行控制浏览器。

---

## 📦 安装到 Claude 的方法

### 方法一：通过 Claude 设置安装（推荐）

1. 打开 Claude 聊天界面
2. 进入 **Settings → Features → Skills**
3. 点击 **Add Skill**（添加技能）
4. 将本文件夹中的所有文件上传，或将文件夹路径指向本目录

### 方法二：手动安装

将本文件夹复制到 Claude 的技能目录：

```bash
# 技能目录通常在以下位置之一：
# macOS / Linux
~/.claude/skills/agent-browser-cn/

# 或者通过 Claude Desktop 的技能路径
# 查看 Claude Desktop 设置获取具体路径
```

确保目录结构如下：

```
agent-browser-cn/
├── _meta.json         # 技能元数据
├── SKILL.md           # 核心文档（Claude 读取此文件）
├── CONTRIBUTING.md    # 贡献指南
└── README.md          # 本文件（安装说明）
```

### 方法三：在对话中临时加载

你也可以在和 Claude 对话时上传 SKILL.md 文件，Claude 会在该对话中参考它。

---

## 🔧 前置依赖

使用前需要安装 agent-browser CLI 工具本身：

```bash
# 安装 CLI
npm install -g agent-browser

# 安装浏览器引擎
agent-browser install

# Linux 上如遇依赖问题
agent-browser install --with-deps
```

需要环境中已安装：
- **Node.js** (v18+)
- **npm**

---

## 🚀 快速验证

安装完成后，运行以下命令验证是否正常：

```bash
agent-browser open https://example.com
agent-browser get title
# 应输出：Example Domain
agent-browser close
```

---

## 📖 使用方式

安装技能后，在和 Claude 对话时说：

- "用 agent-browser 帮我抓取这个页面的数据"
- "通过 agent-browser 打开 GitHub trending"
- "用无头浏览器自动化填写这个表单"

> ⚠️ **注意**：如果只说"帮我打开网页"，Claude 可能会使用内置的 Chrome MCP 工具。  
> 要触发本技能，请在请求中**明确提到 agent-browser**。

---

## 📝 文件说明

| 文件 | 说明 |
|------|------|
| `_meta.json` | 技能元数据（slug、版本号） |
| `SKILL.md` | 核心文档 — Claude 在执行任务时读取此文件，包含所有命令和示例 |
| `CONTRIBUTING.md` | 贡献指南 — 如何报告问题 |
| `README.md` | 本文件 — 安装与使用说明 |

---

## 🔗 相关链接

- CLI 工具仓库：https://github.com/vercel-labs/agent-browser
- 原版英文技能：https://github.com/TheSethRose/Agent-Browser-CLI
