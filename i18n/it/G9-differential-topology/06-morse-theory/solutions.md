---
title: Soluzioni
source: content/G9-differential-topology/06-morse-theory/solutions.md
source_hash: "437af689"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mrse-opening
1. Il punto più basso della sfera e il fondo dell'incavo sono minimi, e in ognuno di essi entra un punto. Il bordo dell'incavo ha in generale un punto più basso e uno più alto. Nel punto più basso del bordo l'acqua del lago incontra l'acqua esterna, ed entra un segmento. Nel punto più alto entra un disco. La somma è $1 + 1 - 1 + 1 = 2 = \chi(S^2)$. Se il bordo è una circonferenza orizzontale, tutti i suoi punti sono critici, e l'elenco non si applica.
2. Le stesse cose nello stesso ordine: un punto, due segmenti e un disco. Il vecchio punto più alto ora è quello più basso, e i due punti del foro si scambiano i posti.
3. $\chi = 1 - k + 1 = 2 - k$.
:::

::: answer chk:mrse-lemma
1. La derivata $(3x^2 - 3, 2y)$ si annulla in $(\pm 1, 0)$ e la matrice hessiana è $\operatorname{diag}(6x, 2)$. Quindi $(1, 0)$ ha indice $0$ e $(-1, 0)$ ha indice $1$. Per $-f$ gli indici sono $2$ e $1$.
2. Può essere non degenere: $x^2 - y^2$ vale $0$ sulla retta $x = y$ per il punto di sella. Se ogni punto della curva è critico, allora $p$ non è isolato ed è degenere per il @cor:mrse-isolated.
3. La dimostrazione richiede $Q^T H_0 = H_0 Q$, e questo vale per una serie di potenze in $B$. Altre radici quadrate di $B$ non hanno questa proprietà. Per $H = H_0 = I$ la matrice $B$ è $I$ e $Q = \begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$ soddisfa $Q^2 = I$, ma $Q^TQ \neq I$.
:::

::: answer chk:mrse-existence
1. Nella coordinata $x$ la funzione è $ax + bx^2$. Per $b \neq 0$ essa ha un punto critico, con derivata seconda $2b \neq 0$. Per $b = 0$ e $a \neq 0$ non ne ha nessuno. Quindi è una funzione di Morse per ogni $(a, b) \neq (0, 0)$.
2. La funzione $l_{\mathbf{a}}$ con $\mathbf{a} \neq \mathbf{0}$ ha i due punti critici $\pm\mathbf{a}/|\mathbf{a}|$, un massimo e un minimo, e tutti e due sono non degeneri. Soltanto $\mathbf{a} = \mathbf{0}$ non funziona. Per l'anello tutti i multipli di un vettore sul suo asse non funzionano.
3. La funzione deve avere il valore costante $0$ su $V$ e $1$ su $V'$, e nessun punto critico vicino a $\partial X$. In generale $l_{\mathbf{a}}$ non è costante su $V$, quindi $g + l_{\mathbf{a}}$ non è $0$ lì. Inoltre $l_{\mathbf{a}}$ deriva da un embedding solo dell'interno, e vicino a $\partial X$ può essere non limitata.
:::

::: answer chk:mrse-regular
1. La coordinata con il segno meno è $y$, quindi $\xi = (x, -y)$. Il gradiente è $(2x, -2y)$. La sua derivata nell'origine ha autovalori $\pm 2$. Un campo di tipo gradiente ha lì autovalori $\pm 1$ nella sua carta di Morse, e quindi in ogni carta. Quindi il gradiente non è di tipo gradiente nel nostro senso, benché abbia le stesse linee di flusso.
2. $M_{-1}$ è il semipiano $x \leq -1$. $M_1$ è il semipiano $x \leq 1$ privato di un punto, e il suo gruppo fondamentale è $\mathbb{Z}$. Quindi non sono diffeomorfi. Nessun punto critico si trova tra loro, ma $f^{-1}([-1, 1])$ non è compatto.
3. Prendi il gradiente rispetto alla metrica in cui $u$ e $v$ sono coordinate ortogonali, modificata vicino ai punti critici, e un livello poco sopra il livello critico inferiore successivo. Per il minimo il disco è il punto stesso. Per il punto all'altezza $-R + r$ è un segmento della circonferenza $v = \pi$ su tutti e due i lati di $u = \pi$, e i suoi estremi si avvicinano al minimo. Per il punto all'altezza $R - r$ è un segmento della circonferenza interna $u = \pi$ su tutti e due i lati di $v = 0$, e i suoi estremi si avvicinano all'altro punto di sella. Per il massimo è tutta la parte del toro sopra il livello.
:::

::: answer chk:mrse-cells
1. $M_a$ è omotopicamente equivalente a un punto con tre segmenti attaccati alle loro estremità, un bouquet di tre circonferenze.
2. Poiché $\mu(0) > \varepsilon$, il nuovo valore $F(p_i) = c - \mu(0)$ è inferiore a $c - \varepsilon$. Quindi $F$ non ha alcun valore critico in $[c - \varepsilon, c + \varepsilon]$. Poiché $\mu' > -1$, la derivata $-1 - \mu'$ è negativa, quindi $F$ non ha nuovi punti critici.
3. Per $a < 0$ il primo spazio è $X_a \cup D_-(0) = \{ 0 \}$, poiché $X_a$ è vuoto. Il secondo è di nuovo $\{ 0 \}$, il terzo è $[-\sqrt\varepsilon, \sqrt\varepsilon]$ e il quarto è $[-\sqrt b, \sqrt b]$.
:::

