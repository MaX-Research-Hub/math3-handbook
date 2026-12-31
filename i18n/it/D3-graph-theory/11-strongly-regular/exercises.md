---
title: Esercizi
source: content/D3-graph-theory/11-strongly-regular/exercises.md
source_hash: "04777751"
translator: agent
reviewed_by: ""
---

::: exercise exr:srg-check-parameters {level=1 compute=true}
Stabilisci quali di questi grafi sono fortemente regolari e trova i parametri di quelli che lo sono: il ciclo $C_6$, il cubo $Q_3$, il grafo bipartito completo $K_{4,4}$ e il grafo delle linee di $K_{3,3}$. Controlla le tue risposte con `Parameters` in `examples/D3/srg`.
:::

::: exercise exr:srg-degree-two {level=1}
Trova tutti i grafi fortemente regolari connessi di grado 2.
:::

::: exercise exr:srg-squares-29 {level=1 compute=true}
Elenca i quadrati modulo 29 e trova i parametri e gli autovalori di $P(29)$. Controlla i parametri con un programma.
:::

::: exercise exr:srg-rook-line-graph {level=2}
Dimostra che il grafo delle torri della scacchiera $m \times m$ è il grafo delle linee di $K_{m,m}$. Quale grafo ha come grafo delle linee $T(m)$?
:::

::: exercise exr:srg-clebsch {level=2 compute=true}
Il grafo di Clebsch ha come vertici le 16 parole binarie di lunghezza 4, e due parole sono adiacenti quando differiscono in esattamente una posizione o in tutte e quattro.

1. Dimostra che è fortemente regolare con parametri $(16, 5, 0, 2)$.
2. Dimostra che i vicini di un vertice inducono un grafo senza archi, e che i 10 vertici a distanza 2 inducono il grafo di Petersen.
3. Controlla entrambi i fatti con un programma.
:::

::: exercise exr:srg-families-spectra {level=2}
1. Dimostra che il grafo delle torri della scacchiera $m \times m$ ha autovalori $2(m - 1)$, $m - 2$ e $-2$, con molteplicità $1$, $2(m - 1)$ e $(m - 1)^2$.
2. Dimostra che $T(m)$ ha autovalori $2(m - 2)$, $m - 4$ e $-2$, con molteplicità $1$, $m - 1$ e $m(m - 3)/2$.
:::

::: exercise exr:srg-disconnected {level=2}
Sia $G$ fortemente regolare con parametri $(n, k, a, c)$.

1. Dimostra che $G$ è connesso se e solo se $c > 0$, e che in tal caso il suo diametro è 2.
2. Dimostra che se $c = 0$, allora $G$ è un'unione disgiunta di copie di $K_{k + 1}$.
3. Dimostra che il complemento di $G$ è connesso se e solo se $c < k$. Descrivi $G$ quando $c = k$.
:::

::: exercise exr:srg-minus-one {level=2}
Sia $p$ un primo con $p \equiv 3 \pmod 4$. Dimostra che $-1$ non è un quadrato modulo $p$. Usa il piccolo teorema di Fermat (@thm:fermat-little).
:::

::: exercise exr:srg-converse {level=3}
Sia $G$ un grafo $k$-regolare connesso con esattamente tre autovalori distinti. Dimostra che $G$ è fortemente regolare. Parti dalla seconda parte dell'@exr:gmx-three-eigenvalues.
:::

::: exercise exr:srg-paley-tournament {level=3}
Sia $p$ un primo con $p \equiv 3 \pmod 4$. Disegna un arco da $x$ a $y$ quando $y - x$ è un quadrato non nullo modulo $p$.

1. Dimostra che questo dà un torneo in cui ogni vertice ha grado uscente $(p - 1)/2$.
2. Dimostra che per ogni coppia di vertici $x$ e $y$, esattamente $(p - 3)/4$ vertici $z$ ricevono archi sia da $x$ sia da $y$.
:::

::: exercise exr:srg-infinite-friendship {level=3}
Sia $G_0 = C_5$. Per $i \ge 0$, costruisci $G_{i + 1}$ da $G_i$ come segue: per ogni coppia di vertici di $G_i$ senza un vicino comune in $G_i$, aggiungi un nuovo vertice adiacente a entrambi. Sia $G$ l'unione di tutti i $G_i$. Dimostra che $G$ è un grafo dell'amicizia infinito che non è un mulino a vento.
:::

::: exercise exr:srg-hs-girth {level=3 compute=true}
Costruisci il grafo di Hoffman-Singleton a partire dai pentagoni e pentagrammi della @sec:srg-moore. Controlla con un programma che ha parametri $(50, 7, 0, 1)$ e calibro 5. Poi usa la stima del rapporto, l'@eq:gmx-ratio-bound, per dimostrare che non ha insiemi indipendenti con più di 15 vertici.
:::

::: exercise exr:srg-hs-paper {level=4}
A. J. Hoffman e R. R. Singleton studiarono anche i grafi di Moore di diametro 3 [@hoffmansingleton1960]. Un grafo di questo tipo è $k$-regolare, ha diametro 3 e calibro 7, e ha $1 + k + k(k - 1) + k(k - 1)^2$ vertici. Leggi la loro dimostrazione che l'unico è $C_7$, e confronta il loro uso degli autovalori con il @thm:srg-hoffman-singleton.
:::

::: exercise exr:srg-bose-paper {level=4}
R. C. Bose introdusse il termine grafo fortemente regolare [@bose1963]. Trova la sua definizione e la sua forma della relazione tra parametri, l'@eq:srg-relation, e spiega come una geometria parziale dà un grafo fortemente regolare.
:::

::: exercise exr:srg-huneke-paper {level=4}
C. Huneke diede una dimostrazione del teorema dell'amicizia che non usa autovalori [@huneke2002]. Sia $G$ un grafo dell'amicizia $k$-regolare con $k \ge 3$, tale che $A^2 = (k - 1)I + J$ e $n = k^2 - k + 1$.

1. Sia $p$ un primo che divide $k - 1$. Dimostra che $A^p \equiv J \pmod p$, elemento per elemento, e deduci $\operatorname{tr} A^p \equiv 1 \pmod p$.
2. Dimostra che il numero di passeggiate chiuse di lunghezza $p$ è un multiplo di $p$, ruotando ciascuna passeggiata.
3. Concludi che $k - 1$ non ha divisori primi, e completa la dimostrazione.
:::

::: exercise exr:srg-ers-paper {level=4}
P. Erdős, A. Rényi e V. T. Sós enunciarono il teorema dell'amicizia in un'altra forma [@erdos1966]. Se ogni coppia di vertici di un grafo finito è unita da un cammino di lunghezza 2 e il grafo non ha 4-cicli, allora il grafo è formato da triangoli con un vertice comune. Dimostra che questa forma è equivalente al @thm:srg-friendship. Poi trova il teorema nel loro articolo, e confronta la loro dimostrazione con la nostra.
:::
