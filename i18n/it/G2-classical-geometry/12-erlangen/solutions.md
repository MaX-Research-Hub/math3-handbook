---
title: Soluzioni
source: content/G2-classical-geometry/12-erlangen/solutions.md
source_hash: "b65b378c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:erl-program
1. No: la similitudine $u \mapsto 2u$ raddoppia ogni lunghezza. Sì: le trasformazioni affini conservano i rapporti su una retta (@prop:afg-ratio-kept), quindi mandano il punto medio di $AB$ nel punto medio dell'immagine.
2. In geometria affine sì: l'applicazione $(x, y) \mapsto (a x, b y)$ manda la circonferenza unitaria in un'ellisse con semiassi $a$ e $b$, e una rotazione e una traslazione la mettono al suo posto. In geometria euclidea no, a meno che l'ellisse non sia una circonferenza dello stesso raggio, poiché un'isometria manda una circonferenza in una circonferenza dello stesso raggio.
3. La somma degli angoli, qui $3\pi/2$. Le isometrie di $S^2$ conservano gli angoli (@thm:sph-isometries), quindi conservano la somma degli angoli.
:::

::: answer chk:erl-hierarchy
1. No. L'applicazione $[x : y : z] \mapsto [x : y : x + z]$ è $(u, v) \mapsto (u, v) / (u + 1)$ sulla carta intorno a $0$. Manda $0$, $(1, 0)$ e $(2, 0)$ in $0$, $(\tfrac12, 0)$ e $(\tfrac23, 0)$. Il punto $(1, 0)$ è il punto medio della prima coppia, ma $(\tfrac12, 0)$ non è il punto medio delle immagini.
2. $\mathrm{AGL}_2(\mathbb{R})$. Le trasformazioni affini conservano le rette parallele, ma una trasformazione proiettiva può spostare la retta $z = 0$, e allora due rette parallele vanno in rette che si incontrano nella carta.
3. Le trasformazioni affini non conservano le bisettrici, quindi la proprietà non è affine. Le similitudini la conservano, ma le loro orbite sui triangoli sono le classi di triangoli con dati angoli, e il triangolo equilatero riempie una sola orbita.
:::

::: answer chk:erl-homogeneous
1. Le applicazioni $u \mapsto Q(u - p) + p$ con $Q$ in $\mathrm{O}(2)$ e $p = (1, 2)$. Con la traslazione $g(u) = u + p$ si ha $g\,\mathrm{O}(2)\,g^{-1}$.
2. Sì, per il @cor:ipl-triangles. No, poiché le isometrie conservano le distanze.
3. La dimostrazione scrive $C = [a + b]$ con i vettori $a$ e $b$ di $A$ e $B$. Un punto $[\lambda a + \mu b]$ coincide con $A$ quando $\mu = 0$ e con $B$ quando $\lambda = 0$, quindi entrambi i coefficienti possono essere portati a $1$ solo quando $C$ differisce da $A$ e da $B$.
:::

::: answer chk:erl-cayley-klein
1. La corda è il primo asse, con $a = -1$ e $b = 1$. Il birapporto è $(1)(0.4) / ((1)(1.6)) = \tfrac14$, quindi $d_K = \tfrac12 \log 4 = \log 2 \approx 0.693$, che è $\operatorname{artanh} 0.6$.
2. Sì. Viene da $\operatorname{diag}(-1, -1, 1) = R_\pi$, poiché $[-x_1 : -x_2 : x_3]$ ha come punto della carta $-u$.
3. I versori $(1, 0, 0)$ e $(1, 1, 0) / \sqrt{2}$ hanno prodotto scalare $1/\sqrt{2}$, quindi $\theta = \pi/4$. Il birapporto è $e^{\mp i\pi/2} = \mp i$.
:::

