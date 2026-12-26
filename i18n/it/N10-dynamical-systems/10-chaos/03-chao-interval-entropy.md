---
title: Entropia delle applicazioni di un intervallo
source: content/N10-dynamical-systems/10-chaos/03-chao-interval-entropy.md
source_hash: "d0c93991"
translator: agent
reviewed_by: ""
---

Per un'applicazione di un intervallo l'entropia si può leggere dai grafici delle iterate. Sia $f$ continua su $[0, 1]$. È monotona a tratti se esistono punti $0 = c_0 < c_1 < \cdots < c_\ell = 1$ tali che $f$ è strettamente monotona su ogni $[c_{i-1}, c_i]$. Il più piccolo $\ell$ con questa proprietà è il **numero di tratti** $\ell(f)$, e gli intervalli sono i tratti di $f$. La @fig:chao-laps mostra le iterate dell'applicazione logistica con $\mu = 3.83$, i cui numeri di tratti sono $2, 4, 8, 14$.

::: figure fig:chao-laps {fig=n10-chao-laps panels=4 width=1.0}
I grafici di $f, f^2, f^3, f^4$ con $f(x) = 3.83\, x(1 - x)$ su $[0, 1]$, con la diagonale tratteggiata, e i loro numeri di tratti. Le gobbe di $f^4$ hanno altezze diverse. Alcuni tratti di $f^3$ hanno immagini che non contengono il punto di piega $\frac12$, quindi $f^4$ non li piega, e ha $14$ tratti anziché $16$.
:::

