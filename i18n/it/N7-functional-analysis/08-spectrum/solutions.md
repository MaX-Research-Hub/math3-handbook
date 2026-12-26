---
title: Soluzioni
source: content/N7-functional-analysis/08-spectrum/solutions.md
source_hash: "f3e91df1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sptr-examples
1. $(z - A)^{-1}$ è diagonale con elementi $1/(z - 1)$ e $1/(z + 1)$, quindi la sua norma è il maggiore tra $1/|z - 1|$ e $1/|z + 1|$. Per $z = 0$ la norma è $1$. Per $z = 2i$ entrambe le distanze valgono $\sqrt5$ e la norma è $1/\sqrt5$.
2. Se $(z - M) f = 0$, allora $(z - x) f(x) = 0$ per quasi ogni $x$, e $z - x = 0$ al più in un punto, quindi $f = 0$ quasi ovunque. L'inverso di $2 - M$ è la moltiplicazione per $1/(2 - x)$, che assume valori in $[\frac12, 1]$ su $[0, 1]$. La sua norma è al più $1$, e le funzioni $\sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$ mostrano che vale $1$.
3. L'immagine di $S$ è $\{ y : y_1 = 0 \}$. Per questi $y$, $\lVert e_1 - y \rVert^2 = 1 + \sum_{k \ge 2} |y_k|^2 \ge 1$, con uguaglianza per $y = 0$. Quindi $e_1$ ha distanza $1$ dall'immagine.
:::

::: answer chk:sptr-adjoint
1. $(i S)^* = - i S^*$ per la parte 3 del @thm:sptr-adjoint, e $(S^2)^* = (S^*)^2$, l'applicazione $(y_1, y_2, \ldots) \mapsto (y_3, y_4, \ldots)$.
2. $V^* 1 (y) = \int_y^1 1 \, dx = 1 - y$. Poiché $V 1 (x) = x$, si ha $V^* V 1 (y) = \int_y^1 x \, dx = (1 - y^2)/2$.
3. Sì. Per la @prop:sptr-kernel-range, la chiusura dell'immagine di $T^*$ è $(\ker T)^\perp = \{0\}^\perp = H_1$.
:::

::: answer chk:sptr-spectrum
1. Sia $E$ l'immagine di $P$. Un vettore di $E$ diverso da $0$ è un autovettore per $1$, e un vettore di $E^\perp$ diverso da $0$ è un autovettore per $0$. Per $z \ne 0, 1$, sia $Q = \frac1z (I - P) + \frac{1}{z - 1} P$. Poiché $P^2 = P$, si ha $(z - P)(I - P) = z (I - P)$ e $(z - P) P = (z - 1) P$. Dunque $(z - P) Q = (I - P) + P = I$, e nello stesso modo $Q (z - P) = I$. Quindi $\sigma(P) = \{0, 1\}$ e $R(z) = Q$.
2. $z - 2 S = 2 (\frac{z}{2} - S)$, quindi $z \in \sigma(2 S)$ esattamente quando $\frac{z}{2} \in \sigma(S)$, e lo stesso vale per ciascuna parte. Per la @prop:sptr-shift, $\sigma(2 S)$ è il disco chiuso di raggio $2$, lo spettro residuo è il disco aperto di raggio $2$, lo spettro continuo è la circonferenza di raggio $2$ e lo spettro puntuale è vuoto.
3. Sia $|z| > \lVert T \rVert$. Allora $\lVert (z - T) x \rVert \ge |z| \lVert x \rVert - \lVert T x \rVert \ge (|z| - \lVert T \rVert) \lVert x \rVert$, quindi $\lVert (z - T) x_n \rVert$ non può tendere a $0$ per vettori unitari $x_n$.
:::

::: answer chk:sptr-nonempty
1. Per $T = 0$, $R(z) = \frac1z I$ per $z \ne 0$. Allora $R(z) - R(w) = \big( \frac1z - \frac1w \big) I = \frac{w - z}{z w} I = (w - z) R(z) R(w)$.
2. Qui $g(z) = \frac{1}{z - 1}$. Dalla serie dell'@ex:sptr-means-diagonal con $a = 1$, si ha $m(r) = -1$ per $0 < r < 1$ e $m(r) = 0$ per $r > 1$.
3. Si usa nell'ultimo passaggio, per trovare $x$ con $T^{-1} x \ne 0$. Su $X = \{0\}$ l'unico operatore è $0$, e $z - 0$ è una biiezione di $\{0\}$ con l'inverso limitato $0$ per ogni $z$. Quindi $\sigma(0) = \emptyset$ in questo caso.
:::

::: answer chk:sptr-radius
1. Con $p(z) = z^2 + z$, la @prop:sptr-polynomial-mapping dà $\sigma(S^2 + S) = \{ z^2 + z : |z| \le 1 \}$. Poiché $p$ cresce su $[0, 1]$ da $0$ a $2$, $\sigma(M^2 + M) = p([0, 1]) = [0, 2]$.
2. $\{ z^m : z \in \sigma(T) \} = \sigma(T^m) = \sigma(0) = \{0\}$, quindi $\sigma(T) \subseteq \{0\}$. Non è vuoto per il @thm:sptr-nonempty, quindi $\sigma(T) = \{0\}$.
3. $\lVert (S^*)^n \rVert = 1$, poiché $(S^*)^n e_{n+1} = e_1$ e $\lVert S^* \rVert = 1$. Quindi $\lVert (2 S^*)^n \rVert^{1/n} = 2$ e $r(2 S^*) = 2$, il modulo massimo in $2 \overline{\mathbb{D}}$. $M^n$ è la moltiplicazione per $x^n$, con norma $1$, quindi $r(M) = 1$, il punto massimo di $[0, 1]$.
:::

