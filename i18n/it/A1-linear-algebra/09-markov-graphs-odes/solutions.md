---
title: Soluzioni
source: content/A1-linear-algebra/09-markov-graphs-odes/solutions.md
source_hash: "5b3fab36"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mk-chains
1. La prima matrice non è stocastica: la sua seconda colonna ha somma $0.8$. La seconda è stocastica. Il suo stato stazionario risolve $-0.4q_1 + 0.3q_2 = 0$ con $q_1 + q_2 = 1$, quindi $\mathbf{q} = (3/7, 4/7)$.
2. Per l'@eq:mk-expansion l'errore decresce come $0.9^k$. Da $0.9^k \le 10^{-6}$ si ricava $k \ge \ln 10^{-6}/\ln 0.9 \approx 131$, quindi circa 131 passi, un po' più o un po' meno a seconda del punto di partenza.
3. Per il @thm:stochastic-eigenvalue ogni autovalore soddisfa $|\lambda| \le 1$.
:::

::: answer chk:mk-pagerank
1. Ogni colonna ha l'elemento $\tfrac12$ nelle due posizioni delle altre pagine e 0 sulla diagonale: $M = \tfrac12(J - I)$. Per simmetria $\mathbf{r} = (\tfrac13, \tfrac13, \tfrac13)$ è uno stato stazionario di $M$, e poiché $J\mathbf{r} = \mathbf{1}$ è anche uno stato stazionario di $G$ per ogni $\alpha$.
2. Per $\alpha = 0$, $G = J/n$, la matrice con tutti gli elementi uguali a $1/n$. Il suo stato stazionario è $\mathbf{1}/n$, e la catena lo raggiunge in un passo da qualunque punto di partenza.
3. Per $\alpha = 1$ si ha $G = M$, e $M$ può avere elementi nulli in tutte le sue potenze, come nell'@ex:mk-four-pages. Allora il @thm:perron-positive non si applica, lo stato stazionario potrebbe non essere unico e la catena potrebbe non convergere.
:::

