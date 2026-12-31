---
title: Soluzioni
source: content/G6-riemann-surfaces/02-branched-coverings/solutions.md
source_hash: "6f5fbc35"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:brc-examples
1. Le controimmagini di $-8$ sono $-2$ e $2 e^{\pm i \pi / 3}$. Mezzo giro di $w = 8 e^{i \theta}$, da $\theta = 0$ a $\theta = \pi$, sposta la radice cubica $2 e^{i \theta / 3}$ dell'angolo $\pi / 3$, e lo stesso vale per le altre due radici.
2. Sopra le cinque radici quinte dell'unità, dove $x^5 - 1 = 0$, e sopra $\infty$. In $\infty_X$ la funzione $y$ ha un polo di ordine $5$, quindi non è una carta lì.
3. Sopra $(1 : 0)$, $z = 0$ e $y^3 = -x^3$, il che dà i punti $(1 : -1 : 0)$, $(1 : -\omega : 0)$ e $(1 : -\omega^2 : 0)$ con $\omega = e^{2 \pi i / 3}$. I valori con una sola controimmagine sono $(1 : 1)$, $(\omega : 1)$ e $(\omega^2 : 1)$, dove $x^3 = z^3$ impone $y = 0$.
:::

::: answer chk:brc-degree
1. Qui $f = (z^4 + 1) / z^2$ e $f'(z) = 2z - 2/z^3$, che si annulla in $z^4 = 1$. Quindi $\pm 1$ e $\pm i$ sono punti di ramificazione con $e = 2$, con valori $2$ e $-2$. I punti $0$ e $\infty$ sono poli di ordine $2$, quindi anche lì $e = 2$. La fibra sopra $\infty$ è $\{ 0, \infty \}$, e $2 + 2 = 4$.
2. $e_0 = 2 \cdot 3 = 6$, che è il grado $6$ di $z \mapsto z^6$, quindi $0$ è l'unico punto sopra $0$.
3. Il numero dei poli, contati con l'ordine, è $\deg f$. Se fosse $1$, allora per il @cor:brc-simple-pole il toro sarebbe biolomorfo a $\mathbb{P}^1$, che è semplicemente connesso mentre il toro non lo è.
:::

::: answer chk:brc-coverings
1. I punti di diramazione sono $2$, $-2$ e $\infty$, quindi $f$ è un rivestimento su $\mathbb{P}^1 \setminus \{ 2, -2, \infty \}$. Sopra ognuno di essi sta un punto con $e = 2$, quindi ogni monodromia locale è un prodotto di due trasposizioni disgiunte.
2. $\sigma_3 = ((1 \, 2)(2 \, 3))^{-1}$. Applicando prima $(1 \, 2)$, $(1 \, 2)(2 \, 3)$ manda $1 \mapsto 3$, $3 \mapsto 2$ e $2 \mapsto 1$, quindi è $(1 \, 3 \, 2)$ e $\sigma_3 = (1 \, 2 \, 3)$. Sopra il terzo punto di diramazione c'è un solo punto, con $e = 3$.
3. Con $m = 2$, il gruppo $\pi_1(\mathbb{P}^1 \setminus B, y_0)$ è libero, generato dal solo laccio $\gamma_1$, quindi è $\mathbb{Z}$ e la sua immagine è ciclica.
:::

::: answer chk:brc-riemann-hurwitz
1. I sei punti $\pm 1$, $\pm i$, $0$, $\infty$ hanno $e = 2$, quindi $-2 = 4 (-2) + 6$.
2. $N = 7$, quindi $m = 4$ e $g = 3$. Poiché $N$ è dispari, c'è un solo punto sopra $\infty$.
3. No. La formula darebbe $0 = 3 \cdot 2 + \sum_p (e_p - 1) \ge 6$.
:::

