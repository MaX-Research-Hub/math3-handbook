---
title: Il lemma di Urysohn
source: content/G1-topology/07-urysohn-tietze/02-ury-lemma.md
source_hash: "fd235318"
translator: agent
reviewed_by: ""
---

Uno spazio normale dà un insieme aperto alla volta: per la parte 2 della @prop:sax-regular-nbhd, un insieme chiuso $F$ contenuto in un insieme aperto $W$ ha un aperto $V$ con $F \subseteq V \subseteq \overline{V} \subseteq W$. Usiamo questo passo per ogni numero diadico, uno alla volta.

::: theorem thm:ury-urysohn (Il lemma di Urysohn)
Siano $A$ e $B$ due insiemi chiusi e disgiunti di uno spazio normale $X$. Esiste una funzione continua $f \colon X \to [0, 1]$ con $f = 0$ su $A$ e $f = 1$ su $B$.
:::

::: proof
Sia $D_n$ l'insieme dei numeri $k/2^n$ con $0 \le k \le 2^n$ e sia $D$ l'unione dei $D_n$. Scegliamo gli insiemi aperti $U_r$ per $r \in D_0$, poi per $r \in D_1$, e così via, con
$$ A \subseteq U_0, \qquad U_1 = X \setminus B, \qquad \overline{U_r} \subseteq U_s \quad \text{per } r < s . $$
Per $D_0 = \{ 0, 1 \}$, poni $U_1 = X \setminus B$. È aperto e contiene l'insieme chiuso $A$, quindi il passo appena visto dà un aperto $U_0$ con $A \subseteq U_0 \subseteq \overline{U_0} \subseteq U_1$.

