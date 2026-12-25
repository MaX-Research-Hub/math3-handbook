---
title: Riepilogo
source: content/G2-classical-geometry/05-affine-geometry/summary.md
source_hash: "7398d40a"
translator: agent
reviewed_by: ""
---

- Uno spazio affine è un insieme di punti dotato di uno spazio vettoriale delle traslazioni (@def:afg-affine-space). Una somma di punti con pesi di somma $1$ è un punto, e una base affine dà coordinate baricentriche uniche (@prop:afg-combination-origin, @thm:afg-barycentric-unique).
- Un sottospazio affine è un punto più un sottospazio di direzioni, ed è chiuso rispetto alle combinazioni affini (@def:afg-affine-subspace, @prop:afg-subspace-combinations). Sottospazi paralleli hanno direzioni annidate (@def:afg-parallel).
- Una trasformazione affine è un'applicazione lineare più una traslazione, e le immagini di una base affine la determinano (@def:afg-affine-map, @thm:afg-maps-basis). $\mathrm{AGL}_n(F) \cong F^n \rtimes \mathrm{GL}_n(F)$ (@prop:afg-semidirect), e le trasformazioni affini conservano i rapporti tra segmenti paralleli (@prop:afg-ratio-kept).
- Una biiezione di $\mathbb{R}^n$, con $n \ge 2$, che manda rette su rette è affine (@thm:afg-fundamental), poiché l'unico automorfismo di $\mathbb{R}$ è l'identità (@lem:afg-real-automorphism).
- Tre ceviane si incontrano o sono parallele quando il prodotto dei rapporti orientati è $1$ (@thm:afg-ceva), e tre punti sulle rette dei lati sono allineati quando tale prodotto è $-1$ (@thm:afg-menelaus).
- L'inviluppo convesso è l'insieme delle combinazioni convesse (@def:afg-convex-hull), e bastano $n + 1$ punti (@thm:afg-caratheodory). Ogni lista di $n + 2$ punti ammette una partizione di Radon (@thm:afg-radon), e insiemi convessi che si intersecano a $n + 1$ a $n + 1$ si intersecano tutti (@thm:afg-helly).
- L'@alg:afg-hull calcola l'inviluppo convesso di $N$ punti del piano in tempo proporzionale a $N \log N$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $(x : y : z)$ | il punto con coordinate baricentriche proporzionali a $(x, y, z)$ | @sec:afg-ceva-menelaus |
| $\operatorname{aff} X$ | l'inviluppo affine di $X$ | @sec:afg-subspaces |
| $S \vee T$ | la congiungente di due sottospazi affini | @sec:afg-subspaces |
| $\mathrm{AGL}_n(F)$ | il gruppo affine di $F^n$ | @sec:afg-maps |
| $\operatorname{conv} X$ | l'inviluppo convesso di $X$ | @sec:afg-convexity |
