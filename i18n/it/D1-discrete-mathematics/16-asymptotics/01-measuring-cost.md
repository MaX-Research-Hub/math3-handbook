---
title: Come misurare il costo
source: content/D1-discrete-mathematics/16-asymptotics/01-measuring-cost.md
source_hash: "e0f0edcf"
translator: agent
reviewed_by: ""
---

Un algoritmo è una lista finita di istruzioni che trasforma un input in un output. Per confrontare due algoritmi per lo stesso compito serve una misura del loro costo che non dipenda dal computer né dal linguaggio di programmazione.

## Passi

Contiamo i passi su un modello semplice di computer. La macchina ha una memoria di celle numerate, e ogni cella contiene un intero di dimensione moderata. Un *passo* è un'operazione aritmetica (addizione, sottrazione, moltiplicazione o divisione) tra due interi nelle celle, un confronto tra due di questi interi, la lettura o la scrittura di una cella, oppure un salto a un'altra istruzione. Un computer reale esegue ciascuna di queste operazioni in un tempo che non supera un valore fisso, oggi pochi nanosecondi. Quindi il tempo di un programma è al più il suo numero di passi moltiplicato per una costante, e la costante dipende dalla macchina ma non dall'input.

Non contiamo neppure i passi in modo esatto. Una riga di un programma come `a[j] = a[j-1]` richiede alcuni passi, e il numero esatto dipende dalla traduzione in istruzioni di macchina. Contiamo un'unità ogni volta che si passa per una riga di questo tipo, oppure contiamo solo un tipo di operazione, come i confronti tra elementi dell'input. La Sezione 2 spiega con precisione perché così si perde solo un fattore costante.

Il costo dipende dall'input. Input più grandi costano di più, quindi misuriamo il costo come funzione di una dimensione $n$ dell'input: la lunghezza di una lista, oppure il numero di vertici e archi di un grafo. Input della stessa dimensione possono comunque avere costi diversi, e prendiamo il peggiore.

::: definition def:running-time (Tempo di esecuzione)
Sia $A$ un algoritmo, e supponi che ogni input di $A$ abbia una dimensione, un numero naturale. Il **tempo di esecuzione** di $A$ è la funzione $T_A$ definita da
$$ T_A(n) = \max \{ \text{numero di passi di } A \text{ su } x : x \text{ un input di dimensione } n \} . $$
:::

::: lean def:running-time
:::

Questo è il tempo di esecuzione nel caso peggiore. Il caso peggiore è una garanzia: nessun input di dimensione $n$ costa di più. Il costo nel caso migliore usa il minimo al posto del massimo, ed è raramente utile. Il costo medio richiede una probabilità sugli input di dimensione $n$, ed è il valore atteso del numero di passi, come nel Capitolo 15. La Sezione 4 calcola una media di questo tipo per l'ordinamento per inserimento.

::: example ex:asy-linear-search (Ricerca lineare)
Per trovare un numero $x$ in una lista $a_0, a_1, \dots, a_{n-1}$, confronta $x$ con $a_0$, poi con $a_1$, e così via, finché non trovi $x$ o arrivi alla fine. Se $x$ non è nella lista, servono $n$ confronti, quindi il caso peggiore è di $n$ confronti. Se $x$ è nella lista in una posizione $i$ scelta uniformemente a caso, il numero di confronti è $i + 1$, con valore atteso
$$ \frac{1}{n} \sum_{i=0}^{n-1} (i + 1) = \frac{n + 1}{2} . $$
:::

::: example ex:asy-bfs-cost (Visita in ampiezza)
La visita in ampiezza (@alg:bfs) su un grafo con $n$ vertici e $m$ archi, memorizzato con liste di adiacenza, inserisce ogni vertice nella coda al più una volta e lo estrae al più una volta. Quando estrae un vertice $u$, legge la lista dei vicini di $u$, che ha $\deg(u)$ voci. Quindi il numero di passaggi nel ciclo interno è al più $\sum_u \deg(u) = 2m$, per il lemma delle strette di mano (@thm:handshake). Ogni passaggio e ogni vertice richiedono un numero limitato di passi, quindi il tempo di esecuzione è al più $c (n + m)$ per una costante $c$.
:::

