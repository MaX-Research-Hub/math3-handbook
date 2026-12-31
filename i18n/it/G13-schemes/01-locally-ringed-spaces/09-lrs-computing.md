---
title: Fasci su uno spazio finito con il calcolatore
source: content/G13-schemes/01-locally-ringed-spaces/09-lrs-computing.md
source_hash: "61d8407a"
translator: agent
reviewed_by: ""
---

## Un fascio come elenco di matrici

Sia $X$ uno spazio topologico finito. Ogni punto $x$ ha il più piccolo intorno aperto $U_x$, cioè l'intersezione degli aperti che contengono $x$. Se $y \in U_x$, allora $U_y \subseteq U_x$. Disegniamo una freccia da $x$ a $y$ quando $y \in U_x$, come nella @fig:lrs-finite. Un insieme è aperto quando nessuna freccia ne esce.

Un fascio su $X$ è determinato dai suoi valori sugli insiemi $U_x$ (@prop:shv-finite). Fissa un numero primo $p$. Per un fascio $\mathcal{F}$ di spazi vettoriali su $\mathbb{F}_p$ con valori di dimensione finita, i dati sono

- una dimensione $d_x$ per ogni punto $x$, dove $V_x = \mathbb{F}_p^{d_x}$ è lo spazio $\mathcal{F}(U_x)$,
- una matrice $r_{xy} : V_x \to V_y$ con $d_y$ righe e $d_x$ colonne per ogni $y \in U_x$ con $y \ne x$,

tali che $r_{xz} = r_{yz} \, r_{xy}$ per ogni $y \in U_x$ e $z \in U_y$, dove $r_{xx}$ è l'identità. Ogni intorno aperto di $x$ contiene $U_x$, quindi $V_x$ è anche la spiga in $x$.

::: figure fig:lrs-finite {fig=g13-lrs-finite width=0.95}
Due spazi finiti. Accanto a ogni punto $x$ è indicato il valore del fascio su $U_x$. A sinistra: lo spazio incollato dell'@ex:lrs-two-gluings con i suoi anelli $R_1$, $R_2$ e $K$. A destra: una circonferenza con quattro punti e il fascio attorto. Ogni matrice ha un solo elemento, e solo quella da $b$ a $d$ è $-1$. Un cerchio vuoto è un punto aperto.
:::