Supponi che gli insiemi per $D_{n-1}$ siano già scelti. Un nuovo punto di $D_n$ ha la forma $r = (2k + 1)/2^n$ e sta tra i due vicini $r^- = k/2^{n-1}$ e $r^+ = (k + 1)/2^{n-1}$ in $D_{n-1}$. L'insieme chiuso $\overline{U_{r^-}}$ è contenuto nell'insieme aperto $U_{r^+}$, quindi il passo dà un aperto $U_r$ con
$$ \overline{U_{r^-}} \subseteq U_r \subseteq \overline{U_r} \subseteq U_{r^+} . $$
Ora $\overline{U_r} \subseteq U_s$ vale per ogni coppia di vicini $r < s$ in $D_n$. Per ogni $r < s$ in $D_n$, sia $r'$ il vicino di $r$ a destra. Allora $\overline{U_r} \subseteq U_{r'}$, e $U_{r'} \subseteq U_s$ poiché gli insiemi crescono lungo $D_n$. Quindi la condizione vale per tutte le coppie in $D_n$.

Gli insiemi $(U_r)_{r \in D}$ soddisfano le condizioni del @lem:ury-family, quindi la funzione $f$ del lemma è continua. Su $A \subseteq U_0$ vale $f \le 0$, quindi $f = 0$. Un punto di $B$ non appartiene a $U_1$, quindi lì $f \ge 1$, e $f = 1$.
:::

::: lean thm:ury-urysohn
:::

La dimostrazione fa una scelta a ogni passo, in tutto una quantità numerabile di scelte. La @fig:ury-dyadic mostra gli insiemi dopo il primo e dopo il terzo passo, per due dischi del piano.

::: figure fig:ury-dyadic {fig=g1-ury-dyadic width=0.95}
Gli insiemi aperti $U_r$ della dimostrazione per due dischi $A$ e $B$. (a) Dopo il primo passo: $U_0$ attorno ad $A$, $U_{1/2}$ il semipiano a sinistra, e $U_1 = X \setminus B$. (b) Dopo il terzo passo: i nove insiemi con denominatore $8$, con gli insiemi dell'ultimo passo tratteggiati. Ogni curva delimita un insieme che contiene la chiusura dell'insieme che racchiude. Nella figura gli insiemi sono insiemi di livello della funzione metrica della @sec:ury-metric.
:::

Una funzione data dal lemma di Urysohn è una *funzione di Urysohn* per $A$ e $B$. È ben lontana dall'essere unica. Quando $X$ è uno spazio metrico, la funzione della @prop:mcont-urysohn è una di queste, e la @fig:ury-surface mostra il suo grafico sul piano. Non si può sempre chiedere che $f^{-1}(0) = A$ esattamente: in quel caso $A$ sarebbe l'intersezione degli insiemi aperti $f^{-1}([0, 1/n))$, e un insieme chiuso può non essere un'intersezione numerabile di insiemi aperti.

::: figure fig:ury-surface {fig=g1-ury-surface width=0.9}
Il grafico della funzione di Urysohn $d(x, A)/(d(x, A) + d(x, B))$ per i due dischi della @fig:ury-dyadic, come superficie sul piano. È piatta a quota $0$ sopra $A$ e a quota $1$ sopra $B$. Le tre curve sulla superficie stanno sopra i bordi di $U_{1/4}$, $U_{1/2}$ e $U_{3/4}$ della @fig:ury-dyadic.
:::

Vale anche il viceversa, quindi l'esistenza delle funzioni di Urysohn è un'altra forma di normalità.

::: proposition prop:ury-converse (Le funzioni danno la normalità)
Sia $X$ uno spazio $T_1$ in cui due insiemi chiusi e disgiunti $A$ e $B$ hanno sempre una funzione continua $f \colon X \to [0, 1]$ con $f = 0$ su $A$ e $f = 1$ su $B$. Allora $X$ è normale.
:::

::: lean prop:ury-converse
:::

La dimostrazione è breve, e l'@exr:ury-converse-proof la chiede come esercizio.

## La costruzione su una griglia

Un calcolatore può eseguire la dimostrazione, se lo spazio è una griglia di pixel. Due pixel sono vicini quando differiscono al massimo di $1$ in ogni coordinata. La chiusura di un insieme aggiunge i vicini dei suoi pixel, e $P$ sta ben dentro $Q$ quando la chiusura di $P$ è contenuta in $Q$. Questa è la forma discreta della condizione $\overline{U_r} \subseteq U_s$. Per il passo di normalità, il programma prende i pixel più vicini a $P$ che al complementare di $Q$: sulla griglia è l'insieme $\{ g < \tfrac12 \}$ del @cor:mcont-closed-sets.

::: algorithm alg:ury-dyadic (La costruzione diadica su una griglia)
1. In ingresso: due insiemi $A$ e $B$ di pixel e una profondità $n$.
2. Poni $U_0 \gets$ la chiusura di $A$; $U_{2^n} \gets$ il complementare di $B$.
3. Per $k$ da $1$ a $n$, con $s = 2^{n-k}$:
4. | Per ogni multiplo dispari $i$ di $s$ minore di $2^n$:
5. | | Poni $U_i \gets$ i pixel più vicini a $U_{i-s}$ che al complementare di $U_{i+s}$.
6. | | Se $U_{i-s}$ non sta ben dentro $U_i$, oppure $U_i$ non sta ben dentro $U_{i+s}$, fermati con un errore.
7. In uscita: $f(x) = i/2^n$ per il più piccolo $i$ con $x \in U_i$, oppure $f(x) = 1$ se non ce n'è nessuno.
:::

Qui $U_i$ è l'insieme associato al numero diadico $i/2^n$. Il ciclo del pacchetto Go è:

```go file=examples/G1/urysohn/urysohn.go region=dyadic
for k := 1; k <= n; k++ {
    step := m >> k // the new sets have odd multiples of step
    for i := step; i < m; i += 2 * step {
        u[i], ok = g.Between(u[i-step], u[i+step])
        if !ok {
            return nil, nil, fmt.Errorf("depth %d is too fine for the grid", k)
        }
    }
}
```

Il risultato ha una forma discreta di continuità. Se $x \in U_i$ e $y$ è un vicino di $x$, allora $y \in \overline{U_i} \subseteq U_{i+1}$. Quindi due vicini differiscono al massimo di un passo $1/2^n$, e i test del pacchetto verificano questa proprietà. La @fig:ury-opening mostra il risultato con profondità $3$. Su questa griglia la costruzione riesce fino alla profondità $4$ e si ferma alla profondità $5$, quando lo spazio tra due insiemi diventa troppo stretto per un insieme intermedio. In uno spazio normale questo non succede mai, perché la normalità lascia posto a un nuovo insieme a ogni passo.

::: check chk:ury-lemma
1. Nella dimostrazione, quali insiemi si scelgono al secondo passo, per $D_2$?
2. Sia $X = [0, 3]$, $A = [0, 1]$ e $B = [2, 3]$. Trova insiemi aperti $U_r$, con $r \in D$, che soddisfano le condizioni della dimostrazione, e la funzione che definiscono.
3. Su una griglia finita, perché l'@alg:ury-dyadic deve fermarsi con un errore quando $n$ è grande?
:::
