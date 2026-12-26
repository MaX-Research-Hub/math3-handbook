---
title: Esercizi
source: content/N7-functional-analysis/08-spectrum/exercises.md
source_hash: "1786a62a"
translator: agent
reviewed_by: ""
---

::: exercise exr:sptr-integral-adjoint {level=1}
Sia $k$ continua su $[0, 1]^2$ e sia $(T_k f)(x) = \int_0^1 k(x, y) f(y) \, dy$ su $L^2[0, 1]$.

1. Dimostra che $T_k^*$ è l'operatore integrale con nucleo $\overline{k(y, x)}$.
2. Dimostra che $(V + V^*) f = \langle 1, f \rangle \, 1$ per l'operatore di Volterra $V$, dove $1$ è la funzione costante.
3. Deduci che $2 \operatorname{Re} \langle f, V f \rangle = |\langle 1, f \rangle|^2$, e quindi $W(V)$ sta nel semipiano $\operatorname{Re} z \ge 0$.
:::

::: exercise exr:sptr-diagonal {level=1}
Sia $(d_k)$ una successione limitata di numeri complessi e sia $D x = (d_1 x_1, d_2 x_2, \ldots)$ su $\ell^2$.

1. Dimostra che $\sigma_p(D) = \{ d_k : k \ge 1 \}$.
2. Dimostra che $\sigma(D)$ è la chiusura di questo insieme. Per $z$ fuori da questa chiusura, scrivi $(z - D)^{-1}$.
3. Per $d_k = 1/k$, determina le tre parti di $\sigma(D)$.
:::

::: exercise exr:sptr-isometry {level=1}
Sia $T \in B(H)$ un'isometria, $\lVert T x \rVert = \lVert x \rVert$ per ogni $x$.

1. Dimostra che $T^* T = I$, usando l'identità di polarizzazione.
2. Dimostra che $T T^*$ è la proiezione ortogonale sul sottospazio chiuso $T(H)$.
3. Dimostra che $T$ è unitario esattamente quando $T(H) = H$.
4. Determina $\sigma(S^* S)$ e $\sigma(S S^*)$ per lo shift a destra $S$.
:::

::: exercise exr:sptr-shift-other-spaces {level=2}
Sia $L x = (x_2, x_3, \ldots)$ lo shift a sinistra su $\ell^1$ e su $\ell^\infty$.

1. Su $\ell^1$, dimostra che $\sigma_p(L) = \mathbb{D}$ e $\sigma(L) = \overline{\mathbb{D}}$.
2. Su $\ell^\infty$, dimostra che $\sigma_p(L) = \overline{\mathbb{D}}$.
3. Per l'@ex:sptr-shift-ell1, lo shift a sinistra su $\ell^\infty$ è l'applicazione duale dello shift a destra $S$ su $\ell^1$. Dimostra che $S$ non ha autovalori e che l'immagine di $z - S$ non è densa in $\ell^1$ per $|z| \le 1$. Usa un funzionale che si annulla sull'immagine.
:::

