---
title: Varietà proiettive
source: content/G7-algebraic-varieties/02-projective-varieties/index.md
source_hash: "ecd57629"
translator: agent
reviewed_by: ""
---

Punta una torcia contro un muro. Il bordo della luce è un'ellisse e, quando sposti la torcia lungo il muro, si apre in una parabola e poi in un ramo di iperbole. La luce è sempre un unico cono, e il muro è un piano che lo taglia (@fig:pvar-opening). A scuola le tre curve hanno tre nomi e tre equazioni. Sono tre curve, o tre viste di una sola?

::: figure fig:pvar-opening {fig=g7-pvar-opening width=0.95}
Il cono $x^2 + y^2 = z^2$ e tre piani. Il piano in (a) lo taglia secondo un'ellisse, quello in (b) secondo una parabola e quello in (c) secondo un'iperbole. Ogni retta del cono incontra ogni piano in al più un punto.
:::

Un punto del muro è una retta per la lampada. Così dimentichiamo il muro e teniamo le rette. L'insieme di tutte le rette per $0$ in $k^{n+1}$ è lo spazio proiettivo $n$-dimensionale. Contiene lo spazio affine $\mathbb{A}^n$ della @def:avar-affine-space, e ha punti in più, i punti all'infinito, dove si incontrano le rette parallele. In questo spazio l'ellisse, la parabola e l'iperbole sono un'unica curva. Differiscono solo per i punti che il piano del disegno non mostra.

Questo capitolo costruisce lo spazio proiettivo e i suoi insiemi di zeri. Due teoremi trasportano qui il dizionario del @thm:avar-dictionary: il Nullstellensatz per gli ideali omogenei, e la descrizione di ciò che una varietà affine guadagna all'infinito. Il guadagno è un insieme di enunciati senza eccezioni. Due rette in un piano si incontrano sempre, una retta incontra una conica in due punti se contiamo bene, e c'è una sola conica di rango $3$ a meno di un cambio di coordinate, se $\operatorname{char} k \ne 2$.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare con le coordinate omogenee, e passare dallo spazio proiettivo ai suoi pezzi affini standard;
- usare il Nullstellensatz proiettivo per stabilire se delle forme hanno uno zero comune, e per trovare l'ideale di una varietà proiettiva;
- trovare la chiusura proiettiva di una varietà affine e i suoi punti all'infinito, e dire perché le equazioni dei generatori potrebbero non bastare;
- classificare le quadriche per rango, in ogni caratteristica tranne $2$;
- dimostrare che tre quadriche definiscono la cubica sghemba, e che due non lo fanno;
- portare punti in posizione lineare generale con un'applicazione proiettiva, e trovare la conica per cinque punti;
- contare i punti di una varietà proiettiva su un campo finito.

## Prerequisiti

Dal Capitolo 1 ti servono lo spazio affine con la sua topologia di Zariski (@def:avar-affine-space, @def:avar-topology), l'ideale $I(X)$ di una varietà e le varietà irriducibili (@def:avar-irreducible). Da A4 ti servono gli [[affine-variety|insiemi di zeri]] del Capitolo 11, e la fattorizzazione unica in un [[multivariate-polynomial-ring|anello di polinomi]] (Capitolo 5). Da A7 ti serve il [[radical-of-ideal|radicale]] di un ideale, gli [[noetherian-space|spazi noetheriani]] e le [[irreducible-component|componenti irriducibili]] (Capitolo 1), e il [[hilbert-nullstellensatz|Nullstellensatz di Hilbert]] (Capitolo 6). Da A1 ti serve la dimensione di una somma di [[subspace|sottospazi]] (Capitolo 5), e da A2 la forma diagonale di una matrice simmetrica a meno di [[congruent-matrices|congruenza]] (Capitolo 10). I conti alla fine usano i [[finite-field|campi finiti]] di A5 (Capitolo 5).
