---
name: Agent Browser cn zy
description: 基于 Rust 的高速无头浏览器自动化 CLI 工具，支持 Node.js 备选方案。让 AI Agent 能够通过结构化命令来导航网页、点击、输入和获取页面快照。
read_when:
  - 自动化网页交互
  - 从网页中提取结构化数据
  - 程序化填写表单
  - 测试 Web UI
  - 用 agent-browser 做任何事
metadata:
  clawdbot:
    emoji: 🌐
    requires:
      bins:
        - node
        - npm
allowed-tools: Bash(agent-browser:*)
---

# 使用 agent-browser 进行浏览器自动化

## 它是什么？

agent-browser 是一个**无头浏览器自动化命令行工具**。它在后台启动一个看不见的 Chrome 浏览器，通过命令行控制它：打开网页、点击按钮、填写表单、截图、抓取数据等。

### 与 Claude in Chrome（MCP 浏览器）的区别

| 特性   | Agent Browser（本技能）    | Claude in Chrome（MCP） |
| ---- | --------------------- | --------------------- |
| 运行位置 | 服务器端（无头浏览器）           | 用户本地 Chrome           |
| 执行方式 | 通过 bash 命令行           | MCP 工具调用              |
| 触发方式 | 需明确说"用 agent-browser" | 说"打开网页"即可             |
| 适合场景 | 批量抓取、自动化、数据提取         | 交互式浏览、操作用户账号          |


---

## 安装

### 推荐方式：npm

```bash
npm install -g agent-browser
agent-browser install
agent-browser install --with-deps   # Linux 上如遇依赖问题
```

### 从源码安装

```bash
git clone https://github.com/vercel-labs/agent-browser
cd agent-browser
pnpm install
pnpm build
agent-browser install
```

---

## 快速上手

```bash
agent-browser open <url>        # 打开网页
agent-browser snapshot -i       # 获取可交互元素及其引用
agent-browser click @e1         # 通过引用点击元素
agent-browser fill @e2 "文本"    # 通过引用填写输入框
agent-browser close             # 关闭浏览器
```

## 核心工作流

1. **导航**：`agent-browser open <url>` — 打开目标网页
2. **快照**：`agent-browser snapshot -i` — 获取元素引用（如 `@e1`、`@e2`）
3. **交互**：使用快照返回的引用进行操作
4. **重新快照**：页面跳转或 DOM 发生重大变化后，重新获取引用

> ⚠️ 引用在同一页面内稳定，但页面跳转后会失效，必须重新 snapshot。

---

## 命令大全

### 导航命令

```bash
agent-browser open <url>      # 打开指定 URL
agent-browser back            # 后退
agent-browser forward         # 前进
agent-browser reload          # 刷新页面
agent-browser close           # 关闭浏览器
```

### 页面快照（分析页面结构）

```bash
agent-browser snapshot            # 完整无障碍树
agent-browser snapshot -i         # 仅可交互元素（推荐）
agent-browser snapshot -c         # 精简输出
agent-browser snapshot -d 3       # 限制深度为 3 层
agent-browser snapshot -s "#main" # 仅查看指定 CSS 选择器内的元素
```

### 交互操作（使用 snapshot 返回的 @引用）

```bash
agent-browser click @e1           # 点击
agent-browser dblclick @e1        # 双击
agent-browser focus @e1           # 聚焦元素
agent-browser fill @e2 "文本"      # 清空后输入（推荐用于输入框）
agent-browser type @e2 "文本"      # 追加输入（不清空原内容）
agent-browser press Enter         # 按键
agent-browser press Control+a     # 组合键
agent-browser keydown Shift       # 按住键
agent-browser keyup Shift         # 释放键
agent-browser hover @e1           # 悬停
agent-browser check @e1           # 勾选复选框
agent-browser uncheck @e1         # 取消勾选
agent-browser select @e1 "值"     # 下拉选择
agent-browser scroll down 500     # 向下滚动 500 像素
agent-browser scrollintoview @e1  # 滚动至元素可见
agent-browser drag @e1 @e2        # 拖放
agent-browser upload @e1 file.pdf # 上传文件
```

### 获取信息