::: answer chk:erl-three-reflections
1. $|v|^2 = 2$, quindi $r_v = I - v v^{\mathsf T}$, con righe $(0, -1, 0)$, $(-1, 0, 0)$ e $(0, 0, 1)$. Scambia le prime due coordinate.
2. No. $\langle v, v \rangle = 1 - 1 = 0$, quindi $v$ è isotropo e la formula divide per $0$.
3. In $\mathrm{E}^2$ la retta è $u_1 - \tfrac12 = 0$. In $\mathbf{H}^2$ il piano $m_1 \cdot x = 0$ è $\sinh 1 \, x_1 = (\cosh 1 - 1) x_3$, che interseca la carta in $u_1 = (\cosh 1 - 1) / \sinh 1 = \tanh \tfrac12$.
:::

::: answer chk:erl-beyond
1. Cinque, per il ragionamento sul numero minimo. L'identità non ne richiede nessuna: è il prodotto vuoto.
2. $B(v, v) = 1$, quindi $r_v(x) = x - 2 x_1 (1, 0) = (-x_1, x_2)$. Allora $B(r_v x, r_v y) = (-x_1)(-y_1) - x_2 y_2 = B(x, y)$.
3. $S^3$, $\mathrm{E}^3$ e $\mathbf{H}^3$.
:::

::: answer chk:erl-compute
1. La matrice ha righe $(1, 0, 0)$, $(0, 1, 2)$ e $(0, 0, 1)$, quindi $w = (0, 2, 1)$ e $m_1 = (0, 2, -2)$, la retta $u_2 = 1$. Allora $r_{m_1} A$ è la riflessione $u \mapsto (u_1, -u_2)$, e il passo 4 aggiunge $(0, 1, 0)$, la retta $u_2 = 0$. Due riflessioni, rispetto a rette parallele alla distanza $1$.
2. Il primo passo riporta $f(e_n)$ in $e_n$. Se $e_n$ è di tipo tempo, il @thm:hyb-reverse-cauchy-schwarz rende $f(e_n) - e_n$ anisotropo, e dopo questo passo la forma su $e_n^{\perp}$ è definita. Se un $e_n$ di tipo spazio venisse prima in uno spazio indefinito, $f(e_n) - e_n$ potrebbe essere un vettore isotropo non nullo, che non ha riflessione.
3. Qui $d = (\tfrac12, 0)$, quindi $\tfrac14 s^2 - 1 = 0$ e $a = -2$, $b = 2$. Il birapporto è $(0 + 2)(1 - 2) / ((0 - 2)(1 + 2)) = \tfrac13$, e la distanza è $\tfrac12 \log 3$.
:::

## Esercizi

::: solution exr:erl-stabilizer-euclidean
L'applicazione $u \mapsto Q u + t$ fissa $p$ quando $t = p - Q p$, quindi lo stabilizzatore è l'insieme delle applicazioni $u \mapsto Q(u - p) + p$ con $Q$ in $\mathrm{O}(2)$. Un'isometria che manda l'insieme $\{(1, 0), (-1, 0)\}$ in sé stesso manda il punto medio $0$ dei due punti nel punto medio delle immagini, che è di nuovo $0$. Quindi $t = 0$, e $Q e_1 = \pm e_1$. Allora $Q e_2 = \pm e_2$, e ci sono quattro applicazioni: $I$, $-I$, $\operatorname{diag}(1, -1)$ e $\operatorname{diag}(-1, 1)$.
:::

::: solution exr:erl-affine-triangles
L'applicazione è $u \mapsto M u + t$ con $t = (1, 1)$ e colonne $(2, 1)$ e $(1, 3)$ di $M$. L'angolo retto in $(0, 0)$ tra $(1, 0)$ e $(0, 1)$ va nell'angolo in $(1, 1)$ tra $(2, 1)$ e $(1, 3)$. Il loro prodotto scalare è $5$, quindi il coseno è $5 / (\sqrt 5 \sqrt{10}) = 1/\sqrt 2$, e l'angolo è $\pi/4$.
:::

