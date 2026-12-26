---
title: Il teorema di Engel
source: content/A9-lie-algebras/03-nilpotent-solvable/04-nsol-engel.md
source_hash: "d213cf7d"
translator: agent
reviewed_by: ""
---

Un operatore nilpotente $x$ su $V \ne 0$ annulla un vettore non nullo. Se $x^m = 0$ con $m$ minimo, scegliamo $u$ tale che $x^{m-1} u \ne 0$; allora $v = x^{m-1} u$ soddisfa $xv = 0$. Due operatori nilpotenti non devono per forza annullare un vettore comune: $E_{12}$ e $E_{21}$ in $\mathfrak{gl}_2$ annullano rispettivamente solo $e_1$ e solo $e_2$. Ma la loro parentesi $E_{11} - E_{22}$ non è nilpotente, quindi non appartengono a un'algebra di Lie di operatori nilpotenti. Quando appartengono, un vettore comune esiste, su ogni campo.

::: theorem thm:nsol-engel-common (Un vettore comune annullato da operatori nilpotenti)
Sia $V \ne 0$ uno spazio vettoriale di dimensione finita su un campo $k$, e sia $L$ una sottoalgebra di $\mathfrak{gl}(V)$ i cui elementi sono tutti operatori nilpotenti. Allora esiste un vettore $v \ne 0$ in $V$ tale che $xv = 0$ per ogni $x \in L$.
:::

::: lean thm:nsol-engel-common
:::

La dimostrazione procede per induzione su $\dim L$. Il passo principale consiste nel trovare un ideale di codimensione $1$ in $L$, come sottoalgebra massimale (@fig:nsol-engel-induction).

::: proof
Se $\dim L \le 1$, allora $L = 0$ oppure $L = k x$ con $x$ nilpotente, e l'osservazione precedente fornisce $v$. Sia $\dim L \ge 2$ e supponiamo che il teorema valga per tutte le dimensioni minori e per tutti gli spazi $V$.

Passo 1. Scegliamo una sottoalgebra $K \ne L$ di dimensione massima; $K = 0$ è un candidato, quindi $K$ esiste. Per $a \in K$, l'applicazione $\operatorname{ad} a$ manda $K$ in $K$, quindi agisce sullo spazio quoziente $L/K$ tramite $\overline{\operatorname{ad} a}(y + K) = [a, y] + K$. Per il @lem:nsol-ad-of-nilpotent, $\operatorname{ad} a$ è nilpotente su $L$, quindi $\overline{\operatorname{ad} a}$ è nilpotente su $L/K$. Le applicazioni $\overline{\operatorname{ad} a}$ formano una sottoalgebra di $\mathfrak{gl}(L/K)$, immagine di $K$ tramite un omomorfismo, di dimensione al più $\dim K < \dim L$. Poiché $L/K \ne 0$, l'ipotesi induttiva fornisce $y \in L$ con $y \notin K$ e $[a, y] \in K$ per ogni $a \in K$.

Passo 2. Il sottospazio generato $K + k y$ è una sottoalgebra, poiché $[a + sy, b + ty] = [a, b] + t[a, y] - s[b, y] \in K$. È più grande di $K$, quindi coincide con $L$ per la scelta di $K$. Dunque $L = K + k y$, e $K$ è un ideale di $L$ di codimensione $1$, poiché $[y, K] \subseteq K$.

Passo 3. Per l'ipotesi induttiva applicata a $K$, lo spazio $W = \{w \in V : aw = 0 \text{ per ogni } a \in K\}$ non è $0$. Per $w \in W$ e $a \in K$,

$$
a(yw) = y(aw) + [a, y]w = 0 + 0 = 0,
$$

poiché $[a, y] \in K$. Quindi $y$ manda $W$ in $W$. Su $W$ l'operatore $y$ è nilpotente, quindi per l'osservazione precedente annulla qualche $v \ne 0$ in $W$. Allora $v$ è annullato da $K$ e da $y$, quindi da $K + k y = L$.
:::

::: figure fig:nsol-engel-induction {fig=a9-nsol-engel-induction width=0.9}
I tre passi della dimostrazione. A sinistra: dentro $L$, una sottoalgebra massimale $K$ e un elemento $y$ esterno a $K$ con $[K, y] \subseteq K$. A destra: dentro $V$, lo spazio $W$ annullato da $K$, che $y$ manda in sé, e il vettore $v$ di $W$ annullato da $y$.
:::

::: example ex:nsol-engel-n3 (La dimostrazione applicata a $\mathfrak{n}_3$)
Supponiamo che $L = \mathfrak{n}_3$ agisca su $V = k^3$. Il sottospazio generato $K$ da $E_{23}$ ed $E_{13}$ è una sottoalgebra di dimensione $2$, quindi è massimale. È un ideale, poiché $[E_{12}, E_{23}] = E_{13}$ e $[E_{12}, E_{13}] = 0$. Un vettore $w = (w_1, w_2, w_3)$ soddisfa $E_{23} w = w_3 e_2$ e $E_{13} w = w_3 e_1$. Quindi $W$ è il piano $w_3 = 0$, generato da $e_1$ ed $e_2$. L'elemento $y = E_{12}$ manda $W$ in $W$, tramite $e_1 \mapsto 0$ e $e_2 \mapsto e_1$. Il suo nucleo in $W$ è $k e_1$. Quindi $v = e_1$ è annullato da tutto $\mathfrak{n}_3$.
:::

