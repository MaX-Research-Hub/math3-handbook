---
title: Esercizi
source: content/N7-functional-analysis/04-hahn-banach/exercises.md
source_hash: "3d295c30"
translator: agent
reviewed_by: ""
---

::: exercise exr:hahn-extensions-r3 {level=1}
In $\mathbb{R}^3$ sia $M$ la retta per $(1, 1, 0)$ e sia $f(t, t, 0) = t$. Trova $\lVert f \rVert$ e tutte le estensioni di $f$ a $\mathbb{R}^3$ con la stessa norma, prima per $\lVert \cdot \rVert_1$ e poi per $\lVert \cdot \rVert_2$. Per $\lVert \cdot \rVert_1$, trova l'intervallo della @prop:hahn-one-step con $x_0 = (0, 0, 1)$ e confronta.
:::

::: exercise exr:hahn-gauge-square {level=1}
Dimostra che il funzionale di Minkowski del quadrato $[-1, 1]^2$ è $\lVert \cdot \rVert_\infty$. Poi trova il funzionale di Minkowski della scatola $[-1, 2] \times [-3, 1]$ e i suoi valori in $(4, 0)$, $(-1, -1)$ e $(1, 2)$. È una seminorma?
:::

::: exercise exr:hahn-banach-limit-alternating {level=1}
Sia $L$ un limite di Banach. Dimostra che $L(x) = \frac12$ per $x = (1, 0, 1, 0, \ldots)$ e che $L(y) = 0$ per $y_k = (-1)^k$. Usa solo le tre proprietà della @def:hahn-banach-limit.
:::

::: exercise exr:hahn-sublinear-check {level=1}
Quali di queste applicazioni su $\ell^\infty$ sono sublineari? Dai una dimostrazione o un controesempio per ciascuna.

1. $p(x) = \sup_k x_k$.
2. $p(x) = \inf_k x_k$.
3. $p(x) = \limsup_k |x_k| + x_1$.
4. $p(x) = |x_1| - |x_2|$.
5. $p(x) = \sum_k 2^{-k} |x_k|$.
:::

::: exercise exr:hahn-complex-real {level=2}
1. Considera $\mathbb{C}$ come spazio vettoriale complesso e sia $f(z) = (2 + i) z$. Scrivi $u = \operatorname{Re} f$ come funzionale reale di $(x, y)$, dove $z = x + i y$, e verifica che $f(z) = u(z) - i u(i z)$.
2. Sia $X$ uno spazio normato complesso e $f$ un funzionale lineare complesso limitato su $X$. Dimostra che $\lVert f \rVert = \lVert \operatorname{Re} f \rVert$. Verifica questo per il punto 1, con la norma $|z|$.
3. Enuncia e dimostra il @thm:hahn-norming per spazi normati complessi.
:::

::: exercise exr:hahn-dual-separable-apps {level=2}
1. Dimostra che $(\ell^\infty)^*$ non è separabile.
2. Per $t \in [0, 1]$ sia $\delta_t(u) = u(t)$ su $C[0, 1]$. Dimostra che $\lVert \delta_s - \delta_t \rVert = 2$ per $s \ne t$ e deduci che $C[0, 1]^*$ non è separabile, mentre $C[0, 1]$ è separabile.
3. Dimostra che l'immersione canonica di $\ell^1$ nel suo biduale non è suriettiva.
:::

::: exercise exr:hahn-distance-plane {level=2}
1. Sia $X$ uno spazio normato e $f \in X^*$ con $f \ne 0$. Dimostra che $\operatorname{dist}(x_0, \ker f) = |f(x_0)|/\lVert f \rVert$ per ogni $x_0 \in X$. Usa la @prop:hahn-distance e l'annullatore di $\ker f$.
2. In $\mathbb{R}^2$ sia $f(x, y) = x + 2 y$ e $x_0 = (3, 1)$. Trova la distanza da $x_0$ alla retta $x + 2 y = 0$ per $\lVert \cdot \rVert_1$, $\lVert \cdot \rVert_2$ e $\lVert \cdot \rVert_\infty$.
3. Per ciascuna delle tre norme, trova un punto più vicino sulla retta.
:::

::: exercise exr:hahn-banach-limit-periodic {level=2}
1. Sia $x = (0, 1, 2, 0, 1, 2, \ldots)$. Dimostra che $L(x) = 1$ per ogni limite di Banach $L$.
2. Sia $x$ periodica di periodo $n$, cioè $x_{k+n} = x_k$ per ogni $k$. Dimostra che ogni limite di Banach dà la media $(x_1 + \dots + x_n)/n$.
3. Sia $L$ un limite di Banach. Dimostra che $L(x y) = L(x) L(y)$ non vale per certi $x, y \in \ell^\infty$, quindi $L$ non è moltiplicativo.
:::