::: solution exr:erl-klein-half
Per $P = 0$ e $Q = (\tfrac12, 0)$, il birapporto è $(1)(\tfrac12) / ((1)(\tfrac32)) = \tfrac13$, e $d_K = \tfrac12 \log 3 \approx 0.549$. Per $(-\tfrac12, 0)$ e $(\tfrac12, 0)$ è $(\tfrac12)(\tfrac12) / ((\tfrac32)(\tfrac32)) = \tfrac19$, e $d_K = \log 3 \approx 1.099$. Il secondo valore è il doppio del primo: il punto $0$ sta tra i due punti, alla distanza $\tfrac12 \log 3$ da ciascuno, e le distanze si sommano lungo una retta.
:::

::: solution exr:erl-klein-to-poincare
Sia $s = \sqrt{1 - |u|^2}$. Allora $\kappa^{-1}(u) = (u_1, u_2, 1) / s$, e
$$\sigma(\kappa^{-1}(u)) = \frac{u / s}{1 + 1/s} = \frac{u}{s + 1}.$$
Per $u = (\tfrac12, 0)$, $s = \sqrt{3}/2$, e l'immagine è $(1 / (2 + \sqrt 3), 0) = (2 - \sqrt 3, 0) \approx (0.268, 0)$. Poiché $s + 1 > 1$ per $|u| < 1$, l'immagine di $u \ne 0$ sta sulla stessa semiretta da $0$, più vicina a $0$, e $0$ va in $0$. Per $|u| \to 1$, $s \to 0$ e l'immagine tende a $u$, quindi i due dischi hanno lo stesso bordo.
:::

::: solution exr:erl-elliptic-distance
I versori $(1, 0, 1) / \sqrt 2$ e $(0, 1, 1) / \sqrt 2$ hanno prodotto scalare $\tfrac12$, quindi $\theta = \pi/3$. I punti della retta sono $[x + \mu y] = [1 : \mu : 1 + \mu]$ con $x = (1, 0, 1)$ e $y = (0, 1, 1)$, e $[y]$ per $\mu = \infty$. Un punto di questo tipo sta sulla conica quando $1 + \mu^2 + (1 + \mu)^2 = 2(\mu^2 + \mu + 1) = 0$, cioè $\mu = \omega = e^{2\pi i/3}$ oppure $\mu = \bar\omega$. Quindi $A = [1 : \omega : 1 + \omega]$ e $B = [1 : \bar\omega : 1 + \bar\omega]$. Con $p = 0$ e $q = \infty$ i fattori con $q$ si semplificano, e $(A, B; P, Q) = (0 - \omega) / (0 - \bar\omega) = \omega^2 = e^{-2\pi i/3}$. Metà dell'argomento è $\pi/3 = \theta$.
:::

::: solution exr:erl-affine-from-euclidean
Le trasformazioni affini conservano rette, parallelismo e punti medi, e moltiplicano tutte le aree per lo stesso fattore $|\det M|$, quindi i rapporti tra aree sono invarianti affini. Un parallelogramma $ABCD$ ha $C = B + D - A$, e una trasformazione affine conserva questa relazione. Per il @thm:afg-maps-basis una trasformazione affine manda $A$, $B$, $D$ in $(0, 0)$, $(1, 0)$, $(0, 1)$, e quindi il parallelogramma nel quadrato unitario. Le sue diagonali si incontrano in $(\tfrac12, \tfrac12)$, punto medio di ciascuna, quindi per la @prop:erl-transfer questo vale per tutti i parallelogrammi. Per il secondo fatto, prendiamo il triangolo $(0, 0)$, $(1, 0)$, $(0, 1)$ di area $\tfrac12$. I punti medi $(\tfrac12, 0)$, $(\tfrac12, \tfrac12)$ e $(0, \tfrac12)$ determinano un triangolo di area $\tfrac18$, e il rapporto è $\tfrac14$.
:::

