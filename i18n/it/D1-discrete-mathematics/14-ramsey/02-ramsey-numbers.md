---
title: I numeri di Ramsey
source: content/D1-discrete-mathematics/14-ramsey/02-ramsey-numbers.md
source_hash: "d9a8d66b"
translator: agent
reviewed_by: ""
---

Il problema della festa chiede tre amici o tre sconosciuti. Ora chiedi $s$ persone tutte amiche fra loro, oppure $t$ persone tutte sconosciute fra loro. Esiste sempre un numero di invitati che obbliga a una delle due cose? La dimostrazione del @thm:r33 ha considerato i vicini di un vertice. La stessa idea, usata con l'induzione, risponde alla domanda.

## Esistenza

Diremo che $K_n$ ha la proprietà $(s, t)$ se ogni colorazione dei suoi archi in rosso e blu contiene un $K_s$ rosso o un $K_t$ blu. Se $K_n$ ha la proprietà $(s, t)$ e $m \ge n$, allora la ha anche $K_m$. Infatti una colorazione di $K_m$ colora gli archi tra $n$ qualsiasi dei suoi vertici, e questi $n$ vertici contengono il $K_s$ rosso o il $K_t$ blu.

::: lemma lem:ram-split (La partizione in un vertice)
Siano $s, t \ge 2$. Supponi che $K_a$ abbia la proprietà $(s - 1, t)$ e che $K_b$ abbia la proprietà $(s, t - 1)$. Allora $K_{a + b}$ ha la proprietà $(s, t)$.
:::

::: proof
Sia data una colorazione degli archi di $K_{a + b}$ e un vertice $v$. Sia $A$ l'insieme dei vertici uniti a $v$ da un arco rosso, e $B$ l'insieme dei vertici uniti a $v$ da un arco blu. Ognuno degli altri $a + b - 1$ vertici appartiene esattamente a uno tra $A$ e $B$, quindi $|A| + |B| = a + b - 1$. Allora $|A| \ge a$ oppure $|B| \ge b$, altrimenti $|A| + |B| \le a + b - 2$.

Supponi $|A| \ge a$. Gli archi interni ad $A$ contengono un $K_{s-1}$ rosso o un $K_t$ blu. Un $K_t$ blu è ciò che cerchiamo. Un $K_{s-1}$ rosso interno ad $A$, insieme a $v$, forma un $K_s$ rosso, poiché ogni arco da $v$ ad $A$ è rosso. Il caso $|B| \ge b$ è identico con i colori scambiati: un $K_{t-1}$ blu interno a $B$ e $v$ formano un $K_t$ blu.
:::

::: lean lem:ram-split
:::

La @fig:ramsey-recursion mostra la partizione. La dimostrazione del @thm:r33 è questo lemma con $s = t = 3$ e $a = b = 3$: $K_3$ ha la proprietà $(2, 3)$, poiché una colorazione di un triangolo contiene un arco rosso oppure è un triangolo blu.

::: figure fig:ramsey-recursion {fig=d1-ramsey-recursion width=0.85}
La partizione nella dimostrazione del @lem:ram-split. Gli archi rossi da $v$ conducono all'insieme $A$ e gli archi blu all'insieme $B$. Se $A$ contiene un $K_{s-1}$ rosso, allora $v$ lo completa in un $K_s$ rosso. Se $B$ contiene un $K_{t-1}$ blu, allora $v$ lo completa in un $K_t$ blu.
:::

::: theorem thm:ramsey-finite (Teorema di Ramsey per due colori)
Per tutti gli interi $s, t \ge 1$ esiste un $n$ tale che $K_n$ abbia la proprietà $(s, t)$.
:::

::: proof
Procediamo per induzione su $s + t$. Se $s = 1$, allora $n = 1$ funziona: un singolo vertice è un $K_1$ rosso. Se $t = 1$, allora $n = 1$ funziona nello stesso modo. Ora siano $s, t \ge 2$ e supponi che l'enunciato valga per tutte le coppie con somma minore. Allora qualche $K_a$ ha la proprietà $(s - 1, t)$ e qualche $K_b$ ha la proprietà $(s, t - 1)$. Per il @lem:ram-split, $K_{a + b}$ ha la proprietà $(s, t)$.
:::

::: lean thm:ramsey-finite
:::

