---
title: Distribuzioni discrete
source: content/P1-probability/13-simulation/03-sim-discrete.md
source_hash: "80305d49"
translator: agent
reviewed_by: ""
---

Una distribuzione su un numero finito di valori $0, 1, \dots, n - 1$ è un elenco di probabilità $p(0), \dots, p(n - 1)$. Il metodo della tabella è la trasformazione inversa, e il suo costo cresce con $n$. Il metodo dell'alias di Alastair Walker richiede una tabella che costa un po' di lavoro da costruire, ma poi ogni campionamento ha un costo fisso, qualunque sia $n$.

## Il metodo della tabella

La funzione di ripartizione ha un salto di $p(i)$ in $i$. Sia $c(i) = p(0) + \dots + p(i)$ la somma cumulata, con $c(n - 1) = 1$. Per la regola di scambio, la funzione quantile in $u$ è il primo $i$ tale che $u \le c(i)$. Quindi la trasformazione inversa per una distribuzione discreta funziona così: estrai $U$ e restituisci il primo $i$ tale che $U < c(i)$. Il valore $i$ esce quando $c(i - 1) \le U < c(i)$, un intervallo di lunghezza $p(i)$.

Un programma può trovare $i$ in due modi. Una ricerca lineare scorre $i = 0, 1, 2, \dots$ finché $U < c(i)$. Richiede $i + 1$ confronti per il valore $i$, quindi il suo costo medio è $\mathbb{E}[X] + 1$ confronti. Una ricerca binaria nell'elenco ordinato $c(0) \le c(1) \le \dots$ richiede circa $\log_2 n$ confronti per ogni campionamento. Il tipo `Table` di `examples/P1/sampling` usa la ricerca binaria con la funzione `sort.Search` di Go.

## La tabella dell'alias

Il metodo dell'alias sostituisce la ricerca con una scelta uniforme tra $n$ colonne. Immagina la distribuzione come $n$ barre, dove la barra di $i$ ha altezza $n \, p(i)$. L'altezza media è 1. Alcune barre sono più alte di 1 e altre più basse. Taglia pezzi dalle barre alte e riempi le barre basse fino all'altezza 1, con questa regola: ogni colonna riceve un pezzo al massimo da un'altra barra. Allora ogni colonna contiene al massimo due valori, il proprio valore in basso e un alias in alto.

