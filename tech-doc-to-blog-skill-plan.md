# Tech-Doc-to-Blog Skill 开发计划

开发一个将开源软件技术文档（如 Claude Code Docs、GitHub Docs 等）转换为友好可读的技术博客的 Skill。

## 当前状态

- 项目目录：`/Users/liang/ai-work/ai_post_skills`（空目录）
- 已有 Playwright MCP 可用于复杂网页抓取
- 需安装 mcp-server-fetch 作为主力抓取工具
- 已有个人 Skills 目录：`~/.claude/skills/`

## 目标场景

**单篇模式**：输入单个文档 URL
- 例如：`https://code.claude.com/docs/zh-CN/skills`

**批量模式**：输入多个 URL 或文档站点入口
- 支持 URL 列表（每行一个）
- 支持文档站点根目录，自动爬取子页面
- 支持 sitemap.xml 解析
- 例如：`https://code.claude.com/docs` → 自动获取所有子页面

**输出**：友好可读的技术博客文章
- 保留技术准确性
- 增加可读性和趣味性
- 适合分享和学习
- 批量模式：按目录结构输出多个文件

## 设计方案

### Skill 结构

```
~/.claude/skills/tech-doc-to-blog/
├── SKILL.md              # 主文件：核心指令和流程
├── config/
│   ├── llm-api.md        # 文本 LLM API 配置
│   └── image-api.md      # 图片生成 API 配置
├── prompts/
│   ├── title-gen.md      # 标题生成 prompt
│   ├── intro-rewrite.md  # 引言改写 prompt
│   ├── style-polish.md   # 风格优化 prompt
│   └── image-analyze.md  # 图片分析和重新生成 prompt
├── templates/
│   └── blog-template.md  # 技术博客模板
└── examples/
    └── claude-skills.md  # 示例输出
```

### 核心功能

#### 1. URL 解析与批量获取
- 单个 URL 直接处理
- URL 列表解析（文本文件或多行输入）
- 文档站点爬取：从入口页自动发现子页面
- sitemap.xml 解析支持
- 去重和过滤（排除非文档页）

#### 2. 文档抓取：双工具策略

**主力工具 - mcp-server-fetch**：
- 轻量级，直接输出 Markdown
- 支持 `start_index` 分块读取大页面
- 适合大多数静态文档页面
- 安装：`uvx mcp-server-fetch`

**备用工具 - Playwright MCP**：
- `browser_navigate` + `browser_snapshot` + `browser_evaluate`
- 用于 JS 渲染页面、需要交互的页面
- 当 fetch 失败或内容不完整时自动回退

**工具选择逻辑**：
- 默认使用 fetch（快速、轻量）
- 如果返回内容过少或报错，切换到 Playwright
- 用户可手动指定使用 Playwright

#### 3. 内容分析：识别技术文档结构
- 文档标题和副标题
- 核心概念和定义
- 代码示例和配置
- 步骤和流程
- 注意事项和提示

#### 4. LLM 风格优化：调用外部 LLM API
- 支持多种提供商（OpenAI / Claude / DeepSeek 等）
- 优化任务：标题生成、引言改写、风格润色
- 批量模式：异步并行调用提高效率

#### 5. 博客化转换
- 添加吸引人的引言
- 用通俗语言解释技术概念
- 代码块添加详细注释
- 总结和下一步建议

#### 6. 图片处理策略（AI 理解 + 重新生成）

**图片提取与分析**：
- 从文档中提取所有 `<img>` 标签
- 识别图片类型：
  - 流程图/架构图 → 重新生成
  - 截图/UI图 → 重新生成或用文字描述替代
  - 装饰性图片/logo → 可跳过

**AI 图片理解**：
- 使用多模态 LLM（如 GPT-4V / Claude Vision）分析原图
- 提取图片中的关键信息：
  - 流程步骤和箭头方向
  - 文字标签和说明
  - 组件关系和布局
- 生成图片描述文本（用于重新生成）

**新图片生成**：
- 调用图片生成 API（可配置）：
  - Gemini 图片生成（可复用现有 gemini-image Skill）
  - DALL-E 3
  - 其他图片生成服务
- **固定风格：扁平简约风**
  - 纯色背景（白色或浅灰）
  - 简洁线条、无阴影
  - 类似 Notion、Linear 的插图风格
  - 配色简单：2-3 种主色
  - 适合：流程图、架构图、概念图

