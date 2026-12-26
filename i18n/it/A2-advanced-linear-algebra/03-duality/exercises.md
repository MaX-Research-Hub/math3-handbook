---
title: Esercizi
source: content/A2-advanced-linear-algebra/03-duality/exercises.md
source_hash: "a5f87875"
translator: agent
reviewed_by: ""
---

::: exercise exr:dual-basis-r2 {level=1}
Trova la base duale della base $b_1 = (1, 2)$, $b_2 = (3, 4)$ di $\mathbb{R}^2$. Verifica i quattro valori $\varphi_i(b_j)$ e usa la base duale per trovare le coordinate di $(5, 6)$.
:::

::: exercise exr:dual-basis-r3 {level=1}
Trova la base duale della base $(1, 0, 0)$, $(1, 1, 0)$, $(1, 1, 1)$ di $\mathbb{R}^3$. Poi scrivi il funzionale $\varphi(x, y, z) = x + y + z$ in questa base duale.
:::

::: exercise exr:dual-annihilator-compute {level=1}
1. Trova una base dell'annullatore della retta generata da $(1, 2, 3)$ in $\mathbb{R}^3$.
2. Trova una base dell'annullatore del piano $x + y + z = 0$ in $\mathbb{R}^3$.
3. Verifica @eq:dual-annihilator-dimension in entrambi i casi.
:::

::: exercise exr:dual-functionals-polys {level=1}
Quali delle seguenti applicazioni da $\mathcal{P}_2$ a $\mathbb{R}$ sono funzionali lineari? Per ciascuna di quelle che lo sono, scrivi la sua riga nella base $1, x, x^2$.

1. $p \mapsto p(2)$.
2. $p \mapsto p(0)^2$.
3. $p \mapsto p'(1)$.
4. $p \mapsto \int_0^1 x \, p(x) \, dx$.
5. $p \mapsto \deg p$, per $p \neq 0$, e $0 \mapsto 0$.
:::

::: exercise exr:dual-derivative {level=2}
Sia $D$ la derivazione su $\mathcal{P}_3$ e sia $\varphi_0, \dots, \varphi_3$ la base duale di $1, x, x^2, x^3$, in modo che $\varphi_k$ estragga il coefficiente di $x^k$.

1. Scrivi $D'(\operatorname{ev}_1)$ nella base $\varphi_0, \dots, \varphi_3$.
2. Trova la matrice di $D'$ nella base $\varphi_0, \dots, \varphi_3$ e verifica che sia la trasposta della matrice di $D$.
3. Trova $\ker D'$ e il rango di $D'$, e verifica @eq:dual-kernel.
:::

::: exercise exr:dual-lagrange-nodes {level=2}
Prendi i nodi $-1, 0, 1$ in $\mathbb{R}$.

1. Scrivi la base di Lagrange $l_{-1}, l_0, l_1$ di $\mathcal{P}_2$ per questi nodi.
2. Trova il polinomio di grado al massimo 2 che assume i valori 2, 1, 4 nei nodi.
3. Scrivi il funzionale $p \mapsto p'(0)$ su $\mathcal{P}_2$ come combinazione di $\operatorname{ev}_{-1}$, $\operatorname{ev}_0$ e $\operatorname{ev}_1$.
:::

::: exercise exr:dual-onto-injective {level=2}
Sia $T \colon V \to W$ lineare, con $V$ e $W$ di dimensione finita. Dimostra che $T'$ è suriettiva esattamente quando $T$ è iniettiva. Usa il @thm:dual-map-rank.
:::

::: exercise exr:dual-rules {level=2}
Siano $V$ e $W$ spazi vettoriali.

1. Dimostra che $(S + T)' = S' + T'$ e $(cT)' = c T'$ per applicazioni lineari $S, T \colon V \to W$ e scalari $c$.
2. Concludi che $T \mapsto T'$ è un'applicazione lineare da $\operatorname{Hom}(V, W)$ a $\operatorname{Hom}(W^{*}, V^{*})$.
3. Dimostra che questa applicazione è iniettiva e che è un isomorfismo quando $V$ e $W$ hanno dimensione finita.
:::

::: exercise exr:dual-quadrature-compute {level=2 compute=true}
Usa `examples/A2/dual` o un tuo programma, in aritmetica esatta con i razionali, per i nodi $0, 1, 2, 3$ sull'intervallo $[0, 3]$.

1. Trova i pesi della regola $\int_0^3 p = \sum_i w_i p(i)$ che è esatta su $\mathcal{P}_3$.
2. Verifica che la regola sia esatta su $x^3$ e calcola l'errore su $x^4$.
:::

::: exercise exr:dual-lean {level=2 lean=true}
In Lean con Mathlib, `Module.Dual K V` è lo spazio duale e `b.dualBasis` è la base duale di una base `b`. L'applicazione duale di un'applicazione lineare `f` è `f.dualMap` e l'annullatore di un sottospazio `U` è `U.dualAnnihilator`. Enuncia e dimostra quanto segue, per un campo `K` e spazi `V`, `W` su di esso.

