---
title: Ordinamento
source: content/D1-discrete-mathematics/16-asymptotics/04-sorting.md
source_hash: "ad99f2ee"
translator: agent
reviewed_by: ""
---

Ordinare una lista significa mettere i suoi elementi in ordine crescente. In questa sezione l'input è una lista $a_0, a_1, \dots, a_{n-1}$ di numeri, e gli algoritmi conoscono i numeri solo attraverso confronti $a_i \le a_j$. Contiamo questi confronti. Gli altri passi dei due algoritmi di questa sezione sono al più un multiplo costante dei confronti, più un multiplo costante di $n$.

L'output deve essere una lista ordinata con gli stessi elementi dell'input, ciascuno ripetuto tante volte quante nell'input. In altre parole, l'output è $a_{\pi(0)} \le a_{\pi(1)} \le \dots \le a_{\pi(n-1)}$ per una permutazione $\pi$ di $\{0, \dots, n-1\}$.

## Ordinamento per inserimento

L'ordinamento per inserimento prende gli elementi uno alla volta e inserisce ciascuno al suo posto tra gli elementi che lo precedono.

::: algorithm alg:insertion-sort (Ordinamento per inserimento)
1. per $i = 1, \dots, n - 1$:
2. $\quad$ poni $x = a_i$ e $j = i$
3. $\quad$ finché $j > 0$ e $a_{j-1} > x$:
4. $\quad\quad$ poni $a_j = a_{j-1}$ e $j = j - 1$
5. $\quad$ poni $a_j = x$
:::

::: lean alg:insertion-sort
:::

La riga 4 sposta un elemento maggiore di una posizione verso destra, e la riga 5 mette $x$ nello spazio libero. La @fig:insertion-sort-trace mostra un'esecuzione sulla lista $5, 2, 4, 6, 1, 3$. La funzione `InsertionSort` di `examples/D1/sorting` conta i confronti della riga 3 tra $a_{j-1}$ e $x$.

::: figure fig:insertion-sort-trace {fig=d1-insertion-sort-trace width=0.9}
Ordinamento per inserimento su $5, 2, 4, 6, 1, 3$. Ogni riga mostra la lista prima del passaggio per $i = 1, \dots, 5$, e l'ultima riga mostra il risultato. La parte evidenziata $a_0, \dots, a_{i-1}$ è ordinata. L'anello contrassegna $x = a_i$, e la freccia lo porta al suo posto; gli elementi che attraversa si spostano di una posizione a destra. Le colonne a destra contano i confronti e gli spostamenti di ogni passaggio, 12 e 9 in totale.
:::