## Ricerca binaria

Se la lista è ordinata, possiamo fare molto meglio della ricerca lineare. Confronta $x$ con l'elemento centrale. Se $x$ è maggiore, allora $x$ può trovarsi solo nella metà destra, altrimenti solo nella metà sinistra.

::: algorithm alg:binary-search (Ricerca binaria)
In ingresso: numeri $a_0 \le a_1 \le \dots \le a_{n-1}$ e un numero $x$.

1. imposta $\mathit{lo} = 0$ e $\mathit{hi} = n$
2. finché $\mathit{lo} < \mathit{hi}$:
3. $\quad$ imposta $\mathit{mid} = \mathit{lo} + \lfloor (\mathit{hi} - \mathit{lo})/2 \rfloor$
4. $\quad$ se $a_{\mathit{mid}} = x$: restituisci $\mathit{mid}$
5. $\quad$ se $a_{\mathit{mid}} < x$: imposta $\mathit{lo} = \mathit{mid} + 1$; altrimenti imposta $\mathit{hi} = \mathit{mid}$
6. restituisci «non trovato»
:::

::: lean alg:binary-search
:::

Le posizioni $i$ con $\mathit{lo} \le i < \mathit{hi}$ formano l'intervallo che resta da cercare. La @fig:binary-search mostra una ricerca in una lista di 16 numeri. La funzione `Search` di `examples/D1/binsearch` esegue gli stessi passi e conta i giri:

```go file=examples/D1/binsearch/binsearch.go region=search
lo, hi := 0, len(a) // invariant: if x is in a, then x is in a[lo:hi]
for lo < hi {
    rounds++
    mid := lo + (hi-lo)/2
    switch {
    case a[mid] == x:
        return mid, rounds
    case a[mid] < x:
        lo = mid + 1 // x is not in a[lo:mid+1]
    default:
        hi = mid // x is not in a[mid:hi]
    }
}
```

::: figure fig:binary-search {fig=d1-binary-search width=1.0}
Ricerca binaria di $x = 37$ in una lista ordinata di 16 numeri. Ogni riga mostra l'intervallo da $\mathit{lo}$ a $\mathit{hi} - 1$ che resta da cercare, e l'anello contrassegna l'elemento centrale. La ricerca confronta $x$ con 29, 50, 41 e 37, e trova $x$ al quarto giro. Ogni giro dimezza almeno l'intervallo.
:::

Perché la ricerca binaria è corretta? I commenti nel codice enunciano una proprietà che il ciclo conserva. Una proprietà così è lo strumento principale per dimostrare che un ciclo fa ciò che deve.

::: definition def:loop-invariant (Invariante di ciclo)
Un **invariante di ciclo** è un enunciato sulle variabili dell'algoritmo con due proprietà. Vale quando il ciclo inizia. Se vale prima di un passaggio del ciclo, allora vale anche dopo.
:::

::: lean def:loop-invariant
:::

Per induzione sul numero di passaggi, un invariante di ciclo vale dopo ogni passaggio, e quindi vale quando il ciclo si ferma. Per dimostrare la correttezza di un ciclo, scegli un invariante che, insieme alla condizione che ferma il ciclo, dia il risultato che vuoi.

::: proposition prop:asy-binary-search (La ricerca binaria è corretta e veloce)
Su una lista ordinata di lunghezza $n \ge 1$, la ricerca binaria restituisce una posizione di $x$ se $x$ è nella lista, e «non trovato» altrimenti. Esegue al più $\lfloor \log_2 n \rfloor + 1$ giri.
:::

