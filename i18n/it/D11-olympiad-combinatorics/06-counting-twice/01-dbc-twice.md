---
title: Contare due volte
source: content/D11-olympiad-combinatorics/06-counting-twice/01-dbc-twice.md
source_hash: "24e97cbf"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 di D1 ha dimostrato il teorema del doppio conteggio (@thm:double-counting). Sia $R$ un insieme di coppie $(a, b)$ con $a$ in un insieme finito $A$ e $b$ in un insieme finito $B$. Conta le coppie di $R$ per primo elemento e per secondo elemento, e ottieni lo stesso numero:
$$ \sum_{a \in A} r(a) = \lvert R \rvert = \sum_{b \in B} c(b) . $$
Qui $r(a)$ è il numero di coppie che iniziano con $a$, e $c(b)$ è il numero di coppie che terminano con $b$. Il teorema sta in una riga, e tutto il lavoro di una dimostrazione consiste nella scelta di $R$. @pit:cnt-name-the-set lo dice in poche parole: dai un nome all'insieme.

## Punti e insiemi

La maggior parte dei problemi di questo capitolo ha la stessa forma. C'è un insieme finito di punti e un elenco di suoi sottoinsiemi. Un elenco di sottoinsiemi di un insieme finito è un sistema di insiemi, e i suoi sottoinsiemi si chiamano spesso blocchi. L'elenco può contenere un sottoinsieme due volte.

Scrivi il sistema di insiemi come una tabella. La tabella ha una riga per ogni insieme e una colonna per ogni punto, e il numero nella riga $S$ e colonna $p$ è 1 quando $p \in S$ e 0 altrimenti. Questa tabella è la matrice di incidenza del sistema di insiemi. Il secondo riquadro della @fig:dbc-opening è la matrice di incidenza del piano di Fano.

