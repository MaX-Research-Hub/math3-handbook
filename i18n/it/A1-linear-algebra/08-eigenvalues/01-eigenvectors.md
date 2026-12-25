---
title: Direzioni che non ruotano
source: content/A1-linear-algebra/08-eigenvalues/01-eigenvectors.md
source_hash: "c072318e"
translator: agent
reviewed_by: ""
---

Prendiamo la matrice $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ della figura iniziale e moltiplichiamola per alcuni vettori:
$$ A\begin{bmatrix} 1 \\ 0 \end{bmatrix} = \begin{bmatrix} 4 \\ 2 \end{bmatrix}, \quad A\begin{bmatrix} 0 \\ 1 \end{bmatrix} = \begin{bmatrix} 1 \\ 3 \end{bmatrix}, \quad A\begin{bmatrix} 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 5 \\ 5 \end{bmatrix}, \quad A\begin{bmatrix} 1 \\ -2 \end{bmatrix} = \begin{bmatrix} 2 \\ -4 \end{bmatrix} . $$
Le prime due immagini puntano in direzioni nuove. Le ultime due sono multipli dei vettori di partenza: $A(1, 1) = 5(1, 1)$ e $A(1, -2) = 2(1, -2)$. La @fig:av-circle verifica tutte le direzioni in una volta. In ogni punto $\mathbf{v}$ della circonferenza goniometrica disegna il vettore $A\mathbf{v}$, accorciato perché la figura resti leggibile. Nella maggior parte dei punti la freccia si scosta dal raggio. In quattro punti sta sul raggio: sono le direzioni di $(1, 1)$ e $(1, -2)$ e dei loro opposti.

::: figure fig:av-circle {fig=a1-av-circle width=0.6}
In 24 punti $\mathbf{v}$ della circonferenza goniometrica, distanziati di $15^\circ$, e nei due punti sulla retta per $(1, -2)$, una freccia mostra la direzione di $A\mathbf{v}$ per $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$, a un quinto della sua lunghezza. La maggior parte delle frecce si scosta dal raggio. Sulle due rette in evidenza, per $(1, 1)$ e $(1, -2)$, la freccia sta sul raggio: lì $A\mathbf{v}$ è un multiplo di $\mathbf{v}$.
:::

## Autovettori e autovalori