Per la @prop:shv-finite una sezione su un aperto $W$ è una famiglia $(s_x)_{x \in W}$ con $s_x \in V_x$ e $r_{xy} s_x = s_y$ per ogni $x \in W$ e $y \in U_x$. Quindi
$$ \mathcal{F}(W) = \ker \Bigl( \prod_{x \in W} V_x \longrightarrow \prod_{x \in W} \ \prod_{y \in U_x, \, y \ne x} V_y \Bigr) , \qquad (s_x) \longmapsto (r_{xy} s_x - s_y) . $$ {#eq:lrs-kernel}

## L'algoritmo

::: algorithm alg:lrs-sections (Sezioni su un aperto)
1. assegna a ogni punto $x \in W$ un blocco di $d_x$ colonne, una per ogni componente di $s_x$
2. per ogni $x \in W$ e ogni $y \in U_x$ con $y \ne x$:
3. | per $i = 1, \dots, d_y$: aggiungi una riga con l'$i$-esima riga di $r_{xy}$ nel blocco di $x$ e $-1$ nella colonna $i$ del blocco di $y$
4. restituisci una base del nucleo della matrice su $\mathbb{F}_p$, con riduzione per righe
:::

```go file=examples/G13/sheaves/sheaves.go region=sections
at, n := s.offsets(w)
var rows [][]int
for _, x := range w {
    for _, y := range s.Opens[x] {
        if y == x {
            continue
        }
        for i, r := range s.Res[[2]int{x, y}] {
            row := make([]int, n) // the entry i of r s_x - s_y
            copy(row[at[x]:], r)
            row[at[y]+i] = s.P - 1
            rows = append(rows, row)
        }
    }
}
return kernel(rows, n, s.P)
```

La funzione `kernel` è la [[row-reduction|riduzione per righe]] modulo $p$. L'algoritmo è corretto, perché le righe sono le equazioni dell'@eq:lrs-kernel. Se $X$ ha $n$ punti e tutti i $d_x \le d$, la matrice ha al massimo $nd$ colonne e $n^2 d$ righe. La riduzione per righe richiede allora al massimo $n^2 d \cdot (nd)^2 = n^4 d^3$ moltiplicazioni, a meno di un fattore costante.

::: algorithm alg:lrs-support (Supporto di una sezione)
1. parti dall'elenco vuoto
2. per ogni $x \in W$: se il blocco di $x$ nel vettore di $s$ ha un elemento diverso da $0$ in $\mathbb{F}_p$, aggiungi $x$ all'elenco
3. restituisci l'elenco
:::

```go file=examples/G13/sheaves/sheaves.go region=support
at, _ := s.offsets(w)
var out []int
for _, x := range w {
    germ := v[at[x] : at[x]+s.Dim[x]]
    if slices.ContainsFunc(germ, func(a int) bool { return a%s.P != 0 }) {
        out = append(out, x)
    }
}
return out
```

Il blocco di $x$ è il germe $s_x$, quindi l'elenco è il supporto (@def:lrs-support).

## Contare le componenti

::: example ex:lrs-finite-constant (Il fascio costante su uno spazio finito)
Sia $\mathcal{F} = \underline{\mathbb{F}_p}$. Tutti gli $V_x$ sono $\mathbb{F}_p$, e tutte le matrici sono $(1)$. Quindi una sezione su $W$ ha $s_x = s_y$ quando esiste una freccia da $x$ a $y$. Siano $C_1, \dots, C_c$ le classi di punti di $W$ che sono collegate da catene di frecce in qualsiasi direzione. Una sezione è un numero per ogni classe, quindi $\mathcal{F}(W)$ ha dimensione $c$.

Le classi sono le componenti connesse di $W$. Infatti nessuna freccia esce da una classe, quindi ogni classe è aperta, ed essendo il complementare delle altre classi è chiusa. Se una classe fosse l'unione di aperti disgiunti $A$ e $B$, nessuna freccia collegherebbe $A$ e $B$, e quindi uno di essi sarebbe vuoto.

Il programma trova la dimensione del nucleo. I suoi test confrontano questo valore con $c$ per tutti gli aperti di $60$ spazi casuali, e i due conti coincidono.
:::

## Una circonferenza con quattro punti

Sia $X = \{a, b, c, d\}$ con $U_a = \{a, c, d\}$, $U_b = \{b, c, d\}$, $U_c = \{c\}$ e $U_d = \{d\}$, come a destra nella @fig:lrs-finite. Questo spazio imita la circonferenza della @fig:lrs-twisted. Manda due punti della circonferenza in $a$ e $b$, e i due archi aperti tra essi in $c$ e $d$. Quest'applicazione è continua: le controimmagini di $U_a$ e $U_b$ sono la circonferenza privata di un punto, e quella di $\{c, d\}$ è l'unione dei due archi, come $P$ e $Q$ nell'@ex:lrs-twisted.

::: example ex:lrs-finite-circle (I due fasci a mano e con il calcolatore)
Tutte le spighe sono $\mathbb{F}_p$. La matrice da $b$ a $d$ è $(q)$, e le altre tre sono $(1)$. Non ci sono due frecce consecutive, quindi non c'è alcuna condizione sulle matrici. Per $q = 1$ si ha il fascio costante e per $q = -1$ quello attorto.

*A mano.* Una sezione globale è una famiglia con $s_c = s_a$, $s_d = s_a$, $s_c = s_b$ e $s_d = q s_b$. Quindi $s_a = s_b$ e $(q - 1) s_b = 0$. Se $q \ne 1$ in $\mathbb{F}_p$, l'unica sezione è $0$.

*Con il calcolatore.* Nell'ordine $a, b, c, d$ le righe della matrice per $W = X$ sono
$$ \begin{pmatrix} 1 & 0 & -1 & 0 \\ 1 & 0 & 0 & -1 \\ 0 & 1 & -1 & 0 \\ 0 & q & 0 & -1 \end{pmatrix} . $$
Il suo determinante è $1 - q$, a meno di un segno. Per i sette aperti il programma trova le dimensioni

| $W$ | $\varnothing$ | $\{c\}$ | $\{d\}$ | $\{c, d\}$ | $U_a$ | $U_b$ | $X$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $q = 1$, ogni $p$ | $0$ | $1$ | $1$ | $2$ | $1$ | $1$ | $1$ |
| $q = -1$, $p = 3$ | $0$ | $1$ | $1$ | $2$ | $1$ | $1$ | $0$ |
| $q = -1$, $p = 2$ | $0$ | $1$ | $1$ | $2$ | $1$ | $1$ | $1$ |

In $\mathbb{F}_2$ si ha $-1 = 1$, quindi per $p = 2$ il fascio attorto è quello costante. Per $p$ dispari le dimensioni differiscono solo su $X$.
:::

::: check chk:lrs-computing
1. Quali sono le dimensioni delle matrici per $W = U_a$ e per $W = \{c, d\}$ nell'@ex:lrs-finite-circle?
2. L'algoritmo non usa mai la condizione $r_{xz} = r_{yz} \, r_{xy}$. Trova matrici su uno spazio con tre punti che la violano, e spiega cosa non va.
3. Sia $X = \{s, \eta\}$ lo spazio dell'@ex:lrs-two-point. Dai un fascio di spazi vettoriali su $\mathbb{F}_3$ e una sezione globale con supporto $\{s\}$. Esiste una sezione globale di un fascio con supporto $\{\eta\}$?
:::
