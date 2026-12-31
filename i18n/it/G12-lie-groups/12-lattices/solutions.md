---
title: Risposte e soluzioni
source: content/G12-lie-groups/12-lattices/solutions.md
source_hash: "43887031"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mahl-opening
1. Il determinante è $2 \cdot \frac12 - 0 = 1$. Poiché $(0, 1) = 2(1, \frac12) - (2, 0)$, il punto appartiene al reticolo. I numeri $2$ e $-1$ non hanno fattore comune, quindi il vettore è primitivo.
2. La media dipende solo dal volume di $B$. Due insiemi di stesso volume danno la stessa media, qualunque sia la loro forma.
3. In dimensione $1$ l'unico reticolo di covolume $1$ è $\mathbb{Z}$. Non esiste scelta casuale, e il numero di interi non nulli in un insieme non è la sua lunghezza.
:::

::: answer chk:mahl-lattices
1. In $\mathbb{Z}$ e in $\mathbb{R}$ la risposta è la stessa: i gruppi $m\mathbb{Z}$ con $m \ge 1$. I quozienti hanno $m$ elementi e lunghezza $m$. Il gruppo $\{0\}$ ha un covolume infinito in tutti e due i casi.
2. Un sottogruppo discreto è chiuso, e qui è compatto e discreto, quindi è finito. L'insieme $F = G$ incontra ogni classe laterale in $|\Gamma|$ punti, quindi $\operatorname{covol}(\Gamma) = 1/|\Gamma|$ per il @lem:mahl-count.
3. Per l'@eq:mahl-unfold la misura $\lambda$, e quindi il covolume, viene moltiplicata per $5$.
:::

::: answer chk:mahl-modular
1. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ e $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, oppure i loro opposti.
2. L'area della parte $y > 2$ è $\int_2^\infty dy/y^2 = \frac12$. La quota è $\frac12 \cdot \frac3\pi \approx 0.4775$.
3. Per $|\tau| = 1$ il vettore $\tau$ è lungo esattamente $1$. Allora la base con primo vettore $\tau$ può avere anch'essa la sua forma in $\mathcal{F}$. Infatti $\tau \mapsto -1/\tau$ manda l'arco in sé.
:::

::: answer chk:mahl-siegel
1. Qui $a_1 = 1$, $a_2 = \frac{\sqrt3}{2}$ e $n_{12} = \frac12$. Quindi $a_1/a_2 = \frac{2}{\sqrt3}$ e tutte e due le condizioni valgono con uguaglianza. Il covolume non conta per loro.
2. La dimostrazione usa $|w| \ge |v_1|$ per ogni $w \in \Lambda$ non nullo. Questo dà l'@eq:mahl-projection e quindi la disuguaglianza inferiore per $a_2/a_1$.
3. I numeri $i(n - i)$ sono $3$, $4$, $3$. Il limite è $\frac{1}{36}(\frac{2}{\sqrt3})^{10} = \frac{1}{36}(\frac43)^5 \approx 0.1171$.
:::

::: answer chk:mahl-criterion
1. Per $c > (4/3)^{1/4}$, per il @cor:mahl-systole.
2. Per l'@eq:mahl-ell si ha $\ell(h\Lambda) \ge \ell(\Lambda)/\max_{h \in C}\lVert h^{-1} \rVert$. D'altra parte, l'insieme è l'immagine di $C$ con un'applicazione continua. Quindi è compatto, e il criterio dà $r$.
3. $\operatorname{diag}(1/t, 1/t, t^2)\mathbb{Z}^3$ per $t \to \infty$. Qui $a_1 = a_2 = 1/t$.
:::

::: answer chk:mahl-mean-value
1. Il vettore $0$ appartiene a ogni reticolo. Aggiungerebbe $f(0)$ al primo membro, mentre il secondo membro non cambia se si modifica $f$ in un solo punto.
2. Per $n = 1$ lo spazio $X_1$ è un punto, e $\sum_{m \ne 0} f(m)$ non è $\int f$. La dimostrazione usa il fatto che $G$ è transitiva sui vettori non nulli, mentre $SL(1, \mathbb{R}) = \{1\}$ non lo è.
3. I punti non nulli in $B$ vengono a coppie $\pm v$, quindi il loro numero è pari. Se ogni reticolo avesse un simile punto, il numero sarebbe almeno $2$ e la media non potrebbe essere $1$.
:::

