---
theme: seriph
background: https://images.unsplash.com/photo-1517292987719-0369a794ec0f?w=1920&q=80
title: 小红书 MCP 工具 · 从零到运行的完整流程
author: 李华胜
info: |
  ## Redbook MCP Complete Guide
  基于 Playwright + FastMCP 的小红书自动搜索评论工具部署与运行全流程
class: text-center
transition: slide-left
---

# 小红书 MCP 工具

## 从零到运行的完整流程

<div class="pt-12">
  <span class="text-sm opacity-50">基于 Playwright + FastMCP · 2026 年 5 月</span>
  <br/>
  <span class="text-sm opacity-50">李华胜</span>
</div>

---
layout: center
---

# 目录

<div class="mt-4 text-sm">
<Toc maxDepth="1" />
</div>

---
layout: default
---

# 工具概述

<div class="grid grid-cols-2 gap-6 mt-6">

<div>

### 解决什么问题

小红书运营中大量重复性操作——搜索笔记、翻看评论、撰写回复——全部可以通过 **MCP + Playwright** 自动化完成。你只需要用自然语言告诉 Claude，剩下的交给工具。

### 核心能力

- **搜索笔记**：多关键词搜索，返回标题和可访问链接
- **获取内容**：笔记正文（5 种降级策略）+ 评论（多选择器适配）
- **智能评论**：AI 分析笔记领域，生成 4 种风格的评论
- **一键发布**：自动填充并提交评论

</div>

<div v-click class="text-sm">

### 7 个 MCP 工具

| 工具 | 功能 |
|------|------|
| `login` | 扫码登录，Cookie 持久化 |
| `search_notes` | 多关键词搜索笔记 |
| `get_note_content` | 获取笔记正文/作者/时间 |
| `get_note_comments` | 获取笔记评论列表 |
| `analyze_note` | 分析领域、提取关键词 |
| `post_smart_comment` | AI 生成评论（4 种类型） |
| `post_comment` | 发布指定评论内容 |

</div>

</div>

---
layout: center
---

# 整体架构

<div v-click class="text-sm">

```mermaid {scale: 0.75}
flowchart LR
    U[用户<br/>自然语言指令] --> C[Claude Desktop<br/>MCP Client]
    C <--> M[MCP Server<br/>xiaohongshu_mcp.py]
    M <--> P[Playwright<br/>Chromium 浏览器]
    P <--> X[小红书平台]
    C --> G[AI 评论生成]
    G --> M
```

</div>

<div v-click class="text-sm mt-6 opacity-70">
输入 "帮我搜索关于护肤的笔记" → 自动打开浏览器 → 搜索 → 返回结构化结果
</div>

---
layout: default
level: 1
---

# 一、环境准备

<div class="grid grid-cols-2 gap-6">

<div v-click="1">

### 系统要求

| 项目 | 要求 |
|------|------|
| Python | 3.8+（推荐 3.11+） |
| 内存 | 8 GB+ |
| 网络 | 稳定宽带，可访问小红书 |

### 创建虚拟环境

```bash
cd Redbook-Search-Comment-MCP2.0-main
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

</div>

<div v-click="2">

### 项目文件结构

```
project/
├── xiaohongshu_mcp.py   ← 核心
├── requirements.txt      ← 依赖
├── Dockerfile            ← 容器化
├── test_mcp.py           ← 测试
├── browser_data/         ← 运行时生成
└── data/                 ← 运行时生成
```

<div class="mt-4 p-3 border border-yellow-400/40 rounded bg-yellow-400/5 text-xs">
  <span class="font-bold">⚠️ 注意</span><br/>
  <code>browser_data/</code> 用于持久化 Cookie（下次免登录）<br/>
  <code>data/</code> 用于缓存搜索结果
</div>

</div>

</div>

---
layout: default
level: 1
---

# 二、依赖安装

<div class="grid grid-cols-2 gap-6">

<div v-click="1">

### 第 1 步：修复已知问题

编辑 `requirements.txt`，**删除这一行**：

```diff
- asyncio==3.4.3    ← 废弃的三方包，会遮蔽标准库
```

<div class="mt-4 text-xs opacity-60">
保留 playwright、pandas、mcp、python-dotenv 等其余依赖
</div>

</div>

<div v-click="2">

### 第 2 步：三步安装

```bash
# 1. 安装 Python 依赖
pip install -r requirements.txt

