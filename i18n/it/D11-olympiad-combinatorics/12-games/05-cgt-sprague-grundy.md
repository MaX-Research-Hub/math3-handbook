---
title: Il teorema di Sprague-Grundy
source: content/D11-olympiad-combinatorics/12-games/05-cgt-sprague-grundy.md
source_hash: "f98c1f5b"
translator: agent
reviewed_by: ""
---

Il Nim con più mucchi è fatto di giochi con un solo mucchio, giocati fianco a fianco. Molti giochi si scompongono in questo modo. In Kayles, nella Sezione 6, una mossa può tagliare una fila di birilli in due file, e da quel momento le due file sono giochi separati. Per risolvere questi giochi dobbiamo sapere come si combinano le parti. Questa sezione mostra che ogni parte si comporta come un mucchio di Nim, e che le parti si combinano con la nim-somma.

## Somme di giochi

::: definition def:cgt-sum (Somma di giochi)
Siano $G$ e $H$ giochi imparziali. Una posizione della **somma di giochi** $G + H$ è una coppia $(x, y)$ formata da una posizione $x$ di $G$ e una posizione $y$ di $H$. Con una mossa si sceglie uno dei due giochi e si muove in quello. Le opzioni di $(x, y)$ sono quindi le coppie $(x', y)$ con $x'$ opzione di $x$, e le coppie $(x, y')$ con $y'$ opzione di $y$.
:::

Una posizione $(x, y)$ è terminale quando sia $x$ sia $y$ sono terminali. La somma di più giochi è definita nello stesso modo, e il Nim con $k$ mucchi è la somma di $k$ giochi con un mucchio. La somma è ancora finita, poiché ogni mossa accorcia la partita più lunga in una delle parti.

Gli esiti di $x$ e $y$ non determinano l'esito di $(x, y)$. Due mucchi di Nim con 1 e 2 sassi sono entrambi posizioni N. La loro somma è una posizione N, poiché la mossa da 2 a 1 lascia due mucchi uguali. Due mucchi con 2 e 2 sassi sono anch'essi posizioni N, ma la loro somma è una posizione P. Su ogni parte ci serve quindi un'informazione più fine della sola etichetta P o N.

## Il valore di Grundy

::: definition def:cgt-mex (Mex)
Il **mex** di un insieme finito $S$ di numeri naturali è il più piccolo numero naturale che non appartiene a $S$. Lo scriviamo $\operatorname{mex} S$.
:::

Il nome è l'abbreviazione di «minimum excluded» (minimo escluso). Per esempio, $\operatorname{mex} \{0, 1, 3\} = 2$, $\operatorname{mex} \{1, 2\} = 0$ e $\operatorname{mex} \emptyset = 0$. Il mex esiste per il [[well-ordering-principle|principio del buon ordinamento]], poiché i numeri naturali non in $S$ formano un insieme non vuoto.

::: definition def:cgt-grundy (Valore di Grundy)
Sia $x$ una posizione di un gioco imparziale finito. Il **valore di Grundy** di $x$ è
$$ \mathcal{G}(x) = \operatorname{mex} \{ \mathcal{G}(y) : y \text{ opzione di } x \} . $$ {#eq:cgt-grundy}
:::

La definizione è ricorsiva, ed è ben fondata per lo stesso motivo delle etichette del @thm:cgt-zermelo: ogni opzione $y$ di $x$ ha la partita più lunga più breve di quella di $x$, quindi il suo valore è definito prima. Una posizione terminale ha valore $\operatorname{mex} \emptyset = 0$. La @fig:cgt-mex mostra un gioco dato dal suo grafo, con il valore in ogni vertice.

::: figure fig:cgt-mex {fig=d11-cgt-mex}
Una pedina si trova su un vertice e una mossa la fa scivolare lungo una freccia. Il numero in ogni vertice è il suo valore di Grundy, il mex dei valori alla fine delle sue frecce. Il vertice in alto ha frecce verso i valori 3, 1 e 0, quindi il suo valore è 2. I vertici ombreggiati hanno valore 0 e sono le posizioni P.
:::

Un mucchio di $n$ sassi nel Nim ha opzioni $0, 1, \dots, n - 1$. Per induzione i loro valori sono $0, 1, \dots, n - 1$, quindi il mucchio ha valore $n$. Nel gioco di sottrazione con $S = \{1, 2\}$ i valori sono $0, 1, 2, 0, 1, 2, \dots$, il resto di $n$ nella divisione per 3.

Due fatti seguono subito dal mex. Sia $\mathcal{G}(x) = g$.

1. Per ogni $h < g$, qualche opzione di $x$ ha valore $h$.
2. Nessuna opzione di $x$ ha valore $g$.

Alcune opzioni possono avere valori maggiori di $g$. In questo senso una posizione di valore $g$ si comporta come un mucchio di $g$ sassi nel Nim, che può passare a ogni mucchio più piccolo, e le opzioni aggiuntive non cambiano niente. Il primo uso del valore è l'etichetta.

::: lemma lem:cgt-grundy-zero (Il valore 0 significa P)
Una posizione $x$ è una posizione P esattamente quando $\mathcal{G}(x) = 0$.
:::

::: proof
Sia $P$ l'insieme delle posizioni di valore 0. Se $\mathcal{G}(x) = 0$, allora per il fatto 2 nessuna opzione ha valore 0, quindi nessuna mossa porta da $P$ a $P$. Se $\mathcal{G}(x) > 0$, allora per il fatto 1 qualche opzione ha valore 0, e una mossa porta dentro $P$. Per il ragionamento della Sezione 1, $P$ è l'insieme delle posizioni P.
:::

::: lean lem:cgt-grundy-zero
:::

## Il teorema

::: theorem thm:cgt-sprague-grundy (Teorema di Sprague-Grundy)
Per posizioni $x$ di $G$ e $y$ di $H$,
$$ \mathcal{G}(x, y) = \mathcal{G}(x) \oplus \mathcal{G}(y) . $$ {#eq:cgt-sprague-grundy}
:::

::: proof
Usiamo l'induzione forte sulla somma delle lunghezze delle partite più lunghe da $x$ e da $y$. Ogni opzione di $(x, y)$ ha una somma minore, quindi la formula vale per essa. Siano $a = \mathcal{G}(x)$, $b = \mathcal{G}(y)$ e $s = a \oplus b$. Dimostriamo che nessuna opzione di $(x, y)$ ha valore $s$ e che ogni $t < s$ è il valore di qualche opzione. Allora il mex è $s$.

*Nessuna opzione ha valore $s$.* Prendi un'opzione $(x', y)$. Per induzione il suo valore è $\mathcal{G}(x') \oplus b$. Per il fatto 2, $\mathcal{G}(x') \ne a$, quindi $\mathcal{G}(x') \oplus b \ne a \oplus b$, poiché possiamo cancellare $b$. Le opzioni $(x, y')$ si trattano allo stesso modo con i ruoli dei giochi scambiati.

*Ogni $t < s$ è raggiungibile.* Sia $t < s$ e sia $u = t \oplus s$. Guarda la prima cifra (da sinistra) in cui $t$ e $s$ differiscono. Poiché $t < s$, in quella posizione $s$ ha cifra 1 e $t$ ha cifra 0, quindi quella è la posizione della cifra 1 più significativa di $u$. Poiché $s = a \oplus b$ ha cifra 1 in quella posizione, esattamente uno tra $a$ e $b$ ha lì la cifra 1; diciamo $a$. Allora $a \oplus u < a$, come nella dimostrazione del @thm:cgt-bouton. Per il fatto 1, $x$ ha un'opzione $x'$ con $\mathcal{G}(x') = a \oplus u$. Per induzione,
$$ \mathcal{G}(x', y) = a \oplus u \oplus b = s \oplus u = t . $$
Se fosse $b$ ad avere la cifra, lo stesso ragionamento dà un'opzione $(x, y')$ di valore $t$.
:::

R. P. Sprague dimostrò questo teorema nel 1935 [@sprague1935], e P. M. Grundy lo riscoprì nel 1939 [@grundy1939]. Con il @lem:cgt-grundy-zero risolve ogni somma: la somma di giochi con valori $g_1, \dots, g_k$ è una posizione P esattamente quando $g_1 \oplus \dots \oplus g_k = 0$. Il teorema di Bouton è il caso in cui ogni parte è un mucchio di Nim, con $\mathcal{G}(n) = n$.

Ecco la forma del teorema che lo ha reso famoso. Diciamo che due posizioni $x$ e $x'$, forse di giochi diversi, sono **equivalenti** se per ogni posizione $z$ di ogni gioco imparziale le somme $x + z$ e $x' + z$ hanno la stessa etichetta. Per il teorema e il @lem:cgt-grundy-zero, $x + z$ è una posizione P esattamente quando $\mathcal{G}(x) = \mathcal{G}(z)$. Quindi una posizione $x$ è equivalente a un mucchio di Nim con $\mathcal{G}(x)$ sassi. Ogni posizione di ogni gioco imparziale finito si comporta, in ogni somma, come un mucchio di Nim.

Il teorema dà anche la mossa vincente. In una somma con totale $s$ non nullo, scegli una parte il cui valore $g$ soddisfa $g \oplus s < g$, e muovi in quella parte verso un'opzione di valore $g \oplus s$. Un'opzione così esiste per il fatto 1.

::: example ex:cgt-sum (Una somma di due giochi di sottrazione)
Sia $G$ il gioco di sottrazione con $S = \{1, 2\}$, con valori $n \bmod 3$, e $H$ il gioco di sottrazione con $S = \{1, 2, 3\}$, con valori $n \bmod 4$. La posizione $(x, y)$ di $G + H$ ha valore $(x \bmod 3) \oplus (y \bmod 4)$. È una posizione P esattamente quando $x \bmod 3 = y \bmod 4$. Per esempio, $(5, 7)$ ha valore $2 \oplus 3 = 1$. La parte $H$ ha valore 3, e $3 \oplus 1 = 2 < 3$, quindi la mossa vincente è in $H$, da 7 a 6, di valore 2. La @fig:cgt-sum mostra i valori di tutte le posizioni con $x \le 5$ e $y \le 7$.
:::

::: figure fig:cgt-sum {fig=d11-cgt-sum}
Primo riquadro: i mucchi da 0 a 5 del gioco di sottrazione $G$, dove una mossa toglie 1 o 2 sassi. Sotto, i mucchi da 0 a 7 del gioco di sottrazione $H$, dove una mossa toglie 1, 2 o 3 sassi. Sotto ogni mucchio è indicato il suo valore di Grundy, e i mucchi di valore 0 sono ombreggiati. Secondo riquadro: le posizioni $(x, y)$ di $G + H$, con $x$ lungo le righe e $y$ lungo le colonne. Ogni casella contiene la nim-somma dei due valori. Le caselle con 0 sono ombreggiate; sono le posizioni P della somma.
:::

## Calcolo dei valori

Il programma examples/D11/grundy calcola i valori delle posizioni $0, 1, \dots, n - 1$ di un gioco in cui ogni opzione di $x$ è un numero minore. Una mossa può spezzare una posizione in una somma, come in Kayles, quindi ogni opzione è un elenco di posizioni, e il suo valore è la nim-somma dei loro valori per il @thm:cgt-sprague-grundy.

::: algorithm alg:cgt-grundy (Valori di Grundy in ordine)
1. Per $x = 0, 1, \dots, n - 1$:
2. $\quad$ per ogni opzione di $x$, un elenco di posizioni $y_1, \dots, y_j$, calcola $\mathcal{G}(y_1) \oplus \dots \oplus \mathcal{G}(y_j)$
3. $\quad$ sia $\mathcal{G}(x)$ il mex di questi numeri
:::

```go file=examples/D11/grundy/grundy.go region=grundy
g := make([]int, n)
for x := 0; x < n; x++ {
    var reach []int
    for _, parts := range options(x) {
        v := 0
        for _, y := range parts {
            v ^= g[y] // the value of a sum is the nim-sum
        }
        reach = append(reach, v)
    }
    g[x] = Mex(reach)
}
return g
```

I test verificano il teorema stesso su 200 giochi casuali. Per ogni coppia di posizioni risolvono la somma con una ricerca nel gioco, e confrontano l'etichetta con la nim-somma dei due valori.

::: check chk:cgt-sprague-grundy
1. Calcola $\operatorname{mex} \{0, 2, 3\}$, $\operatorname{mex} \{0, 1, 2\}$ e $\operatorname{mex} \{4\}$.
2. Calcola i valori di Grundy dei mucchi da 0 a 9 nel gioco di sottrazione con $S = \{1, 3, 4\}$ e confrontali con l'@ex:cgt-one-three-four.
3. Nella @fig:cgt-mex, quali mosse vincono dal vertice in alto?
4. Nell'@ex:cgt-sum, trova una mossa vincente da $(4, 6)$.
:::
