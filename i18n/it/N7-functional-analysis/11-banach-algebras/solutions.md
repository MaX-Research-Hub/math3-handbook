---
title: Soluzioni
source: content/N7-functional-analysis/11-banach-algebras/solutions.md
source_hash: "53fba117"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gelf-examples
1. $\cos^2 t = \frac12 + \frac14 e^{2 i t} + \frac14 e^{-2 i t}$, quindi $c_0 = \frac12$, $c_{\pm 2} = \frac14$, gli altri coefficienti sono $0$ e la norma è $1$.
2. Prendi $f(t) = 1 - e^{i t} + e^{-i t} = 1 - 2 i \sin t$. Allora $\lVert f \rVert_W = 3$ e $|f(t)| = \sqrt{1 + 4 \sin^2 t} \le \sqrt5$, quindi $\lVert f \rVert_\infty = \sqrt5 \approx 2.236$.
3. La media è il coefficiente $c_0$ di $1/(2 + \cos t)$, che è $\frac{1}{\sqrt3}$.
:::

::: answer chk:gelf-algebras
1. $(1 - a)^{-1} - 1 = \sum_{n \ge 1} a^n$, e $\lVert \sum_{n \ge 1} a^n \rVert \le \sum_{n \ge 1} \lVert a \rVert^n = \lVert a \rVert / (1 - \lVert a \rVert)$.
2. $z - f$ è invertibile in $C[-1, 2]$ esattamente quando non ha uno zero, quindi $\sigma(f) = f([-1, 2]) = [0, 4]$ e $r(f) = 4$. Inoltre $\lVert f^n \rVert^{1/n} = (4^n)^{1/n} = 4$.
3. $N^2 = 0$. Per $z \ne 0$, $(z - N)^{-1} = (z + N) / z^2$, e $N$ non è invertibile. Quindi $\sigma(N) = \{0\}$ e $r(N) = 0$, mentre $\lVert N \rVert = 1$.
:::

::: answer chk:gelf-characters
1. Sia $\varphi$ un carattere. Allora $\varphi(1) = 1$, quindi $\ker \varphi$ è un sottospazio di codimensione $1$ che non contiene $1$. La sua chiusura è un sottospazio che contiene $\ker \varphi$. Non contiene $1$, poiché ogni $a$ con $\lVert 1 - a \rVert < 1$ è invertibile e quindi $\varphi(a) \ne 0$. Dunque la chiusura è $\ker \varphi$.
2. L'ideale $\{ f : f(\frac12) = 0 \}$, cioè il nucleo di $\delta_{1/2}$.
3. No. È un ideale proprio contenuto nell'ideale $\{ f : f(0) = 0 \}$. È più piccolo, poiché $f(s) = s$ appartiene al secondo ideale e non al primo.
:::

::: answer chk:gelf-transform
1. $\hat{x}(e^{i t}) = e^{i t} + e^{-i t} = 2 \cos t$, quindi $\sigma(x) = [-2, 2]$.
2. No. La trasformata $1 + w + w^2$ si annulla in $w = e^{2 \pi i / 3} \in \mathbb{T}$.
3. Per la @prop:gelf-disc e la parte 3 del @thm:gelf-transform, $r(x) = \max_{|w| \le 1} |\sum_n x_n w^n| \ge \sum_n x_n = \lVert x \rVert_1$, con $w = 1$. Inoltre $r(x) \le \lVert x \rVert_1$.
:::

::: answer chk:gelf-c-star
1. $\lVert u \rVert^2 = \lVert u^* u \rVert = \lVert 1 \rVert = 1$, e nello stesso modo $\lVert u^* \rVert = 1$. Sia $z \in \sigma(u)$. Allora $|z| \le 1$, e $z \ne 0$ poiché $u$ è invertibile. Da $z^{-1} - u^{-1} = z^{-1} u^{-1} (u - z)$, si ha $z^{-1} \in \sigma(u^{-1})$, quindi $|z^{-1}| \le \lVert u^* \rVert = 1$. Dunque $|z| = 1$.
2. $\lVert a \rVert^2 = \lVert a^* a \rVert \le \lVert a^* \rVert \lVert a \rVert$, quindi $\lVert a \rVert \le \lVert a^* \rVert$. Applica questa disuguaglianza ad $a^*$, con $(a^*)^* = a$.
3. $h^2 = I$, e $h$ ha autovalori $1$ e $-1$, quindi $\sigma(h) = \{1, -1\}$ e $r(h) = 1$. Poiché $h$ permuta le coordinate, $\lVert h \rVert = 1 = r(h)$.
:::