::: answer chk:mrse-inequalities
1. Per il @cor:mrse-lacunary $H_0 \cong \mathbb{Z}$, $H_2 \cong \mathbb{Z}^3$ e $H_4 \cong \mathbb{Z}$, e tutti gli altri sono $0$. Quindi $\chi(M) = 5$.
2. Tre è impossibile, poiché $\sum b_k = 4$. Anche cinque è impossibile: $c_0 - c_1 + c_2 = 0$, quindi il numero di punti critici è $2c_1$, che è pari.
3. La disuguaglianza forte per $k = 1$ è $c_1 - 2 \geq b_1 - 1$, quindi $c_1 \geq b_1 + 1 \geq 1$. La sfera con una depressione del @chk:mrse-opening ha esattamente un punto di questo tipo.
4. Afferma che $H_k(M; F) = 0$ per ogni campo $F$, per la disuguaglianza debole.
:::

::: answer chk:mrse-examples
1. L'indice di $p_k$ è il doppio del numero di coefficienti minori. I coefficienti sono $5, -1, 2$, quindi gli indici sono $4, 0, 2$.
2. Per $D = I$ i punti critici sono le matrici simmetriche in $SO(3)$. Sono $I$ e le rotazioni di mezzo giro $2uu^T - I$ con un versore $u$. Le rotazioni di mezzo giro formano una copia di $\mathbb{R}P^2$. Non sono isolate, quindi $\operatorname{tr} X$ non è una funzione di Morse.
3. La somma è $(-1)^0 + (-1)^4 + (-1)^3 + (-1)^7 = 0$. Per il @thm:oint-poincare-hopf un campo $\xi$ di tipo gradiente e il campo $-\xi$ hanno tutti e due somma degli indici $\chi$. In dimensione $7$ ogni indice cambia segno, quindi $\chi = -\chi = 0$.
:::

::: answer chk:mrse-affine
1. Qui $n = 2$, e $H_2(S^2) \cong \mathbb{Z}$ è libero, mentre $H_k(S^2) = 0$ per $k > 2$. Per $z = x + iy$ l'equazione dice $|x|^2 - |y|^2 = 1$ e $x \cdot y = 0$. Quindi $|z|^2 = 1 + 2|y|^2$. I suoi punti critici sono i punti della sfera reale $y = \mathbf{0}$: per $y \neq \mathbf{0}$ la curva $t \mapsto \bigl( \sqrt{1 + t^2|y|^2} \; x/|x|, \, ty \bigr)$ in $V$ varia $|z|^2$ con una derivata diversa da $0$. I punti critici non sono isolati, quindi $p = \mathbf{0}$ è uno dei casi eccezionali di misura nulla.
2. Sia $V$ compatta con $n \geq 1$. Per il @thm:pdual-closed l'omologia $H_{2n}(V; \mathbb{Z}/2)$ non è $0$. Ma $V$ è omotopicamente equivalente a un complesso di dimensione al più $n < 2n$.
3. $B(v, v')$ è la derivata di $w \mapsto dg_w(v')$ nella direzione $v$. Per ottenere $B(v, iv') = iB(v, v')$ abbiamo bisogno che $dg_w(iv') = i\,dg_w(v')$ per ogni $w$ vicino a $\mathbf{0}$. Per $w = \mathbf{0}$ questo dice soltanto $0 = 0$.
:::

::: answer chk:mrse-computing
1. L'applicazione $T$ allora non deve essere una contrazione. Il quadrato può contenere due punti critici, e l'iterazione ne trova uno oppure un punto esterno. Inoltre il test $|T(m) - m| > \frac32 R$ può scartare un quadrato contenente un punto critico.
2. Siano i vertici $v_1, \dots, v_n$ in ordine ciclico e $e_i$ l'arco da $v_i$ al vertice successivo. Le coppie $(v_i, e_i)$ per $i < n$ costituiscono un gradiente discreto con celle critiche $v_n$ ed $e_n$. Senza un vertice critico $H_0$ sarebbe $0$ per il @thm:mrse-discrete, il che è falso.
3. L'algoritmo usa solo l'ordine dei valori. Numera i vertici e stabilisci che, tra due vertici di uguale altezza, quello con il numero maggiore sia più alto.
:::

::: answer chk:mrse-g29-link
1. La derivata $4x^3 + 2ax + b$ ha uno, due o tre zeri reali. Se ce ne sono due, uno di essi è uno zero doppio e questo punto critico è degenere. Se tutti sono non degeneri, c'è un solo punto critico, un minimo, oppure ce ne sono tre, due minimi e un massimo tra loro, poiché $f \to \infty$ su tutti e due i lati.
:::

## Esercizi

::: solution exr:mrse-cosines
1. Le derivate $-\sin x$ e $-\sin y$ si annullano in quattro punti. La matrice hessiana è $\operatorname{diag}(-\cos x, -\cos y)$. Quindi $(0, 0)$ ha valore $2$ e indice $2$, i punti $(\pi, 0)$ e $(0, \pi)$ hanno valore $0$ e indice $1$, e $(\pi, \pi)$ ha valore $-2$ e indice $0$. La somma $1 - 2 + 1 = 0$ è $\chi$ del toro.
2. Nessun valore critico è compreso tra $-2$ e $-1$, quindi $M_{-1}$ è diffeomorfo a un piccolo insieme di sottolivello attorno al minimo, un disco. Allo stesso modo $\{ f \geq 1 \}$ è un disco attorno al massimo. Quindi $M_1$ è il toro privato di un disco aperto. Al livello $0$ vengono attaccate contemporaneamente due celle di dimensione $1$. A meno di omotopia $M_1$ è un bouquet di due circonferenze.
:::

::: solution exr:mrse-cusp
1. L'origine è un punto critico e la matrice hessiana in esso è $\operatorname{diag}(2, 0)$. Non è invertibile.
2. Il gradiente è $(2x, 3y^2 - \varepsilon)$ e la matrice hessiana è $\operatorname{diag}(2, 6y)$. Per $\varepsilon > 0$ c'è un minimo in $(0, \sqrt{\varepsilon/3})$ e un punto di indice $1$ in $(0, -\sqrt{\varepsilon/3})$. Per $\varepsilon < 0$ non c'è alcun punto critico.
3. È $1 - 1 = 0$ nel primo caso e $0$ nel secondo. Quindi i due punti critici si uniscono e scompaiono, e la somma alternata resta invariata.
:::

