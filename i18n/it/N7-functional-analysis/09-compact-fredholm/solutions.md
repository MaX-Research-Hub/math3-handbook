---
title: Soluzioni
source: content/N7-functional-analysis/09-compact-fredholm/solutions.md
source_hash: "9ba8d2e9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fred-examples
1. Qui $\int_0^1 y \cdot y \, dy = \frac13$, quindi $(1 - \frac{\lambda}{3}) c = \frac13$ e $c = \frac{1}{3 - \lambda}$. La soluzione è $f = x + \frac{\lambda x}{3 - \lambda} = \frac{3 x}{3 - \lambda}$.
2. Sì, poiché $\int_0^1 y (y^2 - \frac12) \, dy = \frac14 - \frac14 = 0$. Le soluzioni sono $f = x^2 - \frac12 + t x$ per $t \in \mathbb{K}$.
3. $B_{11} = \int_0^1 1 = 1$, $B_{12} = B_{21} = \int_0^1 x \, dx = \frac12$ e $B_{22} = \int_0^1 x^2 \, dx = \frac13$.
:::

::: answer chk:fred-compact
1. Sì, di rango $1$: l'operatore è $x \mapsto f_1(x) \, y_1$ con $f_1(x) = x_1$ e $y_1 = e_1 + e_2$.
2. Sì. $Q^{-1}$ e $Q$ sono limitati, quindi $Q^{-1} T Q$ è compatto per la @prop:fred-ideal.
3. $S^* S = I$, che non è compatto, poiché la palla unitaria chiusa di $\ell^2$ non è compatta (@cor:nsp-compact-ball). $S S^* x = (0, x_2, x_3, \ldots)$, quindi $(I - S S^*) x = x_1 e_1$. Questo operatore ha rango $1$ ed è compatto.
:::

::: answer chk:fred-schauder
1. Per $y \in \ell^1$ e $x \in c_0$, $(D' y)(x) = y(D x) = \sum_n y_n x_n / n$. Quindi $D'$ è l'operatore diagonale su $\ell^1$ con gli elementi $1/n$. È compatto, per il @thm:fred-schauder o per l'@exr:fred-diagonal.
2. $c = \int_0^1 x \, d\delta_{1/2}(x) = \frac12$, quindi $A' \delta_{1/2}$ è la misura con densità $\frac{y}{2}$.
3. $S'$ non è compatto, per il viceversa nel @thm:fred-schauder. Per l'osservazione dopo la dimostrazione, nemmeno $S^*$, lo shift a sinistra, è compatto. Direttamente, $S^* e_{n+1} = e_n$ e $(e_n)$ non ha sottosuccessioni convergenti.
:::

::: answer chk:fred-riesz
1. $z - T = 0$, quindi il suo nucleo è tutto lo spazio, di dimensione infinita. Non c'è contraddizione, poiché $\frac12 I$ non è compatto su uno spazio di dimensione infinita (@cor:nsp-compact-ball).
2. $e_2$: $(I - T) e_2 = -e_1 \ne 0$ e $(I - T)^2 e_2 = -(I - T) e_1 = 0$.
3. $(z - T)^2 = z^2 - 2 z T + T^2 = z^2 (I - \frac{2}{z} T)$. Quindi $T_2 = \frac{2}{z} T$, e $T_2 = 2 T$ per $z = 1$.
:::

::: answer chk:fred-alternative
1. Sì. $T'$ è compatto sullo spazio di Banach $X^*$ per il @thm:fred-schauder. Per la parte 2 del @thm:fred-alternative, $\dim \ker(z - T') = \dim \ker(z - T) = 0$. Quindi $z - T'$ è iniettivo, ed è suriettivo per la parte 1, applicata a $T'$.
2. La condizione è $\int_0^1 y (a + y) \, dy = \frac{a}{2} + \frac13 = 0$, quindi $a = -\frac23$.
3. Il sistema è $(I - \lambda u v^{\mathsf{T}}) f = g$ con $u_i = x_i$ e $v_j = w_j x_j$, e il suo determinante è $1 - \lambda \sum_j w_j x_j^2 = 1 - 2 (\frac13 + \frac{h^2}{6}) = \frac{1 - h^2}{3}$. È $0$ solo per $h = 1$, cioè per $n = 2$ nodi.
:::

