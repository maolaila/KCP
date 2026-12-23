# Reddit 发帖文案

**Reddit 是最容易被 ban、也最容易引爆的平台。**

---

## 发帖前必做（否则必删）

| 检查项 | 说明 |
|---|---|
| **账号年龄** | 新号（< 30 天）发推广帖 = 秒删 |
| **karma** | 目标 sub 通常要求 50–100 karma |
| **读过 sidebar** | 搜 `self-promotion`、`rules` |
| **不是第一次发帖** | 先在目标 sub 认真回 5–10 个评论 |
| **不贴链接在标题** | 链接放正文或第一条评论 |
| **正文不写"join us"** | 写"this is what I found" |

---

## 版本 1 ｜ r/translators

**标题**：
> I checked 40 AI models for translation training data. 31 of them disclose nothing.

**正文**：

```
I'm a freelance JP→EN translator, 11 years. Last year my per-character rate dropped 38%.

So I did what I should have done two years ago: I actually read the training data disclosures.

40 commercial models. 31 disclose nothing usable — no source list, no crawl dates, no licence types. 9 disclose partially. Zero disclose in a way that lets a translator check whether their own work is in there.

Here's the sheet: [link]

Two things I learned that surprised me:

1. It's not that they hide it. It's that "publicly available data" is treated as a single category, so a 1998 Jp→En corpus and your 2024 client delivery are the same thing to them.

2. The opt-out mechanisms that exist are per-crawl, not per-work. You can tell Common Crawl to exclude your domain. You cannot tell a model "remove my translations."

I'm not asking anyone to sign anything. Just — look at the sheet, and notice the gap between "we disclose our sources" and "you can find your own work."

(Disclosure: I help maintain this list. It's CC BY-SA, corrections welcome.)
```

**为什么这样写**：开头给身份和数字，中间给两个"我原来不知道"的发现，结尾不要求任何行动。Reddit 最恨"要求你行动"。

> **注意**：结尾不要写「check the sheet, see if your language pair is in there」——
> 那会让人以为自己得先自证。改成「看披露和可查证之间的那道坎」，
> 主语从「你」变成「他们」。

---

## 版本 2 ｜ r/freelance

**标题**：
> My rate dropped 38% in 18 months. I finally worked out where the money went.

**正文**：

```
Freelance translator, 11 years, JP→EN.

2023: ¥18/character. 2026: ¥11. Same clients. Better quality (I'd argue).

For a long time I assumed it was market saturation — too many new freelancers, too many agencies racing to the bottom.

Then a client sent me a machine-translated draft to "review" and I recognised my own phrasing in it. Not my words. My *phrasing*. Sentence rhythm. The way I break a long Japanese clause into two English ones.

Turns out I'd been training my replacement for free since 2016, in public forums and on my own blog.

I'm not anti-AI. I use it for first drafts now.

But here's the thing nobody told me: the model that ate my rate was trained on text that people like me gave away, believing it was a conversation.

If you write publicly — blog, forum, Q&A — you're almost certainly in a training set. You don't need to prove it. They do.

Not selling anything. Just thought this sub would want to know where the money went.
```

---

## 版本 3 ｜ r/programming

**标题**：
> In 2019 I answered 400 questions on Stack Overflow for free. In 2024 those answers were licensed to OpenAI. I got $0.

**正文**：

```
Not a complaint about SO's business model — they have every right to license their corpus.

The complaint is the asymmetry: my answers were given under CC BY-SA, which requires attribution and share-alike. When the corpus is licensed to a model trainer, neither survives. No attribution in the output. No share-alike in the weights.

So the licence terms that made the commons work are exactly the terms that get erased.

I don't have a solution. I have a spreadsheet of 40 models and what they disclose: [link]

Curious what this sub thinks — is "training is not copying" a coherent legal position, or is it just the current default because nobody's litigated it properly outside the US?

(Doe v. GitHub went the other way, but that was mostly about §1202(b) DMCA, not fair use.)
```

**注意**：r/programming 喜欢技术性讨论，**给一个真的问题**去问他们，别只给结论。

---

## 版本 4 ｜ r/japanlife（在日外国人）