::: solution exr:mrse-genus
1. Per la @prop:cell-surfaces i numeri di Betti di $M_g$ sono $1, 2g, 1$. Quindi ci sono almeno $2g + 2$ punti critici.
2. Su $\mathbb{Q}$ i numeri di Betti di $N_h$ sono $1, h - 1, 0$, e il limite è $h$. Su $\mathbb{Z}/2$ si ottiene da $H_1(N_h) \cong \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2$ e dal @thm:coh-uct-homology i numeri $1, h, 1$, poiché la somma diretta $\mathbb{Z}/2$ conta nei gradi $1$ e $2$. Quindi ci sono almeno $h + 2$ punti critici. Il campo $\mathbb{Z}/2$ dà il limite migliore.
:::

::: solution exr:mrse-negative
1. $\operatorname{Hess}_p(-f) = -\operatorname{Hess}_p f$. Le direzioni positive diventano negative, quindi l'indice è $n - \lambda$.
2. $d(\varphi \circ f) = \varphi'(f) \, df$, quindi i punti critici sono gli stessi. In un punto critico il termine con $\varphi''$ contiene $df_p = 0$. Quindi l'hessiana è $\varphi'(f(p)) \operatorname{Hess}_p f$, un multiplo positivo. La funzione $\varphi \circ f$ è una funzione di Morse con gli stessi indici.
3. $d(f^2) = 2f \, df$, e poiché $f$ non ha zeri, i punti critici sono gli stessi. L'hessiana in $p$ è $2f(p) \operatorname{Hess}_p f$. Quindi $f^2$ è una funzione di Morse, con indice $\lambda$ dove $f(p) > 0$ e $n - \lambda$ dove $f(p) < 0$. In uno zero $q$ di $f$ vale anche $d(f^2)_q = 0$, quindi tutti gli zeri sono punti critici di $f^2$, con hessiana $2 \, df_q(v) \, df_q(w)$. Questa forma ha rango al più $1$. Per $n \geq 2$ è degenere. Per $n = 1$ è non degenere esattamente se $df_q \neq 0$. Per $n = 0$ tutti i punti sono critici e non degeneri per ogni funzione.
:::

::: solution exr:mrse-one-variable
1. L'integrazione per parti come nel @lem:mrse-hadamard dà $f(x) = x^2 g(x)$. La funzione $g$ è liscia e $g(0) = \frac12 f''(0) > 0$. Quindi $\sqrt g$ è liscia in un intorno di $0$ e $y = x\sqrt{g(x)}$ ha derivata $\sqrt{g(0)} \neq 0$ in $0$.
2. Sia $z$ una coordinata in un intorno di $0$ con $z^2 = f = y^2$. Allora $z(0) = 0$ e $z = \pm y$ in ogni punto. Su ogni lato di $0$ né $y$ né $z$ si annullano, quindi il segno è costante lì. Se i segni sui due lati fossero diversi, $z$ sarebbe $|y|$ oppure $-|y|$, e questa non ha derivata in $0$. Quindi $z = y$ oppure $z = -y$.
3. $1 - \cos x = 2\sin^2(x/2)$ dà $y = \sqrt2 \sin(x/2)$. La sua derivata $\cos(x/2)/\sqrt2$ è positiva esattamente su $(-\pi, \pi)$ intorno a $0$, e in $\pm\pi$ si trovano i punti critici successivi di $f$. Allo stesso modo $\cosh x - 1 = 2\sinh^2(x/2)$ dà $y = \sqrt2 \sinh(x/2)$, una coordinata su tutto $\mathbb{R}$.
:::

::: solution exr:mrse-odd
1. Per l'@exr:mrse-negative $c_k(-f) = c_{n-k}(f)$. Applica l'@eq:mrse-euler a tutte e due le funzioni:
$$ \chi(M) = \sum_k (-1)^k c_{n-k}(f) = (-1)^n \sum_k (-1)^k c_k(f) = (-1)^n \chi(M) . $$
Per $n$ dispari questo dà $\chi(M) = 0$.
2. Il numero $\sum c_k$ ha la stessa parità di $\sum (-1)^k c_k = 0$.
3. Il numero ha la parità di $\chi(M)$. Per una superficie connessa è dispari esattamente quando $M$ è un certo $N_h$ con $h$ dispari, poiché $\chi(M_g) = 2 - 2g$ e $\chi(N_h) = 2 - h$. Per una superficie con più componenti è dispari esattamente quando il numero di queste componenti è dispari.
:::

::: solution exr:mrse-product
1. $dh = (df, dg)$ si annulla in $(x, y)$ esattamente quando $x$ e $y$ sono critici. In coordinate prodotto la matrice hessiana ha le due matrici hessiane come blocchi e $0$ negli altri posti. Quindi è invertibile e gli indici si sommano. Questo dà la formula. Per $\chi$ si moltiplica:
$$ \sum_k (-1)^k c_k(h) = \Bigl( \sum_i (-1)^i c_i(f) \Bigr) \Bigl( \sum_j (-1)^j c_j(g) \Bigr) . $$
2. Per il @thm:mrse-cw $M$ e $N$ sono omotopicamente equivalenti a complessi CW finiti. Quindi il @thm:cup-kunneth dà $\dim H^k(M \times N; F) = \sum_{i+j=k} \dim H^i(M; F) \dim H^j(N; F)$. Su un campo omologia e coomologia hanno le stesse dimensioni (@thm:coh-uct). Quindi i numeri di Betti soddisfano la stessa formula dei $c_k$ e $h$ è perfetta.
3. La funzione $\cos x$ su $S^1$ ha i numeri $1, 1$, quindi è perfetta. Per la parte 2 la funzione $\cos x_1 + \dots + \cos x_n$ è perfetta su $T^n$ con $c_k = b_k = \binom{n}{k}$. Quindi ogni funzione di Morse ha almeno $\sum_k b_k = 2^n$ punti critici, e questa ne ha esattamente tanti.
:::