::: answer chk:fred-spectrum
1. Sì. L'operatore diagonale su $\ell^2$ con gli elementi $1/n$ è compatto. I suoi autovalori sono i numeri $1/n$, e $0$ appartiene allo spettro per la parte 3 del @thm:fred-spectrum. Per la parte 1 non ci sono altri punti. L'intervallo $[0, 1]$ non è numerabile, quindi non è lo spettro di un operatore compatto, per la parte 2.
2. Se $T x = z x$ con $x \ne 0$, allora $z x = T^2 x = z^2 x$, quindi $z = 0$ oppure $z = 1$. Per la parte 1 del @thm:fred-spectrum, $\sigma(T) \subseteq \{0, 1\}$. Su uno spazio di dimensione infinita $\sigma(T)$ è $\{0\}$ oppure $\{0, 1\}$, mentre su uno spazio di dimensione finita non nullo può essere anche $\{1\}$, nel caso $T = I$. Un vettore $y$ appartiene all'immagine di $T$ esattamente quando $T y = y$, quindi l'immagine è $\ker(I - T)$, di dimensione finita per il @thm:fred-riesz.
3. Solo per $\lambda = \pi^2$. Per $\lambda \ne n^2 \pi^2$ la soluzione è unica, ed è $\frac{\sin(\pi x)}{1 - \lambda / \pi^2}$. Il nucleo di $K$ è simmetrico e reale, quindi $K^* = K$. Per $\lambda = n^2 \pi^2$ l'equazione ha soluzione esattamente quando $\sin(\pi x)$ è ortogonale a $\sin(n \pi x)$, per la @prop:fred-solvability. La condizione manca solo per $n = 1$.
:::

::: answer chk:fred-index
1. $P$ non è un operatore di Fredholm, poiché il suo nucleo, l'insieme degli $x$ con $x_1 = 0$, ha dimensione infinita. $I - P$ ha nucleo generato da $e_1$ e immagine di codimensione $1$, quindi è un operatore di Fredholm di indice $0$.
2. Sì. L'indice è $0$ e il nucleo è $\{0\}$, quindi il cokernel è $\{0\}$ e $F$ è suriettivo. Il suo inverso è limitato per il @thm:omap-bounded-inverse.
3. Sì. La restrizione è $F \iota$, dove $\iota$ è l'inclusione di $X_1$, di indice $-c$. Per la @prop:fred-index-product l'indice è $\operatorname{ind} F - c$.
:::

::: answer chk:fred-fixed-point
1. La norma, la radice quadrata e la traslazione sono continue, quindi $f$ è continua. Inoltre $\lVert f(x) \rVert^2 = 1 - \lVert x \rVert^2 + \lVert x \rVert^2 = 1$. Se $f(x) = x$, allora $\lVert x \rVert = 1$, quindi $x_1 = 0$, e di conseguenza $x_2 = x_1 = 0$, $x_3 = x_2 = 0$, e così via. Dunque $x = 0$, in contraddizione con $\lVert x \rVert = 1$. La palla è chiusa, limitata e convessa, ma non è compatta, e $f(D)$ non è relativamente compatta: $f(e_n) = e_{n+1}$.
2. Per $a > 0$, si ha $u = 0$ su $[0, a]$ e $u = (t - a)^2$ per $t \ge a$. È derivabile con continuità, e $u' = 2 (t - a) = 2 \sqrt{u}$ per $t \ge a$.
3. Il secondo membro è una costante $c$, quindi $u = c$ con $c = \sin c$. Poiché $|\sin c| < |c|$ per $c \ne 0$, l'unica soluzione è $u = 0$.
:::

## Esercizi

::: solution exr:fred-degenerate-rank
1. $T f = \sum_i \big( \int_0^1 b_i f \big) a_i$ appartiene allo spazio generato dagli $a_i$. Supponi che i $b_i$ siano linearmente indipendenti. L'applicazione $f \mapsto (\int_0^1 b_1 f, \dots, \int_0^1 b_m f)$ su $\mathbb{K}^m$ è suriettiva. Altrimenti un vettore non nullo $c \in \mathbb{K}^m$ soddisferebbe $\int_0^1 \big( \sum_i c_i b_i \big) f = 0$ per ogni $f$, e $f = \overline{\sum_i c_i b_i}$ darebbe $\sum_i c_i b_i = 0$. Quindi ogni $\sum_i \gamma_i a_i$ appartiene all'immagine.
2. $(x + y)^2 = x^2 \cdot 1 + x \cdot 2 y + 1 \cdot y^2$, con $a = (x^2, x, 1)$ e $b = (1, 2 y, y^2)$. Entrambe le terne sono linearmente indipendenti, quindi l'immagine è lo spazio generato da $1, x, x^2$ e il rango è $3$.
3. $K \sin(n \pi x) = \frac{\sin(n \pi x)}{n^2 \pi^2}$ per la Sezione 9.6. Quindi l'immagine contiene le funzioni $\sin(n \pi x)$ per $n \ge 1$, che sono linearmente indipendenti.
:::

