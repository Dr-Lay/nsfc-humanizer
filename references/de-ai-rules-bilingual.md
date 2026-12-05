# Bilingual Academic De-AI-ification Rules (Chinese & English)

Guidelines for stripping machine-generated stylistic fingerprints from Chinese and English scientific papers and funding proposals while keeping scholarly precision, citations, and data untouched.

---

## Part A: Chinese Academic & Grant De-AI Rules (中文论文 / 国自然标书)

AIGC detectors and experienced peer reviewers recognize **statistical regularity and hollow macro-rhetoric**, not scientific content. Break formulaic regularity while keeping logical rigor intact.

### 1. Hard Quantitative Guardrails (Check Before Output)
- **High-frequency AI buzzwords**: `<= 2` per paragraph (replace filler abstract verbs/adjectives with concrete biological/methodological actions).
- **Paragraph-ending summary clichés** (e.g., `由此可见` / `综上所述` / `这提示我们` / `该现象充分印证了`): `<= 1` across the entire section; prefer letting evidence carry the conclusion directly.
- **Symmetrical triads / mechanical parallelisms** (e.g., `首先……其次……再次……` or identical-length three-part lists): `<= 1` per paragraph; vary clause weight according to actual scientific priority.
- **Hollow macro-closers** (e.g., `具有重要的理论意义和广阔的临床应用前景` without naming the specific mechanism or target): **0** allowed; always anchor significance to the exact pathway, phenotype, or clinical bottleneck.
- **Vague attributions** (e.g., `大量研究表明` / `业内专家普遍认为` with zero citation): **0** allowed; cite specific studies or flag `[CITATION NEEDED]`.
- **Excessive inline bolding**: Restrict bold emphasis in body prose to genuine structural anchors (`<= 5` per page in grant text; 0 in journal prose unless required by template).

### 2. High-Frequency Chinese AI Patterns & Fixes

| Pattern | Typical AI Tells | Academic Fix |
| :--- | :--- | :--- |
| **空洞拔高起笔** | `近年来，随着……的快速发展，……日益受到广泛关注` | 直接切入具体疾病负担、已知机制边界或临床痛点 |
| **理论框定起笔** | 每段开头固定写 `基于XX理论` / `依据XX框架` | 先摆实验现象或数据矛盾，再在段中自然引出理论/通路解释 |
| **高频虚词堆砌** | `赋能 / 抓手 / 新范式 / 至关重要 / 尤为值得关注 / 深刻剖析 / 显著提升 / 凸显了 / 奠定坚实基础` | 换为具体动作与定量描述（如“上调 2.3 倍”“阻断磷酸化”“降低迁移率”） |
| **机械转折与递进** | 连续句首 `此外……同时……进一步地……不仅如此……` | 合并同层信息，用因果或对比逻辑自然衔接，减少显性连接词堆叠 |
| **“不仅……更……”套式** | 每段必出现 `不仅揭示了……，更为……提供了……` | 直接陈述具体发现与具体下游推论，避免空泛递进句壳 |
| **画蛇添足段尾升华** | 每段结尾都加一句 `综上所述，该发现为未来治疗开辟了新道路` | 删去重复总结；只有真正引出下一段科学问题时才保留过渡句 |
| **翻译腔名词化** | `对……的调控作用的实现依赖于……的参与` | 还原清晰主谓宾：“`X` 通过招募 `Y` 激活 `Z` 通路” |

---

## Part B: English Biomedical & Academic De-AI Rules (英文学术论文 / 英文摘要)

### 1. Core Principles
- **Reader Clarity Over Artificial Compression**: Never compress a sentence so tightly that actors, comparators, experimental conditions, or logical links vanish.
- **Subject–Verb Compatibility**: Figures/tables *show*, *present*, or *indicate* data; **authors** *determine*, *exclude*, *infer*, or *conclude*. Do not anthropomorphize analyses or figures into making human decisions.
- **Sentence Rhythm (Burstiness)**: Avoid paragraphs where every sentence has nearly identical length (e.g., five consecutive 22–26 word sentences) or identical openings (`This study...`, `These findings...`, `This suggests...`). Mix medium/long analytical sentences with concise claim sentences naturally.
- **Em-Dash Elimination**: Avoid em-dashes (`—`) in biomedical prose; use commas, parentheses, colons, semicolons, or clean sentence breaks.

### 2. High-Frequency English Academic AI Tells & Fixes

| Category | Watchlist | Preferred Biomedical Replacement |
| :--- | :--- | :--- |
| **AI Vocabulary Tells** | `delve`, `tapestry`, `testament`, `pivotal`, `multifaceted`, `intricate`, `landscape` (abstract), `underscore`, `showcase`, `foster`, `garner`, `holistic`, `vibrant`, `groundbreaking`, `realm`, `seamless`, `leverage` (filler) | Plain precise verbs/nouns: `examine`, `investigate`, `show`, `support`, `complex`, `key`, `use`, `promote` |
| **Over-Claiming Verbs** | `prove`, `guarantee`, `definitively establish`, `significantly` (without p-value/test) | `show`, `indicate`, `suggest`, `provide evidence that`; reserve `significant(ly)` strictly for statistical tests with numbers |
| **Significance Hype** | `paves the way for`, `a paradigm shift`, `bridges the gap`, `sheds new light on`, `of paramount importance`, `opens new avenues` | Name the exact gap closed or clinical/experimental step enabled |
| **Superficial `-ing` Tails** | `..., highlighting its crucial role in...` / `..., underscoring the importance of...` | Split into a concrete mechanistic clause or delete if merely restating the main clause |
| **Empty Intensifiers** | `extensive experiments`, `comprehensive analysis`, `a wide range of`, `numerous`, `markedly/remarkably/strikingly/profoundly` (clustered) | State exact counts, models, effect sizes, and p-values from the draft |
| **Copula Avoidance & Wordy Filler** | `serves as`, `acts as a key mediator of` (when overused), `in order to`, `due to the fact that`, `it is worth noting that` | `is`, `mediates`, `to`, `because`, direct statement |
| **Negative Parallelism & Formulaic Openers** | `not only X, but also Y` (repeated), `not merely X, rather Y`, `In recent years, X has attracted increasing attention`, `Despite recent advances,...` | Direct factual opening naming the specific mechanism or unresolved problem |
| **Connector Stacking** | Consecutive sentences opening with `Moreover,`, `Furthermore,`, `Additionally,`, `In particular,` | Vary syntax; use connectors sparingly (at most once per paragraph where logically needed) |

### 3. Legitimate Academic Expressions to Preserve (Do NOT Over-Flag)
Do not mechanically strip standard scholarly discourse markers when used sparingly and backed by evidence:
- Calibrated single-layer hedging: `may`, `might`, `suggests that`, `is associated with`, `consistent with`.
- Standard transitions (when not clustered): `However,`, `In contrast,`, `Taken together,`, `Notably,`, `In conclusion,`.
- Passive voice in `Methods` (`Cells were cultured...`, `Participants with missing records were excluded.`).
- Grant vision language (for NSFC/NIH/NSF proposals): retain ambitious yet feasible significance statements grounded in preliminary data.