Gli 1 della matrice di incidenza sono le coppie $(S, p)$ con $p \in S$. Contali per righe e ottieni le dimensioni degli insiemi. Contali per colonne e ottieni, per ogni punto, il numero di insiemi che lo contengono. Quindi
$$ \sum_{S} \lvert S \rvert = \sum_{p} r(p) , $$ {#eq:dbc-rows-columns}
dove $r(p)$ è il numero di insiemi che contengono $p$. È il @thm:double-counting per la relazione «appartiene a». Il lemma delle strette di mano del Capitolo 9 di D1 (@thm:handshake) è il caso in cui gli insiemi sono gli archi di un grafo: ogni arco ha due punti, e $r(v)$ è il grado di $v$.

Una tabella può anche contare coppie di 1. Due 1 nella stessa riga, nelle colonne $p$ e $q$, dicono che l'insieme di quella riga contiene sia $p$ sia $q$. Una riga con $k$ volte 1 contiene $\binom{k}{2}$ coppie di questo tipo. Una coppia di colonne $p, q$ ne contiene tante quanti sono gli insiemi con entrambi i punti. Quindi
$$ \sum_{S} \binom{\lvert S \rvert}{2} = \sum_{\{p, q\}} \lambda(p, q) , $$ {#eq:dbc-pairs}
dove la somma a destra è estesa alle coppie di punti distinti, e $\lambda(p, q)$ è il numero di insiemi che contengono sia $p$ sia $q$. L'insieme che contiamo due volte è l'insieme delle terne $(S, p, q)$ con $p \ne q$ entrambi in $S$, dove l'ordine di $p$ e $q$ non conta.

## Sistemi di insiemi regolari

I conteggi diventano equazioni quando il sistema è regolare. Nel piano di Fano della @fig:dbc-opening ogni retta ha 3 punti, ogni punto appartiene a 3 rette, e ogni coppia di punti appartiene a 1 retta. Allora l'@eq:dbc-rows-columns dice $7 \cdot 3 = 7 \cdot 3$, e non è una novità, e l'@eq:dbc-pairs dice $7 \binom{3}{2} = \binom{7}{2}$, cioè $21 = 21$. I due conteggi coincidono, come devono. Più interessanti sono i sistemi in cui non coincidono, perché allora il sistema non può esistere.

::: proposition prop:dbc-design (I conteggi di un sistema regolare)
Siano dati $m$ insiemi di $k$ punti ciascuno, contenuti in un insieme di $n$ punti, con $k \ge 2$. Supponi che ogni punto appartenga esattamente a $r$ degli insiemi, e che ogni coppia di punti distinti appartenga esattamente a $\lambda$ di essi. Allora
$$ n r = m k , \qquad \lambda \binom{n}{2} = m \binom{k}{2} , \qquad \lambda (n - 1) = r (k - 1) . $$
:::

::: proof
La prima equazione è l'@eq:dbc-rows-columns: ciascuna delle $m$ righe ha $k$ volte 1, e ciascuna delle $n$ colonne ne ha $r$. La seconda è l'@eq:dbc-pairs: ogni riga dà $\binom{k}{2}$ coppie, e ciascuna delle $\binom{n}{2}$ coppie di punti appartiene a $\lambda$ insiemi. Per la terza, fissa un punto $p$, e conta le coppie $(q, S)$ con $q \ne p$ e sia $p$ sia $q$ in $S$. Ciascuno degli $n - 1$ punti $q$ dà $\lambda$ insiemi. Ciascuno degli $r$ insiemi $S$ che contengono $p$ dà $k - 1$ punti $q$.
:::

::: lean prop:dbc-design
:::

Quindi $r$ e $m$ sono determinati da $n$, $k$ e $\lambda$, ed entrambi devono essere numeri interi. Questo test esclude in un colpo solo molti sistemi.

::: example ex:dbc-committees (Comitati che non possono esistere)
Dieci persone vogliono formare comitati di quattro, in modo che due persone qualsiasi stiano insieme in esattamente un comitato. Per la @prop:dbc-design con $n = 10$, $k = 4$ e $\lambda = 1$, ogni persona sta in $r = 9/3 = 3$ comitati. Allora il numero di comitati è $m = nr/k = 30/4$, che non è un numero intero. Quindi non esistono comitati di questo tipo. La seconda equazione dice la stessa cosa: $m \binom{4}{2} = 6m$ dovrebbe essere uguale a $\binom{10}{2} = 45$.
:::

Il test è necessario, ma non è sufficiente. Prendi $n = 43$ punti, insiemi di $k = 7$ punti e $\lambda = 1$. I conteggi danno $r = 42/6 = 7$ e $m = 43 \cdot 7/7 = 43$, entrambi numeri interi. Eppure un sistema così non esiste: segue da un teorema di R. H. Bruck e H. J. Ryser del 1949, che richiede più di un semplice conteggio. I casi in cui i conteggi funzionano e un sistema esiste sono l'oggetto della teoria dei disegni a blocchi.

::: example ex:dbc-grid (La griglia modulo 3)
Prendi i nove punti $(x, y)$ con $x$ e $y$ in $\{0, 1, 2\}$. Una retta è l'insieme dei punti con $ax + by \equiv c \pmod 3$, per $(a, b) \ne (0, 0)$. Ci sono quattro direzioni: le tre righe, le tre colonne, e due famiglie di tre diagonali, quindi ci sono 12 rette di 3 punti. Due punti distinti appartengono a esattamente una retta, perché la differenza dei punti determina la direzione. I conteggi della @prop:dbc-design sono $9r = 12 \cdot 3$, quindi $r = 4$, e $\binom{9}{2} = 36 = 12 \binom{3}{2}$. Qui i conteggi funzionano, e il sistema esiste.
:::

## Il conteggio come programma

Il programma examples/D11/doublecount costruisce la matrice di incidenza di un sistema di insiemi e conta entrambi i membri dell'@eq:dbc-pairs. I punti sono $0, 1, \dots, n - 1$, e `m[r][p]` è il numero nella tabella. Il primo ciclo conta per insiemi, il secondo per coppie di punti. Il prodotto `m[r][p] * m[r][q]` è 1 esattamente quando l'insieme $r$ contiene entrambi i punti.

```go file=examples/D11/doublecount/doublecount.go region=pairs
for _, s := range sets {
    k := len(s)
    bySets += k * (k - 1) / 2
}
least, most = len(sets), 0
for p := 0; p < n; p++ {
    for q := p + 1; q < n; q++ {
        both := 0
        for r := range sets {
            both += m[r][p] * m[r][q]
        }
        byPairs += both
        least, most = min(least, both), max(most, both)
    }
}
```

Il programma conserva anche il valore minimo e il valore massimo di $\lambda(p, q)$. Per il piano di Fano i test trovano 21 e 21, con ogni $\lambda$ uguale a 1. Per le 12 rette dell'@ex:dbc-grid trovano 36 e 36, ancora con ogni $\lambda$ uguale a 1, e ogni punto su 4 rette. Su 500 sistemi di insiemi casuali i due conteggi coincidono sempre, come vuole l'@eq:dbc-pairs.

Il secondo ciclo richiede circa $n^2 m / 2$ passi, e il primo richiede $m$. Succede spesso. Un membro di un doppio conteggio è facile da calcolare e l'altro è facile da stimare, e una dimostrazione ha bisogno di entrambi.

::: check chk:dbc-twice
1. Ciascuno di 30 studenti appartiene esattamente a 4 club, e ogni club ha 8 membri. Quanti club ci sono? I club potrebbero avere invece 7 membri ciascuno?
2. Per $n = 7$, $k = 3$ e $\lambda = 1$, calcola $r$ e $m$ con la @prop:dbc-design, e confrontali con il piano di Fano.
3. Elenca le due rette dell'@ex:dbc-grid che passano per il punto $(0, 0)$ e non sono la riga né la colonna di quel punto. Quante rette passano in tutto per $(0, 0)$?
:::
