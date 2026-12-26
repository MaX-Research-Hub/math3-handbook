---
title: Esercizi
source: content/N3-real-analysis/14-stone-weierstrass/exercises.md
source_hash: "739a84db"
translator: agent
reviewed_by: ""
---

::: exercise exr:sw-separate {level=1}
Decidi se ogni insieme è un'algebra di funzioni, se separa i punti e se si annulla in qualche punto.

1. I polinomi in $x^2$ su $[-1, 2]$.
2. I polinomi in $\sin x$, con il termine costante, su $[0, \pi]$ e su $[-\frac\pi2, \frac\pi2]$.
3. Le funzioni $f \in C[0, 1]$ con $f(\frac12) = 0$.
4. Le funzioni $f(x, y) = g(x)$ sul quadrato $[0, 1]^2$, con $g \in C[0, 1]$.
:::

::: exercise exr:sw-chebyshev-small {level=1}
1. Calcola $T_4$ e $T_5$ con l'@eq:sw-chebyshev-recurrence, e determina gli zeri e gli estremi di $T_4$.
2. Dimostra che $T_m(T_n(x)) = T_{mn}(x)$ per $x \in [-1, 1]$.
3. Dimostra che $T_n(1) = 1$ e $T_n(-x) = (-1)^n T_n(x)$.
:::

::: exercise exr:sw-square-root-line {level=1}
1. Trova la migliore approssimazione di grado $0$ di $\sqrt x$ su $[0, 1]$.
2. Dimostra che la migliore approssimazione di grado $1$ di $\sqrt x$ su $[0, 1]$ è $x + \frac18$, con errore $\frac18$. Indica i tre punti di equioscillazione.
:::

::: exercise exr:sw-even {level=2}
1. Dimostra che i polinomi pari sono densi in $C[0, 1]$ ma non in $C[-1, 1]$.
2. Dimostra che la loro chiusura in $C[-1, 1]$ è l'insieme delle funzioni pari in $C[-1, 1]$.
3. Quali funzioni approssima l'algebra generata da $x^3$ su $[-1, 1]$? E l'algebra generata da $x^3$ e $1$?
:::

::: exercise exr:sw-landau-constants {level=2}
Sia $I_n = \int_{-1}^{1} (1 - t^2)^n \, dt$, così che $c_n = 1/I_n$ nell'@eq:sw-landau.

1. Integra per parti per mostrare che $I_n = \frac{2n}{2n + 1} I_{n-1}$, e deduci che $I_n = \dfrac{2 \cdot 4^n (n!)^2}{(2n + 1)!}$.
2. Calcola $c_1$, $c_2$ e $c_3$, e verifica che $c_n < \sqrt n$.
3. Calcola il polinomio di Landau $P_1$ del @thm:sw-weierstrass per $f(x) = \sin \pi x$.
:::

::: exercise exr:sw-exponentials {level=2}
Usa lo spazio $C[0, \infty]$ e la sostituzione $t = e^{-x}$ della @sec:sw-applications.

1. Dimostra che le somme $\sum_{k=1}^{n} c_k e^{-kx}$ sono dense nel sottospazio delle funzioni $f \in C[0, \infty]$ con $f(\infty) = 0$.
2. Sia $f \in C[0, \infty]$ con $\int_0^\infty f(x) e^{-kx} \, dx = 0$ per ogni $k \ge 1$. Dimostra che $f = 0$.
3. La funzione $\sin x$ è limite uniforme su $[0, \infty)$ di somme $\sum_{k=0}^{n} c_k e^{-kx}$?
:::

::: exercise exr:sw-vanishing-point {level=2}
Sia $A$ una sottoalgebra di $C(K)$ che separa i punti, e supponi che tutte le funzioni di $A$ si annullino in un punto $x_0$, e che per ogni $x \ne x_0$ esista un $f \in A$ con $f(x) \ne 0$.

1. Dimostra che $A + \mathbb{R} = \{ f + c : f \in A, \ c \in \mathbb{R} \}$ è un'algebra che soddisfa le condizioni del @thm:sw-stone-weierstrass.
2. Deduci che la chiusura di $A$ è $\{ f \in C(K) : f(x_0) = 0 \}$.
3. Applica il risultato ai polinomi senza termine costante su $[0, 1]$.
:::

::: exercise exr:sw-cosines {level=2}
1. Dimostra che $\cos k\theta = T_k(\cos\theta)$.
2. Dimostra in due modi che ogni $f \in C[0, \pi]$ è limite uniforme di somme $\sum_{k=0}^{n} a_k \cos k\theta$: con il @thm:sw-stone-weierstrass, e con il punto 1 e il teorema di Weierstrass su $[-1, 1]$.
3. Le somme $\sum_{k=1}^{n} b_k \sin k\theta$ sono dense in $C[0, \pi]$?
:::

