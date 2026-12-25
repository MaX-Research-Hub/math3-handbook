---
title: Elevazione a potenza
source: content/F3-set-theory/06-cardinals/05-crd-exponentiation.md
source_hash: "3f6910bc"
translator: agent
reviewed_by: ""
---

Una funzione da un insieme di $\lambda$ elementi a un insieme di $\kappa$ elementi compie $\lambda$ scelte, ciascuna tra $\kappa$ valori. Per insiemi finiti ci sono $\kappa^\lambda$ funzioni di questo tipo. Questa sezione definisce la potenza di due cardinali qualsiasi in questo modo, ne dimostra le leggi e calcola la cardinalità di $\mathbb{R}$.

## La definizione

L'insieme delle funzioni da $B$ a $A$ è un insieme, per la @prop:zrel-functions-set. Il Capitolo 2 lo scriveva $A^B$. In questa sezione lo scriviamo ${}^{B}A$, così che $\kappa^\lambda$ resti libero per il cardinale.

Da questa sezione in poi usiamo l'assioma della scelta nella forma dimostrata nel Capitolo 7: ogni insieme ammette un buon ordinamento. L'insieme ${}^{\omega}2$ delle successioni binarie è equinumeroso a $\mathbb{R}$, e ZF non dimostra che ammetta un buon ordinamento. Quindi la potenza richiede la scelta anche per $\kappa = 2$ e $\lambda = \aleph_0$.

::: definition def:crd-power (Potenza di cardinali)
Per cardinali $\kappa$ e $\lambda$, la potenza è $\kappa^\lambda = |{}^{\lambda}\kappa|$, la cardinalità dell'insieme delle funzioni da $\lambda$ a $\kappa$. Questa operazione è l'**elevazione a potenza tra cardinali**.
:::

::: lean def:crd-power
:::

Come per la somma, il cardinale non dipende dagli insiemi: se $A \approx \kappa$ e $B \approx \lambda$, allora $|{}^{B}A| = \kappa^\lambda$. Una biiezione $g \colon A \to \kappa$ e una biiezione $h \colon \lambda \to B$ danno la biiezione $f \mapsto g \circ f \circ h$.

Per $m$ e $n$ finiti, una funzione da $n$ a $m$ è una lista di $n$ valori, ciascuno scelto tra $m$ valori, quindi ce ne sono $m^n$, come in F1. La @fig:crd-exponent-tree disegna le $2^3 = 8$ funzioni da $3$ a $2$. Il caso $\lambda = 0$ dà $\kappa^0 = 1$, poiché la funzione vuota è l'unica funzione da $\emptyset$. Se $\lambda \ge 1$, allora $0^\lambda = 0$.

::: figure fig:crd-exponent-tree {fig=f3-crd-exponent-tree width=0.7}
Le funzioni da $3$ a $2$ come foglie di un albero binario. L'albero sceglie $f(0)$, poi $f(1)$, poi $f(2)$, e ogni foglia è una funzione, scritta come la stringa dei suoi valori. Ci sono $2^3 = 8$ foglie.
:::

## Insiemi delle parti

Un sottoinsieme $S$ di $A$ è determinato dalla sua funzione caratteristica, che vale $1$ su $S$ e $0$ fuori. L'applicazione che manda $S$ nella sua funzione caratteristica è una biiezione da $\mathcal{P}(A)$ a ${}^{A}2$. Quindi

$$
|\mathcal{P}(A)| = 2^{|A|}.
$$

Il teorema di Cantor, il @thm:cantor-power-set, ora dice $\kappa < 2^\kappa$ per ogni cardinale $\kappa$. Quindi non esiste un cardinale massimo, e l'insieme delle parti dà cardinali sempre più grandi. Il teorema di Hartogs dà il cardinale successore $\kappa^+$, e $\kappa^+ \le 2^\kappa$, poiché $2^\kappa > \kappa$.

::: pitfall
Come ordinali, $2^\omega = \omega$, per il Capitolo 5. Come cardinali, $2^{\aleph_0} > \aleph_0$, per il teorema di Cantor. La potenza tra ordinali $2^\omega$ conta le funzioni da $\omega$ a $2$ che valgono $0$ ovunque tranne che in un numero finito di punti. La potenza tra cardinali conta tutte le funzioni.
:::

## Le leggi

::: proposition prop:crd-power-laws (Leggi delle potenze)
Per tutti i cardinali $\kappa$, $\lambda$ e $\mu$:

1. $\kappa^{\lambda + \mu} = \kappa^\lambda \cdot \kappa^\mu$;
2. $(\kappa^\lambda)^\mu = \kappa^{\lambda \cdot \mu}$;
3. $(\kappa \cdot \lambda)^\mu = \kappa^\mu \cdot \lambda^\mu$;
4. se $\kappa \le \kappa'$ e $\lambda \le \lambda'$, e non è $\kappa = \lambda = 0$, allora $\kappa^\lambda \le \kappa'^{\lambda'}$.
:::

