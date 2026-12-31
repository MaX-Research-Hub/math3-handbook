---
title: Gli insiemi di livello comuni
source: content/C8-classical-mechanics/10-liouville-arnold/02-larn-level-sets.md
source_hash: "83e3885e"
translator: agent
reviewed_by: ""
---

Sia $F = (F_1, \dots, F_n) \colon N \to \mathbb{R}^n$ un insieme di integrali in involuzione di $H$. Per $f \in \mathbb{R}^n$ sia
$$ M_f = F^{-1}(f) = \{x \in N \mid F_1(x) = f_1, \dots, F_n(x) = f_n\} . $$ {#eq:larn-level-set}
Ogni moto che inizia in $M_f$ resta in $M_f$.

## Componenti regolari

Un insieme di livello può avere diverse componenti connesse, e alcune di esse possono contenere punti non regolari. Lavoriamo con una componente alla volta.

::: definition def:larn-regular-component (Componente regolare)
Una componente regolare di $M_f$ è una componente connessa $\mathcal{T}$ di $M_f$ tale che $dF_1, \dots, dF_n$ sono indipendenti in ogni punto di $\mathcal{T}$.
:::

::: lemma lem:larn-regular-component (Le componenti regolari sono varietà)
Una componente regolare $\mathcal{T}$ di $M_f$ è una sottovarietà regolare connessa di $N$ di dimensione $n$. È aperta e chiusa in $M_f$, e $T_x\mathcal{T} = \ker dF_x$.
:::

::: proof
Sia $V \subseteq N$ l'insieme aperto dei punti regolari. Allora $f$ è un valore regolare di $F|_V$. Per il @thm:sie-regular-level-set l'insieme $M_f \cap V$ è una sottovarietà regolare di dimensione $n$ con spazi tangenti $\ker dF_x$. Una varietà è localmente connessa. Quindi ogni $x \in \mathcal{T}$ ha un intorno connesso in $M_f \cap V$, e questo intorno appartiene alla componente $\mathcal{T}$. Quindi $\mathcal{T}$ è aperta in $M_f$ ed è una sottovarietà regolare. Le componenti sono sempre chiuse.
:::

::: example ex:larn-pendulum-levels (Livelli del pendolo)
Sia $H = \frac12p^2 - \cos q$ sul cilindro $T^*S^1$. Per $-1 < E < 1$ l'insieme di livello è una curva chiusa, un'oscillazione. Per $E > 1$ ha due componenti, le rotazioni con $p > 0$ e con $p < 0$. Per $E = 1$ è connesso e contiene il punto critico $(\pi, 0)$. Quindi non è una componente regolare.
:::

Per due oscillatori con $\nu_1 = \nu_2 = 1$ l'insieme $M_f$ è il prodotto delle due circonferenze $p_i^2 + (q^i)^2 = 2f_i$. Questo è un toro in $\mathbb{R}^4$, contenuto in una sfera. La @fig:larn-level-set lo mostra dopo una proiezione in $\mathbb{R}^3$.

::: figure fig:larn-level-set {fig=c8-larn-level-set width=0.95}
L'insieme di livello $F_1 = \frac14$, $F_2 = \frac14$ di due oscillatori, visto in $\mathbb{R}^3$ con la proiezione stereografica della sfera unitaria di $\mathbb{R}^4$. (a) Il toro con le due orbite chiuse di $F_1$ e $F_2$ per un punto. (b) Un moto di $H = F_1 + 2F_2$, con le frequenze $1$ e $2$. Si chiude sul toro.
:::

## Campi in commutazione

::: proposition prop:larn-commuting (I campi degli integrali)
Sia $\mathcal{T}$ una componente regolare di $M_f$.

1. I campi $X_{F_1}, \dots, X_{F_n}$ sono tangenti a $\mathcal{T}$ e in ogni punto formano una base del suo spazio tangente.
2. $[X_{F_i}, X_{F_j}] = 0$ su $N$ per ogni $i, j$.
3. Se $\mathcal{T}$ è compatta, allora le restrizioni dei campi a $\mathcal{T}$ sono complete e i loro flussi commutano.
4. Su $\mathcal{T}$ si ha $X_H = \sum_ia_iX_{F_i}$ con costanti $a_1, \dots, a_n$.
:::

Lo dimostri nell'@exr:larn-commuting. La terza affermazione richiede il @thm:vff-compact-complete prima del @thm:vff-commuting-flows, perché il secondo teorema è un enunciato sui campi completi. Su tutto $N$ i flussi possono non essere completi. Per $F_1 = H$ le costanti nell'affermazione 4 sono $1, 0, \dots, 0$. Per gli oscillatori con $H = \sum F_i$ sono $1, \dots, 1$.

::: pitfall pit:larn-constant-bracket (Una parentesi costante non basta)
Se $\{F_i, F_j\}$ è una costante $c \ne 0$, allora comunque $[X_{F_i}, X_{F_j}] = -X_c = 0$ e i flussi commutano. Ma $F_i$ non è costante lungo il flusso di $F_j$, quindi $X_{F_j}$ non è tangente agli insiemi di livello. Le funzioni $q$ e $p$ su $\mathbb{R}^2$ sono un esempio: i loro flussi sono traslazioni e gli insiemi di livello sono punti.
:::

::: check chk:larn-level-sets
1. Descrivi le componenti degli insiemi di livello di $F_1 = p_1$, $F_2 = p_2^2$ su $T^*\mathbb{R}^2$. Quali sono regolari?
2. Sia $H = \frac12p^2 + \frac14(q^2 - 1)^2$. Quante componenti ha il livello $H = E$? Per quali $E$ sono regolari?
3. Perché una componente regolare compatta non può contenere un equilibrio di $H$ se $F_1 = H$?
:::
