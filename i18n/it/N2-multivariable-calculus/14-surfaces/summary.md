---
title: Riepilogo
source: content/N2-multivariable-calculus/14-surfaces/summary.md
source_hash: "96a4b311"
translator: agent
reviewed_by: ""
---

- Una superficie parametrizzata è un'applicazione $\mathbf{r}(u, v)$ di classe $C^1$ da una regione $D$ del piano a $\mathbb{R}^3$ (@def:parametrized-surface). Grafici, sfere, cilindri, coni, tori e superfici di rotazione ammettono tutti parametrizzazioni di questo tipo.
- Il vettore normale di una parametrizzazione è $\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$ (@def:normal-vector). La parametrizzazione è regolare se è iniettiva e ha $\mathbf{N} \ne \mathbf{0}$ all'interno di $D$ (@def:regular-surface-patch), e allora $\mathbf{N}$ è ortogonale al piano tangente generato da $\mathbf{r}_u$ e $\mathbf{r}_v$. Un grafico ha $\mathbf{N} = (-f_x, -f_y, 1)$, e la sfera di raggio $a$ ha $\mathbf{N} = a \sin\varphi \, \mathbf{r}$.
- L'area di una superficie è $\iint_D \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA$, l'integrale dell'elemento d'area $dS$ (@def:surface-area). La sfera ha area $4\pi a^2$, un grafico ha area $\iint_D \sqrt{1 + f_x^2 + f_y^2} \, dA$, e un toro ha area $4\pi^2 a R$ (@prop:sphere-area, @prop:graph-surface-area).
- I poliedri inscritti non definiscono l'area: le lanterne di Schwarz in un cilindro hanno aree che tendono a ogni numero $\ge 2\pi$, oppure a $\infty$, perché le loro facce non si avvicinano per forza ai piani tangenti (@prop:schwarz-lantern).
- L'integrale di superficie di una funzione è $\iint_S f \, dS = \iint_D f(\mathbf{r}) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA$ (@def:surface-integral-scalar). Dà masse, valori medi e centri di massa dei gusci.
- Un'orientazione è una scelta continua di un versore normale $\mathbf{n}$ (@def:orientation-surface). Sfere, tori e grafici sono orientabili, mentre il nastro di Möbius non lo è (@prop:mobius-not-orientable).
- Il flusso di $\mathbf{F}$ attraverso una superficie orientata è $\iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_D \mathbf{F}(\mathbf{r}) \cdot (\mathbf{r}_u \times \mathbf{r}_v) \, dA = \iint_S \mathbf{F} \cdot \mathbf{n} \, dS$ (@def:flux-integral). Il campo inversamente proporzionale al quadrato della distanza ha flusso $4\pi$ uscente da ogni sfera centrata nell'origine.
- Con un cambio di parametri $\boldsymbol{\phi}$ la normale viene moltiplicata per $\det D\boldsymbol{\phi}$ (@lem:surf-normal-reparametrization). Quindi area e integrali di superficie non dipendono dalla parametrizzazione, e il flusso dipende solo dall'orientazione (@thm:surface-area-reparametrization, @thm:flux-reparametrization).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $dS$ | l'elemento d'area di una superficie, la lunghezza di $\mathbf{r}_u \times \mathbf{r}_v$ per $du \, dv$ | @sec:surf-area |
| $d\mathbf{S}$ | l'elemento vettoriale d'area di una superficie orientata, $(\mathbf{r}_u \times \mathbf{r}_v) \, du \, dv$, uguale a $\mathbf{n} \, dS$ | @sec:surf-flux |
