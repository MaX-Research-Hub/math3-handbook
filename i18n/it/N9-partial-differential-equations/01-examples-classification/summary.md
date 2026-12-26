---
title: Riepilogo
source: content/N9-partial-differential-equations/01-examples-classification/summary.md
source_hash: "d04962a6"
translator: agent
reviewed_by: ""
---

- Le soluzioni di un'equazione alle derivate parziali contengono funzioni libere. I termini di ordine più alto danno l'ordine dell'equazione e dicono se è quasilineare (@def:pcl-order-linear).
- Una legge di bilancio è l'equazione $u_t + \operatorname{div} \mathbf{F} = f$ (@prop:pcl-balance). Con una legge per il flusso dà le equazioni di trasporto, del calore, delle onde e di Laplace.
- In due variabili il segno di $b^2 - ac$ determina il tipo, che non dipende dalle coordinate (@def:pcl-types, @prop:pcl-invariant). Vicino a un punto intorno al quale il tipo è costante esistono forme canoniche: $v_{\xi\eta}$, $v_{\eta\eta}$ oppure $v_{\xi\xi} + v_{\eta\eta}$ più termini di ordine inferiore (@thm:pcl-canonical).
- In $n$ variabili il tipo viene dai segni degli autovalori del simbolo principale (@def:pcl-symbol, @def:pcl-types-n, @prop:pcl-sylvester).
- I dati di Cauchy e l'equazione determinano tutte le derivate seconde su una superficie se non è caratteristica (@def:pcl-characteristic-surface, @prop:pcl-cauchy-data).
- Un problema è ben posto se ha una e una sola soluzione, che dipende continuamente dai dati (@def:pcl-well-posed). Il problema di Cauchy per l'equazione di Laplace non è ben posto (@prop:pcl-hadamard).
- Un sistema lineare $u_t = Lu$ di ordine $1$ in $x$ con coefficienti e dati olomorfi ha la soluzione $\sum t^k L^k u_0/k!$ per $|t| < \delta/(eC)$, e nessun'altra soluzione olomorfa (@thm:pcl-kovalevskaya). Le equazioni del secondo ordine risolubili rispetto a $u_{tt}$ hanno questa forma (@cor:pcl-second-order).
- Per l'equazione del calore, la retta $t = 0$ è caratteristica, e il dato $1/(1 + x^2)$ produce una serie che diverge per ogni $t \ne 0$ (@prop:pcl-heat-diverges).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $D^\alpha u$ | la derivata parziale di $u$ rispetto al multi-indice $\alpha$ | @sec:pcl-opening |
| $\nu$ | il versore normale esterno al bordo, oppure il versore normale di una superficie | @sec:pcl-models |
| $Q$ | la forma quadratica $a p^2 + 2b\, pq + c q^2$ dei termini di ordine 2 | @sec:pcl-two-variables |
| $\sigma(x, \xi)$ | il simbolo principale di un operatore lineare | @sec:pcl-principal-symbol |
| $n_+$ | il numero di autovalori positivi della matrice di un simbolo principale di ordine 2, con moltiplicità | @sec:pcl-principal-symbol |
| $n_-$ | il numero di autovalori negativi della matrice di un simbolo principale di ordine 2, con moltiplicità | @sec:pcl-principal-symbol |
| $n_0$ | la moltiplicità dell'autovalore 0 della matrice di un simbolo principale di ordine 2 | @sec:pcl-principal-symbol |
| $P_r$ | il polidisco di raggio $r$ centrato in 0 | @sec:pcl-kovalevskaya |
| $\lVert v \rVert_r$ | l'estremo superiore dei moduli delle componenti di $v$ su $P_r$ | @sec:pcl-kovalevskaya |