::: answer chk:lap-laplacian
1. $L = \begin{bmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{bmatrix}$. I vettori $(1, 1, 1)$, $(1, 0, -1)$ e $(1, -2, 1)$ sono autovettori rispettivamente per 0, 1 e 3, quindi gli autovalori sono 0, 1 e 3.
2. La nullità è $10 - 7 = 3$, quindi per il @thm:laplacian-components il grafo ha 3 componenti.
3. L'elemento diagonale $\ell_{ii}$ è il grado del vertice $i$. Ogni arco aggiunge 1 ai gradi dei suoi due estremi, quindi la somma dei gradi è il doppio del numero di archi.
:::

::: answer chk:dyn-odes
1. Le equazioni sono separate: $x_1' = 2x_1$ e $x_2' = -x_2$. Quindi $\mathbf{x}(t) = (3e^{2t}, 4e^{-t})$.
2. Entrambi gli autovalori sono reali e negativi, quindi il ritratto di fase è un nodo stabile. Il termine con $e^{-5t}$ si spegne per primo, quindi le soluzioni arrivano lungo la retta degli autovettori dell'autovalore lento $-2$.
3. Con $\mathbf{x} = (y, y')$ si ottiene $A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$, con autovalori $\pm i$. Il ritratto di fase è un centro: le soluzioni descrivono circonferenze.
:::

::: answer chk:dyn-exp
1. $e^{tA} = \begin{bmatrix} e^{2t} & 0 \\ 0 & e^{-3t} \end{bmatrix}$. Per la seconda matrice $A^2 = 0$, quindi $e^{tA} = I + tA = \begin{bmatrix} 1 & 0 \\ t & 1 \end{bmatrix}$.
2. Per la matrice nulla sopravvive solo il primo termine della serie, quindi $e^0 = I$. Poiché $(tI)^k = t^kI$, la serie dà $e^{tI} = e^tI$.
3. Per il @thm:exp-diagonal, $e^{tA} = Se^{tD}S^{-1}$, quindi $\det e^{tA} = \det e^{tD} = e^{t\lambda_1} \cdots e^{t\lambda_n} = e^{t(\lambda_1 + \dots + \lambda_n)} = e^{t\operatorname{tr} A}$.
:::

::: answer chk:dyn-stability
1. La traccia è $-5$ e il determinante è $6 - 2 = 4$, quindi gli autovalori sono $-1$ e $-4$. Il sistema è stabile, poiché entrambi sono negativi. L'iterazione non è stabile, poiché $|-4| > 1$.
2. Il passo di Eulero moltiplica per $1 - 4h$, e $|1 - 4h| < 1$ esattamente quando $0 < h < 0.5$.
3. Il determinante è negativo, quindi gli autovalori sono reali di segno opposto: il ritratto di fase è un punto di sella. Qui sono 2 e $-3$.
:::

## Esercizi

::: solution exr:mk-steady-two
1. Gli autovalori sono 1 e $0.8 + 0.7 - 1 = 0.5$. Lo stato stazionario risolve $-0.2q_1 + 0.3q_2 = 0$, quindi $\mathbf{q} = (0.6, 0.4)$.
2. Gli autovalori sono 1 e $0.25$, e $-0.5q_1 + 0.25q_2 = 0$ dà $\mathbf{q} = (\tfrac13, \tfrac23)$.
3. Gli autovalori sono 1 e $0.6$, e lo stato stazionario è $(1, 0)$: lo stato 1 conserva tutta la sua massa, mentre lo stato 2 ne perde il 40% a ogni passo.

Tutte e tre le catene convergono da qualunque punto di partenza, perché in ogni caso il secondo autovalore ha modulo minore di 1 e si applica l'@eq:mk-expansion. Le prime due sono regolari. La terza non è regolare, poiché ogni sua potenza ha l'elemento 0 in seconda riga e prima colonna, ma converge comunque.
:::

::: solution exr:mk-weather-days
Da $\mathbf{x}_0 = (0, 0, 1)$ si ottiene $\mathbf{x}_1 = P\mathbf{x}_0 = (0.3, 0.2, 0.5)$, la terza colonna di $P$, e $\mathbf{x}_2 = P\mathbf{x}_1 = (0.42, 0.28, 0.30)$. Con la formula, $\mathbf{x}_0 - \mathbf{q} = (-\tfrac12, -\tfrac13, \tfrac56)$. Quindi $\mathbf{q} + 0.4(\mathbf{x}_0 - \mathbf{q}) = (0.3, 0.2, 0.5)$ e $\mathbf{q} + 0.16(\mathbf{x}_0 - \mathbf{q}) = (0.42, 0.28, 0.30)$. Il giorno dopo domani è sereno con probabilità $0.42$.
:::

::: solution exr:dyn-solve-two
1. Gli autovalori sono 3 e 1, con autovettori $(1, 1)$ e $(1, -1)$. Poiché $(2, 0) = (1, 1) + (1, -1)$, la soluzione è $\mathbf{x}(t) = e^{3t}(1, 1) + e^t(1, -1) = (e^{3t} + e^t,\ e^{3t} - e^t)$. Verifica: $\mathbf{x}' = (3e^{3t} + e^t,\ 3e^{3t} - e^t)$ e $A\mathbf{x}$ dà lo stesso risultato.
2. La traccia è $-7$ e il determinante è 10, quindi gli autovalori sono $-2$ e $-5$. La matrice $A + 2I = \begin{bmatrix} -2 & 2 \\ 1 & -1 \end{bmatrix}$ dà $(1, 1)$ e $A + 5I = \begin{bmatrix} 1 & 2 \\ 1 & 2 \end{bmatrix}$ dà $(2, -1)$. Da $c_1(1, 1) + c_2(2, -1) = (0, 3)$ si ottiene $c_1 = 2$ e $c_2 = -1$. Quindi $\mathbf{x}(t) = 2e^{-2t}(1, 1) - e^{-5t}(2, -1) = (2e^{-2t} - 2e^{-5t},\ 2e^{-2t} + e^{-5t})$, che vale $(0, 3)$ in $t = 0$.
:::

::: solution exr:lap-star
Con gli archi $1 \to 2$, $1 \to 3$ e $1 \to 4$,
$$ B = \begin{bmatrix} -1 & 1 & 0 & 0 \\ -1 & 0 & 1 & 0 \\ -1 & 0 & 0 & 1 \end{bmatrix}, \qquad L = \begin{bmatrix} 3 & -1 & -1 & -1 \\ -1 & 1 & 0 & 0 \\ -1 & 0 & 1 & 0 \\ -1 & 0 & 0 & 1 \end{bmatrix} . $$
La colonna 1 di $B$ ha prodotto scalare con sé stessa uguale a 3 e con la colonna 2 uguale a $-1$. La colonna 2 ha prodotto scalare con sé stessa uguale a 1 e con la colonna 3 uguale a 0. Le altre coppie sono analoghe, quindi $B^{\mathsf T}B = L$. Il grafo è connesso, quindi $N(L)$ è la retta generata da $\mathbf{1}$. Inoltre $L(0, 1, -1, 0) = (0, 1, -1, 0)$ e $L(3, -1, -1, -1) = (12, -4, -4, -4)$, quindi questi sono autovettori rispettivamente per 1 e 4. Il vettore $(0, 1, 0, -1)$ è un secondo autovettore per 1. Gli autovalori sono 0, 1, 1 e 4, e la loro somma è $\operatorname{tr} L = 6$.
:::

::: solution exr:dyn-exp-compute
1. $\begin{bmatrix} e^{2t} & 0 \\ 0 & e^{-t} \end{bmatrix}$, per l'@ex:dyn-exp-examples.
2. La matrice si eleva a quadrato dando 0, quindi $e^{tA} = I + tA = \begin{bmatrix} 1 & 2t \\ 0 & 1 \end{bmatrix}$.
3. La matrice è $3J$, quindi $e^{tA} = e^{(3t)J} = \begin{bmatrix} \cos 3t & -\sin 3t \\ \sin 3t & \cos 3t \end{bmatrix}$, la rotazione di angolo $3t$.
4. La matrice è $3I + N$ con $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$, quindi per l'@ex:dyn-exp-examples $e^{tA} = e^{3t}\begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$.
:::

::: solution exr:mk-population
La colonna $j$ di $P$ indica dove vanno i clienti della compagnia $j$:
$$ P = \begin{bmatrix} 0.8 & 0.1 & 0.1 \\ 0.1 & 0.8 & 0.4 \\ 0.1 & 0.1 & 0.5 \end{bmatrix} . $$
Le prime due righe di $(P - I)\mathbf{q} = \mathbf{0}$ danno $-0.2q_1 + 0.1q_2 + 0.1q_3 = 0$ e $0.1q_1 - 0.2q_2 + 0.4q_3 = 0$. La prima dà $q_2 + q_3 = 2q_1$. Sostituendo $q_2 = 2q_1 - q_3$ nella seconda: $-3q_1 + 6q_3 = 0$, quindi $q_3 = q_1/2$ e $q_2 = 3q_1/2$. Con la somma uguale a 1, $\mathbf{q} = (\tfrac13, \tfrac12, \tfrac16)$. Tutti gli elementi di $P$ sono positivi, quindi per il @thm:perron-positive le quote tendono a $\mathbf{q}$ da qualunque ripartizione iniziale. Gli altri autovalori sono $0.7$ e $0.4$, quindi l'errore si riduce di circa il 30% ogni anno.
:::

::: solution exr:lap-path-cycle
1. $L = \begin{bmatrix} 1 & -1 & 0 & 0 \\ -1 & 2 & -1 & 0 \\ 0 & -1 & 2 & -1 \\ 0 & 0 & -1 & 1 \end{bmatrix}$ e $L(1, -1, -1, 1) = (2, -2, -2, 2)$. Gli autovalori sono 0 (per $\mathbf{1}$), 2 e $2 - \sqrt2$, e la loro somma è $\operatorname{tr} L = 6$, quindi il quarto è $2 + \sqrt2$.
2. Qui $L = 2I - A$, dove $A$ è la matrice di adiacenza del ciclo. I vettori $(1, 1, 1, 1)$, $(1, 0, -1, 0)$, $(0, 1, 0, -1)$ e $(1, -1, 1, -1)$ sono autovettori di $L$ rispettivamente per 0, 2, 2 e 4. Sono ortogonali, quindi formano una base.
3. Il ciclo ha $\lambda_2 = 2$ e il cammino ha $\lambda_2 = 2 - \sqrt2 \approx 0.59$. Il ciclo è meglio connesso: bisogna rimuovere due archi per spezzarlo, mentre un solo arco basta per spezzare il cammino.
:::

::: solution exr:dyn-classify
1. $\operatorname{tr} A = 1$ e $\det A = -6 < 0$: un punto di sella, con autovalori 3 e $-2$. Non stabile.
2. $\operatorname{tr} A = -2$ e $\det A = 10 > (\operatorname{tr} A)^2/4 = 1$: una spirale, con autovalori $-1 \pm 3i$. Stabile.
3. $\operatorname{tr} A = 4$ e $\det A = 3 < 4$: un nodo, con autovalori 3 e 1. Non stabile: tutte le soluzioni tranne $\mathbf{0}$ crescono.
4. $\operatorname{tr} A = 0$ e $\det A = 2$: un centro, con autovalori $\pm i\sqrt2$. Non stabile: le soluzioni descrivono curve chiuse e non tendono a $\mathbf{0}$.
5. $\operatorname{tr} A = -4$ e $\det A = 4 = (\operatorname{tr} A)^2/4$, quindi $A$ sta sulla parabola e ha l'autovalore doppio $-2$. La matrice $N = A + 2I = \begin{bmatrix} -1 & 1 \\ -1 & 1 \end{bmatrix}$ ha rango 1, quindi $A$ non è diagonalizzabile. Ma $N^2 = 0$, e come nell'@ex:dyn-exp-examples, $e^{tA} = e^{-2t}(I + tN)$. Ogni elemento è $e^{-2t}$ moltiplicato per un polinomio di grado al massimo 1 in $t$, quindi tende a 0, e il sistema è stabile. Ciò è coerente con il @cor:dyn-trace-det.
:::

::: solution exr:mk-pagerank-three
1. $M = \begin{bmatrix} 0 & \tfrac12 & 1 \\ 1 & 0 & 0 \\ 0 & \tfrac12 & 0 \end{bmatrix}$. Le equazioni $M\mathbf{r} = \mathbf{r}$ danno $r_2 = r_1$ e $r_3 = r_2/2$, quindi $\mathbf{r} = (0.4, 0.4, 0.2)$.
2. Le equazioni sono $r_1 = \tfrac14 r_2 + \tfrac12 r_3 + \tfrac16$, $r_2 = \tfrac12 r_1 + \tfrac16$ e $r_3 = \tfrac14 r_2 + \tfrac16$. Sostituendo la seconda nella terza, e poi entrambe nella prima: $r_1 = \tfrac{5}{13}$. Quindi $r_2 = \tfrac{14}{39}$ e $r_3 = \tfrac{10}{39}$. Verifica: la somma è $\tfrac{15 + 14 + 10}{39} = 1$.
3. La pagina 3 guadagna, passando da $0.2$ a circa $0.256$. I salti spostano ogni rango verso la media $\tfrac13$, quindi la pagina con il rango più basso guadagna di più.
:::

::: solution exr:dyn-second-order
Con $\mathbf{x} = (y, y')$ l'equazione diventa $\mathbf{x}' = A\mathbf{x}$ con $A = \begin{bmatrix} 0 & 1 \\ 2 & 1 \end{bmatrix}$. Quindi $\operatorname{tr} A = 1$ e $\det A = -2$, per cui gli autovalori sono 2 e $-1$, con autovettori $(1, 2)$ e $(1, -1)$. Quindi $y = c_1e^{2t} + c_2e^{-t}$. Le condizioni $c_1 + c_2 = 1$ e $2c_1 - c_2 = 0$ danno $c_1 = \tfrac13$ e $c_2 = \tfrac23$, quindi $y = (e^{2t} + 2e^{-t})/3$. Il determinante è negativo, quindi il ritratto di fase è un punto di sella.
:::

::: solution exr:dyn-euler-step
1. Gli autovalori $-1$ e $-100$ sono negativi, quindi il sistema è stabile.
2. La matrice di Eulero $I + hA$ ha autovalori $1 - h$ e $1 - 100h$. Entrambi hanno modulo minore di 1 esattamente quando $0 < h < 0.02$.
3. Per $h = 0.03$ i fattori sono $0.97$ e $-2$, quindi $\mathbf{x}_k = (0.97^k, (-2)^k)$. Dopo 10 passi il secondo elemento vale 1024. I campioni esatti sono $(e^{-0.03k}, e^{-3k})$, e dopo 10 passi il secondo elemento è $e^{-30} \approx 10^{-13}$. La componente rapida della soluzione, che dopo un breve tempo non si vede più, impone un passo piccolo. Questo è un sistema rigido.
:::

::: solution exr:mk-stochastic-proof
L'elemento $j$ di $P^{\mathsf T}\mathbf{1}$ è la somma della colonna $j$ di $P$, che è 1. Ora sia $P^{\mathsf T}\mathbf{w} = \lambda\mathbf{w}$ con $\mathbf{w} \ne \mathbf{0}$, e scegli $i$ tale che $|w_i|$ sia massimo, quindi $|w_i| > 0$. L'elemento $i$ dà $\lambda w_i = \sum_j p_{ji}w_j$. Allora
$$ |\lambda|\,|w_i| \le \sum_j p_{ji}|w_j| \le |w_i|\sum_j p_{ji} = |w_i| , $$
poiché gli elementi $p_{ji}$ sono tutti almeno 0 e la colonna $i$ di $P$ ha somma 1. Dividendo per $|w_i|$ si ottiene $|\lambda| \le 1$. Il ragionamento vale anche per $\lambda$ e $\mathbf{w}$ complessi, con $|\cdot|$ il modulo di un numero complesso. Infine $\det(P^{\mathsf T} - \lambda I) = \det((P - \lambda I)^{\mathsf T}) = \det(P - \lambda I)$, quindi $P$ e $P^{\mathsf T}$ hanno lo stesso polinomio caratteristico e i medesimi autovalori.
:::

::: solution exr:lap-cycle-fourier
1. Il vertice $j$ ha come vicini $j - 1$ e $j + 1$, quindi $(L\mathbf{c}_k)_j = 2\cos j\theta - \cos(j - 1)\theta - \cos(j + 1)\theta$. La formula di somma $\cos(a - b) + \cos(a + b) = 2\cos a\cos b$ trasforma questa espressione in $(2 - 2\cos\theta)\cos j\theta$. Lo stesso vale per $\mathbf{s}_k$ con $\sin(a - b) + \sin(a + b) = 2\sin a\cos b$. Gli indici modulo $n$ non creano problemi, perché $n\theta = 2\pi k$, quindi l'elemento $j = n$ coincide con l'elemento $j = 0$.
2. I valori $k$ e $n - k$ danno lo stesso autovalore e gli stessi vettori a meno di segno. Per $n = 5$ gli autovalori sono 0, poi $2 - 2\cos 72^\circ \approx 1.382$ due volte e $2 - 2\cos 144^\circ \approx 3.618$ due volte. Per $n = 6$ sono 0, 1 due volte, 3 due volte e 4 una volta. In entrambi i casi la loro somma è $\operatorname{tr} L = 2n$, quindi l'elenco è completo. L'autovalore 4 per $n = 6$ ha autovettore $(1, -1, 1, -1, 1, -1)$, e $\mathbf{s}_3 = \mathbf{0}$.
3. Al crescere di $n$, $2\pi/n \to 0$ e $\cos(2\pi/n) \to 1$, quindi $\lambda_2 \to 0$. Un ciclo lungo è debolmente connesso: rimuovere due archi lo spezza in due cammini lunghi, e $\lambda_2$ misura quanto è facile un taglio di questo tipo.
:::

::: solution exr:dyn-exp-sum
1. $A^2 = B^2 = 0$, quindi $e^A = I + A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ e $e^B = I + B = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$. Il loro prodotto è $e^Ae^B = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$.
2. $A + B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ scambia i due elementi, quindi $(A + B)^2 = I$. Nella serie le potenze pari danno $I(1 + \tfrac1{2!} + \tfrac1{4!} + \dots) = (\cosh 1)I$ e le potenze dispari danno $(\sinh 1)(A + B)$. Quindi $e^{A+B} = \begin{bmatrix} \cosh 1 & \sinh 1 \\ \sinh 1 & \cosh 1 \end{bmatrix} \approx \begin{bmatrix} 1.543 & 1.175 \\ 1.175 & 1.543 \end{bmatrix}$.
3. Gli elementi $(1, 1)$ sono $2$ e $1.543$, quindi $e^{A+B} \ne e^Ae^B$. Ora sia $AB = BA$. Allora $B$ commuta con ogni potenza di $A$, con ogni somma parziale della serie di $e^{tA}$, e quindi con $e^{tA}$. Sia $X(t) = e^{tA}e^{tB}$. Per la regola del prodotto e il @thm:linear-ode,
$$ X'(t) = Ae^{tA}e^{tB} + e^{tA}Be^{tB} = (A + B)X(t), $$
e $X(0) = I$. Quindi la colonna $j$ di $X$ risolve $\mathbf{x}' = (A + B)\mathbf{x}$ con $\mathbf{x}(0) = \mathbf{e}_j$. La colonna $j$ di $e^{t(A+B)}$ risolve lo stesso problema, e per l'unicità nel @thm:linear-ode le due sono uguali.
:::

::: solution exr:mk-mixing
1. Il programma si ferma dopo 62 passi per la catena della città e dopo 27 passi per la catena del tempo.
2. Per la catena della città $\mathbf{x}_k - \mathbf{x}_{k+1} = 0.7^k(I - P)(\mathbf{x}_0 - \mathbf{q})$, con modulo $0.2 \cdot 0.7^k$. Il ciclo si ferma al passo $k + 1$ quando $0.2 \cdot 0.7^k \le 10^{-10}$, quindi $k \ge 60.04$, e restituisce 62. Per la catena del tempo il modulo è $0.4^k$ e $k \ge 25.1$, quindi restituisce 27. Minore è $|\lambda_2|$, più rapida è la catena.
3. Qui $P^2 = \begin{bmatrix} 0.75 & 0.5 \\ 0.25 & 0.5 \end{bmatrix}$ ha elementi positivi, quindi la catena è regolare. Gli autovalori sono 1 e $-0.5$. Le differenze hanno modulo $0.5^k$, quindi il conteggio è 35. Gli stati saltano da un lato di $\mathbf{q} = (\tfrac23, \tfrac13)$ all'altro, perché $\lambda_2$ è negativo.
:::

::: hint exr:lap-matrix-tree
1. Il triangolo ha 3 alberi ricoprenti, e $\det\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix} = 3$. Il 4-ciclo ne ha 4, uno per ogni arco che si esclude, e il laplaciano ridotto ha determinante 4. Il quadrato con una diagonale ne ha 8: dei 10 insieme di 3 archi, solo i due triangoli non vanno bene.
2. Se gli $n - 1$ archi di $S$ non formano un albero ricoprente, lasciano una componente che non contiene il vertice $i$; le colonne di $B_S$ relative ai suoi vertici hanno somma $\mathbf{0}$. Se formano un albero, una foglia $v \ne i$ ha un singolo elemento $\pm 1$ nella sua colonna; sviluppa lungo quella colonna ed elimina la foglia.
3. Per il grafo completo $L_0 = nI - J$ di ordine $n - 1$, che ha autovalore $n$ ($n - 2$ volte) e 1 (una volta).
:::

::: hint exr:mk-random-surfer
1. Usa un generatore di numeri casuali come `math/rand/v2`. L'errore delle quote decresce come $1/\sqrt{N}$ per $N$ passi, quindi $10^6$ passi danno circa tre cifre esatte, molto meno del metodo delle potenze.
2. Con $\alpha = 0.99$ il navigatore resta a lungo nel gruppo di pagine da 5 a 8 prima di un salto. Le visite di una simulazione breve dipendono dal punto di partenza, e servono molti più passi.
3. Conta le visite alla pagina $i$ e dividi per il numero di passi. La quota attesa dopo $N$ passi è la media dell'elemento $i$ di $\mathbf{x}_0, G\mathbf{x}_0, \dots, G^{N-1}\mathbf{x}_0$, e questi stati tendono a $\mathbf{r}$. Il fatto che la quota di un'unica passeggiata lunga tenda anch'essa a $r_i$ è la legge dei grandi numeri per le catene di Markov, un risultato della teoria della probabilità.
:::
