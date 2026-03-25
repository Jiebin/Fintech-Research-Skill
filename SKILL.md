---
name: fintech-research
description: |
  专为金融科技（Fintech）行业定制的深度研究技能，覆盖支付、消费金融、保险科技、证券科技、Web3 五大垂直赛道。三种研究模式：行业分析（/fintech-research industry）、公司分析（/fintech-research company）、竞争分析（/fintech-research competitive）。输出中文 Markdown 研究报告，自动完成从研究框架→数据搜集→深度分析→报告撰写→结构审核的完整五阶段流程，目标替代人工桌面研究而非加速它。

  凡用户提到以下场景，必须触发此 skill：Fintech 行业研究、金融科技分析、支付行业、消费金融、保险科技、证券科技、Web3/DeFi、蚂蚁集团/PayPal/Stripe/微信支付等 Fintech 公司分析、东南亚数字银行竞争格局、Fintech 监管分析、/fintech-research 命令、"分析一下 XX 行业"/"研究一下 XX 公司"等中文指令。即使用户没有明确说"fintech-research skill"，只要意图是对金融科技领域进行任何形式的研究分析，都应触发。
---

# Fintech Research Skill

专为 Fintech 行业桌面研究设计的完整研究技能。目标：一条命令产出一份可替代人工研究的中文研究报告。

## 快速参考

**调用格式：**
```
/fintech-research industry 支付
/fintech-research company 蚂蚁集团 --depth brief
/fintech-research competitive "东南亚数字银行" --depth deep
/fintech-research 分析一下消费金融行业的监管趋势     # 自动检测模式
```

**三种模式：** `industry`（行业分析）| `company`（公司分析）| `competitive`（竞争分析）

**深度参数：** `brief`（~2000字）| `standard`（~6000字，默认）| `deep`（~15000字）

**五大垂直：** 支付 | 消费金融 | 保险科技 | 证券科技 | Web3

---

## 五阶段工作流程

### Phase 1：研究框架（Scope & Frame）— 交互检查点

**Step 1: 解析输入**
1. 提取模式（industry / company / competitive）
   - 显式模式标志优先（`/fintech-research industry`）
   - 自动检测备用：公司名 → company 模式；"行业"/"市场" → industry 模式；"竞争"/"对比"/"VS" → competitive 模式
   - 仍有歧义时，询问用户选择
2. 提取主题（行业名称 / 公司名称 / 竞争领域）
3. 确定深度参数（默认 standard）
4. 识别垂直赛道（参考 `reference/industry-taxonomy.md`）
   - 公司跨多个垂直时，询问用户聚焦哪个垂直，或默认主营业务

**Step 2: 加载知识库**
- 读取 `reference/frameworks/{mode}-analysis.md` 获取分析框架
- 读取 `reference/verticals/{vertical}.md` 获取垂直知识库（如存在完整版）
- 读取 `reference/report-templates/{mode}-report-zh.md` 获取报告模板
- 读取 `reference/data-sources.md` 确定数据来源策略

**Step 3: 生成研究框架**
输出结构化研究框架，包含：
- 5-8 个核心研究问题（按框架维度排列）
- 每个问题的搜索策略（中英文关键词）
- 预期数据来源
- 分析维度

**Step 4: 用户确认检查点（必须执行）**
输出完整框架后，使用 AskUserInput 工具询问：
> "**研究框架确认** — 以上框架涵盖 [X] 个核心问题，预计搜索 [Y] 次，输出约 [Z] 字报告。是否按此框架开始搜集数据？"
> 
> A) ✅ 确认，开始搜集  
> B) ✏️ 修改框架（请说明需要调整的部分）

用户确认后方可进入 Phase 2。

---

### Phase 2：数据搜集（Data Collection）— 自主执行

**搜索预算：**
- brief: ~8 次搜索
- standard: ~20 次搜索  
- deep: ~40 次搜索

**执行策略：**
1. 按框架问题顺序逐一搜集（优先级从高到低）
2. 每个问题使用中文 + 英文双语搜索
3. Web3/加密垂直：优先调用 Glassnode MCP 获取链上数据
4. 对每个搜索结果提取：关键指标、数据点、引用来源、发布日期

**数据质量标签：**
- `[精确数据]`：来自官方财报、监管披露
- `[估算数据]`：来自第三方研究机构
- `[推测数据]`：AI 推断或无直接来源
- `[数据存在差异]`：多源数据相互矛盾
- `[需付费来源, 仅获取摘要]`：付费墙内容

**错误处理：**
- 搜索无结果：在报告中标注 `[数据缺失: {query}]`，继续处理其他问题
- Glassnode MCP 不可用：跳过链上数据章节，在报告中注明
- 公司公开信息极少：切换为推断分析，章节标注"基于有限公开信息"

