---
title: Grassmanniane
source: content/G7-algebraic-varieties/10-grassmannians/index.md
source_hash: "049b3a0e"
translator: agent
reviewed_by: ""
---

Prendi quattro rette nello spazio, in posizione generale. Quante rette le incontrano tutte e quattro? Sul campo dei numeri complessi la risposta è due (@fig:grsm-opening). Il problema diventa un breve calcolo in un altro spazio, dove ogni punto rappresenta una retta.

::: figure fig:grsm-opening {fig=g7-grsm-opening width=0.72}
Quattro rette nello spazio, disegnate tratteggiate, e le due rette che le incontrano tutte, disegnate in grassetto. Gli otto punti sono i punti comuni. Sono le rette dell'@ex:grsm-golden dopo un'applicazione proiettiva che porta al finito tutti i punti della figura.
:::

## Obiettivi

Dopo questo capitolo potrai:

- descrivere un sottospazio con le sue coordinate di Plücker e trovare il sottospazio a partire dalle coordinate;
- usare le carte di una grassmanniana per determinarne la dimensione e dimostrare che è liscia e irriducibile;
- stabilire con la quadrica di Klein se due rette si incontrano, e descrivere fasci, rette per un punto e rette in un piano;
- costruire una varietà di incidenza, determinarne la dimensione e usarla per dimostrare che ogni superficie cubica contiene una retta;
- elencare le celle di Schubert di una grassmanniana e contarne i punti su un campo finito;
- trovare tutte le rette che incontrano quattro rette date e verificare la risposta con il calcolo di Schubert.

## Prerequisiti

Da questo libro servono i primi cinque capitoli.

- Capitolo 1: insiemi irriducibili, funzioni regolari su varietà affini.
- Capitolo 2: varietà proiettive e Nullstellensatz proiettivo.
- Capitolo 3: morfismi, sottoinsiemi chiusi di prodotti e immagine chiusa di una varietà proiettiva.
- Capitolo 4: la dimensione delle fibre (@thm:vdim-fibres) e il criterio per una varietà irriducibile (@thm:vdim-irreducible).
- Capitolo 5: punti lisci e forme differenziali.

Da A2 servono la potenza esterna $\Lambda^r V$, i [[decomposable-k-vector|vettori decomponibili]] e le [[plucker-coordinates|coordinate di Plücker]] (Capitolo 12), e le forme bilineari (Capitolo 10). Da A1 serve la [[echelon-form|forma a scalini]] di una matrice, i determinanti e gli [[eigenvector|autovettori]].
