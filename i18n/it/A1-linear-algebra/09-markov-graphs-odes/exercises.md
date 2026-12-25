---
title: Esercizi
source: content/A1-linear-algebra/09-markov-graphs-odes/exercises.md
source_hash: "45075422"
translator: agent
reviewed_by: ""
---

::: exercise exr:mk-steady-two {level=1}
Trova gli autovalori e gli stati stazionari di queste matrici stocastiche. Quali catene convergono al loro stato stazionario da ogni stato iniziale?

1. $\begin{bmatrix} 0.8 & 0.3 \\ 0.2 & 0.7 \end{bmatrix}$
2. $\begin{bmatrix} 0.5 & 0.25 \\ 0.5 & 0.75 \end{bmatrix}$
3. $\begin{bmatrix} 1 & 0.4 \\ 0 & 0.6 \end{bmatrix}$
:::

::: exercise exr:mk-weather-days {level=1}
Nella catena del tempo dell'@ex:mk-weather, oggi piove. Trova le probabilità di sole, nuvole e pioggia domani e dopodomani, prima con $P$ e poi con la formula $P^k\mathbf{x} = \mathbf{q} + 0.4^k(\mathbf{x} - \mathbf{q})$.
:::

::: exercise exr:dyn-solve-two {level=1}
Risolvi ogni sistema con gli autovettori della sua matrice, e verifica la soluzione per $t = 0$ e nell'equazione.

1. $\mathbf{x}' = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}\mathbf{x}$, $\mathbf{x}(0) = (2, 0)$
2. $\mathbf{x}' = \begin{bmatrix} -4 & 2 \\ 1 & -3 \end{bmatrix}\mathbf{x}$, $\mathbf{x}(0) = (0, 3)$
:::

::: exercise exr:lap-star {level=1}
Il grafo a stella ha il vertice 1 unito a ciascuno dei vertici 2, 3 e 4, e nessun altro arco. Orienta ogni arco in modo che esca dal vertice 1. Scrivi la matrice di incidenza $B$ e il laplaciano $L$, verifica che $L = B^{\mathsf T}B$, e trova $N(L)$. Dimostra che $(0, 1, -1, 0)$ e $(3, -1, -1, -1)$ sono autovettori di $L$, e trova tutti e quattro gli autovalori.
:::

::: exercise exr:dyn-exp-compute {level=1}
Calcola $e^{tA}$ per ogni matrice.

1. $\begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}$
2. $\begin{bmatrix} 0 & 2 \\ 0 & 0 \end{bmatrix}$
3. $\begin{bmatrix} 0 & -3 \\ 3 & 0 \end{bmatrix}$
4. $\begin{bmatrix} 3 & 1 \\ 0 & 3 \end{bmatrix}$
:::

::: exercise exr:mk-population {level=2}
Tre compagnie telefoniche si dividono un mercato. Ogni anno le compagnie 1 e 2 mantengono l'80% dei loro clienti, e la compagnia 3 il 50%. La compagnia 1 perde il 10% dei suoi clienti a favore di ciascuna delle altre. La compagnia 2 perde il 10% a favore di ciascuna delle altre. La compagnia 3 perde il 10% a favore della compagnia 1 e il 40% a favore della compagnia 2. Scrivi la matrice stocastica, trova le quote a lungo termine delle tre compagnie, e spiega perché le quote non dipendono dalle quote di oggi.
:::

::: exercise exr:lap-path-cycle {level=2}
1. Scrivi il laplaciano del cammino $1 - 2 - 3 - 4$. Dimostra che $(1, -1, -1, 1)$ è un autovettore per l'autovalore 2. Sapendo che $2 - \sqrt2$ è anch'esso un autovalore, trova tutti e quattro gli autovalori.
2. Scrivi il laplaciano del ciclo $1 - 2 - 3 - 4 - 1$, trova i suoi autovalori e una base di autovettori.
3. Quale dei due grafi ha la connettività algebrica maggiore? Spiega la risposta a parole.
:::

::: exercise exr:dyn-classify {level=2}
Stabilisci dalla traccia e dal determinante che tipo di ritratto di fase ha $\mathbf{x}' = A\mathbf{x}$, e se è stabile.