::: exercise exr:sw-abs-best {level=2}
1. Dimostra che $x^2 + \frac18$ è la migliore approssimazione di grado $2$ di $|x|$ su $[-1, 1]$. Indica i punti di equioscillazione.
2. Dimostra che è anche la migliore approssimazione di grado $3$.
3. Dimostra che per una funzione pari $f$ su $[-1, 1]$ la migliore approssimazione di grado $n$ è pari. Usa l'@exr:sw-unique.
:::

::: exercise exr:sw-abs-weierstrass {level=2}
Dai una seconda dimostrazione della @prop:sw-square-root a partire dal teorema di Weierstrass. Scegli i polinomi $q_n$ con $\lVert |t| - q_n \rVert_{[-1, 1]} \to 0$, sostituisci $q_n$ con $q_n - q_n(0)$ e usa $q_n(f/M)$ con $M = \lVert f \rVert_\infty$. Perché è necessario il passaggio a $q_n - q_n(0)$?
:::

::: exercise exr:sw-injective {level=3}
Sia $K$ uno spazio metrico compatto, e sia $g \colon K \to \mathbb{R}^n$ continua e iniettiva, con componenti $g_1, \dots, g_n$.

1. Dimostra che i polinomi in $g_1, \dots, g_n$ sono densi in $C(K)$.
2. Dimostra che $g(K)$ è compatto, e che ogni $f \in C(K)$ ha la forma $F \circ g$ con $F \in C(g(K))$. Deduci il punto 1 dal @cor:sw-several-variables.
3. Dimostra che ogni $f \in C(K)$ è limite uniforme di polinomi in una sola funzione $g_1$ quando $g_1$ è iniettiva. Trova una funzione di questo tipo sulla circonferenza unitaria, oppure mostra che non esiste.
:::

::: exercise exr:sw-products {level=3}
Siano $K$ e $L$ spazi metrici compatti.

1. Dimostra che le somme $\sum_{j=1}^{m} f_j(x) g_j(y)$ con $f_j \in C(K)$ e $g_j \in C(L)$ sono dense in $C(K \times L)$, completando i dettagli della @sec:sw-applications.
2. Sia $F$ continua su $[a, b] \times [c, d]$. Dimostra che
$$ \int_a^b \Big( \int_c^d F(x, y) \, dy \Big) dx = \int_c^d \Big( \int_a^b F(x, y) \, dx \Big) dy . $$
Verifica prima il caso $F(x, y) = f(x) g(y)$, e poi passa al limite. Mostra anche che entrambi gli integrali interni sono funzioni continue.
:::

::: exercise exr:sw-unique {level=3}
Sia $f \in C[a, b]$ e $n \ge 0$.

1. Dimostra che le migliori approssimazioni di grado $n$ di $f$ formano un insieme convesso.
2. Siano $p$ e $q$ due migliori approssimazioni, e sia $r = \frac12 (p + q)$. Applica il @thm:sw-equioscillation a $r$, e mostra che $p$ e $q$ coincidono in $n + 2$ punti. Deduci che la migliore approssimazione è unica.
3. Dimostra che l'applicazione $f \mapsto p^*$ che associa a $f$ la sua migliore approssimazione non è lineare. Usa $f = |x|$ e $f = x$ su $[-1, 1]$ con $n = 0$.
:::

::: exercise exr:sw-muntz {level=4 source=muntz1914}
Siano $0 < \lambda_1 < \lambda_2 < \dots$ con $\lambda_k \to \infty$. Il teorema di Müntz afferma che il sottospazio generato da $1, x^{\lambda_1}, x^{\lambda_2}, \dots$ è denso in $C[0, 1]$ esattamente quando $\sum_k 1/\lambda_k = \infty$. Questo esercizio dimostra che la condizione è sufficiente. Dai per nota la seguente formula della teoria dei determinanti di Gram. Per $m \ge 0$ diverso da tutti i $\lambda_k$, la distanza $D_n$ nella norma $\big( \int_0^1 h^2 \big)^{1/2}$ da $x^m$ al sottospazio generato da $x^{\lambda_1}, \dots, x^{\lambda_n}$ è
$$ D_n = \frac{1}{\sqrt{2m + 1}} \prod_{k=1}^{n} \frac{|\lambda_k - m|}{\lambda_k + m + 1} . $$