::: answer chk:sptr-self-adjoint
1. $\langle x, T x \rangle = |x_1|^2 + i |x_2|^2$ con $|x_1|^2 + |x_2|^2 = 1$. Quindi $W(T)$ è il segmento da $1$ a $i$.
2. $(S + S^*)^* = S^* + S^{**} = S^* + S$. Per il @thm:sptr-self-adjoint, $\sigma(T)$ è reale e appartiene al disco di raggio $\lVert T \rVert \le 2$. Quindi $\sigma(T) \subseteq [-2, 2]$.
3. $\langle f, M^2 f \rangle = \int_0^1 x^2 |f(x)|^2 \, dx$ appartiene a $[0, 1]$ per $\lVert f \rVert = 1$. Le funzioni $\sqrt{n} \, \mathbb{1}_{[0, 1/n]}$ e $\sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$ danno valori che tendono a $0$ e a $1$. Quindi $a = 0$ e $b = 1$.
:::

::: answer chk:sptr-link-n5
1. $F_x(z) = \sum_{k \ge 2} 2^{2-k} z^{k-1} = z/(1 - \frac{z}{2})$. Per prima cosa $S^* x = (1, \frac12, \frac14, \ldots)$, con la funzione $1/(1 - \frac{z}{2})$. Nel secondo modo $(F_x(z) - F_x(0))/z = 1/(1 - \frac{z}{2})$.
2. $E = \{ F_x : x_1 = x_2 = 0 \}$, il nucleo di due funzionali limitati, quindi è chiuso. Lo shift conserva $x_1 = x_2 = 0$. La funzione $u = z^2$ è interna, e $z^2 H^2 = \{ F_x : x_1 = x_2 = 0 \} = E$.
3. Gli zeri sono $0$, di ordine $1$, e $\frac12$. Quindi $B(z) = z \, \frac{\frac12 - z}{1 - \frac{z}{2}}$, e $u = h/B = -(1 - \frac{z}{2}) = \frac{z}{2} - 1$, che non ha zeri in $\mathbb{D}$. Sulla circonferenza $|h| = |z - \frac12|$, con valore massimo $\frac32$ in $z = -1$, quindi $c = \frac32$ per il @cor:cif-maximum-boundary. Inoltre $\sup_{\mathbb{D}} |u| = \frac32$.
:::

## Esercizi

::: solution exr:sptr-integral-adjoint
1. La funzione $\overline{g(x)} k(x, y) f(y)$ è integrabile su $[0, 1]^2$, poiché $|k|$ è limitata e $\lVert g \rVert_1 \lVert f \rVert_1 \le \lVert g \rVert \lVert f \rVert$. Per il teorema di Fubini,
$$ \langle g, T_k f \rangle = \int_0^1 \overline{ \Big( \int_0^1 \overline{k(x, y)} \, g(x) \, dx \Big) } f(y) \, dy . $$
Quindi $(T_k^* g)(y) = \int_0^1 \overline{k(x, y)} \, g(x) \, dx$, l'operatore integrale con nucleo $(y, x) \mapsto \overline{k(x, y)}$. Cambia nome alle variabili: il nucleo di $T_k^*$ in $(x, y)$ è $\overline{k(y, x)}$.
2. Per l'@ex:sptr-volterra-adjoint, $(V f)(x) + (V^* f)(x) = \int_0^x f + \int_x^1 f = \int_0^1 f = \langle 1, f \rangle$.
3. $\langle f, (V + V^*) f \rangle = \langle f, \langle 1, f \rangle 1 \rangle = \langle 1, f \rangle \langle f, 1 \rangle = |\langle 1, f \rangle|^2$. Inoltre $\langle f, V^* f \rangle = \langle V f, f \rangle$, il coniugato di $\langle f, V f \rangle$. Quindi il primo membro è $2 \operatorname{Re} \langle f, V f \rangle$, e $\operatorname{Re} w \ge 0$ per ogni $w \in W(V)$.
:::

::: solution exr:sptr-diagonal
1. $D e_k = d_k e_k$, quindi ogni $d_k$ è un autovalore. Se $(z - D) x = 0$ con $x \ne 0$, allora $(z - d_k) x_k = 0$ per ogni $k$, e $x_k \ne 0$ per qualche $k$, dunque $z = d_k$.
2. $\sigma(D)$ è chiuso e contiene ogni $d_k$, quindi contiene la chiusura $C$ di $\{ d_k \}$. Se $z \notin C$, allora $\delta = \inf_k |z - d_k| > 0$ e $(z - D)^{-1} x = \big( x_k/(z - d_k) \big)_k$ è limitato di norma al più $1/\delta$. Dunque $\sigma(D) = C$.
3. $C = \{ 1/k : k \ge 1 \} \cup \{0\}$ e $\sigma_p(D) = \{ 1/k \}$. Poiché $d_k \ne 0$, $D$ è iniettivo. $D$ è autoaggiunto, poiché i $d_k$ sono reali, quindi la sua immagine è densa per la @prop:sptr-kernel-range. Così $\sigma_c(D) = \{0\}$ e $\sigma_r(D) = \emptyset$.
:::

