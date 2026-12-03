---
id: n-question-rationality-in-games
title: ""
type: question
category: game-theory
date: ""
status: todo
label: rationality in games
---

# How do we model the assumption that others are rational?

## How this question is formed

- In real life, when we have to anticipate the other side （当虑敌情）, how do we model the assumption that others are rational? In games, who do we call "the stupid person" — and how *rational*?
- 在我心脏难受时，因为害怕卡被盗刷，没有咨询网络医生，我自己觉得奇怪，因为我很怕死。
- Strategies in games are solved by eliminating actions that players will **NEVER** play (strict dominance, IESDS).
- Formalizing the process of deciding what is rational / irrational.
- Is rationality a common knowledge in games?
- Is rationality relative to the people around you?
- Is rationality constantly updated according to historical background?
- Is rationality lonely and private?
- In game theory, Best Response is a central concept to rationality: $s_i \in S_i$ is a best response to $s_{-i} \in S_{-i}$ if $v_i(s_i, s_{-i}) \geq v_i(s'_i, s_{-i})$ for all $s'_i \in S_i$.
- Rationality in the GT framework moves from a lonely, individual process (Best Response) to a dynamic, interactive one (Strategic Voting, Equilibrium Finding, Minority Game).
- Finding a Nash Equilibrium is NP-hard — and PPAD-hard — so humans don't compute in real time; humans use heuristics and approximations. Bounded rationality is not just a limitation, it's a necessity.
- This question meets [[n-question-what-is-normal]] at convention: what counts as rational, like what counts as normal, turns on shared beliefs about what others will do.

## Notes

### The Battle of Sociopaths

> "为什么你会相信这种东西?" — 你说
> "你为什么会这样想, 你才有病吧。" — 我说
> "是你有病吧。" — 过了很久, 他说
> "是哦, 可能是我有病。" — 我突然缓过来
> "不是, 你们都有病。" — 他说
> "如果我们都有病, 那你才是 sociopath。" — 我说
> "哦是哦。" — 他回答
>
> 所有人都不知道对方在想, 甚至不知道大部分人在想什么。然后大家笑了。

### Pride of lions — notes on Hayek, *The Road to Serfdom* （通往奴役之路）

- Ch. 4 — 計劃會彰顯專家們的價值體系；民主是相信三個臭皮匠抵過諸葛亮；The Rule of Law > The Rule of Man ("The good king").
- Ch. 5 — 社會目標不過是共同目標，將忽略個人的終極目標。
- Ch. 6 — 我們的現有道德體系不夠完備。

### Game Theory (Ch5)

- Some games (e.g. Battle of Sexes) + social norms / historical beliefs = a Nash Equilibrium exists.
- The Stag-Hunt Game & the norm of behavior. (Related reading: [Big Push, Murphy–Shleifer–Vishny](https://scholar.harvard.edu/files/shleifer/files/indust_big_push.pdf))

### Strategic Voting

- Voting can be dependent on "their beliefs and reasoning about how the rest of the electorate will vote" (Engle & Morsky, *The dynamics of strategic voting*, 2024).
- Updating beliefs in the strategic voting paper. See [[n-reading-strategic-voting]].

### The Minority Game

- Deductive reasoning (which is commonly applied) doesn't account that people actually look at the feedback and learn from them, and do the next action; the method is based on historical data (the last m outcomes).
- Analytical techniques work in the Minority Game partly due to fixed rules — real life has no fixed strategy spaces. Using the same space of strategies doesn't model real-life well.
- The virtue of the Minority Game: minority rule + agents' heterogeneity.
- Stable states, [Lyapunov function](https://en.wikipedia.org/wiki/Lyapunov_function); [bounded rationality](https://en.wikipedia.org/wiki/Bounded_rationality). (PDF was attached in Notion: 0402651.pdf.)

### Convention

- David Lewis, *Convention* (2002, Wiley-Blackwell). Coordination games.
- "Now that replication is not an interaction process in which one person works out the consequences of his beliefs about the world — include other people who are working out the consequences of their beliefs in (including) their belief in other people who…" (p.32)
- "…by Agreement. If the agents can communicate (without excessive cost) they can ensure a common understanding of their problem by discussing it. They can choose a coordination equilibrium…" (p.33)
- Thomas Schelling (p.36): in a novel coordination problem, sophisticated participants can pick out the salience equilibrium. In a familiar coordination problem without communication, the source of mutual expectations is precedent: acquaintance with past solved instances of their present coordination problem. → Convention.
- "The only advantage of following the precise mix suggested by equilibrium is that it motivates the other player to do the same." (p.31, *Algorithmic Game Theory*, CMU)
- 《西西弗神話》中，Camus 首先強調一種推理法和抒情式表達的平衡，在自殺這個寓於悲愴情緒的主題中的重要性。這種讓位於辯證法的態度就來源於常識。
- DRP mindmap (11-14-25): Rationality → Best Response → The Norm of Behavior. Rationality & common knowledge. Cooperation game / "convention". Modeling conventions? Updating beliefs.
