---
title: Esercizi
source: content/D1-discrete-mathematics/11-trees/exercises.md
source_hash: "3007d776"
translator: agent
reviewed_by: ""
---

::: exercise exr:tree-check-examples {level=1}
Quali di questi grafi sono alberi, quali sono foreste e quali nessuna delle due cose? Per ogni foresta, indica il numero di componenti.

1. I vertici $1, \dots, 7$ e gli archi $12$, $13$, $24$, $25$, $36$, $37$.
2. I vertici $1, \dots, 6$ e gli archi $12$, $23$, $13$, $45$, $46$.
3. I vertici $1, \dots, 8$ e gli archi $12$, $23$, $34$, $56$, $67$, $78$, $18$.
4. I vertici $1, \dots, 9$ e gli archi $12$, $34$, $35$, $67$, $68$, $69$.
:::

::: exercise exr:tree-forest-count {level=1}
1. Una foresta ha 40 vertici e 33 archi. Quante componenti ha?
2. Una foresta ha $n$ vertici e $c$ componenti, e nessun vertice di grado 0. Dimostra che ha almeno $2c$ foglie.
3. Un grafo ha 12 vertici, 11 archi e un ciclo. Dimostra che non è connesso.
:::

::: exercise exr:tree-mst-change {level=1}
Nel grafo pesato della @fig:cut-property il peso dell'arco $ac$ passa da 7 a 12.

1. Esegui l'algoritmo di Kruskal e trova il nuovo albero ricoprente di peso minimo e il suo peso.
2. Per quali valori del peso di $ac$ l'arco $ac$ appartiene all'albero ricoprente di peso minimo, se gli altri pesi restano come nella figura?
:::

::: exercise exr:tree-pruefer-hand {level=1}
1. Trova il codice di Prüfer dell'albero su $\{1, \dots, 6\}$ con archi $12$, $13$, $14$, $45$, $46$.
2. Trova l'albero su $\{1, \dots, 6\}$ con codice di Prüfer $(1, 1, 2, 2)$.
3. Verifica la @prop:tree-code-degree su entrambi gli alberi.
:::

::: exercise exr:tree-degree-k {level=2}
Sia $T$ un albero con un vertice di grado $k \ge 1$.

1. Dimostra che $T$ ha almeno $k$ foglie. (Suggerimento: parti da quel vertice e percorri un cammino lungo ogni arco.)
2. Dimostra che questa è la stima migliore possibile per ogni $k$.
3. Sia $\Delta$ il grado massimo di $T$ e $n_3$ il numero di vertici di grado almeno 3. Dimostra che $T$ ha almeno $\Delta + n_3 - 1$ foglie quando $\Delta \ge 3$.
:::

::: exercise exr:tree-cycles-count {level=2}
Sia $G$ un grafo con $n$ vertici, $m$ archi e $c$ componenti.

1. Dimostra che $G$ ha almeno $m - n + c$ cicli distinti. (Suggerimento: prendi una foresta ricoprente e aggiungi uno alla volta gli altri archi.)
2. Dimostra che $K_4$ ha più di $m - n + c$ cicli.
3. Dimostra che vale l'uguaglianza quando due cicli diversi di $G$ non hanno mai un arco in comune.
:::

::: exercise exr:tree-centre {level=2}
L'eccentricità di un vertice $v$ di un grafo connesso è la distanza massima $d(v, u)$ su tutti i vertici $u$. Il centro è l'insieme dei vertici con eccentricità minima.

1. Sia $T$ un albero con almeno 3 vertici e sia $T'$ l'albero $T$ con tutte le sue foglie tolte. Dimostra che $T$ e $T'$ hanno lo stesso centro.
2. Deduci che il centro di un albero è formato da un vertice o da due vertici adiacenti.
3. Da' un esempio di grafo connesso il cui centro ha tre vertici.
:::

::: exercise exr:tree-dyck {level=2}
Per un albero binario $T$ sia $w(T)$ la parola della @sec:rooted-trees: l'albero vuoto dà la parola vuota, e un albero con sottoalbero sinistro $L$ e sottoalbero destro $R$ dà $U \, w(L) \, D \, w(R)$.

1. Disegna i cinque alberi binari con 3 vertici e scrivi le loro parole.
2. Dimostra per induzione forte che $w(T)$ ha $n$ lettere $U$ e $n$ lettere $D$ quando $T$ ha $n$ vertici, e che nessun prefisso di $w(T)$ ha più lettere $D$ che $U$.
3. Dimostra che $w$ è una biiezione dagli alberi binari con $n$ vertici alle parole con queste proprietà. (Suggerimento: una parola non vuota di questo tipo inizia con $U$; guarda la prima posizione in cui il suo prefisso ha tante $D$ quante $U$.)
:::

::: exercise exr:tree-degree-sequence {level=2}
Sia $n \ge 2$ e siano $d_1, \dots, d_n \ge 1$ numeri con somma $2n - 2$.

1. Usa la @prop:tree-code-degree per dimostrare che esattamente
$$ \frac{(n-2)!}{(d_1 - 1)! \, (d_2 - 1)! \cdots (d_n - 1)!} $$
alberi su $\{1, \dots, n\}$ hanno $\deg i = d_i$ per ogni $i$.
2. Quanti alberi su $\{1, \dots, 6\}$ hanno i vertici 1 e 2 di grado 3 e tutti gli altri vertici di grado 1?
3. Quanti alberi su $\{1, \dots, n\}$ hanno $\deg 1 = k$?
:::

::: exercise exr:tree-k2n {level=2}
Il grafo $K_{2,n}$ ha i due vertici $a$, $b$ da un lato e $n$ vertici dall'altro.

