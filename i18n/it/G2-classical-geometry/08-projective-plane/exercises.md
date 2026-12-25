---
title: Esercizi
source: content/G2-classical-geometry/08-projective-plane/exercises.md
source_hash: "9604ca57"
translator: agent
reviewed_by: ""
---

::: exercise exr:rpp-join-example {level=1}
Trova la retta per i punti $[1 : 2 : 1]$ e $[0 : 1 : 3]$ di $\mathbf{P}^2(\mathbb{R})$. Dove incontra la retta all'infinito $z = 0$?
:::

::: exercise exr:rpp-infinity-example {level=1}
Trova il punto all'infinito della retta $y = 2x + 1$ di $\mathbb{R}^2$. Quali altre rette di $\mathbb{R}^2$ ci passano?
:::

::: exercise exr:rpp-f5-count {level=1}
Quanti punti e quante rette ha $\mathbf{P}^2(\mathbb{F}_5)$? Quanti punti ha ciascuna retta, e quanti di essi stanno sulla retta $z = 0$?
:::

::: exercise exr:rpp-dual-pappus {level=2}
Enuncia il duale del @thm:rpp-pappus. Disegna una figura della configurazione duale in $\mathbb{R}^2$.
:::

::: exercise exr:rpp-order-two {level=2}
Dimostra che ogni piano proiettivo di ordine $2$ è isomorfo al piano di Fano. Togli una retta e usa il @thm:rpp-affine-completion e i piani affini di ordine $2$ del Capitolo 1.
:::

::: exercise exr:rpp-affine-minus-line {level=2}
Dimostra il punto 2 del @thm:rpp-affine-completion. Mostra prima che due rette $m, m' \ne \ell$ sono parallele nel piano che resta esattamente quando si incontrano su $\ell$.
:::

::: exercise exr:rpp-desargues-special {level=2}
Nella carta $z = 1$ di $\mathbf{P}^2(\mathbb{R})$ poni $O = (0, 0)$, $A = (1, 0)$, $B = (0, 1)$, $C = (1, 1)$ e $A' = (2, 0)$, $B' = (0, 3)$, $C' = (2, 2)$. Verifica che i triangoli sono in prospettiva da $O$. Trova i punti $P$, $Q$, $R$ del @thm:rpp-desargues e la retta per essi.
:::

::: exercise exr:rpp-f7-pappus {level=2 compute=true}
Usa il pacchetto `examples/G2/projective` per elencare le $57$ rette di $\mathbf{P}^2(\mathbb{F}_7)$ con i rispettivi punti. Scegli due rette e tre punti su ciascuna, calcola i tre punti $C_{ij}$ del @thm:rpp-pappus e verifica che sono allineati. Poi conta le configurazioni su tutte le coppie di rette.
:::

::: exercise exr:rpp-desargues-lift {level=3}
Dimostra il @thm:rpp-desargues dalla @prop:rpp-desargues-space. Considera $\mathbf{P}^2(F)$ come il piano $w = 0$ di $\mathbf{P}^3(F)$. Scegli un punto $S$ fuori da questo piano, e un punto $B''$ sulla retta $SB$ diverso da $S$ e $B$. Mostra che la retta $OB''$ incontra la retta $SB'$ in un punto $B'''$. Applica la proposizione ai triangoli $AB''C$ e $A'B'''C'$, e proietta da $S$ sul piano.
:::

::: exercise exr:rpp-moulton-fails {level=3}
Nel piano di Moulton dell'@ex:rpp-moulton-plane poni $O = (-2, 1)$, $A = (-2, 2)$, $B = (0, 5)$, $C = (1, 3)$ e $A' = (-2, 4)$, $B' = (2, 9)$, $C' = (\frac{5}{2}, 4)$. Mostra che i triangoli sono in prospettiva da $O$ nel piano di Moulton. Trova $P$, $Q$ e $R$, e mostra che non stanno su un'unica retta di Moulton.
:::

::: exercise exr:rpp-counting-axioms {level=3}
Sia $n \ge 2$. Una struttura di incidenza finita ha $n^2 + n + 1$ punti, ogni retta ha $n + 1$ punti, ogni punto appartiene a $n + 1$ rette, e due punti distinti appartengono a esattamente una retta. Dimostra che due rette distinte si incontrano in esattamente un punto.
:::

::: exercise exr:rpp-fano-axiom {level=3}
Un quadrangolo completo ha quattro vertici e sei lati. I suoi tre punti diagonali sono i punti d'incontro dei lati opposti: $AB \cap CD$, $AC \cap BD$, $AD \cap BC$. Per il quadrangolo con vertici $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[0 : 0 : 1]$, $[1 : 1 : 1]$ in $\mathbf{P}^2(F)$, dimostra che i punti diagonali sono allineati se e solo se $1 + 1 = 0$ in $F$. Verifica il caso $F = \mathbb{F}_2$ nella @fig:rpp-fano.
:::

::: exercise exr:rpp-desargues-space-converse {level=4 source=field1987}
Desargues lavorò prima nello spazio. Siano $ABC$ e $A'B'C'$ triangoli in due piani distinti di $\mathbf{P}^3(F)$, con $A \ne A'$, $B \ne B'$, $C \ne C'$. Supponiamo che $AB$ e $A'B'$ si incontrano, che $AC$ e $A'C'$ si incontrano, e che $BC$ e $B'C'$ si incontrano. Dimostra che le rette $AA'$, $BB'$, $CC'$ passano per un punto.
:::

::: exercise exr:rpp-moulton-affine {level=4 source=moulton1902}
Dimostra che il piano di Moulton è un piano affine. Mostra che due punti appartengono a esattamente una retta di Moulton, e che per un punto fuori da una retta passa esattamente una parallela. Prendi come pendenza di una retta spezzata la sua pendenza sopra l'asse $x$.
:::

::: exercise exr:rpp-bruck-ryser {level=4 source=bruck1949}
Elenca i numeri $n \le 30$ che non sono potenze di un primo. Quali di essi il teorema di Bruck e Ryser esclude come ordini di piani proiettivi? Per quali di essi la questione è ancora aperta, dato che l'ordine $10$ è escluso [@lam1991]?
:::

::: exercise exr:rpp-incidence-matrix {level=4 source=lam1991}
Numera i punti e le rette di un piano proiettivo di ordine $n$ da $1$ a $N = n^2 + n + 1$. La matrice di incidenza $M$ ha $1$ in riga $i$ e colonna $j$ se il punto $i$ appartiene alla retta $j$, e $0$ altrimenti. Dimostra che $M M^{T} = nI + J$, dove $J$ è la matrice con tutti gli elementi uguali a $1$. Deduci che $M$ è invertibile su $\mathbb{R}$. La ricerca di Lam ha studiato il codice su $\mathbb{F}_2$ generato dalle righe di $M$ per $n = 10$.
:::

## Parliamone

- Il piano proiettivo aggiunge punti che nessuno può raggiungere. La retta all'infinito è una proprietà dello spazio o una proprietà dei disegni dello spazio? Quale risposta dà il modello delle rette per l'origine?
- Il teorema di Pappo è un enunciato solo su punti e rette, eppure stabilisce se la moltiplicazione è commutativa. Quali altre proprietà dei numeri potrebbe rilevare un enunciato su punti e rette?
