---
title: Dismutazioni
source: content/D1-discrete-mathematics/05-inclusion-exclusion/03-derangements.md
source_hash: "8f5ad0cc"
translator: agent
reviewed_by: ""
---

A una festa, $n$ ospiti lasciano i loro cappelli all'ingresso. Alla fine i cappelli vengono restituiti in ordine casuale. In quante delle $n!$ disposizioni nessuno riceve il proprio cappello? Questa domanda fu posta e risolta da P. R. de Montmort e N. Bernoulli all'inizio del XVIII secolo, e fu il primo grande successo del principio di inclusione-esclusione.

## Permutazioni senza punti fissi

Numeriamo gli ospiti e i loro cappelli $1, \dots, n$. Una restituzione dei cappelli è una permutazione $\sigma$ di $[n]$: l'ospite $i$ riceve il cappello $\sigma(i)$. L'ospite $i$ riceve il proprio cappello quando $\sigma(i) = i$.

::: definition def:derangement (Dismutazione)
Sia $\sigma$ una permutazione di un insieme finito $A$. Un **punto fisso** di $\sigma$ è un elemento $a \in A$ tale che $\sigma(a) = a$. Una **dismutazione** di $A$ è una permutazione di $A$ priva di punti fissi. Indichiamo con $D_n$ il numero delle dismutazioni di $[n]$.
:::

::: lean def:derangement
:::

La permutazione identità di $[n]$ non è una dismutazione quando $n \ge 1$, poiché ogni elemento è un punto fisso. La permutazione $\sigma$ di $[4]$ con $\sigma(1), \sigma(2), \sigma(3), \sigma(4) = 2, 1, 4, 3$, che scriviamo come parola 2143 come nel Capitolo 2, è una dismutazione. La parola 2134 non lo è, poiché $\sigma(3) = 3$. L'unica permutazione di $\varnothing$ è la funzione vuota, che non ha punti fissi, quindi $D_0 = 1$. Inoltre $D_1 = 0$, $D_2 = 1$ (la parola 21) e $D_3 = 2$ (le parole 231 e 312). La @fig:ie-hats elenca le dismutazioni di $[4]$.

::: figure fig:ie-hats {fig=d1-derangements-hats width=0.85}
Le nove dismutazioni di $[4]$. In ogni riquadro una linea unisce l'ospite $i$ (sopra) al cappello $\sigma(i)$ che l'ospite riceve (sotto), e nessuna linea scende dritta. Le parole sotto i riquadri sono in ordine lessicografico.
:::

## Il conteggio

::: theorem thm:derangement-count (Conteggio delle dismutazioni)
Per ogni $n \ge 0$,
$$ D_n = n! \sum_{k=0}^{n} \frac{(-1)^k}{k!} = n! \left( 1 - \frac{1}{1!} + \frac{1}{2!} - \frac{1}{3!} + \dots + \frac{(-1)^n}{n!} \right) . $$ {#eq:ie-derangements}
:::

::: proof
Sia $U$ l'insieme delle permutazioni di $[n]$ e per $i \in [n]$ sia $A_i$ l'insieme delle permutazioni con $\sigma(i) = i$. Le dismutazioni sono le permutazioni che non appartengono a nessun $A_i$. Per $J \subseteq [n]$, una permutazione appartiene ad $A_J$ quando fissa ogni elemento di $J$. Tale permutazione coincide con una permutazione degli altri $n - \lvert J \rvert$ elementi, poiché deve mandare $[n] \setminus J$ su se stesso. Quindi $\lvert A_J \rvert = (n - \lvert J \rvert)!$ per il @thm:count-permutations, e dipende solo da $\lvert J \rvert$. Per il @cor:ie-symmetric,
$$ D_n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)! = \sum_{k=0}^{n} (-1)^k \frac{n!}{k!} . $$
:::

::: lean thm:derangement-count
:::

Per $n = 4$ la formula dà $24 - 24 + 12 - 4 + 1 = 9$, in accordo con la @fig:ie-hats. I primi valori sono riportati di seguito.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $D_n$ | 1 | 0 | 1 | 2 | 9 | 44 | 265 | 1854 | 14833 |

La formula fornisce anche un modo rapido per passare da un valore al successivo.

::: proposition prop:ie-derangement-step (Una prima ricorrenza)
Per $n \ge 1$, $D_n = n D_{n-1} + (-1)^n$.
:::

::: proof
Per l'@eq:ie-derangements, $D_n$ è la somma di $(-1)^k n!/k!$ per $k = 0, \dots, n$. I termini con $k \le n - 1$ sono $n$ volte i termini di $D_{n-1}$, poiché $n!/k! = n \cdot (n-1)!/k!$. L'ultimo termine è $(-1)^n n!/n! = (-1)^n$.
:::