::: solution exr:erl-sphere-quotient
Sia $w$ un punto di $S^2$. Scegliamo un versore $u$ ortogonale a $w$, e poniamo $v = w \times u$. La matrice con colonne $u$, $v$, $w$ è ortogonale con determinante $1$, e manda $e_3$ in $w$. Una matrice di $\mathrm{SO}(3)$ che fissa $e_3$ è $\operatorname{diag}(Q, 1)$ come nell'@ex:erl-three-quotients, e $\det Q = 1$, quindi $Q = R_\theta$. Per il @thm:erl-homogeneous, $S^2 = \mathrm{SO}(3) / \mathrm{SO}(2)$. La rotazione $g$ attorno a $e_2$ di $\pi/2$, con righe $(0, 0, 1)$, $(0, 1, 0)$ e $(-1, 0, 0)$, manda $e_3$ in $e_1$. Allora $g \operatorname{diag}(R_\theta, 1) g^{-1}$ fissa $e_1$, e ha righe $(1, 0, 0)$, $(0, \cos \theta, -\sin \theta)$ e $(0, \sin \theta, \cos \theta)$: le rotazioni attorno al primo asse.
:::

::: solution exr:erl-form-reflection-example
La forma ha $G = \operatorname{diag}(1, -1)$, quindi $w = G v = (2, -1)$ e $q = 3$. Allora $r_v = I - \tfrac23 v w^{\mathsf T}$ ha righe $(-\tfrac53, \tfrac43)$ e $(-\tfrac43, \tfrac53)$. Manda $(1, 2)$ in $(-\tfrac53 + \tfrac83, -\tfrac43 + \tfrac{10}{3}) = (1, 2)$, e $v$ in $(-2, -1)$. Conserva l'iperbole, poiché conserva $B$, ma manda $(1, 0)$ in $(-\tfrac53, -\tfrac43)$, un punto dell'altro ramo. Quindi $r_v$ scambia i due rami.
:::

::: solution exr:erl-compute-decompose
La glissoriflessione ha la matrice con righe $(1, 0, 2)$, $(0, -1, 0)$, $(0, 0, 1)$. La decomposizione dà $m_1 = (2, 0, -2)$, la retta $u_1 = 1$, che divide a metà $0$ e $(2, 0)$. Allora $r_{m_1} A$ è $u \mapsto -u$, la rotazione di $\pi$, e il passo 5 aggiunge $(-1, 0, 0)$ e $(0, 1, 0)$, le rette $u_1 = 0$ e $u_2 = 0$. Una glissoriflessione non fissa nessun punto e inverte l'orientamento, quindi ne servono tre. Per $B_1 R_{\pi/2}$, $w = (\sinh 1, 0, \cosh 1)$ e $m_1 = (1.1752, 0, -0.5431)$, la corda $u_1 = \tanh \tfrac12$. Allora $r_{m_1} B_1$ è la riflessione rispetto alla retta $x_1 = 0$, quindi $r_{m_1} A$ ha il blocco con righe $(0, 1)$ e $(1, 0)$, la riflessione rispetto alla retta con angolo $\pi/4$. Il passo 4 aggiunge $(-0.7071, 0.7071, 0)$. Due riflessioni: $A$ è una rotazione attorno a un punto, con la traccia $\cosh 1 < 3$. In entrambi i casi il prodotto delle riflessioni coincide con $A$ a $10^{-15}$.
:::

::: solution exr:erl-three-reflections-axis
Sia $\delta = \det A = \pm 1$. Poiché $A A^{\mathsf T} = I$ e $\delta^2 = 1$,
$$A - \delta I = A (I - \delta A^{\mathsf T}) = -\delta A (A^{\mathsf T} - \delta I).$$
Passiamo ai determinanti: $\det(A - \delta I) = (-\delta)^3 \delta \det(A - \delta I) = -\det(A - \delta I)$, quindi è $0$. Sia $u$ un versore con $A u = \delta u$. Se $\delta = 1$, $A$ fissa $u$ e conserva il piano $u^{\perp}$, dove è una rotazione. Una rotazione di un piano è il prodotto di due riflessioni rispetto a rette del piano, e le riflessioni $r_x$ con $x$ in $u^{\perp}$ fissano $u$, quindi $A$ è un prodotto di due riflessioni. Se $\delta = -1$, allora $r_u A$ fissa $u$ e ha determinante $1$, quindi è un prodotto di due riflessioni, e $A$ di tre.
:::

