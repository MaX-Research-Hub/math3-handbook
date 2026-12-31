---
title: Costruzioni induttive
source: content/D11-olympiad-combinatorics/11-construction-proofs/02-cons-induction.md
source_hash: "0235446f"
translator: agent
reviewed_by: ""
---

Una costruzione induttiva costruisce l'oggetto per $n + 1$ a partire dall'oggetto per $n$. La dimostrazione che l'oggetto è corretto segue la stessa induzione. Questa sezione costruisce due elenchi di parole binarie in questo modo. Una **parola binaria** di lunghezza $d$ è una fila di $d$ bit, ciascuno 0 o 1, e ce ne sono $2^d$.

## Il codice di Gray

Possiamo elencare tutte le parole binarie di lunghezza $d$ in modo che ogni parola differisca dalla successiva in esattamente una posizione? In D1 questo è un ciclo hamiltoniano dell'ipercubo $Q_d$, e l'@exr:conn-gray-code lo richiede. Ecco la costruzione per riflessione.

::: definition def:cons-gray (Il codice di Gray riflesso)
Il **codice di Gray riflesso** $G_d$ è un elenco delle parole binarie di lunghezza $d$. L'elenco $G_1$ è $0, 1$. Per $d \ge 1$, l'elenco $G_{d+1}$ è l'elenco $G_d$ con uno 0 messo davanti a ogni parola, seguito dall'elenco $G_d$ in ordine inverso con un 1 messo davanti a ogni parola.
:::

Quindi $G_2$ è $00, 01, 11, 10$, e $G_3$ è $000, 001, 011, 010, 110, 111, 101, 100$. La @fig:cons-gray mostra gli elenchi e il ciclo che $G_3$ forma sul cubo.

::: figure fig:cons-gray {fig=d11-cons-gray}
Primo riquadro: i codici $G_1$, $G_2$ e $G_3$. Ogni codice è quello precedente, seguito dalla sua immagine speculare con un 1 davanti; le linee tratteggiate indicano lo specchio. Secondo riquadro: il cubo $Q_3$ con una parola di 3 bit in ogni vertice. Il codice $G_3$ è un ciclo attraverso tutti e otto i vertici, disegnato con archi spessi.
:::

::: proposition prop:cons-gray (Il codice di Gray funziona)
Per ogni $d \ge 1$, l'elenco $G_d$ contiene ogni parola binaria di lunghezza $d$ esattamente una volta. Ogni parola di $G_d$ differisce dalla successiva in esattamente una posizione, e l'ultima parola differisce dalla prima in esattamente una posizione.
:::

::: proof
Usiamo l'[[proof-by-induction|induzione]] su $d$. Per $d = 1$ l'elenco è $0, 1$, e le affermazioni valgono. Supponi che valgano per $G_d$. La prima metà di $G_{d+1}$ contiene ogni parola che inizia con 0 una volta, e la seconda metà contiene ogni parola che inizia con 1 una volta. All'interno di ogni metà, due parole vicine hanno lo stesso primo bit, e tolto quello sono vicine in $G_d$, quindi differiscono in una posizione. Dove le metà si incontrano, le parole sono $0w$ e $1w$, dove $w$ è l'ultima parola di $G_d$. Differiscono solo nella prima posizione. L'ultima parola di $G_{d+1}$ è $1u$ e la prima è $0u$, dove $u$ è la prima parola di $G_d$, e anche qui differiscono solo nella prima posizione.
:::

::: lean prop:cons-gray
:::

Il programma in examples/D11/debruijn costruisce il codice memorizzando i bit come un intero. Il nuovo bit è il bit di valore $2^i$, e l'immagine speculare è l'elenco letto al contrario.

```go file=examples/D11/debruijn/debruijn.go region=reflect
code := []uint64{0}
for i := 0; i < d; i++ {
    top := uint64(1) << i
    for j := len(code) - 1; j >= 0; j-- {
        code = append(code, code[j]|top)
    }
}
```

Il codice ha una formula breve, che l'@exr:cons-gray-formula dimostra. Prendi la forma binaria di $t$ e la stessa forma spostata di una posizione, e combinale bit per bit: due bit uguali danno 0, e due bit diversi danno 1. Il risultato è la parola in posizione $t$ di $G_d$, contando da 0.

## Parole attorno a un cerchio

Un secondo elenco richiede di più. Scrivi $2^k$ bit attorno a un cerchio. Partendo da ciascuna delle $2^k$ posizioni e leggendo $k$ bit in senso orario si ottengono $2^k$ parole di lunghezza $k$. Possiamo scegliere i bit in modo che queste parole siano tutte diverse, e quindi ogni parola di lunghezza $k$ compaia esattamente una volta? Per $k = 2$ il cerchio $0011$ dà le parole $00, 01, 11, 10$. Per $k = 3$ il cerchio $00010111$ funziona, come mostra il secondo riquadro della @fig:cons-de-bruijn.

