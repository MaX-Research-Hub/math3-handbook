---
title: Riepilogo
source: content/S22-statistics/05-z-scores/summary.md
source_hash: "d76a7bcb"
translator: agent
reviewed_by: ""
---

1. Il punteggio z di un valore $x$ in una lista con media $\bar{x}$ e deviazione standard $\sigma > 0$ è $z = \frac{x - \bar{x}}{\sigma}$, il numero di deviazioni standard rispetto alla media. All'inverso, $x = \bar{x} + z\sigma$.
2. I punteggi z di una lista hanno media 0 e deviazione standard 1. Un punteggio z non ha unità di misura.
3. Dopo un cambio di unità $y = ax + b$, la media è $a\bar{x} + b$ e la deviazione standard è $|a|\sigma$. I punteggi z restano invariati quando $a > 0$ e cambiano segno quando $a < 0$.
4. I punteggi z servono a confrontare valori provenienti da liste diverse. Il confronto è equo quando le liste hanno forme simili e il segno ha lo stesso significato in entrambe.
5. Sotto la curva normale con media $\mu$ e deviazione standard $\sigma$, l'area a sinistra di $x$ è $\Phi(z)$ con $z = \frac{x - \mu}{\sigma}$. Per una lista vicina alla normale, quest'area è circa la proporzione della lista inferiore a $x$.
6. Il rango percentile di un valore è la percentuale della lista che gli è inferiore. Un $p$-ésimo percentile di una lista ha almeno $p\%$ dei valori uguali o inferiori e almeno $(100 - p)\%$ uguali o superiori.
7. Il $p$-ésimo percentile di una curva normale è $\mu + z_p\sigma$, dove $\Phi(z_p) = \frac{p}{100}$. Si trova $z_p$ leggendo la tabella di $\Phi$ al contrario. Inoltre $z_{100 - p} = -z_p$.
8. I quartili di una curva normale sono $\mu \pm 0.674\sigma$, lo scarto interquartile è $1.349\sigma$ e le recinzioni della regola $1.5 \times \text{IQR}$ si trovano a $\mu \pm 2.698\sigma$, con lo 0.7% dell'area all'esterno.
9. Una lista è vicina alla normale quando la mediana e i quartili sono vicini a $\bar{x}$ e $\bar{x} \pm 0.674\sigma$, e quando il suo grafico dei percentili normali è vicino a una retta.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $z$ | il punteggio z di un valore | @sec:zsc-scores |
| $z_p$ | il $p$-ésimo percentile della curva normale standard | @sec:zsc-percentiles |
| $x_{(i)}$ | il valore in posizione $i$ di una lista ordinata | @sec:zsc-checking |