**图片处理流程**：
1. 提取原图 URL
2. AI 分析图片内容和结构
3. 生成图片描述 prompt
4. 调用图片生成 API 创建新图
5. 保存到 `images/` 目录
6. 更新文章中的图片引用

**图片输出**：
- 命名：`{slug}-{index}.png`
- 格式：Markdown `![alt](images/xxx.png)`
- 可选添加图注：`*图：xxx*`

#### 7. 批量输出管理
- 按原文档目录结构生成文件
- 自动命名：`{slug}.md` 或 `{category}/{slug}.md`
- 图片统一存放在 `images/` 子目录
- 生成索引文件 `_index.md`
- 进度显示和错误汇总

### SKILL.md 核心设计

**元数据**：
```yaml
name: tech-doc-to-blog
description: 将开源技术文档转换为友好的技术博客。支持单篇和批量模式。当用户提供技术文档链接并说"转博客"、"批量生成"、"把这个文档站转成博客"时触发。
```

**单篇模式流程**：
1. 接收单个技术文档 URL
2. 使用 fetch/Playwright 抓取文档内容
3. 解析文档结构
4. 按博客模板重组内容（初稿）
5. 调用 LLM API 风格优化
6. 处理图片（AI 理解 + 重新生成）
7. 输出 Markdown 博客文章
8. 询问用户保存位置

**批量模式流程**：
1. 接收输入（URL 列表 / 文档站点入口 / sitemap）
2. 解析并获取所有目标 URL
3. 确认输出目录
4. 循环处理每个 URL：
   - 抓取文档内容
   - 解析并转换为博客
   - LLM 风格优化
   - 处理图片
   - 保存到对应目录
5. 生成索引文件 `_index.md`
6. 输出处理报告（成功/失败统计）

## 技术博客风格规范

**核心原则：通俗易懂、言简意赅、小白友好**

### 结构模板

```markdown
# [吸引眼球的标题]
> 一句话告诉你这篇文章能帮你解决什么问题

## 前言
用一个生活场景或问题引入，让读者产生共鸣（2-3句）

## 什么是 [技术名称]？
用大白话 + 类比解释，避免专业术语堆砌

## 核心功能/特性
分点说明，每个点用一句话说清楚

## 快速上手
保留关键代码，每行都有中文注释

## 实战技巧
简化的最佳实践，避免边缘场景

## 常见问题
用「问 + 答」格式，简短直接

## 总结
3 个要点回顾，用大白话
```

### 写作风格要求

**通俗易懂**：
- 用「你」而不是「用户」
- 每个技术概念都配一个生活类比（"就像...一样"）
- 避免缩写词，或第一次出现时解释清楚
- 假设读者是第一次接触这个技术

**言简意赅**：
- 每句话只说一件事
- 段落不超过 3 句
- 能用 3 个字说清楚的，不用 10 个字
- 删掉所有「正确的废话」

**小白友好**：
- 代码每一行都加中文注释
- 复杂概念先说「是什么」再说「怎么用」
- 提供「拷贝即用」的代码示例
- 适当使用 emoji 🚀 增加友好感

**禁止事项**：
- ✘ 大段的理论讲解
- ✘ 未解释的专业术语
- ✘ 复杂的嵌套结构
- ✘ 「此外」「因此」「由此可见」等书面语

## 用户使用指南

### 前置条件

1. 已安装 Claude Code
2. 已配置 Playwright MCP
3. 已配置 mcp-server-fetch

### 安装 Skill

**方式一：克隆到个人 Skills 目录（推荐）**
```bash
# 克隆到个人 Skills 目录，所有项目可用
cd ~/.claude/skills/
git clone https://github.com/xxx/tech-doc-to-blog.git
```

**方式二：复制到项目目录**
```bash
# 复制到当前项目，仅当前项目可用
cp -r tech-doc-to-blog .claude/skills/
```

### 配置 API

安装后需要配置 API Key：

1. 编辑 `config/llm-api.md`，填入文本 LLM API Key
2. 编辑 `config/image-api.md`，填入图片生成 API Key

### 使用方法

安装完成后，在 Claude Code 中直接对话即可：

**单篇转换**：
```
把这个文档转成博客：https://code.claude.com/docs/zh-CN/skills
```