::: proof
1. Siano $B$ e $C$ disgiunti. Una funzione su $B \cup C$ è una coppia di funzioni, una su $B$ e una su $C$. L'applicazione $f \mapsto (f \restriction B, f \restriction C)$ è una biiezione da ${}^{B \cup C}A$ a ${}^{B}A \times {}^{C}A$.
2. Una funzione $F$ da $C$ a ${}^{B}A$ dà la funzione $(b, c) \mapsto F(c)(b)$ su $B \times C$. Ogni funzione su $B \times C$ deriva da un'unica $F$, quindi questa è una biiezione da ${}^{C}({}^{B}A)$ a ${}^{B \times C}A$.
3. Una funzione in $A \times A'$ è una coppia di funzioni, una in $A$ e una in $A'$, tramite le sue due componenti.
4. Se $\kappa = 0$, allora $\lambda \ge 1$ e $\kappa^\lambda = 0$. Altrimenti fissa $a_0 \in \kappa$. Manda $f \in {}^{\lambda}\kappa$ in lla funzione su $\lambda'$ che vale $f$ su $\lambda$ e $a_0$ fuori da $\lambda$. Questa è un'iniezione in ${}^{\lambda'}\kappa'$.
:::

::: lean prop:crd-power-laws
:::

Il punto 2 è la regola di F1 secondo cui una funzione di due variabili è una funzione di una variabile i cui valori sono funzioni. I programmatori la chiamano currying.

## La cardinalità dei reali

::: proposition prop:crd-continuum (Il cardinale del continuo)
$|\mathbb{R}| = 2^{\aleph_0} = \aleph_0^{\aleph_0}$. Questo cardinale si scrive $\mathfrak{c}$, il cardinale del continuo.
:::

::: proof
Ogni numero reale $x$ è determinato dall'insieme $\{q \in \mathbb{Q} : q < x\}$, il taglio di $x$. Quindi $\mathbb{R} \preceq \mathcal{P}(\mathbb{Q})$, e $|\mathcal{P}(\mathbb{Q})| = 2^{\aleph_0}$, poiché $|\mathbb{Q}| = \aleph_0$. Nella direzione opposta, manda un insieme $S \subseteq \omega$ al reale

$$
x_S = \sum_{n \in S} \frac{2}{3^{n + 1}}.
$$

Due insiemi diversi $S$ e $T$ danno reali diversi. Sia $n$ l'elemento minimo che appartiene a uno degli insiemi e non all'altro, diciamo $n \in S$. I termini prima di $n$ coincidono. Il termine di $n$ aggiunge $2/3^{n + 1}$ a $x_S$, e tutti i termini successivi di $x_T$ aggiungono al più $1/3^{n + 1}$. Quindi $x_S > x_T$, e $\mathcal{P}(\omega) \preceq \mathbb{R}$. Per il @thm:schroeder-bernstein, $|\mathbb{R}| = 2^{\aleph_0}$.

Per la seconda uguaglianza, $2 \le \aleph_0 \le 2^{\aleph_0}$. Il punto 4 e il punto 2 della @prop:crd-power-laws danno

$$
2^{\aleph_0} \le \aleph_0^{\aleph_0} \le (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0 \cdot \aleph_0} = 2^{\aleph_0},
$$

con $\aleph_0 \cdot \aleph_0 = \aleph_0$ dalla @sec:crd-arithmetic.
:::

::: lean prop:crd-continuum
:::

Lo stesso calcolo dà $|\mathbb{R}^n| = \mathfrak{c}^n = 2^{\aleph_0 \cdot n} = \mathfrak{c}$ per $n \ge 1$, e $|\mathbb{R}^{\omega}| = \mathfrak{c}^{\aleph_0} = \mathfrak{c}$. Quindi il piano, e lo spazio di tutte le successioni reali, hanno tanti punti quanta la retta. Cantor dimostrò il primo di questi fatti nel 1878.

Per il teorema di Cantor, $\aleph_0 < \mathfrak{c}$, quindi $\aleph_1 \le \mathfrak{c}$. L'ipotesi del continuo dice che $\mathfrak{c} = \aleph_1$. Il Capitolo 8 dimostra che $\mathfrak{c} \ne \aleph_\omega$, che è una delle poche cose che ZFC dimostra sul valore di $\mathfrak{c}$.

::: example ex:crd-finite-powers ($\aleph_0^n$ e $n^{\aleph_0}$)
Per ogni numero naturale $n \ge 1$, $\aleph_0^n = \aleph_0$, per il @thm:crd-hessenberg. Per ogni numero naturale $n \ge 2$, $n^{\aleph_0} = 2^{\aleph_0}$, poiché $2^{\aleph_0} \le n^{\aleph_0} \le (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$. Ci sono tante successioni delle cifre da $0$ a $9$ quante successioni binarie.
:::

::: check chk:crd-exponentiation
1. Calcola $3^2$, $2^3$, $1^{\aleph_0}$ e $\aleph_0^2$ come cardinali.
2. Dimostra che $(2^{\aleph_0})^{\aleph_1} = 2^{\aleph_1}$.
3. Qual è più grande, l'ordinale $2^\omega$ del Capitolo 5 o il cardinale $2^{\aleph_0}$?
:::