::: answer chk:mahl-cocompact
1. $B(v, e) = 3v_1 - 3v_3$ e $Q(e) = 6$. Quindi $s_e(v) = v - (v_1 - v_3)(3, 0, 1) = (-2v_1 + 3v_3, \, v_2, \, -v_1 + 2v_3)$.
2. Una successione convergente di interi è eventualmente costante. Per $x^2 - \sqrt2y^2$ i coefficienti di $Q \circ \gamma_k$ sono della forma $a + b\sqrt2$ con $a$, $b$ interi. Questi numeri sono densi in $\mathbb{R}$, quindi il passaggio non funziona.
3. Niente di nuovo: $H = SO(n)$ è compatto e $H_{\mathbb{Z}}$ è finito.
:::

::: answer chk:mahl-dani
1. I vettori sono $(\frac q2 - p, q)$. Il più corto è $(1, 0)$, quindi $\ell(\Lambda_{1/2}) = 1$. Per $t$ grande, il vettore più corto di $g_t\Lambda_{1/2}$ è l'immagine di $(0, 2)$ e il limite è $2$.
2. $\lVert q(\alpha + 1) \rVert = \lVert q\alpha + q \rVert = \lVert q\alpha \rVert$ per ogni intero $q$.
3. Per $t \to -\infty$ il vettore $g_t(1, 0)$ ha lunghezza $e^t \to 0$, per ogni $\alpha$. Quindi l'orbita finisce sempre nella cuspide.
:::

::: answer chk:mahl-computing
1. Con $v = (4, 1)$, $w = (7, 2)$ ottieni $\frac{30}{17}$, quindi $m = 2$ e $u = (-1, 0)$. Poi $v = (-1, 0)$, $w = (4, 1)$, $m = -4$ e $u = (0, 1)$. Il reticolo è $\mathbb{Z}^2$.
2. La forma $x + iy$ appartiene a $\mathcal{F}$, quindi $v$ è un vettore minimo e $|v| = y^{-1/2}$. Il valore massimo è $(4/3)^{1/4} \approx 1.0746$, per $y = \frac{\sqrt3}{2}$.
3. Moltiplica un reticolo casuale di covolume $1$ per $\sqrt5$.
:::

## Esercizi

::: solution exr:mahl-points
(a) $\tau = i$. (b) Sottrai $(1, 2)$ da $(3, 1)$: la base $(1, 2)$, $(2, -1)$ è ortogonale e tutti e due i vettori hanno lunghezza $\sqrt5$. Quindi $\tau = i$. (c) Con $v = (1, 1)$ e $w = (3, 0) - (1, 1) = (2, -1)$ si ha $\langle v, w \rangle = 1$, $|v|^2 = 2$ e covolume $3$. Quindi $|\operatorname{Re}\tau| = \frac12$ e $\operatorname{Im}\tau = \frac32$. I punti $\pm\frac12 + \frac32i$ danno lo stesso reticolo. (d) $\langle v, w \rangle/|v|^2 = \frac12$ e $\operatorname{Im}\tau = 2\sqrt3/4$. Questo è l'angolo $\frac12 + \frac{\sqrt3}{2}i$, il reticolo esagonale.
:::

::: solution exr:mahl-reduce
Siano $v = (8, 3)$ e $w = (13, 5)$. Allora $\frac{119}{73}$ dà $m = 2$ e $u = (-3, -1)$. Poi $v = (-3, -1)$, $w = (8, 3)$ e $-\frac{27}{10}$ dà $m = -3$, $u = (-1, 0)$. Infine $v = (-1, 0)$, $w = (-3, -1)$ dà $m = 3$, $u = (0, -1)$. Quindi il reticolo è $\mathbb{Z}^2$. Lo si vede anche dal determinante $13 \cdot 3 - 5 \cdot 8 = -1$. Una matrice intera con determinante $\pm 1$ ha inversa intera.
:::