::: solution exr:fred-diagonal
Sia $d_n \to 0$ e sia $d^{(N)}$ la successione che mantiene le prime $N$ componenti di $d$ e sostituisce le altre con $0$. Allora $T_{d^{(N)}}$ ha rango finito e $\lVert T_d - T_{d^{(N)}} \rVert = \sup_{n > N} |d_n| \to 0$. Quindi $T_d$ è compatto per la @prop:asc-compact-limit. Viceversa, supponi che $d_n \not\to 0$. Esistono $\varepsilon > 0$ e $n_1 < n_2 < \cdots$ tali che $|d_{n_k}| \ge \varepsilon$. Allora $T_d e_{n_k} = d_{n_k} e_{n_k}$ e $\lVert d_{n_k} e_{n_k} - d_{n_j} e_{n_j} \rVert \ge \varepsilon$ per $k \ne j$, in ognuno degli spazi. Dunque l'immagine della successione limitata $(e_{n_k})$ non ha sottosuccessioni convergenti, e $T_d$ non è compatto.
:::

::: solution exr:fred-distance-compact
1. $e_n \rightharpoonup 0$ per la @prop:wtop-orthonormal, quindi $T e_n \to 0$ per la @prop:fred-weak-to-norm. Allora $\lVert S - T \rVert \ge \lVert S e_n - T e_n \rVert \ge 1 - \lVert T e_n \rVert \to 1$.
2. $\lVert u_n \rVert^2 = n \cdot \frac1n = 1$. Per $g \in L^2[0, 1]$, la disuguaglianza di Cauchy-Schwarz dà $|\langle g, u_n \rangle| \le \sqrt{n} \cdot \frac{1}{\sqrt n} \big( \int_{1 - 1/n}^1 |g|^2 \big)^{1/2}$, che tende a $0$ per la convergenza dominata. Per il @thm:hilb-riesz-frechet questi sono tutti i funzionali, quindi $u_n \rightharpoonup 0$. Inoltre $(1 - \frac1n)^2 \le \lVert M u_n \rVert^2 = n \int_{1 - 1/n}^1 x^2 \, dx \le 1$, quindi $\lVert M u_n \rVert \to 1$. Come nella parte 1, $\lVert M - T \rVert \ge \lVert M u_n \rVert - \lVert T u_n \rVert \to 1$.
:::

::: solution exr:fred-sum-kernel
1. Scrivi $x + y = x \cdot 1 + 1 \cdot y$, con $a_1 = x$, $b_1 = 1$, $a_2 = 1$ e $b_2 = y$. Allora
$$ B = \begin{pmatrix} \frac12 & 1 \\ \frac13 & \frac12 \end{pmatrix} , \qquad \det(I - \lambda B) = 1 - \lambda - \frac{\lambda^2}{12} , \qquad r = \Big( 1, \frac12 \Big) . $$
Se il determinante $\Delta$ non è $0$, la regola di Cramer dà $c_1 = \frac{1}{\Delta}$ e $c_2 = \frac{1}{\Delta} \big( \frac12 + \frac{\lambda}{12} \big)$, quindi
$$ f = 1 + \lambda \, \frac{x + \frac12 + \frac{\lambda}{12}}{1 - \lambda - \frac{\lambda^2}{12}} . $$
$\Delta = 0$ per $\lambda = -6 \pm 4 \sqrt3$. Allora la matrice ha rango $1$ e la sua seconda colonna $(-\lambda, 1 - \frac{\lambda}{2})$ non è $0$. Il determinante di $r$ e di questa colonna è $1 - \frac{\lambda}{2} + \frac{\lambda}{2} = 1 \ne 0$, quindi $r$ non appartiene all'immagine e non esiste soluzione. Le soluzioni non sono mai più di una.
2. Una soluzione di $(I - \lambda_0 B) c = 0$ ha $c_1 = \frac{3 (1 - \lambda_0 / 2)}{\lambda_0} c_2 = \sqrt3 \, c_2$, poiché $1 - \frac{\lambda_0}{2} = 4 - 2 \sqrt3$ e $\lambda_0 = 2 \sqrt3 (2 - \sqrt3)$. Quindi il nucleo è generato da $h = x + \frac{1}{\sqrt3}$. Il nucleo è simmetrico, quindi per la Sezione 9.5 l'equazione è risolvibile esattamente quando $\int_0^1 (a + b x) \, h(x) \, dx = 0$, cioè $a \big( \frac12 + \frac{1}{\sqrt3} \big) + b \big( \frac13 + \frac{1}{2 \sqrt3} \big) = 0$. La seconda parentesi è $\frac{1}{\sqrt3}$ volte la prima, quindi la condizione è $a + \frac{b}{\sqrt3} = 0$.
:::

::: solution exr:fred-shift-powers
1. Per la @prop:fred-shift-index e la @prop:fred-index-product, $\operatorname{ind} S^k = k \operatorname{ind} S = -k$ e $\operatorname{ind} (S^*)^k = k$.
2. Per la @prop:fred-index-product, $S^j (S^*)^k$ è un operatore di Fredholm con indice $k - j$. Per $j = k$, $S^k$ è iniettivo, quindi il nucleo è $\ker (S^*)^k = \operatorname{span}(e_1, \dots, e_k)$.
3. Per il @thm:fred-index-stable, $S^k + T$ è un operatore di Fredholm con indice $-k \ne 0$. Un operatore invertibile ha indice $0$.
:::

