# Lobsters 发帖文案

**Lobsters 需要邀请码，用户极度反感营销。但一旦被接受，影响力极高。**

---

## 铁律

| 规则 | 说明 |
|---|---|
| **必须有邀请码** | 找熟人，或在 IRC 上要 |
| **标题即全部** | Lobsters 没有正文摘要，标题决定一切 |
| **不发"我们成立了一个组织"** | 秒沉 |
| **可以发数据、工具、深度讨论** | 这些会被认真读 |
| **评论区必须本人参与** | 且必须承认自己不确定的地方 |

---

## 版本 1：工具

**标题**：
> What 40 commercial models actually disclose about training data (mostly: nothing)

**链接**：`https://.../audit`

**首条评论（自己发，Lobsters 惯例）**：

```
Built this after realising I had no idea whether my own repos were in The Stack.

Limits, up front: it only sees public corpora, matching is path/name based so there will be false negatives, and "not found" definitely doesn't mean "not in there."

It's a floor, not a ceiling. But a floor is more than anyone had last year.

Stack: DuckDB over a Parquet index, Next.js front, $5 VPS.

Happy to hear where the matching logic is wrong — I know it is.
```

---

## 版本 2：讨论

**标题**：
> Does MIT's attribution clause survive training?

**链接**：指向仓库里的 `docs/05-theory.zh.md` 英译版，或单独写一篇短文。

**首条评论**：

```
The clause: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software."

If weights aren't a copy or substantial portion, the condition evaporates — which downgrades MIT to public domain at the weights layer.

Doe v. GitHub mostly sidestepped this (decided on §1202(b) DMCA grounds), so we don't actually have an answer.

Two readings I can see:

1. **Weights are not copies.** Then every OSS licence loses its attribution requirement the moment it's trained on. "Open source" now means something different than it did in 2018.
2. **Weights are derivative.** Then basically every model is in violation of basically every licence, which is absurd on its face but at least coherent.

Neither is satisfying. Curious whether there's a third reading I'm missing.
```

---

## 评论区应对

Lobsters 的用户会**真的读代码和法条**。准备好：

**问："Have you read the actual §1202(b) holding?"**

> Partially. My understanding is the court required "identical" copies for the DMCA claim, which weights clearly aren't. But I'm not confident this generalises beyond the N.D. Cal. — happy to be corrected.

**问："This is a licence problem, not an AI problem."**

> Agreed, largely. The AI part is just what made the licence problem suddenly matter at scale.

**问："Why an organisation instead of just a licence?"**

> Because individual creators have no bargaining power against a model trainer. A licence needs a counterparty who can negotiate. That's the only reason the org exists.

---

## 注意

**Lobsters 最恨"activism with a landing page"。** 所以：
- 链接指向**内容**，不指向**首页**
- 首条评论必须**承认局限**
- 不要出现"join us"、"sign up"、"our movement"

---

## 记一笔

Lobsters 的评论质量是全站最高的。**把最有价值的三条反对意见抄进 `docs/08-faq.zh.md`**——这是最好的改进材料。