# 2. 安装 FastMCP（不在 requirements.txt 中）
pip install fastmcp

# 3. 安装 Chromium 浏览器
playwright install chromium
```

</div>

</div>

<div v-click="3" class="mt-4">

### 第 3 步：验证安装

```bash
python -c "from fastmcp import FastMCP; print('OK')"
python -c "from playwright.async_api import async_playwright; print('OK')"
python -c "import pandas; print('OK')"
```

<div class="mt-2 text-xs opacity-60">三条命令全部输出 "OK" 即安装成功</div>

</div>

---
layout: default
level: 1
---

# 三、MCP Client 配置

<div class="grid grid-cols-2 gap-6">

<div v-click="1">

### 获取绝对路径

```bash
# Windows
where python
# → D:\project\venv\Scripts\python.exe

# macOS / Linux
which python3
# → /Users/xxx/project/venv/bin/python3
```

项目文件路径示例：
```
Windows:
D:\develop\Code\Redbook-...\xiaohongshu_mcp.py

macOS:
/Users/xxx/Redbook-.../xiaohongshu_mcp.py
```

</div>

<div v-click="2">

### 编辑 Claude Desktop 配置

打开 Claude Desktop → 设置 → `claude_desktop_config.json`：

```json {all|2-3}
{
  "mcpServers": {
    "xiaohongshu MCP": {
      "command": "/path/to/venv/bin/python3",
      "args": [
        "/path/to/xiaohongshu_mcp.py",
        "--stdio"
      ]
    }
  }
}
```

<div class="mt-3 p-2 border border-red-400/40 rounded bg-red-400/5 text-xs">
  <span class="font-bold">⚠️ 关键</span>：<code>command</code> 和 <code>args</code> 都必须使用<span class="font-bold">完整绝对路径</span>；Windows 路径反斜杠写为 <code>\\</code>
</div>

</div>

</div>

---
layout: default
level: 1
---

# 四、首次登录 — 登录流程

```mermaid {scale: 0.55}
sequenceDiagram
    participant U as 用户
    participant C as Claude Desktop
    participant M as MCP Server
    participant X as 小红书

    U->>C: "帮我登录小红书"
    C->>M: 调用 login()
    M->>M: 启动 Chromium，打开 xiaohongshu.com
    M->>C: "请在浏览器中扫码"
    U->>M: 手机扫码登录
    X-->>M: 登录成功，保存 Cookie
    M->>C: "登录成功"
```

---
layout: default
level: 1
---

# 四、首次登录 — 关键细节

<div class="grid grid-cols-2 gap-6 text-sm">

<div>

### 关键细节

- **超时时间**：180 秒内完成扫码
- **状态持久化**：Cookie 保存在 `browser_data/` 目录
- **二次免登**：再次调用 login 只需确认登录状态

</div>

<div>

### 常见登录问题

| 现象 | 原因 | 处理方式 |
|------|------|----------|
| 扫码后一直等待 | 登录弹窗文本变化 | 手动关闭弹窗后继续 |
| 浏览器白屏 | 网络不通或代理问题 | 检查 VPN / 代理设置 |
| 启动崩溃 | 锁文件残留 | 删除 `browser_data/SingletonLock` |
| 提示"请先登录" | Cookie 过期 | 重新调用 `login()` 扫码 |

</div>

</div>

---
layout: default
level: 1
---

# 五、核心操作流程

### 完整链路

```mermaid {scale: 0.7}
flowchart LR
    A[search_notes] --> B[get_note_content]
    B --> C[analyze_note]
    C --> D[post_smart_comment]
    D --> E[post_comment]