::: answer chk:gelf-functional-calculus
1. $f(T) = \frac16 P_1 + P_2 = \frac{1}{30} \begin{pmatrix} 10 & -10 \\ -10 & 25 \end{pmatrix}$, con le righe $(\frac13, -\frac13)$ e $(-\frac13, \frac56)$. Poiché $\det T = 6$, $T^{-1} = \frac16 \begin{pmatrix} 2 & -2 \\ -2 & 5 \end{pmatrix}$, la stessa matrice.
2. Su $\sigma(T) \subseteq \mathbb{R}$, $\overline{u} = u$. Quindi $T^* = \overline{u}(T) = u(T) = T$.
3. In $\ell^2$ gli indici partono da $1$, come nel Capitolo 3. Allora $(S^*)^* S^* = S S^* = P$, la proiezione ortogonale su $\{ x : x_1 = 0 \}$ (@prop:bop-shift-isometry). $P$ è positiva, con $P^2 = P$, quindi $|S^*| = P$. L'immagine di $P$ è chiusa, su questa $U (P x) = S^* x$, e $U e_1 = 0$. Poiché $S^* e_1 = 0$, $U = S^*$, che non è unitario.
:::

::: answer chk:gelf-applications
1. $\sigma(T_g) = g([0, 1]) = [0, \frac14]$.
2. $M_g^* M_g = M_{|g|^2} = I$ e $M_g M_g^* = I$, quindi $M_g$ è unitario. Per il @cor:gelf-multiplication, $\sigma(M_g) = \{ e^{i \theta} : 0 \le \theta \le \pi \}$, la semicirconferenza superiore.
3. $(f * f)(x)$ è la lunghezza di $[0, 1] \cap [x - 1, x]$: vale $x$ su $[0, 1]$, $2 - x$ su $[1, 2]$ e $0$ altrove. Inoltre $\varphi_\xi(f) = (1 - e^{-i \xi}) / (i \xi)$. L'integrazione per parti dà $\varphi_\xi(f * f) = (2 e^{-i \xi} - 1 - e^{-2 i \xi}) / \xi^2 = - (1 - e^{-i \xi})^2 / \xi^2$, che è $\varphi_\xi(f)^2$.
:::

## Esercizi

::: solution exr:gelf-inverse-l1
1. $\lVert \frac12 e_1 \rVert_1 = \frac12 < 1$ e $e_1^n = e_n$. Per la @prop:gelf-units-open, l'inverso è $\sum_{n \ge 0} 2^{-n} e_n$. Infatti $(e_0 - \frac12 e_1) * \sum_n 2^{-n} e_n = \sum_n 2^{-n} e_n - \sum_n 2^{-n-1} e_{n+1} = e_0$.
2. In $\ell^1(\mathbb{Z})$, $e_1 - \frac12 e_0 = e_1 * (e_0 - \frac12 e_{-1})$. Qui $e_1$ ha inverso $e_{-1}$, e $e_0 - \frac12 e_{-1}$ ha inverso $\sum_{n \ge 0} 2^{-n} e_{-n}$ come nella parte 1. Quindi l'inverso è $\sum_{n \ge 0} 2^{-n} e_{-n-1}$. In $\ell^1(\mathbb{N})$ il carattere $\varphi_{1/2}$ della @prop:gelf-disc dà $\varphi_{1/2}(e_1 - \frac12 e_0) = 0$. Un elemento invertibile $a$ soddisfa $\varphi(a) \varphi(a^{-1}) = 1$ per ogni carattere, quindi qui $e_1 - \frac12 e_0$ non è invertibile.
:::

::: solution exr:gelf-c2
1. Sia $\epsilon_1 = (1, 0)$ e $\epsilon_2 = (0, 1)$. Per un carattere $\varphi$, $\varphi(\epsilon_j)^2 = \varphi(\epsilon_j)$, $\varphi(\epsilon_1) \varphi(\epsilon_2) = \varphi(0) = 0$, e $\varphi(\epsilon_1) + \varphi(\epsilon_2) = \varphi(1) = 1$. Quindi uno dei valori è $1$ e l'altro $0$, e $\varphi(a) = a_1$ oppure $\varphi(a) = a_2$. Le due applicazioni sono caratteri, quindi $\Delta(\mathbb{C}^2)$ ha due punti, e $\sigma(a) = \{a_1, a_2\}$ per la parte 2 del @thm:gelf-transform.
2. Sia $E_{j k}$ la matrice con $1$ al posto $(j, k)$ e $0$ altrove, e sia $\varphi$ un carattere. Poiché $E_{1 2}^2 = 0$, $\varphi(E_{1 2}) = 0$, e nello stesso modo $\varphi(E_{2 1}) = 0$. Allora $\varphi(E_{1 1}) = \varphi(E_{1 2}) \varphi(E_{2 1}) = 0$, $\varphi(E_{2 2}) = \varphi(E_{2 1}) \varphi(E_{1 2}) = 0$, e $\varphi(I) = \varphi(E_{1 1} + E_{2 2}) = 0$. Ma per un carattere $\varphi(I) = 1$.
:::