::: solution exr:mahl-not-lattice
Elementi distinti di $\Gamma$ hanno distanza almeno $1$ in una coordinata, quindi $\Gamma$ è discreto. Nelle coordinate $g = kan$ la moltiplicazione a destra per l'elemento di numero $m$ sostituisce $x = n_{12}$ con $x + m$ e lascia invarianti $k$ e $a$. Così l'insieme $F = \{ 0 \le x < 1 \}$ incontra ogni classe laterale $g\Gamma$ in esattamente un punto. Per il @lem:mahl-count e l'@eq:mahl-hyperbolic il covolume è $\mu_G(F) = \int_0^\infty dy/y^2 = \infty$.
:::

::: solution exr:mahl-hexagonal
1\. Per l'@eq:mahl-form-bound con $\ge$, un vettore $m + k\tau$ di lunghezza $1$ soddisfa $m^2 - |mk| + k^2 \le 1$, quindi $(m, k)$ è uno tra $\pm(1, 0)$, $\pm(0, 1)$, $\pm(1, 1)$, $\pm(1, -1)$. I vettori $\pm 1$ hanno sempre lunghezza $1$. I vettori $\pm\tau$ l'hanno per $|\tau| = 1$. Vale $|1 \pm \tau|^2 = 1 \pm 2x + |\tau|^2$. Questa vale $1$ solo per $|\tau| = 1$ e $x = \mp\frac12$. Quindi ci sono $6$ vettori minimi negli angoli, $4$ negli altri punti dell'arco e $2$ altrove.

2\. Se $\gamma$ fissa $\tau$, allora la base che $\gamma$ fornisce ha la stessa forma di $1, \tau$ e lo stesso covolume. Quindi è $\zeta, \zeta\tau$ con $|\zeta| = 1$, e $\zeta\Lambda = \Lambda$. Quindi $\zeta = \zeta \cdot 1$ è un vettore minimo. Se ce ne sono solo due, allora $\zeta = \pm 1$ e $\gamma = \pm I$. Se ce ne sono quattro, sono $\pm 1, \pm\tau$. Per $\zeta = \pm\tau$ anche $\tau^2$ è uno di essi. Ora $\tau \ne \pm 1$, quindi $\tau^2 = -1$ e $\tau = i$.

3\. Sono i reticoli esagonali (@cor:mahl-systole), quindi hanno $6$.
:::

::: solution exr:mahl-cocompact
La funzione $1$ appartiene a $C_c(G/\Gamma)$. Per il @lem:lhaa-fiber esiste $u \ge 0$ in $C_c(G)$ con $\sum_\gamma u(g\gamma) = 1$ per ogni $g$. Sia $u'$ un'altra funzione con questa proprietà. Poiché $\nu$ è invariante a destra,
$$ \int u \, d\nu = \int u(g)\sum_\gamma u'(g\gamma) \, d\nu(g) = \sum_\gamma \int u(g\gamma^{-1})u'(g) \, d\nu(g) = \int u' \, d\nu . $$ {#eq:mahl-same-mass}
Per $h \in G$ la funzione $u'(g) = u(hg)$ ha la stessa proprietà di $u$. Quindi $\int u(hg) \, d\nu(g) = \int u \, d\nu > 0$. Per la @prop:lhaa-modular una traslazione a sinistra moltiplica $\nu$ per una potenza $\Delta_G(h)^{\pm 1}$. Questo fattore deve essere $1$, quindi $\Delta_G = 1$. Per il @thm:lhaa-quotient-measure esiste una misura di Radon invariante $\lambda \ne 0$ su $G/\Gamma$. È finita, perché $G/\Gamma$ è compatta.
:::

::: solution exr:mahl-finite-index
Esiste una funzione continua $f > 0$ su $G$ con $\int f \, d\mu_G < \infty$, perché $G$ è unione di un numero numerabile di insiemi compatti. Per l'@eq:mahl-unfold la somma $s(g) = \sum_{\gamma \in \Gamma} f(g\gamma)$ ha integrale finito su $G/\Gamma$, quindi è finita quasi dappertutto. Poni $\varphi = f/s$ dove $s$ è finita, e $\varphi = 0$ altrove. Allora $\sum_{\gamma \in \Gamma}\varphi(g\gamma) = 1$ quasi dappertutto, e $\operatorname{covol}(\Gamma) = \int_G \varphi \, d\mu_G$ per l'@eq:mahl-unfold.

