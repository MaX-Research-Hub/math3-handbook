---
title: Sottospazi come sottogruppi
source: content/A3-groups/02-subgroups-cosets/08-cos-subspaces.md
source_hash: "e5757888"
translator: agent
reviewed_by: ""
---

## Sottospazi e loro classi laterali {#sec:cos-subspaces-link link=A2}

Questa sezione collega il capitolo ai quozienti di A2, e il resto del libro non ne dipende. Sia $V$ uno spazio vettoriale su un campo $F$. Dimentica gli scalari: $(V, +)$ è un gruppo abeliano. Un [[subspace|sottospazio]] $W$ di $V$ contiene $0$ ed è chiuso rispetto alle somme e agli opposti, quindi è un sottogruppo di $(V, +)$ per la @prop:cos-subgroup-test.

Le classi laterali di $W$ come sottogruppo sono gli insiemi $v + W$, scritti additivamente. Queste sono le [[coset|classi laterali]] di A2 (@def:quo-coset): le rette parallele a una retta $W$ in $\mathbb{R}^2$, oppure i piani paralleli a un piano $W$ in $\mathbb{R}^3$. La regola della @prop:cos-cosets-partition, $gH = g'H$ esattamente quando $g^{-1}g' \in H$, diventa la regola $v + W = v' + W$ esattamente quando $v' - v \in W$. Questa è la @prop:quo-coset-equal. Poiché $(V, +)$ è abeliano, le classi laterali sinistre e destre coincidono.

Su un campo finito i due conti coincidono. Sia $F = \mathbb{Z}/p$ per un primo $p$, sia $V = F^n$ e sia $W$ di dimensione $k$. Una base di $V$ assegna a ogni vettore $n$ coordinate in $F$, quindi $|V| = p^n$, e nello stesso modo $|W| = p^k$. Per il teorema di Lagrange il numero di classi laterali è
$$ [V : W] = \frac{p^n}{p^k} = p^{n-k} . $$
Questo è il numero di elementi dello spazio quoziente $V/W$, che ha dimensione $n - k$ per A2. Per esempio, la retta $W$ generata da $(1, 1)$ in $(\mathbb{Z}/2)^2$ è $\{(0,0), (1,1)\}$, e la sua altra classe laterale è $\{(1, 0), (0, 1)\}$.

Su $\mathbb{Z}/p$ ogni sottogruppo $H$ di $(V, +)$ è un sottospazio. Uno scalare $c$ in $\mathbb{Z}/p$ è una somma $1 + 1 + \dots + 1$ di $c$ termini uguali a $1$, per $c$ in $\{0, 1, \dots, p - 1\}$. Quindi $cv = v + v + \dots + v$ appartiene a $H$ per ogni $v$ in $H$. Su $\mathbb{R}$ ciò non vale. I punti a coordinate intere $\mathbb{Z}^2$ formano un sottogruppo di $(\mathbb{R}^2, +)$, ma non un sottospazio, poiché $\tfrac12 (1, 0)$ non sta in $\mathbb{Z}^2$. Il grafo di Cayley della @fig:cos-cayley-z2 è la rappresentazione di questo sottogruppo.

::: check chk:cos-subspaces
1. Elenca i sottogruppi di $(\mathbb{Z}/2)^2$ e indica quali sono sottospazi.
2. Un piano $W$ in $(\mathbb{Z}/3)^3$ quanti elementi ha, e quante classi laterali?
3. $\mathbb{Q}$ è un sottogruppo di $(\mathbb{R}, +)$? È un sottospazio di $\mathbb{R}$ su $\mathbb{R}$?
:::
