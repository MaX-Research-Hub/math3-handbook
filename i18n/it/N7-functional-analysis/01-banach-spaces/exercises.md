---
title: Esercizi
source: content/N7-functional-analysis/01-banach-spaces/exercises.md
source_hash: "5721ea42"
translator: agent
reviewed_by: ""
---

::: exercise exr:bsp-harmonic {level=1}
Sia $x = (1, \frac12, \frac13, \ldots)$. Calcola $\lVert x \rVert_2$ e $\lVert x \rVert_\infty$. Spiega perché $x \notin \ell^1$. Per quali $p$ si ha $x \in \ell^p$?
:::

::: exercise exr:bsp-pnorm-limit {level=1}
Usa le disuguaglianze $1 \le s \le n$ dell'@alg:bsp-pnorm per dimostrare che $\lVert x \rVert_\infty \le \lVert x \rVert_p \le n^{1/p} \lVert x \rVert_\infty$ per $x \in \mathbb{R}^n$. Deduci che $\lVert x \rVert_p \to \lVert x \rVert_\infty$ per $p \to \infty$. Calcola $\lVert (3, 4) \rVert_p$ per $p = 1, 2, 4$.
:::

::: exercise exr:bsp-faber-parabola {level=1}
Calcola i coefficienti di Faber-Schauder di $f(x) = x (1 - x)$ nei livelli $0$ e $1$, e i valori $f(0)$ e $f(1) - f(0)$. Indovina i coefficienti al livello $j$.
:::

::: exercise exr:bsp-quotient-axis {level=1}
Nel piano con la norma del massimo, sia $M$ il primo asse. Trova la norma quoziente della classe di $(1, 2)$. Fai lo stesso con la norma $\lVert \cdot \rVert_1$.
:::

::: exercise exr:bsp-l1-dense-l2 {level=2}
Dimostra che $\ell^1$ è un sottospazio denso di $\ell^2$ che non è chiuso. Deduci che $\lVert \cdot \rVert_1$ e $\lVert \cdot \rVert_2$ non sono norme equivalenti su $\ell^1$. Dai successioni $x$ con $\lVert x \rVert_1 / \lVert x \rVert_2$ grande a piacere.
:::

::: exercise exr:bsp-c1-norm {level=2}
Su $C^1[0, 1]$ poni $N(f) = |f(0)| + \lVert f' \rVert_\infty$.

1. Dimostra che $N$ è una norma, equivalente alla norma $\lVert \cdot \rVert_{C^1}$ della @prop:nsp-derivative-limit.
2. Dai a $\mathbb{R} \times C[0, 1]$ la norma $|a| + \lVert g \rVert_\infty$. Dimostra che l'applicazione $f \mapsto (f(0), f')$ è un isomorfismo isometrico di $C^1[0, 1]$ munito della norma $N$ su questo spazio. Deduci di nuovo che $C^1[0, 1]$ è completo.
:::

::: exercise exr:bsp-basis-c {level=2}
Dimostra che $\mathbf{1} = (1, 1, \ldots)$ seguito da $e_1, e_2, \ldots$ è una base di Schauder di $c$. Calcola i coefficienti di $x \in c$.
:::

::: exercise exr:bsp-c-c0-norms {level=2}
Sia $T \colon c \to c_0$ l'isomorfismo nella dimostrazione della @prop:bsp-c-c0.

1. Per $a > 0$ poni $T_a x = (a L, x_1 - L, x_2 - L, \ldots)$, con $L = \lim x_n$, così che $T_1 = T$. Dimostra che $T_a$ è un isomorfismo di $c$ su $c_0$ con $\lVert T_a \rVert = \max(a, 2)$ e $\lVert T_a^{-1} \rVert = 1 + 1/a$.
2. Dimostra che $\lVert T_a \rVert \, \lVert T_a^{-1} \rVert \ge 3$, con uguaglianza per $a = 2$. Deduci che $d(c, c_0) \le 3$.
3. Sia $S$ un isomorfismo qualsiasi di $c$ su $c_0$. Dimostra che $\lVert S \rVert \, \lVert S^{-1} \rVert > 1$.
:::

::: exercise exr:bsp-dist-c0 {level=2}
Dimostra che la distanza in $\ell^\infty$ da $x$ a $c_0$ è $\limsup_n |x_n|$. Quindi questa è la norma quoziente di $[x]$ in $\ell^\infty / c_0$.
:::

::: exercise exr:bsp-quotient-open {level=2}
Sia $M$ un sottospazio chiuso di uno spazio normato $X$. Dimostra che l'applicazione quoziente $\pi$ manda la palla unitaria aperta di $X$ sulla palla unitaria aperta di $X/M$. Deduci che $\pi$ manda insiemi aperti in insiemi aperti.
:::

