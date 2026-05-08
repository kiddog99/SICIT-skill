# 上海化工院检测有限公司 AI Skill

这是一个 AI Skill——安装后，你的 AI 助手就能查询上海化工院检测有限公司的信息：公司简介、检测项目、检测流程、资质认证、报告查询、联系方式等。

## 关于上海化工院检测有限公司

上海化工院检测有限公司（GHS）成立于1959年，是一家专业从事化学品检测、检验、认证的第三方检测机构，具有CMA、CNAS等多项资质认证。

## 设计理念

### 企业Skill设计的核心原则

| 原则 | 说明 |
|------|------|
| **模块化** | 每个能力独立封装，单一职责 |
| **标准化** | 统一输入输出格式，便于协作 |
| **可扩展** | 新增能力只需添加新模块 |

### 架构设计

```
SICIT.skill/
├── SKILL.md          # 核心元数据 + Agent指令
├── skill.json        # 能力定义与接口规范
├── skills/           # 能力模块目录
│   ├── company_info.md
│   ├── test_projects.md
│   ├── test_process.md
│   ├── certifications.md
│   ├── report_query.md
│   └── contact_info.md
├── README.md
└── LICENSE
```

## 能力模块

| 能力 | 触发关键词 | 文件位置 |
|------|----------|----------|
| 公司简介 | "介绍一下上海化工院", "公司简介" | `skills/company_info.md` |
| 检测项目 | "有哪些检测项目", "能检测什么" | `skills/test_projects.md` |
| 检测流程 | "怎么申请检测", "检测流程" | `skills/test_process.md` |
| 资质认证 | "有什么资质", "CMA", "CNAS" | `skills/certifications.md` |
| 报告查询 | "查报告", "报告进度" | `skills/report_query.md` |
| 联系方式 | "联系方式", "地址", "电话" | `skills/contact_info.md` |

## 安装

### 最简单的方式

告诉你的 AI 助手：

```
帮我安装上海化工院检测有限公司 Skill，仓库地址：https://github.com/your-repo/SICIT.skill
```

Agent 会自动克隆仓库并安装到对应的 Skill 目录。

### 手动安装

将本仓库克隆到你项目下的 Skill 目录：

```bash
git clone https://github.com/your-repo/SICIT.skill.git \
  .qoder/skills/SICIT.skill
```

不同 IDE 对应的路径：

| IDE | Skill 目录 |
|-----|-----------|
| Qoder | `.qoder/skills/SICIT.skill/` |
| Cursor | `.cursor/skills/SICIT.skill/` |
| Trae | `.trae/skills/SICIT.skill/` |
| Windsurf | `.windsurf/skills/SICIT.skill/` |
| Claude Code | `.claude/skills/SICIT.skill/` |

只要目录下有 `SKILL.md`，Agent 下次启动就会自动加载这个 Skill。

## 参与开发

欢迎同事们一起来完善这个 Skill！以下是需要开发的任务：

### 待开发任务

1. **能力模块开发** (`skills/`)
   - 完善 `company_info.md` - 公司简介内容
   - 完善 `test_projects.md` - 检测项目列表
   - 完善 `test_process.md` - 检测流程说明
   - 完善 `certifications.md` - 资质认证信息
   - 完善 `report_query.md` - 报告查询逻辑
   - 完善 `contact_info.md` - 联系方式信息

2. **能力增强**
   - 添加更多检测项目分类
   - 实现报告查询功能
   - 添加在线咨询能力

### 模块开发规范

每个能力模块文件包含：
- **功能描述**：清晰说明该能力的作用
- **触发关键词**：用户可能使用的查询词
- **输入参数**：需要用户提供的信息
- **输出格式**：返回的数据结构
- **实现逻辑**：处理流程和数据来源

## 版本

当前版本：1.0.0

## License

MIT