::: answer chk:brc-algebraic-functions
1. Qui $a_0 = 1$, e $F = F_y = 0$ dà $y = 0$ e $x(x - 1) = 0$, quindi $S = \{ 0, 1 \}$. Vicino a $\infty$, $y = \pm x \sqrt{1 - 1/x}$ ha due valori che non si incontrano, quindi ci sono due punti sopra $\infty$, ognuno con $e = 1$.
2. $y^2 - x^2 = (y - x)(y + x)$ è riducibile. La costruzione dà $X_0$ con due componenti, le rette $y = x$ e $y = -x$ private dei punti sopra $S = \{ 0 \}$, e riempiendole si ottengono due sfere distinte.
3. Per $y^2 = x^3$ le serie sono $y = \pm x^{3/2}$, con un solo termine ognuna. Vicino a $x = 1$, $x^5 - 1 = 5 t^2 + 10 t^4 + \dots$ con $t = (x - 1)^{1/2}$, quindi $y = \sqrt{5} \, t \, (1 + 2 t^2 + \dots)^{1/2} = \sqrt{5} \, t + \sqrt{5} \, t^3 + \dots$.
:::

::: answer chk:brc-existence
1. No. Il prodotto è $1$, ma $(1 \, 2)$ e $(3 \, 4)$ generano un gruppo che lascia invariante $\{ 1, 2 \}$, quindi non è transitivo. Gli elenchi danno due rivestimenti di grado $2$, non una superficie connessa.
2. Il prodotto $(1 \, 2 \, 3 \, 4)^4$ è $1$, e il gruppo è transitivo. Ogni punto di diramazione ha un solo punto sopra di esso con $e = 4$, quindi $2g - 2 = 4 (-2) + 4 \cdot 3 = 4$ e $g = 3$. Questa è la monodromia di $x^4 + y^4 = 1$ rispetto a $x$.
3. $2g - 2 = n (-2 + 2 (1 - 1/n)) = -2$, quindi $g = 0$. Per l'unicità nel @thm:brc-existence, il rivestimento è $z \mapsto z^n$ di $\mathbb{P}^1$, con punti di diramazione $0$ e $\infty$.
:::

::: answer chk:brc-quotients
1. Poiché $i (\mathbb{Z} + i \mathbb{Z}) = \mathbb{Z} + i \mathbb{Z}$, l'applicazione è un automorfismo di ordine $4$. Fissa $z$ quando $(1 - i) z \in \Lambda$, il che dà $0$ e $(1 + i)/2$, con stabilizzatore di ordine $4$. Il suo quadrato $z \mapsto -z$ fissa anche $1/2$ e $i/2$, che $z \mapsto iz$ scambia; il loro stabilizzatore ha ordine $2$. La segnatura è $(0; 4, 4, 2)$, e infatti $0 = 4 (-2 + \frac{3}{4} + \frac{3}{4} + \frac{1}{2})$.
2. Per $\iota$ è $(0; 2, 2, 2, 2, 2, 2)$. L'applicazione $(x, y) \mapsto (\zeta_5 x, y)$ fissa $(0, i)$, $(0, -i)$ e $\infty_X$, con stabilizzatori di ordine $5$, quindi $2 = 5 (2h - 2 + 3 \cdot \frac{4}{5})$ dà $h = 0$ e la segnatura $(0; 5, 5, 5)$.
3. Nella dimostrazione del @thm:brc-hurwitz-bound, $r = 4$ e $h = 0$ danno $A \ge 1/6$, quindi $|G| = (2g - 2)/A \le 12 (g - 1)$.
:::

## Esercizi

::: solution exr:brc-rational-degree
1. Le radici $\pm i$ di $z^2 + 1$ non sono radici di $z^3 - 1$, quindi la frazione è ai minimi termini, e $\deg f = \max(3, 2) = 3$.
2. I poli sono $\pm i$, semplici, e $\infty$, dove $f(z) = z (1 - z^{-3}) / (1 + z^{-2})$ ha un polo semplice. Quindi la fibra sopra $\infty$ è $\{ i, -i, \infty \}$, ognuno con $e = 1$, e $1 + 1 + 1 = 3$.
:::

