---
title: Triangolazioni
source: content/G4-manifolds/04-partitions-whitney/08-pou-link-g3.md
source_hash: "2f62df41"
translator: agent
reviewed_by: ""
---

Una superficie può essere suddivisa in triangoli, e una varietà di dimensione $n$ in simplessi di dimensione $n$. Questa sezione afferma che ogni varietà liscia può essere suddivisa in questo modo, con simplessi lisci, e mette in relazione il risultato con le triangolazioni delle superfici usate in G3.

## Triangolazioni lisce

Un simplesso di dimensione $k$ in $\mathbb{R}^N$ è l'inviluppo convesso di $k + 1$ punti in posizione generale: un segmento, un triangolo, un tetraedro, e così via. Un complesso simpliciale $K$ è una famiglia di simplessi in $\mathbb{R}^N$ che contiene le facce dei suoi elementi e in cui due elementi si incontrano in una faccia comune oppure non si incontrano affatto. Inoltre, ogni punto ha un intorno che incontra un numero finito di elementi. La loro unione $\lvert K \rvert$ è un sottoinsieme chiuso di $\mathbb{R}^N$.

::: definition def:pou-triangulation (Triangolazione di una varietà) {lean="none: this library has no triangulations of manifolds yet"}
Sia $M$ una varietà liscia di dimensione $n$. Una **triangolazione di una varietà** $M$ è un complesso simpliciale $K$ con un omeomorfismo $t \colon \lvert K \rvert \to M$. È liscia quando la restrizione di $t$ a ogni simplesso chiuso $\sigma$ di $K$ si estende a un'applicazione liscia su un intorno di $\sigma$ nel suo piano. Questa applicazione deve avere differenziale iniettivo in ogni punto di $\sigma$.
:::

Il toro di rotazione ammette una triangolazione liscia con $9$ vertici: dividi il quadrato degli angoli $[0, 2\pi]^2$ in una griglia $3 \times 3$ di quadrati e taglia ogni quadrato lungo una diagonale. Poi manda i $18$ triangoli sul toro. La griglia richiede $3$ quadrati in ogni direzione. Con $2$, due triangoli diversi avrebbero gli stessi tre vertici, cosa che un complesso simpliciale non consente.

::: theorem thm:pou-triangulation (Le varietà lisce ammettono triangolazioni) {lean="none: Mathlib has no triangulations of manifolds"}
Ogni varietà liscia ammette una triangolazione liscia. Due triangolazioni lisce di una stessa varietà ammettono suddivisioni isomorfe come complessi simpliciali.
:::

Cairns dimostrò l'esistenza per le varietà compatte nel 1935 [@cairns1935], e Whitehead diede il teorema generale con l'unicità nel 1940 [@whitehead1940]. La dimostrazione realizza $M$ in $\mathbb{R}^N$ con il @thm:pou-whitney, suddivide $\mathbb{R}^N$ in piccoli cubi in posizione generale rispetto a $M$, e usa la trasversalità per triangolare le parti di $M$ dentro ogni cubo. Non la riportiamo. Le varietà topologiche di dimensione $4$ o superiore possono non avere triangolazioni, quindi qui la struttura liscia conta.

## Triangolazioni delle superfici in G3 {#sec:pou-link-g3-surfaces link=G3}

G3 aveva bisogno di triangolazioni di una superficie regolare compatta per il suo teorema globale di Gauss e Bonnet, e ne ha assunto l'esistenza dalla topologia (@thm:ggb-triangulations-exist). Una superficie regolare è una varietà liscia di dimensione $2$, per il Capitolo 1. Quindi il @thm:pou-triangulation fornisce una triangolazione liscia di essa, con triangoli i cui lati sono archi lisci e i cui differenziali sono iniettivi, come G3 richiede per le sue [[triangulation-of-surface|triangolazioni]]. Per far stare ogni triangolo in uno degli aperti di un ricoprimento dato, si suddivide: la suddivisione baricentrica di una triangolazione ripetuta un numero sufficiente di volte produce triangoli piccoli quanto si vuole.

La [[euler-characteristic|caratteristica di Eulero]] $V - E + F$ di G3 (@def:ggb-euler-characteristic) si calcola a partire da una triangolazione di questo tipo. Per la triangolazione del toro qui sopra, $V - E + F = 9 - 27 + 18 = 0$. G3 ha dimostrato che il numero non dipende dalla triangolazione, per il teorema di Gauss e Bonnet (@thm:ggb-chi-invariant). Il Capitolo 10 la legge dalla coomologia di de Rham, come somma alternata di dimensioni di spazi vettoriali che la varietà determina, senza alcuna triangolazione.

::: check chk:pou-link-g3
1. Il bordo di un tetraedro è un complesso simpliciale la cui unione è omeomorfa a $S^2$. Conta i suoi vertici, spigoli e triangoli, e calcola $V - E + F$.
2. Perché la triangolazione del toro qui sopra ha $27$ spigoli?
3. Sia $K$ il bordo del quadrato con vertici $(\pm 1, \pm 1)$, con quattro spigoli, e $t(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert$. L'applicazione $t$ è una triangolazione liscia di $S^1$?
:::
