---
title: "AI 时代还要考云认证吗：考试正在从“记住”转向“判断”"
date: 2026-12-17T08:00:00+08:00
slug: cloud-certification-in-ai-era
categories:
- devops
tags:
- AWS
- 阿里云
- 认证考试
- AI
---

把一道 AWS 认证题丢给大模型，它多半能答对，还能把每个选项讲得头头是道。于是越来越多人问：既然 AI 都会，还花一两个月、上千块钱去考证，图什么？

先说结论：**证书没有过时，但它证明的东西在变。** 厂商自己比考生更早意识到这个问题。微软 2023 年起允许考生在考试中查阅官方文档；AWS 2026 年改版的几门考试，把生成式 AI 和 AI 辅助开发写进了考纲，还推出了专门考“业务判断”的认证。单纯记住服务知识的价值在下降，考试正在转向考你会不会判断。而在雇主和合作伙伴计划那边，证书的门槛作用基本没变。

本文分四部分：AI 答认证题到底有多准；厂商怎么改考试；证书在雇主那里还值多少；最后按不同处境说该怎么做。

<!--more-->

| 问题 | 简短回答 |
|---|---|
| AI 能答对认证题吗 | 选择题大多能答对，但要求说明理由时成绩明显下降，细节上也会出错 |
| 厂商怎么应对 | 微软允许考试中查文档；AWS 把 AI 写进考纲、增加考判断的题型和认证 |
| 雇主还看证书吗 | 看。合作伙伴等级直接要求持证人数；雇主调查普遍认可，但数据多来自考试行业 |
| 还值得考吗 | 有明确用途就值得，备考重点要从背答案转向理解和判断 |

## 一、AI 答认证题到底有多准

### 公开的测试不多，但趋势清楚

几大模型在 AWS、Azure、Google Cloud 正式考试上的成绩，目前没有厂商或论文正式公布过，能找到的是一些间接证据：

- **2023 年 1 月**，德国 AWS 合作伙伴 tecRacer 用 ChatGPT 做 SAA 题：官方 10 道样题答对 8 道，第三方 65 道练习题答对 41 道（63%），作者的结论是“低于 72% 的及格线”。
- **2023 年 5 月**的一篇 arXiv 论文，用 1149 种职业认证的题目测试 GPT-3，它在其中 39% 的认证上答对了七成以上。
- **2025 年**，亚马逊的研究者在 NeurIPS 研讨会上发表了一项研究：用 500 道从公开资料整理的 AWS 相关题目测试 21 个大模型，只看选项时成绩不错；但要求模型同时写出推理过程、并按推理是否正确来计分时，分数下降了 10 到 45 个百分点。

把时间线连起来看：三年前的模型还考不过 SAA，现在的模型做选择题已经很少出错。但第三项研究提示了一个关键区别：**选对答案，和知道为什么选它，是两回事。** 选择题给了四个选项，模型可以靠排除和相似度猜对；要它把理由讲清楚，短板就暴露出来了。

### 一个小实验：两个模型都没发现的错误

我最近做过一个类似的小实验。让一个模型按阿里云 ACA 的官方考纲写 300 道选择题，再让另一个模型在看不到答案的情况下独立作答，两边的答案 300 道全部一致。但对照阿里云官方文档逐题核对后，有 8 道题存在事实问题，比如：

- 说 ESSD 云盘性能高于 SSD 云盘。按阿里云的性能表，SSD 云盘单盘最大 IOPS 是 25,000，而 ESSD PL0 是 10,000、ESSD Entry 是 6,000。
- 说创建 NAT 网关后必须手动添加路由。现在 VPC 里创建第一个公网 NAT 网关时，系统会自动添加默认路由。
- 列举 OSS 存储类型时漏了后来新增的“深度冷归档”。

更有意思的是，这 8 道题里有 3 道，答题的模型在备注里其实指出了问题，比如 ESSD 那道，它写的是“PL0 的 IOPS 上限低于 SSD 云盘……但相对最合理”，然后照样选了那个有问题的选项。让它“作答”，它就做选择题该做的事：在给定选项里挑最说得过去的一个，而不是质疑题目本身。

这和亚马逊那项研究指向同一件事：AI 擅长在选项里挑答案，但对“这个说法在什么条件下不成立”不够敏感。而后者，恰恰是工作中最需要的能力。

