---
title: Soluzioni
source: content/G5-algebraic-topology/04-covering-spaces/solutions.md
source_hash: "1c3afcc4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:covr-examples
1. I punti $z$ tali che $z^3 = -1$ sono $e^{\pi i / 3}$, $-1$ ed $e^{5 \pi i / 3}$. Il sollevamento di $\omega_2$ da $1$ è $s \mapsto e^{4 \pi i s / 3}$. Termina in $e^{4 \pi i / 3} \ne 1$, quindi non è un laccio.
2. Il sollevamento è $s \mapsto (3 s, -s)$, che termina in $(3, -1)$.
3. Il cammino di $a b b^{-1} a b$ percorre $b$ e torna indietro, quindi termina dove termina il cammino di $a a b$. La parola ridotta è $a^2 b$.
:::

::: answer chk:covr-lifting
1. Sì. Sia $U \subseteq X$ uniformemente rivestito con fogli $V_\alpha$. Allora $U \cap A$ è aperto in $A$, e la sua controimmagine in $p^{-1}(A)$ è l'unione degli insiemi disgiunti $V_\alpha \cap p^{-1}(A)$, che sono aperti in $p^{-1}(A)$. L'applicazione $p$ manda ognuno di essi omeomorficamente su $U \cap A$.
2. La fibra sopra $1$ è $\{ 1, \zeta, \zeta^2 \}$ con $\zeta = e^{2 \pi i / 3}$. Il sollevamento di $\omega_n$ da $1$ è $s \mapsto e^{2 \pi i n s / 3}$, quindi $1 \cdot [\omega_1] = \zeta$, $1 \cdot [\omega_2] = \zeta^2$ e $1 \cdot [\omega_3] = 1$.
3. Il gruppo $\pi_1(X, x_0)$ è banale, quindi $H$ è tutto il gruppo, di indice $1$. Così ogni fibra ha un solo punto. Allora $p$ è una biiezione, ed è aperta e continua, quindi è un omeomorfismo.
:::

::: answer chk:covr-criterion
1. Sia $f$ di grado $d$. Un sollevamento attraverso $z \mapsto z^4$ esiste da ogni punto della fibra esattamente quando $d \mathbb{Z} \subseteq 4 \mathbb{Z}$, poiché $\pi_1(S^1)$ è abeliano e il sottogruppo è $4 \mathbb{Z}$ in ogni punto della fibra, per il @lem:covr-conjugate. Quindi le applicazioni sono quelle di grado divisibile per $4$. Se $g$ è il sollevamento con $g(1) = 1$, allora $i g$ è il sollevamento con valore $i$ in $1$.
2. L'immagine di $f_*$ è il sottogruppo generato da $(2, 3)$, che non è banale, quindi $f$ non si solleva a $\mathbb{R}^2$, il cui sottogruppo è $0$. Un'applicazione costante si solleva in un'applicazione costante.
3. Lo spazio $S^1 \times \{ 0, 1 \}$ non è connesso, mentre la circonferenza lo è. Un omeomorfismo conserva la connessione, quindi i due rivestimenti non sono isomorfi.
:::

::: answer chk:covr-deck
1. La classe $(2, -1)$ è la classe di un laccio il cui sollevamento da $(0, 0)$ termina in $(2, -1)$. Quindi $\varphi_g$ è la traslazione $(x, y) \mapsto (x + 2, y - 1)$.
2. No: il punto $0$ è fisso per ogni elemento, quindi l'azione su $\mathbb{R}$ non è libera. Su $(0, \infty)$ si tratta di un'azione di tipo rivestimento: per $x > 0$ l'intervallo $V = (x / \sqrt{2}, x \sqrt{2})$ e le sue immagini $2^n V$ sono disgiunti. Lo spazio delle orbite è una circonferenza.
3. Il sollevamento del laccio da $(1, 0)$ è il cammino $t \mapsto (e^{2 \pi i t / m}, 0)$ in $S^3$, che termina in $(\zeta, 0) = 1 \cdot (1, 0)$. Quindi il laccio dà l'elemento $1 \in \mathbb{Z}/m$.
:::