::: solution exr:gelf-c-star-ck
1. $f \mapsto \overline{f}$ è semilineare, $\overline{\overline{f}} = f$ e $\overline{f g} = \overline{g} \, \overline{f}$. Inoltre $\lVert \overline{f} f \rVert_\infty = \max |f|^2 = \lVert f \rVert_\infty^2$.
2. L'applicazione è semilineare e $(x^*)^* = x$. Per il prodotto, $((x * y)^*)_n = \sum_k \overline{x_k} \, \overline{y_{-n-k}} = \sum_k (x^*)_{-k} (y^*)_{n+k} = (y^* * x^*)_n$. La norma si conserva, poiché $x^*$ ha gli stessi moduli di $x$. Per $x = e_0 + e_1 - e_2$, si ha $x^* = e_0 + e_{-1} - e_{-2}$. Il prodotto di $1 + w - w^2$ e $1 + w^{-1} - w^{-2}$ è $3 - w^2 - w^{-2}$, quindi $x^* x = 3 e_0 - e_2 - e_{-2}$. Allora $\lVert x^* x \rVert_1 = 5$ e $\lVert x \rVert_1^2 = 9$. Quindi $\ell^1(\mathbb{Z})$ non è una C\*-algebra con questa involuzione.
:::

::: solution exr:gelf-weighted
1. L'applicazione $x \mapsto (2^{|n|} x_n)$ è un'isometria di $\ell^1_\omega(\mathbb{Z})$ su $\ell^1(\mathbb{Z})$, quindi lo spazio è completo. Poiché $2^{|n|} \le 2^{|k|} \, 2^{|n - k|}$, il calcolo della Sezione 11.1 dà $\lVert x * y \rVert_\omega \le \lVert x \rVert_\omega \lVert y \rVert_\omega$. L'unità è $e_0$, di norma $1$.
2. Sia $\varphi$ un carattere e $w = \varphi(e_1)$. Allora $w \ne 0$, poiché $e_1$ ha l'inverso $e_{-1}$. Per il @lem:gelf-character-norm, $|w|^n = |\varphi(e_n)| \le \lVert e_n \rVert_\omega = 2^{|n|}$ per ogni $n \in \mathbb{Z}$. Con $n \to \infty$ ottieni $|w| \le 2$, e con $n \to -\infty$ ottieni $|w| \ge \frac12$. Le successioni finite sono dense e $\varphi$ è continua, quindi $\varphi(x) = \sum_n x_n w^n$. Viceversa, per $\frac12 \le |w| \le 2$ si ha $|w^n| \le 2^{|n|}$, quindi la serie converge assolutamente, ed è moltiplicativa per il raggruppamento della Sezione 11.1. Per la parte 2 del @thm:gelf-transform, $\sigma(e_1) = \{ w : \frac12 \le |w| \le 2 \}$.
3. La trasformata $2 - w$ si annulla in $w = 2$, quindi $2 e_0 - e_1$ non è invertibile in $\ell^1_\omega(\mathbb{Z})$. Su $\mathbb{T}$, $2 - w$ non ha zeri, quindi è invertibile in $\ell^1(\mathbb{Z})$, con inverso $\sum_{n \ge 0} 2^{-n-1} e_n$. Questo inverso ha $\lVert \cdot \rVert_\omega = \sum_n \frac12 = \infty$.
:::

::: solution exr:gelf-bidisc
1. La dimostrazione per $\ell^1(\mathbb{N})$ funziona con coppie di indici: le somme doppie convergono assolutamente e si possono riordinare. L'unità è $e_{0 0}$.
2. Sia $\varphi$ un carattere, $w_1 = \varphi(e_{1 0})$ e $w_2 = \varphi(e_{0 1})$. Poiché $e_{1 0}^n = e_{n 0}$ ha norma $1$, si ha $|w_1|^n \le 1$ e quindi $|w_1| \le 1$, e allo stesso modo $|w_2| \le 1$. Poiché $e_{j k} = e_{1 0}^j e_{0 1}^k$, si ha $\varphi(e_{j k}) = w_1^j w_2^k$, e la continuità dà la formula. Viceversa, ogni punto del bidisco chiuso determina un carattere, per convergenza assoluta e riordinamento. L'applicazione dal bidisco a $\Delta$ è iniettiva, poiché $\varphi(e_{1 0})$ e $\varphi(e_{0 1})$ determinano il punto. È continua per la topologia debole\*, poiché ogni $\varphi(x)$ è limite uniforme di polinomi in $w_1$ e $w_2$. Per il @thm:tcpt-homeomorphism è un omeomorfismo.
3. No. La sua trasformata $1 - \frac12 w_1 - \frac12 w_2$ si annulla in $(1, 1)$.
:::