::: exercise exr:hahn-unique-strictly-convex {level=2}
1. Sia $X$ uno spazio normato il cui duale $X^*$ è strettamente convesso (@def:bsp-uniformly-convex). Dimostra che ogni funzionale limitato su un sottospazio di $X$ ha esattamente un'estensione a $X$ con la stessa norma.
2. Deduci che l'estensione è unica in $\ell^p$ per $1 < p < \infty$. Usa la @prop:bsp-clarkson.
3. In $\ell^1$, sia $M$ la retta per $e_1$ e sia $f(t e_1) = t$. Trova tutte le estensioni di $f$ con la stessa norma.
:::

::: exercise exr:hahn-projection-norm {level=2}
1. Sia $x_0 \ne 0$ in uno spazio normato $X$. Dimostra che esiste una proiezione $P$ di $X$ sulla retta $\mathbb{R} x_0$ con $\lVert P \rVert = 1$.
2. In $C[0, 1]$ con la norma del sup, sia $x_0(t) = t$. Trova una proiezione di norma $1$ su $\mathbb{R} x_0$.
3. Dimostra che $P u = 2 \big( \int_0^1 u \big) x_0$ è anch'essa una proiezione su $\mathbb{R} x_0$ e trova la sua norma.
:::

::: exercise exr:hahn-compute {level=2 compute=true}
Usa il pacchetto dell'@alg:hahn-gauge, dell'@alg:hahn-one-step e dell'@alg:hahn-separate.

1. Calcola il funzionale di Minkowski del pentagono con vertici $(2, 0)$, $(1, 2)$, $(-1, 1)$, $(-1, -1)$ e $(1, -2)$ nei punti $(3, 3)$, $(-2, 0)$, $(1, 1)$ e $(0, -3)$. Verifica un valore a mano.
2. In $\mathbb{R}^3$ con $\lVert \cdot \rVert_\infty$, sia $f(t, t, 0) = t$ sulla retta per $(1, 1, 0)$. Calcola l'intervallo di un passo per $x_0 = (0, 0, 1)$ e per $x_0 = (1, 0, 0)$ e trova tutte le estensioni di $f$ con la stessa norma.
3. Sia $P = \{ (0, 0), (3, 0), (0, 3), (2, 2) \}$ e $Q = \{ (4, 3), (5, 1), (6, 4), (3, 5) \}$. Trova una retta che separa strettamente i due inviluppi convessi e la distanza tra i due inviluppi. Poi aggiungi il punto $(2, 1)$ a $Q$ e spiega la risposta del programma.
:::

::: exercise exr:hahn-lean {level=2 lean=true}
In Lean con Mathlib, sia `E` uno spazio normato reale. Dimostra che ogni `x : E` con `x ≠ 0` ha un funzionale `g : StrongDual ℝ E` con `‖g‖ = 1` e `g x = ‖x‖`, come nel @thm:hahn-norming. Poi dimostra che due punti distinti `x ≠ y` hanno un funzionale `g` con `g x ≠ g y`, come nel @cor:hahn-separates-points.
:::

::: exercise exr:hahn-minimal-sublinear {level=3}
Questo esercizio dà una seconda dimostrazione del @thm:hahn-dominated, con il lemma di Zorn applicato ai funzionali sublineari. Siano $p$, $M$ e $f$ come nel teorema.

1. Sia $p'(x) = \inf_{m \in M} \big( p(x - m) + f(m) \big)$. Dimostra che $p'$ è un funzionale sublineare a valori reali con $p' \le p$ e $p' = f$ su $M$. Dimostra che ogni funzionale lineare $F \le p'$ estende $f$.
2. Dimostra che tra i funzionali sublineari $q$ con $q \le p'$, ordinati con $q_1 \le q_2$ in ogni punto, ce n'è uno minimale. L'estremo inferiore puntuale di una catena è un minorante.
3. Sia $q$ un elemento minimale, sia $x_0 \in X$ e sia $q_1(y) = \inf_{t \ge 0} \big( q(y + t x_0) - t q(x_0) \big)$. Dimostra che $q_1$ è sublineare e $q_1 \le q$. Deduci che $q(x_0) + q(-x_0) = 0$.
4. Dimostra che $q$ è lineare e completa la dimostrazione.
:::

::: exercise exr:hahn-hilbert-strict {level=3}
Sia $H$ uno spazio di Hilbert, sia $A$ un sottoinsieme convesso chiuso non vuoto e sia $B$ un sottoinsieme convesso compatto non vuoto con $A \cap B = \emptyset$.

1. Dimostra che $K = B - A$ è chiuso e convesso e che $0 \notin K$.
2. Sia $z$ il punto di $K$ più vicino a $0$ (@thm:bsp-nearest-point). Dimostra che $\langle z, k \rangle \ge \lVert z \rVert^2$ per ogni $k \in K$.
3. Deduci il @thm:hahn-separation-strict in $H$ con $f = \langle z, \cdot \rangle$, senza il teorema di Hahn-Banach, e mostra che $\inf_B f - \sup_A f = \lVert z \rVert^2$.
:::