::: solution exr:fred-ideal-hilbert
1. Se $T$ è compatto, lo è anche $T^* T$, per la @prop:fred-ideal. Viceversa, sia $T^* T$ compatto e sia $\lVert x_n \rVert \le 1$. C'è una sottosuccessione per cui $T^* T x_{n_k}$ converge. Allora
$$ \lVert T (x_{n_k} - x_{n_j}) \rVert^2 = \langle x_{n_k} - x_{n_j}, T^* T (x_{n_k} - x_{n_j}) \rangle \le 2 \lVert T^* T x_{n_k} - T^* T x_{n_j} \rVert \to 0 , $$
quindi $(T x_{n_k})$ è una successione di Cauchy e converge.
2. Prendi $A \in \mathcal{J}$ e $x_0$ con $y_0 = A x_0 \ne 0$. Poni $P x = \langle u, x \rangle x_0$ e $Q y = \langle y_0, y \rangle v / \lVert y_0 \rVert^2$, entrambi limitati. Allora $Q A P x = \langle u, x \rangle Q y_0 = \langle u, x \rangle v$ e $Q A P \in \mathcal{J}$. Un operatore di rango finito è della forma $x \mapsto \sum_i f_i(x) y_i$ con $f_i = \langle u_i, \cdot \rangle$ per il @thm:hilb-riesz-frechet, ed è una somma finita di operatori di questo tipo.
3. Per la @prop:fred-finite-rank-limit ogni operatore compatto su $\ell^2$ è limite in norma di operatori di rango finito. Appartengono a $\mathcal{J}$ per la parte 2, e $\mathcal{J}$ è chiuso.
:::

::: solution exr:fred-rank-two-spectrum
1. $T f = \sum_i c_i(f) \, a_i$ con $c_i(f) = \int_0^1 b_i f$. Sia $T f = z f$ con $f \ne 0$. Allora $f = z^{-1} \sum_j c_j(f) a_j$ e $c_i(f) = z^{-1} \sum_j B_{ij} c_j(f)$. Quindi $B c(f) = z \, c(f)$ e $c(f) \ne 0$ poiché $f \ne 0$. Viceversa, sia $B c = z c$. Allora $f = \sum_j c_j a_j$ soddisfa $c(f) = B c$ e $T f = \sum_i (B c)_i a_i = z f$. Poiché gli $a_i$ sono linearmente indipendenti, l'applicazione lineare $c \mapsto \sum_j c_j a_j$ è iniettiva da $\ker(z - B)$ in $\ker(z - T)$ e l'applicazione $f \mapsto c(f)$ è iniettiva nel verso opposto. Quindi le dimensioni coincidono.
2. $\cos(x - y) = \cos x \cos y + \sin x \sin y$ e con gli integrali su $[0, 2\pi]$ si ha $B = \pi I$. Quindi $\pi$ è l'unico autovalore non nullo, con autospazio generato da $\cos x$ e $\sin x$. Inoltre $0 \in \sigma(T)$ per la parte 3 del @thm:fred-spectrum, con autospazio dato dalle $f$ ortogonali a $\cos x$ e $\sin x$. Quindi $\sigma(T) = \{0, \pi\}$.
:::

::: solution exr:fred-power-compact
1. $Q = \sum_{j=0}^{m-1} z^{m-1-j} T^j$. La somma $(z - T) Q$ si cancella a catena in $z^m - T^m$ e $Q$ commuta con $T$.
2. Per $0 \le t \le 1$ sia $Q_t = \sum_{j=0}^{m-1} z^{m-1-j} t^j T^j$. Allora $(z - t T) Q_t = Q_t (z - t T) = z^m - t^m T^m$. Per $t = 0$ si ha $z^m$. Per $t > 0$ si ha $t^m \big( (z/t)^m - T^m \big)$, un operatore di Fredholm per il punto 2 della Sezione 9.7. Quindi $\ker(z - t T)$ è contenuto in uno spazio di dimensione finita e $\operatorname{ran}(z - t T)$ contiene uno spazio di codimensione finita. Così ogni $z - t T$ è di Fredholm. Come nella dimostrazione del @thm:fred-index-stable, la @prop:fred-open rende l'indice localmente costante su $[0, 1]$, e quindi costante. Per $t = 0$ è $0$.
3. Con indice $0$, $\dim \ker(z - T) = \dim \operatorname{coker}(z - T)$, quindi $z - T$ è iniettivo esattamente quando è suriettivo. Così ogni $z \ne 0$ in $\sigma(T)$ è un autovalore. Se $T x = z x$, allora $T^m x = z^m x$. Per il @thm:fred-spectrum, $T^m$ ha solo un numero finito di autovalori $w$ con $|w| \ge \varepsilon^m$, e ciascuno ha $m$ radici di ordine $m$. Quindi $T$ ha solo un numero finito di autovalori con $|z| \ge \varepsilon$.
4. $T(0, e_n) = (e_n, 0)$, senza sottosuccessione convergente, quindi $T$ non è compatto. $T^2(x, y) = T(y, 0) = (0, 0)$. Per $z \ne 0$, $(z - T)(z^{-1} + z^{-2} T) = I - z^{-2} T^2 = I$, e i fattori commutano. $T$ non è iniettivo, quindi $\sigma(T) = \{0\}$.
:::

