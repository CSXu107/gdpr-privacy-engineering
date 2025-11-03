# gdpr-privacy-engineering
本仓库用于系统学习与实践 **《通用数据保护条例》（GDPR）** 背景下的 **隐私保护技术与工程实现**。   目标是从算法与系统角度理解和支持 GDPR 要求，构建企业级“隐私合规 + 技术防护”能力。

# 🧠 GDPR Privacy Engineering · 技术合规与隐私保护研究

![GDPR](https://img.shields.io/badge/GDPR-EU%202016%2F679-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
![Focus](https://img.shields.io/badge/focus-Privacy%20Engineering%20|%20Differential%20Privacy%20|%20Federated%20Learning-black)

---

## 📘 项目简介

本仓库用于系统学习与实践 **《通用数据保护条例》（GDPR）** 背景下的 **隐私保护技术与工程实现**。  
目标是从算法与系统角度理解和支持 GDPR 要求，构建企业级“隐私合规 + 技术防护”能力。

**核心方向：**
- GDPR 法规解析与技术映射  
- 隐私工程（Privacy by Design / DPIA / 数据最小化）  
- 差分隐私（DP）  
- 联邦学习（FL）  
- 同态加密（HE）与安全多方计算（SMPC）  
- 合规工程与自动化审计  

---

## 🧭 执行计划摘要（Week 1–12）

| 周次 | 学习主题 | 产出 |
|------|-----------|------|
| Week 1 | GDPR 原文与技术要点映射 | 一页映射文档（法律条款→技术措施） |
| Week 2 | DPIA & 合法性基础 | DPIA 大纲 + 技术控制表 |
| Week 3 | Privacy-by-Design 实践 | 数据流图 + 隐私需求矩阵 |
| Week 4 | 加密与密钥管理 | 加密代码 + README |
| Week 5 | Pseudonymisation 技术 | 伪匿名化 Pipeline + 说明文档 |
| Week 6 | 差分隐私入门 | DP 聚合 Notebook |
| Week 7 | DP-SGD 实践 | 模型训练脚本 + 权衡分析 |
| Week 8 | 联邦学习实验 | FL 示例 + 风险评估表 |
| Week 9 | 同态加密入门 | 密文计算代码 + 分析文档 |
| Week 10 | 安全多方计算 | SMPC 演示 + 决策树文档 |
| Week 11 | 合规交付 | DPIA + 审计证据模板 |
| Week 12 | 综合项目（Capstone） | 完整技术方案 + 白皮书 + PPT |

---

## 🧩 核心资源清单

### 🏛️ 一、GDPR 官方与监管指南
- [GDPR 原文（Regulation (EU) 2016/679）](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [EDPB 官方网站](https://edpb.europa.eu/)
- [EDPB 指南：Pseudonymisation（2025）](https://edpb.europa.eu/system/files/2025-01/edpb_guidelines_0425_pseudonymisation_en.pdf)
- [ICO 官方网站](https://ico.org.uk/)
- [ICO Encryption Guidance](https://ico.org.uk/for-organisations/guide-to-data-protection/encryption/)
- [ICO Anonymisation Guidance](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2024/03/anonymisation-guidance-update/)
- [EDPB 跨境传输指南](https://edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-052021-adequacy-requirements-under_en)

---

### ⚙️ 二、隐私工程（Privacy Engineering）
- [IAPP - 国际隐私专业人员协会](https://iapp.org/)
- [CIPP/E 认证介绍](https://iapp.org/certify/cippe/)
- [Coursera - Privacy by Design 课程](https://www.coursera.org/learn/privacy-by-design)
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework)
- [OWASP Top 10 Privacy Risks](https://owasp.org/www-project-top-10-privacy-risks/)

---

### 🔢 三、差分隐私（Differential Privacy）
- [Google Differential Privacy](https://github.com/google/differential-privacy)
- [OpenDP Framework](https://opendp.org/)
- [PyDP（OpenDP Python 接口）](https://github.com/OpenDP/PyDP)
- [TensorFlow Privacy (DP-SGD)](https://github.com/tensorflow/privacy)
- [PyTorch Opacus](https://opacus.ai/)

---

### 🧑‍🤝‍🧑 四、联邦学习（Federated Learning）
- [TensorFlow Federated (TFF)](https://www.tensorflow.org/federated)
- [Flower Framework](https://flower.dev/)
- [Intel OpenFL](https://github.com/intel/openfl)
- [WeBank FATE](https://fate.fedai.org/)

---

### 🔐 五、同态加密（HE）与安全多方计算（SMPC）
- [Microsoft SEAL](https://github.com/microsoft/SEAL)
- [HEAAN Library](https://github.com/snucrypto/HEAAN)
- [PySyft / OpenMined](https://github.com/OpenMined/PySyft)
- [MP-SPDZ](https://github.com/data61/MP-SPDZ)

---

### 🧱 六、隐私测试与合规自动化
- [Privado.ai（代码隐私扫描）](https://www.privado.ai/)
- [Open Policy Agent (OPA)](https://www.openpolicyagent.org/)
- [ICO DPIA 模板（DOCX）](https://ico.org.uk/media/for-organisations/documents/2553993/dpia-template.docx)

---

### 🎓 七、社区 / 会议 / 论文资源
- [PETS - Privacy Enhancing Technologies Symposium](https://petsymposium.org/)
- [USENIX Security](https://www.usenix.org/conference/usenixsecurity)
- [IEEE Security & Privacy (S&P)](https://www.ieee-security.org/TC/SP2025/)
- [NDSS Symposium](https://www.ndss-symposium.org/)
- [OpenMined Community](https://www.openmined.org/)

---

## 🧭 八、推荐仓库结构

```bash
gdpr-privacy-engineering/
│
├── README.md  # ← 当前文件
├── week-plans/
│   ├── week01_gdpr-overview.md
│   ├── week02_dpia-template.md
│   └── ...
├── notebooks/
│   ├── dp_demo.ipynb
│   ├── fl_demo.ipynb
│   └── he_demo.ipynb
├── docs/
│   ├── DPIA_report_template.docx
│   ├── pseudonymisation_mapping.pdf
│   └── privacy_engineering_checklist.xlsx
└── code/
    ├── encryption_demo.py
    ├── dp_sgd_training.py
    └── fl_example/
