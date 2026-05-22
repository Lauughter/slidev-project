---
theme: seriph
background: https://images.unsplash.com/photo-1555066931-4365d14bab8c?w=1920&q=80
title: 计算机编程语言发展 · SCQA叙事框架分析
info: |
  ## 编程语言发展分析
  基于SCQA叙事框架的编程语言演化全景分析
class: text-center
transition: slide-left
---

# 计算机编程语言发展

## SCQA 叙事框架分析

<div class="pt-12">
  <span class="text-sm opacity-50">2026年5月</span>
</div>

---
layout: center
transition: fade-out
---

# 什么是 SCQA？

<div class="grid grid-cols-4 gap-6 mt-8">

<div v-click="1">
<div class="text-3xl font-bold text-[#4EC5D4]">S</div>
<div class="text-sm font-bold">Situation</div>
<div class="text-xs opacity-60">情境</div>
<div class="text-xs mt-2">编程语言从何而来？</div>
</div>

<div v-click="2">
<div class="text-3xl font-bold text-[#4EC5D4]">C</div>
<div class="text-sm font-bold">Complication</div>
<div class="text-xs opacity-60">挑战</div>
<div class="text-xs mt-2">繁荣之下隐藏着什么矛盾？</div>
</div>

<div v-click="3">
<div class="text-3xl font-bold text-[#4EC5D4]">Q</div>
<div class="text-sm font-bold">Question</div>
<div class="text-xs opacity-60">问题</div>
<div class="text-xs mt-2">我们必须回答什么？</div>
</div>

<div v-click="4">
<div class="text-3xl font-bold text-[#4EC5D4]">A</div>
<div class="text-sm font-bold">Answer</div>
<div class="text-xs opacity-60">答案</div>
<div class="text-xs mt-2">语言的未来如何演进？</div>
</div>

</div>

---
layout: section
---

# 情境

## Situation · 编程语言的演化图景

---
layout: two-cols
layoutClass: gap-8
---

# 六代语言演化谱系

<v-click>

### 第一代 (1940s-1950s)
**机器与汇编**

- 二进制指令，手工管理内存
- 1949 汇编助记符替代纯数字
- 代码与硬件深度绑定

</v-click>

<v-click>

### 第二代 (1950s-1960s)
**高级语言黎明**

- Fortran（1957）解放科学计算
- COBOL（1959）商业数据处理
- Lisp（1958）函数式编程基石

</v-click>

<v-click>

### 第三代 (1970s-1980s)
**结构化编程革命**

- C（1972）高效 + 可移植
- Pascal（1970）教学语言典范
- Smalltalk（1972）OOP 概念诞生

</v-click>

::right::

<v-click>

### 第四代 (1980s-1990s)
**OOP 与平台化**

- C++（1985）带类的 C
- Python（1991）可读性至上
- Java（1995）一次编写到处运行
- JavaScript（1995）10 天创造，统治 Web

</v-click>

<v-click>

### 第五代 (2000s-2010s)
**多范式百花齐放**

- C#、Scala、Go、Rust、Swift
- Kotlin、TypeScript 崛起
- 不再有单一范式统治

</v-click>

<v-click>

### 第六代 (2020s-至今)
**AI 重新定义编程**

- 自然语言即编程语言
- LLM 生成代码占 60%+ 为 Python/JS
- 语法重心转向"AI 理解准确"

</v-click>

---
layout: fact
---

# 60 万+

<div class="text-sm opacity-60">PyPI 包数量（2025）</div>

<div v-click class="mt-8 text-lg">
一个简单的 React 项目可能依赖 1000+ 个包
</div>

---
layout: two-cols
---

# 2026 年编程语言格局

| 层次 | 主流语言 | 核心竞争力 |
|------|----------|------------|
| 系统层 | Rust, C, Zig | 零成本抽象、内存安全 |
| 中间层 | Go, Java, C# | 并发、生态、工程化 |
| 应用层 | Python, TS, Kotlin | 开发效率、社区规模 |
| 数据层 | SQL, R, Julia | 声明式、科学计算 |
| 新兴层 | Mojo, Gleam, Roc | 融合 AI、探索新范式 |

::right::

# 关键指标

<v-click>

