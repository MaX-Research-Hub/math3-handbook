---
title: Oggetti di Catalan
source: content/D11-olympiad-combinatorics/07-bijections/02-bij-catalan.md
source_hash: "4a08ce94"
translator: agent
reviewed_by: ""
---

Il Capitolo 7 di D1 ha definito il [[catalan-number|numero di Catalan]] $C_n$ come il numero di alberi binari con $n$ nodi (@def:catalan-number). Ha mostrato che $C_n$ conta anche i cammini di Dyck di lunghezza $2n$ (@prop:gf-dyck-count), i modi di mettere le parentesi in un prodotto di $n + 1$ fattori e le triangolazioni di un poligono convesso con $n + 2$ vertici (@prop:gf-triangulations). Ogni dimostrazione ha tagliato un oggetto in due oggetti più piccoli della stessa famiglia e ha trovato la ricorrenza @eq:gf-catalan-rule. La ricorrenza dimostra che i conteggi coincidono, ma non dice quale cammino appartiene a quale triangolazione. Questa sezione dà applicazioni dirette e poi conta i cammini di Dyck senza usare alcuna ricorrenza.

## Quattro famiglie, un oggetto

Prendi un poligono convesso con vertici $0, 1, \dots, n + 1$ in ordine lungo il bordo, e chiama base il lato da $0$ a $n + 1$. In una triangolazione la base appartiene a esattamente un triangolo. Sia $k$ il suo terzo vertice. Il triangolo stacca da una parte il poligono $0, 1, \dots, k$ e dall'altra il poligono $k, \dots, n + 1$, e gli altri triangoli triangolano questi due poligoni più piccoli. Un poligono con due vertici è un singolo lato, senza triangoli.

Manda il triangolo sulla base nella radice di un albero binario. Il suo sottoalbero sinistro è l'albero del poligono sinistro e quello destro è l'albero del poligono destro. Questo è l'albero duale della figura di apertura. Ogni triangolo dà un nodo, quindi una triangolazione di un poligono con $n + 2$ vertici dà un albero con $n$ nodi. L'applicazione inversa legge prima la radice. Se il sottoalbero sinistro ha $\ell$ nodi, il terzo vertice del triangolo sulla base è $k = \ell + 1$, e i due sottoalberi danno le triangolazioni dei poligoni $0, \dots, k$ e $k, \dots, n + 1$. Entrambe le applicazioni funzionano per induzione su $n$, e ciascuna annulla l'altra.

Le parentesi stanno nella stessa figura. Scrivi le lettere $a, b, c, \dots$ sui lati da $0$ a $1$, da $1$ a $2$, e così via, fino al lato da $n$ a $n + 1$. Poi scendi dai triangoli più esterni verso la base: quando un triangolo ha i prodotti $X$ e $Y$ sui suoi lati sinistro e destro, scrivi $(XY)$ sul suo terzo lato. Ogni diagonale riceve il prodotto delle lettere sui lati che stacca, e la base riceve l'intero prodotto con le sue parentesi. Questa è l'applicazione dagli alberi alle parentesi del Capitolo 7 di D1, con le foglie dell'albero sui lati del poligono. La @fig:bij-catalan-family mostra tutte e quattro le famiglie per $n = 3$, con le colonne che si corrispondono secondo le applicazioni.

::: figure fig:bij-catalan-family (Oggetti di Catalan) {fig=d11-bij-catalan-family}
I cinque oggetti di Catalan di ciascun tipo per $n = 3$. Ogni colonna contiene un cammino di Dyck di lunghezza 6, il suo albero binario, il suo modo di mettere le parentesi in $abcd$ e la sua triangolazione di un pentagono. I vertici di ogni pentagono sono $0, 1, 2, 3, 4$ a partire dal basso a sinistra, in senso orario, e la base è il lato inferiore.
:::

Una biiezione è anche un algoritmo, e un programma può verificarla su tutti i casi piccoli. Il programma `examples/D11/catalan` costruisce l'albero di una parola di Dyck, la triangolazione di un albero e l'albero di una triangolazione. Il suo passo centrale taglia una parola di Dyck al suo primo ritorno sull'asse, come nella dimostrazione della @prop:gf-dyck-count:

```go file=examples/D11/catalan/catalan.go region=parse
if w == "" {
    return nil
}
h := 0
for i, c := range w {
    if c == 'U' {
        h++
    } else {
        h--
    }
    if h == 0 { // the first return: w = U w[1:i] D w[i+1:]
        return &Tree{L: Parse(w[1:i]), R: Parse(w[i+1:])}
    }
}
```