Un'applicazione unimodale come $f_\mu$ ha due tratti. Se $f^n$ manda un tratto $J$ su un intervallo $I$, allora $f^{n+1} = f \circ f^n$ è monotona su $J$ a meno che il punto di piega $c$ di $f$ non sia interno a $I$. In tal caso $J$ si spezza in due tratti di $f^{n+1}$. Quindi i numeri di tratti raddoppiano solo finché le immagini di tutti i tratti contengono $c$. Lo stesso ragionamento per $f \circ g$ dà
$$ \ell(f \circ g) \le \ell(f) \, \ell(g) , \qquad \ell(f^{m + n}) \le \ell(f^m) \, \ell(f^n) . $$ {#eq:chao-laps-sub}
Quindi $a_n = \log \ell(f^n)$ soddisfa $a_{m+n} \le a_m + a_n$, e $a_n / n$ tende a $\inf_n a_n/n$, per il lemma sulle successioni subadditive dell'@exr:chao-entropy-power.

::: theorem thm:chao-misiurewicz-szlenk (Misiurewicz e Szlenk)
Sia $f$ un'applicazione di $[0, 1]$ continua e monotona a tratti. Allora
$$ h(f) = \lim_{n \to \infty} \frac1n \log \ell(f^n) . $$ {#eq:chao-misiurewicz-szlenk}
:::

::: proof
Dimostriamo che $h(f)$ è al più il limite; la disuguaglianza opposta è in [@misiurewicz1980]. Sia $E$ un insieme $(n, \varepsilon)$-separato e sia $J$ un tratto di $f^n$. Ogni $f^i$ con $i \le n$ è monotona su $J$: se $f^i$ piegasse in un punto interno a $J$, allora $f^n = f^{n-i} \circ f^i$ avrebbe valori uguali dalle due parti di questo punto. Siano $x_1 < \cdots < x_m$ i punti di $E \cap J$. Per ogni $i < n$ gli intervalli $f^i([x_k, x_{k+1}])$ non si sovrappongono, quindi
$$ \sum_{k=1}^{m-1} \bigl| f^i(x_{k+1}) - f^i(x_k) \bigr| \le 1 . $$
La somma su $i < n$ è al più $n$. Per ogni $k$ qualche termine con $i < n$ è almeno $\varepsilon$, poiché $E$ è separato. Quindi $(m - 1) \varepsilon \le n$, e
$$ s(n, \varepsilon) \le \ell(f^n) \Bigl( \frac{n}{\varepsilon} + 1 \Bigr) . $$
Prendi i logaritmi, dividi per $n$ e fai tendere $n$ a $\infty$: il fattore $n/\varepsilon + 1$ non dà nessun contributo.
:::

L'applicazione a tenda ha $\ell(T^n) = 2^n$, quindi $h(T) = \log 2$, e così $h(L) = \log 2$ per il @thm:chao-entropy-conjugacy. Per la famiglia logistica i numeri di tratti si calcolano seguendo l'immagine di ogni tratto, come sopra. Le immagini sono intervalli i cui estremi stanno sull'orbita di $c$ e sulle orbite degli estremi di $[0, 1]$. Quindi compaiono pochi intervalli distinti, e basta conservare ognuno una sola volta, con il numero dei tratti che lo hanno per immagine.

::: algorithm alg:chao-laps (I numeri di tratti di un'applicazione unimodale)
1. In ingresso: un'applicazione unimodale $f$ di $[0, 1]$ con punto di piega $c$, e un numero $n$ di passi.
2. Poni $C \leftarrow \{ [0, 1] \mapsto 1 \}$, una tabella che a ogni intervallo associa un conteggio.
3. Per $k = 1, \ldots, n$: sia $C'$ una tabella vuota. Per ogni voce $[a, b] \mapsto m$ di $C$: se $a < c < b$, aggiungi $m$ alle voci di $f([a, c])$ e $f([c, b])$ in $C'$, altrimenti alla voce di $f([a, b])$. Sia $\ell_k$ la somma dei conteggi di $C'$, e poni $C \leftarrow C'$.
4. In uscita: $\ell_1, \ldots, \ell_n$.
:::

La funzione `Laps` del pacchetto Go `chaos` segue l'algoritmo, e `Entropy` restituisce la stima $\log(\ell_n/\ell_{n-1})$. I conteggi sono al più $2^n$, e `Laps` rifiuta $n > 62$, perché devono stare in $64$ bit.

```go file=examples/N10/chaos/chaos.go region=laps
type iv struct{ lo, hi float64 }
mk := func(a, b float64) iv { return iv{math.Min(a, b), math.Max(a, b)} }
count := map[iv]int64{{0, 1}: 1}
out := make([]int64, n)
for k := 0; k < n; k++ {
    next := map[iv]int64{}
    var total int64
    for j, m := range count {
        if j.lo < c && c < j.hi {
            next[mk(f(j.lo), f(c))] += m
            next[mk(f(j.hi), f(c))] += m
            total += 2 * m
        } else {
            next[mk(f(j.lo), f(j.hi))] += m
            total += m
        }
    }
    count, out[k] = next, total
}
return out, nil
```

Con $\mu = 3.83$ dà $2, 4, 8, 14, 24, 40, 66, 108$, e con $\mu = 3.9$ dà $2, 4, 8, 16, 30, 54, 96, 168$. I rapporti tendono a $1.618$ e $1.716$. Con $\mu = 3.2$, dove l'attrattore è un $2$-ciclo, dà $\ell(f^n) = 2n$, che cresce troppo lentamente per un'entropia positiva.

Un metodo più rapido per la famiglia logistica usa la successione di kneading della @def:logi-kneading. Sia $\theta_0 = 1$ e $\theta_i = \epsilon_1 \cdots \epsilon_i$, dove $\epsilon_i = 1$ se $f^i(c) < c$ e $\epsilon_i = -1$ se $f^i(c) > c$. Milnor e Thurston dimostrarono che $h(f) = -\log t_*$, dove $t_*$ è il più piccolo zero in $(0, 1)$ di $\sum_{i \ge 0} \theta_i t^i$, e $h(f) = 0$ se non ci sono zeri [@milnor1988]. La @fig:chao-entropy-logistic usa questo metodo.

::: figure fig:chao-entropy-logistic {fig=n10-chao-entropy-logistic panels=1 width=0.8}
L'entropia topologica $h(f_\mu)$ per $3.4 \le \mu \le 4$, da $400$ termini della serie di kneading per $301$ parametri. Vale $0$ fino a $\mu_\infty = 3.5699$, il limite della cascata, e poi cresce fino a $\log 2$ con $\mu = 4$. È costante, uguale a $\log \frac{1 + \sqrt5}{2}$, sulla finestra di periodo tre, che si apre in $1 + \sqrt8$. Con $\mu = 3.7, 3.83, 3.9$ e $4$ i numeri di tratti danno lo stesso valore a meno di $10^{-3}$.
:::

L'entropia non diminuisce mai quando $\mu$ cresce. La successione di kneading non diminuisce (@thm:logi-monotone-kneading), e l'entropia ne è una funzione monotona [@milnor1988]. Vale $0$ esattamente fino a $\mu_\infty$, dove i periodi sono potenze di $2$. Questo è un caso di un teorema generale, che qui non dimostriamo. Un'applicazione continua di un intervallo ha entropia positiva se e solo se ha un punto periodico il cui periodo minimo non è una potenza di $2$ [@demelo1993]. Per il @thm:logi-sharkovskii, un'applicazione di questo tipo ha punti di periodo $2^k \cdot 3$ per ogni $k$ abbastanza grande.

::: check chk:chao-interval-entropy
1. Trova $\ell(f^n)$ per $f(x) = x^2$ e per $f(x) = 1 - x$ su $[0, 1]$, e l'entropia di ciascuna.
2. Sia $f$ con $\ell(f) = 3$. Qual è la massima entropia possibile secondo l'@eq:chao-laps-sub?
3. Con $\mu = 3.83$ l'attrattore è un $3$-ciclo. Perché l'entropia è comunque positiva?
:::
