---
title: Note
source: content/N8-fourier-analysis/08-tempered-distributions/notes.md
source_hash: "6f2ae33b"
translator: agent
reviewed_by: ""
---

## Storia

Il libro di Bochner del 1932 estende la trasformata alle funzioni a crescita polinomiale, come derivate formali di funzioni ordinarie [@bochner1932]. L'@exr:tdis-bochner lo segue. Sobolev dimostrò il suo teorema di immersione nel 1938, per funzioni con derivate generalizzate in $L^p$ su un dominio [@sobolev1938]. Gli spazi $H^s$ di questo capitolo sono il caso $p = 2$ su $\mathbb{R}^n$, esteso a tutti gli ordini reali. Schwartz costruì la teoria delle distribuzioni negli anni Quaranta. Il secondo volume del suo libro, del 1951, definisce le distribuzioni temperate e le loro trasformate di Fourier e dimostra il teorema di struttura [@schwartz1950, Capitolo VII]. La $\delta$ di Dirac è più antica della teoria, e i fisici lo usarono con successo prima che avesse una definizione.

## Dove porta

I Capitoli 9 e 10 estendono la trasformata ai gruppi, dove il gruppo duale prende il posto delle frequenze. N13, *Analisi armonica*, dimostra le maggiorazioni $L^p$ per moltiplicatori e integrali singolari, di cui $\operatorname{pv} \frac1x$ è il primo esempio. Gli spazi di Sobolev e le soluzioni fondamentali sono gli strumenti principali per le equazioni alle derivate parziali, e il pettine torna in teoria dei numeri con le funzioni theta.

## Altri libri

[@folland1999, Capitolo 9] tratta distribuzioni, distribuzioni temperate e spazi di Sobolev in un unico capitolo. [@hormander1983, Capitolo VII] dimostra i risultati di questo capitolo nella massima generalità, con la formula di somma di Poisson e le soluzioni fondamentali, e prosegue verso questioni analitiche.

Mathlib definisce lo spazio `TemperedDistribution` con la topologia debole\*, e lì la trasformata con `TemperedDistribution.fourier_apply`, che è l'@eq:tdis-fourier [@mathlib2026]. La delta è `TemperedDistribution.delta`, con `TemperedDistribution.fourier_delta_zero` per $\hat \delta = 1$. Il teorema `MeasureTheory.Lp.fourier_toTemperedDistribution_eq` è la parte 2 della @prop:tdis-agreement. Gli spazi di Sobolev sono dati dal predicato `TemperedDistribution.MemSobolev`.