1. $\begin{bmatrix} 1 & 2 \\ 3 & 0 \end{bmatrix}$
2. $\begin{bmatrix} -1 & 3 \\ -3 & -1 \end{bmatrix}$
3. $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$
4. $\begin{bmatrix} 0 & -2 \\ 1 & 0 \end{bmatrix}$
5. $\begin{bmatrix} -3 & 1 \\ -1 & -1 \end{bmatrix}$
:::

::: exercise exr:mk-pagerank-three {level=2}
Un sito web ha tre pagine. La pagina 1 ha un link alla pagina 2, la pagina 2 alle pagine 1 e 3, e la pagina 3 alla pagina 1.

1. Scrivi la matrice dei link $M$ e trova il suo stato stazionario.
2. Per il fattore di smorzamento $\alpha = \tfrac12$, il PageRank soddisfa $\mathbf{r} = \alpha M\mathbf{r} + \frac{1 - \alpha}{3}\mathbf{1}$. Risolvi esattamente questo sistema.
3. Quale pagina guadagna dallo smorzamento e perché?
:::

::: exercise exr:dyn-second-order {level=2}
Scrivi $y'' - y' - 2y = 0$ come sistema $\mathbf{x}' = A\mathbf{x}$ con $\mathbf{x} = (y, y')$. Trova gli autovalori di $A$, e la soluzione con $y(0) = 1$ e $y'(0) = 0$. Che tipo di ritratto ha il sistema?
:::

::: exercise exr:dyn-euler-step {level=2}
Il sistema $\mathbf{x}' = A\mathbf{x}$ ha $A = \begin{bmatrix} -1 & 0 \\ 0 & -100 \end{bmatrix}$.

1. Dimostra che il sistema è stabile.
2. Per quali passi $h > 0$ il metodo di Eulero è stabile?
3. Che cosa succede con $h = 0.03$ partendo da $\mathbf{x}_0 = (1, 1)$? Confronta con i valori esatti $e^{khA}\mathbf{x}_0$.
:::

::: exercise exr:mk-stochastic-proof {level=3 lean=true}
Dai una seconda dimostrazione del @thm:stochastic-eigenvalue tramite la trasposta. Dimostra che $P^{\mathsf T}\mathbf{1} = \mathbf{1}$. Poi sia $P^{\mathsf T}\mathbf{w} = \lambda\mathbf{w}$ con $\mathbf{w} \ne \mathbf{0}$, scegli $i$ con $|w_i|$ massimo, e confronta le grandezze dei due membri nella riga $i$. Perché $P$ e $P^{\mathsf T}$ hanno gli stessi autovalori?
:::

::: exercise exr:lap-cycle-fourier {level=3}
Sia $L$ il laplaciano del ciclo con vertici $0, 1, \dots, n - 1$ e archi $\{j, j + 1\}$, contati modulo $n$, per $n \ge 3$. Per $k = 0, 1, \dots, n - 1$ sia $\theta = 2\pi k/n$, e siano $\mathbf{c}_k$ e $\mathbf{s}_k$ i vettori con componenti $\cos j\theta$ e $\sin j\theta$.

1. Dimostra che $L\mathbf{c}_k = (2 - 2\cos\theta)\mathbf{c}_k$ e $L\mathbf{s}_k = (2 - 2\cos\theta)\mathbf{s}_k$.
2. Elenca gli autovalori di $L$ con le loro molteplicità, per $n = 5$ e $n = 6$.
3. Dimostra che la connettività algebrica $2 - 2\cos(2\pi/n)$ tende a 0 al crescere di $n$. Che cosa ci dice questo sui cicli lunghi?

I vettori complessi con componenti $\omega^{jk}$, $\omega = \cos(2\pi/n) + i\sin(2\pi/n)$, sono i vettori di Fourier discreti, e $\mathbf{c}_k$ e $\mathbf{s}_k$ sono le loro parti reale e immaginaria.
:::

::: exercise exr:dyn-exp-sum {level=3 lean=true}
Siano $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ e $B = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$.

1. Calcola $e^A$, $e^B$ e $e^Ae^B$.
2. Dimostra che $(A + B)^2 = I$, e calcola $e^{A+B}$ con le serie di $\cosh 1 = (e + e^{-1})/2$ e $\sinh 1 = (e - e^{-1})/2$.
3. Concludi che $e^{A+B} \ne e^Ae^B$. Poi dimostra che $e^{t(A+B)} = e^{tA}e^{tB}$ per ogni $t$ quando $AB = BA$.
:::

::: exercise exr:mk-mixing {level=3 compute=true}
Usa la funzione `Iterate` di `examples/A1/markov/markov.go` con la tolleranza $10^{-10}$.

1. Conta i passi per la catena dell'@ex:mk-city partendo da $(1, 0)$ e per la catena del tempo partendo da $(0, 0, 1)$.
2. Prevedi i conteggi dal secondo autovalore: la differenza tra due passi decade come $|\lambda_2|^k$.
3. Esegui la catena $\begin{bmatrix} 0.5 & 1 \\ 0.5 & 0 \end{bmatrix}$, che è regolare, partendo da $(1, 0)$, e spiega il conteggio dai suoi autovalori.
:::

::: exercise exr:lap-matrix-tree {level=4 source=kirchhoff1847}
Un [albero ricoprente]{.idx} di un grafo connesso è un insieme di $n - 1$ dei suoi archi che connette tutti gli $n$ vertici. Il [teorema di Kirchhoff]{.idx} sugli alberi afferma che il numero di alberi ricoprenti è il determinante della matrice $L_0$ che si ottiene da $L$ eliminando la riga $i$ e la colonna $i$, per qualsiasi $i$.

1. Verifica il teorema per il triangolo, il ciclo di 4 vertici, e il quadrato con una diagonale dell'@ex:lap-square, elencando gli alberi ricoprenti.
2. Dimostralo. Elimina la colonna $i$ da $B$ per ottenere $B_0$, in modo che $L_0 = B_0^{\mathsf T}B_0$. Usa la formula di Cauchy-Binet $\det(B_0^{\mathsf T}B_0) = \sum_S (\det B_S)^2$, dove $S$ varia sugli insiemi di $n - 1$ righe di $B_0$, e dimostra che $\det B_S = \pm 1$ quando gli archi di $S$ formano un albero ricoprente e 0 quando non lo formano.
3. Dimostra che il grafo completo su $n$ vertici ha $n^{n-2}$ alberi ricoprenti, una formula di Cayley.
:::

::: exercise exr:mk-random-surfer {level=4 source=brin1998 compute=true}
Simula il navigatore casuale della @sec:pagerank sul web della @fig:pagerank-web. A ogni passo, con probabilità $\alpha = 0.85$ segui un link casuale della pagina corrente, e altrimenti salta a una pagina casuale.

1. Conta le visite a ciascuna pagina in $10^6$ passi, e confronta le quote con il PageRank calcolato dall'@alg:pagerank. Come dipende l'errore dal numero di passi?
2. Ripeti con $\alpha = 0.99$, e spiega ciò che osservi con la @fig:pagerank-convergence.
3. Brin e Page descrivono il PageRank come la probabilità che un navigatore casuale visiti una pagina [@brin1998, Section 2.1.2]. Spiega perché la quota di visite in una passeggiata lunga si avvicina allo stato stazionario di $G$.
:::

## Parliamone

- Spiega a un amico perché il tempo a lungo termine dell'@ex:mk-weather non dipende dal tempo di oggi, senza usare formule. Poi trova un processo della tua vita che una catena di Markov potrebbe descrivere, e indica quali sono i suoi stati e i suoi passi.
- Il PageRank classifica una pagina in base alle pagine che hanno un link verso di essa. Discuti con un compagno come una persona potrebbe cercare di alzare il rango di una pagina con pagine false, e come il fattore di smorzamento limita l'effetto.
- Il secondo autovalore più piccolo di un laplaciano è piccolo quando il grafo è quasi diviso in due. Discuti quali grafi della vita quotidiana, come strade, amicizie o linee elettriche, avrebbero un $\lambda_2$ piccolo, e perché è importante.
- Un piccolo progetto: scrivi il modello di due specie in competizione vicino a un equilibrio come $\mathbf{x}' = A\mathbf{x}$. Scegli dei numeri per $A$, disegna il suo ritratto di fase con i programmi di questo capitolo, e decidi se l'equilibrio è stabile.
