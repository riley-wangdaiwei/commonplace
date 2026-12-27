---
id: n-study-networks
title: "Networks Lecture Notes"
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

# Networks Lecture Notes

## Contents

- [L1: Networks as Graphs](#l1-networks-as-graphs)
- [Granovetter (1973): The Strength of Weak Ties](#granovetter-1973-the-strength-of-weak-ties)

Self-study notes. L1: Networks as Graphs.

## L1: Networks as Graphs

Social and economic networks:
- graph theory (physical modeling of network structure)
- game theory (strategic modeling of interactive behavior)

- directed or undirected
- weighted or unweighted
- $G = (N, E)$ (nodes, edges)
- $i \in N$ if $i$ is a node
- $(i, j) \in E$ if there's a link from $i$ to $j$
- undirected graph: $(i, j) \in E$ iff $(j, i) \in E$

The adjacency matrix:
- $g_{ij} = 1$ if $(i, j) \in E$, and $g_{ij} = 0$ otherwise
- $g = (g_{ij})_{(i,j) \in N \times N}$
- weighted graph: $g_{ij} > 0$

## Granovetter (1973): The Strength of Weak Ties

Want to show: $P(R \mid (i,j) \in E') < P(R \mid (i,j) \in E \setminus E')$, where $R$ = finding a job, which is iff:
- $(j, k) \in E'$, $E'$ is close friends
- $(i, k) \notin E$, $E$ is acquaintance

That's,
$$P(R \mid (i,j) \in E') = P((j,k) \in E' \cap (i,k) \notin E \mid (i,j) \in E')$$

Split it into two sequential pieces:
$$P((j,k) \in E' \cap (i,k) \notin E \mid (i,j) \in E') = \underbrace{P((j,k) \in E' \mid (i,j) \in E')}_{\text{first factor}} \times \underbrace{P((i,k) \notin E \mid (i,j) \in E' \cap (j,k) \in E')}_{\text{second factor}}$$

Assume that
$$P((j,k) \in E' \mid (i,j) \in E') = P((j,k) \in E' \mid (i,j) \in E \setminus E')$$
so the first factor are the same for the 2 circumstances.

By probabilistic triadic closure,
$$P((i,k) \in E \mid (i,j) \in E' \cap (j,k) \in E') > P((i,k) \in E \mid (i,j) \in E \setminus E' \cap (j,k) \in E')$$
(intuitively, if $i, j$ and $j, k$ are close, it's more likely that $i, k$ know each other.)

Flipping to the complement we get:
$$P((i,k) \notin E \mid (i,j) \in E' \cap (j,k) \in E') < P((i,k) \notin E \mid (i,j) \in E \setminus E' \cap (j,k) \in E')$$
so the second factor, $P(\text{close friends}) < P(\text{acquaintances})$.

Q.E.D.