I test esaminano tutte le 16 796 parole di Dyck di lunghezza 20. Per ogni parola verificano che l'albero restituisca la parola e che la triangolazione abbia $n$ triangoli con diagonali che non si intersecano. Verificano inoltre che nessuna triangolazione appaia due volte e che la triangolazione restituisca lo stesso albero.

## Il lemma del ciclo

Il Capitolo 5 ha dimostrato un lemma del ciclo per interi con somma 1 disposti lungo una circonferenza: esattamente un punto di partenza dà solo somme parziali positive (@lem:php-cycle). Quando tutti i numeri sono al più 1, lo stesso ragionamento conta i punti di partenza buoni per qualsiasi somma positiva.

Siano $x_0, x_1, \dots, x_{m-1}$ interi disposti lungo una circonferenza, con indici presi modulo $m$. Un punto di partenza $s$ è buono quando le $m$ somme parziali $x_s$, $x_s + x_{s+1}$, ..., $x_s + \dots + x_{s+m-1}$ sono tutte positive. Sia $P_0 = 0$ e $P_j = x_0 + \dots + x_{j-1}$, ed estendi questa definizione a tutti gli interi $j$ ponendo $P_{j+m} = P_j + k$, dove $k$ è la somma degli $x_i$. Come nel Capitolo 5, le somme parziali a partire da $s$ sono $P_{s+j} - P_s$ per $j = 1, \dots, m$. La @fig:bij-cycle-lemma disegna la passeggiata $P_0, P_1, P_2, \dots$ per una successione con $m = 7$ e $k = 3$.

::: figure fig:bij-cycle-lemma (Lemma del ciclo) {fig=d11-bij-cycle-lemma}
La passeggiata delle somme parziali di $1, -1, 1, 1, -1, 1, 1$, percorse per due giri della circonferenza. Dopo un giro la passeggiata è di 3 unità più in alto. I punti di partenza buoni sono $s = 2, 5, 6$, cioè i punti del primo giro in cui la passeggiata si trova al suo livello per l'ultima volta. Le linee tratteggiate mostrano che la passeggiata resta sopra ciascuno di essi.
:::

::: theorem thm:bij-cycle-lemma (Il lemma del ciclo)
Siano $x_0, \dots, x_{m-1}$ interi disposti lungo una circonferenza, ciascuno al più 1, con somma $k \ge 1$. Allora esattamente $k$ degli $m$ punti di partenza sono buoni [@dvoretzky1947].
:::

::: proof
Un punto di partenza $s$ è buono esattamente quando $P_t > P_s$ per ogni $t > s$. La condizione per $s < t \le s + m$ è la definizione. Per $t$ più grandi segue per induzione su $t$, poiché $P_t = P_{t-m} + k > P_{t-m}$ e $t - m > s$. Possiamo quindi trattare tutti gli interi $s$ come punti di partenza, e i punti di partenza $s$ e $s + m$ sono buoni insieme.

Poiché $P_{j+m} = P_j + k$ con $k \ge 1$, la passeggiata tende a $+\infty$ a destra e a $-\infty$ a sinistra. Quindi per ogni intero $v$ l'insieme degli indici $t$ con $P_t \le v$ non è vuoto e ha un elemento massimo. Chiamiamolo $t(v)$. Allora $P_{t(v)+1} > v$, e un passo sale di al più 1, quindi $P_{t(v)} \ge P_{t(v)+1} - 1 \ge v$. Quindi $P_{t(v)} = v$, e $P_t > v$ per ogni $t > t(v)$. Quindi $t(v)$ è un punto di partenza buono. Viceversa, se $s$ è un punto di partenza buono, allora $s$ è l'ultimo indice con $P_t \le P_s$, quindi $s = t(P_s)$.

Quindi i punti di partenza buoni sono gli indici $t(v)$, uno per ogni intero $v$. Livelli diversi danno punti di partenza diversi, e $t(v) < t(v + 1)$, poiché $P_t \le v$ implica $P_t \le v + 1$. Inoltre $t(v + k) = t(v) + m$, poiché la passeggiata dopo $m$ passi è la stessa passeggiata spostata in alto di $k$. Sia $t(v_0)$ il punto di partenza buono più piccolo con $t(v_0) \ge 0$. Allora $t(v_0 - 1) < 0$, quindi $t(v_0 + k - 1) = t(v_0 - 1) + m < m$, mentre $t(v_0 + k) = t(v_0) + m \ge m$. Quindi i punti di partenza buoni in $0, 1, \dots, m - 1$ sono esattamente $t(v_0), \dots, t(v_0 + k - 1)$, e ce ne sono $k$.
:::

La condizione che ogni $x_i$ sia al più 1 è stata usata una volta, per il passo da $P_{t(v)+1}$ verso il basso fino a $P_{t(v)}$. Non si può eliminare: la successione $3, -1$ ha somma 2, ma solo il punto di partenza 0 è buono. Per la somma $k = 1$ la condizione non è necessaria, e il teorema diventa il @lem:php-cycle.