::: proof
L'invariante è: se $x$ è nella lista, allora $x = a_i$ per qualche $i$ con $\mathit{lo} \le i < \mathit{hi}$. Vale all'inizio, con $\mathit{lo} = 0$ e $\mathit{hi} = n$. Supponi che valga prima di un giro che non restituisce nulla. Se $a_{\mathit{mid}} < x$, allora $a_i \le a_{\mathit{mid}} < x$ per ogni $i \le \mathit{mid}$, poiché la lista è ordinata. Quindi $x$ non si trova in una posizione fino a $\mathit{mid}$, e il nuovo intervallo da $\mathit{mid} + 1$ a $\mathit{hi}$ contiene ancora ogni posizione di $x$. Se $a_{\mathit{mid}} > x$, allora nello stesso modo $x$ non si trova in nessuna posizione da $\mathit{mid}$ in poi, e impostare $\mathit{hi} = \mathit{mid}$ mantiene l'invariante.

L'algoritmo restituisce $\mathit{mid}$ solo quando $a_{\mathit{mid}} = x$, quindi una posizione restituita è corretta. Se il ciclo si ferma, allora $\mathit{lo} \ge \mathit{hi}$, nessuna posizione $i$ soddisfa $\mathit{lo} \le i < \mathit{hi}$, e l'invariante dice che $x$ non è nella lista.

Ora contiamo i giri. Sia $L = \mathit{hi} - \mathit{lo}$ la lunghezza dell'intervallo prima di un giro, e sia $h = \lfloor L/2 \rfloor$, così che $\mathit{mid} = \mathit{lo} + h$. La parte sinistra ha lunghezza $h$, e la parte destra ha lunghezza $L - h - 1 \le h$. Quindi dopo il giro la lunghezza è al più $\lfloor L/2 \rfloor$. Dopo $k$ giri la lunghezza è al più $\lfloor n / 2^k \rfloor$, poiché $\lfloor \lfloor m/2 \rfloor / 2 \rfloor = \lfloor m/4 \rfloor$ e così via. Sia $k = \lfloor \log_2 n \rfloor + 1$. Allora $2^k > n$, quindi dopo $k$ giri la lunghezza è 0, e il ciclo si ferma se non ha già restituito prima.
:::

::: lean prop:asy-binary-search
:::

Per una lista ordinata di un milione di nomi, la ricerca binaria richiede al più $\lfloor \log_2 10^6 \rfloor + 1 = 20$ confronti, mentre la ricerca lineare potrebbe richiedere un milione. Nell'@exr:asy-binary-cost dimostri che alcune ricerche richiedono tutti $\lfloor \log_2 n \rfloor + 1$ giri.

::: pitfall pit:asy-mid-overflow (Calcolo dell'elemento centrale)
La riga 3 calcola $\mathit{lo} + \lfloor (\mathit{hi} - \mathit{lo})/2 \rfloor$ e non $\lfloor (\mathit{lo} + \mathit{hi})/2 \rfloor$. In matematica le due espressioni sono uguali. In un programma con interi di dimensione fissa, la somma $\mathit{lo} + \mathit{hi}$ può superare il massimo intero rappresentabile per liste lunghe, mentre $\mathit{hi} - \mathit{lo}$ no.
:::

## Passi e secondi

Il numero di passi prevede come cresce il tempo, ma non il tempo stesso. La Sezione 4 misura i tempi di esecuzione di due programmi Go e confronta le misure con i conteggi. Per input grandi, la crescita di quel numero decide quale algoritmo è più veloce, e le Sezioni 2 e 3 danno gli strumenti per confrontare la crescita.

::: check chk:asy-cost
1. Quanti confronti fa la ricerca lineare nel caso migliore? Nel caso peggiore quando $x$ è nella lista?
2. Esegui la ricerca binaria per $x = 40$ sulla lista della @fig:binary-search. Con quali elementi confronta $x$ e che cosa restituisce?
3. Nella dimostrazione della @prop:asy-binary-search, perché la parte destra dell'intervallo non è mai più lunga della parte sinistra?
:::