- **TypeScript**：Web 领域采用率超 80%
- **Rust**：连续 8 年最受喜爱语言，已入 Linux 内核
- **Python**：TIOBE 长期第一，AI 生态绝对主导
- **Copilot**：2025 年收入突破 20 亿美元
- **AI 编程**：工具渗透率超 70%

</v-click>

<v-click>

<div class="mt-6 border-l-4 border-[#4EC5D4] pl-4 text-sm opacity-80">
  "最好的编程语言不是设计出来的<br/>
   而是被需要出来的。"
</div>

</v-click>

---
layout: center
---

# 设计哲学光谱

<div class="text-xs opacity-50 mb-4">每一种成功的语言，都在这张光谱上找到了自己的"甜蜜点"</div>

<div class="text-sm">

<div class="flex justify-between mb-2">
  <span>简洁</span>
  <span>表达力</span>
</div>
<div class="text-xs opacity-60 mb-6">Go ──────────────────────── Scala</div>

<div v-click class="flex justify-between mb-2">
  <span>安全</span>
  <span>灵活</span>
</div>
<div v-click class="text-xs opacity-60 mb-6">Rust ──────────────────────── JavaScript</div>

<div v-click class="flex justify-between mb-2">
  <span>抽象</span>
  <span>控制</span>
</div>
<div v-click class="text-xs opacity-60 mb-6">Python ──────────────────────── C/C++</div>

<div v-click class="flex justify-between mb-2">
  <span>编译时</span>
  <span>运行时</span>
</div>
<div v-click class="text-xs opacity-60">Rust/Haskell ──────────────────────── Python/Ruby</div>

</div>

---
layout: section
---

# 挑战

## Complication · 语言生态的深层矛盾

---
layout: two-cols
layoutClass: gap-6
---

# 复杂性的爆炸式增长

<v-click>

### 语言本身的膨胀
- C++ 标准：700 页（1998）→ 近 2000 页（C++23）
- JavaScript 历史遗留问题无法修复
- Python 包管理碎片化（pip/poetry/pdm/uv）
- Java 泛型擦除、类加载机制的技术债务

### 工具的负担
- 前端构建配置轻松超过 1000 行
- 微服务让 CRUD 变成数十个服务的拓扑
- 依赖地狱换了形式但从未消失

</v-click>

::right::

<v-click>

### 跨语言互操作成本

<div class="text-xs mt-4">

```mermaid {scale: 0.55}
graph TD
    A[TypeScript 前端] --> B[Go BFF 层]
    B --> C[Python ML 服务]
    C --> D[SQL 数据层]
    B --> E[YAML 配置]
    subgraph 每一层边界
      F[序列化开销]
      G[调试困难]
      H[上下文切换]
    end
```

</div>

<div class="text-xs opacity-60 mt-2">
gRPC、Protobuf、GraphQL 试图弥合裂缝<br/>
但它们本身又引入了新的复杂性
</div>

</v-click>

---
layout: statement
---

# 全球 2200 亿行 COBOL 代码仍在运行，每年处理超 3 万亿美元交易

---
layout: two-cols
layoutClass: gap-6
---

# 遗留系统的巨大惯性

<v-click>

### COBOL 困境的当代版本

- **Java 8**：占 Java 生态 30%+，最新版已是 Java 26
- **Python 2**：停止支持 4 年后仍大量存在
- **jQuery**：全球网站使用率超 70%
- **Perl**：无数 cron 任务中默默运行

### 重写的经济不可行性

20 年老系统、数千个边界情况——
用新语言重写的成本和风险让人却步

</v-click>

::right::

<v-click>

### AI 的马太效应

<div class="text-xs">

```
AI 更擅长 Python/TypeScript
    → 开发者更倾向选择它们
        → 更多新项目使用
            → 训练数据占比进一步提高
                → AI 更擅长 Python/TypeScript
```

</div>

<div class="text-xs mt-4 opacity-70">
后果：Rust 学习曲线本就陡峭，AI 在 Rust 上<br/>
表现明显逊于 Python，进一步阻碍普及
</div>

</v-click>

---
layout: two-cols
layoutClass: gap-6
---

# AI 对编程语言的冲击

<v-click>

### 代码同质化风险

