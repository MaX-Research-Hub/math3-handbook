---
title: Sottospazi invarianti
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/03-inv-invariant.md
source_hash: "dd291c40"
translator: agent
reviewed_by: ""
---

D'ora in poi, $T$ è un operatore su $V$: un'applicazione lineare da $V$ a $V$. Un autovettore genera una retta che $T$ manda in sé stessa. Questa sezione studia tutti i sottospazi con questa proprietà.

::: definition def:inv-invariant-subspace (Sottospazio invariante)
Un sottospazio $U$ di $V$ è un **sottospazio invariante** di $T$, oppure è invariante rispetto a $T$, quando $Tu$ appartiene a $U$ per ogni $u$ in $U$.
:::

::: lean def:inv-invariant-subspace
:::

::: example ex:inv-first-invariant (Primi esempi)
1. I sottospazi $\{0\}$ e $V$ sono invarianti rispetto a ogni operatore.
2. Il nucleo $\ker T$ è invariante: per $u$ in $\ker T$, $Tu = 0$ appartiene a $\ker T$.
3. L'immagine $\operatorname{im} T$ è invariante: ogni $Tu$ appartiene a $\operatorname{im} T$, qualunque sia $u$.
4. Ogni autospazio $E_\lambda$ è invariante: per $u$ in $E_\lambda$, $Tu = \lambda u$ appartiene a $E_\lambda$.
5. Nell'esempio iniziale, il piano $z = 0$ è invariante rispetto ad $A$, mentre la retta di $e_3$ non lo è.
:::

Per dimostrare che un sottospazio $U = \operatorname{span}(u_1, \dots, u_m)$ è invariante, basta mostrare che ogni $Tu_i$ appartiene a $U$. Allora $T(c_1 u_1 + \dots + c_m u_m) = c_1 Tu_1 + \dots + c_m Tu_m$ appartiene a $U$.

::: proposition prop:inv-eigen-line (Rette invarianti)
Sia $v \neq 0$. La retta $\operatorname{span}(v)$ è invariante rispetto a $T$ esattamente quando $v$ è un autovettore di $T$.
:::

::: proof
La retta è invariante esattamente quando $Tv$ appartiene a $\operatorname{span}(v)$, cioè quando $Tv = \lambda v$ per uno scalare $\lambda$.
:::

::: lean prop:inv-eigen-line
:::

Un vettore $v$ che non è un autovettore lascia la sua retta. Ogni sottospazio invariante che contiene $v$ contiene allora anche $Tv$, poi $T^2 v$, e così via. La proposizione seguente determina il più piccolo sottospazio con questa proprietà.

::: proposition prop:inv-smallest-invariant (Il sottospazio invariante di un vettore) {lean="none: this library has not stated it yet: the proof needs the first index d of a linear dependence among the vectors T to the j of v"}
Sia $V$ di dimensione finita, sia $v \neq 0$ e sia $d$ il primo indice per cui $T^d v$ appartiene a $\operatorname{span}(v, Tv, \dots, T^{d-1} v)$. Allora $U = \operatorname{span}(v, Tv, \dots, T^{d-1} v)$ è invariante rispetto a $T$, ha dimensione $d$ ed è contenuto in ogni sottospazio invariante di $T$ che contiene $v$.
:::

::: proof
L'indice $d$ esiste, perché $V$ non ha liste indipendenti più lunghe di $\dim V$. Per la scelta di $d$, i vettori $v, \dots, T^{d-1} v$ sono linearmente indipendenti (A1, la @prop:add-vector), quindi $\dim U = d$. L'operatore $T$ manda $T^i v$ in $T^{i+1} v$. Per $i < d - 1$ questo è uno dei vettori che generano $U$, e per $i = d - 1$ appartiene a $U$ per la scelta di $d$. Quindi $U$ è invariante. Se $W$ è invariante e contiene $v$, allora per induzione contiene ogni $T^i v$, e quindi contiene $U$.
:::

Il Capitolo 7 chiama $U$ il sottospazio ciclico di $v$ e costruisce la forma canonica razionale a partire da tali sottospazi. Per un autovettore, $d = 1$ e $U$ è la sua retta.

::: definition def:inv-restriction (Restrizione)
Sia $U$ invariante rispetto a $T$. La **restrizione** di $T$ a $U$ è l'operatore $T|_U \colon U \to U$ dato da $T|_U(u) = Tu$.
:::

