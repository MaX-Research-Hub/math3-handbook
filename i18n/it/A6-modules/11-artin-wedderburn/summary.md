---
title: Riepilogo
source: content/A6-modules/11-artin-wedderburn/summary.md
source_hash: "f9a6fc0b"
translator: agent
reviewed_by: ""
---

- Gli ideali sinistri di $M_n(D)$ corrispondono ai sottospazi sinistri dello spazio delle righe $D^{1 \times n}$ (@prop:artw-left-ideals). L'anello $M_n(D)$ è semplice, artiniano e semisemplice, e il suo unico modulo semplice $D^n$ ha anello degli endomorfismi $D^{\mathrm{op}}$ (@thm:artw-matrix-simple, @def:artw-simple-ring).
- Gli ideali bilateri di $M_n(R)$ sono gli $M_n(I)$ (@prop:artw-matrix-ideals). L'algebra di Weyl $A_1(k)$ in caratteristica $0$ è semplice e non artiniana (@prop:artw-weyl-simple). Un anello semplice con un ideale sinistro minimale è semisemplice (@lem:artw-minimal-semisimple, @def:artw-minimal-left-ideal).
- Un anello semplice e artiniano a sinistra è $M_n(D)$, con $n$ e $D$ unici (@thm:artw-wedderburn). Per un anello semplice $R$ e un ideale sinistro $L \neq 0$, il teorema di Rieffel dà $R \cong \operatorname{End}_E(L)$ con $E = \operatorname{End}_R(L)$ (@prop:artw-rieffel).
- Un anello semisemplice è $\prod_{i=1}^{r} M_{n_i}(D_i)$, unico a meno dell'ordine, con $r$ numero dei moduli semplici (@thm:artw-artin-wedderburn). Su un campo algebricamente chiuso ogni $D_i$ è il campo, e $\dim R = \sum n_i^2$ (@cor:artw-closed).
- Un ideale sinistro minimale $L$ con $L^2 \neq 0$ è $Re$ per un idempotente $e$ (@lem:artw-brauer). Un anello artiniano a sinistra è semisemplice esattamente quando non ha ideali sinistri nilpotenti diversi da $0$ (@thm:artw-no-nilpotent). $T_2(k)$ non soddisfa questa condizione.
- $\mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}(\zeta_d)$, mentre $\mathbb{C}[S_3] \cong \mathbb{C}^2 \times M_2(\mathbb{C})$ (@prop:artw-cs3) e $\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$ (@prop:artw-rq8). Su $\mathbb{C}$, $|G| = \sum n_i^2$ con un termine per ogni classe di coniugio (@thm:artw-sum-of-squares). L'@alg:artw-center e l'@alg:artw-blocks calcolano il centro e i blocchi.
- Un anello semisemplice commutativo è un prodotto finito di campi, e $k[x]/(f)$ è semisemplice esattamente quando $f$ non ha fattori quadrati (@thm:artw-commutative).