## 二、厂商的应对：改考什么，而不是取消考试

### 微软：考试中可以查官方文档

2023 年 8 月 22 日起，微软陆续在所有角色类和专项类认证考试中开放 Microsoft Learn 访问，同年 9 月中旬覆盖所有语言。考生在考试中可以打开一个窗口查阅 Microsoft Learn 的文档，但不能访问问答区、练习测评和其他网站，基础级考试和 GitHub 考试不开放。

微软给的理由是提高认证的“可及性和与实际工作的相关性”。同时它强调了两点：一是“不改变出题方式”，题目仍然聚焦需要实际经验才能解决的场景；二是“就像计算器一样，考试时间不会延长”。微软的考试说明里说得更直接：这个功能不是让你每道题都去查的，“这是有意设计的”。

换句话说，微软承认了一个现实：工作中谁都可以查文档，记住所有细节已经不是重点。时间不延长，意味着你得知道该查什么、去哪里查，而这需要对整个服务体系有清楚的认识。

### AWS：把 AI 写进考纲，增加考判断的题型和认证

AWS 这两年的调整更密集：

- **2024 年 1 月**，宣布退役数据分析、数据库、SAP on AWS 三门专项认证，理由是“减少专项认证数量，加强基础级、助理级和专业级的认证”。同年 3 月推出数据工程师助理级（DEA-C01）。
- **2024 年 7 月**，宣布新增排序题、匹配题和案例分析题，首先用在 AI Practitioner（AIF-C01）和机器学习工程师助理级（MLA-C01）。一位参与出题的专家形容这些题型能“超越简单的记忆”。
- **2024 年 8 月**，AI Practitioner 和机器学习工程师助理级开放报名。
- **2025 年 10 月**，宣布推出生成式 AI 开发者专业级（AIP-C01），机器学习专项认证在 2026 年 3 月底退役；安全专项新版（SCS-C03）专门增加了生成式 AI 和机器学习安全的内容。
- **2026 年 9 月**，推出 AI Business Strategist（AIB-C01），面向推动 AI 落地的业务负责人。AWS 的说法是，这门考试通过企业场景考查“可迁移的业务判断”，AWS 服务只是背景，“不是考查的对象”。
- **2026 年下半年**，几门主力考试相继改版：开发者助理级 DVA-C03 在 12 月 1 日上线，Kiro 和 Amazon Q 进入考纲，AWS 的原话是“AI 辅助开发已经是核心能力，而不是可选项”；解决方案架构师专业级 SAP-C03 在 11 月 17 日上线，新增 11 项生成式 AI 和 Agent 相关技能，考试变成 75 题、180 分钟。

### Google Cloud 和阿里云

- Google Cloud 在 2025 年 5 月推出 Generative AI Leader 认证，定位是“首个面向非技术人员的生成式 AI 认证”，考生对象是经理、管理人员和战略负责人，考试费 99 美元。
- 阿里云在 2026 年 4 月更新了云计算 ACA 的考纲，拿出约三成分数考安全治理、大模型和成本架构，MaaS、RAG、FinOps 都进了入门级考纲。

### 这些变化说明什么

把这些放在一起，方向很清楚：

1. **AI 本身成了考点。** 不管是架构师、开发者还是入门认证，生成式 AI 都在进入考纲。现在考一张云认证，本身就是在学“怎么在云上用好 AI”。
2. **考查重点从记忆转向判断。** 微软直接开放查文档，AWS 增加排序、匹配、案例题，还出了明确考“判断”的认证。
3. **考试是在升级，而不是被淘汰。** 没有一家厂商因为 AI 能答题就取消认证，反而都在加认证、改考试。

需要说明的是，没有哪家厂商公开说过“因为 AI 能答题，所以我们改了考试”，上面是我根据这些调整做的归纳。

另外，考场上用 AI 是明确禁止的。微软 2025 年更新的考试安全政策写明，考生必须在没有他人或任何实体（包括机器人、AI 助手）帮助的情况下完成考试，“以任何方式使用 AI”都属于违规，后果可能是永久禁考和吊销证书。考试机构也在加强检查：据韩国时报 2026 年 11 月的报道，Prometric 已开始检查考生的眼镜，以防智能眼镜作弊。

