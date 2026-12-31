---
title: Riepilogo
source: content/G7-algebraic-varieties/04-dimension-of-varieties/summary.md
source_hash: "ebc44e9d"
translator: agent
reviewed_by: ""
---

- La dimensione di una varietà è la lunghezza massima di una catena di sottoinsiemi chiusi irriducibili (@def:vdim-dimension). Per una varietà irriducibile è il grado di trascendenza del campo delle funzioni, e tutte le catene non raffinabili hanno questa lunghezza (@thm:vdim-trdeg).
- Gli aperti non vuoti di una varietà irriducibile, le varietà birazionali e le chiusure proiettive hanno la stessa dimensione. Le dimensioni dei prodotti si sommano (@prop:vdim-product), e il cono affine ne ha una in più (@lem:vdim-cone).
- Un morfismo finito è chiuso, ha fibre finite e conserva la dimensione degli insiemi chiusi (@prop:vdim-finite). Le fibre finite non bastano per un morfismo finito (@pit:vdim-finite-fibres), ma su una varietà proiettiva sì (@prop:vdim-finite-fibres).
- Ogni varietà proiettiva di dimensione $r$ ammette un morfismo suriettivo finito su $\mathbb{P}^r$, dato da forme lineari (@thm:vdim-projection).
- Se un'equazione non è $0$ su una varietà irriducibile di dimensione $r$, ogni componente del suo insieme degli zeri ha dimensione $r - 1$ (@thm:vdim-hypersurface). Con $m$ equazioni ogni componente ha dimensione almeno $r - m$ (@cor:vdim-many-equations).
- In $\mathbb{A}^n$ e $\mathbb{P}^n$ le componenti di $X \cap Y$ hanno dimensione almeno $r + s - n$. In $\mathbb{P}^n$ l'intersezione non è vuota se $r + s \ge n$ (@thm:vdim-intersection).
- Le fibre di un morfismo dominante tra varietà irriducibili hanno dimensione almeno $r - s$, con uguaglianza su un aperto non vuoto (@thm:vdim-fibres). Le immagini sono costruibili (@prop:vdim-image).
- Un morfismo chiuso e suriettivo verso una varietà irriducibile, con fibre irriducibili tutte della stessa dimensione, ha un dominio irriducibile (@thm:vdim-irreducible). Le matrici di rango al più $r$ formano una varietà irriducibile di codimensione $(m - r)(n - r)$ (@prop:vdim-determinantal).
- Ogni varietà irriducibile è birazionale a un'ipersuperficie (@thm:vdim-hypersurface-model).
- La cubica sghemba è l'insieme degli zeri di due forme, ma il suo ideale richiede tre generatori (@prop:vdim-twisted-cubic). Su $\mathbb{F}_q$ una varietà di dimensione $r$ irriducibile su $k$ ha circa $q^r$ punti (@sec:vdim-computing).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\dim X$ | la dimensione della varietà $X$, con $\dim \emptyset = -1$ | @sec:vdim-definition |
| $\pi_p$ | la proiezione dal punto $p$ | @sec:vdim-finite |
| $M_r$ | la varietà delle matrici $m \times n$ di rango al più $r$ | @sec:vdim-irreducible |
