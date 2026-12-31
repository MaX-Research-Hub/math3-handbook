---
title: Passeggiate e parità
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/04-ogr-parity.md
source_hash: "c3f210da"
translator: agent
reviewed_by: ""
---

Il lemma delle strette di mano è un enunciato sulla parità, e la parità attraversa molti problemi sui grafi. Il teorema di Eulero di D1 è il primo esempio: un grafo connesso ha una passeggiata chiusa che usa ogni arco esattamente una volta se e solo se ogni grado è pari (@thm:euler-trail). La dimostrazione cammina lungo archi non ancora usati finché non si blocca, e la parità dei gradi dice dove può bloccarsi. Questa sezione usa la stessa passeggiata per etichettare gli archi e poi suddivide un grafo in due parti con gradi pari.

## Etichette lungo una passeggiata

::: proposition prop:ogr-imo1991 (IMO 1991, Problema 4)
Sia $G$ un grafo connesso con $k$ archi. Allora gli archi possono essere etichettati con $1, 2, \dots, k$ in modo che in ogni vertice in cui arrivano due o più archi il [[greatest-common-divisor|massimo comun divisore]] delle etichette in quel vertice sia 1.
:::

Due interi consecutivi $j$ e $j + 1$ hanno massimo comun divisore 1, perché un divisore comune divide la loro differenza 1. Perciò basta assegnare a ogni vertice di grado almeno 2 due etichette consecutive, oppure l'etichetta 1. Una passeggiata lo fa: un vertice interno a una passeggiata riceve le etichette dell'arco con cui ci entra e dell'arco con cui ne esce.

::: proof
Scegli un vertice $v_0$ e parti da lì camminando lungo archi non ancora etichettati. Etichetta gli archi $1, 2, 3, \dots$ nell'ordine della passeggiata, e fermati quando il vertice corrente non ha più archi non etichettati. Se restano archi non etichettati, allora qualche vertice che è già su un arco etichettato ha un arco non etichettato, perché $G$ è connesso. Inizia una nuova passeggiata da lì e continua le etichette da dove l'ultima passeggiata si è fermata. Ripeti finché ogni arco non ha un'etichetta.

Ogni passeggiata dopo la prima inizia in un vertice che è già su un arco etichettato. Perciò la prima volta che un vertice $u \ne v_0$ riceve un'etichetta, un arco con qualche etichetta $j$ entra in $u$ nel mezzo di una passeggiata. In quel momento esattamente un arco in $u$ ha un'etichetta. Se $\deg(u) \ge 2$, la passeggiata non si blocca in $u$ ed esce da $u$ lungo un arco con etichetta $j + 1$. Quindi $u$ ha le etichette $j$ e $j + 1$, e il loro massimo comun divisore è 1. Il vertice $v_0$ ha l'etichetta 1.
:::

La @fig:ogr-labels applica la dimostrazione a un grafo con dieci archi.

::: figure fig:ogr-labels {fig=d11-ogr-labels}
Un grafo con 7 vertici e 10 archi, etichettato dalle passeggiate della dimostrazione. La prima passeggiata parte da $v_0$, usa le etichette da 1 a 5 (in colore) e si ferma in un vertice dove ogni arco ha un'etichetta. La seconda passeggiata riparte da $v_0$ e usa le etichette da 6 a 9, e la terza passeggiata usa l'etichetta 10. Ogni vertice diverso da $v_0$ ha due etichette consecutive.
:::

## Due parti con gradi pari

Il teorema seguente è un'induzione che chiede un po' di attenzione. Per un insieme $A$ di vertici, il sottografo indotto da $A$ ha i vertici di $A$ e gli archi di $G$ con entrambi gli estremi in $A$ (un [[induced-subgraph|sottografo indotto]]). Indichiamo con $N(v)$ l'insieme dei vicini di $v$.

::: theorem thm:ogr-gallai-even (Gallai)
I vertici di ogni grafo possono essere suddivisi in due insiemi $A$ e $B$ in modo che nel sottografo indotto da $A$, e nel sottografo indotto da $B$, ogni grado sia pari.
:::

Uno dei due insiemi può essere vuoto. Se ogni grado di $G$ è pari, allora funzionano $A = V$ e $B = \varnothing$. L'induzione elimina un vertice di grado dispari e modifica il grafo attorno a esso in modo che la parità funzioni.