::: lean prop:ie-derangement-step
:::

Quindi $D_5 = 5 \cdot 9 - 1 = 44$ e $D_6 = 6 \cdot 44 + 1 = 265$. L'@exr:ie-derangement-recurrence dimostra una seconda ricorrenza con un ragionamento di conteggio, senza usare la formula, e il Capitolo 7 ritrova la formula con una funzione generatrice.

::: example ex:ie-fixed-points (Esattamente $k$ punti fissi)
Quante permutazioni di $[n]$ hanno esattamente $k$ punti fissi? Si sceglie l'insieme $K$ dei punti fissi in $\binom{n}{k}$ modi. La permutazione deve poi spostare ogni elemento di $[n] \setminus K$, e manda questo insieme in sé, quindi è una dismutazione di un insieme con $n - k$ elementi. Per la regola del prodotto le permutazioni di questo tipo sono $\binom{n}{k} D_{n-k}$. Per $n = 4$ i conteggi per $k = 0, 1, 2, 3, 4$ sono $9$, $4 \cdot 2 = 8$, $6 \cdot 1 = 6$, $4 \cdot 0 = 0$ e $1$. La loro somma è $24 = 4!$, come deve essere, e nessuna permutazione ha esattamente $n - 1$ punti fissi.
:::

I test in `examples/D1/sieve` calcolano $D_n$ con la @prop:ie-derangement-step e lo confrontano con un conteggio diretto di tutte le permutazioni per $n \le 9$. L'esempio nello stesso pacchetto stampa

```text
[0 1 2 9 44 265 1854 14833 133496 1334961]
```

per $D_1, \dots, D_{10}$.

::: check chk:ie-derangements
1. Elenca le dismutazioni di $[3]$ come parole.
2. Calcola $D_7$ dalla tabella e dalla @prop:ie-derangement-step.
3. Quante permutazioni di $[5]$ hanno esattamente due punti fissi?
:::

## La proporzione $1/e$ {#sec:ie-derangement-limit link=N1}

Questa parte utilizza il numero $e$ e la [[exponential-function|funzione esponenziale]] di N1, e nulla di quanto segue nel capitolo ne dipende. Dividi l'@eq:ie-derangements per $n!$:
$$ \frac{D_n}{n!} = \sum_{k=0}^{n} \frac{(-1)^k}{k!} . $$
Il secondo membro è una somma parziale della serie di $\exp(-1) = 1/e$ (N1, @prop:elem-exp-one e @thm:exp-add). Se i cappelli vengono restituiti in ordine casuale con tutte le disposizioni ugualmente probabili, $D_n / n!$ è la probabilità che nessuno riceva il proprio cappello, e tende a $1/e \approx 0.3679$.

::: proposition prop:ie-derangement-limit (Dismutazioni e $1/e$)
Per ogni $n \ge 1$,
$$ \left\lvert \frac{D_n}{n!} - \frac{1}{e} \right\rvert \le \frac{1}{(n+1)!} , $$
e $D_n$ è l'intero più vicino a $n!/e$.
:::

::: proof
La serie $\sum_k (-1)^k / k!$ è una [[alternating-series|serie alternata]] i cui termini $1/k!$ decrescono a 0. Per il criterio di Leibniz (N1, @thm:alternating-series-test) la distanza tra la sua somma $1/e$ e la somma parziale fino a $k = n$ è al più il termine successivo, $1/(n+1)!$. Moltiplica per $n!$: $\lvert D_n - n!/e \rvert \le 1/(n+1)$, che è minore di $1/2$ per $n \ge 2$. Per $n = 1$, $D_1 = 0$ e $1/e < 1/2$. Quindi nessun intero diverso da $D_n$ è così vicino a $n!/e$.
:::

::: lean prop:ie-derangement-limit
:::

La @fig:ie-ratio mostra quanto rapidamente la proporzione si stabilizza. Già con 6 ospiti la probabilità che nessuno riceva il proprio cappello è $265/720 = 0.3681$ e con cento ospiti coincide fino a più di cento cifre decimali. La risposta dipende ben poco dal numero degli ospiti, cosa che sorprende la maggior parte delle persone la prima volta che la incontra.

::: figure fig:ie-ratio {fig=d1-derangement-ratio width=0.8}
La proporzione $D_n / n!$ per $n = 1, \dots, 10$ e la linea tratteggiata a $1/e$. Le proporzioni stanno alternativamente sopra e sotto la linea, a distanza al più $1/(n+1)!$.
:::