## 三、证书在雇主那里还值多少

### 合作伙伴计划：硬性门槛

最没有争议的是云厂商的合作伙伴计划。以 AWS 服务合作伙伴为例，每个等级都要求公司有一定数量的持证人员：

| 等级 | 基础级认证人数 | 技术认证人数 | 其中专业级或专项认证 |
|---|---|---|---|
| Select | 2 | 2 | 无要求 |
| Advanced | 4 | 6 | 至少 3 |
| Premier | 10 | 25 | 至少 10 |

一家集成商想升到 Advanced，至少要有 3 个人持有专业级或专项证书。持证员工离职，公司的等级就可能受影响。这就是集成商、MSP、咨询公司普遍报销考试费、把证书写进绩效的原因，和 AI 能不能答题没有关系。

### 雇主调查：普遍认可，但要看数据来源

几份常被引用的调查：

- **Pearson VUE 2025 年考生报告**（近 2.4 万名受访者）：32% 的人取得认证后加薪，其中近三成涨幅超过 20%；计划考 AI/机器学习认证的人，从 2022 年的 17% 增加到 2024 年的 35%。
- **Pearson 2026 年雇主报告**（7 个国家的 505 名 IT 和人力资源负责人）：93% 认为员工认证带来了正回报；88% 预计未来 3 到 5 年认证会更重要；技能缺口最大的是 AI/机器学习（76%），其次是云（52%）。
- **Skillsoft 2024 年 IT 技能与薪资报告**（5100 多名受访者）：97% 的 IT 决策者认为持证员工能带来额外价值；AI/机器学习是投资优先级最高的方向（47%），却是团队自评最弱的技能（34%）。

这些数字有一个需要注意的地方：Pearson VUE 本身是考试服务商，Skillsoft 卖培训课程，都不是中立方。另一个视角来自薪酬咨询公司 Foote Partners 的数据（据 RCP Mag 2025 年 8 月的报道）：AI 相关**认证**的平均薪酬溢价是 8.1%，而没有认证、但有 AI **技能**的溢价是 15%。也就是说，市场最终付钱的是能力，证书是证明能力的一种方式，但不是唯一的方式。

## 四、该怎么做

**在集成商、MSP、咨询公司或售前岗位**

- 考。证书直接关系到公司资质和投标，通常能报销，回报最确定。
- 优先考公司合作伙伴等级里缺的那一类，专业级和专项认证最稀缺。

**转行、应届或刚接触云**

- 值得考一张助理级，比如 AWS SAA。它是简历上最容易验证的信号，备考过程也是一次系统学习。
- 但证书只能帮你过初筛。面试官会追问实际经验，最好配一个能讲清楚的小项目。

**已经有多年架构经验**

- 除非公司或客户要求，证书带来的边际价值不大。时间花在项目上回报更高。
- 如果正好想系统补一补 AI 相关的知识，新版 SAP-C03 或 AWS 的生成式 AI 开发者认证是一个有范围、有截止日期的学习计划。

**准备考试的人，备考方式要变**

- **用 AI 讲题，不要用它背答案。** 做错一道题后，让 AI 说明题干里哪个条件决定了答案，再把条件改一下，看答案会不会变。
- **具体能力回官方文档核对。** 存储类型、性能级别、默认行为、产品名称，这几类细节最容易过时，开头实验里的错误全在这里面。
- **先确认考纲版本。** SAP 已经从 C02 换到 C03，DVA 换到了 C03，阿里云 ACA 今年换了新版，网上很多资料和 AI 的回答还停留在旧版。
- **按正式考试的题量和时长做模拟。** 考场上没有 AI，读题速度和时间分配只能靠练。

## 结语

AI 确实让“记住很多云服务”这件事贬值了，但厂商的应对不是取消认证，而是改考什么：允许查文档、把 AI 写进考纲、增加考判断的题型。证书在合作伙伴计划和招聘初筛里的门槛作用没有变。真正变的是备考的意义：以前是为了自己能答对，现在更多是为了能判断 AI 给的答案对不对，而这种判断只能建立在系统的知识上。

---

