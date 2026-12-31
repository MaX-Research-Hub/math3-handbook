---
title: Note
source: content/G8-riemannian-geometry/04-curvature/notes.md
source_hash: "d9249a1c"
translator: agent
reviewed_by: ""
---

## Storia

Riemann introdusse la curvatura di una varietà di qualsiasi dimensione nella sua lezione del 1854, con le superfici del @cor:rcur-riemann-meaning [@riemann1868]. Christoffel trovò i simboli a quattro indici quando studiò cambi di variabili nelle forme quadratiche [@christoffel1869], e Ricci e Levi-Civita li inserirono in un calcolo tensoriale [@riccilevicivita1900]. L'articolo di Schur è [@schur1886]. Il tensore $W$ appare nel lavoro di Weyl sui cambi conformi [@weyl1918]. O'Neill trovò il @thm:rcur-oneill nel 1966 [@oneill1966]. L'articolo di Gray sul volume di palle piccole è [@gray1973].

Chern dimostrò il teorema di Gauss-Bonnet per varietà riemanniane chiuse orientabili di dimensione pari senza un embedding [@chern1944]. L'@exr:rcur-chern lo fa in dimensione $2$.

## Dove porta

Il Capitolo 5 misura come si allontanano le geodetiche, con $R$ nell'equazione di Jacobi, e limita la densità di volume con $\operatorname{Ric}$. Il Capitolo 7 limita il diametro di una varietà completa quando $\operatorname{Ric}$ ha una minorazione positiva. Il Capitolo 10 trova tutte le varietà complete a curvatura costante, e il Capitolo 11 calcola la curvatura degli spazi simmetrici. G11 dimostra il teorema di Gauss-Bonnet-Chern in dimensioni pari.

## Altri libri

[@lee2018, Capitoli 7 e 8] e [@docarmo1992, Capitoli 4 e 6] trattano curvatura e sottovarietà. [@petersen2016, Capitoli 3 e 4] contiene molti esempi calcolati. [@oneill1983, Capitoli 3, 4 e 7] lavora con metriche di qualsiasi segnatura. Confronta prima i segni di $R$ (@pit:rcur-sign).

Mathlib ha la connessione di Levi-Civita, ma non ha ancora il tensore di curvatura di una connessione [@mathlib2026].