::: exercise exr:bsp-completion-proof {level=3}
Dimostra il @thm:bsp-completion.

1. Sulle classi di successioni di Cauchy di $X$, mostra che le somme, i multipli e la norma $\lim \lVert x_n \rVert$ non dipendono dal rappresentante scelto in una classe.
2. Dimostra che $\widehat{X}$ è uno spazio normato, completo per il @thm:cmpl-completion-exists, e che $\iota x$, la classe della successione costante, conserva la norma.
3. Dimostra che l'applicazione $\varphi$ del @thm:cmpl-completion-exists è lineare.
:::

::: exercise exr:bsp-quotient-proof {level=3}
Dimostra il @thm:bsp-quotient-banach. Completa i passaggi dopo l'enunciato: la scelta degli $x_k$, la convergenza di $\sum x_k$, e la somma $\sum \xi_k = \pi x$.
:::

::: exercise exr:bsp-faber-rates {level=3}
Sia $f \in C[0, 1]$ e siano $a_{j,k}$ i suoi coefficienti di Faber-Schauder.

1. Se $|f(s) - f(t)| \le L |s - t|$ per ogni $s, t$, dimostra che $|a_{j,k}| \le L 2^{-j-1}$ e $\lVert f - L_n f \rVert_\infty \le L 2^{-n-1}$.
2. Se $f$ ha derivata seconda continua, dimostra che $\lVert f - L_n f \rVert_\infty \le \lVert f'' \rVert_\infty 4^{-n} / 8$, con uguaglianza per $f(x) = x^2$.
:::

::: exercise exr:bsp-l1-nearest {level=3}
Nel piano con $\lVert \cdot \rVert_1$, trova tutti i punti della retta per $(1, 1)$ più vicini a $(1, 0)$. Spiega perché ce ne sono molti e perché il @thm:bsp-nearest-point non si applica. Trova i punti più vicini con $\lVert \cdot \rVert_2$ e $\lVert \cdot \rVert_\infty$.
:::

::: exercise exr:bsp-banach-1922 {level=4 source=banach1922}
La tesi di Banach [@banach1922] prende come assiomi le regole di uno spazio vettoriale reale, una norma e la completezza. Studia poi le operazioni additive e continue. Siano $X$ e $Y$ spazi normati e $F \colon X \to Y$ con $F(x + y) = F(x) + F(y)$ per ogni $x, y$.

1. Dimostra che $F(r x) = r F(x)$ per ogni $r$ razionale.
2. Se $\lVert F(x) \rVert \le B$ per $\lVert x \rVert \le 1$, dimostra che $F$ è continua.
3. Se $F$ è continua, dimostra che $F$ è lineare. Deduci che un'applicazione additiva limitata sulla palla unitaria è un'applicazione lineare limitata.
:::

::: exercise exr:bsp-clarkson-1936 {level=4 source=clarkson1936}
Clarkson [@clarkson1936] definì gli spazi uniformemente convessi e dimostrò che $L^p$ lo è per $1 < p < \infty$. Questo esercizio mostra che la condizione è più forte della convessità stretta.

1. Dimostra che uno spazio normato strettamente convesso di dimensione finita è uniformemente convesso.
2. Su $\ell^1$ poni $N(x) = \lVert x \rVert_1 + \lVert x \rVert_2$. Dimostra che $N$ è una norma equivalente a $\lVert \cdot \rVert_1$ e che è strettamente convessa.
3. Dimostra che $\ell^1$ con $N$ non è uniformemente convesso. Usa $x = \frac1n (e_1 + \dots + e_n)$ e $y = \frac1n (e_{n+1} + \dots + e_{2n})$.
:::

::: exercise exr:bsp-compute {level=2 compute=true}
Con il pacchetto dell'@alg:bsp-faber, calcola i coefficienti di Faber-Schauder di $x^2$ e di $e^x$ fino al livello $12$. Per ogni livello $n \le 12$, calcola $\lVert f - L_n f \rVert_\infty$ e il rapporto tra gli errori di due livelli successivi. Confronta con l'@exr:bsp-faber-rates.
:::

::: exercise exr:bsp-lean {level=2 lean=true}
In Lean con Mathlib, poni `p : ℝ≥0∞` con `[Fact (1 ≤ p)]`. Dimostra `CompleteSpace (lp (fun _ : ℕ => ℝ) p)`, il caso delle successioni reali nel @thm:bsp-ellp-complete.
:::