::: definition def:cons-de-bruijn (Successione di de Bruijn)
Sia $k \ge 1$. Una **successione di de Bruijn** di ordine $k$ è una successione $b_1, b_2, \dots, b_{2^k}$ di bit tale che le $2^k$ parole $b_i b_{i+1} \dots b_{i+k-1}$, per $i = 1, \dots, 2^k$, siano tutte diverse. Gli indici sono presi modulo $2^k$, quindi la successione si legge attorno a un cerchio.
:::

Provare i bit uno alla volta è lento, e una scelta fatta all'inizio può bloccare la fine. Un grafo risolve il problema: ha un arco per ogni parola di lunghezza $k$, e un circuito euleriano usa ogni arco una volta.

Abbiamo bisogno di grafi con archi orientati, cioè frecce. Un **multigrafo orientato** ha vertici e archi orientati. Ogni arco va da un vertice a un vertice, anche lo stesso, e più archi possono collegare la stessa coppia. Il **grado uscente** di un vertice è il numero di archi che ne partono, e il suo **grado entrante** è il numero di archi che vi arrivano. Un laccio aggiunge uno a entrambi. Un circuito euleriano è una passeggiata chiusa lungo gli archi, nella loro direzione, che usa ogni arco esattamente una volta. Diciamo che il multigrafo è connesso quando lo è senza tenere conto delle direzioni.

::: lemma lem:cons-directed-euler (Teorema di Eulero con archi orientati)
Prendi un multigrafo orientato connesso, con almeno un arco. Se ogni vertice ha grado entrante e grado uscente uguali, il multigrafo ha un circuito euleriano.
:::

::: proof
La dimostrazione del @thm:euler-trail funziona con una modifica. Usiamo l'induzione forte sul numero di archi. Parti da un vertice $v$ con un arco, e cammina lungo archi non usati, nella loro direzione, finché nessun arco non usato parte dal vertice corrente. Supponi che la passeggiata si fermi in un vertice $w \ne v$. Ogni visita precedente di $w$ ha usato un arco entrante in $w$ e un arco che ne esce, e l'ultimo arrivo ha usato un arco entrante in $w$ in più. Quindi la passeggiata ha usato un arco entrante in $w$ in più di quanti ne abbia usati uscenti. Poiché il grado entrante è uguale al grado uscente, un arco non usato parte da $w$. È una contraddizione, quindi la passeggiata si ferma in $v$ ed è una passeggiata chiusa $C$.

Togli gli archi di $C$. In ogni vertice, $C$ ha usato tanti archi entranti quanti uscenti, quindi il grado entrante è ancora uguale al grado uscente. Ogni componente con un arco ha un circuito euleriano per induzione, e condivide un vertice con $C$, come nella dimostrazione del @thm:euler-trail. Inserisci ciascuno di questi circuiti in $C$ in un vertice condiviso.
:::

Ora il grafo per le parole. Per $k \ge 2$ il **grafo di de Bruijn** $D_k$ ha le $2^{k-1}$ parole di lunghezza $k - 1$ come vertici. Ogni parola $x = x_1 x_2 \dots x_k$ di lunghezza $k$ è un arco da $x_1 \dots x_{k-1}$ a $x_2 \dots x_k$. Il primo riquadro della @fig:cons-de-bruijn mostra $D_3$.

::: figure fig:cons-de-bruijn {fig=d11-cons-de-bruijn}
Primo riquadro: il grafo di de Bruijn $D_3$. I suoi vertici sono le quattro parole di 2 bit, e ogni parola di 3 bit è un arco dai suoi primi due bit ai suoi ultimi due. Ogni vertice ha due archi uscenti e due archi entranti. Secondo riquadro: il cerchio $00010111$. Le parole di 3 bit che iniziano nelle otto posizioni, lette in senso orario, sono scritte all'esterno, e sono le otto parole di 3 bit.
:::

::: theorem thm:cons-de-bruijn (Le successioni di de Bruijn esistono)
Per ogni $k \ge 1$ esiste una successione di de Bruijn di ordine $k$.
:::