::: solution exr:brc-joukowski
1. $f = (z^2 + 1)/z$ ha grado $2$. La sua derivata $1 - 1/z^2$ si annulla in $z = \pm 1$, che sono punti di ramificazione con $e = 2$ e valori $\pm 2$. I poli $0$ e $\infty$ sono semplici. Quindi i punti di diramazione sono $2$ e $-2$.
2. $-2 = 2 (-2) + 1 + 1$.
:::

::: solution exr:brc-sextic
I punti di diramazione sono le sei radici seste dell'unità, ognuna con un solo punto sopra di essa con $e = 2$. Poiché $\deg h = 6$ è pari, ci sono due punti sopra $\infty$ e nessuna ramificazione lì. Per la @prop:brc-hyperelliptic-genus, $m = 3$ e $g = 2$; infatti $2 = 2 (-2) + 6$.
:::

::: solution exr:brc-degree-one
1. In ogni fibra le molteplicità hanno somma $1$, quindi è un solo punto con $e = 1$. Quindi $f$ è biiettiva, e vicino a ogni punto è $z \mapsto z$ in carte opportune, quindi la sua inversa è olomorfa.
2. Per un'applicazione di questo tipo di grado $n$, l'@eq:brc-riemann-hurwitz darebbe $-2 = n \cdot 0 + \sum_p (e_p - 1) \ge 0$.
:::

::: solution exr:brc-fibre-count
1. Per il @thm:brc-degree, $\sum_{p \in f^{-1}(q)} e_p = n$, e il numero dei punti è $\sum_{p} 1 = n - \sum_p (e_p - 1)$.
2. Prendi $V$ e i dischi $U_1, \dots, U_r$ intorno ai punti di $f^{-1}(q)$ come nella dimostrazione del @thm:brc-degree. Su $U_i$ l'applicazione è $z_i \mapsto z_i^{k_i}$ su $V$, quindi ogni fibra sopra $V$ ha un punto in ogni $U_i$, e questi insiemi sono disgiunti. Quindi ha almeno $r$ punti.
:::

::: solution exr:brc-trigonal
Sopra una radice $a$ di $x^4 = 1$, $x^4 - 1$ ha uno zero semplice, quindi $F_x \ne 0$ in $(a, 0)$, la funzione $y$ è una carta lì, e $x - a = y^3 \cdot u(y)$ con $u(0) \ne 0$. Quindi c'è un solo punto con $e = 3$. Vicino a $\infty$, poni $u = 1/x$. Allora $y^3 = u^{-4} (1 - u^4)$, e un laccio attorno a $u = 0$ moltiplica $u^{-4/3}$ per $e^{-8 \pi i / 3}$, una radice cubica primitiva dell'unità, poiché $\gcd(3, 4) = 1$. Quindi i tre valori sono permutati in un $3$-ciclo, e c'è un solo punto sopra $\infty$ con $e = 3$. Altrove ci sono tre punti. Quindi $2g - 2 = 3 (-2) + 4 \cdot 2 + 2 = 4$, e $g = 3$.
:::

::: solution exr:brc-fermat-quotient
1. Le $d^2$ coppie $(a, b)$ danno applicazioni distinte, poiché $(a x : b y : z) = (x : y : z)$ per tutti i punti di $C_d$ impone $a = b = 1$. Lasciano invariata $x^d + y^d = z^d$, e $(a x)^d = x^d$, quindi $(x^d : z^d)$ è costante sulle orbite.
2. Un punto con $xyz \ne 0$ ha stabilizzatore banale, poiché $(a x : b y : z) = (x : y : z)$ dà $a = b = 1$. I $d$ punti con $x = 0$ hanno stabilizzatore $\{ (a, 1) \}$, i $d$ punti con $y = 0$ hanno $\{ (1, b) \}$, e i $d$ punti $(1 : \eta : 0)$ con $\eta^d = -1$ hanno $\{ (a, a) \}$. Ogni insieme è un'orbita. Un valore generico $(s : 1)$ di $(x^d : z^d)$ ha sopra di esso i $d^2$ punti con $x^d = s$, $y^d = 1 - s$, un'orbita. Quindi l'applicazione $C_d / G \to \mathbb{P}^1$ ha grado $1$, e $h = 0$ per l'@exr:brc-degree-one. La segnatura è $(0; d, d, d)$.
3. $2g - 2 = d^2 (-2 + 3 (1 - 1/d)) = d^2 - 3d$, quindi $g = (d^2 - 3d + 2)/2 = (d - 1)(d - 2)/2$.
:::