::: solution exr:sptr-isometry
1. Per l'identità di polarizzazione di A2, $\langle T x, T y \rangle$ è una combinazione dei numeri $\lVert T (x + i^k y) \rVert^2 = \lVert x + i^k y \rVert^2$, $k = 0, 1, 2, 3$. Quindi $\langle T x, T y \rangle = \langle x, y \rangle$, cioè $\langle x, T^* T y \rangle = \langle x, y \rangle$ per ogni $x$, e $T^* T = I$.
2. Sia $P = T T^*$. Allora $P^* = P$ e $P^2 = T (T^* T) T^* = P$. Quindi $\langle P u, y - P y \rangle = \langle u, P y - P^2 y \rangle = 0$, e $P$ è la proiezione ortogonale sulla sua immagine. L'immagine è contenuta in $T(H)$, e $P T x = T (T^* T) x = T x$, quindi coincide con $T(H)$. Questo insieme è chiuso, poiché $T$ conserva le distanze e $H$ è completo.
3. Un operatore unitario $T$ è suriettivo. Viceversa, se $T(H) = H$, allora $T T^* = I$ per la parte 2, e $T^* T = I$ per la parte 1.
4. $S^* S = I$, quindi $\sigma(S^* S) = \{1\}$. $S S^*$ è la proiezione su $\{ x : x_1 = 0 \}$, che non è né $\{0\}$ né $\ell^2$. Per il primo controllo della Sezione 8.3, $\sigma(S S^*) = \{0, 1\}$.
:::

::: solution exr:sptr-shift-other-spaces
1. $L x = z x$ significa $x_{k+1} = z x_k$, quindi $x = x_1 (1, z, z^2, \ldots)$. Questo appartiene a $\ell^1$ con $x \ne 0$ esattamente quando $|z| < 1$ e $x_1 \ne 0$. Quindi $\sigma_p(L) = \mathbb{D}$. Poiché $\lVert L \rVert \le 1$ e lo spettro è chiuso, $\sigma(L) = \overline{\mathbb{D}}$.
2. La stessa successione è limitata esattamente quando $|z| \le 1$. Per $|z| > 1$ non c'è autovalore, poiché $\lVert L \rVert \le 1$. Quindi $\sigma_p(L) = \overline{\mathbb{D}}$.
3. $S x = z x$ dà $0 = z x_1$ e $x_k = z x_{k+1}$, e come nell'@ex:sptr-shift-no-eigenvalue si ha $x = 0$. Sia $|z| \le 1$ e $b = (1, z, z^2, \ldots) \in \ell^\infty$, con il funzionale $g(x) = \sum_k b_k x_k$ su $\ell^1$. Allora $g((z - S) x) = ((z - S)' g)(x)$, e $(z - S)' g$ corrisponde a $z b - L b = 0$. Quindi $g \ne 0$ si annulla sull'immagine di $z - S$. Il suo nucleo è un sottospazio chiuso diverso da $\ell^1$ che contiene l'immagine, quindi l'immagine non è densa.
:::

::: solution exr:sptr-dual-spectrum
Sia $A = z - T$, quindi $A' = z - T'$. Se $A$ ha l'inverso limitato $B$, allora $B' A' = (A B)' = I$ e $A' B' = (B A)' = I$, dunque $z \notin \sigma(T')$.