::: solution exr:mrse-spheres
1. La funzione $x_0$ su $S^p$ ha i punti critici $\pm\mathbf{e}_0$. Nelle vicinanze di essi si ha $x_0 = \pm\sqrt{1 - |x'|^2}$ nelle altre coordinate $x'$. Quindi $\mathbf{e}_0$ è un massimo non degenere di indice $p$, e $-\mathbf{e}_0$ è un minimo di indice $0$. Per l'@exr:mrse-product $f$ ha quattro punti critici.

| $(x_0, y_0)$ | $(-1, -1)$ | $(1, -1)$ | $(-1, 1)$ | $(1, 1)$ |
| --- | --- | --- | --- | --- |
| Valore | $-3$ | $-1$ | $1$ | $3$ |
| Indice | $0$ | $p$ | $q$ | $p + q$ |

2. Le differenze degli indici sono $p$, $q$, $|p - q|$ e $p + q$. Quindi servono $p \geq 2$, $q \geq 2$ e $|p - q| \neq 1$.
3. L'inclusione $x \mapsto (x, y_0)$ di $S^p$ seguita dalla proiezione su $S^p$ è l'identità. Quindi $H_p(S^p \times S^q) \to H_p(S^p) \cong \mathbb{Z}$ è suriettiva, e nello stesso modo $H_q(S^p \times S^q) \to H_q(S^q)$ lo è. Per $p = q$ le due proiezioni insieme danno un'applicazione suriettiva su $\mathbb{Z}^2$, poiché l'inclusione di un fattore seguita dalla proiezione sull'altro è costante. Quindi su $\mathbb{Q}$ si ha $b_p \geq 1$ e $b_q \geq 1$, e $b_p \geq 2$ per $p = q$. Inoltre $b_0 = 1$, poiché il prodotto è connesso. Questi limiti sono i numeri $c_0$, $c_p$ e $c_q$, quindi per le disuguaglianze deboli si tratta di uguaglianze. I numeri $c_k$ e $b_k$ hanno la stessa somma alternata, quindi anche $b_{p+q} = c_{p+q} = 1$.

Quindi $f$ è perfetta su $\mathbb{Q}$ e tutti i differenziali di bordo cellulare hanno rango $0$. Essendo matrici a interi, sono nulle. Quindi $H_k(S^p \times S^q; \mathbb{Z})$ è libero di rango $c_k$: un addendo $\mathbb{Z}$ per ognuno dei gradi $0$, $p$, $q$ e $p + q$, e $\mathbb{Z}^2$ nel grado $p$ se $p = q$.
:::

::: solution exr:mrse-three
1. Su ogni componente $f$ ha un minimo e un massimo. Sono punti distinti, poiché una funzione costante su una superficie ha solo punti critici degeneri. Quindi ogni componente ha almeno due punti critici, e c'è una sola componente.
2. C'è un punto di indice $0$ e uno di indice $2$. Per l'@eq:mrse-strong con $k = 1$ si ha $c_1 \geq c_0 - 1 + b_1 \geq c_0 - 1$, e per $-f$ questo dice $c_1 \geq c_2 - 1$. Se il terzo indice fosse $0$ o $2$, allora $c_1 = 0$ e $c_0 = 2$ oppure $c_2 = 2$, una contraddizione. Quindi il terzo indice è $1$.
3. Ora $\chi(M) = 1 - 1 + 1 = 1$. Per il @thm:cw-rado e il @lem:cw-one-polygon $M$ è omeomorfa alla superficie di una parola, e il @thm:cw-classification elenca queste superfici. $S^2$ e $M_g$ hanno caratteristica di Eulero pari, e $N_h$ ha $2 - h$. Quindi $M$ è omeomorfa a $N_1 = \mathbb{R}P^2$. La funzione $x_1^2 + 2x_2^2$ dell'@ex:mrse-rpn per $n = 2$ ha tre punti critici.
:::

::: solution exr:mrse-focal
1. La derivata di $L_p$ nella direzione $w \in T_xM$ è $2\langle x - p, w \rangle$. Si annulla per ogni $w$ esattamente se $p - x \perp T_xM$.
2. Sia $x(u)$ una parametrizzazione di $M$ vicino al punto, con derivate parziali $x_i$ e $x_{ij}$, e sia $v = p - x$. L'hessiana di $L_p$ è data da
$$ \tfrac12 \operatorname{Hess}(x_i, x_j) = \langle x_i, x_j \rangle - \langle x_{ij}, v \rangle . $$
Prendi una curva $(x(t), v(t))$ in $\nu_M$ passante per $(x, v)$ con $\dot x = w = \sum_i a_i x_i$. Deriva $\langle x_j(x(t)), v(t) \rangle = 0$ per ottenere $\langle x_j, \dot v \rangle = -\sum_i a_i \langle x_{ij}, v \rangle$. Quindi
$$ \langle x_j, \dot x + \dot v \rangle = \tfrac12 \operatorname{Hess}(w, x_j) , \qquad dE(\dot x, \dot v) = \dot x + \dot v . $$
Supponi che $dE$ si annulli su $(\dot x, \dot v) \neq 0$. Se $w = \mathbf{0}$, allora $\dot x + \dot v = \dot v \neq \mathbf{0}$, una contraddizione. Quindi $w \neq \mathbf{0}$ e $\operatorname{Hess}(w, \cdot) = 0$, e il punto critico è degenere.

Viceversa supponi $w \neq \mathbf{0}$ e $\operatorname{Hess}(w, \cdot) = 0$. Allora $m = \dot x + \dot v$ è ortogonale a $T_xM$ per ogni curva con $\dot x = w$. Il vettore $(\mathbf{0}, m)$ è tangente alla fibra di $\nu_M$ in $(x, v)$, quindi $(w, \dot v - m)$ è un vettore tangente a $\nu_M$. Non è $0$ e $dE$ lo manda in $\mathbf{0}$. Le dimensioni di $\nu_M$ e di $\mathbb{R}^N$ sono uguali, quindi $(x, v)$ è un punto critico di $E$.

Quindi $L_p$ è una funzione di Morse esattamente quando $p$ è un valore regolare di $E$. Per il @thm:msrd-morse-sard quasi ogni $p$ lo è.
3. Per $p = x(s) + \rho n(s)$ la formula della parte 2 con $|x'| = 1$ e $\langle x'', p - x \rangle = \rho\kappa$ dà $\operatorname{Hess}(x', x') = 2(1 - \rho\kappa)$. Il punto è degenere esattamente per $\rho = 1/\kappa$, quando $p$ è il centro di curvatura. L'indice è $1$ per $\rho\kappa > 1$, quando $p$ si trova oltre il centro di curvatura. Per tutti gli altri $\rho \neq 1/\kappa$ è $0$.
4. Nella coordinata $x$ si ha $L_p = x^2 + (x^2 - t)^2$, con derivata prima $2x(1 + 2x^2 - 2t)$ e derivata seconda $2 + 12x^2 - 4t$. Per $t < \frac12$ l'unico punto critico è $x = 0$, con indice $0$. Per $t > \frac12$ il punto $x = 0$ ha indice $1$, e ci sono altri due punti, $x = \pm\sqrt{t - \frac12}$, con derivata seconda $8t - 4 > 0$ e indice $0$. Per $t = \frac12$ il punto $x = 0$ è degenere, e $(0, \frac12)$ è il centro di curvatura nel vertice.
:::

::: solution exr:mrse-strong
Sia $s_k = \sum_{i \leq k} (-1)^{k-i}(c_i - b_i)$ e $s_{-1} = 0$. Allora $s_k + s_{k-1} = c_k - b_k$ per ogni $k \geq 0$, e le disuguaglianze forti dicono $s_k \geq 0$.

1. La somma di $s_k \geq 0$ e $s_{k-1} \geq 0$ è $c_k - b_k \geq 0$. Per $k = n + 1$ si ha $s_{n+1} = -s_n$, poiché $c_{n+1} = b_{n+1} = 0$. Tutti e due sono almeno $0$, quindi $s_n = 0$. Questa è la formula per le somme alternate.
2. Se valgono le disuguaglianze forti, allora $s_k = 0$ per ogni $k \geq n$ per la parte 1. Poni $r_k = s_k$. Il coefficiente di $t^k$ in $(1 + t)\sum r_kt^k$ è $r_k + r_{k-1} = c_k - b_k$, e questa è l'@eq:mrse-polynomial. Viceversa, supponi che valga l'@eq:mrse-polynomial con $r_k \geq 0$. Allora $r_k + r_{k-1} = c_k - b_k$ con $r_{-1} = 0$. Per induzione $r_k = s_k$, quindi $s_k \geq 0$.
3. Da $0 = c_{k-1} \geq b_{k-1} \geq 0$ ottieni $r_{k-1} + r_{k-2} = 0$, quindi $r_{k-1} = 0$. Allo stesso modo $r_{k+1} + r_k = 0$ dà $r_k = 0$. Quindi $c_k - b_k = r_k + r_{k-1} = 0$.
4. Per $k = 1$ la disuguaglianza forte è $c_1 - c_0 \geq b_1 - b_0$, e qui $b_0 = 1$ e $b_1 \geq 0$.
:::

::: solution exr:mrse-grassmannian
1. La proiezione su $e^{tY}S$ è $e^{tY}P_Se^{-tY}$, poiché $e^{tY}$ è unitaria. Con $P = P_S$ la derivata di $f$ è
$$ \operatorname{tr}\bigl( D(YP - PY) \bigr) = \operatorname{tr}\bigl( Y(PD - DP) \bigr) . $$
La matrice $Z = PD - DP$ è antihermitiana. In un punto critico la derivata si annulla per $Y = Z$. Ma $\operatorname{tr}(Z^2) = -\operatorname{tr}(ZZ^*)$ è meno la somma dei quadrati dei valori assoluti degli elementi di $Z$. Quindi $Z = 0$ e $P$ commuta con $D$. Gli elementi diagonali di $D$ sono distinti, quindi $P$ è diagonale, con elementi $0$ e $1$. Quindi $S$ è lo spazio generato da due dei vettori $\mathbf{e}_i$, e esistono $\binom42 = 6$ spazi di questo tipo.
2. Si ordina la base ponendo $I$ per prima. Le colonne di $B = \begin{pmatrix} 1 \\ A \end{pmatrix}$ costituiscono una base di $S$, e $P_S = B(B^*B)^{-1}B^*$. Siano $D_I$ e $D_J$ i blocchi di $D$. Allora
$$ f(S) = \operatorname{tr}\bigl( (1 + A^*A)^{-1}(D_I + A^*D_JA) \bigr) = \operatorname{tr} D_I + \operatorname{tr}(A^*D_JA) - \operatorname{tr}(A^*A D_I) + O(|A|^4) . $$
Le due tracce del secondo ordine sono $\sum j|a_{ji}|^2$ e $\sum i|a_{ji}|^2$. Questo dà la tesi. In particolare tutti e sei i punti sono critici e non degeneri.
3. Ogni coppia $(i, j)$ con $j < i$ dà due direzioni negative, la parte reale e la parte immaginaria di $a_{ji}$. Quindi l'indice dello spazio generato da $I$ è il doppio del numero di coppie $i \in I$, $j \in J$ con $j < i$.

| $I$ | $1, 2$ | $1, 3$ | $1, 4$ | $2, 3$ | $2, 4$ | $3, 4$ |
| --- | --- | --- | --- | --- | --- | --- |
| Valore | $3$ | $4$ | $5$ | $5$ | $6$ | $7$ |
| Indice | $0$ | $2$ | $4$ | $4$ | $6$ | $8$ |

Tutti gli indici sono pari. Per il @cor:mrse-lacunary $H_k(X; \mathbb{Z})$ è $\mathbb{Z}$ per $k = 0, 2, 6, 8$, è $\mathbb{Z}^2$ per $k = 4$ ed è $0$ in tutti gli altri gradi. Quindi $\chi(X) = 6$.
4. Con $Y$ antisimmetrico e $A$ reale vale lo stesso calcolo, e ogni coppia dà una direzione negativa. Gli indici sono quindi $0, 1, 2, 2, 3, 4$ e $\chi(X') = 1 - 1 + 2 - 1 + 1 = 2$. I numeri di Betti su ogni campo sono al più $1, 1, 2, 1, 1$. Il principio delle lacune non si applica e per determinare l'omologia bisognerebbe studiare gli omomorfismi di bordo.
:::

::: solution exr:mrse-orthogonal
1. Vale $\operatorname{tr}(U\Sigma VX) = \operatorname{tr}(\Sigma \cdot VXU)$, e $X \mapsto VXU$ è un diffeomorfismo di $O(3)$. Manda punti critici in punti critici e conserva le hessiane. Può scambiare le due componenti.
2. Sia $D = \Sigma$. Come nell'@ex:mrse-so3, $X$ è critico esattamente quando $S = \Sigma X$ è simmetrica, e in un punto critico diagonale $X = \operatorname{diag}(e_1, e_2, e_3)$ la hessiana è data dall'@eq:mrse-so3 con $d_i = \sigma_i$.

Se $\sigma_i = \sigma_j$ per un certo $i \neq j$, prendi una diagonale $X$ con $e_i = 1$ e $e_j = -1$. È critica e il coefficiente di $a_{ij}^2$ è $0$. Quindi $f$ non è una funzione di Morse.

Siano i $\sigma_i$ distinti. Se $S = \Sigma X$ è simmetrica, allora $S^2 = SS^T = \Sigma^2$, quindi $S$ commuta con $\Sigma^2$ ed è diagonale. La riga $i$ di $\Sigma X$ è $\sigma_i$ volte la riga $i$ di $X$. Quindi per $\sigma_i > 0$ la riga $i$ di $X$ è $\pm\mathbf{e}_i$. Al più un $\sigma_i$ è $0$. La riga che gli corrisponde è un versore ortogonale agli altri due, quindi è anch'essa $\pm\mathbf{e}_i$. Perciò $X$ è diagonale. Per $i < j$ il numero $\sigma_ie_i + \sigma_je_j$ ha il segno di $e_j$, poiché $\sigma_j > \sigma_i \geq 0$. Quindi tutti i coefficienti dell'hessiana sono diversi da $0$ e $f$ è una funzione di Morse.
3. I punti critici sono le otto matrici $\operatorname{diag}(e_1, e_2, e_3)$. L'indice è il numero di coppie $i < j$ con $e_j = 1$, quindi $e_2 = 1$ contribuisce $1$ e $e_3 = 1$ contribuisce $2$. Il segno $e_1$ non influisce sull'indice. Per ogni scelta di $e_2$ ed $e_3$ è determinato dal determinante. Quindi su ogni componente c'è un punto critico di ogni indice $0, 1, 2, 3$.
4. Per valori singolari distinti $\sigma_1 < \dots < \sigma_n$ i punti critici nel caso $D = \Sigma$ sono le matrici $\operatorname{diag}(e_1, \dots, e_n)$ e l'indice è la somma di tutti i $j - 1$ con $e_j = 1$. La dimostrazione è la stessa. Su ogni componente il segno $e_1$ è determinato dagli altri. Quindi i numeri $c_k$ sono i coefficienti di
$$ (1 + t)(1 + t^2) \cdots (1 + t^{n-1}) . $$
Per $n = 4$ ottieni $1 + t + t^2 + 2t^3 + t^4 + t^5 + t^6$. Quindi $SO(4)$ ha due punti critici di indice $3$ e uno di ogni altro indice da $0$ a $6$.
:::

::: solution exr:mrse-fundamental-group
1. Per il @thm:mrse-cw $M$ è omotopicamente equivalente a un complesso CW finito $K$ con $c_k$ celle di dimensione $k$. $K$ è connesso, e lo è anche il suo scheletro $1$-dimensionale, poiché il bordo di una cella di dimensione almeno $2$ ha immagine connessa. Sia $T$ un albero massimale nello scheletro $1$-dimensionale. Contiene tutti i $c_0$ vertici, quindi ha $c_0 - 1$ spigoli. Per la @prop:cw-presentation $\pi_1(K)$ ha un generatore per ognuno dei restanti $c_1 - c_0 + 1$ spigoli e una relazione per ognuna delle $c_2$ celle di dimensione $2$.
2. I minimi locali sono i punti critici di indice $0$, quindi $c_0 = 1$ e $c_1 = 0$. Quindi non c'è alcun generatore.
3. Qui $c_0 = c_3 = 1$. Per la @prop:pdual-odd-euler $0 = \chi(M) = c_0 - c_1 + c_2 - c_3$, quindi $c_1 = c_2$. La presentazione della parte 1 ha $c_1$ generatori e $c_2$ relazioni.
:::

::: solution exr:mrse-hypersurface
1. $V$ ha dimensione complessa $n = 2$. Per il @thm:mrse-affine-varieties la sua omologia si annulla in tutti i gradi $k > 2$ e $H_2$ è libera.
2. Sia $G = w\,g(z_1, z_2) - 1$. Su $V = \{ G = 0 \}$ si ha $\partial G/\partial w = g \neq 0$, quindi $V$ è un'ipersuperficie affine non singolare. L'applicazione $(z_1, z_2) \mapsto (z_1, z_2, 1/g(z_1, z_2))$ da $U$ a $V$ è liscia e la proiezione è la sua inversa liscia. Quindi $H_k(U; \mathbb{Z}) = 0$ per $k \geq 3$ e $H_2(U; \mathbb{Z})$ è libera di rango finito.
3. Per $g = z_1z_2$ ottieni $U = (\mathbb{C} \setminus \{ 0 \})^2$, che è omotopicamente equivalente al toro $S^1 \times S^1$. Quindi $H_2(U) \cong \mathbb{Z}$. Lo spazio $\mathbb{C}^2 \setminus \{ \mathbf{0} \}$ è omotopicamente equivalente a $S^3$ e ha $H_3 \cong \mathbb{Z}$. Quindi non è $U$ per un polinomio non costante. Per $g$ costante l'insieme $U$ è vuoto oppure $\mathbb{C}^2$.
4. Il passaggio è l'@eq:mrse-minus. Uno spazio tangente reale non ha moltiplicazione per $i$ e la forma quadratica $B(v, v)$ può avere lo stesso segno per ogni $v$. Sulla sfera $L_p$ ha un massimo di indice $2$ per ogni $p \neq \mathbf{0}$.
:::

::: solution exr:mrse-lefschetz
1. L'insieme $\{ x \in V : L_p(x) < a \}$ è aperto in $V$ e $V$ è aperto in $W$. Quindi il suo complementare $W_a$ è chiuso. L'insieme $\{ x \in V : L_p(x) \leq a \}$ è compatto, poiché $L_p$ è propria. Quindi il suo complementare in $W$ è aperto. Contiene $A$ e sta in $W_a$. Sia $O$ un intorno aperto di $A$. Allora $W \setminus O$ è un sottoinsieme compatto di $V$, quindi $L_p < a$ su di esso per $a$ abbastanza grande, e allora $W_a \subseteq O$.
2. Per la @prop:mrse-half-index un punto critico di $L_p$ ha indice $\lambda \leq n$. Per $-L_p$ il suo indice è $2n - \lambda \geq n$. Per la @prop:mrse-finite ci sono solo un numero finito di punti critici. Sia $V^s = \{ x \in V : L_p(x) \geq s \}$, un sottoinsieme di livello di $-L_p$. Gli insiemi compresi fra due livelli sono compatti. Quindi il @thm:mrse-regular-interval e il @thm:mrse-cell valgono per $-L_p$, e per $s < s'$ con al più un valore critico fra essi, $V^s$ è omotopicamente equivalente a $V^{s'}$ con celle di dimensione almeno $n$ attaccate. L'equivalenza nel @thm:mrse-cell è un'inclusione, quindi $H_k(V^s, V^{s'}) = 0$ per $k < n$. Scendi da $s' = a$ in un numero finito di passi a un livello $s < 0$, dove $V^s = V$. Le successioni esatte delle terne danno $H_k(V, V^a) = 0$ per $k < n$.

Per la parte 1 l'insieme chiuso $A$ sta nell'interno di $W_a$. Quindi il @thm:exc-excision, con $Z = A$, dà
$$ H_k(W, W_a) \cong H_k(W \setminus A, W_a \setminus A) = H_k(V, V^a) = 0 \qquad \text{per } k < n . $$
3. Sia $a$ maggiore di tutti i valori critici. L'interno di $W_a$ è un intorno di $A$, quindi il @thm:tubn-tubular dà un tubo di $A$ in esso. Poiché $A$ è compatto, come $T$ possiamo prendere un tubo chiuso di raggio piccolo. Si retrae su $A$ lungo le fibre, quindi $A \to T$ è un'equivalenza omotopica. Per la parte 1 esiste un $a' > a$ con $W_{a'} \subseteq T$.

Per la parte 1 del @thm:mrse-regular-interval per $-L_p$ esiste una deformazione di $V^a$ in $V^{a'}$ che non sposta i punti di $V^{a'}$. Prolungala con l'identità su $A$. $W_a$ è l'unione degli insiemi chiusi $W_{a'}$ e $\{ x \in V : a \leq L_p(x) \leq a' \}$, e la deformazione è continua su tutti e due. Quindi $W_{a'} \to W_a$ è un'equivalenza omotopica.

Nella successione $H_k(A) \to H_k(W_{a'}) \to H_k(T) \to H_k(W_a)$ siano $\alpha$, $\beta$ e $\gamma$ le tre applicazioni. Sappiamo che $\beta\alpha$ e $\gamma\beta$ sono isomorfismi. Quindi $\beta$ è suriettiva e iniettiva, e quindi un isomorfismo. Allora $\alpha$ e $\gamma$ sono anch'esse isomorfismi, e lo è anche $\gamma\beta\alpha$.
4. Per la parte 3, $H_k(W_a, A) = 0$ per ogni $k$. La successione esatta della terna $(W, W_a, A)$ dà allora $H_k(W, A) \cong H_k(W, W_a)$, e questa è $0$ per $k < n$. L'enunciato su $H_k(A) \to H_k(W)$ è la successione esatta della coppia (@prop:exc-pair-sequence).

Per $W = \mathbb{C}P^n$ l'insieme $A$ è un iperpiano $\mathbb{C}P^{n-1}$ in esso. L'inclusione induce isomorfismi per $k \leq 2n - 2$, e questo è più di quanto afferma il teorema. Per la superficie prendi il piano $z_0 = z_3$. La conica $A$ è $z_0^2 = z_1z_2$ ed è diffeomorfa a $\mathbb{C}P^1$. Il teorema afferma che $H_0(A) \to H_0(W)$ è un isomorfismo e che $H_1(A) = 0 \to H_1(W)$ è suriettiva. Per l'@exr:mrse-spheres si ha $H_1(W) = 0$, come deve essere, e $H_2(W) \cong \mathbb{Z}^2$. Quindi $H_2(A) \cong \mathbb{Z} \to H_2(W)$ non è suriettiva, e il limite per $k$ non può essere più grande.
:::

::: solution exr:mrse-random
I numeri seguenti provengono dal test `TestRandomPolynomials` in `examples/G9/morse`, con un seme fisso.

1. La ricerca termina per tutte le $200$ funzioni. In ogni caso $c_0 - c_1 + c_2 = 0$, $c_0 \geq 1$ e $c_1 \geq c_0 + 1$. Quest'ultima è la disuguaglianza forte per $k = 1$, poiché $b_1 - b_0 = 1$.
2. Il numero di punti critici è il seguente.

| Punti critici | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Funzioni | 2 | 1 | 2 | 17 | 31 | 50 | 31 | 32 | 13 | 11 | 3 | 4 | 3 |

Da $c_1 = c_0 + c_2$ si vede che il numero è $2c_1$, quindi è pari. Il più piccolo numero possibile $4$ non compare qui.
3. Le $200$ funzioni hanno $971$ minimi, $1953$ punti di sella e $982$ massimi, cioè circa $4.9$, $9.8$ e $4.9$ per ogni funzione. Il numero di punti di sella è esattamente la somma degli altri due numeri. Se sostituiamo $a_{jk}$ con $-a_{jk}$, la distribuzione non cambia e $f$ diventa $-f$. Quindi i numeri attesi di minimi e massimi sono uguali, e la differenza nell'esperimento è dovuta al caso.
:::

::: solution exr:mrse-lean
Il primo teorema divide una funzione liscia con $k(0) = 0$ per $x$, ottenendo come quoziente l'integrale $\int_0^1 k'(xt) \, dt$. Lo usiamo due volte e otteniamo $f(x) = x^2q(x)$. La derivata seconda in $0$ è $2q(0)$, quindi $q(0) > 0$, e $y = x\sqrt{q(x)}$ è la funzione che cerchiamo.

```lean
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.Analysis.Calculus.ParametricIntervalIntegral
import Mathlib.Analysis.SpecialFunctions.Sqrt
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open scoped ContDiff Topology

/-- A smooth function that vanishes at `0` is `x` times a smooth function. -/
theorem exists_eq_mul (k : ℝ → ℝ) (hk : ContDiff ℝ ∞ k) (h0 : k 0 = 0) :
    ∃ g : ℝ → ℝ, ContDiff ℝ ∞ g ∧ ∀ x, k x = x * g x := by
  have hd : ContDiff ℝ ∞ (deriv k) := (contDiff_infty_iff_deriv.1 hk).2
  refine ⟨fun x ↦ ∫ t in (0 : ℝ)..1, deriv k (x * t), ?_, fun x ↦ ?_⟩
  · exact ContDiff.parametric_intervalIntegral (f := fun p : ℝ × ℝ ↦ deriv k (p.1 * p.2))
      (hd.comp (contDiff_fst.mul contDiff_snd))
  · have h (t : ℝ) : HasDerivAt (fun t ↦ k (x * t)) (x * deriv k (x * t)) t := by
      have h1 : HasDerivAt (fun t : ℝ ↦ x * t) x t := by
        simpa using (hasDerivAt_id t).const_mul x
      have h2 := (hk.differentiable (by simp) (x * t)).hasDerivAt
      rw [mul_comm]
      exact h2.comp t h1
    have hc : Continuous fun t ↦ x * deriv k (x * t) := by
      have := hd.continuous
      fun_prop
    have h3 := intervalIntegral.integral_eq_sub_of_hasDerivAt (a := 0) (b := 1)
      (fun t _ ↦ h t) (hc.intervalIntegrable _ _)
    rw [intervalIntegral.integral_const_mul] at h3
    simpa [h0] using h3.symm

/-- The product rule for `x * g x`. -/
theorem hasDerivAt_mul_self {g : ℝ → ℝ} {g' x : ℝ} (h : HasDerivAt g g' x) :
    HasDerivAt (fun t ↦ t * g t) (g x + x * g') x := by
  simpa using (hasDerivAt_id' x).fun_mul h

example (f : ℝ → ℝ) (hf : ContDiff ℝ ∞ f) (h0 : f 0 = 0) (h1 : deriv f 0 = 0)
    (h2 : 0 < deriv (deriv f) 0) :
    ∃ y : ℝ → ℝ, ContDiffAt ℝ ∞ y 0 ∧ y 0 = 0 ∧ 0 < deriv y 0 ∧
      ∀ᶠ x in 𝓝 0, f x = y x ^ 2 := by
  obtain ⟨g, hg, hfg⟩ := exists_eq_mul f hf h0
  have dg (x : ℝ) : HasDerivAt g (deriv g x) x := (hg.differentiable (by simp) x).hasDerivAt
  have df : deriv f = fun x ↦ g x + x * deriv g x := by
    funext x
    rw [show f = fun x ↦ x * g x from funext hfg]
    exact (hasDerivAt_mul_self (dg x)).deriv
  have g0 : g 0 = 0 := by simpa [df] using h1
  obtain ⟨q, hq, hgq⟩ := exists_eq_mul g hg g0
  have dq (x : ℝ) : HasDerivAt q (deriv q x) x := (hq.differentiable (by simp) x).hasDerivAt
  have hg' : ContDiff ℝ ∞ (deriv g) := (contDiff_infty_iff_deriv.1 hg).2
  have g1 : deriv g 0 = q 0 := by
    rw [show g = fun x ↦ x * q x from funext hgq]
    simpa using (hasDerivAt_mul_self (dq 0)).deriv
  have q0 : 0 < q 0 := by
    have h3 := (dg 0).fun_add
      (hasDerivAt_mul_self (hg'.differentiable (by simp) 0).hasDerivAt)
    have h4 : deriv (deriv f) 0 = q 0 + q 0 := by
      rw [df]
      simpa [g1] using h3.deriv
    linarith
  have hs : ContDiffAt ℝ ∞ (fun x ↦ √(q x)) 0 := hq.contDiffAt.sqrt q0.ne'
  refine ⟨fun x ↦ x * √(q x), contDiffAt_id.mul hs, by simp, ?_, ?_⟩
  · rw [(hasDerivAt_mul_self (hs.differentiableAt (by simp)).hasDerivAt).deriv]
    simpa using q0
  · filter_upwards [hq.continuous.continuousAt.eventually (lt_mem_nhds q0)] with x hx
    rw [mul_pow, Real.sq_sqrt hx.le, hfg, hgq]
    ring
```
:::