## Contare le parole buone

Il lemma del ciclo conta i punti di partenza buoni su una circonferenza. Per contare le parole buone, contiamo coppie, come nel Capitolo 6.

::: proposition prop:bij-good-words (Parole con somme parziali positive)
Sia $a > b \ge 0$. Tra le $\binom{a+b}{a}$ parole con $a$ lettere $+1$ e $b$ lettere $-1$, esattamente
$$ \frac{a - b}{a + b} \binom{a + b}{a} $$
hanno tutte le somme parziali positive.
:::

::: proof
Sia $m = a + b$ e chiama una parola buona quando tutte le sue somme parziali sono positive, cioè quando il punto di partenza 0 è buono. Conta le coppie $(x, s)$, dove $x$ è una parola con $a$ lettere $+1$ e $b$ lettere $-1$, e $s$ è un punto di partenza buono di $x$ letta lungo la circonferenza. Ogni parola ha somma $a - b \ge 1$, quindi per il @thm:bij-cycle-lemma ci sono $(a - b) \binom{a+b}{a}$ coppie.

Manda la coppia $(x, s)$ nella parola $y = x_s x_{s+1} \cdots x_{s+m-1}$, la rotazione di $x$ che inizia in $s$. Allora $y$ è buona. Per una parola buona $y$ e ogni $s$ in $0, \dots, m - 1$ esiste esattamente una parola $x$ la cui rotazione da $s$ è $y$, e $s$ è un punto di partenza buono di quella $x$. Quindi l'applicazione è $m$ a 1 sulle parole buone, e il numero di parole buone è $(a - b) \binom{a+b}{a} / m$.
:::

La dimostrazione non chiede mai se le $m$ rotazioni di una parola siano diverse. La parola $+1, +1, -1, +1, +1, -1$ ha solo tre rotazioni distinte, eppure il conteggio delle coppie è comunque corretto, poiché le coppie registrano il punto di partenza $s$ e non solo la parola ruotata. La proposizione è il teorema del ballottaggio del Capitolo 3 di D1 (@thm:ballot): un conteggio dei voti in cui $A$ è sempre strettamente in testa è una parola buona, con $+1$ per un voto per $A$. D1 lo ha dimostrato con il principio di riflessione. Il lemma del ciclo dà una seconda dimostrazione, e si estende a passi di ampiezza diversa, dove la riflessione non funziona.

::: example ex:bij-catalan-rotation (I numeri di Catalan per rotazione)
Prendi $a = n + 1$ e $b = n$. Una parola buona inizia con $+1$, e il resto ha somme parziali almeno 0 e somma 0. Quindi il resto è un cammino di Dyck di lunghezza $2n$, con $+1$ per $U$ e $-1$ per $D$, e ogni cammino di Dyck compare una volta. Per la @prop:bij-good-words,
$$ C_n = \frac{1}{2n + 1} \binom{2n + 1}{n} = \frac{1}{2n + 1} \cdot \frac{(2n + 1)!}{n! \, (n + 1)!} = \frac{1}{n + 1} \binom{2n}{n} . $$
Questa è una terza dimostrazione della formula di Catalan (@thm:catalan-formula), dopo la funzione generatrice e la riflessione di D1. Per $n = 2$ le $\binom{5}{2} = 10$ parole si dividono in 2 classi di 5 rotazioni, e le parole buone sono $+1 +1 -1 +1 -1$ e $+1 +1 +1 -1 -1$, i cammini di Dyck $UDUD$ e $UUDD$ con $+1$ davanti.
:::

Lo stesso conteggio funziona per alberi in cui ogni nodo ha $r$ figli. Leggi l'albero in un ordine fisso e scrivi $1$ per ogni foglia e $1 - r$ per ogni nodo interno. La somma è 1, e un punto di partenza buono sceglie un albero da ciascuna classe di rotazioni. L'@exr:bij-ternary sviluppa il caso $r = 3$. G. N. Raney ha usato il lemma del ciclo in questo modo per trovare i coefficienti dell'inversa di una serie di potenze [@raney1960].

::: check chk:bij-catalan
1. Nella @fig:bij-catalan-family, trova la triangolazione del cammino $UUDDUD$ e verifica che il lato da 0 a 2 porta il prodotto $(ab)$.
2. Trova i punti di partenza buoni di $1, 1, -1, 1, -1, 1$ e verifica il @thm:bij-cycle-lemma.
3. Quante parole con quattro lettere $+1$ e due lettere $-1$ hanno tutte le somme parziali positive? Elencale.
:::