::: definition def:alias-table (Tabella dell'alias)
Una **tabella dell'alias** con $n$ colonne è una coppia di elenchi $\mathrm{Prob}(0), \dots, \mathrm{Prob}(n - 1)$ in $[0, 1]$ e $\mathrm{Alias}(0), \dots, \mathrm{Alias}(n - 1)$ in $\{0, \dots, n - 1\}$. Dà la distribuzione
$$ q(j) = \frac1n \Big( \mathrm{Prob}(j) + \sum_{i \,:\, \mathrm{Alias}(i) = j} \big( 1 - \mathrm{Prob}(i) \big) \Big) , \qquad j = 0, \dots, n - 1 . $$ {#eq:sim-alias-law}
La tabella è una tabella dell'alias per la distribuzione $p$ se $q = p$.
:::

::: lean def:alias-table
:::

Il campionatore estrae una colonna $I$ uniforme su $\{0, \dots, n - 1\}$ e un valore $V$ uniforme su $[0, 1)$, indipendenti. Restituisce $I$ se $V < \mathrm{Prob}(I)$ e $\mathrm{Alias}(I)$ altrimenti. Il valore $j$ esce in due modi. La colonna $j$ mantiene il proprio valore con probabilità $\frac1n \mathrm{Prob}(j)$. E ogni colonna $i$ con alias $j$ dà $j$ con probabilità $\frac1n (1 - \mathrm{Prob}(i))$. Il totale è $q(j)$ dell'@eq:sim-alias-law. Quindi il campionatore estrae da $q$, e da $p$ quando la tabella è una tabella dell'alias per $p$.

::: proposition prop:alias-correct (Ogni distribuzione ha una tabella dell'alias)
Sia $p$ una distribuzione su $\{0, \dots, n - 1\}$. Allora $p$ ha una tabella dell'alias, e il livellamento seguente ne costruisce una in $O(n)$ passi. Al massimo $n - 1$ colonne della tabella hanno $\mathrm{Prob}(i) < 1$.
:::

::: lean prop:alias-correct
:::

Lasciamo la dimostrazione all'@exr:sim-alias-split. Il suo piano è mostrare che le altezze delle colonne non ancora completate hanno sempre somma uguale al loro numero. L'algoritmo seguente è il livellamento nella forma di Michael Vose (1991), che mantiene i valori bassi e alti in due elenchi [@walker1977; @vose1991].

::: algorithm alg:alias-method (Il metodo dell'alias)
Input: una distribuzione $p$ su $\{0, \dots, n - 1\}$. Output: una tabella dell'alias, e un campione per ogni chiamata del campionatore.

1. Per ogni $i$ poni $h(i) = n \, p(i)$. Metti $i$ nell'elenco Small se $h(i) < 1$, e nell'elenco Large altrimenti.
2. Finché Small e Large non sono tutti e due vuoti:
3. | Prendi $s$ da Small e $l$ da Large. Poni $\mathrm{Prob}(s) = h(s)$ e $\mathrm{Alias}(s) = l$.
4. | Poni $h(l) = h(l) - (1 - h(s))$. Se $h(l) < 1$, sposta $l$ da Large a Small.
5. Per ogni $i$ rimasto in Small o Large, poni $\mathrm{Prob}(i) = 1$ e $\mathrm{Alias}(i) = i$.
6. Per campionare: estrai $I$ uniforme su $\{0, \dots, n - 1\}$ e $V$ uniforme su $[0, 1)$. Restituisci $I$ se $V < \mathrm{Prob}(I)$, altrimenti $\mathrm{Alias}(I)$.
:::

::: lean alg:alias-method
:::

Il campionatore usa una chiamata di `IntN` e una di `Float64`.

```go file=examples/P1/sampling/sampling.go region=alias-sample
i := rng.IntN(len(a.Prob))
if rng.Float64() < a.Prob[i] {
    return i
}
return a.Alias[i]
```

::: example ex:sim-alias-five (Una tabella dell'alias per cinque valori)
Sia $p = (0.30, 0.25, 0.20, 0.15, 0.10)$ su $\{0, 1, 2, 3, 4\}$. Le altezze $5 p(i)$ sono $1.5, 1.25, 1, 0.75, 0.5$. Quindi Small è $(3, 4)$ e Large è $(0, 1, 2)$, poiché un'altezza esattamente pari a 1 va in Large. Il codice Go prende l'ultimo elemento di ogni elenco.

1. $s = 4$, $l = 2$: $\mathrm{Prob}(4) = 0.5$, $\mathrm{Alias}(4) = 2$. Ora $h(2) = 1 - 0.5 = 0.5 < 1$, quindi 2 passa in Small.
2. $s = 2$, $l = 1$: $\mathrm{Prob}(2) = 0.5$, $\mathrm{Alias}(2) = 1$, e $h(1) = 1.25 - 0.5 = 0.75$ passa in Small.
3. $s = 1$, $l = 0$: $\mathrm{Prob}(1) = 0.75$, $\mathrm{Alias}(1) = 0$, e $h(0) = 1.5 - 0.25 = 1.25$.
4. $s = 3$, $l = 0$: $\mathrm{Prob}(3) = 0.75$, $\mathrm{Alias}(3) = 0$, e $h(0) = 1.25 - 0.25 = 1$.
5. Small è vuoto, e 0 resta in Large: $\mathrm{Prob}(0) = 1$, $\mathrm{Alias}(0) = 0$.

La tabella è $\mathrm{Prob} = (1, 0.75, 0.5, 0.75, 0.5)$ e $\mathrm{Alias} = (0, 0, 1, 0, 2)$, come mostra la @fig:alias-table. Verifica con l'@eq:sim-alias-law: il valore 0 ottiene $\frac15 (1 + 0.25 + 0.25) = 0.30$, il valore 1 ottiene $\frac15 (0.75 + 0.5) = 0.25$, il valore 2 ottiene $\frac15 (0.5 + 0.5) = 0.20$, e i valori 3 e 4 ottengono $\frac{0.75}{5} = 0.15$ e $\frac{0.5}{5} = 0.10$.
:::

::: figure fig:alias-table {fig=p1-alias-table width=1}
Il metodo dell'alias per $p = (0.30, 0.25, 0.20, 0.15, 0.10)$. (a) Le barre con altezze $5 \, p(i)$, con altezza media 1 (linea tratteggiata). (b) La tabella dell'alias dopo il livellamento dell'@ex:sim-alias-five. Ogni colonna ha altezza 1. La sua parte inferiore mantiene il valore $i$, e la sua parte superiore, contrassegnata con il valore corrispondente, dà $\mathrm{Alias}(i)$. L'area di ogni colore è $5 \, p(i)$, come in (a).
:::

## Quale metodo usare

| metodo | preparazione | un campione | memoria |
|---|---|---|---|
| ricerca lineare | $O(n)$ | $\mathbb{E}[X] + 1$ confronti | $n$ numeri |
| ricerca binaria | $O(n)$ | circa $\log_2 n$ confronti | $n$ numeri |
| tabella dell'alias | $O(n)$ | 2 numeri uniformi, 1 confronto | $2n$ numeri |

Per una distribuzione usata una sola volta, conta soprattutto la preparazione, e la ricerca lineare è la più semplice. Per molti campioni da una distribuzione con molti valori, come le parole di un modello linguistico, il metodo dell'alias è il più veloce. Quando la distribuzione cambia dopo ogni campionamento, come le righe di una catena di Markov quando ogni riga viene usata poche volte, il metodo della tabella è la scelta abituale.

::: pitfall pit:sim-modulo-bias (La distorsione del modulo)
Un programma ha bisogno di un valore uniforme in $\{0, \dots, 5\}$ e calcola $x \bmod 6$ da un intero casuale $x$ di 32 bit. I $2^{32}$ valori di $x$ non si dividono in sei classi di dimensione uguale, perché $2^{32} = 6 \cdot 715827882 + 4$. I valori da 0 a 3 hanno probabilità $715827883 / 2^{32}$ e i valori 4 e 5 hanno $715827882 / 2^{32}$. La distorsione è piccola qui, ma per un intervallo vicino a $2^{31}$ è quasi un fattore 2. Il metodo `IntN` di Go evita la distorsione per rifiuto, il metodo della @sec:sim-rejection.
:::

::: check chk:sim-discrete
1. Estrai la distribuzione $(0.1, 0.2, 0.7)$ su $\{0, 1, 2\}$ con il metodo della tabella e ricerca lineare, per $U = 0.05$, $0.25$ e $0.95$. Qual è il numero medio di confronti?
2. Una tabella dell'alias ha $\mathrm{Prob} = (1, 0.6, 0.3)$ e $\mathrm{Alias} = (0, 0, 1)$. Trova la distribuzione che dà.
3. Perché una colonna di una tabella dell'alias non ha mai bisogno di più di due valori?
:::