::: exercise exr:sptr-dual-spectrum {level=2}
Sia $X$ uno spazio di Banach complesso e $T \in B(X)$. Dimostra che $\sigma(T') = \sigma(T)$. Usa il @thm:sptr-adjoint come modello per l'inverso di $(z - T)'$ e il @thm:bop-closed-range per l'altra inclusione.
:::

::: exercise exr:sptr-multiplication-continuous {level=2}
Sia $g$ continua su $[0, 1]$ e sia $M_g f = g f$ su $L^2[0, 1]$.

1. Dimostra che $M_g^* = M_{\overline{g}}$ e che $\sigma(M_g) = g([0, 1])$.
2. Dimostra che $z$ è un autovalore di $M_g$ esattamente quando l'insieme $\{ g = z \}$ ha lunghezza positiva.
3. Per $g(x) = \min(2x, 1)$, determina le tre parti di $\sigma(M_g)$.
:::

::: exercise exr:sptr-weighted-shift {level=2}
Sia $(a_k)$ una successione limitata di numeri positivi e sia $Z x = (0, a_1 x_1, a_2 x_2, \ldots)$ su $\ell^2$.

1. Per $a_k = 1/k$, dimostra che $\lVert Z^n \rVert = 1/n!$, che $\sigma(Z) = \{ 0 \}$ e che $Z$ non ha autovalori. Quale parte dello spettro contiene $0$?
2. Per i pesi $2, 1, 2, 1, \ldots$, determina $\lVert Z^n \rVert$ e $r(Z)$.
:::

::: exercise exr:sptr-bilateral-shift {level=2}
Sia $\ell^2(\mathbb{Z})$ lo spazio di Hilbert delle successioni bilatere $(x_k)_{k \in \mathbb{Z}}$ con $\sum_k |x_k|^2 < \infty$, e sia $(U x)_k = x_{k-1}$.

1. Dimostra che $U$ è unitario e che $U^*$ è la traslazione $(U^* x)_k = x_{k+1}$.
2. Dimostra che $\sigma(U)$ è contenuta nella circonferenza unitaria. Per $|z| < 1$, scrivi $z - U = - U (I - z U^*)$.
3. Dimostra che $U$ non ha autovalori.
4. Sia $|z| = 1$ e sia $x$ l'elemento con componenti $z^{-k}/\sqrt{n}$ per $1 \le k \le n$ e $0$ altrove. Calcola $\lVert (z - U) x \rVert$ e deduci che $\sigma(U) = \sigma_c(U)$ è la circonferenza unitaria. Confronta con la @prop:sptr-shift.
:::

::: exercise exr:sptr-jordan-three {level=2}
Sia $J$ la matrice $3 \times 3$ con elementi $1$ immediatamente sopra la diagonale e $0$ altrove.

1. Dimostra che $e^{it} J$ è unitariamente equivalente a $J$ e deduci che $W(J)$ è un disco chiuso centrato in $0$.
2. Dimostra che il raggio di questo disco è il più grande autovalore di $\frac12 (J + J^*)$ e calcolalo.
:::

::: exercise exr:sptr-products {level=3}
Siano $A, C \in B(X)$ per uno spazio di Banach complesso $X \ne \{0\}$.

1. Sia $I - A C$ invertibile con inverso $E$. Dimostra che $I + C E A$ è l'inverso di $I - C A$.
2. Deduci che $\sigma(A C) \cup \{ 0 \} = \sigma(C A) \cup \{ 0 \}$.
3. Dimostra che $A C - C A \ne I$. Ragiona per assurdo e confronta i punti dell'insieme compatto non vuoto $\sigma(C A)$ con parte reale minima e massima.
:::

::: exercise exr:sptr-radius-rules {level=3}
Siano $A, C \in B(X)$ per uno spazio di Banach complesso $X$.

1. Dimostra che $r(A C) = r(C A)$, usando la formula di Gelfand.
2. Sia $A C = C A$. Dimostra che $r(A C) \le r(A) r(C)$ e $r(A + C) \le r(A) + r(C)$. Per la somma, valuta $\lVert (A + C)^n \rVert$ con il teorema binomiale.
3. Trova due matrici $2 \times 2$, $A$ e $C$, tali che $r(A) = r(C) = 0$ e $r(A + C) = r(A C) = 1$.
:::

::: exercise exr:sptr-self-adjoint {level=3}
Dimostra il @thm:sptr-self-adjoint. Sia $T$ autoaggiunto, con $a$ e $b$ come nel teorema.

1. Sia $z = s + i t$ con $t \ne 0$. Dimostra che $\lVert (z - T) x \rVert \ge |t| \lVert x \rVert$, a partire dalla parte immaginaria di $\langle x, (z - T) x \rangle$.
2. Dimostra che $\lVert (z - T) x \rVert \ge \operatorname{dist}(z, [a, b]) \lVert x \rVert$ per ogni $z \in \mathbb{C}$.
3. Deduci dalla parte 2 e dalla @prop:sptr-kernel-range che $z - T$ è invertibile per $z \notin [a, b]$.
4. Sia $P = b - T$, quindi $\langle x, P x \rangle \ge 0$. Dimostra che $|\langle y, P x \rangle|^2 \le \langle x, P x \rangle \langle y, P y \rangle$. Considera vettori unitari $x_n$ con $\langle x_n, P x_n \rangle \to 0$ , poni $y = P x_n$ e dimostra che $b$ è un autovalore approssimato. Tratta $a$ nello stesso modo.
:::

::: exercise exr:sptr-boundary {level=3}
Dimostra la @prop:sptr-boundary. Sia $z$ un punto di bordo di $\sigma(T)$ e sia $z_n \notin \sigma(T)$ una successione che tende a $z$.

1. Dimostra che $\lVert R(z_n) \rVert \to \infty$.
2. Scegli vettori unitari $y_n$ con $\lVert R(z_n) y_n \rVert \ge \frac12 \lVert R(z_n) \rVert$ e poni $x_n = R(z_n) y_n / \lVert R(z_n) y_n \rVert$. Dimostra che $(z - T) x_n \to 0$.
3. Per lo shift a destra $S$ su $\ell^2$, dimostra che $\lVert (z - S) x \rVert \ge |1 - |z|| \, \lVert x \rVert$. Deduci che il bordo di $\sigma(S)$ è contenuto nella circonferenza unitaria e che $\sigma(S) = \overline{\mathbb{D}}$, poiché $0 \in \sigma(S)$.
:::

::: exercise exr:sptr-numerical-range-operators {level=3}
Per un operatore, $W(T)$ può non essere chiuso.

1. Dimostra che $W(M) = (0, 1)$ per l'operatore di moltiplicazione $M$ su $L^2[0, 1]$. Per $0 < t < 1$, usa la funzione $\sqrt{n} \, \mathbb{1}_I$ con $I$ intervallo di lunghezza $1/n$ e punto medio $t$.
2. Sia $T = S + S^*$ su $\ell^2$. Dimostra che $\langle x, T x \rangle = 2 \operatorname{Re} \sum_{k \ge 1} \overline{x_{k+1}} \, x_k$ e che $|\langle x, T x \rangle| < 2$ per ogni vettore unitario $x$.
3. Sia $u$ l'elemento con componenti $1/\sqrt{n}$ per $k \le n$ e $0$ altrove, e sia $v_k = (-1)^k u_k$. Determina $\langle u, T u \rangle$ e $\langle v, T v \rangle$. Deduci che $W(T) = (-2, 2)$. Usa i vettori unitari lungo un cammino da $u$ a $v$.
4. Deduci che $-2$ e $2$ appartengono a $\sigma(T)$ ma non sono autovalori di $T$.
:::

::: exercise exr:sptr-toeplitz-hausdorff {level=4 source=toeplitz1918}
Sia $H$ uno spazio di Hilbert complesso e $T \in B(H)$.

1. Dimostra che $W(T)$ è convesso [@hausdorff1919]. Considera vettori unitari $u$ e $v$, sia $E$ lo spazio che generano e $P$ la proiezione ortogonale su $E$, e applica l'@exr:cip-numerical-range all'operatore $P T$ su $E$.
2. Sia $z$ un punto a distanza $d > 0$ dalla chiusura $\overline{W(T)}$. Dimostra che $\lVert (z - T) x \rVert \ge d \lVert x \rVert$ e $\lVert (\overline{z} - T^*) x \rVert \ge d \lVert x \rVert$.
3. Deduci che $\sigma(T) \subseteq \overline{W(T)}$.
4. Dimostra che $\overline{W(S)} = \overline{\mathbb{D}}$ per lo shift a destra, e che $W(S) = \mathbb{D}$.
:::

::: exercise exr:sptr-gelfand-ring {level=4 source=gelfand1941}
Sia $A$ un'algebra di Banach complessa con unità $1$. Cioè $A$ è uno spazio di Banach con un prodotto bilineare associativo tale che $\lVert a b \rVert \le \lVert a \rVert \lVert b \rVert$ e $\lVert 1 \rVert = 1$. Sia $\sigma(a)$ l'insieme dei $z$ per i quali $z 1 - a$ non è invertibile in $A$.

1. Dimostra che $\sigma(a)$ è compatto e contenuto nel disco di raggio $\lVert a \rVert$.
2. Dimostra che $\sigma(a)$ non è vuoto e che $\max \{ |z| : z \in \sigma(a) \} = \lim_n \lVert a^n \rVert^{1/n}$. Usa i funzionali $f \in A^*$ al posto di $f(\cdot \, x)$.
3. Sia $A$ l'algebra delle funzioni continue sulla circonferenza unitaria con la norma del sup, e sia $B$ la chiusura in $A$ dei polinomi in $z$. Dimostra che lo spettro della funzione $z$ è la circonferenza in $A$ e il disco chiuso $\overline{\mathbb{D}}$ in $B$. Usa il principio del modulo massimo.
:::

::: exercise exr:sptr-volterra-compute {level=2 compute=true}
Discretizza $V$ su $L^2[0, 1]$ nei punti medi di $N = 800$ celle uguali: sia $V_N$ la matrice con elementi $h = 1/N$ sotto la diagonale, $h/2$ sulla diagonale e $0$ sopra.

1. Calcola $\lVert V_N^n \rVert$ per $n \le 20$ con il metodo delle potenze su $(V_N^n)^* V_N^n$ e confronta con la stima $1/n!$ della @prop:bop-volterra-powers.
2. Fai una tabella delle stime $\lVert V_N^n \rVert^{1/n}$ di $r(V)$ accanto a $(1/n!)^{1/n}$ e descrivi la velocità con cui tendono a $0$.
3. Fai una tabella di $n! \lVert V_N^n \rVert$. Che cosa osservi?
:::

::: exercise exr:sptr-lean {level=2 lean=true}
In Mathlib, `spectrum ℂ a` è lo spettro di un elemento $a$ di un'algebra complessa, e `spectrum.nonempty a` dice che non è vuoto per un'algebra di Banach complessa non banale.

1. Enuncia in Lean che per ogni $a$ esiste $z \in \mathbb{C}$ tale che `¬ IsUnit (algebraMap ℂ A z - a)` e dimostralo con `spectrum.nonempty a`.
2. Quale ipotesi di `spectrum.nonempty` corrisponde alla condizione $X \ne \{0\}$ del @thm:sptr-nonempty e quale corrisponde alla completezza di $X$? Applica il risultato ad $A = B(X)$.
:::