Sia $\Gamma$ l'unione disgiunta di $\Gamma'\delta_1, \dots, \Gamma'\delta_m$, e sia $\psi(g) = \sum_i \varphi(g\delta_i)$. Allora $\sum_{\gamma' \in \Gamma'}\psi(g\gamma') = \sum_{\gamma \in \Gamma}\varphi(g\gamma) = 1$ per quasi ogni $g$. Quindi $\operatorname{covol}(\Gamma') = \int_G \psi \, d\mu_G$. Per l'invarianza a destra questa vale $m\int_G \varphi \, d\mu_G = m\operatorname{covol}(\Gamma)$.
:::

::: solution exr:mahl-unipotent
Il gruppo $\Gamma$ delle matrici a coefficienti interi è discreto. Sia $g \in N$. La moltiplicazione a destra per $I + mE_{ij}$ con $i < j$ aggiunge $m$ volte la colonna $i$ di $g$ alla colonna $j$. Questo modifica $g_{ij}$ di $m$ e modifica nella colonna $j$ solo gli elementi sopra la riga $i$. Per ogni colonna $j = 2, \dots, n$ prendiamo $i = j - 1, j - 2, \dots, 1$ in questo ordine e scegli $m \in \mathbb{Z}$ tale che il nuovo $g_{ij}$ appartenga a $[0, 1)$. Nessun passo successivo modifica un elemento già fissata: i passi successivi nella stessa colonna modificano solo elementi in righe più alte, e i passi per altre colonne non modificano la colonna $j$. Così ogni classe laterale $g\Gamma$ incontra l'insieme compatto delle matrici in $N$ con elementi in $[0, 1]$ sopra la diagonale. Quindi $N/\Gamma$ è compatto, e $\Gamma$ è un reticolo per l'@exr:mahl-cocompact.
:::

::: solution exr:mahl-short
Per l'@eq:mahl-ell-y la condizione $\ell < r$ dice che $y > r^{-2}$. Per $r \le 1$ si ha $r^{-2} \ge 1$, quindi si tratta di tutta la striscia $|x| \le \frac12$ sopra $r^{-2}$. La sua area è $\int_{r^{-2}}^\infty dy/y^2 = r^2$ e la quota è $\frac3\pi r^2$.

Per $r \ge 1$ la retta $y = r^{-2}$ incontra la circonferenza unitaria in $x = \pm x_0$, e $x_0 \le \frac12` perché $r^{-2} \ge \frac{\sqrt3}{2}$. Per $|x| \le x_0$ l'arco sta sopra la retta, e tutti i valori $y \ge \sqrt{1 - x^2}$ contano. Per $x_0 \le |x| \le \frac12` tutti i valori $y > r^{-2}$ contano. Quindi l'area è
$$ 2\int_0^{x_0} \frac{dx}{\sqrt{1 - x^2}} + 2\big( \tfrac12 - x_0 \big)r^2 = 2\arcsin x_0 + 2r^2\big( \tfrac12 - x_0 \big) , $$ {#eq:mahl-short-area}
e il fattore $\frac3\pi$ dà la formula. Per $r = 1$ ottieni $\frac3\pi`, e per $r = (4/3)^{1/4}$ ottieni $\frac6\pi\arcsin\frac12 = 1$.
:::`

::: solution exr:mahl-bounded-basis
Sia $C$ l'insieme dei $g \in SL(n, \mathbb{R})$ le cui colonne hanno lunghezza al più $R$. È chiuso e limitato nello spazio delle matrici, quindi è compatto. Se ogni $\Lambda \in M$ ha una base come descritto, allora possiamo cambiare il segno di un vettore e ottenere $\Lambda = g\mathbb{Z}^n$ con $g \in C$. Quindi $M$ è contenuta nell'immagine compatta di $C$.

Viceversa, supponi che la chiusura $L$ di $M$ sia compatta. Le immagini in $X_n$ degli insiemi aperti $\{ g : \lVert g \rVert < R \}$ sono aperte e coprono $X_n$. Crescono al crescere di $R$, quindi uno di essi contiene $L$. Una colonna di $g$ ha lunghezza al più $\lVert g \rVert$.
:::

::: solution exr:mahl-forms
1\. Come nel @lem:mahl-no-zero basta mostrare che $p \mid x^2 + y^2$ implica $p \mid x$ e $p \mid y$. Allora $p^2 \mid pz^2$, quindi $p \mid z$, e possiamo dividere la soluzione per $p$. Supponi che $p$ non divida $y$. Allora $y$ ha un inverso modulo $p$, e $s = xy^{-1}$ soddisfa $s^2 = -1$ modulo $p$. Quindi $s$ ha ordine $4$ nel gruppo delle $p - 1$ classi non nulle modulo $p$, e $4 \mid p - 1$. Questo è falso. Quindi $p \mid y$, e allora $p \mid x$.

2\. $1^2 + 2^2 = 5 \cdot 1^2$. Per $x^2 + y^2 - 7z^2$ la parte 1 mostra che non esiste uno zero intero tranne $0$, quindi i punti interi formano un reticolo cocompatto nel gruppo di questa forma. Per $x^2 + y^2 - 5z^2$ il teorema non dice niente. Per il criterio di Godement i punti interi non sono cocompatti.
:::

::: solution exr:mahl-quadratic
1\. Vale $\alpha + \alpha' = b/a$ e $\alpha\alpha' = c/a$, il che dà il prodotto. Le radici sono irrazionali. Quindi $m + q\alpha = 0$ con interi $m$, $q$ implica $q = 0$ e $m = 0$, e lo stesso vale per $\alpha'$.

2\. Sia $x = m + q\alpha$. Allora $m + q\alpha' = x - q(\alpha - \alpha') = -(\alpha - \alpha')\big( q - \frac{x}{\alpha - \alpha'} \big)$. Ponendo $\beta = -1/(\alpha - \alpha')$ il vettore $M(m, q)$ diventa $(x, q + \beta x)$. Quindi $Q(m, q) = -a(\alpha - \alpha') \cdot X \cdot Y$, dove $(X, Y) = M(m, q)$. La matrice $g_t$ preserva il prodotto $XY$, quindi $h_t = M^{-1}g_tM$ preserva $Q$.

