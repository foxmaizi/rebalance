# ReBalance
### 归衡 · 回归平衡的轻量化超支填补工具
### A lightweight budget recovery tool for impulse spending

---

## 项目介绍 | Introduction
**ReBalance（归衡）** 是一款面向冲动消费、意外超支的轻量化个人财务管理工具。
用户可创建超支项目，通过日常省钱行为逐步填补金额，最终实现财务回归平衡。

ReBalance is a minimal personal finance tool designed for **unexpected overspending and impulse purchases**.
It helps you track and recover your budget by recording small daily savings, until your finances are **back to balance**.

---

## 核心功能 | Core Features
- 创建超支项目，记录总金额与目标周期
- 预设省钱行为库，支持一键打卡
- 实时进度条、剩余金额、预计完成时间
- 自动归档已完成项目
- 极简无广告，专注工具本身
- 支持多项目并行管理
- **支持语音录入，自动识别省钱行为与金额**
- **接入 AI 模型，根据自然语言指令自动生成记录**

- Create overspending projects with amount and target period
- One-tap check-in for daily saving actions
- Real-time progress, remaining amount & estimated finish date
- Auto-archive completed projects
- Clean, ad-free UI design
- Multi-project management
- **Voice input support for quick recording**
- **AI-powered automatic record generation from natural language**

---

## 新增功能说明（语音 + AI）| New Features
### 1. 语音录入功能
- 支持长按语音按钮说话
- 自动识别语音内容中的：行为描述、金额、时间
- 无需手动打字，一键生成省钱记录
- 支持中文普通话识别

### 2. AI 自动生成记录
- 用户输入自然语言指令，例如：
  - “今天没喝奶茶省了18块”
  - “走路回家没打车，省下25元”
  - “今天自己做饭，比外卖省30”
- AI 自动解析：
  - 行为名称
  - 节省金额
  - 记录时间
- 直接生成一条可提交的省钱记录
- 无需手动填写表单，完全自然语言交互

### 3. AI 固定指令规则（系统提示词）
AI 只做一件事：
**从用户语句中提取：行为 + 金额，输出标准格式记录。**
不做额外回答、不闲聊、不扩展内容。

---

## 使用场景 | Use Cases
- 购物、服饰、娱乐等冲动消费超支
- 需要通过日常省钱逐步填补预算缺口
- 希望培养理性消费与自律习惯
- 拒绝复杂记账，只需要简单的填补计划
- 希望通过语音/一句话快速记录，提升使用效率

- Impulse shopping, clothing, entertainment overspending
- Need to fill budget gaps with daily small savings
- Want to build rational consumption habits
- Simple tracking instead of complicated bookkeeping
- Quick voice & AI input for higher efficiency

---

## 技术栈 | Tech Stack
- Frontend: HTML/CSS/JavaScript / Flutter / UniApp
- Storage: Local SQLite / Local Storage
- Platform: Mobile App / Web / Mini Program
- Architecture: Client-side only (Lightweight MVP)
- **Voice Recognition: 百度语音 / 讯飞语音 / 系统自带语音转文字**
- **AI Model: 轻量大模型 API（支持自然语言结构化提取）**

---

## 设计理念 | Philosophy
一时的冲动，可由日常的自律慢慢弥补。
ReBalance 不做全功能理财，只专注帮你回归平衡。

A moment of impulse can be repaired by daily discipline.
ReBalance is not a full-featured finance app — it simply brings your life and budget **back to balance**.

---

## 开发路线 | Roadmap
- [x] 超支项目创建 | Project creation
- [x] 省钱行为打卡 | Saving check-in system
- [x] 进度统计与展示 | Progress visualization
- [x] **语音录入功能** | Voice input
- [x] **AI 自动生成记录** | AI auto record
- [ ] 数据备份与云同步 | Cloud sync & backup
- [ ] 消费提醒功能 | Consumption reminders
- [ ] 数据图表与分析 | Charts & statistics

---

## 开源协议 | License
MIT License