::: solution exr:brc-cubic-monodromy
1. $f'(z) = 3 z^2 - 3$ si annulla in $\pm 1$, con $e = 2$, e $f(1) = -2$, $f(-1) = 2$. In $\infty$ il polo ha ordine $3$. I punti di diramazione sono $2$, $-2$ e $\infty$.
2. Numera la fibra sopra $0$ come $1 = -\sqrt{3}$, $2 = 0$, $3 = \sqrt{3}$. Sopra ognuno dei punti $\pm 2$ sta un punto con $e = 2$ e uno con $e = 1$, quindi la monodromia locale è una trasposizione. Quando $w$ percorre $[0, 2]$, le radici reali di $z^3 - 3z = w$ da tutte e due le parti del massimo locale $z = -1$ si incontrano lì, quindi le radici $1$ e $2$ vengono scambiate e $\sigma_1 = (1 \, 2)$. Allo stesso modo $\sigma_2 = (2 \, 3)$ attorno a $-2$. Con i lacci attorno a $2$ e poi a $-2$ in ordine antiorario, $\sigma_1 \sigma_2 = (1 \, 3 \, 2)$, quindi $\sigma_\infty = (1 \, 2 \, 3)$, un $3$-ciclo come richiede la parte 1 della @prop:brc-monodromy-product.
:::

::: solution exr:brc-wp-prime
1. $\wp'$ ha un solo polo in un parallelogramma dei periodi, di ordine $3$ in $0$, quindi $\deg \wp' = 3$ e $e_0 = 3$.
2. L'@eq:brc-riemann-hurwitz dà $0 = 3 (-2) + 2 + R$, quindi gli altri punti contribuiscono $R = 4$. In un punto $p \ne 0$, nella carta $z$, la molteplicità di $\wp'$ è uno più dell'ordine dello zero di $\wp''$ in $p$. La funzione $\wp''$ ha un solo polo, di ordine $4$, quindi ha $4$ zeri contati con l'ordine (@thm:ell-zeros-poles), come richiede il conteggio.
:::

::: solution exr:brc-equal-genus
1. La formula dà $(1 - n)(2g - 2) = \sum_p (e_p - 1) \ge 0$. Con $2g - 2 > 0$ questo impone $n = 1$, quindi $f$ è biolomorfa per l'@exr:brc-degree-one.
2. Con $g = 1$ la formula dà $0 = 0 + \sum_p (e_p - 1)$, quindi ogni $e_p = 1$.
3. $z \mapsto z^2$ su $\mathbb{P}^1$.
:::