::: answer chk:covr-classification
1. Ogni componente per archi di questo spazio è o il segmento o la curva, e tutti e due sono contraibili. Un laccio sta in una sola componente per archi, quindi ogni laccio è nullomotopo e lo spazio è semilocalmente semplicemente connesso. Non è localmente connesso per archi nei punti del segmento.
2. Il gruppo $\mathbb{Z}/6$ è abeliano e ha un sottogruppo di ogni ordine $1$, $2$, $3$ e $6$. Quindi ci sono quattro rivestimenti, con $6$, $3$, $2$ e $1$ fogli: $S^3$, $L(2, 1) = \mathbb{R}P^3$, $L(3, 1)$ e $L(6, 1)$ stesso.
3. Nella figura, $6 \mathbb{Z}$ si trova tra $0$ e $2 \mathbb{Z}$. Il suo rivestimento è la circonferenza con $z \mapsto z^6$, e la sua applicazione al rivestimento di $2 \mathbb{Z}$ è $z \mapsto z^3$, poiché $(z^3)^2 = z^6$.
:::

::: answer chk:covr-graphs
1. I vertici sono $1$, $2$ e $3$. Le frecce etichettate $a$ percorrono $1 \to 2 \to 3 \to 1$, e le frecce etichettate $b$ percorrono $1 \to 2$, $2 \to 1$, e da $3$ a se stessa. Il cammino di $a b a$ da $1$ è $1 \to 2 \to 1 \to 2$. Termina in $2$, quindi $a b a$ non appartiene al sottogruppo.
2. Il grafo a petali ha il vertice base $0$, un petalo $0 \to 1 \to 0$ con etichette $a$ e $b$, e un petalo $0 \to 2 \to 0$ con etichette $b$ e $a$. In $0$ una freccia etichettata $a$ parte e una arriva, e lo stesso vale per $b$, e gli altri due vertici hanno una freccia in ingresso e una in uscita. Quindi il grafo è già piegato. La parola $a^2$ va da $0$ a $1$, e poi nessuna freccia etichettata $a$ parte da $1$. Quindi $a^2 \notin H$, e l'indice è infinito per la @prop:covr-folding.
3. $t_4 = 3! \cdot s_4 = 6 \cdot 71 = 426$.
:::

::: answer chk:covr-link-g4
1. No. La classe di un laccio è il numero di intersezioni modulo $2$, e cinque è dispari, quindi il laccio dà l'elemento di ordine $2$.
2. Con $\theta = \pi$, i punti sono $\pm (\cos \frac{\pi}{2} + \sin \frac{\pi}{2} \, \mathbf{n}) = \pm \mathbf{n}$.
:::

## Esercizi

::: solution exr:covr-square-map
La controimmagine di $U = S^1 \setminus \{ -w \}$ è $S^1$ privata delle due radici quadrate $\pm i v$ di $-w$, dove $v^2 = w$. È l'unione delle due semicirconferenze aperte $V_1$ attorno a $v$ e $V_2$ attorno a $-v$. Scrivi $w = e^{i \alpha}$ con $v = e^{i \alpha / 2}$. Ogni punto di $U$ è della forma $e^{i (\alpha + \theta)}$ per un $\theta \in (-\pi, \pi)$. L'inversa di $p_2$ su $V_1$ è $e^{i (\alpha + \theta)} \mapsto e^{i (\alpha + \theta) / 2}$, e su $V_2$ è meno questa. Tutte e due sono continue, quindi $U$ è uniformemente rivestito. Il sollevamento di $\omega_1$ da $1$ è $s \mapsto e^{\pi i s}$, che termina in $-1$, quindi non è un laccio. Il sollevamento di $\omega_2$ è $s \mapsto e^{2 \pi i s}$, un laccio.
:::

