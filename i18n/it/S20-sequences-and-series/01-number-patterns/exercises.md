---
title: Esercizi
source: content/S20-sequences-and-series/01-number-patterns/exercises.md
source_hash: "8538f06b"
translator: agent
reviewed_by: ""
---

::: exercise exr:npt-first-terms {level=1}
Scrivi i primi cinque termini di ciascuna successione.

(a) $a_n = 3n - 1$ (b) $b_n = n^2 + 1$ (c) $c_n = (-1)^n n$ (d) $d_n = \frac{1}{n + 1}$
:::

::: exercise exr:npt-find-formula {level=1}
Trova una formula per l'$n$-esimo termine di ciascuna successione.

(a) $4, 8, 12, 16, \dots$ (b) $10, 7, 4, 1, \dots$ (c) $\frac12, \frac23, \frac34, \frac45, \dots$ (d) $-1, 1, -1, 1, \dots$ (e) $2, 5, 10, 17, 26, \dots$
:::

::: exercise exr:npt-step-formula {level=1}
Tom parte da 7 francobolli e ne compra 5 ogni mese. Scrivi i primi cinque termini della sua successione di francobolli, una formula per l'$n$-esimo termine e il termine $a_{50}$.
:::

::: exercise exr:npt-is-term {level=1}
(a) 150 è un termine di $a_n = 4n + 2$? E 152?

(b) 72 è un termine di $b_n = n^2 - n$? E 80?
:::

::: exercise exr:npt-table {level=1}
Scrivi le differenze e le seconde differenze di $3, 4, 7, 12, 19, 28$. Poi trova una formula di secondo grado per la successione.
:::

::: exercise exr:npt-dots-line {level=1}
Disegna i punti di $a_n = 10 - 3n$ per $n = 1, \dots, 5$. Su quale retta stanno? Qual è la sua pendenza?
:::

::: exercise exr:npt-up-down {level=1}
Quali successioni crescono, quali decrescono e quali non fanno nessuna delle due cose?

(a) $5 - 2n$ (b) $\frac{1}{n^2}$ (c) $n^2 - 4n$ (d) $\frac{n - 1}{n}$
:::

::: exercise exr:npt-sticks {level=2}
La @fig:npt-sticks mostra triangoli fatti di fiammiferi. I triangoli di lato 1, 2, 3 e 4 usano 3, 9, 18 e 30 fiammiferi. Trova una formula di secondo grado per il numero di fiammiferi del triangolo di lato $n$. Quanti fiammiferi usa il triangolo di lato 10?
:::

::: figure fig:npt-sticks {fig=s20-npt-sticks width=0.85}
Triangoli di lato 1, 2, 3 e 4, fatti di fiammiferi. Usano 3, 9, 18 e 30 fiammiferi.
:::

::: exercise exr:npt-three {level=2}
Una successione ha una formula di secondo grado, con $a_1 = 2$, $a_2 = 7$, $a_3 = 16$. Trova la formula in due modi: con le seconde differenze e con un sistema di tre equazioni. Poi calcola $a_{10}$.
:::

::: exercise exr:npt-cubes {level=2}
(a) Scrivi i primi sei cubi $1, 8, 27, \dots$ e le loro differenze, seconde differenze e terze differenze.

(b) Dimostra che le differenze di $a_n = n^3$ sono $3n^2 + 3n + 1$, e che tutte le terze differenze valgono 6.
:::

::: exercise exr:npt-pancake {level=2}
Con dei tagli rettilinei, una frittella rotonda si divide al massimo in 2, 4, 7 e 11 pezzi con 1, 2, 3 e 4 tagli. Supponiamo che le seconde differenze restino 1. Trova una formula per il numero massimo di pezzi con $n$ tagli, e il valore per 10 tagli.
:::

::: exercise exr:npt-hundred {level=2}
Trova una formula i cui primi quattro termini siano $1, 4, 9, 16$ e il cui quinto termine sia 100.
:::

::: exercise exr:npt-big-term {level=2}
990 è un termine di $a_n = n^2 - 3n$? E 1000? Indica la posizione di ciascun termine che trovi.
:::

::: exercise exr:npt-towards-two {level=2}
Sia $a_n = \frac{2n + 1}{n + 3}$.

(a) Dimostra che la successione cresce.

(b) Dimostra che $a_n < 2$ per ogni $n$.

(c) Da quale posizione in poi $a_n$ dista da 2 meno di $0.01$?
:::

::: exercise exr:npt-ratios {level=2}
Usa il criterio del rapporto. Da quale posizione in poi ciascuna successione decresce?

(a) $\frac{n}{3^n}$ (b) $\frac{2^n}{n!}$, con $n! = 1 \cdot 2 \cdots n$
:::

::: exercise exr:npt-no-quadratic {level=2}
Dimostra che nessuna formula $pn^2 + qn + r$ dà $2^n$ per ogni $n \ge 1$. Usa la @prop:npt-quadratic.
:::

::: exercise exr:npt-third {level=3}
Sia $(a_n)$ una successione le cui terze differenze sono tutte uguali al numero $s$. Dimostra che $a_n = \frac{s}{6}n^3 + pn^2 + qn + r$ per certi numeri $p$, $q$ e $r$.
:::

::: exercise exr:npt-hexagons {level=3}
I numeri esagonali centrati $1, 7, 19, 37, \dots$ contano punti in esagoni: un punto al centro, poi anelli di 6, 12, 18, ... punti attorno. Dimostra che l'esagono $n$ ha $3n^2 - 3n + 1$ punti, per ogni $n$.
:::

::: exercise exr:npt-sums {level=3}
Sia $(a_n)$ una successione a differenze costanti, e sia $S_n = a_1 + a_2 + \dots + a_n$ la somma dei suoi primi $n$ termini. Dimostra che $(S_n)$ ha seconde differenze costanti. Usa questo risultato per trovare una formula per $1 + 2 + \dots + n$.
:::

## Parliamone

1. Un rompicapo chiede il termine successivo di $2, 4, 6, \dots$. Un amico dice 10 e dà una regola che si adatta. Ha ragione l'amico? Che cosa rende buona una risposta a un rompicapo del genere?
2. Cerca i termini $1, 2, 4, 8, 16, 31$ nella *On-Line Encyclopedia of Integer Sequences* su oeis.org. Quali problemi portano a questa successione?
3. Progetto. Crea il tuo schema di tessere o punti. Conta le prime cinque figure, trova una formula con le differenze e dimostra la formula con un disegno, come fanno i colori della scacchiera per le tessere di questo capitolo.