Viceversa, supponi che $A'$ abbia un inverso limitato. Per $x \in X$ con $x \ne 0$, la parte 2 del @thm:hahn-norming, nella sua forma complessa (@exr:hahn-complex-real), dà un $h \in X^*$ con $\lVert h \rVert = 1$ e $h(x) = \lVert x \rVert$. Sia $g = (A')^{-1} h$. Allora $\lVert x \rVert = g(A x) \le \lVert (A')^{-1} \rVert \lVert A x \rVert$. Quindi $A$ è limitato inferiormente e la sua immagine è chiusa per il @thm:bop-closed-range. Se l'immagine $N$ non fosse tutto $X$, prendi $x_0 \notin N$. Poiché $N$ è chiuso, $\operatorname{dist}(x_0, N) > 0$, e la forma complessa della @prop:hahn-distance (@exr:hahn-complex-real) dà un $g \in N^0$ con $g(x_0) \ne 0$. Allora $A' g = g \circ A = 0$, in contraddizione con l'iniettività di $A'$. Quindi $A$ è suriettivo e il suo inverso è limitato per il @thm:bop-closed-range. Così $z \notin \sigma(T)$.
:::

::: solution exr:sptr-multiplication-continuous
1. $\langle h, g f \rangle = \int_0^1 \overline{h} g f = \langle \overline{g} h, f \rangle$, quindi $M_g^* = M_{\overline{g}}$. L'insieme $g([0, 1])$ è compatto. Se $z$ non gli appartiene, allora $1/(z - g)$ è continua e la sua moltiplicazione è un inverso limitato di $z - M_g$. Se $z = g(x_0)$, prendi intervalli $I_n \subseteq [0, 1]$ di lunghezza $1/n$ che contengono $x_0$, e $\varepsilon_n = \max_{I_n} |z - g|$, che tende a $0$ per continuità. Allora $f_n = \sqrt{n} \, \mathbb{1}_{I_n}$ soddisfa $\lVert (z - M_g) f_n \rVert \le \varepsilon_n$. Quindi $z$ è un autovalore approssimato, e $\sigma(M_g) = g([0, 1])$.
2. $(z - g) f = 0$ quasi ovunque significa che $f = 0$ quasi ovunque al di fuori dell'insieme chiuso $\{ g = z \}$. Se questo insieme ha lunghezza positiva, la sua funzione indicatrice è un autovettore. Se ha lunghezza $0$, allora $f = 0$ quasi ovunque.
3. $g([0, 1]) = [0, 1]$. L'insieme $\{ g = 1 \} = [\frac12, 1]$ ha lunghezza positiva, e $\{ g = z \} = \{ z/2 \}$ per $0 \le z < 1$. Quindi $\sigma_p(M_g) = \{1\}$. Poiché $g$ è reale, $M_g$ è autoaggiunto, e per $z$ reale l'immagine di $z - M_g$ è densa quando $z - M_g$ è iniettivo. Quindi $\sigma_c(M_g) = [0, 1)$ e $\sigma_r(M_g) = \emptyset$.
:::

::: solution exr:sptr-weighted-shift
Per $n \ge 1$, $Z^n e_j = c_j e_{j+n}$ con $c_j = a_j a_{j+1} \cdots a_{j+n-1}$. Indici $j$ diversi danno vettori unitari diversi, quindi $\lVert Z^n x \rVert^2 = \sum_j c_j^2 |x_j|^2$ e $\lVert Z^n \rVert = \sup_j c_j$.

1. Qui $c_j = 1/(j (j+1) \cdots (j + n - 1)) \le 1/n!$, con uguaglianza per $j = 1$. Quindi $\lVert Z^n \rVert = 1/n!$ e $r(Z) = \lim (1/n!)^{1/n} = 0$ per il @thm:sptr-gelfand. Con il @thm:sptr-nonempty, $\sigma(Z) = \{0\}$. Se $Z x = 0$, allora $x_k / k = 0$ per ogni $k$, quindi $0$ non è un autovalore. Poiché $\sigma(Z) = \{0\}$, $Z$ non ha autovalori. L'immagine sta in $\{ y : y_1 = 0 \}$, che non è denso, quindi $0 \in \sigma_r(Z)$.
2. Tra $n$ pesi consecutivi $2, 1, 2, 1, \ldots$ ci sono $\lceil n/2 \rceil$ due quando il primo è un $2$, e $\lfloor n/2 \rfloor$ altrimenti. Quindi $\lVert Z^n \rVert = 2^{\lceil n/2 \rceil}$ e $r(Z) = \lim 2^{\lceil n/2 \rceil / n} = \sqrt2$.
:::

::: solution exr:sptr-bilateral-shift
1. $\lVert U x \rVert^2 = \sum_k |x_{k-1}|^2 = \lVert x \rVert^2$, e l'operatore di shift $(L x)_k = x_{k+1}$ soddisfa $U L = L U = I$. Quindi $U$ è una biiezione che conserva la norma. Per ogni $x$ e $y$, $\langle y, U x \rangle = \sum_k \overline{y_k} \, x_{k-1} = \sum_k \overline{y_{k+1}} \, x_k = \langle L y, x \rangle$. Quindi $U^* = L = U^{-1}$, e $U$ è unitario.
2. Poiché $\lVert U \rVert = 1$, il @thm:sptr-closed-bounded mette $\sigma(U)$ nel disco unitario chiuso. Sia $|z| < 1$. Allora $- U (I - z U^*) = z U U^* - U = z - U$. Poiché $\lVert z U^* \rVert = |z| < 1$, il fattore $I - z U^*$ è invertibile per la @prop:cmap-neumann, e $U$ è invertibile. Quindi $z \notin \sigma(U)$.
3. Sia $U x = z x$. Allora $x_{k-1} = z x_k$ per ogni $k$. Se $z = 0$, allora $x = 0$. Altrimenti $x_k = z^{-k} x_0$, quindi $|x_k| = |z|^{-k} |x_0|$. Questi moduli non tendono a $0$ per $k \to \infty$ né per $k \to -\infty$, a meno che $x_0 = 0$. Quindi $x = 0$.
4. $((z - U) x)_k = z x_k - x_{k-1}$. Per $2 \le k \le n$ si ha $(z^{1-k} - z^{1-k})/\sqrt{n} = 0$. Per $k = 1$ vale $1/\sqrt{n}$, per $k = n + 1$ vale $- z^{-n}/\sqrt{n}$, e altrove è $0$. Quindi $\lVert (z - U) x \rVert = \sqrt{2/n}$, mentre $\lVert x \rVert = 1$. Così ogni $z$ sulla circonferenza è un autovalore approssimato, e per la parte 2 $\sigma(U)$ è la circonferenza. Un operatore unitario è normale, quindi $U$ non ha spettro residuo per il @thm:sptr-normal-radius. Con la parte 3, $\sigma(U) = \sigma_c(U)$. Lo shift a destra $S$ su $\ell^2$ ha come spettro tutto il disco chiuso, e il disco aperto è il suo spettro residuo. Su $\ell^2(\mathbb{Z})$ la traslazione è suriettiva, e il disco aperto non appartiene allo spettro.
:::

::: solution exr:sptr-jordan-three
1. Sia $D = \operatorname{diag}(1, e^{it}, e^{2it})$. Gli unici elementi di $D^* J D$ diversi da $0$ sono $e^{-i(j-1)t} \, e^{ijt} = e^{it}$ nelle posizioni $(j, j+1)$, quindi $D^* J D = e^{it} J$. Poiché $\langle x, D^* J D x \rangle = \langle D x, J D x \rangle$ e $D$ manda la sfera unitaria su se stessa, $W(e^{it} J) = W(J)$, cioè $e^{it} W(J) = W(J)$. L'insieme $W(J)$ è compatto, come immagine continua della sfera unitaria, è convesso per l'@exr:cip-numerical-range e contiene $0 = \langle e_1, J e_1 \rangle$. Sia $s$ il suo modulo massimo. Allora contiene la circonferenza di raggio $s$ e ogni punto del disco di raggio $s$ sta su una corda di questa circonferenza. Quindi $W(J)$ è il disco chiuso di raggio $s$.
2. Per rotazione, $s$ è il valore massimo di $\operatorname{Re} \langle x, J x \rangle = \langle x, \frac12 (J + J^*) x \rangle$ sui vettori unitari, cioè il massimo autovalore di $G = \frac12 (J + J^*)$ per il quoziente di Rayleigh. La matrice $G$ ha $\frac12$ accanto alla diagonale e $0$ altrove, e $\det(\lambda - G) = \lambda^3 - \frac12 \lambda$. Quindi $s = 1/\sqrt2 = \frac{\sqrt2}{2}$.
:::

::: solution exr:sptr-products
1. Poiché $(I - A C) E = I$, si ha $E - A C E = I$, e
$$ (I - C A)(I + C E A) = I - C A + C (E - A C E) A = I - C A + C A = I . $$
 Allo stesso modo $E (I - A C) = I$ dà $(I + C E A)(I - C A) = I - C A + C (E - E A C) A = I$.
2. Per $z \ne 0$, $z - A C = z \big( I - (A/z) C \big)$ e $z - C A = z \big( I - C (A/z) \big)$. Per la parte 1, applicata a $A/z$ e $C$ e anche a $C$ e $A/z$, uno dei due ha un inverso limitato esattamente quando lo ha l'altro. Quindi i due spettri coincidono, a parte lo $0$.
3. Supponi $A C - C A = I$. Allora $z - A C = (z - 1) - C A$, quindi $\sigma(A C) = \Lambda + 1$ con $\Lambda = \sigma(C A)$. Per la parte 2, $\Lambda \cup \{0\} = (\Lambda + 1) \cup \{0\}$, e $\Lambda$ è compatto e non vuoto per il @thm:sptr-nonempty. Sia $z \in \Lambda$ con parte reale massima $s$. Allora $z + 1 \in \Lambda \cup \{0\}$, e $z + 1 \notin \Lambda$, quindi $z + 1 = 0$ e $s = -1$. Ora sia $w \in \Lambda$ con parte reale minima $q \le -1$. Allora $w \ne 0$, quindi $w = v + 1$ con $v \in \Lambda$, e $\operatorname{Re} v = q - 1 < q$. Questo contraddice la scelta di $w$.
:::

::: solution exr:sptr-radius-rules
1. $(A C)^n = A (C A)^{n-1} C$, quindi $\lVert (A C)^n \rVert^{1/n} \le (\lVert A \rVert \lVert C \rVert)^{1/n} \big( \lVert (C A)^{n-1} \rVert^{1/(n-1)} \big)^{(n-1)/n}$. Se $A = 0$ oppure $C = 0$, entrambi i raggi sono $0$. Altrimenti il secondo membro tende a $r(C A)$, quindi $r(A C) \le r(C A)$, e la disuguaglianza opposta vale per simmetria.
2. Poiché $A C = C A$, si ha $(A C)^n = A^n C^n$, e $\lVert (A C)^n \rVert^{1/n} \le \lVert A^n \rVert^{1/n} \lVert C^n \rVert^{1/n} \to r(A) r(C)$. Per la somma, siano $a > r(A)$ e $c > r(C)$. Per il @thm:sptr-gelfand esiste $m$ tale che $\lVert A^k \rVert \le m a^k$ e $\lVert C^k \rVert \le m c^k$ per ogni $k \ge 0$. Il teorema binomiale vale per operatori che commutano, quindi
$$ \lVert (A + C)^n \rVert \le \sum_{k=0}^{n} \binom{n}{k} \lVert A^k \rVert \lVert C^{n-k} \rVert \le m^2 (a + c)^n . $$
Dunque $r(A + C) \le a + c$, e $r(A + C) \le r(A) + r(C)$.
3. $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ e $C = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$ soddisfano $A^2 = C^2 = 0$, quindi $r(A) = r(C) = 0$. La somma ha autovalori $\pm 1$, e $A C = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$, quindi $r(A + C) = r(A C) = 1$.
:::

::: solution exr:sptr-self-adjoint
1. $\langle x, (z - T) x \rangle = z \lVert x \rVert^2 - \langle x, T x \rangle$, e $\langle x, T x \rangle$ è reale. Quindi la parte immaginaria è $t \lVert x \rVert^2$ e per la disuguaglianza di Cauchy-Schwarz $|t| \lVert x \rVert^2 \le \lVert x \rVert \lVert (z - T) x \rVert$.
2. Per un vettore unitario $x$, $c = \langle x, T x \rangle \in [a, b]$ e $\lVert (z - T) x \rVert \ge |\langle x, (z - T) x \rangle| = |z - c| \ge \operatorname{dist}(z, [a, b])$. Si estende a tutti gli $x$ per omogeneità.
3. Sia $d = \operatorname{dist}(z, [a, b]) > 0$. Per il punto 2, $z - T$ è iniettivo e la sua immagine è chiusa per il @thm:bop-closed-range. Il suo aggiunto è $\overline{z} - T$ e $\operatorname{dist}(\overline{z}, [a, b]) = d$, quindi anche l'aggiunto è iniettivo e l'immagine di $z - T$ è densa per la @prop:sptr-kernel-range. Dunque $z - T$ è suriettivo, con inverso di norma al più $1/d$.
4. La forma $[x, y] = \langle x, P y \rangle$ è semilineare in $x$, lineare in $y$, soddisfa $[y, x] = \overline{[x, y]}$ poiché $P^* = P$, e $[x, x] \ge 0$. Scegli $\gamma$ con $|\gamma| = 1$ e $\gamma [x, y] = |[x, y]|$. Per $\tau$ reale,
$$ 0 \le [x + \tau \gamma y, x + \tau \gamma y] = [x, x] + 2 \tau \, |[x, y]| + \tau^2 [y, y] . $$
Se $[y, y] > 0$, il discriminante di questo polinomio di secondo grado è al più $0$. Se $[y, y] = 0$, la funzione lineare in $\tau$ non può cambiare segno, quindi $[x, y] = 0$. In entrambi i casi $|[y, x]|^2 \le [x, x] [y, y]$. Prendi vettori unitari $x_n$ con $\langle x_n, T x_n \rangle \to b$, e quindi $[x_n, x_n] \to 0$, e poni $y = P x_n$:
$$ \lVert P x_n \rVert^4 = |[P x_n, x_n]|^2 \le [x_n, x_n] \, \langle P x_n, P^2 x_n \rangle \le [x_n, x_n] \, \lVert P \rVert^3 \to 0 . $$
Quindi $(b - T) x_n \to 0$, $b$ è un autovalore approssimato e $b \in \sigma(T)$. Per $a$, applica questo a $-T$, il cui valore massimo è $-a$.
:::

::: solution exr:sptr-boundary
1. Poiché $\sigma(T)$ è chiuso, $z \in \sigma(T)$ e $\operatorname{dist}(z_n, \sigma(T)) \le |z_n - z|$. Per l'@eq:sptr-distance, $\lVert R(z_n) \rVert \ge 1/|z_n - z| \to \infty$.
2. Questi $y_n$ esistono per la definizione di norma. Scrivi $(z - T) x_n = (z - z_n) x_n + (z_n - T) x_n$, dove $(z_n - T) x_n = y_n / \lVert R(z_n) y_n \rVert$. Quindi $\lVert (z - T) x_n \rVert \le |z - z_n| + 2/\lVert R(z_n) \rVert \to 0$.
3. $\lVert (z - S) x \rVert \ge \big| \lVert S x \rVert - |z| \lVert x \rVert \big| = |1 - |z|| \, \lVert x \rVert$. Quindi un autovalore approssimato di $S$ sta sulla circonferenza e, per la @prop:sptr-boundary, lo stesso vale per ogni punto del bordo di $\sigma(S)$. Dunque $\sigma(S) \cap \mathbb{D}$ è aperto ed è chiuso in $\mathbb{D}$. Contiene $0$, poiché $S$ non è suriettivo. Il disco $\mathbb{D}$ è connesso, quindi $\mathbb{D} \subseteq \sigma(S)$. Poiché $\sigma(S)$ è chiuso e $\lVert S \rVert = 1$, si ha $\sigma(S) = \overline{\mathbb{D}}$.
:::

::: solution exr:sptr-numerical-range-operators
1. Sia $\lVert f \rVert = 1$. Allora $\langle f, M f \rangle = \int_0^1 x |f(x)|^2 \, dx$ e $1 - \langle f, M f \rangle = \int_0^1 (1 - x) |f(x)|^2 \, dx$. Poiché $x > 0$ e $1 - x > 0$ per $0 < x < 1$, ogni integrale è $0$ solo se $f = 0$ quasi ovunque. Quindi entrambi gli integrali sono positivi e $W(M) \subseteq (0, 1)$. Sia $0 < t < 1$ e prendi $n$ tale che $I = [t - \frac{1}{2n}, t + \frac{1}{2n}] \subseteq [0, 1]$. Per $f = \sqrt{n} \, \mathbb{1}_I$ si ha $\lVert f \rVert = 1$ e $\langle f, M f \rangle = n \int_I x \, dx = t$. Quindi $W(M) = (0, 1)$, che non è chiuso. La sua chiusura è $[0, 1] = \sigma(M)$ e i valori $a = 0$ e $b = 1$ del @thm:sptr-self-adjoint non sono raggiunti.
2. Poiché $(S x)_k = x_{k-1}$ con $x_0 = 0$ e $(S^* x)_k = x_{k+1}$,
$$ \langle x, T x \rangle = \sum_{k \ge 2} \overline{x_k} \, x_{k-1} + \sum_{k \ge 1} \overline{x_k} \, x_{k+1} = \sum_{k \ge 1} \overline{x_{k+1}} \, x_k + \overline{\sum_{k \ge 1} \overline{x_{k+1}} \, x_k} , $$
cioè $2 \operatorname{Re} \sum_{k \ge 1} \overline{x_{k+1}} \, x_k$. Per $2 p q \le p^2 + q^2$,
$$ |\langle x, T x \rangle| \le \sum_{k \ge 1} 2 |x_k| |x_{k+1}| \le \sum_{k \ge 1} \big( |x_k|^2 + |x_{k+1}|^2 \big) \le 2 \lVert x \rVert^2 . $$
Se $|\langle x, T x \rangle| = 2 \lVert x \rVert^2$, allora la disuguaglianza centrale è un'uguaglianza, quindi $|x_k| = |x_{k+1}|$ per ogni $k$. Allora $|x_k|$ è costante, dunque è $0$, poiché $x \in \ell^2$. Quindi $|\langle x, T x \rangle| < 2$ per un vettore unitario $x$.
3. Per la parte 2, $\langle u, T u \rangle = 2 \sum_{k=1}^{n-1} \frac1n = \frac{2 (n - 1)}{n}$. Per $v$ ogni termine cambia segno, poiché $(-1)^{k+1} (-1)^k = -1$, quindi $\langle v, T v \rangle = - \frac{2 (n - 1)}{n}$. Sia $n \ge 2$. Allora $u$ e $v$ sono linearmente indipendenti, quindi $x_s = ((1 - s) u + s v)/\lVert (1 - s) u + s v \rVert$ è un vettore unitario per $0 \le s \le 1$ e dipende continuamente da $s$. La funzione $s \mapsto \langle x_s, T x_s \rangle$ è continua e reale, poiché $T$ è autoaggiunto. Per il teorema dei valori intermedi assume ogni valore compreso tra $- \frac{2(n - 1)}{n}$ e $\frac{2(n - 1)}{n}$. Fai tendere $n$ a $\infty$. Con la parte 2, $W(T) = (-2, 2)$.
4. Per la parte 3, i numeri $a$ e $b$ del @thm:sptr-self-adjoint sono $-2$ e $2$, quindi entrambi appartengono a $\sigma(T)$. Un autovettore unitario $x$ relativo a $\pm 2$ darebbe $\langle x, T x \rangle = \pm 2$, in contraddizione con la parte 2. Quindi $\pm 2$ non sono autovalori. Per il @thm:sptr-normal-radius, $T$ non ha spettro residuo, quindi $\pm 2$ appartengono a $\sigma_c(T)$.
:::

::: solution exr:sptr-toeplitz-hausdorff
1. Sia $\alpha = \langle u, T u \rangle$ e $\beta = \langle v, T v \rangle$. Se $v = c u$, allora $|c| = 1$ e $\beta = \alpha$. Altrimenti $E$ ha dimensione $2$. Per $x \in E$, $\langle x, P T x \rangle = \langle P x, T x \rangle = \langle x, T x \rangle$. Quindi il insieme numerico di $P T$ su $E$ è contenuto in $W(T)$ e contiene $\alpha$ e $\beta$. Per l'@exr:cip-numerical-range è convesso, quindi contiene il segmento da $\alpha$ a $\beta$.
2. Per un vettore unitario $x$, $|\langle x, (z - T) x \rangle| = |z - \langle x, T x \rangle| \ge d$, e la disuguaglianza di Cauchy-Schwarz dà $\lVert (z - T) x \rVert \ge d$. Poiché $\langle x, T^* x \rangle = \langle T x, x \rangle$ è il coniugato di $\langle x, T x \rangle$, $W(T^*)$ è il coniugato di $W(T)$, e $\overline{z}$ ha distanza $d$ dalla sua chiusura. Vale lo stesso ragionamento.
3. Per la parte 2 e il @thm:bop-closed-range, $z - T$ è iniettivo con immagine chiusa. Il suo aggiunto $\overline{z} - T^*$ è iniettivo, quindi l'immagine è densa per la @prop:sptr-kernel-range. Dunque $z - T$ è invertibile, e $z \notin \sigma(T)$.
4. Per un vettore unitario $x$, $|\langle x, S x \rangle| \le \lVert x \rVert \lVert S x \rVert = 1$, con uguaglianza solo se $S x$ è un multiplo di $x$, cosa esclusa dall'@ex:sptr-shift-no-eigenvalue. Quindi $W(S) \subseteq \mathbb{D}$, e per la parte 3 $\overline{\mathbb{D}} = \sigma(S) \subseteq \overline{W(S)} \subseteq \overline{\mathbb{D}}$. L'operatore unitario $U = \operatorname{diag}(e^{ikt})$ dà $U^* S U = e^{-it} S$, quindi $W(S)$ è invariante per rotazioni, come nell'@exr:sptr-jordan-three. Sia $w \in \mathbb{D}$. Esiste $p \in W(S)$ tale che $|p| > |w|$, poiché $\overline{W(S)} = \overline{\mathbb{D}}$. La circonferenza di raggio $|p|$ è contenuta in $W(S)$, e $w$ appartiene a una corda di quella circonferenza. Per la parte 1, $w \in W(S)$. Quindi $W(S) = \mathbb{D}$.
:::

::: solution exr:sptr-gelfand-ring
1. Se $\lVert 1 - b \rVert < 1$, la serie di Neumann $\sum_n (1 - b)^n$ converge in $A$, poiché $\lVert (1 - b)^n \rVert \le \lVert 1 - b \rVert^n$, e la sua somma è un inverso di $b$. La dimostrazione del @thm:sptr-closed-bounded funziona allo stesso modo con $z 1 - a$ al posto di $z - T$.
2. L'identità della risolvente e il @lem:sptr-cauchy-riemann valgono con $g(z) = f(R(z))$ per $f \in A^*$, con le stesse dimostrazioni. Se $\sigma(a)$ è vuoto, le medie danno $f(a^{-1}) = 0$ per ogni $f$, quindi $a^{-1} = 0$ per i funzionali normanti, contro $a^{-1} a = 1 \ne 0$. Per la formula, la fattorizzazione nella @prop:sptr-polynomial-mapping dà $z^n \in \sigma(a^n)$ per $z \in \sigma(a)$, quindi $|z|^n \le \lVert a^n \rVert$. La dimostrazione del @thm:sptr-gelfand con $h(z) = z^{n+1} f(R(z))$ dà $|f(a^n)| \le C_\rho \rho^{n+1} \lVert f \rVert$ per $\rho > r(a)$, e quindi $\lVert a^n \rVert \le C_\rho \rho^{n+1}$.
3. Scrivi $\zeta$ per la funzione $z$. In $A$, $w - \zeta$ è invertibile esattamente quando non ha uno zero sulla circonferenza, cioè quando $|w| \ne 1$. Quindi lo spettro in $A$ è la circonferenza. In $B$, per $|w| > 1$ la serie $\sum_n \zeta^n w^{-n-1}$ converge uniformemente sulla circonferenza a $1/(w - \zeta)$, quindi questi $w$ non appartengono allo spettro. Un inverso in $B$ è anche un inverso in $A$, quindi la circonferenza appartiene allo spettro in $B$. Sia $|w| < 1$ e supponiamo che $c \in B$ sia un inverso di $w - \zeta$. Prendi polinomi $p_n \to c$ uniformemente sulla circonferenza. I polinomi $q_n(z) = (w - z) p_n(z) - 1$ tendono a $0$ uniformemente sulla circonferenza. Per il principio del modulo massimo (@cor:cif-maximum-boundary) tendono a $0$ su $\overline{\mathbb{D}}$. Ma $q_n(w) = -1$ per ogni $n$. Quindi lo spettro in $B$ è $\overline{\mathbb{D}}$.
:::

::: solution exr:sptr-volterra-compute
La tabella dà i valori per $N = 800$, arrotondati.

| $n$ | $\lVert V_N^n \rVert$ | $1/n!$ | $\lVert V_N^n \rVert^{1/n}$ | $(1/n!)^{1/n}$ | $n! \, \lVert V_N^n \rVert$ |
| --- | --- | --- | --- | --- | --- |
| $1$ | $0.63662$ | $1$ | $0.6366$ | $1$ | $0.6366$ |
| $2$ | $0.28441$ | $0.5$ | $0.5333$ | $0.7071$ | $0.5688$ |
| $3$ | $0.090812$ | $0.16667$ | $0.4495$ | $0.5503$ | $0.5449$ |
| $5$ | $4.3852 \cdot 10^{-3}$ | $8.3333 \cdot 10^{-3}$ | $0.3376$ | $0.3839$ | $0.5262$ |
| $10$ | $1.4133 \cdot 10^{-7}$ | $2.7557 \cdot 10^{-7}$ | $0.2065$ | $0.2208$ | $0.5129$ |
| $15$ | $3.8897 \cdot 10^{-13}$ | $7.6472 \cdot 10^{-13}$ | $0.1488$ | $0.1557$ | $0.5087$ |
| $20$ | $2.0830 \cdot 10^{-19}$ | $4.1103 \cdot 10^{-19}$ | $0.1164$ | $0.1204$ | $0.5068$ |

1. Il primo valore è $\lVert V \rVert = 2/\pi$ con cinque cifre, come nell'@ex:bop-volterra-norm. Ogni valore è minore della stima $1/n!$, di circa un fattore $2$ per $n$ grandi.
2. Le stime decrescono verso $0$, come dice la @prop:sptr-volterra, ma lentamente. Per la formula di Stirling, $(1/n!)^{1/n}$ si comporta come $e/n$, e le stime seguono da vicino questo andamento.
3. I prodotti decrescono e sembrano stabilizzarsi vicino a $\frac12$. Questa è un'osservazione tratta dalla tabella, e il capitolo non la dimostra.
:::

::: solution exr:sptr-lean
Per la parte 1, una soluzione è

```lean
example {A : Type*} [NormedRing A] [NormedAlgebra ℂ A] [CompleteSpace A] [Nontrivial A]
    (a : A) : ∃ z : ℂ, ¬ IsUnit (algebraMap ℂ A z - a) := by
  obtain ⟨z, hz⟩ := spectrum.nonempty a
  exact ⟨z, hz⟩
```
L'appartenenza `z ∈ spectrum ℂ a` è per definizione l'enunciato `¬ IsUnit (algebraMap ℂ A z - a)`, quindi `hz` ha il tipo richiesto.

Per la parte 2, `[Nontrivial A]` dice che $A$ ha due elementi distinti, quindi $1 \ne 0$; per $A = B(X)$ questo vale esattamente quando $X \ne \{0\}$. `[CompleteSpace A]` corrisponde alla completezza di $X$, poiché $B(X)$ è completo quando lo è $X$. Con $A = B(X)$ e $a = T$, $z \in$ `spectrum ℂ T` dice che $z - T$ non ha inverso in $B(X)$, cioè $z \in \sigma(T)$.
:::