1. Per una base `b` indicizzata da un tipo finito, `b.dualBasis i (b j)` è `1` quando `j = i` e `0` altrimenti.
2. `f.dualMap ψ v = ψ (f v)`.
3. Se `V` ha dimensione finita, allora `finrank K U + finrank K U.dualAnnihilator = finrank K V`.
:::

::: lean exr:dual-lean
:::

::: exercise exr:dual-annihilator-basis-proof {level=3}
Sia $V$ di dimensione $n$. Estendi una base $b_1, \dots, b_k$ di un sottospazio $W$ a una base $b_1, \dots, b_n$ di $V$, con base duale $\varphi_1, \dots, \varphi_n$. Dimostra che $\varphi_{k+1}, \dots, \varphi_n$ è una base di $W^0$. Questo fornisce una seconda dimostrazione dell'@eq:dual-annihilator-dimension.
:::

::: exercise exr:dual-trace-form {level=3}
Dimostra che ogni funzionale sullo spazio $F^{n \times n}$ delle matrici $n \times n$ ha la forma $X \mapsto \operatorname{tr}(AX)$ per un'unica matrice $A$. Usa ciò per dare una seconda dimostrazione della @prop:dual-trace-unique.
:::

::: exercise exr:dual-gauss-two-point {level=3}
Cerca una regola $\int_{-1}^{1} p = w_0 \, p(-s) + w_1 \, p(s)$ con $0 < s \le 1$.

1. Dimostra che per ogni $s$ la regola è esatta su $\mathcal{P}_1$ esattamente quando $w_0 = w_1 = 1$.
2. Dimostra che allora è esatta su $\mathcal{P}_3$ esattamente quando $s = 1/\sqrt{3}$.
3. Dimostra che nessuna regola con due nodi è esatta su $\mathcal{P}_4$. Usa il polinomio $(x - t_0)^2 (x - t_1)^2$.
:::

::: exercise exr:dual-intersection-annihilator {level=3}
Siano $W_1$ e $W_2$ sottospazi di uno spazio $V$ di dimensione finita. Dimostra la seconda formula della @prop:dual-annihilator-match, $(W_1 \cap W_2)^0 = W_1^0 + W_2^0$. Mostra prima l'inclusione $\supseteq$ e poi confronta le dimensioni.
:::

::: exercise exr:dual-span-criterion {level=3}
Siano $\varphi, \varphi_1, \dots, \varphi_m$ funzionali su uno spazio vettoriale $V$ di dimensione qualsiasi. Dimostra che $\varphi$ è una combinazione di $\varphi_1, \dots, \varphi_m$ esattamente quando $\varphi$ è nullo su $\ker \varphi_1 \cap \dots \cap \ker \varphi_m$. Usa l'applicazione $\Phi \colon V \to F^m$, $\Phi(v) = (\varphi_1(v), \dots, \varphi_m(v))$.
:::

::: exercise exr:dual-erdos-kaplansky {level=4 source=roman2008}
Sia $V$ uno spazio vettoriale di dimensione infinita con una base $B$.

1. Dimostra che la restrizione a $B$ è un isomorfismo da $V^{*}$ allo spazio $F^B$ di tutte le funzioni da $B$ a $F$.
2. Dimostra che $|V| = \max(|F|, \dim V)$ per ogni spazio vettoriale $V$ di dimensione infinita.
3. Sia $B$ numerabile. Per ogni $a$ in $F$ sia $u_a$ la successione $(1, a, a^2, \dots)$ in $F^B$. Dimostra che gli $u_a$ sono linearmente indipendenti e concludi che $\dim V^{*} = |F|^{\aleph_0}$. In particolare $\dim V^{*} > \dim V$.
:::

::: exercise exr:dual-trace-form-field {level=4 source=lang2002}
Sia $K = \mathbb{Q}(\sqrt 2)$, uno spazio vettoriale di dimensione 2 su $\mathbb{Q}$ con base $1, \sqrt 2$. Per $c$ in $K$ sia $\operatorname{Tr}(c)$ la traccia dell'applicazione $\mathbb{Q}$-lineare $x \mapsto cx$ su $K$.

1. Dimostra che $\operatorname{Tr}(a + b\sqrt 2) = 2a$.
2. Dimostra che ogni funzionale $\mathbb{Q}$-lineare su $K$ ha la forma $x \mapsto \operatorname{Tr}(cx)$ per esattamente un $c$ in $K$. Trova $c$ per il funzionale $a + b\sqrt 2 \mapsto b$.
3. Sia $F = \mathbb{F}_2(t)$ e $K = F(s)$ con $s^2 = t$. Dimostra che qui $\operatorname{Tr}$ è nullo su tutto $K$, quindi l'enunciato della parte 2 non vale.
:::