如果你正在备考，可以看看我做的云认证中文练习平台 [Examify](https://examify.ddhigh.com/)。目前覆盖 AWS（SAA、SAP、CLF、DEA）、Google Cloud（PCA）和阿里云（ACA），题目按官方考纲分领域整理，每题附中文解析，支持限时模拟考试和错题本，手机和电脑都能用。每个题库都有免费题，可以先试做。题目仅供练习，不是官方真题。

## 参考资料

- tecRacer, [Can ChatGPT tackle the AWS certification challenge?](https://www.tecracer.com/blog/2023/01/can-chatgpt-tackle-the-aws-certification-challenge.html), 2023 年 1 月
- Noever & Ciolino, [Professional Certification Benchmark Dataset: The First 500 Jobs For Large Language Models](https://arxiv.org/abs/2305.05377), arXiv, 2023 年 5 月
- Amazon Science, [Rethinking MCQ Benchmarks: Mandatory Reasoning Evaluation Reveals Significant Performance Drops in Large Language Models](https://www.amazon.science/publications/rethinking-mcq-benchmarks-mandatory-reasoning-evaluation-reveals-significant-performance-drops-in-large-language-models), 2025 年
- Microsoft Learn Blog, [Introducing a new resource for all role-based Microsoft Certification exams](https://techcommunity.microsoft.com/blog/microsoftlearnblog/introducing-a-new-resource-for-all-role-based-microsoft-certification-exams/3500870), 2023 年 8 月
- Microsoft Learn, [Exam duration and exam experience](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience)
- Microsoft Learn, [Exam and assessment lab security policies](https://learn.microsoft.com/en-us/credentials/support/exam-and-assessment-lab-security-policies)
- AWS Training and Certification Blog, [AWS Certification retirements and launches](https://aws.amazon.com/blogs/training-and-certification/aws-certification-retirements-and-launches/), 2024 年 1 月
- AWS Training and Certification Blog, [New exam question types](https://aws.amazon.com/blogs/training-and-certification/aws-certification-new-exam-question-types/), 2024 年 7 月
- AWS Training and Certification Blog, [AWS expands AI certification portfolio and updates security certification](https://aws.amazon.com/blogs/training-and-certification/big-news-aws-expands-ai-certification-portfolio-and-updates-security-certification/), 2025 年 10 月
- AWS Training and Certification Blog, [Introducing AWS Certified AI Business Strategist](https://aws.amazon.com/blogs/training-and-certification/introducing-aws-certified-ai-business-strategist-built-for-the-people-who-scale-ai/), 2026 年 9 月
- AWS Training and Certification Blog, [September 2026 new offerings](https://aws.amazon.com/blogs/training-and-certification/september-2026-new-offerings/), 2026 年 9 月
- Google Cloud Blog, [New Google Cloud certification in generative AI](https://cloud.google.com/blog/topics/training-certifications/new-google-cloud-certification-in-generative-ai/), 2025 年 5 月
- 阿里云帮助中心，[阿里云云计算工程师 ACA 认证（2026 版）发布公告](https://help.aliyun.com/zh/document_detail/3031499.html)
- 阿里云帮助中心，[块存储性能](https://help.aliyun.com/zh/ecs/user-guide/block-storage-performance)
- AWS, [AWS Services Partner Tiers](https://aws.amazon.com/partners/services-tiers/)
- Pearson VUE, [Certifications fuel success in the age of AI](https://www.pearsonvue.com/us/en/about/news/2025/certifications-fuel-the-success-in-the-age-of-ai.html), 2025 年 4 月
- Pearson, [2026 Value of IT Certification: Employer Report](https://www.pearson.com/content/dam/pearson-sites/shared/2026-value-of-it-certification-employer.pdf), 2026 年 4 月
- Skillsoft, [IT Skills and Salary Report 2024](https://investor.skillsoft.com/news-events/press-releases/detail/413/skillsofts-new-it-skills-salary-report-highlights-trends), 2024 年 11 月
- RCP Mag, [AI Skills vs. Certs in Salary Stakes](https://rcpmag.com/articles/2025/08/06/ai-skills-vs-certs-in-salary-stakes.aspx), 2025 年 8 月
- The Korea Times, "From metal detectors to eyeglass checks, US exams confront AI cheating", 2026 年 11 月 17 日