::: solution exr:gelf-cos-squared
1. $(2 + \cos t)^2$ appartiene a $W$ e non ha zeri, quindi $f \in W$ per il @thm:gelf-wiener. Inoltre $f$ è il prodotto di $1/(2 + \cos t)$ con se stesso, che appartiene a $W$ per l'@eq:gelf-two-plus-cos, e $W$ è chiusa rispetto ai prodotti per l'@eq:gelf-product.
2. Per l'@eq:gelf-product, $c_n = \frac13 \sum_k (-r)^{|k| + |n - k|}$. Sia $n \ge 0$. Per $0 \le k \le n$ l'esponente è $n$, e questi valori di $k$ sono $n + 1$. Per $k = -j$ e $k = n + j$ con $j \ge 1$ è $n + 2j$. Quindi
$$ c_n = \frac13 (-r)^n \Big( n + 1 + \frac{2 r^2}{1 - r^2} \Big) = \frac13 (-r)^n \Big( n + \frac{1 + r^2}{1 - r^2} \Big) . $$
Qui $1 + r^2 = 8 - 4 \sqrt3 = 4r$ e $1 - r^2 = 4 \sqrt3 - 6 = 2 \sqrt3 \, r$, quindi la frazione vale $\frac{2}{\sqrt3}$. Questo dà la formula per $n \ge 0$, e $c_{-n} = c_n$ poiché $f$ è pari. Numericamente $c_0 = 0.384900$, $c_1 = -0.192450$ e $c_2 = 0.075499$.
3. $(-1)^n c_n = |c_n|$, quindi $\lVert f \rVert_W = \sum_n (-1)^n c_n = f(\pi) = 1$.
:::

::: solution exr:gelf-not-dense
1. $\hat{x}(e^{i t}) = \sum_n x_n e^{i n t}$ converge uniformemente, e $\frac{1}{2 \pi} \int_0^{2 \pi} e^{i n t} \, dt = 0$ per $n \ge 1$. Quindi la media è $x_0 = \hat{x}(0)$.
2. Supponi che $\lVert \hat{x} - g \rVert_\infty < \frac12$. Poiché $g(0) = 0$, si ha $|\hat{x}(0)| < \frac12$. Sulla circonferenza $g = 1$, quindi $\operatorname{Re} \hat{x}(e^{i t}) > \frac12$, e la media della parte 1 ha parte reale $> \frac12$. Questo contraddice $|\hat{x}(0)| < \frac12$. Quindi $g \in C(\overline{\mathbb{D}})$ ha distanza almeno $\frac12$ dall'immagine.
:::

::: solution exr:gelf-c1
1. $(f g)' = f' g + f g'$, quindi $\lVert f g \rVert \le \lVert f \rVert_\infty \lVert g \rVert_\infty + \lVert f' \rVert_\infty \lVert g \rVert_\infty + \lVert f \rVert_\infty \lVert g' \rVert_\infty \le \lVert f \rVert \lVert g \rVert$. Se $(f_n)$ è una successione di Cauchy, allora $f_n \to f$ e $f_n' \to h$ uniformemente, e $f_n(x) = f_n(0) + \int_0^x f_n'$ dà $f(x) = f(0) + \int_0^x h$. Quindi $f \in A$, $f' = h$ e $f_n \to f$ in $A$. L'unità è $1$, con norma $1$.
2. Ogni $\delta_s$ è un carattere. Sia $\varphi$ un carattere e $s = \varphi(u)$. Per $z \notin [0, 1]$, $z - u$ ha inverso $1/(z - x)$ in $A$, quindi $\varphi(u) \ne z$ e $s \in [0, 1]$. Allora $\varphi(p) = p(s)$ per ogni polinomio $p$. I polinomi sono densi in $A$: dato $f$ e $\varepsilon > 0$, prendi un polinomio $q$ con $\lVert f' - q \rVert_\infty < \varepsilon$ (@thm:sw-stone-weierstrass), e $p(x) = f(0) + \int_0^x q$. Allora $\lVert f - p \rVert < 2 \varepsilon$. Poiché $\varphi$ è continua (@lem:gelf-character-norm), $\varphi = \delta_s$.
3. $\hat{u} = u$ su $[0, 1]$, quindi $r(u) = \lVert \hat{u} \rVert_\infty = 1$, mentre $\lVert u \rVert = 1 + 1 = 2$.
:::