::: definition def:eigenvector (Autovettore)
Sia $A$ una matrice $n \times n$. Un vettore $\mathbf{v}$ in $\mathbb{R}^n$ è un **autovettore** di $A$ se $\mathbf{v} \neq \mathbf{0}$ ed esiste un numero $\lambda$ tale che
$$ A\mathbf{v} = \lambda \mathbf{v} . $$ {#eq:eig-equation}
:::

::: definition def:eigenvalue (Autovalore)
Sia $A$ una matrice $n \times n$. Un numero $\lambda$ è un **autovalore** di $A$ se esiste un vettore $\mathbf{v} \neq \mathbf{0}$ tale che $A\mathbf{v} = \lambda\mathbf{v}$. Ogni $\mathbf{v}$ di questo tipo è un autovettore di $A$ relativo all'autovalore $\lambda$, e la coppia $\lambda$, $\mathbf{v}$ è un'[autocoppia]{.idx}.
:::

In tedesco «eigen» significa «proprio»: da qui viene il prefisso «auto». Un autovettore è un vettore che mantiene la propria retta, e il suo autovalore è il fattore di dilatazione lungo quella retta. Un autovalore negativo inverte il vettore sulla sua retta, e l'autovalore 0 lo manda in $\mathbf{0}$. Per la matrice $A$ qui sopra, $5$ e $2$ sono autovalori, con autovettori $(1, 1)$ e $(1, -2)$.

Ogni multiplo non nullo di un autovettore è a sua volta un autovettore. Se $A\mathbf{v} = \lambda\mathbf{v}$, allora $A(c\mathbf{v}) = cA\mathbf{v} = \lambda (c\mathbf{v})$ per ogni numero $c$, con lo stesso $\lambda$. Perciò parliamo di autovettori a meno di un fattore non nullo, e scegliamo un multiplo con interi piccoli.

::: example ex:eig-diagonal (Matrici diagonali e triangolari)
Per una matrice diagonale $D$ con elementi diagonali $d_1, \dots, d_n$, il vettore della base canonica $\mathbf{e}_i$ soddisfa $D\mathbf{e}_i = d_i\mathbf{e}_i$. Quindi ogni $d_i$ è un autovalore, con autovettore $\mathbf{e}_i$. Per la matrice identità, ogni vettore non nullo è un autovettore relativo a $\lambda = 1$; per la matrice nulla, ogni vettore non nullo è un autovettore relativo a $\lambda = 0$.

Una matrice triangolare superiore come $T = \begin{bmatrix} 2 & 5 \\ 0 & 3 \end{bmatrix}$ soddisfa $T\mathbf{e}_1 = 2\mathbf{e}_1$, quindi 2 è un autovalore. Il suo secondo autovettore non è $\mathbf{e}_2$: $T\mathbf{e}_2 = (5, 3)$. Proviamo con $\mathbf{v} = (a, 1)$. Allora $T\mathbf{v} = (2a + 5, 3)$, e questo coincide con $3\mathbf{v} = (3a, 3)$ quando $2a + 5 = 3a$, cioè $a = 5$. Quindi $(5, 1)$ è un autovettore relativo a $\lambda = 3$. La @sec:characteristic-polynomial mostra che gli autovalori di una matrice triangolare sono sempre i suoi elementi diagonali.
:::

## Autovettori da una figura

Per una matrice che fa qualcosa di visibile, troviamo gli autovettori senza alcun calcolo. La @fig:eigen-gallery mostra quattro applicazioni del piano.

::: example ex:eig-gallery (Quattro applicazioni del piano)
1. La proiezione sulla retta $L$ per $\mathbf{u} = (2, 1)$ è $P = \tfrac15 \begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$. Lascia fermo ogni vettore di $L$, quindi $P\mathbf{u} = \mathbf{u}$: l'autovalore è 1. Manda ogni vettore della retta perpendicolare in $\mathbf{0}$, quindi $P(-1, 2) = \mathbf{0}$: l'autovalore è 0.
2. La riflessione rispetto alla stessa retta $L$ è $R = 2P - I = \tfrac15 \begin{bmatrix} 3 & 4 \\ 4 & -3 \end{bmatrix}$. Lascia fermo $\mathbf{u}$, quindi 1 è un autovalore, e inverte $(-1, 2)$: $R(-1, 2) = (1, -2)$, quindi $-1$ è un autovalore.
3. Lo scorrimento $S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ fa scorrere ogni retta orizzontale di una quantità pari alla sua altezza: $S(x, y) = (x + y, y)$. L'asse $x$ resta al suo posto, quindi $\mathbf{e}_1$ è un autovettore relativo a $\lambda = 1$. Ogni vettore con $y \neq 0$ si sposta lateralmente e lascia la propria retta. Quindi lo scorrimento ha una sola retta di autovettori, non due.
4. La rotazione di $90^\circ$ è $Q = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$. Porta ogni vettore non nullo fuori dalla propria retta, quindi non ha autovettori reali né autovalori reali. La @sec:complex-eigenvalues trova i suoi autovalori tra i numeri complessi.
:::

::: figure fig:eigen-gallery {fig=a1-eigen-gallery width=1}
Gli autovettori di quattro applicazioni, in evidenza, con alcuni altri vettori $\mathbf{x}$ e le loro immagini in grigio. (a) Una proiezione sulla retta $L$: gli autovalori 1 lungo $L$ e 0 in direzione perpendicolare. (b) La riflessione rispetto a $L$: gli autovalori 1 e $-1$. (c) Uno scorrimento: una sola retta di autovettori, relativa all'autovalore 1. (d) Una rotazione di $90^\circ$: nessun autovettore reale.
:::

La verifica di un autovettore proposto richiede un solo prodotto, e la verifica di un autovalore proposto richiede un solo sistema.

::: example ex:eig-test (Verificare un vettore e un numero)
$(1, 2)$ è un autovettore di $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$? Il prodotto è $A(1, 2) = (6, 8)$, che non è un multiplo di $(1, 2)$, poiché $6/1 \neq 8/2$. Quindi non lo è.

$3$ è un autovalore di $A$? Serve una soluzione non nulla di $A\mathbf{v} = 3\mathbf{v}$, cioè di $(A - 3I)\mathbf{v} = \mathbf{0}$ con $A - 3I = \begin{bmatrix} 1 & 1 \\ 2 & 0 \end{bmatrix}$. La riduzione per righe dà due pivot, quindi l'unica soluzione è $\mathbf{v} = \mathbf{0}$, e 3 non è un autovalore. Per $\lambda = 5$ la matrice $A - 5I = \begin{bmatrix} -1 & 1 \\ 2 & -2 \end{bmatrix}$ ha un solo pivot, e la soluzione speciale $(1, 1)$ è l'autovettore che conosciamo.
:::

La seconda verifica è l'idea della sezione successiva: $\lambda$ è un autovalore esattamente quando $A - \lambda I$ ha uno spazio nullo diverso da $\{\mathbf{0}\}$.

## Prime proprietà

::: proposition prop:eig-zero-singular (L'autovalore 0)
Una matrice quadrata $A$ ha l'autovalore 0 esattamente quando $A$ non è invertibile.
:::

::: proof
Il numero 0 è un autovalore esattamente quando $A\mathbf{v} = 0\mathbf{v} = \mathbf{0}$ ha una soluzione $\mathbf{v} \neq \mathbf{0}$. Per il @thm:invertible-elementary ciò accade esattamente quando $A$ non è invertibile.
:::

Quindi «0 non è un autovalore di $A$» si aggiunge all'elenco degli enunciati che affermano che $A$ è invertibile.

::: proposition prop:eig-powers (Potenze, inverse e traslazioni)
Sia $A\mathbf{v} = \lambda\mathbf{v}$ con $\mathbf{v} \neq \mathbf{0}$, e sia $c$ un numero. Allora:

1. $A^k\mathbf{v} = \lambda^k\mathbf{v}$ per ogni $k \ge 1$;
2. $(A + cI)\mathbf{v} = (\lambda + c)\mathbf{v}$;
3. se $A$ è invertibile, allora $\lambda \neq 0$ e $A^{-1}\mathbf{v} = \lambda^{-1}\mathbf{v}$.

Quindi $\mathbf{v}$ è un autovettore di $A^k$, di $A + cI$ e di $A^{-1}$, relativo agli autovalori $\lambda^k$, $\lambda + c$ e $1/\lambda$.
:::

::: proof
1. Per induzione su $k$. Il caso $k = 1$ è l'ipotesi. Se $A^k\mathbf{v} = \lambda^k\mathbf{v}$, allora $A^{k+1}\mathbf{v} = A(\lambda^k\mathbf{v}) = \lambda^k A\mathbf{v} = \lambda^{k+1}\mathbf{v}$.
2. $(A + cI)\mathbf{v} = A\mathbf{v} + c\mathbf{v} = (\lambda + c)\mathbf{v}$.
3. Per la @prop:eig-zero-singular, $\lambda \neq 0$. Moltiplichiamo $A\mathbf{v} = \lambda\mathbf{v}$ a sinistra per $A^{-1}$ e otteniamo $\mathbf{v} = \lambda A^{-1}\mathbf{v}$, quindi dividiamo per $\lambda$.
:::

::: lean prop:eig-powers
:::

Il punto 1 è il motivo per cui gli autovettori contano nei processi che ripetono un passo. Su un autovettore, cento passi di $A$ equivalgono a una moltiplicazione per il numero $\lambda^{100}$.

::: remark rem:eig-other-spaces (Autovettori di applicazioni lineari)
La definizione ha senso per un'applicazione lineare $T \colon V \to V$ di uno spazio vettoriale qualsiasi: un vettore $\mathbf{v} \neq \mathbf{0}$ con $T(\mathbf{v}) = \lambda\mathbf{v}$ è un autovettore di $T$. Se conosci le derivate, prendi come $V$ lo spazio delle funzioni su $\mathbb{R}$ che hanno derivate di ogni ordine, e $T(f) = f'$. La funzione $f(t) = e^{ct}$ ha $f' = cf$, quindi è un autovettore della derivata relativo all'autovalore $c$. Il Capitolo 9 costruisce le soluzioni delle equazioni differenziali a partire da questo fatto.
:::

::: pitfall pit:eig-zero-vector
Attenzione: il vettore nullo non è mai un autovettore, benché $A\mathbf{0} = \lambda\mathbf{0}$ valga per ogni $\lambda$. Se lo ammettessimo, ogni numero sarebbe un autovalore. L'autovalore 0, invece, è ammesso: significa che qualche vettore non nullo viene mandato in $\mathbf{0}$.
:::

::: pitfall pit:eig-row-operations
Attenzione: le operazioni per righe cambiano gli autovalori. L'eliminazione trasforma $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ in $U = \begin{bmatrix} 4 & 1 \\ 0 & 5/2 \end{bmatrix}$, i cui autovalori sono 4 e $\tfrac52$, non 5 e 2. L'eliminazione conserva le soluzioni di $A\mathbf{x} = \mathbf{b}$, ma nell'equazione $A\mathbf{v} = \lambda\mathbf{v}$ compare $\mathbf{v}$ da entrambe le parti, e un'operazione per righe sulla sola matrice $A$ rompe l'uguaglianza. Usa l'eliminazione su $A - \lambda I$, mai su $A$.
:::

::: check chk:eig-eigenvectors
1. $(1, -1)$ è un autovettore di $\begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$? In caso affermativo, relativo a quale autovalore?
2. Una matrice $A$ soddisfa $A\mathbf{v} = 3\mathbf{v}$. Calcola $A^4\mathbf{v}$ e $(A - 5I)\mathbf{v}$.
3. Senza alcun calcolo, trova gli autovalori e gli autovettori della riflessione rispetto all'asse $x$.
:::