```bash
agent-browser get text @e1        # 获取元素文本内容
agent-browser get html @e1        # 获取 innerHTML
agent-browser get value @e1       # 获取输入框的值
agent-browser get attr @e1 href   # 获取指定属性
agent-browser get title           # 获取页面标题
agent-browser get url             # 获取当前 URL
agent-browser get count ".item"   # 统计匹配元素数量
agent-browser get box @e1         # 获取元素边界框坐标
```

### 状态检查

```bash
agent-browser is visible @e1      # 元素是否可见
agent-browser is enabled @e1      # 元素是否可用
agent-browser is checked @e1      # 复选框是否选中
```

### 截图与 PDF 导出

```bash
agent-browser screenshot              # 截图输出到 stdout
agent-browser screenshot path.png     # 保存截图到文件
agent-browser screenshot --full       # 完整页面截图（含滚动区域）
agent-browser pdf output.pdf          # 导出为 PDF 文件
```

### 录屏

```bash
agent-browser record start ./demo.webm    # 开始录制（使用当前 URL 和状态）
agent-browser click @e1                   # 执行操作...
agent-browser record stop                 # 停止并保存视频
agent-browser record restart ./take2.webm # 停止当前录制并开始新录制
```

录制会创建新的上下文，但保留当前会话的 cookies/storage。如果未提供 URL，会自动返回当前页面。建议：先探索页面，确认流程后再开始录制，以获得流畅的演示效果。

### 等待

```bash
agent-browser wait @e1                     # 等待元素出现
agent-browser wait 2000                    # 等待指定毫秒数
agent-browser wait --text "成功"            # 等待页面出现指定文本
agent-browser wait --url "/dashboard"      # 等待 URL 匹配指定模式
agent-browser wait --load networkidle      # 等待网络空闲
agent-browser wait --fn "window.ready"     # 等待 JS 条件为真
```

### 鼠标控制

```bash
agent-browser mouse move 100 200      # 移动鼠标到坐标 (100, 200)
agent-browser mouse down left         # 按下鼠标左键
agent-browser mouse up left           # 释放鼠标左键
agent-browser mouse wheel 100         # 滚轮滚动
```

### 语义定位器（不依赖 @引用的替代方式）

```bash
agent-browser find role button click --name "提交"       # 按角色和名称查找并点击
agent-browser find text "登录" click                     # 按文本查找并点击
agent-browser find label "邮箱" fill "user@test.com"     # 按标签查找并填写
agent-browser find first ".item" click                   # 点击第一个匹配的元素
agent-browser find nth 2 "a" text                        # 获取第 2 个链接的文本
```

### 浏览器设置

```bash
agent-browser set viewport 1920 1080      # 设置视口尺寸
agent-browser set device "iPhone 14"      # 模拟设备
agent-browser set geo 37.7749 -122.4194   # 设置地理位置
agent-browser set offline on              # 切换离线模式
agent-browser set headers '{"X-Key":"v"}' # 设置额外 HTTP 请求头
agent-browser set credentials user pass   # HTTP 基本认证
agent-browser set media dark              # 模拟暗色主题（prefers-color-scheme）
```

### Cookies 与本地存储

```bash
agent-browser cookies                     # 获取所有 cookies
agent-browser cookies set name value      # 设置 cookie
agent-browser cookies clear               # 清除所有 cookies
agent-browser storage local               # 获取所有 localStorage
agent-browser storage local key           # 获取指定 key 的值
agent-browser storage local set k v       # 设置值
agent-browser storage local clear         # 清空所有 localStorage
```

### 网络拦截

```bash
agent-browser network route <url>              # 拦截匹配的请求
agent-browser network route <url> --abort      # 阻止匹配的请求
agent-browser network route <url> --body '{}'  # 模拟响应内容
agent-browser network unroute [url]            # 移除拦截规则
agent-browser network requests                 # 查看已跟踪的请求
agent-browser network requests --filter api    # 按关键词过滤请求
```

### 标签页与窗口

```bash
agent-browser tab                 # 列出所有标签页
agent-browser tab new [url]       # 新建标签页（可选指定 URL）
agent-browser tab 2               # 切换到第 2 个标签页
agent-browser tab close           # 关闭当前标签页
agent-browser window new          # 新建浏览器窗口
```

### iframe 切换