::: solution exr:brc-cells
1. $Y'$ sta in $Y \setminus B$, e la restrizione di un rivestimento alla controimmagine di un sottospazio è un rivestimento. Per la @prop:brc-covering-off-branch ha $n$ fogli.
2. Prendi una struttura CW su $Y$ in cui le circonferenze $\partial D_b$ sono sottocomplessi e ogni $D_b$ è una $2$-cella. Rimuovendo i dischi aperti si rimuovono $|B|$ celle di dimensione $2$, quindi $\chi(Y') = \chi(Y) - |B| = 2 - 2h - |B|$. Per l'@eq:brc-over-disc, $f^{-1}(D_b)$ è un'unione disgiunta di dischi chiusi, uno per ogni punto sopra $b$. Quindi $X'$ è $X$ privato di $|f^{-1}(B)|$ dischi aperti, e $\chi(X') = 2 - 2g - |f^{-1}(B)|$.
3. Per la @prop:cell-covering-euler, $\chi(X') = n \chi(Y')$. Per l'@exr:brc-fibre-count, $|f^{-1}(B)| = n |B| - \sum_p (e_p - 1)$. Sostituendo ottieni $2 - 2g - n |B| + \sum_p (e_p - 1) = n (2 - 2h) - n |B|$, che è l'@eq:brc-riemann-hurwitz.
:::

::: solution exr:brc-plane-curve
1. La curva $C$ non è tutto $\mathbb{P}^2$, quindi esiste un punto $O \notin C$; spostalo in $(0 : 1 : 0)$. L'applicazione $\pi$ ha un numero finito di punti di diramazione, quindi un cambiamento lineare di $(x, z)$, che fissa $O$, porta un valore che non è un punto di diramazione in $(1 : 0)$.
2. $F_y$ e $z^{d-1}$ sono omogenei dello stesso grado $d - 1$, quindi il loro rapporto è una funzione meromorfa ben definita su $C$. Un punto di $C$ con $z = 0$ non è $O$, quindi ha $x \ne 0$ e sta sopra $(1 : 0)$; è $(1 : t : 0)$ con $t$ radice semplice di $F(1, t, 0)$, quindi $F_y(1, t, 0) \ne 0$. Poiché $\pi$ non è ramificata lì, $z / x$ è una carta con uno zero semplice, e $G$ ha un polo di ordine $d - 1$.
3. Dove $z \ne 0$, poni $z = 1$; allora $G = f_y$, e l'@eq:brc-polar dà l'ordine $e_p - 1$.
4. Per $d = 1$, $G$ è una costante non nulla senza zeri né poli. Per $d \ge 2$, $G \colon C \to \mathbb{P}^1$ è non costante, poiché ha poli. Per il @thm:brc-degree, le molteplicità sopra $0$ e sopra $\infty$ danno tutte e due $\deg G$, e sono gli ordini degli zeri e dei poli.
:::

::: solution exr:brc-genus-two
1. Sia $\varphi$ di ordine primo $p$ e con $r$ punti fissi. Ogni punto fisso ha stabilizzatore $\langle \varphi \rangle$, quindi l'@eq:brc-quotient-rh dà $2 = 2p(h - 1) + r(p - 1)$. Poiché $h \ge 0$, $r(p - 1) \le 2 + 2p$, e $r \le 2 + 4/(p - 1) \le 6$.
2. $(e^{\pi i / 4} y)^2 = i y^2 = i x (x^4 - 1) = (i x)((i x)^4 - 1)$, quindi $\varphi$ lascia invariata la curva affine. Si estende all'unico punto $\infty_X$, che fissa, per il @thm:laur-riemann-removable nella carta lì. Poiché $\varphi^k (x, y) = (i^k x, e^{k \pi i / 4} y)$, l'ordine è $8$ e $\varphi^4 (x, y) = (x, -y) = \iota (x, y)$.
3. I punti $(0, 0)$ e $\infty_X$ sono fissati da $\varphi$, con stabilizzatore di ordine $8$. I quattro punti $(a, 0)$ con $a^4 = 1$ formano un'orbita, con stabilizzatore $\langle \iota \rangle$ di ordine $2$. Nessun altro punto è fissato da $\varphi^2 (x, y) = (-x, i y)$ o da $\iota$. La segnatura è $(0; 8, 8, 2)$, e $2 = 8 (-2 + \frac{7}{8} + \frac{7}{8} + \frac{1}{2})$.
:::

::: solution exr:brc-hurwitz-next
Segui la dimostrazione del @thm:brc-hurwitz-bound. Ogni caso tranne $h = 0$, $r = 3$, $m_1 = 2$, $m_2 = 3$ ha dato $A \ge 1/20$. In quel caso $m_3 \ge 8$ a meno che la segnatura non sia $(0; 2, 3, 7)$, e allora $A = 1/6 - 1/m_3 \ge 1/24$. Quindi $|G| = (2g - 2)/A < 84 (g - 1)$ implica $|G| \le 48 (g - 1)$, con uguaglianza solo per $(0; 2, 3, 8)$. Il valore $A = 1/20$ deriva solo da $(0; 2, 4, 5)$, poiché $1/6 - 1/m_3 = 1/20$ non ha soluzione intera; questo dà $|G| = 40 (g - 1)$.
:::

::: solution exr:brc-hurwitz1891
1. Una monodromia locale in un punto di diramazione non è $1$, quindi in $S_2$ è $(1 \, 2)$. Il prodotto $(1 \, 2)^{|B|}$ è $1$ esattamente quando $|B|$ è pari, e allora l'elenco è transitivo quando $B$ non è vuoto. La coniugazione in $S_2$ è banale, quindi il rivestimento è unico. Il suo genere è $|B|/2 - 1$.
2. Scegli $\tau_1, \tau_2, \tau_3$ tra le $3$ trasposizioni in $27$ modi. Allora $\tau_4 = (\tau_1 \tau_2 \tau_3)^{-1}$ è dispari, quindi è una trasposizione. L'elenco è transitivo a meno che tutte e quattro non siano uguali, il che accade in $3$ elenchi, quindi $24$ elenchi sono transitivi. Generano $S_3$, il cui centralizzatore in $S_3$ è banale, quindi $S_3$ agisce liberamente su di esse per coniugazione, e ci sono $24 / 6 = 4$ classi, quindi $4$ rivestimenti.
3. $2g - 2 = 3 (-2) + 4 = -2$, quindi $g = 0$.
:::

::: solution exr:brc-macbeath1965
1. Nell'abelianizzazione, $a^2 = b^3 = 1$ e $(ab)^7 = a^7 b^7 = ab = 1$. Quindi $b = a^{-1}$ ha ordine che divide $2$ e $3$, quindi $a = b = 1$, e $G = [G, G]$.
2. Se $a = 1$ oppure $b = 1$ oppure $ab = 1$, le relazioni rendono $G$ ciclico, e un gruppo ciclico uguale al suo sottogruppo commutatore è banale. Quindi $a$, $b$ e $(ab)^{-1}$ hanno ordini $2$, $3$ e $7$, generano $G$, e il loro prodotto è $1$. La Sezione 2.6 dà una superficie su cui $G$ agisce, e l'@eq:brc-regular-genus dà $2g - 2 = |G| (-2 + \frac{1}{2} + \frac{2}{3} + \frac{6}{7}) = |G| / 42$, quindi $g = 1 + |G|/84$.
3. $g = 1 + 504/84 = 7$.
:::

::: solution exr:brc-compute
Per $y^2 = x^5 - 1$ il programma trova la trasposizione $(1 \, 2)$ in ogni radice quinta dell'unità e in $\infty$. Il prodotto $(1 \, 2)^6$ è $1$, $R = 6$ e $g = 1 + 2(0 - 1) + 3 = 2$. Per $x^4 + y^4 = 1$, con $y = (1 - x^4)^{1/4}$, trova il $4$-ciclo $j \mapsto j + 1$ in ogni radice di $x^4 = 1$ e l'identità in $\infty$, dove i quattro valori $y \approx e^{\pi i (2k + 1)/4} x$ non si incontrano. Il prodotto delle quattro traslazioni è $j \mapsto j + 4$, l'identità. Quindi $R = 4 \cdot 3 = 12$ e $g = 1 + 4(0 - 1) + 6 = 3$.
:::

::: solution exr:brc-lean-klein
Tutti e due i membri valgono $4$, e `norm_num` li valuta.

```lean
import Mathlib.Tactic.NormNum

example : (2 * 3 - 2 : ℤ) = 168 * (-2) + 84 * 1 + 56 * 2 + 24 * 6 := by
  norm_num
```
:::