全球开发者依赖相同大模型时：
- 相似的架构选择
- 相同的安全漏洞模式
- 缺乏多元化设计思路

### 技能重新定义

当 AI 生成 80% 样板代码时：

| 角色 | 价值重心迁移 |
|------|-------------|
| 初级开发者 | 语法记忆 → 审查修正 AI 输出 |
| 高级开发者 | 写复杂算法 → 做正确架构决策 |
| 教育 | 语法训练 → 思维培养 |

</v-click>

::right::

<v-click>

# 供应链安全

### 软件供应链的脆弱性

- **npm**：React 项目 1000+ 传递依赖
- **left-pad 事件（2016）**：暴露致命脆弱性
- **PyPI**：恶意投毒包 3 年增长 400%
- **Maven**：菱形依赖冲突从未解决

### C/C++ 的持续隐患

- Android/Chrome 70% 高危漏洞源于内存安全
- 关键基础设施中的 C 代码极少被审计

</v-click>

---
layout: section
---

# 核心问题

## Question · 我们必须回答什么

---
layout: statement
---

# 在 AI 能够生成代码的时代，编程语言的演进方向是什么？

---
layout: two-cols
layoutClass: gap-4
---

# 六个子问题

<div v-click="1" class="mb-3 text-sm">
  <span class="font-bold text-[#4EC5D4]">1. 设计问题</span><br/>
  <span class="text-xs opacity-60">为"人类书写"还是"AI 生成"而设计？</span>
</div>

<div v-click="2" class="mb-3 text-sm">
  <span class="font-bold text-[#4EC5D4]">2. 抽象问题</span><br/>
  <span class="text-xs opacity-60">自然语言是否终将成为终极编程语言？</span>
</div>

<div v-click="3" class="mb-3 text-sm">
  <span class="font-bold text-[#4EC5D4]">3. 互操作问题</span><br/>
  <span class="text-xs opacity-60">如何打破语言藩篱？WebAssembly 会是答案吗？</span>
</div>

::right::

<div v-click="4" class="mb-3 text-sm">
  <span class="font-bold text-[#4EC5D4]">4. 安全与正确性</span><br/>
  <span class="text-xs opacity-60">类型系统、形式化验证能否在不过分牺牲效率前提下成为主流？</span>
</div>

<div v-click="5" class="mb-3 text-sm">
  <span class="font-bold text-[#4EC5D4]">5. 遗产问题</span><br/>
  <span class="text-xs opacity-60">数字文明建立在旧语言上——改造还是等待消亡？</span>
</div>

<div v-click="6" class="mb-3 text-sm">
  <span class="font-bold text-[#4EC5D4]">6. 教育问题</span><br/>
  <span class="text-xs opacity-60">AI 时代的编程教育核心是什么？</span>
</div>

---
layout: section
---

# 答案

## Answer · 编程语言的未来演进

---
layout: two-cols
layoutClass: gap-6
---

# 双重友好的语言设计

<v-click>

### 两种"用户"，同时考虑

| 设计维度 | 对人类友好 | 对 AI 友好 |
|----------|------------|------------|
| 语法 | 简洁，减少噪音 | 上下文独立，减少歧义 |
| 类型系统 | 渐进式，可选标注 | 富类型辅助推理 |
| 错误处理 | 可读的错误信息 | 结构化错误类型 |
| 模块化 | 显式依赖关系 | 可追踪引用链 |

</v-click>

::right::

<v-click>

### 正在验证的新范式

- **Roc**：极简函数式 + 友好错误信息
- **Mojo**：Python 语法 + 系统级能力
- **Gleam**：Erlang VM 上的类型安全函数式
- **KCL**：云原生配置的声明式语言

</v-click>

<v-click>

<div class="mt-6 border-l-4 border-[#4EC5D4] pl-4 text-sm opacity-80">
  核心方向：<br/>
  <span class="font-bold">语言设计从单一"人类书写舒适"<br/>
  转向"人类意图表达 + AI 精确理解"</span>
</div>

</v-click>

---
layout: center
---

# WebAssembly：跨语言的通用运行时

<div v-click>

