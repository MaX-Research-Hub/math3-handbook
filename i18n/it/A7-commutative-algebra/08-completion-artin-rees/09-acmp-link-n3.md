---
title: "Collegamento: il completamento degli spazi metrici"
source: content/A7-commutative-algebra/08-completion-artin-rees/09-acmp-link-n3.md
source_hash: "daff35e7"
translator: agent
reviewed_by: ""
---

N3 completa uno spazio metrico aggiungendo i limiti delle sue successioni di Cauchy. Chi conosce N3 può vedere che questo capitolo fa lo stesso, per una distanza che deriva da un ideale. Le altre sezioni non dipendono da questa.

## La distanza di un ideale {#sec:acmp-link-n3-distance link=N3}

Sia $M$ un $A$-modulo con $\bigcap_n I^nM = 0$. Per $x \neq y$ esiste un massimo $n \ge 0$ tale che $x - y \in I^nM$. Poniamo
$$ d(x, y) = 2^{-n} \quad \text{per } x - y \in I^nM , \; x - y \notin I^{n+1}M , \qquad d(x, x) = 0 . $$ {#eq:acmp-distance}
Quando $x - y \notin IM$ si ha $n = 0$ e $d(x, y) = 1$, poiché $I^0M = M$. Se $x - y \in I^mM$ e $y - z \in I^nM$, allora $x - z \in I^{\min(m, n)}M$. Quindi $d(x, z) \le \max(d(x, y), d(y, z))$ e $d$ è un'ultrametrica (@def:ms-ultrametric). Se l'intersezione non è $0$, poniamo $d(x, y) = 0$ quando $x - y$ vi appartiene. Allora punti diversi possono avere distanza $0$ e $d$ è solo una pseudometrica.

La palla chiusa di raggio $2^{-n}$ centrata in $x$ è la classe laterale $x + I^nM$, quindi $d$ induce la topologia $I$-adica. Per $\mathbb{Z}$ e $I = (5)$ le palle formano l'albero della @fig:acmp-metric. La distanza è $2^{-n}$, mentre la distanza $5$-adica di N3 (@def:ms-p-adic) è $5^{-n}$. Entrambe hanno le stesse palle e le stesse successioni di Cauchy. Qualsiasi base maggiore di $1$ al posto di $2$ dà le stesse palle.

::: figure fig:acmp-metric {fig=a7-acmp-metric width=0.85}
La distanza su $\mathbb{Z}$ data da $I = (5)$, disegnata come un albero, con alcuni interi come foglie. La distanza tra due foglie dipende dal piano in cui si incontrano i loro cammini. Due interi nella stessa classe modulo $25$ hanno distanza al più $1/4$.
:::

Una successione $(m_n)$ in $M$ è una successione di Cauchy (@def:cmpl-cauchy) quando per ogni $n$ tutti i termini sufficientemente avanzati coincidono modulo $I^nM$. Quindi determina una classe $x_n \in M/I^nM$ per ogni $n$, e $(x_n)$ è un elemento di $\hat{M}$. Viceversa, per un elemento $(x_n)$ di $\hat{M}$, qualsiasi scelta $m_n \in M$ nelle classi $x_n$ forma una successione di Cauchy. Due successioni di Cauchy hanno lo stesso limite nel completamento di N3 (@def:cmpl-completion) esattamente quando determinano lo stesso $(x_n)$. Quindi il completamento dello spazio metrico $M$ è il modulo $\hat{M}$. La sua distanza è l'@eq:acmp-distance con il nucleo di $\hat{M} \to M/I^nM$ al posto di $I^nM$. Rispetto a questa distanza $\hat{M}$ è sempre uno spazio metrico completo. È la distanza $I$-adica di $\hat{M}$ quando $I$ è finitamente generato, per la @prop:acmp-complete.

Per $\mathbb{Z}$ e $(p)$ si ottiene l'anello $\mathbb{Z}_p$ di N3 (@def:cmpl-p-adic-numbers). Lì la @prop:cmpl-hensel-five ha trovato la radice di $x^2 + 1$ in $\mathbb{Z}_5$ mediante i passi della @sec:acmp-opening. Il sollevamento modulo $p^n$, una cifra a ogni passo, è il @thm:zn-hensel.