::: solution exr:erl-cd-sharp
La rotazione $R_\theta$ di $\mathbb{R}^2$ fissa solo $0$ quando $\theta$ non è multiplo di $2\pi$, quindi $\operatorname{diag}(R_\theta, R_\varphi)$ fissa solo $0$. Un prodotto di $k$ riflessioni fissa l'intersezione di $k$ iperpiani, di dimensione almeno $4 - k$. Quindi $k \ge 4$. Viceversa $R_\theta = S_{\theta/2} S_0$ nel primo piano e $R_\varphi = S_{\varphi/2} S_0$ nel secondo, e le quattro riflessioni di $\mathbb{R}^4$ rispetto ai vettori $(-\sin \tfrac{\theta}{2}, \cos \tfrac{\theta}{2}, 0, 0)$, $(0, 1, 0, 0)$, $(0, 0, -\sin \tfrac{\varphi}{2}, \cos \tfrac{\varphi}{2})$ e $(0, 0, 0, 1)$ danno la rotazione.
:::

::: solution exr:erl-klein-perpendicular
Prendiamo le normali unitarie $m$ e $n$. Poiché le rette si incontrano, $|\langle m, n \rangle| < 1$, e per la @prop:hyb-two-reflections l'angolo $\theta$ ha $\cos \theta = |\langle m, n \rangle|$. Quindi l'angolo è retto esattamente quando $\langle m, n \rangle = 0$. La retta di $\mathbb{RP}^2$ che contiene $\kappa(L_n)$ è l'insieme dei $[x]$ con $\langle x, n \rangle = 0$ (dimostrazione del @thm:erl-klein-isometric), quindi passa per $[m]$ esattamente quando $\langle m, n \rangle = 0$. La conica $C$ ha matrice $J$, e la polare di $[m]$ è l'insieme dei $[x]$ con $m^{\mathsf T} J x = \langle x, m \rangle = 0$, la retta di $\kappa(L_m)$. Quindi $[m]$ è il suo polo. La corda $u_1 = \tfrac12$ è la retta $x_1 - \tfrac12 x_3 = 0$, quindi $m = (1, 0, \tfrac12)$, e il polo è il punto della carta $(2, 0)$. La tangente $\tfrac12 u_1 + \tfrac{\sqrt 3}{2} u_2 = 1$ nel punto $(\tfrac12, \tfrac{\sqrt 3}{2})$ passa per $(2, 0)$, e per simmetria anche l'altra.
:::