::: solution exr:covr-deck-line
Poiché $p \circ \varphi = p$, ottieni $p(\varphi(x)) = p(x)$, quindi $\varphi(x) - x \in \mathbb{Z}$. L'applicazione $x \mapsto \varphi(x) - x$ è continua dallo spazio connesso $\mathbb{R}$ allo spazio discreto $\mathbb{Z}$, quindi è costante e vale un intero $n$, e $\varphi(x) = x + n$. Viceversa, ogni traslazione di un intero è una trasformazione di rivestimento, e la composizione somma gli interi. Quindi $\operatorname{Deck}(\mathbb{R}) \cong \mathbb{Z}$. Un laccio $f$ di grado $n$ in $(1, 0)$ ha il sollevamento da $0$ che termina in $n$, quindi $0 \cdot [f] = n$, e $\varphi_f$ è la trasformazione di rivestimento che manda $0$ in $n$, la traslazione di $n$.
:::

::: solution exr:covr-torus-six
Se $(x, y)$ e $(x', y')$ differiscono di $(m, n) \in \mathbb{Z}^2$, allora $(2 x, 3 y)$ e $(2 x', 3 y')$ differiscono di $(2 m, 3 n)$, quindi $f$ è ben definita. La fibra sopra la classe di $(0, 0)$ è l'insieme delle classi di $(i / 2, j / 3)$ con $i \in \{ 0, 1 \}$ e $j \in \{ 0, 1, 2 \}$, sei punti. Sia $q \colon \mathbb{R}^2 \to T^2$ l'applicazione quoziente e $g(x, y) = (2 x, 3 y)$. Sia $Q = (a, a + \frac12) \times (b, b + \frac13)$. Allora $g(Q)$ è un quadrato aperto di lato unità, su cui $q$ è iniettiva, quindi $U = q(g(Q))$ è aperto e $f$ manda $q(Q)$ omeomorficamente su $U$. La controimmagine di $U$ è l'unione dei sei insiemi $q(Q + (i / 2, j / 3))$, che sono disgiunti, e $f$ manda ognuno di essi omeomorficamente su $U$. Questi insiemi $U$ coprono $T^2$. Quindi $f$ è un rivestimento a $6$ fogli. Il laccio $s \mapsto q(s, 0)$ viene mandato in $s \mapsto q(2 s, 0)$, quindi $f_*(1, 0) = (2, 0)$, e nello stesso modo $f_*(0, 1) = (0, 3)$. L'immagine $2 \mathbb{Z} \times 3 \mathbb{Z}$ ha indice $6$ in $\mathbb{Z}^2$, come richiede la @prop:covr-sheets.
:::

::: solution exr:covr-lean-line
Mathlib dimostra che l'applicazione quoziente $\mathbb{R} \to \mathbb{R} / c \mathbb{Z}$ è un rivestimento per ogni periodo $c$ per cui il sottogruppo $c \mathbb{Z}$ è discreto. La dimostrazione segue il @thm:covr-orbit, e per $c = 1$ il fatto che $\mathbb{Z}$ sia discreto viene trovato da Lean.

```lean
import Mathlib.Topology.Covering.AddCircle
import Mathlib.Topology.Instances.AddCircle.Real

example : IsCoveringMap ((↑) : ℝ → AddCircle (1 : ℝ)) :=
  AddCircle.isCoveringMap_coe 1
```
:::

