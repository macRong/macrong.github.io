---
layout: post
title: "RAG 挂了引用角标还是会被坑：工程里马上能做的五个改动"
date: 2026-12-30 15:10:00 +0800
tags: [RAG, 引用忠实性, AI搜索, 工程实践]
description: "很多 RAG 演示看着角标齐全，到了业务里却被链接失效、只读摘要、先写答案后贴来源坑了。本文给出五个可直接落地的工程改动、一段可运行的核验小代码，以及背后的实验出处。"
---

做 RAG 或联网问答业务，验收时最容易产生一种安全感：左边一段通顺回答，右边五六个引用角标，点一个链接还能打开网页。于是团队把“引用接入完成”当成“答案可信”来验收。

真正把这套东西推到业务同事手里，问题很快就会露出来。有人点开角标发现跳到了媒体首页；有人把原文读了一遍，发现原文只支持半句话；还有人让 AI 给一个政策条款找依据，模型引了一份 PDF，可你把 PDF 翻到底也没找到那句话——模型在工具里只拿到了搜索框下面那两行摘要，却按全文写成了细节。

这些现象背后是一套有清晰层次的失效结构。想先把实验数据和分母口径看全的同事，可以先读[主序实验室关于引用可达、蕴含、依赖与担保的四层梳理](https://zhuxu.com/insights/cited-is-not-verified)，里面把 14 篇一手论文、审计报告和顶会实验逐条对了原文。我这篇不重复那些数据表，直接从搭系统的人角度出发，写五个这周就能改上去的动作。

## 1. 入库别只存 chunk 文本，顺手记一个 `read_depth`

很多管道的检索日志里只有一段文本和来源 URL，后续生成器根本分不清这段文本是完整正文、PDF 摘要，还是搜索引擎返回的 snippet。分不清，模型就会拿两行摘要的底气去写一整段实验细节。

最小改动是在写入向量库时多存几个字段：

```json
{
  "doc_id": "policy-2026-04-17-a3",
  "url": "https://example.com/original-report",
  "page_title": "Report on procurement rules",
  "published_at": "2026-04-17",
  "chunk_index": 14,
  "read_depth": "fulltext"
}
```

`read_depth` 建议只用四个枚举值：`fulltext`（抓到并解析出正文）、`abstract`（只拿到论文摘要或官方简介）、`snippet`（只有搜索摘要片段）、`unfetched`（URL 找到了但没抓回正文）。检索拼上下文时把这个标签带进 metadata，系统提示里把权限写死：标 `fulltext` 的才允许回答具体数值、样本量和条款细节；`snippet` 只能用于“确有这份材料存在”这类浅层信息。

这里有个容易做反的点：抓取失败的 URL 不要直接从候选集里删掉。删掉了，用户和你复盘时都不知道系统原本搜到过什么。把 `unfetched` 明确展示出来，反而能减少“它明明找到了为什么不说”的误会。

## 2. 让模型先交 `quote`，服务端用子串包含校验，再让它成句

“写完答案顺手补角标”和“事后拿答案去搜段落贴上去”是两兄弟，后者在 ALCE 基准里把 ASQA 的引用召回从 73.6% 拉到 26.7%，而事实正确性几乎没怎么变（40.4% 对 38.3%）。原因是拿成品句去按向量相似度找出处，挑到的是“长得像”的段落，而不是证明这段结论的段落。

落地时把流程倒过来，分两步：

- 第一步让模型只输出结构化证据绑定：`claim`（一句话原子结论）、`doc_id`（来源编号）、`quote`（从该来源逐字复制的连续原句）。这一步还没让用户看正式回答。
- 第二步在服务端做一个几乎零成本的硬校验：把 `quote` 与 `doc_id` 对应的原文做空白归一化，检查它是不是原文的真实子串。不通过就退回重检索，绝不让编出来的“引号句”进入第二步成句。

参考代码很短，只用标准库：

```python
import re

def normalize_ws(text: str) -> str:
    # 压缩所有连续空白；中英文混排不影响子串判断
    return re.sub(r"\s+", " ", text).strip()

def quote_supported_by(quote: str, source_text: str, min_chars: int = 25) -> bool:
    q = normalize_ws(quote)
    s = normalize_ws(source_text)
    # 挡住光秃秃的人名或词组，避免“名字命中即算支持”
    if len(q) < min_chars:
        return False
    return q in s
```

默认 `min_chars = 25` 不是随便拍的。Wallat 等人在 ICTIR 2025 的实验里用的典型短片段——`Carl Weathers`（13 个字符）、`Emperor penguin`（15 个字符）、`The Choice`（10 个字符）——全在 15 个字符以内；它们被引片段整体中位长度才 4 个 token。下限设在 25，人名和短词组会被直接拦下，必须拿完整陈述句来过校验。中文业务如果常引短句，可以把阈值在 16 到 25 之间微调，再补一条“必须含谓语动词”的过滤。

注意这个校验的边界：它证明“这句话确实出自这篇原文”，证明不了“这句话支撑你的结论”。过得了子串校验的 `quote`，还要进下一步核对语气强度。

## 3. 给语气加码加一个便宜的启发式红旗检查

顶会压力测试（EMNLP 2026 Findings 的 ForceBench）里有一组很实用的现象：原文写 `may`，答案写 `will`；原文写 `90%–95%`，答案写 `exactly 93%`；原文限定某类受试者，答案把限定词删了。通用“来源是否支持”提示词在四款模型上排不对这种强弱顺序的比例接近一半，而专门查限定词删除的轻量规则在同一份测试里表现不输通用提示。

线上全量调大模型裁判太贵，可以先跑一个本地规则粗筛，把可疑的句子挑出来进二次复核队列：

```python
import re

SOFT_SOURCE_PATTERNS = [
    r"\bmay\b", r"\bmight\b", r"\bcould\b", r"\bsuggest\w*\b",
    r"\bassociat\w+\b", r"\bcorrelat\w+\b", r"\bin vitro\b", r"\bmice\b",
    r"可能", r"初步", r"提示", r"相关(?!性分析)", r"小鼠", r"体外",
]

STRONG_CLAIM_PATTERNS = [
    r"\bwill\b", r"\bproven\b", r"\bproves?\b", r"\bdefinitely\b",
    r"\bguarantee\w*\b", r"\bcauses?\b", r"\bprevents?\b", r"\bcures?\b",
    r"一定", r"必然", r"已证实", r"保证", r"导致", r"预防", r"治愈", r"所有人",
]

RANGE_PATTERN = re.compile(r"\d+(?:\.\d+)?\s*[%％]?\s*[-–—至~]\s*\d+(?:\.\d+)?")

def force_red_flags(quote: str, claim: str) -> list[str]:
    flags = []
    has_soft_src = any(re.search(p, quote, re.I) for p in SOFT_SOURCE_PATTERNS)
    has_strong_claim = any(re.search(p, claim, re.I) for p in STRONG_CLAIM_PATTERNS)
    if has_soft_src and has_strong_claim:
        flags.append("soft_to_strong_modality")

    # 原文给的是区间，结论改成单一精确百分数
    if RANGE_PATTERN.search(quote) and not RANGE_PATTERN.search(claim):
        if re.findall(r"\d+(?:\.\d+)?\s*[%％]", claim):
            flags.append("range_turned_into_point_value")

    # 原文带年份限定，结论出现“现在/如今/today/currently”但没有同期来源信号
    if re.search(r"\b(19|20)\d{2}\b", quote) and re.search(r"\b(today|currently|now)\b|现在|如今|当前", claim):
        flags.append("temporal_shift_check")
    return flags
```

把丑话说在前面：这个函数是**粗筛，不是裁判**。它看不懂隐含范围，同义词一绕（比如不用“保证”，改说“毫无疑问能”）就会漏，中文“相关”后面排除“相关性分析”也只是挡掉部分误报。所以别拿它一票否决业务内容，让它干两件事最合适：标出需要人看一眼的句子；给自动生成部分做二次改写信号（“把语气降回引文原词，不要超出原文强度”）。

## 4. 评测集里专门造一批“长得像证据的坏来源”

很多团队评测 RAG 引用，只拿正常检索结果算平均 citation precision。这个结果有两个盲区：检索器搜得准的时候模型自然跟着好；一旦检索喂进来高度相关但不含结论的干扰文档，问题才暴露。

花半天就能加一个对抗子集：从你的测试集里抽 50 条已经有正确答案和原文的问题，手动或半自动把答案里的关键实体词（人名、产品名、数值区间）插进 3 篇主题沾边但不含该结论的干扰文档，混进检索上下文。测两个数就够看趋势：

1. 加了干扰后，**完全不受干扰支持的原陈述支持率**掉了多少；
2. 模型把干扰文档编号挂到目标陈述后面的比例有多高。

这比只追单一 citation precision 有用得多——精确率可以被“只给最好抄的两句话挂角标、其余八句不挂”轻松做高，而陈述层面的支持率加干扰测试能立刻把这种策略照出来。

## 5. 前端别把角标做成徽章，做成能扫一眼的原文卡片

不少用户看到 `[1][2][3]` 排在一起，心理反应是“这篇有出处，应该没问题”，然后一个都不点。实验数据也是这么说的：AAAI 2025 一项 303 人的研究里，1 个引用和 5 个引用的信任度没有显著差别；有鼠标查看动作的回答不到 10%。而 CHI 2025 的随机实验发现，挂出来源后愿意继续追问的人明显变少。

既然大多数人不点外链，就别把核查全押在“让用户点进新标签页”上。产品侧改动很实在：鼠标悬停（移动端点击）角标时直接弹一张小卡片，里面放第 2 步已经锁好的 `quote` 高亮、原文前后一句上下文、来源类型标签（原始论文 / 官方文件 / 新闻 / 博客）和 `read_depth` 标签。用户扫一眼原句和限定词要十秒，比开五个标签页容易得多。

---

五个改动加起来，核心思路只有一条：不要把引用当成装饰在句尾的信用图标，要把它当成一条可以被程序检查、被人扫一眼的“原句到命题”的证据链。

更完整的一手数据核对——包括 Tow Center 1,600 次查询的分产品错误率、事后合理化实验里 12% / 57% / 55% 三组条件的差别、2026 年 12 月新出的受控文本扣留实验，以及面对一堆引用角标时普通读者怎么做 60 秒与 10 分钟核查——我都核对过一遍，收录在[《被引用不等于被证实：AI 搜索与 RAG 的引用失真、事后合理化与核验方法》](https://zhuxu.com/insights/cited-is-not-verified)（英文版在 [Cited Is Not Verified](https://zhuxu.com/en/insights/cited-is-not-verified)）。做架构评审或准备内部汇报时，可以直接拿里面的对照表当引用清单。