```

<div class="grid grid-cols-2 gap-6 mt-4 text-sm">

<div v-click="1">

### 典型对话

**用户**：帮我搜索关于"护肤"的小红书笔记

**Claude** → `search_notes("护肤", 5)` → 返回 5 条笔记（含标题和链接）

**用户**：分析这篇笔记并写一条专业评论：[URL]

**Claude** → `analyze_note(URL)` → 获取领域/关键词 → `post_smart_comment(URL, "专业")` → AI 生成评论 → `post_comment(URL, 评论内容)` → 发布完成

</div>

<div v-click="2">

### 各工具输入输出

| 工具 | 输入 | 输出 |
|------|------|------|
| `search_notes` | 关键词 + 数量 | 标题、链接列表 |
| `get_note_content` | URL | 标题、作者、正文 |
| `get_note_comments` | URL | 评论 + 用户名 + 时间 |
| `analyze_note` | URL | 领域分类、关键词 |
| `post_smart_comment` | URL + 类型 | 分析结果 + 评论文本 |
| `post_comment` | URL + 文案 | 发布成功/失败反馈 |

</div>

</div>

---
layout: default
---

# 四种评论类型详解

<div class="grid grid-cols-4 gap-4 mt-6">

<div v-click="1" class="p-4 border border-[#FF6B6B]/30 rounded">
  <div class="font-bold text-[#FF6B6B]">引流型</div>
  <div class="text-xs mt-2 opacity-70">
    引导互动或私域转化<br/><br/>
    <em>"最近我也在研究这个方向，有进展可以交流交流～"</em>
  </div>
  <div class="text-xs mt-3 bg-[#FF6B6B]/10 px-2 py-1 rounded inline-block">适用：涨粉、私域引流</div>
</div>

<div v-click="2" class="p-4 border border-[#FF6B6B]/30 rounded">
  <div class="font-bold text-[#FF6B6B]">点赞型</div>
  <div class="text-xs mt-2 opacity-70">
    简单互动获取好感<br/><br/>
    <em>"太赞了！这期分享真的很实用，收藏了～"</em>
  </div>
  <div class="text-xs mt-3 bg-[#FF6B6B]/10 px-2 py-1 rounded inline-block">适用：增加互动率</div>
</div>

<div v-click="3" class="p-4 border border-[#FF6B6B]/30 rounded">
  <div class="font-bold text-[#FF6B6B]">咨询型</div>
  <div class="text-xs mt-2 opacity-70">
    以提问引发博主回复<br/><br/>
    <em>"请问这个适合敏感肌用吗？想入手但怕踩雷"</em>
  </div>
  <div class="text-xs mt-3 bg-[#FF6B6B]/10 px-2 py-1 rounded inline-block">适用：引发博主互动</div>
</div>

<div v-click="4" class="p-4 border border-[#FF6B6B]/30 rounded">
  <div class="font-bold text-[#FF6B6B]">专业型</div>
  <div class="text-xs mt-2 opacity-70">
    建立专家形象<br/><br/>
    <em>"作为从业者补充：烟酰胺浓度控制在 5% 以内更温和"</em>
  </div>
  <div class="text-xs mt-3 bg-[#FF6B6B]/10 px-2 py-1 rounded inline-block">适用：建立信任背书</div>
</div>

</div>

---
layout: default
level: 1
---

# 六、常见故障排查速查表

<div class="grid grid-cols-2 gap-6 text-sm">

<div v-click="1">

### 启动与连接

| 错误 | 原因 | 解决 |
|------|------|------|
| `ModuleNotFoundError: fastmcp` | 未安装 | `pip install fastmcp` |
| `ModuleNotFoundError: pandas` | 依赖不全 | `pip install -r requirements.txt` |
| MCP 工具列表为空 | 配置路径错误 | 检查 JSON 中绝对路径 |
| `Connection refused` | Server 未启动 | 重启 Claude Desktop |
| `UnicodeDecodeError: gbk` | Windows 编码 | 文件需 UTF-8 打开 |

</div>

<div v-click="2">

### 运行时错误

| 错误 | 原因 | 解决 |
|------|------|------|
| `Target page closed` | 浏览器崩溃 | 删除 `browser_data/SingletonLock` |
| "请先登录" | Cookie 过期 | 调用 `login()` 重新扫码 |
| 无法获取笔记内容 | 反爬 / URL 无效 | 使用带 token 的完整 URL |
| 评论发布失败 | 输入框未找到 | 重启 Server 重试 |
| 滚动无效、评论不全 | 页面加载慢 | 提升 `sleep` 等待时间 |

</div>

</div>

---
layout: default
level: 1
---

# 七、代码风险与改进方向

<div class="grid grid-cols-2 gap-6 text-sm">

<div v-click="1">

### 当前风险点

| 风险 | 影响 |
|------|------|
| 3 个全局变量 | 不支持并发 MCP 请求 |
| 硬编码 CSS 选择器 | 平台改版即失效 |
| 1497 行单文件 | 维护成本高 |
| `sleep(10)` 硬等待 | 慢网速不够、快网速浪费 |
| 无重试机制 | 偶发性失败需手动重启 |
| `print()` 无日志 | 调试靠猜测 |

</div>

<div v-click="2">

### 改进建议

| 方向 | 具体做法 |
|------|----------|
| 拆分模块 | 按功能拆为 `browser`、`login`、`content`、`comment` 等 5-6 个文件 |
| 配置化 | 选择器、超时、URL 移入 `config.yaml` |
| 会话管理 | 用类封装 Browser / Page / Login，消除全局变量 |
| 重试机制 | 关键操作加指数退避重试 |
| 日志系统 | `logging` 模块替代 `print`，按日轮转 |
| 单元测试 | 对 URL 处理、领域分析等纯函数加 `pytest` 测试 |
| 配置验证 | 启动时检查所有依赖和路径，提前报错 |

</div>

</div>

---
layout: default
---

# 完整运行检查清单

<div class="grid grid-cols-2 gap-4 mt-4">

<div v-click="1">

### 首次部署 ✓

- [ ] Python 3.8+ 已安装并加入 PATH
- [ ] 虚拟环境 `venv/` 已创建并激活
- [ ] `requirements.txt` 已删除 `asyncio==3.4.3`
- [ ] `pip install -r requirements.txt` 成功
- [ ] `pip install fastmcp` 成功
- [ ] `playwright install chromium` 成功
- [ ] `browser_data/` 和 `data/` 目录已生成
- [ ] MCP Client 配置已写入绝对路径
- [ ] 重启 Claude Desktop 后工具列表可见

</div>

<div v-click="2">

### 每次使用 ✓

- [ ] 虚拟环境已激活
- [ ] MCP Client 显示已连接
- [ ] `login()` → 已登录或完成扫码
- [ ] 搜索关键词 → 返回有效笔记列表
- [ ] 选择目标笔记 → 成功获取内容和评论
- [ ] 选择评论类型 → AI 生成评论文本
- [ ] `post_comment()` → 收到发布成功反馈

</div>

</div>

---
layout: default
level: 1
---

# 八、Docker 部署（可选）

<div class="grid grid-cols-2 gap-6">

<div v-click="1">

### 一键构建与运行

```bash
# 构建镜像
docker build -t redbook-mcp .