```bash
agent-browser frame "#iframe"     # 切换到指定 iframe
agent-browser frame main          # 返回主框架
```

### 对话框处理

```bash
agent-browser dialog accept [text]  # 接受对话框（可选输入文本）
agent-browser dialog dismiss        # 关闭/取消对话框
```

### 执行 JavaScript

```bash
agent-browser eval "document.title"   # 在页面上下文中执行 JS 并返回结果
```

### 会话状态管理

```bash
agent-browser state save auth.json    # 保存会话状态（cookies、localStorage 等）
agent-browser state load auth.json    # 加载之前保存的状态
```

---

## 实战示例

### 示例一：表单提交

```bash
agent-browser open https://example.com/form
agent-browser snapshot -i
# 输出示例：textbox "Email" [ref=e1], textbox "Password" [ref=e2], button "Submit" [ref=e3]

agent-browser fill @e1 "user@example.com"
agent-browser fill @e2 "password123"
agent-browser click @e3
agent-browser wait --load networkidle
agent-browser snapshot -i  # 检查提交结果
```

### 示例二：登录并保存状态（下次免登录）

```bash
# 首次登录
agent-browser open https://app.example.com/login
agent-browser snapshot -i
agent-browser fill @e1 "用户名"
agent-browser fill @e2 "密码"
agent-browser click @e3
agent-browser wait --url "/dashboard"
agent-browser state save auth.json

# 后续会话：直接加载状态，跳过登录
agent-browser state load auth.json
agent-browser open https://app.example.com/dashboard
```

### 示例三：抓取 GitHub Trending 数据

```bash
agent-browser open https://github.com/trending
agent-browser snapshot -c -s "article"
agent-browser eval "JSON.stringify(
  Array.from(document.querySelectorAll('article')).map(a => ({
    name: a.querySelector('h2 a')?.textContent?.trim(),
    stars: a.querySelector('.float-sm-right')?.textContent?.trim()
  }))
)"
agent-browser close
```

---

## 并行会话（多浏览器实例）

```bash
agent-browser --session test1 open site-a.com
agent-browser --session test2 open site-b.com
agent-browser session list
```

## JSON 输出（便于脚本解析）

```bash
agent-browser snapshot -i --json
agent-browser get text @e1 --json
```

---

## 调试

```bash
agent-browser open example.com --headed      # 显示浏览器窗口（可视化调试）
agent-browser console                        # 查看控制台消息
agent-browser console --clear                # 清除控制台
agent-browser errors                         # 查看页面错误
agent-browser errors --clear                 # 清除错误
agent-browser highlight @e1                  # 高亮指定元素
agent-browser trace start                    # 开始录制 trace
agent-browser trace stop trace.zip           # 停止并保存 trace 文件
agent-browser record start ./debug.webm      # 从当前页面开始录屏
agent-browser record stop                    # 保存录屏
agent-browser --cdp 9222 snapshot            # 通过 CDP 连接
```

## 常见问题排查

- 如果在 Linux ARM64 上找不到命令，请使用 bin 目录中的完整路径。
- 如果元素找不到，用 `snapshot` 重新获取正确的引用。
- 如果页面未加载完成，在 `open` 之后添加 `wait` 命令。
- 使用 `--headed` 显示浏览器窗口以便调试。

## 可用选项

| 选项 | 说明 |
|------|------|
| `--session <名称>` | 使用独立的隔离会话 |
| `--json` | JSON 格式输出 |
| `--full` | 完整页面截图 |
| `--headed` | 显示浏览器窗口 |
| `--timeout <毫秒>` | 设置命令超时时间 |
| `--cdp <端口>` | 通过 Chrome DevTools Protocol 连接 |
| `--executable-path <路径>` | 指定 Chrome 可执行文件路径 |

## 重要注意事项

- 引用（refs）在同一页面加载期间稳定，页面跳转后会改变。
- 导航后务必重新 snapshot 以获取新的引用。
- 对输入框建议使用 `fill` 而非 `type`，以确保先清空已有文本。

## 问题反馈

- 技能问题：在 https://github.com/TheSethRose/Agent-Browser-CLI 提 Issue
- CLI 工具问题：在 https://github.com/vercel-labs/agent-browser 提 Issue