3\. Sia $H$ il gruppo di $Q$. Per il @thm:mahl-anisotropic l'orbita $H\mathbb{Z}^2$ è compatta, quindi la sua immagine con $M$ è compatta. Contiene tutti i reticoli $Mh_t\mathbb{Z}^2 = g_tM\mathbb{Z}^2 = g_tB\Lambda_\alpha$, dove $B = \begin{pmatrix} 1 & 0 \\ \beta & 1 \end{pmatrix}$. Ora $g_t\Lambda_\alpha = (g_tB^{-1}g_t^{-1})\,g_tB\Lambda_\alpha$, e il primo fattore $\begin{pmatrix} 1 & 0 \\ -\beta e^{-2t} & 1 \end{pmatrix}$ resta in un insieme compatto per $t \ge 0$. Per l'@eq:mahl-ell i numeri $\ell(g_t\Lambda_\alpha)$ hanno un limite inferiore positivo per $t \ge 0$. Per il @thm:mahl-dani il numero $\alpha$ è mal approssimabile.
:::

::: solution exr:mahl-sol
La matrice $S$ è simmetrica con determinante $1$ e traccia $3$. I suoi autovalori sono $\mu = \frac{3 + \sqrt5}{2}$ e $\mu^{-1}$, quindi $PSP^{-1} = \operatorname{diag}(\mu, \mu^{-1}) = g_T$ con $T = \log\mu \approx 0.9624$ e una matrice reale invertibile $P$.

Poiché $g_{kT}P = PS^k$, si ha $(Pm, kT)(Pm', k'T) = (P(m + S^km'), (k + k')T)$, che appartiene a $\Gamma$ perché $S^k$ ha entry intere. L'inverso è $(-PS^{-k}m, -kT)$. Quindi $\Gamma$ è un sottogruppo. È discreto, perché $P\mathbb{Z}^2$ è discreto in $\mathbb{R}^2$ e $T\mathbb{Z}$ in $\mathbb{R}$.

