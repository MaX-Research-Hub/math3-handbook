---
title: Riepilogo
source: content/A7-commutative-algebra/11-regular-local-rings/summary.md
source_hash: "bb55aa6d"
translator: agent
reviewed_by: ""
---

- Lo spazio cotangente $\mathfrak{m}/\mathfrak{m}^2$ di un anello locale noetheriano contiene i termini lineari. La sua dimensione $\operatorname{edim} A$ è il numero minimo di generatori di $\mathfrak{m}$, e vale $\dim A \le \operatorname{edim} A$ (@prop:rlr-dim-edim).
- Nell'origine $\operatorname{edim} A = n - r$, dove $r$ è la dimensione del sottospazio generato dalle parti lineari delle equazioni (@lem:rlr-linear).
- Un anello locale noetheriano è regolare quando $\dim A = \operatorname{edim} A$. Le localizzazioni di $k[x_1, \dots, x_n]$ negli ideali massimali sono regolari di dimensione $n$, su ogni campo (@prop:rlr-polynomial-local). In dimensione $1$, regolare significa DVR (@prop:rlr-dimension-one).
- Un anello locale regolare è un dominio d'integrità (@thm:rlr-domain).
- $A$ è regolare di dimensione $d$ esattamente quando $\operatorname{gr}_{\mathfrak{m}}(A)$ è un anello di polinomi in $d$ variabili su $k$ (@thm:rlr-graded).
- Dividendo un anello locale regolare per una parte di un sistema regolare di parametri si ottiene un anello locale regolare, e ogni quoziente regolare si ottiene così (@prop:rlr-quotient). $A$ è regolare esattamente quando $\hat A$ lo è (@prop:rlr-completion).
- In un punto $a$ con coordinate in $k$, $\operatorname{edim} A = n - \operatorname{rank} J(a)$ per ogni ideale di equazioni (@lem:rlr-rank).
- Una varietà irriducibile $X$ di dimensione $d$ su un campo algebricamente chiuso è regolare in $a$ esattamente quando $\operatorname{rank} J(a) = n - d$, se le equazioni generano $I(X)$ (@thm:rlr-jacobian). I suoi punti singolari formano un insieme chiuso (@cor:rlr-singular-locus).
- Un anello di polinomi su un anello regolare è regolare (@prop:rlr-polynomial). Il teorema di Serre sulle localizzazioni e il teorema di Auslander e Buchsbaum sono enunciati senza dimostrazione.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{edim} A$ | la dimensione di immersione $\dim_k \mathfrak{m}/\mathfrak{m}^2$ di un anello locale noetheriano $A$ | @sec:rlr-cotangent |
| $J(a)$ | la matrice jacobiana di $f_1, \dots, f_m$ nel punto $a$ | @sec:rlr-jacobian |
