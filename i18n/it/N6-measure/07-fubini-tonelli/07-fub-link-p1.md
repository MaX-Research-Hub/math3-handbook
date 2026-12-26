---
title: "Collegamento: indipendenza e prodotti infiniti"
source: content/N6-measure/07-fubini-tonelli/07-fub-link-p1.md
source_hash: "50f89c60"
translator: agent
reviewed_by: ""
---

P1 ha usato successioni di variabili casuali indipendenti a partire dal suo secondo capitolo, e ha promesso che esistono. Questa sezione le costruisce su $[0, 1)$ con la misura di Lebesgue, a partire dalle cifre binarie di un numero. I capitoli successivi non dipendono da essa.

## L'indipendenza come prodotto {#sec:fub-probability link=P1}

### La legge congiunta di variabili indipendenti

Siano $X_1, \dots, X_n$ variabili casuali con leggi $\mu_1, \dots, \mu_n$ (@def:distribution). La legge del vettore casuale $(X_1, \dots, X_n)$ (@def:random-vector) è la misura $B \mapsto \mathbb{P}((X_1, \dots, X_n) \in B)$ su $\mathcal{B}(\mathbb{R}^n)$. Per la @def:independent-random-variables, le variabili sono indipendenti esattamente quando questa legge assegna a ogni scatola $B_1 \times \cdots \times B_n$ di insiemi di Borel il valore $\mu_1(B_1) \cdots \mu_n(B_n)$. La misura prodotto $\mu_1 \otimes \cdots \otimes \mu_n$, costruita un fattore alla volta, fa lo stesso. Queste scatole formano un π-sistema che genera $\mathcal{B}(\mathbb{R}^n)$ (@prop:fub-borel-plane). Quindi per il @thm:salg-uniqueness, $X_1, \dots, X_n$ sono indipendenti esattamente quando la loro legge congiunta è $\mu_1 \otimes \cdots \otimes \mu_n$.

I teoremi di Tonelli e di Fubini calcolano poi i valori attesi. Per $X$ e $Y$ indipendenti e funzioni di Borel $g, h \ge 0$, il cambio di variabile della @prop:lint-translation e il teorema di Tonelli danno
$$ \mathbb{E}[g(X) h(Y)] = \int\!\!\int g(x) h(y) \, d\mu_X(x) \, d\mu_Y(y) = \mathbb{E}[g(X)] \, \mathbb{E}[h(Y)] . $$
Questo è di nuovo il @thm:expectation-product-independent, con una dimostrazione che non richiede le funzioni di arrotondamento usate in P1.

### Le cifre binarie sono indipendenti

Per $x \in [0, 1)$, sia $d_k(x) = \lfloor 2^k x \rfloor - 2 \lfloor 2^{k-1} x \rfloor$ la sua $k$-esima cifra binaria, così che $x = \sum_k d_k(x) 2^{-k}$. È lo sviluppo che non termina con $1, 1, 1, \dots$. La @fig:fub-binary-digits disegna le prime tre cifre.

::: figure fig:fub-binary-digits {fig=n6-fub-binary-digits width=0.95}
Le cifre $d_1$, $d_2$ e $d_3$ come funzioni su $[0, 1)$. La cifra $d_k$ vale alternativamente $0$ e $1$ sugli intervalli di lunghezza $2^{-k}$. L'insieme dove $d_1 = a_1$, $d_2 = a_2$ e $d_3 = a_3$ è un singolo intervallo di lunghezza $\frac18$, per ogni scelta delle tre cifre.
:::

::: theorem thm:fub-binary-digits (Le cifre sono monete equilibrate)
Rispetto alla misura di Lebesgue $m$ su $[0, 1)$, le cifre $d_1, d_2, \dots$ sono variabili casuali indipendenti, e $m\{d_k = 1\} = \frac12$ per ogni $k$.
:::

::: proof
Per cifre $a_1, \dots, a_n \in \{0, 1\}$, l'insieme $\{d_1 = a_1, \dots, d_n = a_n\}$ è l'intervallo $[s, s + 2^{-n})$ con $s = \sum_{k \le n} a_k 2^{-k}$. Quindi la sua misura è $2^{-n}$. Sommando sulle cifre $a_k$ che non fissiamo, si ottiene $m\{d_k = a\} = \frac12$, e per ogni $k_1 < \dots < k_j \le n$
$$ m\{d_{k_1} = a_{k_1}, \dots, d_{k_j} = a_{k_j}\} = 2^{n - j} \cdot 2^{-n} = 2^{-j} = \prod_{i \le j} m\{d_{k_i} = a_{k_i}\} . $$
Per variabili a valori in $\{0, 1\}$ questa è l'indipendenza.
:::

Quindi la misura di Lebesgue su $[0, 1)$ è un modello di infiniti lanci di una moneta equilibrata. L'applicazione $x \mapsto (d_1(x), d_2(x), \dots)$ trasporta $m$ nella probabilità del @thm:cp-coin-tossing per $p = \frac12$.

### Infinite variabili indipendenti