::: proof
Usiamo l'induzione sul numero $n$ di vertici. Per $n = 0$ non c'è niente da dimostrare. Sia $n \ge 1$. Se ogni grado è pari, prendi $A = V$ e $B = \varnothing$. Altrimenti sia $v$ un vertice di grado dispari.

Costruisci un grafo $G'$ sugli altri $n - 1$ vertici. Due vertici entrambi in $N(v)$ sono uniti in $G'$ esattamente quando non lo sono in $G$. Ogni altra coppia è unita in $G'$ esattamente quando lo è in $G$. Per ipotesi induttiva, i vertici di $G'$ si suddividono in $A'$ e $B'$ con tutti i gradi pari nei sottografi di $G'$ che essi inducono.

Sia $a = \lvert N(v) \cap A' \rvert$ e $b = \lvert N(v) \cap B' \rvert$. Allora $a + b = \deg(v)$ è dispari, quindi esattamente uno tra $a$ e $b$ è pari. Supponi che $a$ sia pari; l'altro caso è identico con i nomi cambiati. Poni $A = A' \cup \{v\}$ e $B = B'$. Controlliamo ogni vertice in $G$.

Il vertice $v$ ha $a$ vicini in $A$, un numero pari. Un vertice $u \notin N(v)$ ha in $G$ e in $G'$ gli stessi archi verso gli altri vertici del suo insieme, e non è unito a $v$. Perciò il suo grado resta pari.

Ora sia $u \in N(v) \cap A'$. In $A'$, il vertice $u$ ha $a - 1$ altri vertici di $N(v)$. Supponi che $u$ sia unito a $x$ di essi in $G$, e quindi a $a - 1 - x$ di essi in $G'$. Tutti gli altri archi di $u$ interni ad $A'$ sono gli stessi in entrambi i grafi. In $G$, il vertice $u$ ha anche l'arco verso $v \in A$. Perciò il grado di $u$ dentro $A$ in $G$ è uguale al suo grado dentro $A'$ in $G'$, con variazione
$$ x - (a - 1 - x) + 1 = 2x - a + 2 , $$
che è pari perché $a$ è pari. Infine, sia $u \in N(v) \cap B'$. Lo stesso conteggio, con $b - 1$ al posto di $a - 1$ e senza l'arco verso $v$ in $B$, dà la variazione $x - (b - 1 - x) = 2x - b + 1$. Questa è pari perché $b$ è dispari. Quindi tutti i gradi dentro $A$ e dentro $B$ sono pari.
:::

La @fig:ogr-even-split mostra una suddivisione di questo tipo. La dimostrazione dà un modo per calcolarla, eliminando via via i vertici di grado dispari.

::: figure fig:ogr-even-split {fig=d11-ogr-even-split}
Un grafo con 8 vertici e gradi $4, 3, 3, 5, 3, 2, 3, 5$, suddiviso dall'induzione del @thm:ogr-gallai-even. I quattro vertici del primo insieme inducono un ciclo, e lo stesso vale per i quattro del secondo, quindi ogni grado dentro un insieme è 2. Gli archi tratteggiati grigi vanno tra i due insiemi e non contano.
:::

T. Gallai dimostrò questo teorema negli anni Sessanta; è un esercizio nel libro di Lovász [@lovasz1993]. Un breve trucco trasforma il teorema in una suddivisione in cui tutti i gradi dentro $A$ sono pari e tutti i gradi dentro $B$ sono dispari (@exr:ogr-gallai-odd).

::: check chk:ogr-parity
1. Etichetta gli archi del cammino con 3 archi con il metodo della @prop:ogr-imo1991, con la prima passeggiata che parte da un estremo. Poi etichettali di nuovo, con la prima passeggiata che parte da un vertice di grado 2. Verifica la condizione in entrambi i casi.
2. Suddividi i vertici del triangolo $K_3$ come nel @thm:ogr-gallai-even. Fai lo stesso per il cammino con 3 vertici.
3. Nella dimostrazione del @thm:ogr-gallai-even, il vertice $v$ ha grado 3, e $a = 1$, $b = 2$. In quale insieme va $v$?
4. Perché nel passo della dimostrazione $v$ non si può scegliere con grado pari?
:::