::: solution exr:gelf-exponential
1. $\sum_n \lVert a^n \rVert / n! \le e^{\lVert a \rVert}$, quindi la serie converge assolutamente. Il prodotto di Cauchy di due serie assolutamente convergenti e la formula binomiale, che vale poiché $a b = b a$, danno $e^a e^b = \sum_n \sum_k \frac{a^k b^{n-k}}{k! \, (n - k)!} = e^{a + b}$. Dunque $e^a e^{-a} = e^0 = 1$.
2. Per un carattere $\varphi$, la continuità dà $\varphi(e^a) = \sum_n \varphi(a)^n / n! = e^{\varphi(a)}$. Per la parte 2 del @thm:gelf-transform, $\sigma(e^a) = \{ e^{\varphi(a)} : \varphi \in \Delta(A) \} = \{ e^z : z \in \sigma(a) \}$.
3. L'involuzione conserva la norma (@chk:gelf-c-star), quindi è continua, e $(e^{i h})^* = \sum_n (-i h)^n / n! = e^{-i h}$. La sottoalgebra chiusa generata da $1$ e $h$ è commutativa, e qui la parte 1 dà $e^{i h} e^{-i h} = 1 = e^{-i h} e^{i h}$.
:::

::: solution exr:gelf-polar
1. $T^* T$ è la matrice diagonale con elementi $0$ e $1$, una proiezione, quindi $|T| = T^* T$. La sua immagine è generata da $e_2$, con $U e_2 = T e_2 = e_1$, e $U e_1 = 0$. Dunque $U = T$, e $T = T |T|$.
2. $M_g^* M_g = M_{|g|^2}$, e $M_{|g|}$ è positivo con questo quadrato, quindi $|M_g| = M_{|g|}$ per la parte 1 della @prop:gelf-square-root. Sia $Z = \{ g = 0 \}$, e sia $v = g / |g|$ fuori da $Z$ e $v = 0$ su $Z$. Allora $U = M_v$. Infatti $M_v M_{|g|} = M_g$. La chiusura dell'immagine di $M_{|g|}$ è l'insieme delle $f$ con $f = 0$ su $Z$: per queste $f$, $f_n = f \, \mathbf{1}_{\{|g| > 1/n\}} / |g|$ dà $M_{|g|} f_n \to f$. Su questa chiusura $M_v$ conserva la norma, e $M_v = 0$ sul suo complemento ortogonale.
3. Sia $T$ normale. Allora $T^* T$ è normale, e $|T| = f(T^* T)$ appartiene a $C^*(T)$, che è commutativa. Quindi $|T|$ commuta con $T$ e con $|T|^{-1}$, e $|T| U = |T| T |T|^{-1} = T = U |T|$. Viceversa, sia $U |T| = |T| U$, con $U$ unitario per la parte 3 della @prop:gelf-square-root. Passando agli aggiunti, $|T| U^* = U^* |T|$. Allora $T T^* = U |T| \, |T| U^* = |T| U U^* |T| = |T|^2 = T^* T$.
:::

::: solution exr:gelf-real-mazur
1. Il prodotto è associativo, commutativo e bilineare sui complessi, con $i (x + i y) = - y + i x$ e l'unità $1 + i 0$. Poni $\lVert x + i y \rVert_0 = \lVert x \rVert + \lVert y \rVert$. Allora $\lVert z w \rVert_0 \le \lVert z \rVert_0 \lVert w \rVert_0$ per la disuguaglianza triangolare. Il vettore $e^{i \theta} (x + i y)$ è $(x \cos \theta - y \sin \theta) + i (x \sin \theta + y \cos \theta)$, quindi $\lVert z \rVert_1 = \sup_\theta \lVert e^{i \theta} z \rVert_0$. Dunque $\lVert \lambda z \rVert_1 = |\lambda| \lVert z \rVert_1$ per $\lambda \in \mathbb{C}$, e $\lVert z \rVert_0 \le \lVert z \rVert_1 \le 2 \lVert z \rVert_0$, per cui la norma è completa. Inoltre $\lVert e^{i \theta} z w \rVert_0 \le \lVert e^{i \theta} z \rVert_0 \lVert w \rVert_0 \le \lVert z \rVert_1 \lVert w \rVert_1$. La norma $\lVert z \rVert_2 = \sup \{ \lVert z w \rVert_1 : \lVert w \rVert_1 \le 1 \}$ è submoltiplicativa, ha $\lVert 1 \rVert_2 = 1$ e soddisfa $\lVert z \rVert_1 / \lVert 1 \rVert_1 \le \lVert z \rVert_2 \le \lVert z \rVert_1$.
2. Sia $z = \alpha + i \beta$ e $q = a^2 - 2 \alpha a + \alpha^2 + \beta^2 \in A$. Allora $q = (a - z)(a - \overline{z})$ in $B$. Se $q \ne 0$, allora $q$ è invertibile in $A$, dunque in $B$, e $a - z$ è invertibile in $B$, poiché $B$ è commutativa. Questo contraddice $z \in \sigma_B(a)$. Quindi $q = 0$. Lo spettro $\sigma_B(a)$ non è vuoto per la @prop:gelf-spectrum.
3. Sia $a \in A$ e $\alpha + i \beta \in \sigma_B(a)$. Se $\beta = 0$, allora $(a - \alpha)^2 = 0$, e $a = \alpha 1$, poiché $A$ non ha divisori dello zero. Se $\beta \ne 0$, allora $j = (a - \alpha) / \beta$ soddisfa $j^2 = -1$. Quindi o $A = \mathbb{R} 1$, oppure $A$ contiene qualche $j$ con $j^2 = -1$. Nel secondo caso, ogni $a \notin \mathbb{R} 1$ è della forma $\alpha + \beta j'$ con $j'^2 = -1$. Allora $(j' - j)(j' + j) = 0$, quindi $j' = \pm j$, e $A = \mathbb{R} 1 + \mathbb{R} j$, che è isomorfa a $\mathbb{C}$.
:::