::: solution exr:erl-degenerate
Un vettore $v$ è anisotropo quando $v' = (v_1, v_2) \ne 0$. Poiché $B(e_3, v) = 0$, $r_v(e_3) = e_3$. Per $x = (x', x_3)$,
$$r_v(x) = x - \frac{2\, x' \cdot v'}{|v'|^2} v,$$
dove le prime due coordinate sono $H x'$, con $H$ la riflessione di $\mathbb{R}^2$ rispetto a $v'$, e l'ultima coordinata è $x_3 + c \cdot x'$ con $c = -2 v_3 v' / |v'|^2$. Quindi ogni prodotto di riflessioni fissa $e_3$. L'applicazione $(x', x_3) \mapsto (x', 2 x_3)$ conserva $B$ e manda $e_3$ in $2 e_3$, quindi non è un prodotto di riflessioni.
:::

::: solution exr:erl-principal-group
Un moto seguito da un'omotetia $u \mapsto k u$ è una similitudine, e ogni similitudine ha questa forma (@prop:ipl-similarity-form). Le riflessioni stanno in $\mathrm{E}(2)$, quindi il gruppo generato dai tre tipi di applicazioni è $\mathrm{Sim}(2)$. Una similitudine $u \mapsto k Q u + b$ fissa $0$ esattamente quando $b = 0$. Le similitudini conservano gli angoli, quindi «il triangolo ha un angolo retto» è una proprietà geometrica. L'applicazione $u \mapsto 2u$ raddoppia la lunghezza di $AB$, quindi «la lunghezza è $1$» non lo è.
:::

::: solution exr:erl-laguerre
Sulla retta $z = 0$ usiamo la coordinata $t$ del punto $[1 : t : 0]$. Allora $I$, $\bar I$, $L_\alpha$, $L_\beta$ hanno $t = i$, $-i$, $\tan \alpha$, $\tan \beta$ (se $\cos \alpha = 0$, ruotiamo prima entrambe le rette, il che non cambia nulla). Poiché $\tan \alpha - i = -i e^{i\alpha} / \cos \alpha$ e $\tan \alpha + i = i e^{-i\alpha} / \cos \alpha$, il @lem:pmap-cross-ratio-coordinates dà
$$(I, \bar I; L_\alpha, L_\beta) = \frac{(\tan \alpha - i)(\tan \beta + i)}{(\tan \alpha + i)(\tan \beta - i)} = \frac{(-i e^{i\alpha})(i e^{-i\beta})}{(i e^{-i\alpha})(-i e^{i\beta})} = e^{2i(\alpha - \beta)}.$$
Quindi $\beta - \alpha = \pm \tfrac{1}{2i} \log (I, \bar I; L_\alpha, L_\beta)$ a meno di multipli di $\pi$. Le similitudini mandano la coppia $\{I, \bar I\}$ in sé stessa, ed è per questo che conservano gli angoli.
:::

::: solution exr:erl-transfer-conic
Un punto $[x : y : z]$ della conica con $x \ne 0$ è $[1 : t : t^2]$ con $t = y / x$. Se $x = 0$, allora $y = 0$ e il punto è $[0 : 0 : 1]$. Quindi $\nu$ è suriettiva, ed è iniettiva poiché $t$ si ricava dal punto. Per $t \ne -d/c$,
$$\nu(g(t)) = [(c t + d)^2 : (a t + b)(c t + d) : (a t + b)^2].$$
Sviluppiamo: la matrice $M$ con righe $(d^2, 2cd, c^2)$, $(bd, ad + bc, ac)$ e $(b^2, 2ab, a^2)$ dà $\nu(g(t)) = [M (1, t, t^2)^{\mathsf T}]$, e la formula vale anche per $t = -d/c$ e $t = \infty$. Il suo determinante è $(ad - bc)^3 \ne 0$. Quindi $f_M$ manda la conica in sé stessa e agisce sulla conica come $g$ agisce su $\mathbb{RP}^1$, e $\nu$ trasporta i birapporti su $\mathbb{RP}^1$ in un invariante di quattro punti della conica.
:::

::: solution exr:erl-product-geometry
$\mathrm{O}(3)$ agisce transitivamente su $S^2$, e le traslazioni agiscono transitivamente su $\mathbb{R}$, quindi $G$ agisce transitivamente su $X$. La coppia $(A, h)$ fissa $(e_3, 0)$ esattamente quando $A e_3 = e_3$ e $h(0) = 0$. Quindi $H = \mathrm{O}(2) \times \{s \mapsto \pm s\}$, e $X = G / H$ per il @thm:erl-homogeneous. In $(e_3, 0)$ un elemento $(\operatorname{diag}(Q, 1), \pm 1)$ di $H$ agisce su una direzione $(\xi, \tau)$, con $\xi$ tangente a $S^2$ e $\tau$ lungo $\mathbb{R}$, come $(Q \xi, \pm \tau)$. Quindi $(0, \tau)$ va in $(0, \pm \tau)$, che è di nuovo lungo $\mathbb{R}$. In $S^3$, $\mathrm{E}^3$ e $\mathbf{H}^3$ lo stabilizzatore agisce transitivamente sulle direzioni in un punto, in $S^2 \times \mathbb{R}$ no.
:::