::: exercise exr:hahn-ellinfty-annihilator {level=3}
Questo esercizio dà una seconda dimostrazione del @cor:hahn-ellinfty-dual e descrive l'intero duale di $\ell^\infty$.

1. Dimostra che esiste $g \in (\ell^\infty)^*$ con $g = 0$ su $c_0$, $g(\mathbf{1}) = 1$ e $\lVert g \rVert = 1$.
2. Dimostra che $g$ non è della forma $\varphi_b$ con $b \in \ell^1$.
3. Sia $f \in (\ell^\infty)^*$ e sia $b_k = f(e_k)$. Dimostra che $b \in \ell^1$ con $\lVert b \rVert_1 \le \lVert f \rVert$ e che $f - \varphi_b \in c_0^0$. Quindi ogni $f$ è $\varphi_b + h$ con $b \in \ell^1$ e $h \in c_0^0$, in modo unico.
:::

::: exercise exr:hahn-separable-dominated {level=3}
Sia $X$ uno spazio normato separabile e sia $p$ un funzionale sublineare su $X$ con $p(x) \le C \lVert x \rVert$ per ogni $x$ e per una costante $C$.

1. Dimostra che $|p(x) - p(y)| \le C \lVert x - y \rVert$.
2. Sia $M$ un sottospazio e $f$ un funzionale lineare su $M$ con $f \le p$. Dimostra che $f$ ha un'estensione lineare $F \le p$ a $X$, senza il lemma di Zorn.
3. Su $c_0$ sia $p(x) = \sup_k x_k$. Trova tutti gli $F \in c_0^*$ con $F \le p$.
:::

::: exercise exr:hahn-moments-1927 {level=4 source=hahn1927}
Nell'articolo del 1927 Hahn si chiedeva quando un sistema di equazioni lineari per un funzionale ha una soluzione la cui norma non supera un valore dato [@hahn1927]. Sia $X$ uno spazio normato, siano $x_1, \dots, x_n \in X$, siano $c_1, \dots, c_n$ numeri reali e sia $K \ge 0$.

1. Supponi che esista un $f \in X^*$ tale che $f(x_i) = c_i$ per ogni $i$ e $\lVert f \rVert \le K$. Dimostra che $\big| \sum_i a_i c_i \big| \le K \big\lVert \sum_i a_i x_i \big\rVert$ per ogni scelta dei numeri reali $a_1, \dots, a_n$.
2. Dimostra il viceversa.
3. Su $C[0, 1]$ con la norma del sup, trova tutti i valori di $c$ per cui esiste $f$ con $\lVert f \rVert \le 1$ tale che $f(1) = 1$ e $f(t) = c$.
4. Dimostra che nessun $f \in C[0, 1]^*$ con $\lVert f \rVert \le 1$ soddisfa contemporaneamente $f(1) = 1$, $f(t) = \frac12$ e $f(t^2) = 0$.
:::

::: exercise exr:hahn-invariant-mean-1923 {level=4 source=banach1923}
Banach costruì una misura finitamente additiva su tutti i sottoinsiemi limitati della retta che è invariante per traslazioni e assegna a ogni intervallo la sua lunghezza [@banach1923]. Questo esercizio costruisce una misura di questo tipo sulla circonferenza con il teorema di Hahn-Banach, una strada più recente e più breve. Sia $X$ lo spazio delle funzioni limitate $f \colon \mathbb{R} \to \mathbb{R}$ con $f(x + 1) = f(x)$, con la norma del sup. Per $a$ reale sia $(\tau_a f)(x) = f(x + a)$. Per $f \in X$ sia
$$ p(f) = \inf \sup_x \frac1n \sum_{i=1}^n f(x + a_i) , $$
dove l'estremo inferiore è preso su tutti gli $n \ge 1$ e tutti i reali $a_1, \dots, a_n$.

1. Dimostra che $p$ è sublineare e che $p(f) \le \sup f$. Per la subadditività, usa gli $n m$ numeri $a_i + b_j$.
2. Dimostra che $p(f - \tau_a f) \le 0$ per ogni $f \in X$ e ogni $a$. Usa $a_i = i a$.
3. Deduci che esiste $L$ lineare su $X$ con $\inf f \le L(f) \le \sup f$ e $L(\tau_a f) = L(f)$ per ogni $f$ e ogni $a$.
4. Sia $\mu(A) = L(1_A)$ per ogni insieme $A \subseteq [0, 1)$, con $1_A$ prolungata con periodo $1$. Dimostra che $\mu$ è finitamente additiva, invariante per rotazioni della circonferenza e che $\mu([0, r/n)) = r/n$ per interi $0 \le r \le n$.
:::
