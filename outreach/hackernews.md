# Hacker News 发帖文案

**HN 最挑，也最值。放最后发，前面有热度了才发得动。**

---

## 铁律

| 规则 | 说明 |
|---|---|
| **不提"党"** | 一提党就被当政治帖沉底 |
| **不发宣言** | HN 只吃「工具」和「数据」 |
| **标题不带形容词** | "I audited 40 models" 而不是 "Shocking audit of 40 models" |
| **正文短** | 3–5 段，超过一屏没人读 |
| **必须作者本人在评论区** | HN 的评论区比正文重要 |
| **周中上午发**（美东 8–10 点） | 周二/周三最佳 |
| **不要 ask for upvotes** | 会被抓 |

---

## 版本 A：Show HN（推荐首发）

**标题**：
> Show HN: Check whether your GitHub repos are in public AI training sets

**正文**：

```
Built this because I wanted to know for my own repos.

It checks GitHub handles and repo names against a few public training corpora (The Stack, and a couple of Common Crawl snapshots), and reports matches with evidence links.

Caveats, because they matter:
- It only sees *public* corpora. Most commercial training sets aren't public, so "not found" doesn't mean "not in there."
- Matching is name/path based, not semantic. False negatives are likely.
- It's a floor, not a ceiling.

Stack: Next.js + a DuckDB file over the corpora indexes. Runs on a $5 VPS.

Still needs: better fuzzy matching, image corpora, and an opt-out registry that actually means something.

Repo: [link]
```

**为什么这个能上首页**：它是一个**真工具**，有明确的局限（HN 喜欢承认局限的人），有技术栈，最后给出"还缺什么"（邀请贡献）。

---

## 版本 B：数据帖

**标题**：
> 31 of 40 commercial AI models disclose nothing usable about training data

**正文**：

```
Scored 40 commercial models against the EU AI Act Art. 53 "sufficiently detailed summary" requirement.

Scoring rubric (5 dimensions, 1 point each):
1. Names source categories
2. Names specific datasets
3. Gives crawl/collection dates
4. Gives licence types per source
5. Enables a rights holder to verify inclusion of a specific work

Results:
- 0/40 scored 5
- 9/40 scored 1–2
- 31/40 scored 0

The gap between 4 and 5 is the interesting one. "We used Common Crawl, 2019–2023, mixed licences" is a perfect 4 — fully compliant. And you still can't tell whether *your* page is in it. That's disclosure as compliance theatre.

Sheet + methodology: [link]

Open question for HN: is per-work verifiability even technically achievable, or is "category-level disclosure" the realistic ceiling?

(Note: this is not "am I in the training set" homework for individuals. The whole argument is that the burden should sit with the model provider, not the rights holder.)
```

---

## 版本 C：讨论帖（最容易上首页，也最容易吵）

**标题**：
> Ask HN: If training on public code is fair use, why does MIT still say "include this notice"?

**正文**：

```
Genuine question, not a rhetorical one.

MIT: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software."

If model weights are not a "copy or substantial portion," then MIT's one condition evaporates at the weights layer. Which means every OSS licence — MIT, Apache, GPL — is effectively downgraded to "public domain" the moment it enters a training set.

Is that the intended reading? Because if it is, "open source" now means something different than it did in 2018, and nobody updated the definition.

Doe v. GitHub went this way (mostly on §1202(b) DMCA grounds). Curious whether people think that's correct, or correct-but-unfortunate.
```

**注意**：这是**最可能被喷**的一版，但也是**最可能上首页**的一版。HN 喜欢一个真诚的、有具体条文的问题。

---

## 评论区应对（HN 最凶，提前准备）

**问："This is just copyright maximalism."**

> I'd accept that if the ask were "stop training." The ask is "pay for training." Different thing.

**问："The models aren't storing your code, they're learning patterns."**

> Agreed. That's exactly why the existing licence framework doesn't reach it — and why a new one (statutory licence) is needed rather than stretching "copying."

**问："How would you even measure who contributed what?"**

> Same way music does it: sampling, statistical attribution, and a negotiated blanket rate instead of per-work precision. It's imperfect and it's been running for a century.

**问："You posted it publicly. Deal with it."**

> "Publicly readable" and "freely trainable" used to be different things. The whole point is that they've been merged without anyone voting on it.

**问："What's the organisation behind this?"**

> [One line, no ideology.] A group of writers and devs maintaining the disclosure audit. Charter's in the repo if you want the boring details.

---

## 如果被沉底了

**不要重发。** 换个标题重发会被 ban。

等 4–6 周，换成版本 B 或 C 再发一次。**HN 允许同一个项目多次出现，但必须内容不同。**

---

## 记一笔

发完在 `outreach/log.md` 记录，特别记下**HN 评论里最有价值的三条反驳**——那是改进纲领的最好材料。
