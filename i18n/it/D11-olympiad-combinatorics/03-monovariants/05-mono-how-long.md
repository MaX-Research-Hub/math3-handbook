---
title: Quanto tempo ci vuole
source: content/D11-olympiad-combinatorics/03-monovariants/05-mono-how-long.md
source_hash: "a078c4a2"
translator: agent
reviewed_by: ""
---

Un monovariante che dimostra che un processo si ferma spesso ci dice di più: quanti passi può richiedere. Se $f$ assume valori interi, resta compreso tra $m$ e $M$ e diminuisce di almeno 1 a ogni passo, allora nessuna esecuzione ha più di $M - m$ passi. Il pentagono si ferma entro $f/(2S)$ passi (@prop:mono-pentagon) e il processo dei segni entro $(A - T_0)/2$ mosse (@prop:mono-signs). Queste stime sono spesso lontane dalla verità, ma alcuni monovarianti contano esattamente i passi.

## Ordinamento per scambi

Disponi i numeri $1, \dots, n$ in fila secondo un ordine $p$ qualsiasi. Una mossa sceglie due vicini in ordine sbagliato, il più grande a sinistra, e li scambia. Il processo si ferma quando la fila è ordinata.

Ricorda dal Capitolo 2 le inversioni di $p$: le coppie di posizioni $i < j$ con $p_i > p_j$, contate da $\operatorname{inv}(p)$. Uno scambio di due vicini in ordine sbagliato elimina l'inversione che questi due formano e non cambia l'ordine di nessuna altra coppia. Quindi ogni mossa abbassa $\operatorname{inv}$ di esattamente 1. La fila è ordinata quando $\operatorname{inv} = 0$, quindi ogni esecuzione richiede esattamente $\operatorname{inv}(p)$ mosse, qualunque sia la scelta delle mosse. Il massimo è $\binom{n}{2}$, per la fila $n, n - 1, \dots, 1$, dove ogni coppia è un'inversione.

Qui il monovariante scende di esattamente 1 e il processo si ferma esattamente a 0, quindi il monovariante è il numero di passi. In generale non si ha questa fortuna, e il numero di passi richiede una dimostrazione a parte.

## Le monete dell'IMO 2019

::: example ex:mono-bath (IMO 2019, Problema 5)
Harry ha $n$ monete in fila da sinistra a destra, ognuna con testa (H) o croce (T) in vista. Se esattamente $k > 0$ monete mostrano H, gira la $k$-esima moneta da sinistra. Se tutte le monete mostrano T, si ferma. Per esempio, con $n = 3$ la configurazione iniziale THT dà THT, HHT, HTT, TTT, che sono tre passi. Sia $L(C)$ il numero di passi dalla configurazione iniziale $C$. Dimostra che $L(C)$ è finito per ogni $C$ e trova la media di $L(C)$ su tutte le $2^n$ configurazioni iniziali.
:::

È il Problema 5 delle Olimpiadi tenutesi a Bath [@imo2019], dove si parlava della Banca di Bath. Il numero di H non è un monovariante: un passo gira una moneta e il numero di H aumenta o diminuisce di 1. La @fig:mono-bath-graph mostra tutte le otto configurazioni iniziali per $n = 3$. L'esecuzione più lunga, da THH, richiede 6 passi.

::: figure fig:mono-bath-graph {fig=d11-mono-bath-graph}
Il grafo degli stati delle monete per $n = 3$. Ogni configurazione ha una freccia verso la successiva e le frecce convergono tutte su TTT. Le configurazioni sono disposte in colonne secondo il loro numero di passi $L$, da 0 a 6.
:::

Il grafo degli stati è un albero con tutte le frecce rivolte verso TTT. Questo dimostra che il processo si ferma per $n = 3$. Per $n$ generale si guarda l'ultima moneta.

## L'ultima moneta

Scrivi una configurazione iniziale di $n$ monete come $C'X$, dove $C'$ sono le prime $n - 1$ monete e $X$ è l'ultima moneta. Per una fila $C'$, sia $\overline{C'}$ la fila letta da destra a sinistra con ogni moneta girata. Per esempio, se $C' = \mathrm{HHT}$, allora $\overline{C'} = \mathrm{HTT}$.

::: proposition prop:mono-bath (Le monete della Banca di Bath)
Per ogni fila $C'$ di $n - 1$ monete,
$$ L(C'\mathrm{T}) = L(C') , \qquad L(C'\mathrm{H}) = L(\overline{C'}) + n , $$
dove $L(C')$ e $L(\overline{C'})$ sono i numeri di passi per file di $n - 1$ monete. Quindi $L(C)$ è finito per ogni configurazione iniziale $C$, e la media di $L(C)$ sulle $2^n$ configurazioni iniziali è $n(n + 1)/4$.
:::

::: proof
Supponi prima che l'ultima moneta mostri T. Finché lo fa, al massimo $n - 1$ monete mostrano H, quindi Harry non gira mai la $n$-esima moneta. Le prime $n - 1$ monete seguono allora il processo per $n - 1$ monete e l'ultima moneta resta T. Quindi $L(C'\mathrm{T}) = L(C')$.