::: solution exr:fred-alternative-index
1. L'immagine $R$ di $I - T$ è chiusa per il @thm:fred-riesz. La prima metà della dimostrazione della parte 2 della @prop:fred-solvability mostra che la codimensione di $R$ è al più $\dim R^0 = \dim \ker(I - T')$. Per il @thm:fred-schauder, $T'$ è compatto, quindi questa dimensione è finita per il @thm:fred-riesz.
2. Con la parte 1 e il @thm:fred-riesz, $I - tT$ è un operatore di Fredholm per ogni $t$. Il suo indice è localmente costante in $t$ per la @prop:fred-open, quindi costante su $[0, 1]$. Per $t = 0$ è $\operatorname{ind} I = 0$.
3. Poiché $\dim \ker(I - T) = \dim \operatorname{coker}(I - T)$, $I - T$ è iniettivo esattamente quando è suriettivo, e il suo inverso è limitato per il @thm:omap-bounded-inverse. Per $z \ne 0$ applica questo a $T / z$.
4. Sia $k$ la codimensione di $R$, con $X = R \oplus \operatorname{span}(x_1, \dots, x_k)$. Ogni $f \in R^0$ è determinato da $f(x_1), \dots, f(x_k)$, quindi $\dim R^0 \le k$. Con la parte 1, $k = \dim R^0 = \dim \ker(I - T')$, poiché $R^0 = \ker(I - T')$. Per la parte 2, $\dim \ker(I - T) = k$. Per $z \ne 0$ applica questo a $T / z$, poiché $\ker(z - T') = \ker(I - (T/z)')$. Le dimostrazioni della @prop:fred-open e della @prop:fred-index-product usano solo algebra lineare, il teorema dell'inverso limitato, la serie di Neumann e la @prop:hahn-finite-complemented, quindi nessun passaggio usa il @thm:fred-alternative.
:::