1. Dimostra che in ogni albero ricoprente di $K_{2,n}$ esattamente uno degli $n$ vertici ha grado 2.
2. Deduci che $\tau(K_{2,n}) = n \, 2^{n-1}$.
:::

::: exercise exr:tree-union-height {level=2}
Usa union-find con unione per dimensione e senza compressione dei cammini sugli elementi $0, \dots, 2^k - 1$.

1. Da' una lista di $2^k - 1$ unioni dopo la quale qualche elemento ha $k$ passi verso la sua radice.
2. Dimostra con la @prop:tree-union-size che nessuna lista di unioni fa peggio.
3. Ora usa anche la compressione dei cammini. Dopo le tue unioni, esegui `Find` una volta su ogni elemento, in qualsiasi ordine. Dimostra che alla fine ogni elemento dista al più un passo dalla sua radice.
:::

::: exercise exr:tree-kruskal-prim-compute {level=2 compute=true}
Usa `Kruskal` e `Prim` da `examples/D1/mst`.

1. Da' agli archi di $K_n$ pesi casuali uniformi tra 0 e 1. Calcola l'albero ricoprente di peso minimo con entrambe le funzioni, per $n = 50, 100, 200, 400$ e 20 grafi ciascuno, e confronta i totali.
2. Calcola il totale medio per ogni $n$. A che cosa sembra tendere?
3. Le due funzioni danno sempre lo stesso insieme di archi? Quando possono differire?
:::

::: exercise exr:tree-cycle-property {level=3}
Sia $G$ un grafo connesso pesato in cui tutti i pesi sono distinti.

1. Dimostra la proprietà del ciclo: l'arco più pesante di un ciclo di $G$ non appartiene a nessun albero ricoprente di peso minimo.
2. L'algoritmo di cancellazione inversa (*reverse delete*) percorre gli archi dal più pesante al più leggero e cancella un arco quando il grafo resta connesso senza di esso. Dimostra che termina con l'albero ricoprente di peso minimo.
3. Dimostra che l'albero ricoprente di peso minimo è unico, per la proprietà del taglio o per la proprietà del ciclo.
:::

::: exercise exr:tree-bottleneck {level=3}
Sia $T$ un albero ricoprente di peso minimo di un grafo connesso pesato $G$. Per un cammino $P$ sia $\max P$ il peso massimo di un arco di $P$.

1. Dimostra che per ogni coppia di vertici $u$ e $v$ il cammino $P$ da $u$ a $v$ in $T$ ha il valore minimo di $\max P$ tra tutti i cammini da $u$ a $v$ in $G$.
2. Un albero ricoprente a collo di bottiglia minimo è un albero ricoprente il cui arco più pesante è il più leggero possibile. Dimostra che ogni albero ricoprente di peso minimo lo è, e da' un esempio di un albero ricoprente a collo di bottiglia minimo che non è un albero ricoprente di peso minimo.
:::

::: exercise exr:tree-rooted-labelled {level=3}
Un albero etichettato con radice è un albero su $\{1, \dots, n\}$ con un vertice scelto come radice.

1. Dimostra che ci sono $n^{n-1}$ alberi etichettati con radice.
2. Una foresta con radice è una foresta in cui ogni componente ha una radice scelta. Costruisci un albero su $\{0, 1, \dots, n\}$ a partire da una foresta con radice su $\{1, \dots, n\}$ collegando 0 a ogni radice. Dimostra che questa è una biiezione e che ci sono $(n+1)^{n-1}$ foreste con radice su $\{1, \dots, n\}$.
3. Quante foreste con radice su $\{1, \dots, n\}$ hanno esattamente $k$ componenti? (Suggerimento: usa la parte 3 dell'@exr:tree-degree-sequence.)
:::

::: exercise exr:tree-pruefer-compute {level=3 compute=true}
Usa `Encode` e `Decode` da `examples/D1/pruefer`. Una parola casuale di lunghezza $n - 2$ dà un albero casuale, con gli $n^{n-2}$ alberi tutti ugualmente probabili.

1. Verifica per 2000 parole casuali con $n = 1000$ che `Encode` applicata al risultato di `Decode` restituisce la parola.
2. Trova il numero medio di foglie di un albero casuale con $n = 10, 100, 1000$ vertici.
3. Usa la @prop:tree-code-degree per dimostrare che il numero atteso di foglie è $n (1 - 1/n)^{n-2}$ e confrontalo con $n / e$.
:::

::: exercise exr:tree-kirchhoff-cayley {level=4}
Questo esercizio usa determinanti e autovalori di A1 e si può saltare. La matrice laplaciana di un grafo con vertici $1, \dots, n$ ha $\deg v$ nella posizione $(v, v)$, $-1$ nella posizione $(u, v)$ quando $u$ e $v$ sono adiacenti, e 0 altrove. Kirchhoff [@kirchhoff1847] dimostrò che $\tau(G)$ è il determinante della matrice che si ottiene cancellando una riga e la stessa colonna dalla matrice laplaciana.

1. Dimostra che per $K_n$ questa matrice è $n I - J$, di dimensione $n - 1$, dove $J$ ha tutte le voci uguali a 1.
2. Trova gli autovalori di $J$ e di $n I - J$ e deduci la formula di Cayley $\tau(K_n) = n^{n-2}$ [@cayley1889].
3. Usa lo stesso metodo per il grafo $K_n$ senza un arco e mostra che ha $(n - 2) \, n^{n-3}$ alberi ricoprenti. Verifica per $n = 4$.
:::
