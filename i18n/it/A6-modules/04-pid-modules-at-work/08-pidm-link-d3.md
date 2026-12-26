---
title: Alberi coprenti in D3
source: content/A6-modules/04-pid-modules-at-work/08-pidm-link-d3.md
source_hash: "6d2d1781"
translator: agent
reviewed_by: ""
---

## Alberi coprenti in D3 {#sec:pidm-d3-link link=D3}

Questa sezione collega il capitolo al volume di teoria dei grafi, e il resto del libro non dipende da essa. D3, Capitolo 10 dimostra il [[matrix-tree-theorem|teorema di Kirchhoff sugli alberi]] (@thm:gmx-matrix-tree). Prendiamo un grafo connesso $G$ e un vertice qualsiasi $v$. Il teorema afferma che il determinante $\det L_v$ del laplaciano ridotto è il numero $\tau(G)$ di alberi ricoprenti di $G$, cioè degli alberi contenuti in $G$ che contengono tutti i suoi vertici. Con il @thm:pidm-critical-order si ottiene
$$ |K(G)| = \det L_q = \tau(G) . $$
Quindi il gruppo critico è un gruppo il cui ordine è il numero degli alberi ricoprenti, e per il @thm:pidm-recurrent-group le configurazioni ricorrenti del mucchio di sabbia sono tante quanti gli alberi ricoprenti.

Gli esempi della @sec:pidm-critical si accordano con i conteggi di D3. Il ciclo $C_n$ ha $n$ alberi ricoprenti, uno per ogni lato eliminato, e $K(C_n) \cong \mathbb{Z}/n$ (@prop:pidm-cycle). Il grafo completo $K_n$ ha $n^{n-2}$ alberi ricoprenti per la formula di Cayley (@cor:gmx-cayley-third), e $K(K_n) \cong (\mathbb{Z}/n)^{n-2}$ (@prop:pidm-complete). Il quadrato con una diagonale è $K_4$ meno un lato, e la @fig:gmx-cauchy-binet mostra i suoi $8$ alberi ricoprenti, con nomi diversi per i vertici; il suo gruppo critico è $\mathbb{Z}/8$. Le ruote dell'@exr:pidm-compute hanno $16, 45, 121, 320, \dots$ alberi ricoprenti.

Il conteggio $\tau(G)$ non determina il gruppo: il ciclo $C_{16}$ e il grafo completo $K_4$ hanno entrambi $16$ alberi ricoprenti, ma i loro gruppi critici sono $\mathbb{Z}/16$ e $\mathbb{Z}/4 \oplus \mathbb{Z}/4$.
