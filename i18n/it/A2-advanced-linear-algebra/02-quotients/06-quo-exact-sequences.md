---
title: Successioni esatte
source: content/A2-advanced-linear-algebra/02-quotients/06-quo-exact-sequences.md
source_hash: "7a1709fa"
translator: agent
reviewed_by: ""
---

I teoremi di questo capitolo confrontano nuclei e immagini lungo catene di applicazioni. Le successioni esatte sono un modo compatto di scrivere tali catene e riducono le formule di dimensione a un'unica regola.

::: definition def:quo-exact-sequence (Successione esatta)
Una successione di applicazioni lineari
$$ V_0 \xrightarrow{f_1} V_1 \xrightarrow{f_2} V_2 \to \cdots \xrightarrow{f_n} V_n $$
è una **successione esatta** se $\operatorname{im} f_i = \ker f_{i+1}$ per ogni $i$ da 1 a $n - 1$. Una **successione esatta breve** è una successione esatta $0 \to U \xrightarrow{f} V \xrightarrow{g} W \to 0$.
:::

::: lean def:quo-exact-sequence
:::

In una successione esatta breve le applicazioni non etichettate sono applicazioni nulle. L'esattezza in $U$ dice che $\ker f = 0$, quindi $f$ è iniettiva. L'esattezza in $W$ dice che $\operatorname{im} g = W$, quindi $g$ è suriettiva. L'esattezza in $V$ dice che $\operatorname{im} f = \ker g$. Quindi $V$ contiene una copia $f(U)$ di $U$ e, per il @thm:quo-first-isomorphism, il quoziente $V/f(U)$ è una copia di $W$.

::: example ex:quo-ses-quotient (La successione quoziente)
Per ogni sottospazio $W$ di $V$, l'inclusione $i$ di $W$ e l'applicazione quoziente $q$ danno la successione esatta breve
$$ 0 \to W \xrightarrow{i} V \xrightarrow{q} V/W \to 0 . $$
Ogni successione esatta breve ha l'aspetto di questa, a meno degli isomorfismi $U \cong f(U)$ e $W \cong V/f(U)$.
:::

::: example ex:quo-ses-derivative (Derivazione)
Sia $P_n$ lo spazio dei polinomi a coefficienti reali di grado al massimo $n$. La successione $0 \to \mathbb{R} \to P_n \to P_{n-1} \to 0$, con $c \mapsto c$ (il polinomio costante) e $p \mapsto p'$, è esatta. Il nucleo della derivazione è formato dalle costanti e ogni polinomio di grado al massimo $n - 1$ ha una primitiva in $P_n$.
:::

## Le successioni esatte brevi si spezzano

::: proposition prop:quo-split (Le successioni esatte brevi di spazi vettoriali si spezzano)
Sia $0 \to U \xrightarrow{f} V \xrightarrow{g} W \to 0$ una successione esatta. Esiste un'applicazione lineare $s \colon W \to V$ con $g \circ s = \mathrm{id}_W$ e con $V = f(U) \oplus s(W)$. In particolare $V \cong U \times W$.
:::

::: proof
Scegliamo una base $(w_k)$ di $W$ (@thm:fld-basis-exists). Poiché $g$ è suriettiva, scegliamo dei $v_k$ con $g(v_k) = w_k$ e sia $s$ l'applicazione lineare tale che $s(w_k) = v_k$ (@thm:fld-free-on-basis). Allora $g \circ s$ coincide con $\mathrm{id}_W$ su una base, quindi le due applicazioni sono uguali. Ogni $v$ si scrive come $(v - s(g(v))) + s(g(v))$ e il primo addendo sta in $\ker g = f(U)$, quindi $V = f(U) + s(W)$. Se $v$ sta in entrambi, allora $v = s(w)$ e $0 = g(v) = w$, quindi $v = 0$, e la somma è diretta (@def:direct-sum-two).
:::

::: lean prop:quo-split
:::

L'applicazione $s$ è una [sezione]{.idx}. Non è unica: ogni scelta dei $v_k$ ne fornisce una, e i complementi $s(W)$ di $f(U)$ che si ottengono sono tutti i complementi di $f(U)$. È la scelta che il quoziente evita.

::: corollary cor:quo-alternating-sum (Dimensioni in una successione esatta)
Se $0 \to U \to V \to W \to 0$ è esatta e $V$ ha dimensione finita, allora $\dim V = \dim U + \dim W$.
:::

::: proof
Per la @prop:quo-split si ha $V = f(U) \oplus s(W)$, e $f$ e $s$ sono iniettive, quindi le dimensioni si sommano (@thm:dimension-of-sum).
:::

::: lean cor:quo-alternating-sum
:::

La @fig:quo-exact-bars rappresenta il corollario con barre di lunghezze 2, 5 e 3. Per una successione esatta più lunga $0 \to V_1 \to \cdots \to V_n \to 0$ di spazi di dimensione finita la regola diventa $\sum_i (-1)^i \dim V_i = 0$ (@exr:quo-alternating-proof). Il teorema del rango è il caso $0 \to \ker T \to V \to \operatorname{im} T \to 0$.

::: figure fig:quo-exact-bars {fig=a2-quo-exact-bars width=0.85}
Una successione esatta breve $0 \to U \to V \to W \to 0$ con $U = \mathbb{Q}^2$, $V = \mathbb{Q}^5$ e $W = \mathbb{Q}^3$. La barra di $V$ si spezza in $\operatorname{im} f = \ker g$, una copia di $U$, e una parte che $g$ manda su $W$. Quindi $5 = 2 + 3$.
:::

::: pitfall pit:quo-groups-do-not-split (Le successioni esatte di gruppi non si spezzano sempre)
La @prop:quo-split usa le basi, e in generale solo gli spazi vettoriali le hanno. Per i gruppi abeliani, la successione $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$, con $x \mapsto 2x$ e la riduzione modulo 2, è esatta ma non si spezza. Il gruppo $\mathbb{Z}/4$ ha un elemento di ordine 4, mentre $\mathbb{Z}/2 \times \mathbb{Z}/2$ non ne ha nessuno. I volumi di algebra torneranno su questo punto.
:::

::: check chk:quo-exact-sequences
1. La successione $0 \to \mathbb{R} \to \mathbb{R}^2 \to \mathbb{R} \to 0$, con $x \mapsto (x, x)$ e $(x, y) \mapsto x - y$, è esatta?
2. Indica due sezioni diverse $s$ dell'applicazione $g(x, y) = x - y$ della domanda 1.
:::