Sia $(v, t) \in G$. Moltiplicando a destra per $(0, kT)$ ottieni $(v, t')$ con $t' = t + kT \in [0, T)$. Moltiplicando poi per $(Pm, 0)$ ottieni $(v + g_{t'}Pm, t')$. Possiamo scegliere $m$ in modo che questa prima componente appartenga a $g_{t'}P[0, 1]^2$. Così ogni classe laterale incontra l'insieme compatto $\{ (g_sPx, s) : x \in [0, 1]^2, 0 \le s \le T \}$. Quindi $G/\Gamma$ è compatto e $\Gamma$ è un reticolo per l'@exr:mahl-cocompact.

Quindi $G$ è unimodulare. Nel gruppo delle applicazioni $ax + b$ ogni dilatazione $x \mapsto ax$ con $a \ne 1$ rende le lunghezze nel sottogruppo normale maggiori o minori. Qui $\det g_s = 1$: una direzione cresce e l'altra si riduce dello stesso fattore.
:::

::: solution exr:mahl-cusp-measure
Da $a_i = a_1/(t_1 \cdots t_{i - 1})$ e $\prod_i a_i = 1$ ottieni $a_1^n = \prod_{i = 2}^n t_1 \cdots t_{i - 1} = \prod_{i = 1}^{n - 1} t_i^{n - i}$.

*Limite superiore.* Dalla dimostrazione del @thm:mahl-siegel ogni reticolo con $\ell < r$ ha una base in $\mathfrak{S}$ con $a_1 = \ell < r$. Quindi per il @lem:mahl-count, applicato a $F = \{ g \in \mathfrak{S} : a_1 < r \}$, basta limitare $\mu_G(F)$. Fissa $t_2, \dots, t_{n - 1}$ e poni $q = \prod_{i \ge 2} t_i^{n - i}$. La condizione è $t_1^{n - 1} < r^n/q$, e
$$ \int_{t_1^{n - 1} < r^n/q} t_1^{n - 1} \, \frac{dt_1}{t_1} = \frac{r^n}{(n - 1)q} . $$ {#eq:mahl-cusp-integral}
Il fattore $1/q$ cambia l'esponente degli altri $t_i$ da $i(n - i)$ a $(i - 1)(n - i) > 0$. Quindi gli integrali su $0 < t_i \le \frac{2}{\sqrt3}$ per $2 \le i \le n - 1$ convergono, e $\mu_G(F) \le C'r^n$.

*Limite inferiore.* Sia $F'$ l'insieme dei $g \in \mathfrak{S}$ con $t_1^{n - 1} < r^n$ e $\frac12 \le t_i \le 1$ per $i \ge 2$. Su $F'$ si ha $a_1^n \le t_1^{n - 1} < r^n$, quindi $\ell < r$. La misura di $F'$ è $c'r^n$ con $c' > 0$. Dimostriamo che il numero degli elementi di $F'$ in una classe laterale ha una limitazione $m$ che dipende solo da $n$. Allora $\lambda(\ell < r) \ge c'r^n/m$ per il @lem:mahl-count.

Siano $v_1, \dots, v_n$ una base di $F'$. Poiché $t_1 < 1$, si ha $a_1 < a_2 \le \dots \le a_n$. Un vettore $\sum m_jv_j$ il cui ultimo coefficiente non nullo è $m_j$ ha lunghezza almeno $a_j$. Quindi $\pm v_1$ sono gli unici vettori minimi, e $v_1$ è unico a meno del segno. In $v_1^\perp$ le proiezioni $v_2', \dots, v_n'$ formano una base di $\Lambda'$. Con lo stesso ragionamento $\ell(\Lambda') = a_2$, e da $a_i \le 2^{n}a_2$ segue $|v_j'| \le n2^na_2$. Le palle di raggio $\frac12a_2$ centrate nei punti di $\Lambda'$ non si sovrappongono. Quindi il numero di punti di $\Lambda'$ nella palla di raggio $n2^na_2$ è limitato da una costante che dipende solo da $n$. Per ogni $v_j'$ ci sono al più due $v_j \in \Lambda$ che si proiettano su di esso con $|n_{1j}| \le \frac12$. Questo limita il numero delle basi.

Per ogni $r > 0$ l'insieme $\{ \ell < r \}$ ha misura positiva, quindi non è vuoto. Per il @thm:mahl-mahler lo spazio $X_n$ non è compatto.
:::

::: solution exr:mahl-free
1\. Siano $X$ e $Y$ gli insiemi $|x| > |y|$ e $|x| < |y|$ nel piano. Per $k \ne 0$ e $(x, y) \in Y$ si ha $|x + 2ky| \ge 2|y| - |x| > |y|$, quindi $U^kY \subseteq X$. Allo stesso modo $L^kX \subseteq Y$. Sia $w = U^{k_1}L^{k_2}U^{k_3} \cdots U^{k_s}$ con esponenti non nulli, che inizia e finisce con una potenza di $U$. Allora $wY \subseteq X$, quindi $w \ne I$. Ogni altra parola ridotta $\ne 1$ diventa una parola di questo tipo se la si coniuga con una suitable potenza di $U$. Quindi nessuna parola ridotta dà $I$.

2\. Sia $S$ l'insieme delle matrici come descritto. I prodotti e gli inversi di questi matrici sono dello stesso tipo, quindi $S$ è un gruppo. Contiene $U$ e $L$, quindi $F \subseteq S$. Sia $g \in S$ con prima colonna $(a, c)$, con $a$ dispari e $c$ pari, quindi $|a| \ne |c|$. Se $|a| > |c| > 0$, allora qualche $U^kg$ ha primo elemento $a + 2kc$ con $|a + 2kc| \le |c|$, e pari $< |c|$. Se $|c| > |a|$, allora qualche $L^kg$ ha secondo elemento $c + 2ka$ di modulo minore di $|a|$. Questi passi riducono $|a| + |c|$, così alla fine $c = 0$. Allora $a = \pm 1$, e $a = 1$ per il resto modulo $4$. Quindi l'ultima matrice è una potenza di $U$, e $g \in F$.

3\. Il gruppo $F$ contiene il nucleo dell'omomorfismo da $SL(2, \mathbb{Z})$ al gruppo finito $SL(2, \mathbb{Z}/4)$. Quindi $F$ ha indice finito in $SL(2, \mathbb{Z})$, e è un reticolo per il @thm:mahl-modular e l'@exr:mahl-finite-index.
:::

::: solution exr:mahl-density
Sia $B$ una palla attorno a $0$ di volume $V < 2\zeta(n)$. Per il @thm:mahl-siegel-formula il numero medio dei vettori primitivi in $B$ è $V/\zeta(n) < 2$. Se $v$ appartiene a $B$, anche $-v$ vi appartiene, quindi quel numero è pari e qualche reticolo non ha vettori primitivi in $B$. Allora non ha nemmeno vettori non nulli in $B$, perché ogni di essi è un multiplo $mw$ di un vettore primitivo $w$ con $|w| \le |mw|$.

Così per ogni $R$ minore del raggio $R_0$ della palla di volume $2\zeta(n)$ esiste un reticolo con $\ell \ge R$. Per il @cor:mahl-systole la funzione $\ell$ ammette un massimo, e il massimo è $\ge R_0$. Sia $\Lambda$ un reticolo con $\ell(\Lambda) \ge R_0$. Le palle di raggio $R_0/2$ centrate nei suoi punti non si sovrappongono. C'è una palla per ogni cella di volume $1$, quindi la densità è il volume di una palla, $2\zeta(n)/2^n$.

Per $n = 2$ ottieni $\frac{\pi^2}{12} \approx 0.8225$. Per la reticolo esagonale $\ell^2 = \frac{2}{\sqrt3}$, e la densità è $\frac\pi4 \cdot \frac{2}{\sqrt3} \approx 0.9069$.
:::

::: solution exr:mahl-matrix
I vettori non nulli di $\Lambda_A$ sono quelli della forma $(x, q)$ con $x = Aq + p$. Il numero $|x|^m|q|^n$ è lo stesso per ogni $g_t(x, q) = (e^{t/m}x, e^{-t/n}q)$.

Sia $A$ mal approssimabile con costante $c$. Se $q \ne 0$, allora le due parti $x'$ e $q'$ di $g_t(x, q)$ soddisfano $|x'|^m|q'|^n \ge c$, quindi la maggiore è almeno $c^{1/(m + n)}$. Se $q = 0$, allora $x = p$ e $|x'| \ge |p| \ge 1$ per $t \ge 0$. Quindi $\ell(g_t\Lambda_A) \ge \min(1, c^{1/(m + n)})$, e la chiusura è compatta per il @thm:mahl-mahler.

Viceversa, supponi che $\ell(g_t\Lambda_A) \ge r$ per ogni $t \ge 0$, dove $0 < r \le 1$. Sia $q \ne 0$ e $x = Aq + p$. Scegli $t$ tale che $e^{-t/n}|q| = \frac r2$. Questo $t$ è positivo perché $|q| \ge 1$. Il vettore $g_t(x, q)$ ha lunghezza almeno $r$, quindi $e^{t/m}|x| \ge \frac{\sqrt3}{2}r \ge \frac r2$. Quindi $|x|^m|q|^n = (e^{t/m}|x|)^m(e^{-t/n}|q|)^n \ge (\frac r2)^{m + n}$, e $A$ è malamente approssimabile.
:::

::: solution exr:mahl-law
Il test di `examples/G12/lattices` dà queste quote in un'unica esecuzione. I valori esatti sono @eq:mahl-short e l'@eq:mahl-short-long.

| $r$ | quota con $\ell < r$ | probabilità esatta |
| --- | --- | --- |
| $0.5$ | $0.2412$ | $0.2387$ |
| $1$ | $0.9554$ | $0.9549$ |
| $1.02$ | $0.9792$ | $0.9791$ |
| $1.05$ | $0.9963$ | $0.9963$ |

L'errore standard per $r = 0.5$ è $\sqrt{0.2387 \cdot 0.7613/100000} \approx 0.0013$. La differenza in quel caso è di circa due errori standard, mentre nelle altre righe è inferiore a uno.
:::

::: solution exr:mahl-lean
Un quadrato dà resto $0$ o $1$ nella divisione per $3$, quindi `three_dvd` rileva che $3$ divide $x$ e $y$. Allora $3$ divide anche $z$ e $(x/3, y/3, z/3)$ è una soluzione. La dimostrazione del @lem:mahl-no-zero a questo punto prende una soluzione minima. In Lean un'induzione su un limite $n$ per $|z|$ è più agevole, e `descent` mostra così che $z = 0$. Ciò che resta è $x^2 + y^2 = 0$.

```lean
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.Ring

theorem three_dvd {x y z : ℤ} (h : x ^ 2 + y ^ 2 = 3 * z ^ 2) :
    x % 3 = 0 ∧ y % 3 = 0 := by
  have hx : x % 3 = 0 ∨ x % 3 = 1 ∨ x % 3 = 2 := by omega
  have hy : y % 3 = 0 ∨ y % 3 = 1 ∨ y % 3 = 2 := by omega
  have h' : (x ^ 2 + y ^ 2) % 3 = 0 := by rw [h]; exact Int.mul_emod_right 3 _
  rcases hx with hx | hx | hx <;> rcases hy with hy | hy | hy <;>
    simp [pow_two, Int.add_emod, Int.mul_emod, hx, hy] at h' ⊢

theorem descent (n : ℕ) : ∀ x y z : ℤ, z.natAbs ≤ n → x ^ 2 + y ^ 2 = 3 * z ^ 2 → z = 0 := by
  induction n with
  | zero => intro x y z hz _; omega
  | succ n ih =>
    intro x y z hz h
    obtain ⟨hx, hy⟩ := three_dvd h
    obtain ⟨a, rfl⟩ := Int.dvd_of_emod_eq_zero hx
    obtain ⟨b, rfl⟩ := Int.dvd_of_emod_eq_zero hy
    have hz3 : z % 3 = 0 := by
      have h2 : (z ^ 2) % 3 = 0 := by
        rw [show z ^ 2 = 3 * (a ^ 2 + b ^ 2) by linarith]; exact Int.mul_emod_right 3 _
      have hc : z % 3 = 0 ∨ z % 3 = 1 ∨ z % 3 = 2 := by omega
      rcases hc with hc | hc | hc <;> simp [pow_two, Int.mul_emod, hc] at h2 ⊢
    obtain ⟨c, rfl⟩ := Int.dvd_of_emod_eq_zero hz3
    have hc : c = 0 := ih a b c (by omega) (by linarith)
    omega

example (x y z : ℤ) (h : x ^ 2 + y ^ 2 = 3 * z ^ 2) : x = 0 ∧ y = 0 ∧ z = 0 := by
  obtain rfl := descent z.natAbs x y z le_rfl h
  have hx : x ^ 2 = 0 := by linarith [sq_nonneg x, sq_nonneg y]
  have hy : y ^ 2 = 0 := by linarith [sq_nonneg x, sq_nonneg y]
  exact ⟨pow_eq_zero_iff (two_ne_zero) |>.mp hx, pow_eq_zero_iff (two_ne_zero) |>.mp hy, rfl⟩
```
```
:::