```mermaid {scale: 0.7}
graph TB
    subgraph "通用 WASM 运行时"
        W[Wasmtime / WasmEdge / jco]
    end
    R[Rust → wasm] --> W
    G[Go → wasm] --> W
    C[C → wasm] --> W
    P[Python → wasm] --> W
    W --> A[统一运行环境]
    A --> B[沙箱安全隔离]
    A --> C2[语言间零成本互操作]
```

</div>

<div v-click class="text-sm mt-4 opacity-80">
  组件模型（Component Model）正在标准化语言间接口<br/>
  使"Rust 写高性能模块 + Python 做业务编排"成为现实
</div>

---
layout: two-cols
layoutClass: gap-6
---

# 安全与正确性

<v-click>

### 类型驱动的开发

TypeScript 证明：开发者愿接受类型约束换取更少意外。Rust 证明：零成本的内存安全不是幻想。

**趋势方向：**

- 代数数据类型 + 模式匹配 → 现代语言标配
- Affine type / Linear type → 从学术走向工程
- Effect system → 副作用显式化
- 依赖类型 → Idris 2、Lean 4 可验证编程

</v-click>

::right::

<v-click>

### 供应链安全加固

- **SBOM**（软件物料清单）从可选变必需
- **Nix / Guix** 可重现构建走向主流
- **Sigstore** 签名验证降低攻击面
- 包管理器内建权限模型

</v-click>

<v-click>

### 遗留系统演进

**"绞杀者模式"智能化：**
- AI 辅助理解旧代码意图
- 自动生成等价新实现
- 行为对比测试自动验证

**旧语言现代化：**
- COBOL 与 Java/云服务互操作
- Fortran 通过 LLVM 获现代化优化
- Java 通过 Project Loom/Valhalla 持续进化

</v-click>

---
layout: two-cols
layoutClass: gap-6
---

# 编程教育的范式转变

<v-click>

### 重心的迁移

| 过去（2010s） | 未来（2026→） |
|---------------|---------------|
| 记住 API 和语法 | 理解设计模式与架构原则 |
| 独立完成小练习 | 在大型代码库中做增量修改 |
| 写出能跑的代码 | 写出清晰意图，AI 生成实现 |
| 单语言深入学习 | 多语言比较与选择 |
| 一个人写所有代码 | 与 AI 结对编程、审查 AI 输出 |

</v-click>

::right::

<v-click>

### 核心不变的素养

无论工具如何变化，这些能力永不过时：

1. 将模糊需求转化为精确规格
2. 理解性能、安全、可维护性之间的权衡
3. 在抽象层次之间自如切换
4. 阅读、理解、审查他人/他物的代码
5. 系统性思维和调试能力

</v-click>

<v-click>

<div class="mt-6 border-l-4 border-[#4EC5D4] pl-4 text-sm opacity-80">
  "编程语言是程序员表达思想的工具。<br/>
   做什么比怎么做更重要。"
  <div class="text-xs mt-1">——《编程珠玑》，Jon Bentley</div>
</div>

</v-click>

---
layout: quote
---

# "最好的编程语言不是设计出来的，而是被需要出来的。"

C 被需要 — Unix 需高效可移植 · Python 被需要 — 科学计算需更可读的脚本 · Rust 被需要 — Mozilla 无法容忍 C++ 内存漏洞 · TypeScript 被需要 — 大规模 JS 项目需要类型安全

---
layout: center
class: text-center
transition: fade-out
---

# 结语：代码恒久远，语言永流传

<div class="mt-6 text-sm opacity-70 max-w-lg mx-auto">

S: 70 年间从机器码走向自然语言辅助编程 ✓

C: 复杂性爆炸 · 遗留惯性 · AI 马太效应 · 供应链脆弱 ✓

Q: AI 时代语言的演进方向？如何平衡性能、效率、安全？ ✓

A: 双重友好设计 × WASM 互操作 × 类型驱动安全 × 教育转型 ✓

</div>

<div v-click class="mt-8 text-lg font-bold text-[#4EC5D4]">
  未来十年，我们将见证<br/>
  自面向对象革命以来最深刻的语言变革
</div>

---
layout: center
class: text-center
---

# 谢谢

<div class="mt-8 text-sm opacity-50">
  基于 SCQA 叙事框架 · 2026年5月
</div>