1. Dimostra che $D_n \to 0$ quando $\sum_k 1/\lambda_k = \infty$. Usa $\ln(1 - u) \le -u$.
2. Sia $\lambda_k > 1$ per ogni $k$, e sia $h(x) = x^m - \sum_k a_k x^{\lambda_k}$ con $m \ge 1$. Scrivi $h(x) = \int_0^x h'(t) \, dt$ e usa la disuguaglianza $\big( \int_0^1 |u| \big)^2 \le \int_0^1 u^2$ per mostrare che $\lVert h \rVert_\infty \le \big( \int_0^1 h'^2 \big)^{1/2}$.
3. Applica il punto 1 agli esponenti $\lambda_k - 1$ e $m - 1$, e deduci con il punto 2 che ogni $x^m$ è limite uniforme di somme $\sum_k a_k x^{\lambda_k}$. Concludi con il teorema di Weierstrass.
:::

::: exercise exr:sw-c0 {level=4}
Sia $C_0(\mathbb{R})$ lo spazio delle funzioni continue $f$ su $\mathbb{R}$ con $f(x) \to 0$ per $x \to \pm\infty$, munito della norma $\sup |f|$. Sia $A$ l'insieme delle somme $\sum_{k=1}^{n} p_k(x) e^{-k x^2}$ con polinomi $p_k$.

1. Dimostra che $A$ è un'algebra in $C_0(\mathbb{R})$.
2. L'applicazione $\phi(x) = \big( \frac{1 - x^2}{1 + x^2}, \frac{2x}{1 + x^2} \big)$ manda $\mathbb{R}$ sulla circonferenza unitaria $S$ privata del punto $s_0 = (-1, 0)$. Dimostra che ogni $f \in C_0(\mathbb{R})$ definisce una funzione continua $F$ su $S$ con $F \circ \phi = f$ e $F(s_0) = 0$.
3. Usa l'@exr:sw-vanishing-point per dimostrare che $A$ è densa in $C_0(\mathbb{R})$.
:::

::: exercise exr:sw-heat {level=4 source=weierstrass1885}
Questa è la dimostrazione originale di Weierstrass. Sia $f$ continua su $\mathbb{R}$ e nulla fuori da $[0, 1]$, e per $s > 0$ sia
$$ W_s f(x) = \frac{1}{\sqrt{\pi s}} \int_{-\infty}^{\infty} f(t) \, e^{-(x - t)^2 / s} \, dt . $$
Dai per noto che $\int_{-\infty}^{\infty} e^{-u^2} \, du = \sqrt\pi$.

1. Dimostra che $W_s f \to f$ uniformemente su $\mathbb{R}$ per $s \to 0$. Segui la dimostrazione del @thm:sw-weierstrass.
2. Fissa $s$. La serie di potenze di $e^{-u}$ converge uniformemente per $0 \le u \le 1/s$. Sostituisci $e^{-(x - t)^2 / s}$ con una somma parziale, e mostra che $W_s f$ è limite uniforme di polinomi su $[0, 1]$.
3. Deduci il teorema di Weierstrass.
:::

::: exercise exr:sw-remez-compute {level=2 compute=true}
Usa il programma dell'@alg:sw-remez.

1. Riproduci la tabella della @sec:sw-chebyshev. Confronta $E_n(e^x)$ con $1/\big(2^n (n + 1)!\big)$, la norma del termine $x^{n+1}/(n + 1)!$ della serie di $e^x$ dopo la sottrazione della sua migliore approssimazione.
2. Esegui il programma per $|x|$ con $n = 2$ e $n = 3$, e confronta con l'@exr:sw-abs-best.
3. Esegui il programma per $|x|$ con $n = 4$. Spiega perché le equazioni del passo 3 danno $E = 0$ per il riferimento iniziale, e perché il programma si ferma. Prova poi con $n = 5$.
:::

::: exercise exr:sw-lean {level=2 lean=true}
In Mathlib, `polynomialFunctions s` è la sottoalgebra delle funzioni continue su un insieme `s` data dai polinomi. Enuncia e dimostra in Lean:

1. esiste un polinomio $p$ tale che $|p(x) - |x|| < \frac1{100}$ per ogni $x \in [-1, 1]$;
2. la chiusura di `polynomialFunctions (Set.Icc (0 : ℝ) 1)` è l'intero spazio.

Usa `exists_polynomial_near_of_continuousOn` per il punto 1. Per il punto 2, usa `ContinuousMap.subalgebra_topologicalClosure_eq_top_of_separatesPoints` e `polynomialFunctions_separatesPoints`, come nel @thm:sw-stone-weierstrass.
:::

::: lean exr:sw-lean
:::
