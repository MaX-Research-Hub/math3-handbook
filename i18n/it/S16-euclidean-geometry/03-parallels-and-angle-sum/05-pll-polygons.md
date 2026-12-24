---
title: Gli angoli di un poligono
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/05-pll-polygons.md
source_hash: "6612047a"
translator: agent
reviewed_by: ""
---

S12 ha trovato la somma degli angoli di un poligono dividendolo in triangoli. I tagli si disegnano facilmente, ma una dimostrazione deve dire perché i triangoli riempiono il poligono e perché i loro angoli riempiono i suoi angoli. Noi lo facciamo per i poligoni che non hanno rientranze.

::: definition def:pll-convex (Poligono convesso)
Un poligono è un **poligono convesso** quando, per ciascuno dei suoi lati, tutti gli altri suoi vertici stanno dalla stessa parte della retta per quel lato.
:::

Un rettangolo, un esagono regolare e ogni triangolo sono convessi. Una punta di freccia con una rientranza non lo è: la retta per uno dei lati nella rientranza ha vertici da tutte e due le parti.

In un poligono convesso $A_1 A_2 \dots A_n$, ogni vertice $A_k$ con $3 \le k \le n - 1$ sta all'interno dell'angolo $\angle A_2 A_1 A_n$. Infatti, per definizione, $A_k$ sta dalla stessa parte di $A_n$ rispetto alla retta $A_1 A_2$, e dalla stessa parte di $A_2$ rispetto alla retta $A_n A_1$. Questo è il fatto di cui la dimostrazione ha bisogno.

::: theorem thm:pll-polygon-sum (La somma degli angoli di un poligono convesso)
Gli angoli interni di un poligono convesso con $n$ lati hanno somma $(n - 2) \cdot 180^\circ$.
:::

::: proof
Sia il poligono $A_1 A_2 \dots A_n$. Traccia le diagonali $A_1 A_3, A_1 A_4, \dots, A_1 A_{n-1}$ dal vertice $A_1$ (@fig:pll-polygon (a)). Dividono il poligono nei $n - 2$ triangoli
$$ A_1 A_2 A_3, \quad A_1 A_3 A_4, \quad \dots, \quad A_1 A_{n-1} A_n. $$
Ogni triangolo ha somma degli angoli $180^\circ$ per il @thm:pll-angle-sum, quindi tutti i loro angoli hanno somma $(n - 2) \cdot 180^\circ$. Mostriamo che questi angoli riempiono esattamente gli angoli del poligono.

In $A_1$: le semirette $A_1 A_3, \dots, A_1 A_{n-1}$ stanno all'interno dell'angolo $\angle A_2 A_1 A_n$, per il fatto sopra, in questo ordine. Per la somma degli angoli, la @def:prf-axiom-protractor, gli angoli dei triangoli in $A_1$ hanno somma $\angle A_2 A_1 A_n$. In un vertice $A_k$ con $3 \le k \le n - 1$: si incontrano due triangoli, $A_1 A_{k-1} A_k$ e $A_1 A_k A_{k+1}$, e la diagonale $A_k A_1$ sta all'interno dell'angolo $\angle A_{k-1} A_k A_{k+1}$ con lo stesso ragionamento nel vertice $A_k$. Quindi la somma dei loro due angoli è l'angolo del poligono in $A_k$. In $A_2$ e $A_n$ un solo triangolo ha un vertice, e il suo angolo è l'angolo del poligono. Quindi gli angoli dei triangoli, tutti insieme, formano gli angoli del poligono.
:::

::: figure fig:pll-polygon {fig=s16-pll-polygon width=0.87}
(a) Le diagonali da un vertice dividono un esagono convesso in $6 - 2 = 4$ triangoli. (b) Un pentagono convesso con un angolo esterno in ogni vertice. Gli angoli esterni dicono di quanto giri mentre cammini attorno al pentagono.
:::

In ogni vertice di un poligono convesso, prolunga un lato oltre il vertice, tutti nello stesso senso di rotazione attorno al poligono, come nella @fig:pll-polygon (b). L'angolo tra il prolungamento e il lato successivo è un angolo esterno del poligono. Forma una coppia di angoli adiacenti con l'angolo interno.

::: corollary cor:pll-exterior-sum (Gli angoli esterni hanno somma $360^\circ$)
Gli angoli esterni di un poligono convesso, uno in ogni vertice, hanno somma $360^\circ$.
:::

::: proof
In ogni vertice l'angolo interno e l'angolo esterno hanno somma $180^\circ$, quindi tutti insieme hanno somma $n \cdot 180^\circ$. Gli angoli interni hanno somma $(n - 2) \cdot 180^\circ$ per il @thm:pll-polygon-sum. Quindi gli angoli esterni hanno somma $n \cdot 180^\circ - (n - 2) \cdot 180^\circ = 360^\circ$.
:::

Il risultato non dipende da $n$. Se cammini attorno al poligono, in ogni vertice giri dell'angolo esterno, e alla fine guardi di nuovo nella direzione di partenza: hai fatto un giro completo.

::: corollary cor:pll-regular (Gli angoli di un poligono regolare)
In un poligono regolare con $n$ lati, ogni angolo interno è $\dfrac{(n - 2) \cdot 180^\circ}{n}$ e ogni angolo esterno è $\dfrac{360^\circ}{n}$.
:::

Qui un poligono regolare è un poligono convesso con tutti i lati uguali e tutti gli angoli uguali, come i poligoni regolari di S7. La formula segue dal @thm:pll-polygon-sum e dal @cor:pll-exterior-sum, perché gli $n$ angoli sono uguali.

::: example ex:pll-how-many-sides
Ogni angolo interno di un poligono regolare è $150^\circ$. Quanti lati ha? Ogni angolo esterno è $180^\circ - 150^\circ = 30^\circ$, e per il @cor:pll-regular, $\frac{360^\circ}{n} = 30^\circ$. Quindi $n = 12$. Con gli angoli interni: $(n - 2) \cdot 180 = 150n$ dà $30n = 360$, la stessa risposta.
:::

::: example ex:pll-pentagon-ratio
Gli angoli di un pentagono convesso stanno nel rapporto $2 : 3 : 3 : 4 : 6$. La somma è $3 \cdot 180^\circ = 540^\circ$, e $2 + 3 + 3 + 4 + 6 = 18$ parti, quindi una parte è $30^\circ$. Gli angoli sono $60^\circ$, $90^\circ$, $90^\circ$, $120^\circ$ e $180^\circ$. Ma un angolo di $180^\circ$ non è un angolo di un poligono: i due lati starebbero sulla stessa retta. Quindi nessun pentagono convesso ha gli angoli in questo rapporto. Un calcolo può dare una risposta impossibile per la figura, e l'ultimo passo di una soluzione è controllare la risposta.
:::

::: remark rem:pll-non-convex (Poligoni con rientranze)
Il @thm:pll-polygon-sum è valido per ogni poligono, convesso o no, se un angolo in una rientranza è misurato come angolo concavo, maggiore di $180^\circ$. La dimostrazione è più difficile, perché una diagonale da un vertice può uscire dal poligono. Richiede il fatto che ogni poligono ha una diagonale interna. L'@exr:pll-dart tratta il caso di un quadrilatero.
:::

::: check chk:pll-polygons
1. Trova la somma degli angoli di un ottagono convesso, e ogni angolo di un ottagono regolare.
2. Un poligono regolare può avere un angolo esterno di $25^\circ$? Di $24^\circ$?
3. Nella dimostrazione del @thm:pll-polygon-sum, dove usiamo il fatto che il poligono è convesso?
:::