**标题**：
> Article 30-4 of the Japanese Copyright Act means your blog posts have been free training data for years

**正文**：

```
For anyone writing/creating in Japan and wondering why the AI situation feels worse here than back home:

著作権法第30条の4 (Art. 30-4), effective 2019, allows use of copyrighted works for "information analysis" without authorisation, as long as it's not for "enjoying" the work. In practice: AI training is basically unregulated.

This is why Japanese creators are among the most thoroughly trained-on in the world — and why the domestic debate is only now starting.

Currently under review. If you're in Japan and you create anything, this is the one piece of legislation that actually matters to you.

Background (JP): [link]
The English summary most people share: [link]
```

---

## 版本 5 ｜ r/artificial（AI 圈）

**标题**：
> 31 of 40 commercial models disclose nothing about training data. Here's the audit.

**正文**：

```
Ran a disclosure audit across 40 commercial models (text + image + code), scoring against the EU AI Act Art. 53 "sufficiently detailed summary" template.

Results:
- 0 / 40 disclose in a form that lets a rights holder verify inclusion of a specific work
- 9 / 40 disclose source *categories* only ("public web data", "licensed corpora")
- 31 / 40 disclose nothing usable

Methodology and raw sheet: [link]

Genuinely curious whether people think Art. 53 is enforceable at this granularity, or whether "sufficiently detailed" will end up meaning "a paragraph of categories."
```

**这是最"安全"的一版**——纯数据、纯方法、以一个真诚的问题结尾。适合作为 AI 圈的第一发。

---

## 版本 6 ｜ r/opensource

**标题**：
> Copilot was trained on your MIT-licensed code. MIT requires attribution. The weights have none.

**正文**：

```
MIT says: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software."

Question: are model weights a "copy or substantial portion"?

Doe v. GitHub said mostly no (and mostly on DMCA §1202(b) grounds, not licence breach).

So: MIT gave your code away for free, on one condition. The condition didn't survive training. And the licence that was supposed to protect the commons ended up feeding the enclosure.

You don't have to prove your code is in there. That's their disclosure obligation, not your homework. But if you want to see what 40 models actually disclose: [link]

Not asking for anything. Just think OSS maintainers should know the terms they agreed to are, in practice, unenforceable at the weights layer.
```

---

## 万能回复模板（有人来吵的时候）

**问："So you want to be paid for something you posted publicly?"**

> Publicly readable ≠ freely trainable. A library is publicly readable. Photocopying the whole library and selling the copies is still a business.

**问："AI is just learning like a human."**

> A human who reads my blog doesn't then undercut my rate by 38% while claiming they never read it.

**问："This is just luddism."**

> Luddites broke machines. I'm asking for a licence fee. Very different level of ambition.

**问："You can't prove my work is in the model."**

> Correct — that's the point. Disclosure is the ask. Right now the burden is on me to prove inclusion in a black box. It should be on them to disclose.

**问："What's your actual proposal?"**

> Statutory licence + collective bargaining. Training stays legal, but paid. Rates set by negotiation, like music licensing. Not abolition — pricing.

**问："Where can I see the numbers for my country?"**

> We keep one story per country, each built around a single verifiable figure:
> Spain 98.7% (rent ÷ young salary) · Japan 127.5→114.1 (relative wage of 45–49) · Germany 34% (under-25 fixed-term) · Korea 46.0% (youth non-regular) · US 5.7% vs 4.1% (recent grads vs all) · China 12.7M grads / 127 days · France 19.1% (youth CDD) · Brazil R$2,459 · Russia 8.3% vs 2.2% · Italy 49.9% (under-25 fixed-term).
> Index: [link]

---

## 发完之后

1. **48 小时内回每一条评论**（哪怕只回一个 emoji）
2. 在 `outreach/log.md` 记一笔
3. **不要在同一天发第二个 sub**
4. 有人问细节 → 引导到对应的**国家专题**，不引导到"来加入我们"

> **一条重要变化**：
> 以前是「引导到仓库首页」。现在**引导到那个国家的专题**。
> 因为每个人只会关心自己国家的那个数字。
> 把他引到首页 = 让他自己找 = 他走了。