::: solution exr:gelf-isometric-transform
1. Se la trasformata conserva la norma, allora $\lVert a^2 \rVert = \lVert \hat{a}^2 \rVert_\infty = \lVert \hat{a} \rVert_\infty^2 = \lVert a \rVert^2$. Viceversa, per induzione ottieni $\lVert a^{2^k} \rVert = \lVert a \rVert^{2^k}$. Quindi $r(a) = \lim_k \lVert a^{2^k} \rVert^{2^{-k}} = \lVert a \rVert$ per la @prop:gelf-radius, e $\lVert \hat{a} \rVert_\infty = r(a)$ per la parte 3 del @thm:gelf-transform.
2. Per $u(x) = x$, $\lVert u^2 \rVert = 1 + 2 = 3$, e $\lVert u \rVert^2 = 4$.
:::

::: solution exr:gelf-wiener-two
Usa $\ell^1(\mathbb{Z}^2)$, le famiglie $(x_{m n})$ con $\sum |x_{m n}| < \infty$ e il prodotto $(x * y)_{m n} = \sum_{j, k} x_{j k} \, y_{m - j, \, n - k}$. Come nella Sezione 11.1, è un'algebra di Banach commutativa con unità $e_{0 0}$. Sia $\varphi$ un carattere, $w_1 = \varphi(e_{1 0})$ e $w_2 = \varphi(e_{0 1})$. Poiché $e_{1 0}$ e il suo inverso $e_{-1, 0}$ hanno norma $1$, si ha $|w_1| \le 1$ e $|w_1^{-1}| \le 1$, quindi $|w_1| = 1$, e allo stesso modo $|w_2| = 1$. Per continuità, $\varphi(x) = \sum x_{m n} w_1^m w_2^n$, e ogni punto di $\mathbb{T}^2$ determina un carattere. Con $w_1 = e^{i s}$ e $w_2 = e^{i t}$, la trasformata di $x = (c_{m n})$ è $f(s, t) \ne 0$. Per la parte 4 del @thm:gelf-transform, $x$ ha un inverso $y$. Applicando il carattere in $(s, t)$ a $x * y = e_{0 0}$ ottieni $f(s, t) \sum y_{m n} e^{i (m s + n t)} = 1$.
:::

::: solution exr:gelf-c-star-norm
1. Se $z - a$ ha l'inverso $b$, allora $\pi(b)$ è l'inverso di $z - \pi(a)$, poiché $\pi(1) = 1$. Quindi $\sigma(\pi(a)) \subseteq \sigma(a)$ e $r(\pi(a)) \le r(a)$.
2. $a^* a$ e $\pi(a^* a) = \pi(a)^* \pi(a)$ sono autoaggiunti. Per l'@eq:gelf-c-star e la parte 2 della @prop:gelf-self-adjoint-real, $\lVert \pi(a) \rVert^2 = \lVert \pi(a^* a) \rVert = r(\pi(a^* a)) \le r(a^* a) = \lVert a^* a \rVert = \lVert a \rVert^2$.
3. Se due norme rendono l'algebra una C\*-algebra, l'applicazione identità è un'applicazione come nella parte 2 nei due versi. Quindi ciascuna norma è al più l'altra.
:::