# 运行容器
docker run -it \
  -v $(pwd)/browser_data:/app/browser_data \
  -v $(pwd)/data:/app/data \
  redbook-mcp
```

### 适用场景

- 环境配置遇到不可解决的冲突
- 多台机器需要一致的运行环境
- CI/CD 自动化测试

</div>

<div v-click="2">

### Docker 的局限性

<div class="p-4 border border-yellow-400/40 rounded bg-yellow-400/5 text-xs mt-2">

- 需要配置 X11 转发或 VNC 才能看到浏览器窗口
- 扫码登录需要图形界面，纯命令行环境无法完成首次登录
- 建议首次登录在桌面环境完成后再迁移到容器
- Windows 上的 Docker 图形支持尤其复杂

</div>

<div class="mt-4 text-xs opacity-70">
  推荐：本地桌面环境用 Python 直接运行 → 登录后 Cookie 持久化 → 后续操作可在任意环境
</div>

</div>

</div>

---
layout: center
class: text-center
---

# 快速开始

<div class="mt-6">

```bash
# 1. 修复依赖配置
#    编辑 requirements.txt，删除 "asyncio==3.4.3"

# 2. 安装
pip install -r requirements.txt
pip install fastmcp
playwright install chromium

# 3. 配置 Claude Desktop MCP → 重启 Claude Desktop

# 4. 开始使用
#    "帮我登录小红书"
#    "搜索关于护肤的笔记"
#    "为这篇笔记写一条专业评论"
```

</div>

<div class="mt-6 text-lg font-bold text-[#FF6B6B]">
  环境配置是门槛，持久化登录是基础，MCP + AI 的协作是灵魂。
</div>

<div class="mt-6 text-sm opacity-50">
  李华胜 · 基于小红书 MCP Server 2.0 · 2026 年 5 月
</div>