Ora supponi che l'ultima moneta mostri H e sia $h$ il numero di H in $C'$. Harry gira la moneta $h + 1$, contata da sinistra. In $\overline{C'}$ ci sono $(n - 1) - h$ lettere H, quindi il suo processo gira la moneta numero $(n - 1) - h$ da sinistra. Leggendo al contrario, questa è la moneta numero $h + 1$ di $C'$. Quindi il passo su $C'\mathrm{H}$ e il passo su $\overline{C'}$ girano la stessa moneta, letta nelle due direzioni. Dopo il passo, l'ultima moneta mostra ancora H e le prime $n - 1$ monete sono di nuovo la fila $\overline{D}$, dove $D$ è la fila che il processo ottiene da $\overline{C'}$ in un passo. Questo continua passo dopo passo finché $h + 1 \le n - 1$, cioè finché $C'$ non è tutta H, oppure $\overline{C'}$ non è tutta T.

Quindi dopo $L(\overline{C'})$ passi, $\overline{C'}$ è tutta T e Harry ha la fila $\mathrm{H}^n$ di $n$ lettere H. Il passo successivo gira la moneta $n$ e dà $\mathrm{H}^{n-1}\mathrm{T}$. Per la prima parte, questa fila si comporta come $\mathrm{H}^{n-1}$, e da $\mathrm{H}^m$ il processo gira nell'ordine le monete $m, m - 1, \dots, 1$ e richiede $m$ passi. In tutto, $L(C'\mathrm{H}) = L(\overline{C'}) + 1 + (n - 1)$.

La finitezza segue per [[proof-by-induction|induzione]] su $n$: per $n = 1$, $L(\mathrm{T}) = 0$ e $L(\mathrm{H}) = 1$, e le due formule danno $L$ per $n$ monete a partire da $L$ per $n - 1$ monete.

Per la media, sia $E_n$ la media di $L$ sulle $2^n$ file di $n$ monete. Metà delle file finisce per T e metà per H. Quando $C'$ percorre tutte le file di $n - 1$ monete, lo fa anche $\overline{C'}$, poiché rovesciare la fila e girare le monete due volte non cambia niente. Quindi le file che finiscono per T hanno media $E_{n-1}$ e quelle che finiscono per H hanno media $E_{n-1} + n$. Allora
$$ E_n = \tfrac12 E_{n-1} + \tfrac12 (E_{n-1} + n) = E_{n-1} + \frac{n}{2} . $$
Con $E_0 = 0$, questo dà $E_n = \frac12 (1 + 2 + \dots + n) = n(n + 1)/4$.
:::

Per $n = 3$ la media è 3 e i valori nella @fig:mono-bath-graph, $0, 1, 2, 3, 3, 4, 5, 6$, hanno somma 24. Per $n = 4$ la media è 5 e la @fig:mono-bath-steps mostra tutti e sedici i valori. Le file che finiscono per H hanno i valori delle file di tre monete, più 4.

::: figure fig:mono-bath-steps {fig=d11-mono-bath-steps}
Il numero di passi $L(C)$ per ciascuna delle 16 configurazioni iniziali con $n = 4$ monete, con le lettere di ogni configurazione scritte sotto la barra. Le barre più scure appartengono alle configurazioni che finiscono per H. La somma dei valori è 80 e la linea tratteggiata indica la media 5. L'esecuzione più lunga inizia con TTHH e richiede 10 passi.
:::

Dov'è il monovariante? Sia $r$ il numero di monete che mostrano T all'estremità destra della fila, dopo l'ultima H. Finché queste $r$ monete mostrano T, al massimo $n - r$ monete mostrano H, quindi Harry non le gira mai. Quindi $r$ non diminuisce mai, ed è un monovariante. Non aumenta a ogni passo, e la dimostrazione sopra è ciò che limita il tempo tra due aumenti: l'induzione è un ragionamento con un monovariante, in cui a ogni livello si misura l'attesa.

Il programma examples/D11/process verifica la media per ogni $n$ fino a 12. Tiene traccia del numero $k$ di H durante l'esecuzione, quindi ogni passo costa solo girare una moneta.

```go file=examples/D11/process/process.go region=coins
c = append([]bool(nil), c...)
k := 0 // the number of heads
for _, h := range c {
    if h {
        k++
    }
}
steps := 0
for k > 0 {
    c[k-1] = !c[k-1] // turn over the k-th coin
    if c[k-1] {
        k++
    } else {
        k--
    }
    steps++
}
return steps
```

La stessa ricorsione dà l'esecuzione più lunga. Il valore massimo di $L$ per $n$ monete è $n(n + 1)/2$, e una configurazione iniziale lo raggiunge, come l'@exr:mono-bath-max ti chiede di dimostrare. Per $n = 4$ è TTHH, con 10 passi.

::: check chk:mono-how-long
1. Esegui il processo delle monete da THH e da HTHT e conta i passi. Verifica il primo risultato con la formula $L(C'\mathrm{H}) = L(\overline{C'}) + n$.
2. Dimostra che ogni fila del processo di ordinamento con $n = 4$ e $\operatorname{inv}(p) = 6$ è la fila $4, 3, 2, 1$.
3. Usa le formule della @prop:mono-bath per trovare la media di $L$ per $n = 2$ e verificala con le quattro configurazioni iniziali.
:::