::: lean def:inv-restriction
:::

La restrizione è lineare perché lo è $T$, ed è un operatore su $U$ perché $U$ è invariante. I suoi autovettori sono gli autovettori di $T$ che stanno in $U$. Nell'esempio iniziale, la restrizione di $A$ al piano $z = 0$ ha matrice $\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$ nella base $e_1, e_2$.

::: example ex:inv-rotations (Rotazioni)
1. Sia $R$ la rotazione di $\mathbb{R}^2$ di un angolo $\theta$ che non è multiplo di $\pi$. Sposta ogni vettore non nullo dalla sua retta, quindi non ha autovettori né rette invarianti. I suoi unici sottospazi invarianti sono $\{0\}$ e $\mathbb{R}^2$.
2. Sia $R$ una rotazione di $\mathbb{R}^3$ di un angolo $\theta$ di questo tipo attorno alla retta $L$ per un versore $a$. Allora $L$ è invariante e $R|_L$ è l'identità. Il piano $L^\perp$ è invariante, perché $R$ mantiene gli angoli retti rispetto ad $a$, e $R|_{L^\perp}$ è la rotazione del piano di angolo $\theta$. La @fig:inv-rotation-invariant mostra entrambi. Questi due sono gli unici sottospazi invarianti a parte $\{0\}$ e $\mathbb{R}^3$ (@exr:inv-rotation).
:::

::: figure fig:inv-rotation-invariant {fig=a2-inv-rotation-invariant width=0.6}
Una rotazione di $\mathbb{R}^3$ attorno all'asse $L$. Ogni vettore di $L$ resta fisso, e il piano $L^\perp$ ruota in sé stesso: $x$ va in $Rx$, nello stesso piano.
:::

::: example ex:inv-derivative (La derivata)
Sia $D$ la derivata sullo spazio $\mathcal{P}_n$ dei polinomi di grado al massimo $n$. La derivata di un polinomio di grado al massimo $k$ ha grado al massimo $k - 1$. Quindi ogni $\mathcal{P}_k$ con $k \leq n$ è invariante rispetto a $D$, e questi spazi formano una catena $\mathcal{P}_0 \subset \mathcal{P}_1 \subset \dots \subset \mathcal{P}_n$. Per l'@exr:inv-derivative, questi spazi e $\{0\}$ sono tutti i sottospazi invarianti. Per $v = x^n$, il sottospazio della @prop:inv-smallest-invariant è tutto $\mathcal{P}_n$, con $d = n + 1$.
:::

::: example ex:inv-shift (Lo shift)
Sia $S$ lo shift $S(x_1, x_2, \dots, x_n) = (0, x_1, \dots, x_{n-1})$ su $F^n$. I vettori le cui prime $j$ componenti sono $0$ formano un sottospazio invariante, per $j = 0, \dots, n$: lo shift sposta gli zeri verso destra e ne aggiunge uno. L'unico autovalore è $0$, e gli unici autovettori sono i multipli di $e_n$.
:::

::: proposition prop:inv-sum-intersection (Somme e intersezioni)
Se $U$ e $W$ sono invarianti rispetto a $T$, allora $U + W$ e $U \cap W$ sono invarianti rispetto a $T$. Ogni sottospazio invariante rispetto a $T$ è invariante anche rispetto a $T - \lambda I$ per ogni scalare $\lambda$, e rispetto a $T^2$.
:::

::: proof
$T(u + w) = Tu + Tw$ appartiene a $U + W$. Se $v$ appartiene sia a $U$ sia a $W$, allora $Tv$ appartiene a entrambi. Per $u$ in $U$, $(T - \lambda I)u = Tu - \lambda u$ appartiene a $U$, e $T^2 u = T(Tu)$ appartiene a $U$.
:::

::: lean prop:inv-sum-intersection
:::

::: pitfall pit:inv-not-fixed (Invariante non significa fisso)
Un sottospazio invariante va in sé stesso nel suo insieme, ma i suoi vettori possono spostarsi. La rotazione dell'@ex:inv-rotations mantiene il piano $L^\perp$ e non fissa alcun vettore non nullo di esso. Inoltre non è detto che $T$ mandi $U$ su tutto $U$: l'operatore nullo mantiene ogni sottospazio e lo manda in $\{0\}$.
:::

::: check chk:inv-invariant
La retta per $(1, 1)$ è invariante rispetto a $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$? Rispetto a $\begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}$?
:::