::: solution exr:covr-simply-connected-trivial
Lo spazio $\tilde{X}$ è localmente connesso per archi, quindi le sue componenti per archi sono aperte (@thm:tcon-open-path-connected) e anche chiuse. Sia $C$ una componente per archi. Per un insieme aperto uniformemente rivestito connesso per archi $U$, ogni foglio su $U$ è connesso per archi, quindi appartiene a $C$ oppure non incontra $C$. Così la restrizione $p|_C \colon C \to X$ è un rivestimento, con i fogli in $C$ come fogli. Per la @prop:covr-sheets ha $[\pi_1(X) : p_* \pi_1(C)] = 1$ foglio, poiché $\pi_1(X)$ è banale. Quindi $p|_C$ è una biiezione, ed è continua e aperta, quindi è un omeomorfismo. Sia $D$ l'insieme delle componenti per archi con la topologia discreta. L'applicazione $X \times D \to \tilde{X}$, $(x, C) \mapsto (p|_C)^{-1}(x)$, è un omeomorfismo che commuta con le applicazioni verso $X$.
:::

::: solution exr:covr-rpn-torus
Lo spazio $\mathbb{R}P^n$ è connesso per archi e localmente connesso per archi, e $\pi_1(\mathbb{R}P^n)$ ha ordine $2$ (@cor:covr-rpn). Un omomorfismo in $\mathbb{Z}^2$ manda un elemento di ordine $2$ in un elemento $v$ con $2 v = 0$, quindi $v = 0$. Per il @thm:covr-lifting-criterion un'applicazione $f \colon \mathbb{R}P^n \to T^2$ si solleva a $\tilde{f} \colon \mathbb{R}P^n \to \mathbb{R}^2$, e $(y, t) \mapsto q((1 - t) \tilde{f}(y))$ è un'omotopia a un'applicazione costante, con $q \colon \mathbb{R}^2 \to T^2$. Per la seconda parte, sia $\ell \colon S^1 \to \mathbb{R}P^2$ l'immagine della semicirconferenza: $\ell(e^{2 \pi i s}) = p(\cos \pi s, \sin \pi s, 0)$, con $p \colon S^2 \to \mathbb{R}P^2$. È ben definita, poiché $s = 0$ e $s = 1$ danno punti opposti. Sia $g = \ell \circ \mathrm{pr}_1 \colon S^1 \times S^1 \to \mathbb{R}P^2$. Il laccio $s \mapsto (e^{2 \pi i s}, 1)$ viene mandato nel laccio del @cor:covr-rpn, che genera $\mathbb{Z}/2$. Quindi $g_*$ non è banale. Se $g$ fosse omotopa a un'applicazione costante $c$, allora la parte 1 del @thm:fgrp-homotopy-invariance darebbe $c_* = \beta_h \circ g_*$. Qui $c_*$ è banale e $\beta_h$ è un isomorfismo, quindi $g_*$ sarebbe banale. Quindi $g$ non è nullomotopa.
:::

::: solution exr:covr-seven-covers
Un sottogruppo transitivo di $S_3$ è $A_3$ oppure $S_3$. Sia $c = (1\ 2\ 3)$. Le coppie che generano $A_3$ sono le otto coppie di elementi di $\{ 1, c, c^2 \}$ diverse da $(1, 1)$. La coniugazione per una trasposizione scambia $c$ e $c^2$, quindi formano quattro classi: $(c, 1)$, $(1, c)$, $(c, c)$ e $(c, c^2)$. I sottogruppi nella classe di un rivestimento sono i sottogruppi nei suoi $3$ vertici, e il loro numero è $3$ diviso per l'ordine del gruppo di rivestimento. Una permutazione dei vertici commuta con le frecce esattamente quando commuta con $\sigma$ e $\tau$. Per questi quattro rivestimenti, il gruppo $A_3$ di ordine $3$ commuta con la coppia, quindi sono normali, e ogni classe contiene un sottogruppo. Le coppie che generano $S_3$ sono $26 - 8 = 18$, poiché $t_3 = 2! \cdot 13 = 26$. Il gruppo $S_3$ agisce su di esse liberamente per coniugazione, poiché il suo centro è banale, quindi formano $3$ classi di $6$ coppie. Rappresentanti sono due trasposizioni distinte, come $((1\ 2), (2\ 3))$; una trasposizione e un $3$-ciclo, come $((1\ 2), c)$; e un $3$-ciclo e una trasposizione, come $(c, (1\ 2))$. Queste tre non sono normali, poiché solo l'identità commuta con una coppia che genera $S_3$. Quindi il gruppo di rivestimento è banale, e ogni classe di questo tipo contiene $3$ sottogruppi. Il totale è $4 \cdot 1 + 3 \cdot 3 = 13$.
:::

