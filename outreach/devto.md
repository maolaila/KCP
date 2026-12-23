# DEV.to 发帖文案

**DEV 比 Reddit 温和，比 HN 友好。适合放长文、放教程体。**

---

## 规则

| 规则 | 说明 |
|---|---|
| 标签最多 4 个 | 多了会被降权 |
| 正文用 `##` 分节 | DEV 的排版吃标题 |
| 开头 2 行必须抓住人 | DEV 有「阅读时长」显示，太长的没人点 |
| 结尾放一个 `#discuss` 问题 | 提高互动 |
| 可放 canonical link | 若同时发在自己博客 |

---

## 版本 1：技术+叙事混合（推荐）

**标题**：
> I Audited 40 AI Models for Training Data Disclosure. 31 Disclose Nothing Usable.

**标签**：`ai` `opensource` `copyright` `data`

**正文**：

```markdown
I'm a backend dev, 15 years. Last year I got laid off and blamed the economy. Then I found my own blog posts paraphrased in a model's output.

So I did what a dev does: I built a spreadsheet and started auditing.

## What I checked

40 commercial models — text, image, and code. Scored each against the EU AI Act Art. 53 requirement for a "sufficiently detailed summary" of training data.

Five dimensions, one point each:

1. Names source categories
2. Names specific datasets
3. Gives crawl/collection dates
4. Gives licence types per source
5. Lets a rights holder verify a specific work is included

## Results

| Score | Count |
|---|---|
| 5/5 | 0 |
| 3–4 | 4 |
| 1–2 | 5 |
| 0 | 31 |

**Zero models let you check whether your own work is in there.**

## The interesting gap

The jump from 4 to 5 is where the whole thing breaks.

A model can say "we trained on Common Crawl, 2019–2023, mixed licences" — that's a perfect 4. Fully compliant. And you still can't tell whether *your* page is in it.

That's disclosure as compliance theatre.

## Why this matters for devs specifically

Your MIT-licensed code says: "The above copyright notice shall be included in all copies or substantial portions of the Software."

If weights aren't a "copy," that condition evaporates. Which means every OSS licence is effectively downgraded to public domain at the weights layer.

Nobody voted on that. It just happened.

## What I'm doing about it

Not smashing machines. Collecting signatures for a statutory licence proposal — training stays legal, but paid, with rates set by collective bargaining. Same structure as music licensing. Not abolition, pricing.

The sheet and the checker are open:

- Sheet: [link]
- Checker: [link]
- Charter: [link]

## #discuss

For people who've thought about this harder than me: **is per-work verifiability technically achievable at all, or is category-level disclosure the realistic ceiling?**

I genuinely don't know. I lean toward "not achievable directly, but achievable statistically" — like music sampling. Curious what others think.
```

---

## 版本 2：纯技术（给不想听故事的读者）

**标题**：
> Building a Training-Data Checker with DuckDB and The Stack

**标签**：`duckdb` `opensource` `ai` `tutorial`

**正文**：

```markdown
A short write-up of how the "am I in the training set" checker works, because a few people asked.

## The problem

Public training corpora are huge (The Stack is ~3TB compressed), and you want to answer "is this GitHub handle in here" in under a second.

## The approach

1. Build a Parquet index of `(repo_owner, repo_name, file_path)` from The Stack's metadata — no file contents, just paths. That's ~200MB.
2. Load into DuckDB.
3. Query with a normalised handle, plus fuzzy variants.

```sql
SELECT repo_owner, repo_name, count(*) AS files
FROM stack_index
WHERE lower(repo_owner) = lower(?)
GROUP BY 1, 2
ORDER BY files DESC
LIMIT 50;
```

4. Serve via a tiny Next.js API route. DuckDB reads the file directly, no server.

## What it gets wrong

- **False negatives**: only sees public corpora. Commercial sets are invisible.
- **Fuzzy matching is hard**: `foo-bar` vs `foobar` vs `FooBar`.
- **Images**: currently text/code only.

## Why bother

Because **"I can't prove it"** is currently the strongest argument the other side has. The answer isn't for individuals to prove it harder — it's to reverse the burden: **disclosure should be their obligation.**

Repo: [link]

PRs welcome, especially on fuzzy matching.
```

---

## 评论区应对

DEV 的评论比 HN 温和，但有一个 DEV 特有的问题：

**问："Is this a political project?"**

> It's a licensing proposal. "Political" usually means "about who gets to decide." In that sense, yes — but the ask is a contract term, not a revolution.

**问："How do I join?"**

> Sign the oath (it's a text file, takes 30 seconds): [link]. No dues, no meetings unless you want them.

---

## 记一笔

DEV 的流量比 Reddit 小，但**留存率高**——DEV 读者更可能真的去点链接、真的去签。

记录时特别注意：DEV 的「点进率」通常 3–5%，远高于 Reddit 的 1%。
