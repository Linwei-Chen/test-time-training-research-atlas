# 测试时训练检索与证据审计

## 1. 范围合同与截止日期

- 检索截止：2026-08-10 23:59（Asia/Kuching）。2026-08-11 的文件编译不引入截止日后的研究成果。
- 研究问题：测试阶段发生何种学习、使用什么无标签或任务内反馈、更新何种状态、状态保留多久，以及这些选择在分布偏移、长序列和基础模型任务中带来何种收益与风险。
- 受众：机器学习、计算机视觉、序列建模与基础模型研究人员。
- 年份：从可追溯前驱到截止日；不设起始年硬阈值。
- 语言：英文一手研究为主，中文负责报告和术语解释；没有以语言为由把可确认的重要中文成果排除，但本轮未发现改变一级路线的中文正式工作。
- 核心纳入：评估或部署期间，在不读取当前真实测试标签的条件下，更新参数、参数子集、提示、归一化统计、外部原型/记忆或可学习隐状态。
- 边界纳入：不满足严格定义但能定义术语边界、冻结基线、评测陷阱或安全风险的代表工作。
- 明确排除：纯前向零样本推理、只增加采样/搜索的测试时扩展、普通 RAG、使用当前真实测试标签的常规微调、部署前普通 PEFT、传统同时访问源/目标的 UDA，以及只有二手线索而无法定位一手入口的记录。

“全面”的操作定义是：八类查询家族、八条主路线、历史与前沿、正反证、引用链和边界均有记录；两轮异质检索扩展低于 5% 边际新增且无新一级路线；独立审计还要确认已筛候选与中央真源一致。它不表示穷尽所有任务特化应用。

## 2. 来源层级

### T1：最终主张入口

- 正式会议和期刊：PMLR、NeurIPS、CVF、ICLR Proceedings、ACL Anthology、期刊 DOI 页面；
- 正式 OpenReview 接受记录；
- arXiv 原始记录，用于尚无正式版本的预印本；
- 作者项目、官方代码和补充材料，用于机制、版本关系与实现核查。

### T2：发现与交叉核验

- 学术搜索结果摘要、作者出版物列表、会议虚拟页；
- 用于定位题名、版本和一手入口，不单独支撑核心效果主张。

### T3：只作线索

- 二手综述、聚合页、博客和代码索引；
- 不作为 atlas 主 URL，也不用于给预印本升级出版状态。

技术问题的最终事实均回到 T1。综述只帮助发现词表和候选分类，不替代方法原论文或独立评测。

## 3. 查询设计

检索拆成七类家族：

1. 术语与定义：`test-time training`、`test-time adaptation`、`fully test-time adaptation`、`test-time learning`、`test-time memorization`。
2. 方法与机制：self-supervision、masked reconstruction、entropy、pseudo-label、normalization、prototype、prompt、diffusion、fast weights、LoRA、reinforcement learning。
3. 应用与任务：classification、segmentation、MRI、point cloud、vision-language、long context、LLM reasoning。
4. 反证：failure、collapse、negative result、label shift、small batch、mixed domain、forgetting、calibration、time constraint。
5. 安全：poisoning、adversarial risk、prompt injection、memory contamination、reasoning tax。
6. 引用链：奠基工作后向引用、核心方法前向引用、正式续作和独立重评。
7. 前沿扫描：2025–2026 正式会议、2026-07/08 arXiv、OpenReview 最终状态与撤回/拒稿检查。

代表性精确查询包括：

```text
site:proceedings.mlr.press "Test-Time Training with Self-Supervision"
site:openreview.net "Tent: Fully Test-Time Adaptation by Entropy Minimization"
site:proceedings.mlr.press test time adaptation failure collapse evaluation
site:openaccess.thecvf.com CoTTA Continual Test-Time Domain Adaptation
site:arxiv.org "test-time training" layer sequence model TTT
site:openreview.net "Learning to (Learn at Test Time)"
site:arxiv.org "Test-Time Reinforcement Learning" 2025 2026 LLM
site:openreview.net/forum "In-Place Test-Time Training"
site:arxiv.org/abs/2608 "test-time training"
test-time adaptation poisoning security attack official paper
```

中央机器账本为 `planning/search_ledger.jsonl`。三份路线笔记保留约 209 条原样精确查询及全文内定位词：

- `planning/agent_notes/classic_ttt.md`：经典辅助目标、应用与协议，约 50 条；
- `planning/agent_notes/tta_benchmarks.md`：广义 TTA、持续流、评测与安全，52 条；
- `planning/agent_notes/emerging_ttt.md`：快速权重与基础模型，107 条。

检索接口没有稳定返回数据库总命中数，因此账本 `hits=null`，不伪造全库命中量。`screened` 是接口实际可见并人工处理的候选数量。

## 4. 筛选与去重

### 4.1 两阶段筛选

第一阶段按题名、摘要和信息条件判断：测试期是否真有学习状态更新、是否属于目标成果类型、是否可定位一手入口。第二阶段打开正式摘要、正文关键节、补充材料或官方代码，核验机制、协议、限制和出版状态。