::: solution exr:fred-schauder-weak-star
1. $T(X)$ è l'unione degli insiemi $T(n \overline{B}_X)$. Ciascuno è relativamente compatto, quindi totalmente limitato, e ha un sottoinsieme denso numerabile formato da $\frac1k$-reti finite. Dunque $T(X)$ è separabile, e lo è anche la sua chiusura.
2. Le restrizioni dei $g_n$ a $Y_0$ formano una successione limitata in $Y_0^*$. Per la @prop:wtop-sequential, una loro sottosuccessione converge debolmente\* in $Y_0^*$, cioè in ogni punto di $Y_0$.
3. Sia $L$ la chiusura di $T(\overline{B}_X)$, compatta e contenuta in $Y_0$, e sia $\lVert g_n \rVert \le c$ con $c > 0$. Fissato $\varepsilon > 0$, prendi una $\frac{\varepsilon}{3 c}$-rete finita $y_1, \dots, y_r$ di $L$ e un $k_0$ tale che $|g_{n_k}(y_i) - g_{n_j}(y_i)| < \frac{\varepsilon}{3}$ per $k, j \ge k_0$ e per ogni $i$. Per $y \in L$ scegli un $y_i$ con $\lVert y - y_i \rVert < \frac{\varepsilon}{3 c}$. Allora $|g_{n_k}(y) - g_{n_j}(y)| < \varepsilon$. Dunque $\lVert T' g_{n_k} - T' g_{n_j} \rVert = \sup_{\lVert x \rVert \le 1} |(g_{n_k} - g_{n_j})(T x)| \le \varepsilon$, e $(T' g_{n_k})$ converge nello spazio di Banach $X^*$.
4. Le parti da 1 a 3 per $S' \in B(Y^*, X^*)$ mostrano che $S''$ è compatto. Come nella dimostrazione del @thm:fred-schauder, $J_Y S = S'' J_X$ per le immersioni canoniche, quindi $J_Y(S(B_X))$ è contenuto nell'immagine tramite $S''$ della palla unitaria di $X^{**}$, ed è totalmente limitato. Poiché $J_Y$ è un'isometria (@prop:hahn-bidual-isometry), $S(B_X)$ è totalmente limitato, e la sua chiusura nello spazio completo $Y$ è compatta (@cor:cpt-closed-totally-bounded).
:::

::: solution exr:fred-coordinate-projections
1. $\lVert y - P_n y \rVert$ è la norma della coda di $y$, che tende a $0$, e $\lVert I - P_n \rVert \le 2$. Fissato $\varepsilon > 0$, prendi una $\varepsilon$-rete finita $y_1, \dots, y_r$ di $L$ e $N$ tale che $\lVert y_i - P_n y_i \rVert < \varepsilon$ per $n \ge N$ e per ogni $i$. Per $y \in L$ e $\lVert y - y_i \rVert < \varepsilon$ si ha $\lVert y - P_n y \rVert \le \lVert (I - P_n)(y - y_i) \rVert + \lVert y_i - P_n y_i \rVert < 3 \varepsilon$.
2. Sia $L$ la chiusura di $T(\overline{B}_Z)$, compatta poiché $X$ è completo. Allora $\lVert T - P_n T \rVert = \sup_{\lVert z \rVert \le 1} \lVert (I - P_n) T z \rVert \le \sup_{y \in L} \lVert y - P_n y \rVert \to 0$, e $P_n T$ ha rango al più $n$.
3. $(T - T P_n) x = \big( \sum_{k > n} x_k \big) e_1$, che ha norma al più $\lVert x \rVert_1$, e norma $1$ per $x = e_{n+1}$. Quindi $\lVert T - T P_n \rVert = 1$, benché $T$ abbia rango $1$.
:::

::: solution exr:fred-fredholm1903
1. $k(x_i, x_j) = \sum_l a_l(x_i) b_l(x_j)$, quindi la matrice $(k(x_i, x_j))$ è il prodotto della matrice $n \times m$ $(a_l(x_i))$ per la matrice $m \times n$ $(b_l(x_j))$. Per la formula di Cauchy-Binet il suo determinante è $\sum_S \det(a_s(x_i))_{i, s \in S} \det(b_s(x_j))_{s \in S, j}$, esteso agli insiemi $S \subseteq \{1, \dots, m\}$ con $n$ elementi. Sviluppa i due determinanti sulle biiezioni $\sigma, \tau$ di $\{1, \dots, n\}$ su $S$ e integra. Il termine relativo a $\sigma$ e $\tau$ dà $\operatorname{sgn} \sigma \operatorname{sgn} \tau \prod_i B_{\tau(i) \sigma(i)}$. Fissato $\sigma$, la somma su $\tau$ è il minore principale $\det(B_{s t})_{s, t \in S}$. Esistono $n!$ biiezioni $\sigma$. Quindi $c_n = n! \, e_n(B)$, dove $e_n(B)$ è la somma dei minori principali di ordine $n$, e $e_n(B) = 0$ per $n > m$. Poiché $\det(I + t B) = \sum_n t^n e_n(B)$, si ha $d(\lambda) = \det(I - \lambda B)$.
2. $B = \begin{pmatrix} 1 & \frac12 \\ \frac12 & \frac13 \end{pmatrix}$ dal @chk:fred-examples, quindi $d(\lambda) = (1 - \lambda)(1 - \frac{\lambda}{3}) - \frac{\lambda^2}{4} = 1 - \frac{4 \lambda}{3} + \frac{\lambda^2}{12}$. Direttamente, $c_1 = \int_0^1 (1 + x^2) \, dx = \frac43$, e
$$ c_2 = \int_0^1 \!\! \int_0^1 \big( (1 + x^2)(1 + y^2) - (1 + x y)^2 \big) \, dx \, dy = \int_0^1 \!\! \int_0^1 (x - y)^2 \, dx \, dy = \frac16 . $$
Le matrici $(k(x_i, x_j))$ hanno rango al più $2$, quindi $c_n = 0$ per $n \ge 3$, e si ottiene di nuovo $d(\lambda) = 1 - \frac43 \lambda + \frac{1}{12} \lambda^2$.
3. Le colonne di $(k(x_i, x_j))$ hanno lunghezza al più $\sqrt{n} \, \beta$, quindi $|\det| \le n^{n/2} \beta^n$ e $|c_n| \le n^{n/2} \beta^n$. Poiché $e^n \ge n^n / n!$, si ha $n! \ge (n/e)^n$. Quindi il termine di ordine $n$ di $d(\lambda)$ ha valore assoluto al più $(e \, \beta \, |\lambda| / \sqrt{n})^n$. La sua radice $n$-esima tende a $0$, quindi la serie converge per ogni $\lambda$ e $d$ è intera.
:::

::: solution exr:fred-riesz1918
Poni $U = I - T$.

1. Sia $q$ come nell'enunciato. $U$ manda $R_q$ su $R_{q+1} = R_q$. Supponi che $y \ne 0$ appartenga a $R_q \cap N_1$. Come nella dimostrazione della parte 1 del @thm:fred-alternative, esistono $y_k \in R_q$ con $U^{k-1} y_k = y$, e allora $y_k \in N_k$, $y_k \notin N_{k-1}$, in contraddizione con la @prop:fred-chains. Quindi $R_q \cap N_1 = \{0\}$. Se $x \in N_{q+1}$, allora $U^q x \in R_q \cap N_1$, quindi $x \in N_q$. Così $N_{q+1} = N_q$ e $p \le q$. Inoltre, per $x \in X$, $U^q x \in R_q = R_{2q}$, per esempio $U^q x = U^{2q} y$. Allora $x - U^q y \in N_q$, quindi $X = N_q + R_q$. Poiché $N_q = N_p$, ogni $x = n + r$ con $n \in N_p$ e $r \in R_q$ soddisfa $U^p x = U^p r \in R_{p+q} \subseteq R_{p+1}$. Quindi $R_p = R_{p+1}$ e $q \le p$.
2. Per la parte 1, $X = N_p + R_p$. Se $x \in N_p \cap R_p$, allora per induzione su $k$ da $R_p \cap N_1 = \{0\}$ segue $N_k \cap R_p = \{0\}$, quindi $x = 0$. $U$ commuta con $U^p$, quindi manda $N_p$ in $N_p$ e $R_p$ in $R_{p+1} = R_p$. Lo stesso vale per $T = I - U$.
3. $U$ manda $R_p$ su $R_{p+1} = R_p$ e lì è iniettivo, perché $R_p \cap N_1 = \{0\}$. $R_p$ è chiuso per il @thm:fred-riesz, quindi l'inverso è limitato per il @thm:omap-bounded-inverse. $U^p = 0$ su $N_p$ per definizione.
4. $p = 3$, $N_3 = \operatorname{span}(e_1, e_2, e_3)$ e $R_3$ è l'insieme degli $x$ con $x_1 = x_2 = x_3 = 0$.
:::

::: solution exr:fred-nystrom-compute
1. Chiama `Nystrom(func(x, y float64) float64 { return x * y }, func(float64) float64 { return 1 }, lambda, Trapezoid(n))` e confronta il valore in $1$ con $1 + \frac{3 \lambda}{2 (3 - \lambda)}$. Il programma produce questi errori.

| $\lambda$ | $n = 10$ | $n = 100$ | $n = 1000$ |
| --- | --- | --- | --- |
| $1$ | $2.322 \cdot 10^{-3}$ | $1.913 \cdot 10^{-5}$ | $1.879 \cdot 10^{-7}$ |
| $2$ | $3.750 \cdot 10^{-2}$ | $3.061 \cdot 10^{-4}$ | $3.006 \cdot 10^{-6}$ |
| $2.9$ | $9.485$ | $6.445 \cdot 10^{-2}$ | $6.320 \cdot 10^{-4}$ |

Ogni passo divide $h$ per circa $10$ e l'errore per circa $100$. Per la Sezione 9.5 il valore di Nyström in $1$ è $1 + \frac{\lambda}{2} / (\Delta - \frac{\lambda h^2}{6})$ con $\Delta = 1 - \frac{\lambda}{3}$. Quindi l'errore è
$$ \frac{\lambda}{2} \cdot \frac{\lambda h^2 / 6}{\Delta \, (\Delta - \lambda h^2 / 6)} \approx \frac{\lambda^2 h^2}{12 \Delta^2} = C h^2 , \qquad C = \frac{3 \lambda^2}{4 (3 - \lambda)^2} . $$
$C$ vale $0.1875$, $3$ e $630.75$ per i tre valori di $\lambda$. Per $\lambda = 1$ e $n = 10$, $C h^2 = 2.315 \cdot 10^{-3}$.
2. $\lambda = 2.9$ è vicino al valore eccezionale $3$, dove $I - \lambda A$ non è invertibile, e $\Delta = \frac{1}{30}$ è piccolo. Il valore in $1$ dipende dalla quadratura tramite $1 / (\Delta - \frac{\lambda h^2}{6})$, e la derivata di $1 / \Delta$ rispetto a $\Delta$ ha grandezza $1 / \Delta^2 = 900$. Quindi l'errore di quadratura $\frac{\lambda h^2}{6}$ viene moltiplicato per circa $900 \cdot \frac{\lambda}{2}$, contro $\frac94 \cdot \frac{\lambda}{2}$ per $\lambda = 1$. Per $n = 10$ la variazione $\frac{\lambda h^2}{6} \approx 0.006$ non è nemmeno piccola rispetto a $\Delta$, quindi $C h^2 \approx 7.8$ sottostima l'errore.
:::

::: solution exr:fred-lean
```lean
import Mathlib.Analysis.Normed.Operator.Compact.FredholmAlternative
import Mathlib.Analysis.Complex.Basic

open Module End

example {X : Type*} [NormedAddCommGroup X] [NormedSpace ℂ X] [CompleteSpace X]
    {T : X →L[ℂ] X} (hT : IsCompactOperator T) {c : ℂ} (hc : c ≠ 0) :
    HasEigenvalue (T : End ℂ X) c ∨ c ∈ resolventSet ℂ T :=
  hT.hasEigenvalue_or_mem_resolventSet hc
```

`HasEigenvalue` è enunciato per l'applicazione lineare sottostante a `T`, che si ottiene con la conversione `(T : End ℂ X)`. Un punto dell'insieme risolvente è un punto fuori dallo spettro, quindi questa è la parte 1 del @thm:fred-spectrum.
:::

::: solution exr:fred-completely-continuous
1. Sia $(x_n)$ limitata. Per il @thm:wtop-reflexive-ball esiste una sottosuccessione che converge debolmente a un $x$, e allora $T x_{n_k} \to T x$ in norma. Quindi $T$ è compatto.
2. Per il teorema di Schur, $x_n \rightharpoonup x$ in $\ell^1$ implica $x_n \to x$ in norma, quindi l'identità è completamente continua. Non è compatta, poiché la palla unitaria chiusa di $\ell^1$ non è compatta (@cor:nsp-compact-ball). Quindi nella parte 1 la riflessività serve.
:::

::: solution exr:fred-diagonal-fredholm
1. Sia $Z$ l'insieme degli $n$ con $d_n = 0$. Supponi che $Z$ sia finito e che $\liminf |d_n| > 0$. Allora $|d_n| \ge \delta > 0$ per $n \notin Z$. Il nucleo di $T_d$ è generato dagli $e_n$ con $n \in Z$. L'immagine è il sottospazio degli $x$ con $x_n = 0$ per $n \in Z$, poiché $T_d$ manda questo sottospazio su se stesso, con inverso diagonale di elementi $1/d_n$. Quindi $T_d$ è di Fredholm con indice $|Z| - |Z| = 0$. Se $Z$ è infinito, il nucleo ha dimensione infinita. Se $Z$ è finito e $\liminf |d_n| = 0$, prendi $n_1 < n_2 < \cdots$ fuori da $Z$ con $|d_{n_k}| \le 1/k^2$, e $y = \sum_k \frac1k e_{n_k}$. Le somme parziali di $y$ stanno nell'immagine, poiché $\frac1k e_{n_k} = T_d \big( \frac{1}{k d_{n_k}} e_{n_k} \big)$. Ma da $y = T_d x$ seguirebbe $|x_{n_k}| = \frac{1}{k |d_{n_k}|} \ge k$. Quindi l'immagine non è chiusa e $T_d$ non è di Fredholm, per il @lem:fred-closed-range.
2. Sia $f_n = \mathbf{1}_{[1/n, 1]} / x$. Allora $M f_n = \mathbf{1}_{[1/n, 1]} \to 1$ in $L^2[0, 1]$. Ma $M f = 1$ solo se $f = 1/x$ quasi ovunque, che non sta in $L^2[0, 1]$. Quindi l'immagine di $M$ non è chiusa e $M$ non è di Fredholm, per il @lem:fred-closed-range.
:::

::: solution exr:fred-bifurcation
1. Il secondo membro è $\lambda c x$ con $c = \int_0^1 y \sin u(y) \, dy$. Quindi $u = a x$ con $a = \lambda c$, e allora $c = \varphi(a)$. Viceversa, ogni $a$ con $a = \lambda \varphi(a)$ dà la soluzione $a x$.
2. Poiché $|\sin s| \le |s|$, con uguaglianza solo per $s = 0$, si ha $|\varphi(a)| < \int_0^1 y^2 |a| \, dy = \frac{|a|}{3}$ per $a \ne 0$. Allora $|a| = |\lambda| |\varphi(a)| < \frac{|\lambda| |a|}{3} \le |a|$ per $|\lambda| \le 3$, e questo è impossibile. Quindi $a = 0$.
3. Un'integrazione per parti dà $\varphi(a) = \psi(a) / a^2$ con $\psi(a) = \sin a - a \cos a$, per $a \ne 0$. Poiché $\psi(0) = 0$ e $\psi'(a) = a \sin a$, si ha $\psi > 0$ su $(0, \pi]$. Inoltre $\psi(\frac{3 \pi}{2}) = -1$, quindi $\psi$ ha un primo zero $a^* \in (\pi, \frac{3 \pi}{2})$. Su $(0, a^*)$ la funzione $g(a) = a / \varphi(a) = a^3 / \psi(a)$ è continua. Tende a $3$ per $a \to 0$, poiché $\varphi(a) = \frac{a}{3} - \frac{a^3}{30} + \cdots$, e tende a $\infty$ per $a \to a^*$. Per il teorema dei valori intermedi, per ogni $\lambda > 3$ c'è un $a \in (0, a^*)$ con $g(a) = \lambda$. Allora $u = a x \ne 0$ è una soluzione.
:::