::: solution exr:covr-lens-higher
Se $k \cdot z = z$ e $z_j \ne 0$, allora $\zeta^{k r_j} = 1$, quindi $m$ divide $k r_j$ e quindi $k$. Così l'azione è libera e per il @lem:covr-finite-free si tratta di un'azione di tipo rivestimento. Per $n \ge 2$ la sfera $S^{2 n - 1}$ è semplicemente connessa (@prop:fgrp-sphere), quindi il @thm:covr-orbit dà il gruppo $\mathbb{Z}/m$. Un gruppo ciclico di ordine $m$ ha un sottogruppo per ogni divisore $d$ di $m$, e il gruppo è abeliano. Per il @thm:covr-classification esiste un rivestimento connesso per archi per ogni divisore positivo di $m$, a meno di isomorfismo.
:::

::: solution exr:covr-torus-klein
Dalla formula dell'@ex:covr-klein, $a^m b^{2 k} (x, y) = (x + m, y + 2 k)$. Queste applicazioni formano il sottogruppo $G_0 = \{ a^m b^n : n \text{ pari} \}$, che è il nucleo dell'omomorfismo $G \to \mathbb{Z}/2$, $a^m b^n \mapsto n \bmod 2$. Quindi $G_0$ è normale di indice $2$. Lo spazio delle orbite $\mathbb{R}^2 / G_0$ è il quoziente di $\mathbb{R}^2$ rispetto al reticolo generato da $(1, 0)$ e $(0, 2)$, un toro. Il gruppo $G / G_0 \cong \mathbb{Z}/2$ agisce su questo toro con l'applicazione indotta da $b$, $(x, y) \mapsto (-x, y + 1)$, e questa applicazione non ha punti fissi, poiché cambia $y$ di $1 \bmod 2$. Per il @lem:covr-finite-free e il @thm:covr-orbit, il quoziente $T^2 \to T^2 / (\mathbb{Z}/2) = \mathbb{R}^2 / G$ è un rivestimento a $2$ fogli. Il suo sottogruppo è $G_0 = \langle a, b^2 \rangle$ in $\pi_1(K) \cong G$.
:::

::: solution exr:covr-sheets-divide
Sia $x \in X$. Poiché $p = p' \circ r$, la fibra $p^{-1}(x)$ è unione disgiunta delle fibre $r^{-1}(x')$ per $x' \in p'^{-1}(x)$. Ognuna di esse non è vuota, poiché $r$ è suriettiva, quindi $p'^{-1}(x)$ ha al più $n$ punti, e $m$ è finito. Lo spazio $\tilde{X}'$ è connesso, quindi ogni fibra di $r$ ha lo stesso numero $k$ di punti (@lem:covr-sheets-constant). Così $n = m k$, e $r$ ha $n / m$ fogli. Per $p(z) = z^6$ e $p'(z) = z^2$, un'applicazione $r$ soddisfa $r(z)^2 = z^6$, quindi $r(z) / z^3$ è un'applicazione continua da $S^1$ a $\{ 1, -1 \}$. La circonferenza è connessa, quindi questa applicazione è costante, e $r(z) = z^3$ oppure $r(z) = -z^3$. Tutte e due hanno $3 = 6 / 2$ fogli.
:::