## Il numero di Ramsey

::: definition def:ramsey-number (Numero di Ramsey)
Siano $s, t \ge 1$. Il **numero di Ramsey** $R(s, t)$ è il più piccolo $n$ tale che ogni colorazione degli archi di $K_n$ in rosso e blu contenga un $K_s$ rosso o un $K_t$ blu.
:::

::: lean def:ramsey-number
:::

Per il @thm:ramsey-finite un $n$ di questo tipo esiste, quindi esiste anche il più piccolo. Per dimostrare che $R(s, t) \le n$, si mostra che ogni colorazione di $K_n$ contiene un $K_s$ rosso o un $K_t$ blu. Per dimostrare che $R(s, t) > n$, si dà una colorazione di $K_n$ che non contiene nessuno dei due. Per il @thm:r33 e l'@ex:ram-k5, $R(3, 3) = 6$.

Nel linguaggio dei grafi, $R(s, t)$ è il più piccolo $n$ tale che ogni grafo su $n$ vertici contiene una clique di dimensione $s$ o un insieme indipendente di dimensione $t$.

::: proposition prop:ram-small (Primi valori)
Siano $s, t \ge 1$.

1. $R(s, t) = R(t, s)$.
2. $R(1, t) = 1$ e $R(2, t) = t$.
:::

::: proof
1. Si scambiano i due colori in ogni colorazione. Un $K_s$ rosso o un $K_t$ blu diventano un $K_s$ blu o un $K_t$ rosso.
2. Un singolo vertice è un $K_1$ rosso, quindi $R(1, t) = 1$. Per $R(2, t)$, si colorano gli archi di $K_t$. Se qualche arco è rosso, è un $K_2$ rosso. Se nessun arco è rosso, tutto $K_t$ è un $K_t$ blu. Quindi $R(2, t) \le t$. Per $t \ge 2$, la colorazione di $K_{t-1}$ con tutti gli archi blu non ha né un $K_2$ rosso né un $K_t$ blu, quindi $R(2, t) > t - 1$. Per $t = 1$, $R(2, 1) = 1$ per la parte 1.
:::

::: lean prop:ram-small
:::

## Una stima dall'alto