**中间文件：** 将每个问题的数据写入 `~/research-output/fintech/.tmp/data-{n}.md`

---

### Phase 3：深度分析（Analysis）— 自主执行

按已加载的垂直框架进行结构化分析：

**行业分析：** 市场规模与增长 → 驱动因素 → 产业链 → 竞争格局 → 监管环境 → 技术趋势 → 投资含义

**公司分析：** 公司概况 → 商业模式 → 竞争优势护城河 → 财务分析 → 风险因素 → 估值参考

**竞争分析：** 竞争者识别 → 竞争维度对比 → 竞争格局 → 竞争优势来源 → 战略推演

交叉参考垂直知识库的常见分析误区，避免套路性错误。

将分析写入 `~/research-output/fintech/.tmp/analysis.md`

---

### Phase 4：报告撰写（Report Drafting）— 自主执行

1. 加载对应的中文报告模板（`reference/report-templates/{mode}-report-zh.md`）
2. 按模板结构生成完整报告
3. 包含：
   - 核心观点摘要（Executive Summary）
   - 各分析章节（含数据表格）
   - 风险因素
   - 投资含义（适用时）
   - 参考来源（`## 参考来源` 章节，脚注格式 `[^1]`）

**文件输出：**
- 路径：`~/research-output/fintech/{mode}-{topic}-{YYYYMMDD}.md`
- 命名示例：`industry-支付-20260324.md`
- 文件已存在时：追加时间戳而非覆盖

---

### Phase 5：结构审核（Structural Review）— 自主执行

**自动修复（静默处理）：**
- 补充缺失的章节标题（从模板还原）
- 统一术语（如"支付宝"/"Alipay"混用 → 统一）
- 标准化引用格式
- 删除重复内容

**仅标注问题（输出给用户）：**
- 数据缺口（某问题未搜到有效数据）
- 数据冲突（不同来源数字不一致）
- 完全依赖估算数据的章节
- 缺失的重要竞争玩家

**审核结果格式：**
```
## 审核报告

✅ 模板符合度: 7/7 章节
✅ 框架覆盖度: 6/8 问题（2个问题数据不足，已标注）
⚠️  数据质量提示:
  - 市场规模章节：存在数据差异（IDC vs 艾瑞咨询数字不一致），已标注
  - 财务数据章节：仅获取摘要（来源为付费报告）
```

---

## 上下文管理

当报告超出上下文限制时，使用文件传递策略：
1. Phase 1 框架 → `.tmp/framework.md`（~500 tokens）
2. Phase 2 数据 → `.tmp/data-{n}.md` → 汇总为 `.tmp/data-summary.md`
3. Phase 3 分析 → `.tmp/analysis.md`
4. Phase 4 读分析 + 模板 → 生成最终报告
5. Phase 5 读最终报告 → 审核

**溢出 fallback：** 若中间文件超过 3000 tokens，保留每个问题最重要的 3 个数据点，丢弃周边背景。

---

## 参考文件导航

| 文件 | 用途 | 何时读取 |
|------|------|----------|
| `reference/industry-taxonomy.md` | 垂直赛道定义、边界、公司归属 | Phase 1 始终读取 |
| `reference/frameworks/industry-analysis.md` | 行业分析框架详细问题清单 | industry 模式 Phase 1 |
| `reference/frameworks/company-analysis.md` | 公司分析框架详细问题清单 | company 模式 Phase 1 |
| `reference/frameworks/competitive-analysis.md` | 竞争分析框架详细问题清单 | competitive 模式 Phase 1 |
| `reference/verticals/payments.md` | 支付行业知识库（完整版） | 支付相关研究 Phase 1 |
| `reference/verticals/web3.md` | Web3/DeFi 知识库（完整版） | Web3 相关研究 Phase 1 |
| `reference/verticals/consumer-finance.md` | 消费金融知识库（占位 stub） | 消费金融研究 Phase 1 |
| `reference/verticals/insurance.md` | 保险科技知识库（占位 stub） | 保险科技研究 Phase 1 |
| `reference/verticals/securities.md` | 证券科技知识库（占位 stub） | 证券科技研究 Phase 1 |
| `reference/report-templates/industry-report-zh.md` | 行业分析报告模板 | industry 模式 Phase 4 |
| `reference/report-templates/company-report-zh.md` | 公司分析报告模板 | company 模式 Phase 4 |
| `reference/report-templates/competitive-report-zh.md` | 竞争分析报告模板 | competitive 模式 Phase 4 |
| `reference/data-sources.md` | 数据源清单与查询策略 | Phase 2 始终读取 |