::: solution exr:covr-warsaw
1. L'arco unisce l'estremo $(1, \sin 1)$ della curva al segmento, quindi ogni punto appartiene a un cammino verso $(0, -1)$ e $Y$ è connesso per archi. Sia $(0, y)$ un punto del segmento. Un piccolo disco intorno a esso incontra $Y$ in pezzi della curva che non sono uniti al segmento all'interno del disco. Quindi $Y$ non è localmente connesso per archi in quel punto.
2. Sia $h$ un laccio in $Y$. Nessun cammino nella curva sinusoidale chiusa va dalla curva al segmento, quindi $h$ entra ed esce dalla curva solo in $(1, \sin 1)$. Ogni visita di $h$ alla curva che raggiunge $x < \frac12$ percorre una distanza di almeno $\frac12$, quindi per la continuità uniforme ci sono solo un numero finito di queste visite. Ogni visita ha un'immagine compatta nella curva. Quindi per un opportuno $\varepsilon > 0$, $h$ appartiene all'unione $A$ del segmento, dell'arco e della parte della curva con $x \ge \varepsilon$. Questo insieme è omeomorfo a un intervallo chiuso, quindi $h$ è nullomotopa in $A$ e quindi in $Y$.
3. Contrai il segmento in un punto $z_0$. Il quoziente è una curva chiusa semplice, quindi l'applicazione quoziente è un'applicazione $f \colon Y \to S^1$. Poiché $\pi_1(Y)$ è banale, vale l'@eq:covr-criterion. Supponi che $f$ ammetta un sollevamento $\tilde{f}$. Manda il segmento connesso nella fibra discreta sopra $z_0$, quindi lì assume un valore costante $c$. Sia $\gamma \colon [0, 1) \to Y$ un cammino che parte da $(0, -1)$ lungo l'arco e poi lungo la curva con $x \to 0$. Allora $f \circ \gamma$ percorre una volta la circonferenza e tende a $z_0$, quindi $\tilde{f} \circ \gamma$ tende a $c + 1$ oppure $c - 1$. Ma $\gamma$ si avvicina a ogni punto del segmento, dove $\tilde{f}$ è vicino a $c$: una contraddizione. Il passaggio sulla continuità della dimostrazione non funziona, poiché un punto del segmento non ha un intorno piccolo connesso per archi.
:::

::: solution exr:covr-orbit-plane
Sia $(x, y) \ne 0$ e diciamo $x \ne 0$. L'insieme $V$ dei punti $(u, v)$ con $|u|$ compreso tra $|x| / \sqrt{2}$ e $|x| \sqrt{2}$ è aperto, e $n \cdot V$ è l'insieme dei punti dove $|u|$ è compreso tra $2^n |x| / \sqrt{2}$ e $2^n |x| \sqrt{2}$. Questi insiemi sono disgiunti. Il caso $y \ne 0$ è analogo con $v$. Quindi l'azione è un'azione di tipo rivestimento. Ogni intorno dell'orbita di $(1, 0)$ contiene le immagini dei punti $(1, \delta)$ per $\delta$ piccolo. Prendi $\delta = 2^{-k}$. Il punto $-k \cdot (1, \delta) = (2^{-k}, 1)$ è vicino a $(0, 1)$ per $k$ grande. Quindi ogni intorno dell'immagine di $(1, 0)$ incontra ogni intorno dell'immagine di $(0, 1)$, e $Y / \mathbb{Z}$ non è di Hausdorff. Il piano privato dell'origine è connesso per archi e localmente connesso per archi, quindi per il @thm:covr-orbit ottieni $\pi_1(Y / \mathbb{Z}) / q_* \pi_1(Y) \cong \mathbb{Z}$.
:::

