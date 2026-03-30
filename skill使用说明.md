# 竞品分析 Skill 使用说明

## 📦 文件说明

| 文件 | 说明 |
|------|------|
| `competitive_analysis_skill_v2.1.zip` | Skill 完整包 |
| `skill使用说明.md` | 本文档 |

---

## 🚀 快速开始

### 第一步：解压 Skill 包

将 `competitive_analysis_skill_v2.1.zip` 解压到任意目录，得到以下结构：

```
competitive_analysis_skill/
├── SKILL.md                 # Skill 主文档
├── skill.yaml              # Skill 配置文件
├── test_report_preview.md  # 报告结构预览
├── download_skill.bat      # 下载脚本（可选）
├── config/                 # 分析维度配置
│   ├── dimensions.yaml     # 通用+行业维度
│   ├── competitors.yaml    # 竞品数据库模板
│   ├── scoring_template.yaml    # 评分卡模板
│   ├── market_timing.yaml       # 立项时机评估
│   └── market_scan_mode.yaml    # 市场扫描模式
├── prompts/                # 提示词模板
│   ├── system_prompt.md    # 系统提示词
│   └── user_prompt.md      # 用户提示词模板
├── templates/              # 报告模板
│   ├── report_template.html     # HTML报告模板
│   └── html_generator.md        # HTML生成指南
└── examples/               # 示例报告
    └── example_saas_contract.md # SaaS竞品分析示例
```

### 第二步：导入 WorkBuddy

#### 方式 A：通过 WorkBuddy 界面导入（推荐）

1. 打开 WorkBuddy 客户端
2. 进入 **设置 → Skills → 导入 Skill**
3. 选择解压后的 `competitive_analysis_skill` 文件夹
4. 点击导入，等待完成

#### 方式 B：手动复制到 Skills 目录

1. 找到 WorkBuddy 的 Skills 目录：
   - Windows: `%USERPROFILE%\.openclaw\skills\`
   - macOS: `~/.openclaw/skills/`
   - Linux: `~/.openclaw/skills/`

2. 将 `competitive_analysis_skill` 文件夹复制到该目录

3. 重启 WorkBuddy 客户端

### 第三步：验证安装

在 WorkBuddy 中发送消息：

```
使用竞品分析 skill
```

如果看到 Skill 被激活的提示，说明安装成功。

---

## 📖 使用方法

### 基础用法

直接描述你的竞品分析需求：

```
帮我分析一下在线文档协作工具的竞品，包括腾讯文档、石墨文档、飞书文档
```

### 指定分析深度

```
深度分析：帮我做一份新能源汽车充电App的竞品分析报告，已知竞品：特来电、星星充电、e充电
```

### 使用市场扫描模式（自动发现竞品）

```
扫描模式：我想做一款设计师灵感管理工具，帮我扫描一下市场上有哪些竞品
```

### 输出 HTML 报告

```
生成 HTML 格式的竞品分析报告，用于给老板汇报
```

### 叠加自定义维度

```
分析眼动仪竞品，额外关注：医疗认证情况、科研论文引用量、SDK开放程度
```

---

## 🎯 支持的 5 种产品类型

| 类型 | 说明 | 示例 |
|------|------|------|
| 硬件产品 | 实体设备 | 眼动仪、EEG、智能手表 |
| SaaS 产品 | 软件即服务 | 在线文档、CRM、ERP |
| 移动 App | 手机应用 | 社交App、工具App |
| 服务类产品 | 专业服务 | 咨询公司、培训机构 |
| 平台型产品 | 双边/多边平台 | 电商平台、招聘平台 |

---

## 📊 报告结构（10章）

1. **执行摘要** - 核心结论和立项建议
2. **市场概况** - 市场规模、增长率、趋势
3. **竞品概览** - 竞品列表、定位、价格
4. **功能对比矩阵** - 横向功能对比
5. **竞品评分卡** ⭐ - 量化评分（0-100分）
6. **立项时机评估** ⭐ - 市场成熟度 + 竞争窗口期
7. **竞品深度画像** - 单个竞品详细分析
8. **SWOT 分析** - 优势/劣势/机会/威胁
9. **差异化机会与战略建议** - 市场空白和切入策略
10. **立项结论** - 最终建议（推荐/谨慎/不推荐）

> ⭐ 表示 v2.1 新增章节

---

## ⚙️ 自定义配置（可选）

### 添加行业定制维度

编辑 `config/dimensions.yaml`，在 `行业定制维度` 下添加：

```yaml
行业定制维度:
  你的行业名称:
    - 维度1: 说明
    - 维度2: 说明
```

### 修改评分权重

编辑 `config/scoring_template.yaml`，调整各维度权重：

```yaml
维度权重:
  产品功能: 25    # 改为想要的权重
  用户体验: 20
  ...
```

### 自定义 HTML 报告样式

编辑 `templates/report_template.html`，修改 CSS 样式。

---

## 🛠️ 故障排除

| 问题 | 解决方法 |
|------|---------|
| Skill 未激活 | 检查文件夹是否在 `.openclaw/skills/` 目录下，重启 WorkBuddy |
| 中文显示乱码 | 确保文件保存为 UTF-8 编码 |
| 报告生成失败 | 检查 `config/` 下的 yaml 文件格式是否正确 |
| HTML 报告样式丢失 | 确保 `templates/report_template.html` 文件存在且未损坏 |

---

## 📚 版本信息

- **版本**: v2.1.0
- **更新日期**: 2026-03-30
- **主要功能**:
  - 通用竞品分析（支持5种产品类型）
  - 竞品评分卡（加权量化评分）
  - 立项时机评估（市场成熟度+竞争窗口期）
  - 市场扫描模式（自动发现竞品）
  - HTML 可视化报告输出

---

## 💡 使用建议

1. **首次使用**：先跑一个简单案例熟悉流程
2. **数据准确性**：网络搜索的数据标注 `~` 的为估算值，关键数据建议人工核实
3. **报告定制**：根据公司汇报风格调整 HTML 模板的颜色和字体
4. **定期更新**：每隔3-6个月重新运行分析，跟踪市场变化

---

如有问题，联系 Skill 维护者或查阅 `SKILL.md` 获取详细技术文档。