::: corollary cor:nsol-strict-triangular (Una bandiera che gli operatori nilpotenti fanno scendere) {lean="none: the flag form of Engel's theorem; Mathlib states nilpotency, not a flag of subspaces"}
Sia $V$ di dimensione $n \ge 1$ e sia $L \subseteq \mathfrak{gl}(V)$ come nel @thm:nsol-engel-common. Allora esiste una bandiera $0 = V_0 \subset V_1 \subset \dots \subset V_n = V$ (@def:inv-flag) tale che $x V_i \subseteq V_{i-1}$ per ogni $x \in L$ e ogni $i \ge 1$. In una base $v_1, \dots, v_n$ con $V_i = \operatorname{span}(v_1, \dots, v_i)$, ogni elemento di $L$ ha matrice strettamente triangolare superiore. In particolare $L$ è un'algebra di Lie nilpotente.
:::

::: proof
Per induzione su $n$. Il teorema fornisce $v_1 \ne 0$ annullato da $L$, e poniamo $V_1 = k v_1$. Se $n = 1$ abbiamo finito. Altrimenti ogni $x \in L$ induce $\bar{x}$ su $V/V_1$, e $\bar{x}$ è nilpotente. Le applicazioni $\bar{x}$ formano una sottoalgebra di $\mathfrak{gl}(V/V_1)$, immagine di $L$ tramite un omomorfismo. Per induzione esiste una bandiera $\bar{V}_1 \subset \dots \subset \bar{V}_{n-1}$ di $V/V_1$ con $\bar{x} \bar{V}_i \subseteq \bar{V}_{i-1}$. Sia $V_{i+1}$ la controimmagine di $\bar{V}_i$ in $V$. Allora $\dim V_{i+1} = i + 1$ e $x V_{i+1} \subseteq V_i$. Scegliamo $v_i \in V_i$ esterno a $V_{i-1}$. Nella base $v_1, \dots, v_n$ ogni elemento di $L$ appartiene a $\mathfrak{n}_n$, e allora $L^i \subseteq \mathfrak{n}_n^i$ per ogni $i$, per induzione. Quindi $L$ è nilpotente per l'@ex:nsol-nilpotent-examples.
:::

La @fig:nsol-flag mostra la bandiera per $n = 3$.

::: figure fig:nsol-flag {fig=a9-nsol-flag width=0.85}
La bandiera $0 = V_0 \subset V_1 \subset V_2 \subset V_3 = V$ del @cor:nsol-strict-triangular per $\dim V = 3$, disegnata come quattro scatole una dentro l'altra. Ogni elemento di $L$ porta ogni passo $V_i$ nel passo $V_{i-1}$ sottostante, come mostrato dalle tre frecce.
:::

Il risultato successivo è il **teorema di Engel**.

::: theorem thm:nsol-engel (Il teorema di Engel)
Sia $L$ un'algebra di Lie di dimensione finita su un campo $k$. Allora $L$ è nilpotente esattamente quando ogni elemento di $L$ è ad-nilpotente.
:::

::: proof
Se $L^n = 0$, allora $(\operatorname{ad} x)^n y \in L^n = 0$ per ogni $x$ e $y$, come nella @sec:nsol-nilpotent. Per il viceversa usiamo l'induzione su $\dim L$. Se $L = 0$ non c'è nulla da dimostrare. Sia $L \ne 0$ e supponiamo che ogni $\operatorname{ad} x$ sia nilpotente. Le applicazioni $\operatorname{ad} x$ formano una sottoalgebra $\operatorname{ad} L$ di $\mathfrak{gl}(L)$, immagine dell'omomorfismo $\operatorname{ad}$ del Capitolo 1, e i suoi elementi sono nilpotenti. Per il @thm:nsol-engel-common con $V = L$, esiste $z \ne 0$ in $L$ con $[x, z] = 0$ per ogni $x$. Quindi $Z(L) \ne 0$, e $L/Z(L)$ ha dimensione minore. Per $x \in L$, l'applicazione $\operatorname{ad}(x + Z(L))$ su $L/Z(L)$ è indotta da $\operatorname{ad} x$, quindi è nilpotente. Per induzione $L/Z(L)$ è nilpotente, e per la @prop:nsol-center, punto 2, lo è anche $L$.
:::

::: lean thm:nsol-engel
:::

::: pitfall
Un'algebra di Lie nilpotente di matrici non è per forza formata da matrici nilpotenti: le matrici diagonali formano un'algebra di Lie abeliana, quindi nilpotente, e $I$ non è nilpotente. Ciò che il teorema di Engel richiede è che ogni $\operatorname{ad} x$ sia nilpotente. Inoltre lo richiede per ogni elemento, non per una base. La @sec:nsol-limits mostra che $\mathfrak{sl}_2$ ha una base di matrici nilpotenti, e $\mathfrak{sl}_2$ non è nilpotente.
:::

::: check chk:nsol-engel
1. Nell'@ex:nsol-engel-n3, il sottospazio generato da $E_{12}$ ed $E_{23}$ è una sottoalgebra di $\mathfrak{n}_3$?
2. Sia $L \subseteq \mathfrak{gl}_2$ un'algebra di Lie di matrici nilpotenti. Dimostra che $\dim L \le 1$.
3. L'algebra di Heisenberg $\mathfrak{n}_3$ è nilpotente. Ogni $\operatorname{ad} x$ con $x \in \mathfrak{n}_3$ è nilpotente con $(\operatorname{ad} x)^2 = 0$?
:::
