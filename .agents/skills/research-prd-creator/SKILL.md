---
name: research-prd-creator
description: 根据用户描述的科研实验需求，生成规范的PRD文档。当用户描述科研实验需求、实验设计、分析流程时触发（如"我需要做一个XX实验"、"帮我设计一个XX分析流程"、"规划一个XX研究方案"）。Make sure to use this skill whenever the user mentions experiment, research, analysis pipeline, scientific workflow, or wants to plan any kind of research task.
---

# 科研实验 PRD 创建器

根据用户描述的科研实验需求，生成符合规范的 PRD（产品需求文档），指导 agent 一步步完成实验。

## 工作流程

### 第一步：需求澄清

在生成 PRD 之前，先向用户确认以下内容（如有不确定）：

1. **实验目标**：想要解决什么问题？预期产出是什么？
2. **数据来源**：输入数据在哪？格式是什么？
3. **技术约束**：有无指定的库/工具？计算资源限制？
4. **参考资源**：有无参考文献、示例代码、类似项目？

### 第二步：生成 PRD 文档

根据用户需求，生成以下文件：

```
<experiment_name>/
├── PRD.md              # 主PRD文档
├── prd.json            # 任务进度清单
├── progress.txt        # 经验日志（初始为空）
├── README.md           # 渐进式文档
└── .gitignore          # git忽略配置
```

### PRD.md 模板结构

```markdown
# [实验名称] PRD

## 1. 实验概述
- **目标**：一句话描述
- **预期产出**：最终得到什么
- **技术栈**：Python 3.x + conda环境/venv虚拟环境

## 2. 前置输入

### 2.1 输入清单
| 文件/目录 | 类型 | 用途 | 路径 |
|-----------|------|------|------|
| ... | 数据/代码/文档 | ... | ... |

### 2.2 输入目录索引
生成 `INPUT_INDEX.md`，按渐进式披露原则组织，仅列出文件路径和简要说明，agent 按需查看。

## 3. 实验步骤

### 步骤1: [步骤名称]

**输入文件**：
- 路径：`data/raw/xxx`
- 来源：提前准备 / 上一步生成

**数据检查**：
开始处理前，检查数据的元信息：
- 坐标系/分辨率/波段（遥感影像）
- 列名/数据类型/缺失值（表格数据）
- 编码格式（文本文件）

**处理逻辑**：
1. 具体操作步骤
2. 注意事项
3. ⚠️ 绝对要避免的事情

**输出结果**：
- 预期产出：描述
- 保存路径：`output/step1/xxx`

**结果验证**：
- 可视化检查：`python scripts/check_xxx.py`
- 打印前5行：`head -n 5 output/step1/xxx.csv`

---

### 步骤2: [步骤名称]
...

## 4. 文件组织

\`\`\`
<experiment_name>/
├── data/               # 输入数据
│   ├── raw/           # 原始数据
│   └── processed/     # 处理后数据
├── src/                # 源代码
│   ├── preprocessing/ # 预处理模块
│   ├── analysis/      # 分析模块
│   └── utils/         # 工具函数
├── output/             # 输出结果
├── configs/            # 配置文件
├── scripts/            # 脚本文件
├── tmp/                # 临时文件（可安全删除）
├── PRD.md              # PRD文档
├── prd.json            # 任务进度
├── progress.txt        # 经验日志
├── INPUT_INDEX.md      # 输入索引
└── README.md           # 说明文档
\`\`\`

## 5. Git 提交规范

每完成一个步骤后提交：
\`\`\`bash
git add .
git commit -m "feat(step-N): 完成XX步骤"
\`\`\`

大文件通过 .gitignore 排除：
\`\`\`
# 大文件
*.tif
*.nc
*.hdf
data/raw/*
tmp/
\`\`\`
```

---

## 必须遵守的规范

### 【输出隔离与精简】

1. **目录隔离**：所有新建代码、中间产物、最终结果必须严格保存在指定工作目录下，禁止修改该目录外的任何文件

2. **精简中间文件**：
   - 仅保留对复现/调试必要的中间文件
   - 临时调试文件移至 `tmp/` 子目录并标注"可安全删除"
   - 任务结束后清理或保留清理脚本

3. **模块化组织**：
   - 按功能/阶段划分子文件夹（`src/`, `data/`, `output/`, `configs/`）
   - 代码需按模块拆分，避免单文件过大

4. **命名规范**：
   - 文件名使用 `snake_case`
   - 避免中文和空格

### 【渐进式文档】

PRD 完成后，在实验根目录生成 `README.md`，严格按以下结构撰写：

```markdown
# [实验名称]

📌 一句话概括 + 形象比喻（≤30字）

## 📁 目录结构

\`\`\`
<树形结构，仅一级/二级>
\`\`\`

## 🗂️ 文件说明

### 顶层文件
- `PRD.md` — 实验PRD文档
- `prd.json` — 任务进度追踪
- ...

### data/
存放输入数据，原始数据在 `raw/`，处理后数据在 `processed/`

### src/
源代码目录...
（每项≤1行）

### src/preprocessing/
- `load_data.py` — 数据加载模块
- `clean.py` — 数据清洗模块
...

## ⚙️ 快速运行

\`\`\`bash
# 安装依赖
pip install -r requirements.txt

# 运行
python src/main.py
\`\`\`

## 💡 关键设计决策

- 为何选择某库/某参数
- 重要取舍说明

## 📖 代码模块索引

| 模块 | 职责 |
|------|------|
| preprocessing | 数据预处理 |
| analysis | 核心分析逻辑 |
| ... | ... |
```

---

## prd.json 格式

```json
{
  "experiment_name": "实验名称",
  "created_at": "2024-XX-XX",
  "steps": [
    {
      "id": 1,
      "name": "步骤名称",
      "status": "pending",
      "completed_at": null
    }
  ]
}
```

状态值：`pending` / `in_progress` / `completed` / `failed`

---

## 自检声明

PRD 生成后，输出末尾附加：

> 已核对：无越权目录写入 / 无冗余中间文件 / README 结构完整 / 依赖已声明