Per ottenere molti numeri uniformi da uno solo, distribuisci le sue cifre. Ogni $r \ge 1$ si scrive come $r = 2^i (2j + 1)$ per una sola coppia $i, j \ge 0$. Assegna la cifra $d_r$ al numero $U_i$, come sua cifra numero $j + 1$:
$$ U_i = \sum_{j \ge 0} d_{2^i (2j + 1)} \, 2^{-(j + 1)}, \qquad i = 0, 1, 2, \dots $$
Quindi $U_0$ prende le cifre $d_1, d_3, d_5, \dots$, $U_1$ prende $d_2, d_6, d_{10}, \dots$, e $U_2$ prende $d_4, d_{12}, d_{20}, \dots$.

::: algorithm alg:fub-digits (Numeri uniformi indipendenti dalle cifre di un solo numero)
1. date le cifre $d_1, d_2, \dots$, un numero $k$ di numeri da produrre e un numero $b$ di cifre per ciascuna
2. per $i = 0, \dots, k - 1$
3. | poni $U_i = \sum_{j < b} d_{2^i (2j + 1)} 2^{-(j + 1)}$
4. restituisci $U_0, \dots, U_{k-1}$
:::

```go file=examples/N6/fubini/fubini.go region=digits
u := make([]float64, k)
for i := 0; i < k; i++ {
    w := 0.5
    for j := 0; j < b; j++ {
        r := (1 << i) * (2*j + 1) // the digit d_r goes to U_i
        u[i] += float64(d[r-1]) * w
        w /= 2
    }
}
return u
```

I test del pacchetto verificano che ogni cifra sia usata al massimo una volta. Su $20\,000$ successioni di cifre casuali, verificano inoltre che $U_0, \dots, U_3$ abbiano medie che distano da $\frac12$ meno di $0.01$, momenti secondi che distano da $\frac13$ meno di $0.01$ e correlazioni minori di $0.03$.

::: proposition prop:fub-independent-sequences
Siano $F_1, F_2, \dots$ funzioni di ripartizione. Su $([0, 1), \mathcal{B}, m)$ esistono variabili casuali indipendenti $X_1, X_2, \dots$ tali che $X_i$ ha funzione di ripartizione $F_i$.
:::

::: proof
Ogni $U_i$ è un limite di funzioni a gradini, quindi è misurabile. Fissa $n$ e intervalli diadici $I_0, \dots, I_n$ di lunghezza $2^{-b}$. Fuori da un insieme di misura nulla, $U_i \in I_i$ stabilisce esattamente quali valori assumono le prime $b$ cifre di $U_i$. L'insieme di misura nulla è quello dove le cifre di qualche $U_i$ terminano con $1, 1, 1, \dots$. In tutto sono condizioni su $(n + 1) b$ cifre distinte. Per il @thm:fub-binary-digits,
$$ m\{U_0 \in I_0, \dots, U_n \in I_n\} = 2^{-(n + 1) b} = m(I_0) \cdots m(I_n) . $$
Le scatole $I_0 \times \cdots \times I_n$ di intervalli diadici, insieme all'insieme vuoto, formano un π-sistema che genera gli insiemi di Borel di $[0, 1)^{n+1}$. Quindi per il @thm:salg-uniqueness la legge congiunta di $U_0, \dots, U_n$ è $m \otimes \cdots \otimes m$. Ogni $U_i$ è uniforme, e $U_0, U_1, \dots$ sono indipendenti. Infine, sia $G_i$ la funzione quantile di $F_i$ e poni $X_i = G_i(U_{i-1})$, con $X_i = 0$ sull'insieme di misura nulla dove $U_{i-1} \notin (0, 1)$. Allora $X_i$ ha legge $F_i$ per la @prop:omeas-quantile. Le $X_i$ sono indipendenti, poiché $\{X_i \in B\} = \{U_{i-1} \in G_i^{-1}(B)\}$ e $G_i^{-1}(B)$ è un insieme di Borel.
:::

Se ogni $F_i$ è la funzione di ripartizione di una moneta con $\mathbb{P}(1) = p$, l'applicazione $x \mapsto (X_1(x), X_2(x), \dots)$ trasporta $m$ in una probabilità su $\{0, 1\}^{\mathbb{N}_{\ge 1}}$ con i valori del @thm:cp-coin-tossing. Quindi il modello degli infiniti lanci di una moneta esiste per ogni $p$. La sua unicità segue dal @thm:salg-uniqueness, poiché gli insiemi $[a_1 \dots a_n]$ insieme all'insieme vuoto formano un π-sistema.

### La formula della coda

::: proposition prop:fub-tail-formula
Sia $X \ge 0$ una variabile casuale. Allora, in $[0, \infty]$,
$$ \mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > t) \, dt . $$
:::

::: proof
È la formula a strati (@eq:fub-layer-cake) per la misura finita $\mathbb{P}$.
:::

Il Capitolo 6 ha dimostrato la parte 1 della @prop:tail-formula. Ora la parte 2 vale per ogni $X \ge 0$, con o senza densità.

::: check chk:fub-link-p1
1. Quali cifre di $x$ compongono $U_3$? Trova le prime tre.
2. Sia $x = 0.1011\,0110\ldots$ in binario. Trova le prime due cifre di $U_0$ e di $U_1$.
3. Sia $X$ uniforme su $\{1, 2, 3\}$. Verifica la @prop:fub-tail-formula.
:::