跨三条并行路线至少人工浏览约 150 个唯一题名/版本候选；更广的可见摘要约 270 条。中央纳排表含 154 条决策，最终 atlas 纳入 63 条代表记录。纳入数量不等于“有效方法数量”：其中包含历史前驱、边界反例、独立基准与安全审计。

### 4.2 决策码

- `include`：决定路线定义、机制谱系或关键反证；
- `bridge` / `adjacent`：连接路线、应用或信息条件；
- `background`：历史、定义或边界背景；
- `merge`：同一版本族由正式版本取代早期预印本/投稿；
- `exclude`：范围外、依赖真实测试标签、纯推理、重复应用、证据不足或无稳定一手来源。

总纳排表为 `planning/screening.csv`，路线级原始表保留在 `planning/agent_notes/*_screening.csv`。

### 4.3 规范键与版本族

去重优先级：DOI → arXiv/OpenReview 稳定 ID → 正式论文 URL → 规范化题名与第一作者。正式且元数据完整的版本作为主记录，预印本只保留版本说明；结论或摘要数字变化时不静默合并。

已处理的关键版本冲突：

- TTT++ 使用 NeurIPS 2021 正式版本；
- AdaBN 使用 ICLR 2017 Workshop 规范记录，2016 arXiv 只作版本族；
- TTT Layers 使用 ICML 2025 PMLR 正式版本；
- Titans 使用 NeurIPS 2025 正式版本；
- LaCT 使用 ICLR 2026 正式记录，旧 NeurIPS 投稿不重复计数；
- ATLAS 使用 ICML 2026 最终记录，早期 ICLR 记录归版本族；
- In-Place TTT 使用 ICLR 2026 Oral；
- TTRL 使用 NeurIPS 2025 正式终稿，早期 arXiv 与终稿冲突数字不传播；
- TTT-Discover 使用 ICML 2026 Spotlight；
- Diffusion-TTA 使用 NeurIPS 正式页，TTT-KD 使用 3DV 2025 DOI，项目页仅作补充；
- Miras、MesaNet、TNT、ThetaEvolve、ACE 和 MemoPilot 使用 2026 正式会议记录，早期 arXiv 合并到同族；
- TTRL 安全论文使用 AAAI 2026 TrustAgent Workshop Poster 规范记录；2026-03-16 arXiv 是后续公开的同族版本；
- Modular TTT、TTT-NTP、S-TTT 和 Hi-TTRL 在截止日仍为预印本，Hi-TTRL 采用截止日最新 v2。

## 5. 分类反证与最终双轴

初始候选曾按具体损失区分，出现三个问题：熵方法与持续教师交叉；提示、原型和生成反馈难以互斥；同名 TTT Layers 与传统 TTA 的研究目标完全不同。

最终一级轴改为“决定性更新信号或稳定机制”，形成八条互斥主路线；每篇只按 `primary_route` 聚合一次，辅助关系写入 `routes`。第二轴采用“状态持续范围”：单样本、批次/域内、跨样本持续、序列/任务内部。该轴比成熟度更能解释批量依赖、污染半径、遗忘和多用户隔离。

## 6. 证据分级与主张审计

核心记录保留四轴向量：

- V0–V4：未打开线索、元数据、摘要、正文/图表、独立复现或复核；
- D0–D3：不支持、背景、原论文直接支持、独立验证或反驳；
- P0–P3/PX：未核验、非同行评议、同行评议、更高层系统证据、撤回或重大争议；
- Q0–Q3：无法判断、明显局限、设计基本匹配、强基线或稳健独立证据。

面向读者的 A/B/C 是简化标签，不替代原始向量。数字、比较、因果、安全和最先进主张只有在正文、表格或正式摘要直接支持时才进入报告；无法跨版本稳定的数字改写为方向性结论。

`planning/claim_ledger.csv` 审计 31 条跨路线核心主张，包括术语边界、失败条件、持续状态、计算约束、快速权重、TTRL 传导式协议和安全风险。每条都指向 atlas 内记录和证据位置。

## 7. 反证检索结果

反证不是报告附录，而是路线定义的一部分：

- TTT++：严重偏移可使辅助任务改善而主任务退化；
- 预测时 BN：混合腐蚀和若干自然偏移上收益消失或很小；
- MEMO：持续保留状态会趋向单标签，单样本版本代价高；
- TTAB：label shift、模型选择和基础检查点可翻转排名；
- 恒速流评测：慢方法在真实到达速率下可输给旧而快的方法；
- SoTTA：良性但无关/噪声输入足以污染多种持续 TTA；
- DIA → RTTDP：共享状态存在投毒面，但攻击数字必须绑定现实威胁假设；
- Modular TTT：更深 inner learner 不保证更强，精确召回仍弱；
- TTT-NTP：未白化的一次性提示外积写入可严重干扰已有关联；
- S-TTT：随机训练 span 在若干设置中可伤害长上下文任务；
- TTRL 安全审计：提示注入可被测试时强化更新放大，并伴随独立推理税；该证据来自 AAAI workshop，不外推为普遍定律。