::: solution exr:gelf-gelfand1941
1. Per la parte 1 della @prop:gelf-maximal, gli ideali massimali sono i nuclei dei caratteri. Quindi $a$ appartiene al radicale esattamente quando $\varphi(a) = 0$ per ogni carattere, cioè quando $\hat{a} = 0$. Per la parte 3 del @thm:gelf-transform e la @prop:gelf-radius, questo vale esattamente quando $\lVert a^n \rVert^{1/n} \to 0$.
2. La sostituzione $y \mapsto x - y$ dà $f * g = g * f$. Per il teorema di Fubini, $\int_0^1 |f * g| \le \int_0^1 |g(y)| \int_y^1 |f(x - y)| \, dx \, dy \le \lVert f \rVert_1 \lVert g \rVert_1$. L'associatività segue nello stesso modo.
3. Per induzione, $|f^{* n}(x)| \le \lVert f \rVert_\infty^n x^{n-1} / (n - 1)!$: il passo induttivo è $\int_0^x \lVert f \rVert_\infty \lVert f \rVert_\infty^n y^{n-1} / (n - 1)! \, dy = \lVert f \rVert_\infty^{n+1} x^n / n!$. Integra su $[0, 1]$.
4. La norma è submoltiplicativa, poiché $\lVert f * g + \lambda g + \mu f \rVert_1 + |\lambda \mu| \le (\lVert f \rVert_1 + |\lambda|)(\lVert g \rVert_1 + |\mu|)$, e l'unità è $(0, 1)$. Sia $\varphi$ un carattere. Per $f$ limitata, la parte 3 e il @lem:gelf-character-norm danno $|\varphi(f, 0)|^n = |\varphi(f^{* n}, 0)| \le \lVert f \rVert_\infty^n / n!$. Quindi $|\varphi(f, 0)| \le \lVert f \rVert_\infty (n!)^{-1/n} \to 0$. Le funzioni limitate sono dense in $L^1[0, 1]$ e $\varphi$ è continua, dunque $\varphi(f, 0) = 0$ per ogni $f$, e $\varphi(f, \lambda) = \lambda$. Il radicale è il nucleo di questo unico carattere, $L^1[0, 1] \times \{0\}$. Un carattere $\psi$ di $L^1[0, 1]$ darebbe il carattere $(f, \lambda) \mapsto \psi(f) + \lambda$ di $A_1$, che non è di questa forma. Quindi $L^1[0, 1]$ non ha nessun carattere.
:::

