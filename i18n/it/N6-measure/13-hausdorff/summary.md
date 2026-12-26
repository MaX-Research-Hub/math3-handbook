---
title: Riepilogo
source: content/N6-measure/13-hausdorff/summary.md
source_hash: "9b2a27b2"
translator: agent
reviewed_by: ""
---

- Una misura esterna su uno spazio metrico è metrica se è additiva su insiemi a distanza positiva (@def:haus-metric-outer). Allora ogni insieme di Borel supera il criterio di Carathéodory (@thm:haus-metric-borel).
- La misura di Hausdorff $\mathcal{H}^s(E)$ è il limite per $\delta \to 0$ delle somme minime $\sum_j (\operatorname{diam} U_j)^s$ sui δ-ricoprimenti di $E$ (@def:haus-measure). È una misura esterna metrica, quindi una misura sugli insiemi di Borel (@thm:haus-properties). $\mathcal{H}^0$ è la misura di conteggio (@prop:haus-counting).
- Un'applicazione di Lipschitz con costante $L$ moltiplica $\mathcal{H}^s$ al più per $L^s$, un'isometria la lascia invariata e una similitudine di rapporto $r$ la moltiplica per $r^s$ (@prop:haus-lipschitz, @prop:haus-scaling). Su $\mathbb{R}$, $\mathcal{H}^1 = m^*$. Su $\mathbb{R}^n$ con la distanza euclidea, $\mathcal{H}^n = \kappa_n m_n$ con $1 \le \kappa_n \le n^{n/2}$ (@prop:haus-lebesgue-line). In realtà $\kappa_n = 2^n/\alpha_n$, un fatto che enunciamo senza dimostrazione. Con la distanza $d_\infty$, $\mathcal{H}^n = m_n$.
- $\mathcal{H}^s(E)$ passa da $\infty$ a $0$ in un solo valore di $s$, la dimensione di Hausdorff (@thm:haus-jump, @def:haus-dimension). È monotona, stabile per unioni numerabili e non cresce per applicazioni di Lipschitz (@prop:haus-countable-stability). Gli insiemi numerabili hanno dimensione $0$, e gli aperti non vuoti di $\mathbb{R}^n$ hanno dimensione $n$. Le curve di classe $C^1$ con derivata non nulla hanno dimensione $1$ (@ex:haus-dimension-examples).
- La dimensione di similitudine per i rapporti $r_i$ è la radice $s$ di $\sum_i r_i^s = 1$ (@def:haus-similarity-dimension, @alg:haus-similarity). L'attrattore $F$ delle similitudini soddisfa $\mathcal{H}^s(F) \le (\operatorname{diam} F)^s$. Con la condizione dell'insieme aperto, $\dim_H F = s$, un fatto che enunciamo senza dimostrazione (@thm:haus-self-similar).
- Il principio della distribuzione di massa dà le minorazioni (@thm:haus-mass-distribution). Con la misura di Cantor si ottiene $\frac12 \le \mathcal{H}^s(C) \le 1$ per $s = \log 2/\log 3$ (@prop:haus-cantor).
- La dimensione di box-counting conta i cubi di una griglia di lato $\delta$ che incontrano un insieme (@def:haus-box-dimension), e $\dim_H \le \underline{\dim}_B \le \overline{\dim}_B$ (@thm:haus-box-compare). I razionali di $[0, 1]$ hanno dimensione di box-counting $1$ e dimensione di Hausdorff $0$. Per un insieme autosimile con rapporti uguali e la condizione dell'insieme aperto le due coincidono, e la pendenza di una retta in scala doppiamente logaritmica le stima (@alg:haus-box-count).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{diam} A$, $\operatorname{dist}(A, B)$ | il diametro di un insieme, e la distanza tra due insiemi | @sec:haus-metric-outer |
| $\mathcal{H}^s_\delta$, $\mathcal{H}^s$ | le somme di Hausdorff con ricoprimenti di diametro al più $\delta$, e la misura di Hausdorff $s$-dimensionale | @sec:haus-measure |
| $\alpha_n$, $\kappa_n$ | il volume della palla unitaria di $\mathbb{R}^n$, e la costante con $\mathcal{H}^n = \kappa_n m_n$ | @sec:haus-measure |
| $m_n(E)$ | la misura di Lebesgue di un insieme $E \subseteq \mathbb{R}^n$, dal Capitolo 3 | @sec:haus-measure |
| $\dim_H E$ | la dimensione di Hausdorff di $E$ | @sec:haus-dimension |
| $\varphi(s)$ | la somma $\sum_i r_i^s$ delle potenze dei rapporti | @sec:haus-self-similar |
| $\mu_c$ | la misura di Cantor, con funzione di ripartizione la funzione di Cantor $c$ | @sec:haus-self-similar |
| $N_\delta(E)$ | il numero di cubi della griglia di lato $\delta$ che incontrano $E$ | @sec:haus-box |
| $\underline{\dim}_B E$, $\overline{\dim}_B E$, $\dim_B E$ | le dimensioni di box-counting inferiore e superiore, e il loro valore comune | @sec:haus-box |