## 8. 覆盖饱和的五道闸门

### 闸门一：来源覆盖

已覆盖正式会议/期刊、OpenReview、arXiv、作者项目、官方代码和补充材料。搜索聚合只作发现。通过。

### 闸门二：分支代表性

八条主路线均有奠基或定义节点、代表方法、前沿或反证；四个状态层级均有记录。通过。

### 闸门三：边际新增率

| 扩展轮 | 异质策略 | 去重筛选 | 新增主记录 | 边际新增 | 新一级路线 |
|---|---|---:|---:|---:|---:|
| 饱和轮 1 | 正式库交叉、前后向引用、failure/benchmark 扩展 | 63 | 2 | 3.17% | 0 |
| 饱和轮 2 | 2026 最新、邻近术语、负结果和版本族复查 | 58 | 1 | 1.72% | 0 |

连续两轮低于 5%，且只新增风险监控、低秩点云或极新 TTRL 修正等已有路线内节点。这里的分母是每轮去重后人工筛选的候选数，分子是相对前一轮候选集的新主记录；它描述检索新增率，不代表中央文件天然无漏同步。

独立中央一致性审计随后发现 8 项早已出现在 `emerging_ttt.md` 和筛选草案、却未进入首轮 55 条中央真源的记录：Miras、MesaNet、TNT、TTT-NTP、ThetaEvolve、ACE、MemoPilot、S-TTT。它们经两份独立子审计和正式来源复核后补入，最终为 63 条；没有产生新一级路线。该纠偏以 `central-reconciliation` 记录追加到查询账本，避免把低检索新增率误当成数据同步证明。通过。

### 闸门四：核心深读

35 条核心记录全部达到 `full-text-checked / V3`，并定位到方法、实验、消融或威胁模型；独立反证和安全核心读取正文关键节。桥接与背景记录按重要性保留 V1–V3 差异。通过。

### 闸门五：主张审计

报告核心结论已写入主张台账，记录 V-D-P-Q 和证据位置；数字冲突与出版状态冲突均有版本说明。通过。

## 9. 失败入口与覆盖限制

- OpenReview 偶发浏览器挑战，优先使用正式 PDF、ICLR Proceedings、arXiv 或作者项目交叉核验；不因页面挑战把投稿状态推断为接受。
- 未使用需要订阅的 Scopus、Web of Science 全库导出，因此不提供数据库层面的系统综述召回率或引用计量。
- 部分期刊 DOI 页面只提供元数据，机制主张改从作者接受稿、正式摘要或相邻正式入口核验。
- 2026 年 6–8 月成果太新，缺少独立复现；TTT-NTP、S-TTT、Hi-TTRL、Modular TTT 等只按预印本和低证据成熟度呈现。
- 应用长尾极大，MRI、点云、三维分割和视觉语言模型只选择能改变机制或信息条件的代表；普通复用不逐篇纳入。
- 快速权重与基础模型 TTT 缺乏统一同算力独立基准，作者实验不能形成跨路线排名。
- 多数传统 TTA 仍重用 CIFAR-C/ImageNet-C；真实医院、传感器、开放世界、多用户流和隐私删除证据不足。
- 截止日后的修订、接受、撤回或新安全结果不在本版覆盖，需在后续更新重新核验。

## 10. 复现入口

```bash
python3 "$BUILD_RESEARCH_ATLAS_DIR/scripts/compile_atlas.py" --input atlas.json --output .
python3 "$BUILD_RESEARCH_ATLAS_DIR/scripts/validate_atlas.py" --input atlas.json --site . --strict
node "$BUILD_RESEARCH_ATLAS_DIR/scripts/browser_smoke.js" --site . --screenshots qa/screenshots
```

浏览器测试要求从 `file://` 打开，在 1440px 桌面和 375px 手机下验证聚合计数、选择语义、搜索/出版状态收缩、详情页、键盘、无横向溢出和本地资源。

## 11. 最终交付状态

- 覆盖等级：L2；63 条记录、8 条路线、4 个层级、16 个非空路线—层级聚合组。
- 证据：35 条核心记录全部为 `full-text-checked / V3`；31 条核心主张进入 V-D-P-Q 台账。
- 独立审计：原 5 项硬元数据修正、10 项核心 V3 升级、TTRL 安全版本时间线与 14 个 DOI 均已复核关闭；两份前沿子审计覆盖新增 8 项。
- 自动检查：严格验证零错误、零警告；63 个详情、16 个聚合组、桌面交互、键盘、375px 手机和 `file://` 离线回归通过。
- 一致性与安全：敏感信息、临时路径、日语假名和未完成标记扫描无命中；在独立临时目录重编译后，`atlas-meta.js`、`papers-data.js`、JSON、CSV、BibTeX 与构建清单均逐字节一致。
