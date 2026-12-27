---
id: n-study-ellison-io
title: "Ellison IO Lecture Notes"
type: note
category: self-study
kind: notes
date: ""
status: ""
authors: ""
year: ""
venue: ""
url: ""
label: ""
---

# Ellison IO Lecture Notes

## Contents

- [Single Product Monopoly Pricing](#single-product-monopoly-pricing)
- [Monopoly and Product Quality](#monopoly-and-product-quality)
- [Multiple Product Monopoly Pricing](#multiple-product-monopoly-pricing)
- [Durable Goods Monopoly](#durable-goods-monopoly)
- [Information Design](#information-design)
- [History of IO](#history-of-io)
- [Empirical IO](#empirical-io)

Self-study notes. L01: Monopoly Pricing & Durable Goods, I — Glenn Ellison.

## Single Product Monopoly Pricing

$$\max_{x} P(x)x - C(x)$$

FOC:

$$\underbrace{P(x) + P'(x) \cdot x}_{MR} - C'(x) = 0$$

$$\Rightarrow \frac{P(x) - C'(x)}{P(x)} = -\frac{1}{\varepsilon}$$

where $\varepsilon$ is the price elasticity of demand at $p$, $\varepsilon = \frac{dx}{dp} \cdot \frac{p}{x}$.

**Lerner Index:** $\frac{P(x) - C'(x)}{P(x)}$ — the % of the product's price that is marked up above its marginal cost of production. A firm's ability to charge prices higher than what it costs to produce an additional unit without losing all its customers.

1) Never $|\varepsilon| < 1$: if $|\varepsilon| < 1$, then $-1/\varepsilon > 1$, but $(P - MC)/P$ will never exceed 1.

2) $\varepsilon = -100$, $|\varepsilon|$ big $\Rightarrow -1/\varepsilon = 1/100 \Rightarrow P \approx MC$.

## Monopoly and Product Quality

Quality $s \in \mathbb{R}$. Cost: $C(q, s) = q \cdot C(s)$.

Consumer preference $\theta \sim U[0, 1]$ (uniformly distributed).

If the firm sells $q$ units, it will sell to consumers with $\theta \in [1-q, 1]$. The indifferent consumer has $\theta = 1 - q$, for whom $p = v(s, 1-q)$.

Monopolist's problem:

$$\max_{q, s} q[v(s, 1-q) - C(s)]$$

FOC (with respect to quality):

$$\frac{\partial v}{\partial s}(s^m, 1-q^m) = \frac{\partial C}{\partial s}(s^m)$$

The effect of marginal cost spent is the benefit to the *marginal consumer*.

Social planner's problem:

$$\max_{q, s} \int_{1-q}^{1} (v(s, \theta) - C(s)) \, d\theta$$

FOC:

$$\frac{1}{q}\int_{1-q}^{1} \frac{\partial v}{\partial s}(s, \theta) \, d\theta = \frac{\partial C}{\partial s}(s)$$

The effect is the benefit to the *average consumer*.

## Multiple Product Monopoly Pricing

Demands $x_1(p_1, p_2)$, $x_2(p_1, p_2)$. Cost: $C(x_1, x_2) = c_1 x_1 + c_2 x_2$.

Monopolist's problem:

$$\max_{p_1, p_2} (p_1 - c_1)x_1(p_1, p_2) + (p_2 - c_2)x_2(p_1, p_2)$$

FOC:

$$(p_i - c_i)\frac{\partial x_i}{\partial p_i} + x_i(p_1, p_2) + (p_j - c_j)\frac{\partial x_j}{\partial p_i} = 0$$

Dividing by $\partial x_i / \partial p_i$:

$$(p_i - c_i) + \frac{x_i(p_1, p_2)}{\partial x_i / \partial p_i} + (p_j - c_j)\frac{\partial x_j / \partial p_i}{\partial x_i / \partial p_i} = 0$$

Markup formula:

$$\frac{p_i - c_i}{p_i} = -\frac{1}{\varepsilon_{ii}} - \frac{p_j - c_j}{p_i \cdot \partial x_i / \partial p_i} \cdot \frac{\partial x_j}{\partial p_i}$$

with $(p_j - c_j) > 0$, and $\partial x_j / \partial p_i > 0$ for substitutes, $< 0$ for complements.

Example noted on the page: newspapers and ads — ① the newspaper sells more; ② the ads are largely profitable.

## Durable Goods Monopoly

Two-period. $\theta \in [0, 1] \sim F(\theta)$.

Utility: $u = 2\theta - p_1$ if buy at $t = 1$; $u = \theta - p_2$ if buy at $t = 2$.

Cutoffs: types $\theta < \hat\theta_2$ don't buy; $\hat\theta_2 \le \theta < \hat\theta_1$ buy at $t = 2$; $\theta \ge \hat\theta_1$ buy at $t = 1$.

$p_2 = \hat\theta_2$. The marginal $t = 1$ buyer is indifferent between buying at $t = 1$ and waiting:

$$2\hat\theta_1 - p_1 = \hat\theta_1 - p_2 \Rightarrow p_1 = \hat\theta_1 + p_2 = \hat\theta_1 + \hat\theta_2$$

Monopolist's problem:

$$\max_{\hat\theta_2 \le \hat\theta_1} \Pi(\hat\theta_1, \hat\theta_2)$$

$$\Pi = (\hat\theta_1 + \hat\theta_2 - c)[1 - F(\hat\theta_1)] + (\hat\theta_2 - c)[F(\hat\theta_1) - F(\hat\theta_2)] = \hat\theta_1[1 - F(\hat\theta_1)] + (\hat\theta_2 - c)[1 - F(\hat\theta_2)]$$

$\Rightarrow$ Two separate monopoly pricing problems: one with $c_1 = 0$, one with $c_2 = c > 0$.

Since $c_1 (= 0) < c_2 (> 0) \Rightarrow MC_1 < MC_2$. With the price lower, the monopolist will dig deeper in the valuation (type) $\Rightarrow \hat\theta_1 < \hat\theta_2$. But $\hat\theta_1 \ge \hat\theta_2$ is given earlier, so $\hat\theta_1 = \hat\theta_2 \Rightarrow$ the monopoly only sells at $t = 1$.

- The Rental Model
- Commitment Problem
- Coase Conjecture

## Information Design

L2 cont. Roesler & Szentes (2017).

Denote:

- $v \in [0, 18]$ be buyer's valuation w/ prior $F$
- $p \geq 0$ be price
- $\sigma$ be signal, $s \sim \sigma(\cdot|v)$
- $\pi(p, G)$ be seller profit
- $CS(p, G)$ be consumer surplus

**Claim:** Partial info can raise both buyer surplus and seller profit compared to full disclosure.

**Example:** $v \sim U[0, 18]$, $c = 6$. Signal:

$$s = \begin{cases} L & \text{if } v \in [0, 6] \\ M & \text{if } v \in [6, 14] \\ H & \text{if } v \in [14, 18] \end{cases}$$

Bayesian updating: $E(v|L) = 3$, $E(v|M) = 10$, $E(v|H) = 16$.

$p^m = 10$, $q^m = \frac{2}{3}$.

$$\pi = \frac{2}{3} \cdot (10-6) = \frac{8}{3}, \quad CS = \frac{2}{9} \cdot (16-10) = \frac{4}{3}$$

$(CS, \pi)$: no info $(0, 3)$, partial info $(\frac{4}{3}, \frac{8}{3})$, full info $(1, 2)$.

**Roesler & Szentes (2017):** let buyers decide — which signal distribution $G(s)$ max $CS$?

Step 1: let $g(s)$ be the PDF: $g(s) = \frac{\underline{s}}{s^2}$ on $[\underline{s}, \bar{s}]$, with an atom at $\underline{s}$.

![Density g(s)](img/io-l2-density.svg =24%) ![Buyer valuation CDF G(s)](img/io-l2-cdf.svg =24%) ![Flat profit curve](img/io-l2-flat-profit.svg =24%) ![Surplus frontier](img/io-l2-frontier.svg =24%)

Demand dropping this steeply after $\underline{s}$ is what makes the monopolist indifferent between charging $\underline{s}$ and any higher price in $[\underline{s}, \bar{s}]$.

$$\forall p \in [\underline{s}, \bar{s}], \quad \text{demand} = 1 - G(p) = \frac{\underline{s}}{p}, \quad \text{so } \pi(p) = p \cdot \frac{\underline{s}}{p} = \underline{s}$$

Profit is flat in $p$.

Step 2: no arbitrary $G \in G_{\underline{s}, \bar{s}}$ beats it — mean-preserving spread (CDF diagram; ticks $\bar{\pi}$ (= $\underline{s}$) and $\underline{s}_{max}$).

Zero DWL frontier: the line from $(\pi = \mu, CS = 0)$ down to $(\mu - \underline{s}, \underline{s})$ — the buyer-optimal point.

## History of IO

- Before 1960s: case studies
- 60s ~ 70s: Structure-Conduct-Performance
- 70s ~ 80s: The NEIO Revolution

## Empirical IO

Chevalier-Goolsbee as an example.

- Motivations
  - insights on theoretical model (durable goods model)
  - Policy commenting (why are textbooks so expensive)
- Good traits
  - industry-specific & theoretical question of interest
  - simplicity of business model
  - $\Rightarrow$ easy data collection
- Steps
  - utility function + errors $\rightarrow$ derive demand curves
  - estimate using data