::: theorem thm:ramsey-upper-bound (Stime dall'alto per i numeri di Ramsey)
Siano $s, t \ge 2$. Allora
$$ R(s, t) \le R(s - 1, t) + R(s, t - 1) , $$ {#eq:ram-recursion}
e per ogni $s, t \ge 1$,
$$ R(s, t) \le \binom{s + t - 2}{s - 1} . $$ {#eq:ram-binomial}
:::

::: proof
Per l'@eq:ram-recursion, siano $a = R(s - 1, t)$ e $b = R(s, t - 1)$. Allora $K_a$ ha la proprietà $(s - 1, t)$ e $K_b$ ha la proprietà $(s, t - 1)$. Per il @lem:ram-split, $K_{a + b}$ ha la proprietà $(s, t)$, quindi $R(s, t) \le a + b$.

Per l'@eq:ram-binomial usiamo l'induzione su $s + t$. Se $s = 1$, il secondo membro è $\binom{t - 1}{0} = 1 = R(1, t)$. Se $t = 1$, è $\binom{s - 1}{s - 1} = 1 = R(s, 1)$. Per $s, t \ge 2$, l'@eq:ram-recursion, l'ipotesi induttiva e la regola di Tartaglia danno
$$ R(s, t) \le \binom{s + t - 3}{s - 2} + \binom{s + t - 3}{s - 1} = \binom{s + t - 2}{s - 1} . $$
:::

::: lean thm:ramsey-upper-bound
:::

La ricorrenza dà $R(3, 4) \le R(2, 4) + R(3, 3) = 4 + 6 = 10$ e $R(4, 4) \le 10 + 10 = 20$. I valori veri sono $R(3, 4) = 9$ e $R(4, 4) = 18$. Un ragionamento di parità migliora la stima di 1 quando entrambi i termini a secondo membro sono pari (@exr:ram-r34).

Per $s = t = k$, la stima dell'@eq:ram-binomial è il coefficiente binomiale centrale $\binom{2k - 2}{k - 1}$. È minore di $4^{k-1}$, poiché l'intera riga $2k - 2$ del triangolo di Tartaglia ha somma $2^{2k-2}$ (@cor:bin-row-sum). Quindi
$$ R(k, k) < 4^{k - 1} . $$ {#eq:ram-four-k}

## I valori noti

La @fig:ramsey-table raccoglie ciò che si sa per piccoli $s$ e $t$. Ogni valore esatto richiede due dimostrazioni: una colorazione per la stima dal basso, e un ragionamento che escluda tutte le colorazioni più grandi. Per $R(4, 5) = 25$, la seconda parte è stata una lunga ricerca al computer [@radziszowski2026].

::: figure fig:ramsey-table {fig=d1-ramsey-table width=0.9}
I numeri di Ramsey noti $R(s, t)$ per $3 \le s \le t$. Un singolo numero è il valore esatto, un intervallo dà le migliori stime note, e un punto interrogativo contrassegna un valore sconosciuto. I numeri grigi sono le stime binomiali dell'@eq:ram-binomial, che crescono molto più in fretta dei valori veri.
:::

Un calcolatore può trovare buone colorazioni con il backtracking. Colora gli archi uno alla volta, in un ordine fisso. Dopo ogni passo controlla se il nuovo arco completa un $K_s$ rosso o un $K_t$ blu, e in tal caso prova l'altro colore o torna indietro.

::: algorithm alg:ramsey-search (Ricerca con backtracking per una colorazione)
In ingresso: tre interi $n$, $s$ e $t$. In uscita: una colorazione degli archi di $K_n$ senza un $K_s$ rosso né un $K_t$ blu, oppure l'indicazione che non ne esiste nessuna.

1. Elenca gli archi $\{i, j\}$ con $i < j$ in ordine di $j$, e a parità di $j$ in ordine di $i$.
2. Scorri l'elenco. Da' all'arco corrente il colore rosso e controlla gli insiemi di vertici che contengono questo arco e hanno solo archi già colorati. Se uno di essi è un $K_s$ rosso, cambia il colore in blu e controlla se si forma un $K_t$ blu.
3. Se entrambi i colori non funzionano, torna all'arco precedente. Se è rosso, cambialo in blu e ricontrolla. Se è blu, torna indietro di un altro arco. Se torni indietro oltre il primo arco, comunica che non esiste alcuna colorazione.
4. Se tutti gli archi sono colorati, restituisci la colorazione.
:::

::: lean alg:ramsey-search
:::

La funzione Go `Search` in `examples/D1/ramsey` implementa l'@alg:ramsey-search. Quando colora l'arco $\{i, j\}$, gli archi colorati in $j$ sono quelli provenienti dai vertici $0, \dots, i - 1$. Quindi una nuova clique di colore $c$ passante per $\{i, j\}$ è composta da $i$, $j$ e una clique di colore $c$ tra i vicini comuni $w < i$ di $i$ e $j$ in quel colore:

```go file=examples/D1/ramsey/ramsey.go region=search
size := [2]int{s, t} // the forbidden clique size of each color
var place func(e int) bool
place = func(e int) bool {
    if e == len(edges) {
        return true // all edges are colored
    }
    i, j := edges[e][0], edges[e][1]
    for _, c := range []int{Red, Blue} {
        col[i][j], col[j][i] = c, c
        if !closes(col, i, j, c, size[c]) && place(e+1) {
            return true
        }
    }
    return false // both colors fail: go back
}
```

Su $K_5$ con $s = t = 3$, la ricerca trova una colorazione come quella dell'@ex:ram-k5, e su $K_6$ dimostra che non ne esiste nessuna. Su $K_8$ con $s = 3$ e $t = 4$ trova una colorazione in una frazione di secondo, il che mostra che $R(3, 4) > 8$. La stessa ricerca per $R(4, 4)$ su $K_{17}$ non si è conclusa in cinque minuti sul nostro server, e l'@exr:ram-search usa invece una costruzione.

::: check chk:ram-numbers
1. Usa l'@eq:ram-recursion e la @prop:ram-small per stimare dall'alto $R(3, 5)$ e $R(4, 5)$.
2. Calcola la stima dell'@eq:ram-binomial per $R(5, 5)$ e confrontala con la @fig:ramsey-table.
3. Spiega nel linguaggio dei grafi perché $R(s, t) = R(t, s)$.
:::