::: solution exr:covr-earring-bouquet
Il bouquet è un grafo e ogni punto di un grafo ha un intorno aperto contraibile, quindi $B$ è semilocalmente semplicemente connesso. Sia $m_n$ il punto opposto al vertice sulla $n$-esima circonferenza. L'insieme $\{ m_n \}$ incontra ogni lato chiuso in al più un punto, quindi ogni suo sottoinsieme è chiuso, ed è un sottoinsieme infinito, chiuso e discreto. Uno spazio compatto non ha un sottoinsieme di questo tipo, quindi $B$ non è compatto. L'applicazione $B \to W$ è continua su ogni circonferenza, quindi è continua su $B$, ed è una biiezione. L'orecchino è compatto, in quanto sottoinsieme chiuso e limitato del piano. Un omeomorfismo renderebbe $B$ compatto, quindi l'applicazione non è un omeomorfismo. Inoltre $W$ non è semilocalmente semplicemente connesso, per la @prop:covr-hawaiian.
:::

::: solution exr:covr-rank-covers
Per ogni lato $e$ di $X$ con l'applicazione $\chi_e \colon I \to X$, e per ognuno dei $n$ punti $\tilde{v}$ sopra l'estremo iniziale di $e$, il cammino $\chi_e$ ha un sollevamento da $\tilde{v}$ (@cor:covr-path-lifting). Questi $n E$ sollevamenti sono iniettivi sull'intervallo aperto, lì sono a due a due disgiunti, e i loro interni coprono la controimmagine $p^{-1}$ dei lati aperti, per l'unicità dei sollevamenti. I vertici di $\tilde{X}$ sono i $n V$ punti sopra i vertici di $X$. Un insieme è aperto in $\tilde{X}$ quando la sua controimmagine in ogni lato sollevato è aperta, poiché $p$ è un omeomorfismo locale e $X$ ha questa proprietà. Quindi $\tilde{X}$ è un grafo con $n V$ vertici e $n E$ lati, e per il @cor:svk-graph-rank il suo gruppo ha rango $n E - n V + 1 = n (E - V) + 1$. Un gruppo libero di rango $r$ è il $\pi_1$ di un grafo con $E - V = r - 1$, quindi un sottogruppo di indice $n$ ha rango $n (r - 1) + 1$ per il @thm:covr-classification. Per $F_3$ il rango è $2 n + 1$ con $n \ge 1$, quindi i ranghi possibili sono i numeri dispari $s \ge 3$.
:::

::: solution exr:covr-hall-general
1. Conta le $(n!)^k$ tuple di $k$ permutazioni di $\{ 1, \dots, n \}$ per l'orbita di $1$, con $j$ punti, come nella @prop:covr-hall-count: $(n!)^k = \sum_{j = 1}^{n} \binom{n - 1}{j - 1} t_j ((n - j)!)^k$, dove $t_j = (j - 1)! \, s_j(F_k)$ conta le tuple transitive. Dividi per $(n - 1)!$. Per $k = 1$ la ricorsione diventa $n = \sum_{j = 1}^{n} s_j(F_1)$, quindi $s_n(F_1) = 1$ per induzione, il sottogruppo $n \mathbb{Z}$.
2. Per la parte 1, $s_j(F_k) \le j (j!)^{k - 1}$. Quindi la somma nella parte 1 è al più $\sum_{j = 1}^{n - 1} j \, ((n - j)! \, j!)^{k - 1}$. Dividi per $n (n!)^{k - 1}$. Il termine per $j$ diventa $(j / n) \binom{n}{j}^{-(k - 1)} \le \binom{n}{j}^{-1}$ per $k \ge 2$. I termini per $j = 1$ e $j = n - 1$ danno $2 / n$, e gli altri $n - 3$ termini sono al più $\binom{n}{2}^{-1} = 2 / (n (n - 1))$ ognuno. Quindi il quoziente della somma per $n (n!)^{k - 1}$ tende a $0$, e la tesi segue.
:::

