---
title: Stringhe incomprimibili
source: content/F5-computability/12-kolmogorov-complexity/02-kolm-incompressible.md
source_hash: "f1b77a01"
translator: agent
reviewed_by: ""
---

I programmi brevi sono rari. Ci sono $2^k$ programmi di lunghezza $k$, quindi i programmi più corti di $n$ sono
$$ 1 + 2 + 4 + \dots + 2^{n - 1} = 2^n - 1 , $$
cioè uno in meno delle stringhe di lunghezza $n$. Ogni programma stampa al massimo una stringa. Quindi qualche stringa di lunghezza $n$ non ha una descrizione più corta di sé stessa.

::: definition def:kolm-incompressible (Stringa incomprimibile)
Sia $c \ge 0$. Una stringa $x$ è *$c$-incomprimibile* se $C(x) \ge |x| - c$. È una **stringa incomprimibile** se $C(x) \ge |x|$.
:::

::: lean def:kolm-incompressible
:::

::: theorem thm:kolm-incompressible (Esistono stringhe incomprimibili) {lean="none: the proof is long and is left to a later pass"}
Sia $0 \le c \le n$. Almeno $2^n - 2^{n - c} + 1$ stringhe di lunghezza $n$ sono $c$-incomprimibili. In particolare, per ogni $n$ qualche stringa di lunghezza $n$ è incomprimibile.
:::

::: proof
Una stringa $x$ con $C(x) < n - c$ ha una $U$-descrizione di lunghezza inferiore a $n - c$. Ci sono $2^{n - c} - 1$ stringhe di lunghezza inferiore a $n - c$, e ciascuna è descrizione di al massimo una stringa. Quindi al massimo $2^{n - c} - 1$ stringhe di lunghezza $n$ non sono $c$-incomprimibili. Per $c = 0$ il limite è $2^n - 2^n + 1 = 1$.
:::

La dimostrazione non usa mai che cosa sia $U$: vale per ogni macchina. Quindi si può verificare su $D$, elencando ogni programma ed eseguendolo.

::: algorithm alg:kolm-count (Il conteggio, fatto per elencazione)
Ingressi: una lunghezza $n$ e un deficit $c$ con $0 \le c \le n$.

1. Per ogni stringa $p$ di lunghezza inferiore a $n - c$, in ordine: se $D(p)$ è definita e ha lunghezza $n$, aggiungi $D(p)$ a un insieme $S$.
2. Restituisci $|S|$, il numero di stringhe di lunghezza $n$ con $C_D(x) < n - c$, e il limite $2^{n - c} - 1$.
:::

```go file=examples/F5/kolm/count.go region=count
seen := map[string]bool{}
for _, p := range Programs(n - c) {
    if x, ok := RunD(p); ok && len(x) == n {
        seen[x] = true
    }
}
return CountRow{N: n, C: c, Short: len(seen), Bound: 1<<(n-c) - 1}
```

`Count` esegue l'algoritmo per ogni $n \le 16$ e $c \le n$, e il test confronta ogni conteggio con il limite e con `DescribeD`. Per $n = 16$ e $c = 0$ trova $256$ stringhe, le stringhe $uu$ con $|u| = 8$, contro il limite $65535$. Quindi $65280$ delle $65536$ stringhe di lunghezza $16$ hanno $C_D(x) \ge 16$. Per $c = 4$ trova $16$ stringhe, le stringhe $u^4$ con $|u| = 4$, contro il limite $4095$. La @fig:kolm-counting mostra entrambi i lati.

::: figure fig:kolm-counting {fig=f5-kolm-counting width=1.0}
A sinistra: le $7$ stringhe di lunghezza inferiore a $3$ e le $8$ stringhe di lunghezza $3$. Anche se ogni programma breve stampasse una stringa diversa di lunghezza $3$, la stringa $111$ rimarrebbe. A destra: per $n = 1, \dots, 16$, il limite $2^n - 1$ e il numero di stringhe di lunghezza $n$ con $C_D(x) < n$, da `Count`, dove non è zero, su una scala di potenze di $2$.
:::

Quindi una stringa ottenuta con $n$ lanci di una moneta equa è $c$-incomprimibile con probabilità superiore a $1 - 2^{-c}$. Kolmogorov propose di chiamare casuali le stringhe incomprimibili [@kolmogorov1965]. Uno schema che un programma può trovare, come molti più $0$ che $1$, dà una descrizione breve.

Quindi «questa stringa è casuale?» ha una risposta, ma la @sec:kolm-uncomputable mostra che nessun programma la trova. Per le sequenze infinite Martin-Löf diede una definizione mediante test effettivi [@martinlof1966], e la @sec:kolm-prefix espone il legame con la complessità.

::: check chk:kolm-incompressible
1. Quante stringhe di lunghezza $20$ hanno $C(x) < 15$, al massimo?
2. Dimostra che $C$ non è limitata, usando il @thm:kolm-incompressible.
3. Perché il conteggio non dà nessuna stringa di lunghezza $n$ con $C_D(x) < n$ per $n \le 9$?
:::