::: proof
Per $k = 1$ la successione $0, 1$ funziona. Sia $k \ge 2$. In $D_k$ gli archi uscenti da un vertice $w$ sono $w0$ e $w1$, e gli archi entranti in $w$ sono $0w$ e $1w$. Quindi ogni vertice ha grado uscente 2 e grado entrante 2. Il grafo è connesso: per andare da un vertice $u$ a un vertice $v$, aggiungi i $k - 1$ bit di $v$ uno alla volta, e dopo $k - 1$ archi la passeggiata è in $v$. Per il @lem:cons-directed-euler, $D_k$ ha un circuito euleriano $e_1, e_2, \dots, e_N$ con $N = 2^k$. Sia $b_i$ l'ultimo bit della parola $e_i$.

Affermiamo che la parola $e_i$ è $b_{i-k+1} \dots b_{i-1} b_i$, con indici modulo $N$. L'arco $e_{i+1}$ inizia dove $e_i$ finisce, cioè negli ultimi $k - 1$ bit di $e_i$. Quindi i primi $k - 1$ bit di $e_{i+1}$ sono gli ultimi $k - 1$ bit di $e_i$. In altre parole, il bit in posizione $j$ dalla fine di $e_{i+1}$ è il bit in posizione $j - 1$ dalla fine di $e_i$. Tornando indietro di $j$ passi, il bit in posizione $j$ dalla fine di $e_i$ è l'ultimo bit di $e_{i-j}$, che è $b_{i-j}$. Questo dimostra l'affermazione.

Ogni parola di lunghezza $k$ è esattamente un arco, e il circuito usa ogni arco una volta. Quindi le parole $b_{i-k+1} \dots b_i$ per $i = 1, \dots, N$ sono le $2^k$ parole di lunghezza $k$, ciascuna una volta, e $b_1, \dots, b_N$ è una successione di de Bruijn.
:::

La dimostrazione è un algoritmo. L'algoritmo di Hierholzer (@alg:hierholzer) trova il circuito euleriano con una pila, e gli ultimi bit degli archi danno la sequenza.

::: algorithm alg:cons-de-bruijn (Una successione di de Bruijn)
1. Se $k = 1$, restituisci $0, 1$
2. Costruisci $D_k$: i vertici sono le parole di lunghezza $k - 1$, e la parola $w$ ha gli archi $w0$ e $w1$
3. Trova un circuito euleriano $e_1, \dots, e_{2^k}$ di $D_k$ con l'@alg:hierholzer, seguendo gli archi nella loro direzione
4. Restituisci gli ultimi bit di $e_1, \dots, e_{2^k}$
:::

Nel programma un vertice è un intero minore di $2^{k-1}$, e il suo arco con il bit $b$ va al vertice $2w + b$ senza il bit più alto. La tabella `used` conta gli archi che la passeggiata ha già preso da ogni vertice, e l'arco con il bit 0 si prende per primo. Un vertice con entrambi gli archi usati esce dalla pila, e il bit dell'arco che vi ha portato va nel risultato.

```go file=examples/D11/debruijn/debruijn.go region=circuit
used := make([]int, mask+1) // used[v] is the number of arrows out of v already walked: 0, 1 or 2
type step struct {
    v   uint64
    bit byte
}
stack := []step{{0, 0}}
var out []byte
for len(stack) > 0 {
    top := stack[len(stack)-1]
    if b := used[top.v]; b < 2 {
        used[top.v]++
        w := (top.v<<1 | uint64(b)) & mask
        stack = append(stack, step{w, byte(b)})
    } else {
        stack = stack[:len(stack)-1]
        if len(stack) > 0 {
            out = append(out, top.bit)
        }
    }
}
```

Il risultato esce al contrario, come in D1, e il programma lo inverte. Per $k = 3$ restituisce $01011100$. Il cerchio nella @fig:cons-de-bruijn si legge $00010111$, che è lo stesso cerchio da un'altra posizione iniziale.

Il grafo $D_k$ ha molti circuiti euleriani, quindi ci sono molte successioni di de Bruijn. Per $k = 3$ ce ne sono due che iniziano con $000$: $00010111$ e $00011101$. N. G. de Bruijn le contò nel 1946 [@debruijn1946], e l'@exr:cons-de-bruijn-count chiede di ritrovare il suo conteggio.

::: check chk:cons-induction
1. Scrivi $G_4$, e verifica che la sua prima parola e la sua ultima parola differiscano in una posizione.
2. Trova la posizione della parola $110$ in $G_3$, contando da 0.
3. Disegna $D_2$. Quanti vertici e archi ha, e quali archi sono lacci?
4. Verifica che $0011$ è una successione di de Bruijn di ordine 2 e che $0101$ non lo è.
5. Nella dimostrazione del @lem:cons-directed-euler, perché la prima passeggiata non può fermarsi in un vertice $w \ne v$?
:::