::: solution exr:gelf-gelfandnaimark1943
1. Per $h = h^*$ e $t$ reale, $\lVert h + i t \rVert^2 = \lVert (h - i t)(h + i t) \rVert = \lVert h^2 + t^2 \rVert \le \lVert h \rVert^2 + t^2$. Scrivi $\omega(h) = \alpha + i \beta$. Allora $\alpha^2 + (\beta + t)^2 = |\omega(h + i t)|^2 \le \lVert h \rVert^2 + t^2$, quindi $2 \beta t \le \lVert h \rVert^2$ per ogni $t$, e $\beta = 0$. Per $p = a^* a$ con $\lVert p \rVert \le 1$, $\sigma(p) \subseteq [0, 1]$, quindi $\lVert 1 - p \rVert = r(1 - p) \le 1$ per la parte 2 della @prop:gelf-self-adjoint-real. Allora $1 - \omega(p) = \omega(1 - p) \le 1$, e $\omega(p) \ge 0$. Per omogeneità ottieni $\omega(a^* a) \ge 0$ per ogni $a$.
2. $\omega((a + \lambda b)^* (a + \lambda b)) \ge 0$ per ogni $\lambda \in \mathbb{C}$. Con $\lambda = 1$ e $\lambda = i$ ottieni $\omega(b^* a) = \overline{\omega(a^* b)}$, e allora la dimostrazione della disuguaglianza di Cauchy-Schwarz dà $|\omega(a^* b)|^2 \le \omega(a^* a) \, \omega(b^* b)$. Per questa disuguaglianza, $N$ è l'insieme degli $a$ tali che $\omega(c^* a) = 0$ per ogni $c \in A$, quindi è un sottospazio. Per $a \in N$ e $b \in A$, $\omega((b a)^* (b a)) = \omega((b^* b a)^* a) = 0$.
3. $\sigma(a^* a) \subseteq [0, \lVert a \rVert^2]$, poiché $r(a^* a) = \lVert a^* a \rVert = \lVert a \rVert^2$. Sia $C$ la sottoalgebra chiusa generata da $1$ e $a^* a$, che è una C\*-algebra commutativa, e $k = \lVert a \rVert^2 - a^* a$. La dimostrazione del @lem:gelf-permanence funziona in $A$ al posto di $B(H)$, quindi $\sigma_C(k) = \sigma(k) \subseteq [0, \lVert a \rVert^2]$. Per il @thm:gelf-naimark esiste un elemento autoaggiunto $c \in C$ con $\hat{c} = \sqrt{\hat{k}}$, quindi $c^2 = k$. Allora $\lVert a \rVert^2 b^* b - b^* a^* a b = (c b)^* (c b)$, e la parte 1 dà la disuguaglianza.
4. Per la parte 3, $\lVert [a b] \rVert^2 = \omega(b^* a^* a b) \le \lVert a \rVert^2 \lVert [b] \rVert^2$. Quindi $\pi_\omega(a)$ è ben definito su $A / N$, ha norma al più $\lVert a \rVert$, e si estende a $H_\omega$. È lineare e moltiplicativo in $a$. Inoltre $\langle [c], \pi_\omega(a) [b] \rangle = \omega(c^* a b) = \langle \pi_\omega(a^*) [c], [b] \rangle$, e $\langle [1], \pi_\omega(a) [1] \rangle = \omega(a)$.
5. La trasformata di $a^* a$ in $C$ assume il valore $\lVert a^* a \rVert = \lVert a \rVert^2$ in un carattere $\psi$ di $C$, poiché $\sigma(a^* a) \subseteq [0, \lVert a \rVert^2]$ contiene $r(a^* a)$. Qui $\lVert \psi \rVert = 1 = \psi(1)$ per il @lem:gelf-character-norm. Per la forma complessa del @thm:hahn-norming (parte 3 dell'@exr:hahn-complex-real), $\psi$ si estende a un'applicazione lineare $\omega$ su $A$ con $\lVert \omega \rVert = 1$, uno stato. Allora $\lVert \pi_\omega(a) [1] \rVert^2 = \omega(a^* a) = \lVert a \rVert^2$ e $\lVert [1] \rVert^2 = \omega(1) = 1$, quindi $\lVert \pi_\omega(a) \rVert \ge \lVert a \rVert$. Con la parte 4, la somma diretta $\pi(a) = \bigoplus_\omega \pi_\omega(a)$ su $\bigoplus_\omega H_\omega$ soddisfa $\lVert \pi(a) \rVert = \sup_\omega \lVert \pi_\omega(a) \rVert = \lVert a \rVert$.
:::

::: solution exr:gelf-fft-aliasing
1. Come nella Sezione 11.1, con $s = \sqrt{a^2 - 1}$ e $r = a - s$, le radici di $z^2 + 2 a z + 1$ sono $-r$ e $-1/r$, e $1/r - r = 2 s$. Quindi $\frac{1}{a + \cos t} = \frac{1}{s} \sum_n (-r)^{|n|} e^{i n t}$.
2. Chiama `Inverse(Seq{Lo: -1, C: []float64{0.5, 2, 0.5}}, N)` e confronta l'elemento per $n = 0$ con $1/\sqrt3$. L'errore è $\sum_{m \ne 0} d_{m N} = \frac{2}{\sqrt3} \frac{r^N}{1 - r^N}$, poiché $N$ è pari.

| $N$ | errore in $d_0$ | formula |
| --- | --- | --- |
| $4$ | $5.983064 \cdot 10^{-3}$ | $5.983064 \cdot 10^{-3}$ |
| $8$ | $3.068319 \cdot 10^{-5}$ | $3.068319 \cdot 10^{-5}$ |
| $16$ | $8.15283 \cdot 10^{-10}$ | $8.15283 \cdot 10^{-10}$ |
| $32$ | $0$ | $5.76 \cdot 10^{-19}$ |

Per $N = 32$ l'errore è più piccolo dell'arrotondamento in doppia precisione.
3. Per $a = 1.01$, $s = 0.141774$ e $r = 0.868226$. L'errore è $\frac{2}{s} \frac{r^N}{1 - r^N}$: è $1.97 \cdot 10^{-7}$ per $N = 128$ e $2.75 \cdot 10^{-15}$ per $N = 256$. Quindi $N = 256$. Gli zeri $-r$ e $-1/r$ sono ora vicini alla circonferenza, quindi i coefficienti decrescono lentamente e il fattore $1/s \approx 7.05$ è grande.
:::

::: solution exr:gelf-lean
```lean
import Mathlib.Analysis.Normed.Algebra.GelfandFormula
import Mathlib.Analysis.Complex.Basic

open Filter Topology ENNReal

example {A : Type*} [NormedRing A] [NormedAlgebra ℂ A] [CompleteSpace A] (a : A) :
    Tendsto (fun n : ℕ => (‖a ^ n‖₊ : ℝ≥0∞) ^ (1 / n : ℝ)) atTop
      (𝓝 (spectralRadius ℂ a)) :=
  spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius a

example {A : Type*} [NormedRing A] [NormedAlgebra ℂ A] [CompleteSpace A] [NormOneClass A]
    (a : A) (n : ℕ) :
    spectralRadius ℂ a ≤ (‖a ^ (n + 1)‖₊ : ℝ≥0∞) ^ (1 / (n + 1) : ℝ) := by
  simpa using spectrum.spectralRadius_le_pow_nnNorm_pow_one_div ℂ a n
```

Mathlib prende il raggio spettrale in `ℝ≥0∞`, quindi anche le norme sono lette lì. Il secondo enunciato è la disuguaglianza $r(a) \le \lVert a^{n+1} \rVert^{1/(n+1)}$, che segue dal fatto che $z^{n+1} \in \sigma(a^{n+1})$ per $z \in \sigma(a)$, e `NormOneClass A` è la condizione $\lVert 1 \rVert = 1$ della @def:gelf-banach-algebra.
:::