::: proposition prop:asy-insertion-correct (L'ordinamento per inserimento è corretto)
L'ordinamento per inserimento trasforma la lista in una lista ordinata con gli stessi elementi.
:::

::: proof
Il ciclo delle righe da 1 a 5 ha questo invariante. Prima del passaggio per $i$, gli elementi $a_0, \dots, a_{i-1}$ sono i primi $i$ elementi dell'input in ordine crescente, e $a_i, \dots, a_{n-1}$ sono ancora gli elementi dell'input nelle loro posizioni. Vale per $i = 1$, poiché una lista di un solo elemento è ordinata. Durante il passaggio per $i$, il ciclo interno delle righe 3 e 4 sposta di una posizione verso destra gli elementi di $a_0, \dots, a_{i-1}$ che sono maggiori di $x$. Si ferma alla prima posizione $j$ con $j = 0$ oppure $a_{j-1} \le x$. L'@exr:asy-insertion-invariant dimostra questo fatto con un invariante del ciclo interno. Poi la riga 5 colloca $x$ nella posizione $j$. Tutti gli elementi prima di $j$ sono al più $x$, tutti gli elementi dopo $j$ fino alla posizione $i$ sono maggiori di $x$, ed entrambe le parti sono ancora ordinate. Quindi $a_0, \dots, a_i$ è ordinato e consiste nei primi $i + 1$ elementi dell'input. Quando il ciclo termina, $i = n$, e tutta la lista è ordinata.
:::

::: lean prop:asy-insertion-correct
:::

## Contare le inversioni

Quanti confronti fa l'ordinamento per inserimento? Dipende da quanto l'input è lontano dall'essere ordinato. Un'inversione di una lista è una coppia di posizioni $i < j$ con $a_i > a_j$. Una lista ordinata non ha inversioni, e la lista $n - 1, n - 2, \dots, 0$ ha tutte $\binom{n}{2}$ coppie come inversioni. La lista della @fig:insertion-sort-trace ha 9 inversioni: il 5 precede 2, 4, 1 e 3, e così via.

::: proposition prop:asy-insertion-cost (Il costo dell'ordinamento per inserimento)
Sia $I$ il numero di inversioni dell'input. Allora l'ordinamento per inserimento fa esattamente $I$ spostamenti alla riga 4, e tra $I$ e $I + n - 1$ confronti. Nel caso peggiore fa $\binom{n}{2} = n(n-1)/2$ confronti.
:::

::: proof
Uno spostamento alla riga 4 avviene quando $a_{j-1} > x$, e di fatto scambia due vicini che formano un'inversione. Uno scambio del genere toglie questa inversione e non cambia nessun'altra coppia. L'algoritmo termina con una lista ordinata, che non ha inversioni. Quindi ci sono esattamente $I$ spostamenti. Ogni confronto della riga 3 è seguito da uno spostamento, tranne l'ultimo confronto di un passaggio, quando il ciclo si ferma con $a_{j-1} \le x$. Ci sono $n - 1$ passaggi, quindi il numero di confronti è tra $I$ e $I + n - 1$. La lista in ordine decrescente ha $I = \binom{n}{2}$, e in ogni passaggio ogni confronto porta a uno spostamento, quindi servono $\binom{n}{2}$ confronti. Nessun input richiede di più, poiché il passaggio $i$ fa al più $i$ confronti e $1 + 2 + \dots + (n-1) = \binom{n}{2}$.
:::

::: lean prop:asy-insertion-cost
:::

Quindi il tempo di esecuzione dell'ordinamento per inserimento è $\Theta(n^2)$. Su una lista ordinata fa solo $n - 1$ confronti, e su una lista con poche inversioni è veloce. Se $n$ numeri distinti sono in un ordine scelto uniformemente a caso, ogni coppia è un'inversione con probabilità $1/2$. Quindi il numero medio di inversioni è $n(n-1)/4$, e il tempo medio è comunque $\Theta(n^2)$.

## Ordinamento per fusione

L'ordinamento per fusione divide la lista in due metà, ordina ciascuna metà con lo stesso metodo e fonde le due metà ordinate.

::: algorithm alg:merge-sort (Ordinamento per fusione)
Per ordinare una lista $a$ di lunghezza $n$:

1. se $n \le 1$: restituisci $a$
2. ordina i primi $\lfloor n/2 \rfloor$ elementi con l'ordinamento per fusione, e chiama il risultato $x$
3. ordina gli altri $\lceil n/2 \rceil$ elementi con l'ordinamento per fusione, e chiama il risultato $y$
4. restituisci la fusione di $x$ e $y$

Per fondere le liste ordinate $x_0 \le \dots \le x_{p-1}$ e $y_0 \le \dots \le y_{q-1}$: parti con $i = j = 0$ e un output vuoto. Finché $i < p$ e $j < q$, confronta $x_i$ con $y_j$, aggiungi il minore all'output (prendi $x_i$ se sono uguali) e va' avanti in quella lista. Alla fine, aggiungi il resto della lista non ancora consumata.
:::

::: lean alg:merge-sort
:::

Le funzioni `MergeSort` e `Merge` di `examples/D1/sorting` eseguono questi passi e contano i confronti.

::: lemma lem:asy-merge (Fusione)
La fusione delle liste ordinate $x$ e $y$ di lunghezze $p$ e $q$ è una lista ordinata che contiene gli elementi di $x$ e $y$. Richiede al più $p + q - 1$ confronti, se $p + q \ge 1$.
:::

::: proof
Lasciamo la dimostrazione all'@exr:asy-merge-proof.
:::

::: lean lem:asy-merge
:::

::: theorem thm:merge-sort-correct (L'ordinamento per fusione è corretto)
Per ogni lista $a$ di lunghezza $n$, l'ordinamento per fusione restituisce una lista ordinata con gli stessi elementi di $a$.
:::

::: proof
Per induzione forte su $n$ (@thm:strong-induction). Per $n \le 1$ la lista è ordinata, e l'algoritmo la restituisce. Sia $n \ge 2$, e supponi che l'enunciato valga per tutte le liste più corte. Le due metà hanno lunghezze $\lfloor n/2 \rfloor$ e $\lceil n/2 \rceil$, entrambe minori di $n$ e almeno 1. Per l'ipotesi induttiva, $x$ e $y$ sono ordinate, e insieme hanno gli elementi di $a$. Per il @lem:asy-merge, la loro fusione è ordinata e ha questi elementi.
:::

::: lean thm:merge-sort-correct
:::

La @fig:merge-sort-tree mostra le chiamate dell'ordinamento per fusione su 8 elementi come un albero. Ogni livello dell'albero esegue fusioni di lunghezza totale $n$, quindi fa meno di $n$ confronti, e ci sono $\log_2 n$ livelli con fusioni. Questo dà la stima che segue. Per potenze di 2, il Capitolo 6 ha risolto la ricorrenza $M(n) = 2 M(n/2) + n$ con $M(1) = 0$, e ha trovato $M(n) = n \log_2 n$ (@ex:rec-merge). Qui dimostriamo una stima per ogni $n$.

::: figure fig:merge-sort-tree {fig=d1-merge-sort-tree width=1.0}
Ordinamento per fusione su 8 elementi. La metà superiore divide la lista fino a singoli elementi; la metà inferiore fonde di nuovo le parti ordinate. Ciascuno dei tre livelli di fusione fonde liste di lunghezza totale 8, con al più 7 confronti; i numeri a destra sono i confronti che questo input richiede a ogni livello.
:::

::: proposition prop:asy-merge-cost (Il costo dell'ordinamento per fusione)
Sia $C(n)$ il numero massimo di confronti che l'ordinamento per fusione fa su una lista di lunghezza $n$. Allora $C(1) = 0$ e $C(n) \le n \lceil \log_2 n \rceil$ per ogni $n \ge 1$. Quindi il tempo di esecuzione dell'ordinamento per fusione è $O(n \log n)$.
:::

::: proof
Per induzione forte su $n$. Per $n = 1$ non c'è alcun confronto. Sia $n \ge 2$ e $k = \lceil \log_2 n \rceil$, quindi $2^{k-1} < n \le 2^k$. Le metà hanno lunghezze $\lfloor n/2 \rfloor$ e $\lceil n/2 \rceil$, entrambe al più $2^{k-1}$. Quindi $\lceil \log_2 m \rceil \le k - 1$ per ciascuna delle due lunghezze $m$. Per l'ipotesi induttiva e il @lem:asy-merge,
$$ C(n) \le \lfloor n/2 \rfloor (k - 1) + \lceil n/2 \rceil (k - 1) + (n - 1) = n(k - 1) + n - 1 < n k . $$
:::

::: lean prop:asy-merge-cost
:::

Il caso peggiore esatto è $C(n) = n \lceil \log_2 n \rceil - 2^{\lceil \log_2 n \rceil} + 1$, che vale $0, 1, 3, 5, 8, 11, 14, 17$ per $n = 1, \dots, 8$.

## Tempi misurati

I conteggi dei confronti prevedono la crescita del tempo. La @fig:timing-plot mette alla prova la previsione. Abbiamo eseguito entrambe le funzioni Go su liste di numeri casuali sul nostro server, da 1000 a 128 000 elementi, e abbiamo preso il tempo minimo di cinque esecuzioni. Su una scala logaritmica in entrambe le direzioni, un tempo $C n^e$ diventa una retta di pendenza $e$, poiché $\log t = \log C + e \log n$.

::: figure fig:timing-plot {fig=d1-timing-plot width=0.9}
Tempi misurati dell'ordinamento per inserimento (quadrati) e dell'ordinamento per fusione (punti) su liste casuali di lunghezza $n$, su una scala logaritmica in entrambe le direzioni. Le linee grigie sono $c n^2$ e $c' n \log_2 n$, adattate alla misura più grande. Le pendenze adattate sono 2,09 e 0,98.
:::

La pendenza per l'ordinamento per inserimento è vicina a 2, come prevede il conteggio $\Theta(n^2)$. L'ordinamento per fusione dà una pendenza vicina a 1. Il fattore $\log_2 n$ cresce da 10 a 17 in questo intervallo, troppo lentamente per essere visibile in una pendenza, e altri programmi sul server disturbano le esecuzioni brevi. Per $n = 128\,000$, l'ordinamento per inserimento ha richiesto 3,9 secondi e l'ordinamento per fusione 0,06 secondi. Per un milione di elementi, l'ordinamento per fusione ha richiesto 0,42 secondi e l'ordinamento per inserimento 6 minuti e 54 secondi.

Il quicksort, un algoritmo molto usato, sceglie un elemento a caso e divide la lista negli elementi minori e in quelli maggiori. Fa $\binom{n}{2}$ confronti nel caso peggiore, ma circa $2 n \ln n$ in media, come mostra l'@exr:dp-quicksort con le indicatrici.

::: check chk:asy-sorting
1. Quante inversioni ha la lista $3, 1, 2, 5, 4$? Quanti confronti fa l'ordinamento per inserimento su di essa?
2. Su quali liste l'ordinamento per inserimento non fa alcuno spostamento? Quanti confronti fa su di esse?
3. Fondi le liste $1, 4, 9$ e $2, 3, 10, 12$. Quanti confronti servono?
:::