::: solution exr:covr-stallings-howson
1. Se due frecce etichettate $x$ partono da $(u, v)$, le loro prime coordinate sono frecce etichettate $x$ da $u$ in $\Gamma_H$, quindi sono uguali, e nello stesso modo le loro seconde coordinate sono uguali. Lo stesso vale per le frecce che arrivano. Quindi $\Gamma$ è piegato. Un cammino in $\Gamma$ dalla coppia base è una coppia di cammini con la stessa parola, uno in ogni grafo. Per la @prop:covr-folding, una parola ridotta legge un cammino chiuso in $\Gamma$ esattamente quando appartiene a $H$ e a $J$.
2. Sia $\Gamma_0$ la componente connessa di $\Gamma$ che contiene la coppia base, un grafo connesso finito. L'insieme degli elementi letti dai suoi cammini chiusi è $H \cap J$, per la parte 1. L'applicazione nel bouquet induce un'applicazione iniettiva su $\pi_1$, poiché un cammino chiuso ridotto legge una parola ridotta diversa da $1$. Quindi $H \cap J \cong \pi_1(\Gamma_0)$, che è libero di rango finito per il @cor:svk-graph-rank.
3. Nel grafo piegato finito $\Gamma_H$ con $V$ vertici, le frecce etichettate $x$ definiscono un'applicazione iniettiva da un sottoinsieme dei vertici ai vertici. Si estende a una permutazione dei vertici. Aggiungi le frecce mancanti per ogni etichetta. Il nuovo grafo $\Gamma'$ è un grafo di rivestimento per la dimostrazione della @prop:covr-schreier, quindi il suo sottogruppo $H'$ ha indice $V$. Un albero massimale di $\Gamma_H$ contiene tutti i $V$ vertici, quindi è anche un albero massimale di $\Gamma'$. Per il @thm:svk-graph-free, $H'$ è libero sui lati di $\Gamma_H$ fuori dall'albero e sui lati nuovi, e $H$ è libero sul primo insieme. Quindi $H$ è un fattore libero di $H'$.
:::

::: solution exr:covr-hall-compute
Il programma dà $s_n = 1$, $3$, $13$, $71$, $461$, $3447$, $29093$, $273343$, $2829325$, $31998903$ per $n = 1, \dots, 10$, e $t_n = 1, 3, 26, 426, 11064$ e $c_n = 1, 3, 7, 26, 97$ per $n \le 5$. I prodotti $(n - 1)! \, s_n$ coincidono con $t_n$. Ogni classe di coniugazione contiene almeno un sottogruppo, quindi $c_n \le s_n$. Per $n = 2$ tutti e tre i sottogruppi sono normali e $c_2 = s_2 = 3$. Per $n = 3$ le classi dell'@exr:covr-seven-covers contengono $1, 1, 1, 1, 3, 3, 3$ sottogruppi. Per $n = 4$, $26$ classi contengono $71$ sottogruppi.
:::

::: solution exr:covr-fold-compute
Il grafo piegato di $\langle a^2, b^2, a b \rangle$ ha $2$ vertici, con $a$ e $b$ che li scambiano tutti e due, quindi l'indice è $2$. È il sottogruppo delle parole di lunghezza pari, e $a b a b$ vi appartiene. Il sottogruppo $\langle a b a^{-1}, b \rangle$ si piega in un grafo con $2$ vertici in cui nessuna freccia etichettata $a$ parte dal secondo vertice, quindi l'indice è infinito. La parola $a b a b$ non legge un cammino chiuso, quindi non appartiene a questo sottogruppo. Il sottogruppo $\langle a^3, b, a b a^{-1}, a^2 b a^{-2} \rangle$ si piega in un grafo di rivestimento con $3$ vertici, un triangolo di frecce etichettate $a$ con un cappio etichettato $b$ in ogni vertice. Il suo indice è $3$, ed è l'insieme delle parole la cui somma degli esponenti di $a$ è divisibile per $3$. La parola $a b a b$ ha somma degli esponenti $2$ in $a$, quindi non vi appartiene.
:::
