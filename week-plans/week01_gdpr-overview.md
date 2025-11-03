# 📘 Week 01 — GDPR Overview & Technical Mapping

> 目标：理解 GDPR 的基本结构、关键条款及其在技术实现中的对应关系。  
> 输出：一份「法律条款 → 技术措施」映射表 + DPIA 简表初稿。

---

## 🧭 学习目标

- 阅读 GDPR 原文第 1–5 章（条款 1–50）
- 了解核心概念：个人数据、控制者、处理者、合法性基础、同意机制等
- 识别技术与组织措施在法规中的映射位置
- 初步建立 DPIA（Data Protection Impact Assessment）模板

---

## 📑 一、GDPR 条款 → 技术措施映射表

> 提示：此表用于把“法规要求”转化为“可执行的工程实践”。  
> 示例已附，可按你研究重点补充修改。

| GDPR 条款 | 法律要求（摘要） | 技术或工程措施建议 | 适用场景 / 示例 |
|------------|------------------|--------------------|----------------|
| Art. 5 — Principles relating to processing | 数据处理原则（合法、公正、透明、最小化、准确、存储期限限制、完整性与保密性） | 数据分类 + 最小化策略；访问控制；数据生命周期管理 | 用户注册系统、日志留存策略 |
| Art. 6 — Lawfulness of processing | 处理需基于合法性基础（同意、合同、法律义务、公共利益、合法权益） | 权限系统与 consent API；记录处理依据 | 在线服务收集同意记录 |
| Art. 9 — Special categories of data | 敏感数据（健康、生物特征等）需额外保护 | 加密存储 + 匿名化；访问审计；最小化收集 | 医疗或生物识别数据平台 |
| Art. 25 — Data Protection by Design and by Default | 从设计阶段内置隐私保护（Privacy by Design） | 系统架构中嵌入访问控制、差分隐私、日志不可篡改 | 新建数据分析平台 |
| Art. 30 — Records of processing activities | 保留处理活动记录 | 建立数据处理登记表；日志自动生成 | 内部数据流审计系统 |
| Art. 32 — Security of processing | 采取适当的技术与组织措施（加密、匿名化、恢复能力） | 加密机制；密钥轮换；备份；DPIA 安全性测试 | 云存储服务、AI 模型训练 |
| Art. 35 — Data Protection Impact Assessment (DPIA) | 高风险处理活动需执行 DPIA | 使用本仓库 DPIA 模板 | 含个人追踪、自动决策项目 |
| Art. 44–49 — Transfers of personal data to third countries | 跨境传输需遵守适当保护措施 | 加密传输 + 访问审计 + 标准合同 (SCCs) | 欧盟→中国/美国数据流场景 |

> ✅ **任务建议**：  
> - 每周阅读并补充至少 5 条条款的技术对应关系。  
> - 可引用 EDPB 或 ICO 指南内容以支撑技术解释。  
> - 在仓库 `/docs/` 中创建 `gdpr_mapping.xlsx` 保存结构化映射。

---

## 🧩 二、DPIA（数据保护影响评估）简表模板

> 本模板简化自 ICO 官方 DPIA 表，可根据项目具体情况完善。

| 项目字段 | 内容说明 | 示例 |
|-----------|-----------|------|
| **项目名称** | 处理活动的名称 | 智能健康监测系统 |
| **项目描述** | 简要说明数据处理目的与范围 | 收集穿戴设备运动数据用于健康分析 |
| **数据类型** | 涉及的个人数据类别 | 健康数据、地理位置、时间戳 |
| **数据主体** | 受影响的个人群体 | 欧盟用户（成年人） |
| **处理方式** | 数据流概述（采集→传输→存储→分析→输出） | 本地采集 → TLS 传输 → 云端分析 |
| **风险识别** | 可能对隐私或权利造成的风险 | 数据泄露、身份重识别、模型攻击 |
| **风险等级** | 低 / 中 / 高 | 中 |
| **缓解措施** | 技术与组织措施 | 差分隐私、联邦学习、最小化日志 |
| **合规依据** | GDPR 条款 + 措施引用 | Art.6(1)(a) 同意 + Art.32 安全措施 |
| **审查与更新周期** | 定期复评频率 | 每 6 个月 |
| **DPO / 负责人** | 数据保护官或负责人 | — |

> 🧠 建议：可在 `/docs/dpia_template.docx` 中维护正式版本，用此 Markdown 版进行实验与记录。

---

## ✍️ 三、写作与提交指导

**任务目标：**
- 提交本周 Markdown 文件：`week01_gdpr-overview.md`
- 产出至少：
  1. 5 条条款的「法规 → 技术措施」映射；
  2. 1 份初步 DPIA 表；
  3. 学习反思 150–300 字。

**写作提示：**
- 优先选取与你研究方向相关的条款（如 Art.25、Art.32、Art.35）
- 尽量用“可验证”的技术语言（例如：“采用 AES-256 加密”而非“确保安全”）
- 可引用外部资源，如：
  - [EDPB Guidelines on Data Protection by Design](https://edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-042019-article-25-data-protection-design-and_en)
  - [ICO DPIA Template](https://ico.org.uk/media/for-organisations/documents/2553993/dpia-template.docx)

**提交格式建议：**
```bash
week-plans/
└── week01_gdpr-overview.md
docs/
└── gdpr_mapping.xlsx