**批量转换**：
```
把这个文档站转成博客：https://code.claude.com/docs
```

Claude 会自动识别意图并触发该 Skill。

---

## 交互流程设计

### 触发方式

用户可以用以下方式触发 Skill：

**单篇模式**：
```
把这个文档转成博客：https://code.claude.com/docs/zh-CN/skills
```
```
帮我把 https://xxx.com/docs/getting-started 写成技术博客
```
```
这个链接转博客 https://xxx.com/docs
```

**批量模式**：
```
把这个文档站转成博客：https://code.claude.com/docs
```
```
批量生成博客，URL 列表：
https://xxx.com/docs/intro
https://xxx.com/docs/setup
https://xxx.com/docs/api
```

### 交互流程

#### 单篇模式交互

```
用户：把这个文档转成博客：https://code.claude.com/docs/zh-CN/skills

Claude：正在抓取文档内容...
       ✓ 文档抓取完成（共 2500 字）
       ✓ 发现 3 张图片需要处理
       
       正在生成博客文章...
       ✓ 标题：《Claude Skills 入门：让 AI 学会你的工作套路》
       ✓ 图片已重新生成（扁平简约风）
       
       ---
       [生成的博客内容预览...]
       ---
       
       📁 保存到哪里？
       1. 当前目录：./claude-skills.md
       2. 指定路径（请输入）
       3. 仅输出不保存

用户：1

Claude：✓ 已保存到 ./claude-skills.md
       ✓ 图片保存到 ./images/
```

#### 批量模式交互

```
用户：把这个文档站转成博客：https://code.claude.com/docs

Claude：正在分析文档站点结构...
       ✓ 发现 15 个文档页面
       
       📋 将要处理的页面：
       1. /docs/overview
       2. /docs/getting-started
       3. /docs/skills
       ... (共 15 个)
       
       ❓ 确认处理？
       1. 全部处理
       2. 选择部分（输入序号，如：1,3,5-8）
       3. 取消

用户：1

Claude：📁 输出目录？（默认：./blog-output/）

用户：./claude-docs-blog/

Claude：开始批量处理...
       
       [1/15] overview.md ✓
       [2/15] getting-started.md ✓
       [3/15] skills.md ✓ (含 2 张图片)
       ...
       [15/15] troubleshooting.md ✓
       
       ✅ 处理完成！
       - 成功：14 篇
       - 失败：1 篇（network-error.md，原因：页面无法访问）
       - 图片：共生成 8 张
       
       📂 输出目录结构：
       ./claude-docs-blog/
       ├── _index.md（目录索引）
       ├── overview.md
       ├── getting-started.md
       ├── skills.md
       ├── ...
       └── images/
           ├── skills-1.png
           └── ...
```

### 可选参数

用户可以在请求中指定额外参数：

| 参数 | 说明 | 示例 |
|------|------|------|
| `--no-images` | 跳过图片处理 | `转博客 https://xxx --no-images` |
| `--playwright` | 强制使用 Playwright | `转博客 https://xxx --playwright` |
| `--output=路径` | 指定输出路径 | `转博客 https://xxx --output=./docs/` |
| `--lang=语言` | 输出语言 | `转博客 https://xxx --lang=en` |

### 错误处理

```
# 页面无法访问
Claude：❌ 无法访问该页面，可能原因：
       - URL 错误
       - 需要登录
       - 网络问题
       
       💡 建议：
       1. 检查 URL 是否正确
       2. 尝试使用 --playwright 参数

# 内容过少
Claude：⚠️ 页面内容过少（仅 100 字），可能是：
       - JS 渲染页面（正在切换到 Playwright...）
       - 页面结构异常
       
# 图片生成失败
Claude：⚠️ 第 2 张图片生成失败，已用文字描述替代：
       「图：系统架构示意图，展示了 A→B→C 的数据流向」
```

## 实施步骤

1. 安装 mcp-server-fetch（如未安装）
2. 创建 Skill 目录结构
3. 创建 LLM API 配置文件
4. 创建图片生成 API 配置文件
5. 创建 LLM 优化 prompt 文件
6. 编写 SKILL.md 主文件（含 fetch + Playwright 双工具调用指令）
7. 创建技术博客模板文件
8. 创建示例输出（以 Claude Skills 文档为例）
9. 测试验证：抓取真实文档并生成博客
