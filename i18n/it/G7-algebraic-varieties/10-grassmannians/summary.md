---
title: Riepilogo
source: content/G7-algebraic-varieties/10-grassmannians/summary.md
source_hash: "834fec38"
translator: agent
reviewed_by: ""
---

- I sottospazi di dimensione $r$ di $k^n$ sono i punti di una varietà proiettiva, la grassmanniana. Un sottospazio va nelle sue coordinate di Plücker, i minori $r \times r$ di una matrice le cui righe sono una base (@thm:grsm-embedding).
- Le carte $p_I \ne 0$ sono spazi affini $\mathbb{A}^{r(n - r)}$. Quindi $\mathrm{Gr}(r, n)$ è liscia, irriducibile e razionale, di dimensione $r(n - r)$ (@prop:grsm-charts).
- Le rette di $\mathbb{P}^3$ formano la quadrica di Klein $Q = 0$ in $\mathbb{P}^5$. Due rette si incontrano o sono uguali esattamente quando $B(p, p') = 0$. I piani della quadrica sono gli insiemi $\Pi_a$ e $\Pi_h$, e le sue rette sono le fasci (@prop:grsm-klein).
- Una varietà di incidenza è formata da coppie in una data posizione. Le fibre di una proiezione ne danno la dimensione e mostrano che è irriducibile, e l'altra proiezione risponde alla domanda (@prop:grsm-incidence).
- Ogni superficie di grado $3$ in $\mathbb{P}^3$ contiene una retta, e una generale ne contiene solo un numero finito. Una superficie generale di grado $d \ge 4$ non ne contiene nessuna (@thm:grsm-lines-surfaces).
- La forma a scalini ridotta divide i sottospazi in $\binom{n}{r}$ celle di Schubert, e ogni cella è uno spazio affine. Su $\mathbb{F}_q$ questo dà il numero dei sottospazi (@thm:grsm-cells).
- Se $\Delta \ne 0$, esattamente due rette incontrano quattro rette date in $\mathbb{P}^3$. In coordinate opportune le trasversali corrispondono alle rette di autovettori di una matrice $2 \times 2$ (@thm:grsm-four-lines).
- Il calcolo di Schubert scrive «e» come prodotto e «o» come somma. Per le rette in $\mathbb{P}^3$ dà $\sigma_1^4 = 2\sigma_{22}$ (@prop:grsm-rules). In caratteristica $0$ i numeri sono corretti per bandiere generali in ogni grassmanniana (@thm:grsm-schubert, enunciato).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $T_a$ | la retta dei punti $[sa : ta]$, trasversale comune a $L_1$, $L_2$ e $L_3$ | @sec:grsm-opening |
| $\mathrm{Gr}(r, n)$ | la grassmanniana, la varietà dei sottospazi di dimensione $r$ di $k^n$ | @sec:grsm-variety |
| $p_I$, $p_{ij}$ | le coordinate di Plücker di un sottospazio, di una retta | @sec:grsm-variety |
| $G_I$ | la carta $p_I \ne 0$ | @sec:grsm-variety |
| $Q$ | la forma quadratica della quadrica di Klein | @sec:grsm-klein |
| $B$ | la forma bilineare simmetrica di $Q$ | @sec:grsm-klein |
| $\Pi_a$, $\Pi_h$ | le rette per il punto $a$, le rette nel piano $h$ | @sec:grsm-klein |
| $\mathrm{Fl}(r_1, \dots, r_m; n)$ | la varietà delle catene di sottospazi di queste dimensioni | @sec:grsm-incidence |
| $\mathcal{L}(X)$ | la varietà delle rette sulla superficie $X$ | @sec:grsm-lines |
| $C_I$ | la cella di Schubert degli sottospazi con i pivot $I$ | @sec:grsm-schubert |
| $d(I)$ | la dimensione della cella $C_I$ | @sec:grsm-schubert |
| $X_I$ | la varietà di Schubert, la chiusura di $C_I$ | @sec:grsm-schubert |
| $\Delta$ | il determinante che stabilisce se quattro rette hanno esattamente due trasversali | @sec:grsm-four-lines |
| $\sigma_1$, $\sigma_2$, $\sigma_{11}$, $\sigma_{21}$, $\sigma_{22}$ | le condizioni su una retta nel calcolo di Schubert | @sec:grsm-four-lines |
