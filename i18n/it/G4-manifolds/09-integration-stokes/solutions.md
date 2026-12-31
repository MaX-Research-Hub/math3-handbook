---
title: Soluzioni
source: content/G4-manifolds/09-integration-stokes/solutions.md
source_hash: "d64b4493"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:stk-orientation
1. $(e_2, e_3, e_1)$ è una permutazione ciclica, con determinante $1$, quindi ha l'orientamento di $(e_1, e_2, e_3)$. Lo scambio $(e_2, e_1, e_3)$ ha determinante $-1$, quindi non ce l'ha.
2. Sulla striscia $\pi < t < 2\pi$ le due carte coincidono, e la transizione è l'identità, con determinante $1$. Un punto con $0 < t < \pi$ è $[t, v] = [t + 2\pi, -v]$, quindi lì la transizione è $(t, v) \mapsto (t + 2\pi, -v)$, con determinante $-1$.
3. Sì. L'applicazione antipodale $a$ ha $da_p = -I$, e la normale esterna in $-p$ è $-p$. Quindi $\det(-p, -v_1, -v_2, -v_3) = (-1)^4 \det(p, v_1, v_2, v_3)$, e le basi positive vanno in basi positive.
:::

::: answer chk:stk-volume-forms
1. Su $\mathbb{R}^3$ vale $0$ nell'origine, quindi lì non è una forma di volume. Su $S^2$ assume il valore $\det(p, v, w)$ su $v, w \in T_pS^2$, la forma d'area dell'@eq:dfm-area-form, che non è mai $0$. Quindi il suo pullback è una forma di volume su $S^2$.
2. Sulla retta $t = 1$ il vettore esterno è $\partial_t$, e $(\partial_t, \partial_v)$ è positiva, quindi la retta è percorsa verso l'alto, nella direzione $\partial_v$. Su $t = 0$ il vettore esterno è $-\partial_t$, e $(-\partial_t, -\partial_v)$ è positiva, quindi questa retta è percorsa verso il basso.
3. L'applicazione è la restrizione dell'applicazione lineare $r$ con $\det r = -1$, e la normale esterna in $r(p)$ è $r(p)$. Quindi $\det(r(p), r(v), r(w)) = -\det(p, v, w)$, e le basi positive vanno in basi negative.
:::

::: answer chk:stk-hypersurfaces
1. L'iperboloide è l'insieme di livello $f = 1$ di $f = x^2 + y^2 - z^2$, con $\nabla f = 2(x, y, -z) \ne 0$ su di esso. Quindi $N = (x, y, -z) / \sqrt{x^2 + y^2 + z^2}$ per la @prop:stk-level-set-orientable.
2. La semiretta $(0.5, s)$, $s > 0$, incontra la circonferenza una volta, in $(0.5, \sqrt{3}/2)$, e lì non è tangente. Quindi $W(x) = 1$, e $x$ è interno.
3. Il nastro di Möbius chiuso ha un bordo, quindi il grado modulo $2$ di $u_x$ non è definito, e la parte 1 del @lem:stk-crossing non vale. Un cammino può aggirare il bordo da $p + s\nu$ a $p - s\nu$ senza incontrare il nastro.
:::

::: answer chk:stk-integration
1. Con $c(t) = (\cos t, \sin t)$ il pullback è $(\cos^2 t + \sin^2 t) \, dt = dt$, quindi l'integrale è $2\pi$. Con la carta $c(-t)$ il pullback è $-dt$, con integrale $-2\pi$. Questa carta è negativa, quindi nell'@eq:stk-change-sign c'è il segno meno, e l'integrale della forma è di nuovo $2\pi$.
2. $G^*(dx \wedge dy) = r \, dr \wedge dt$ con $r > 0$, quindi $G$ conserva l'orientamento. La sua immagine esclude il raggio $t = 0$, un insieme di misura nulla. Quindi $\int \omega = \int_0^{2\pi} \int_0^1 r \, dr \, dt = \pi$.
3. Con supporto compatto, solo un numero finito di termini dell'@eq:stk-integral-sum non è $0$, e ognuno è un integrale di una funzione limitata su un insieme limitato. Per $\omega = dx$ su $\mathbb{R}$ e una partizione dell'unità $\{\rho_k\}_{k \in \mathbb{Z}}$ con $\operatorname{supp} \rho_k \subseteq (k - 1, k + 1)$, ogni $\int \rho_k \, dx$ è positivo, e la somma ha infiniti termini di questo tipo.
:::

::: answer chk:stk-stokes
1. Qui $d\omega = \cos t \, dt$, con $\int_0^{2\pi} \cos t \, dt = 0$. Il bordo è $\{2\pi\}$ con segno $+1$ e $\{0\}$ con segno $-1$, quindi il secondo membro è $\sin 2\pi - \sin 0 = 0$.
2. $d\omega = -dy \wedge dx = dx \wedge dy$, quindi il primo membro è l'area $\pi$. Per la @prop:stk-boundary-sphere la circonferenza è percorsa in senso antiorario, e $c^*\omega = \sin^2 t \, dt$, con integrale $\pi$.
3. Sì. La circonferenza è compatta senza bordo, e $\int_{S^1} (x \, dy - y \, dx) = 2\pi \ne 0$, quindi la forma non è esatta.
:::

::: answer chk:stk-classical
1. $\operatorname{div} \mathbf{F} = 3$, quindi il flusso è $3 \cdot \frac{4}{3}\pi = 4\pi$.
2. In $(1, 0, h)$ la normale è $e_1$, e il vettore esterno della superficie laterale sul suo bordo superiore è $e_3$. La tangente positiva $v$ soddisfa $\det(e_1, e_3, v) > 0$, quindi $v = -e_2$. Questo è in senso orario visto dall'alto.
3. La forma soddisfa $d\big(\frac12(x \, dy - y \, dx)\big) = dx \wedge dy$, e $\frac12 \int_{S^1} (x \, dy - y \, dx) = \frac12 \cdot 2\pi = \pi$.
:::

::: answer chk:stk-riemannian
1. $\det g = \cosh^2 u$, quindi $dV_g = \cosh u \, du \wedge dv$.
2. Con $\sqrt{g} = \sin\varphi$ e $g^{\varphi\varphi} = 1$, $\Delta f = \frac{1}{\sin\varphi} \partial_\varphi(\sin\varphi \cdot (-\sin\varphi)) = -2\cos\varphi$. Questo è $\Delta z = -2z$, come nell'@ex:stk-cap.
3. Per il @thm:stk-divergence con $\partial M = \varnothing$. Inoltre, $(\operatorname{div} X) \, dV_g = \mathcal{L}_X dV_g = d(i_X dV_g)$ per la formula di Cartan, che è esatta, quindi si applica la @prop:stk-exact-zero.
:::

## Esercizi

::: solution exr:stk-circle-xdy
La carta $c$ dà $\int_0^{2\pi} \cos^2 t \, dt = \pi$. La seconda carta è positiva ed esclude un punto, quindi si applica il @lem:stk-null-sets, e il pullback è $2\cos^2 2t \, dt$, con $\int_0^{\pi} 2\cos^2 2t \, dt = \pi$. Per la @prop:stk-green con $P = 0$ e $Q = x$, l'integrale è l'area $\pi$ del disco.
:::

::: solution exr:stk-annulus
1. In $(2, 0)$ il vettore esterno è $e_1$, e $(e_1, v)$ è positiva per $v = e_2$. In $(1, 0)$ il vettore esterno è $-e_1$, e $(-e_1, v)$ è positiva per $v = -e_2$. Quindi la circonferenza esterna è percorsa in senso antiorario e quella interna in senso orario.
2. $d(x \, dy) = dx \wedge dy$, quindi il primo membro è $4\pi - \pi = 3\pi$. La circonferenza esterna dà $\int_0^{2\pi} 4\cos^2 t \, dt = 4\pi$, e quella interna in senso orario dà $-\pi$. La somma è $3\pi$.
:::

::: solution exr:stk-rp1
Per $n = 1$, che è dispari, la @prop:stk-projective dà l'orientabilità. Per il secondo modo, $t \mapsto t + \pi$ trasforma $(\cos t, \sin t)$ nel suo opposto e lascia fisso $(\cos 2t, \sin 2t)$, quindi l'applicazione è ben definita. È iniettiva e suriettiva. Nella carta $t \in (\alpha, \alpha + \pi)$ di $\mathbb{R}P^1$ e in una carta angolare di $S^1$ è $t \mapsto 2t$, un diffeomorfismo locale. Quindi $\mathbb{R}P^1$ è diffeomorfo a $S^1$, che è orientabile.
:::

::: solution exr:stk-preserving
L'applicazione antipodale di $S^1$ è la rotazione di $\pi$, che conserva l'orientamento. La riflessione di $S^2$ lo inverte (@sec:stk-volume-forms, verifica 3). Lo scambio di $T^2$ ha matrice jacobiana $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ nelle carte angolari, con determinante $-1$, quindi inverte l'orientamento. L'ultima applicazione ha matrice $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$, con determinante $1$, quindi lo conserva.
:::

::: solution exr:stk-rp2-mobius
1. Un punto $[p]$ non sta in $C$ esattamente quando $z^2 < 1/2$ per $p = (x, y, z) \in S^2$, cioè quando $p$ e $-p$ appartengono alla fascia $|z| < 1/\sqrt{2}$.
2. Sia $z(v) = \tanh(v)/\sqrt{2}$ e $\Psi(t, v) = \big(\sqrt{1 - z^2} \cos\frac{t}{2}, \sqrt{1 - z^2} \sin\frac{t}{2}, z\big)$. Allora $\Psi(t + 2\pi, -v) = -\Psi(t, v)$, quindi $\pi \circ \Psi$ dà un'applicazione $E_1 \to \mathbb{R}P^2 \setminus C$. È suriettiva. Due punti di $\mathbb{R}^2$ hanno la stessa immagine esattamente quando differiscono per una potenza di $(t, v) \mapsto (t + 2\pi, -v)$, quindi l'applicazione è iniettiva. È un diffeomorfismo locale, poiché $\Psi$ è un'immersione nella fascia e $\pi$ è un diffeomorfismo locale.
3. Un sottoinsieme aperto di una varietà orientabile è orientabile, con l'orientamento ristretto. Per la parte 2 e la @prop:stk-mobius, $\mathbb{R}P^2 \setminus C$ non è orientabile, quindi nemmeno $\mathbb{R}P^2$ lo è.
:::

::: solution exr:stk-sphere-radius
1. In $p \in S_r$ la normale esterna unitaria è $p / r$, e $\Phi_p(v, w) = \det(p, v, w) = r \det(p/r, v, w)$, che è $r$ volte la forma d'area.
2. $d\Phi = 3 \, dx \wedge dy \wedge dz$, quindi per la @prop:stk-gauss l'area è $\frac{1}{r} \cdot 3 \cdot \frac{4}{3}\pi r^3 = 4\pi r^2$. Nella carta sferica la forma d'area è $r^2 \sin\varphi \, d\varphi \wedge d\theta$, con lo stesso integrale.
3. Per la parte 2 l'integrale è $r \cdot 4\pi r^2 / r^3 = 4\pi$. La forma $\eta = \Phi / |x|^3$ su $\mathbb{R}^3 \setminus \{0\}$ ristretta a $S_r$ è $\Phi / r^3$. Con $f = |x|^{-3}$, $d(f\Phi) = (x \cdot \nabla f + 3f) \, dx \wedge dy \wedge dz = 0$, poiché $f$ è omogenea di grado $-3$. Il bordo della regione è $S_{r_2}$ con l'orientamento esterno e $S_{r_1}$ con quello interno. Quindi il @thm:stk-stokes dà $0 = \int_{S_{r_2}} \eta - \int_{S_{r_1}} \eta$.
:::

::: solution exr:stk-torus-angles
1. La carta $\psi$ su $(0, 2\pi)^2$ esclude due circonferenze, un insieme di misura nulla. Un calcolo dà $\psi_u \times \psi_v = r(R + r\cos v)(\cos u \cos v, \sin u \cos v, \sin v)$, un multiplo positivo di $N$, quindi $\psi$ è positiva. Per il @lem:stk-null-sets, $\int_T du \wedge dv = 4\pi^2$.
2. $\mu(\psi_u, \psi_v) = \det(N, \psi_u, \psi_v) = |\psi_u \times \psi_v|$, quindi $\mu = r(R + r\cos v) \, du \wedge dv$. Allora $\int_T z^2 \mu = \int_0^{2\pi} \int_0^{2\pi} r^3 \sin^2 v \, (R + r\cos v) \, du \, dv = 2\pi^2 R r^3$, poiché $\int_0^{2\pi} \sin^2 v \cos v \, dv = 0$.
3. Se $du \wedge dv = d\eta$, allora la @prop:stk-exact-zero dà $\int_T du \wedge dv = 0$, e questo contraddice la parte 1.
:::

::: solution exr:stk-green-area
1. Con $(a\cos t, b\sin t)$, $x \, dy - y \, dx = ab \, dt$, quindi l'area è $\frac12 \cdot 2\pi ab = \pi ab$.
2. In coordinate polari $x \, dy - y \, dx = r^2 \, dt$, quindi l'area è $\frac12 \int_0^{2\pi} (1 + \cos t)^2 \, dt = \frac12 (2\pi + \pi) = \frac{3\pi}{2}$. Togli il disco di raggio $\epsilon$ nella cuspide. Il resto $D_\epsilon$ ha un bordo con due angoli, e la formula di Green vale su di esso, come nell'@exr:stk-square-corners. Per $\epsilon \to 0$ l'area di $D_\epsilon$ tende all'area di $D$, e l'integrale sull'arco piccolo è al più $\frac12 \epsilon^2 \cdot 2\pi$, che tende a $0$.
:::

::: solution exr:stk-s3-volume
1. $\psi_\eta = (-\sin\eta \cos a, -\sin\eta \sin a, \cos\eta \cos b, \cos\eta \sin b)$, $\psi_a = \cos\eta \, (-\sin a, \cos a, 0, 0)$ e $\psi_b = \sin\eta \, (0, 0, -\sin b, \cos b)$. I loro prodotti scalari sono $0$, e le loro lunghezze sono $1$, $\cos\eta$ e $\sin\eta$. Quindi $\sqrt{\det g} = \cos\eta \sin\eta$.
2. Per il @lem:stk-null-sets, $\operatorname{Vol}(S^3) = (2\pi)^2 \int_0^{\pi/2} \cos\eta \sin\eta \, d\eta = 4\pi^2 \cdot \frac12 = 2\pi^2$.
:::

::: solution exr:stk-green-sphere
1. $\int_{S^2} z^2 \, dA = \int_0^{2\pi} \int_0^{\pi} \cos^2\varphi \sin\varphi \, d\varphi \, d\theta = 2\pi \cdot \frac{2}{3} = \frac{4\pi}{3}$.
2. Con $f = h = z$ e senza bordo, l'@eq:stk-green-first dà $\int_{S^2} |\operatorname{grad} z|^2 \, dA = -\int_{S^2} z \, \Delta z \, dA = 2 \int_{S^2} z^2 \, dA = \frac{8\pi}{3}$. Inoltre $|\operatorname{grad} z|^2 = 1 - z^2$, e $\int_{S^2} (1 - z^2) \, dA = 4\pi - \frac{4\pi}{3} = \frac{8\pi}{3}$.
:::

::: solution exr:stk-square-corners
1. I vettori esterni sono $-e_2$, $e_1$, $e_2$ e $-e_1$ sui lati inferiore, destro, superiore e sinistro. Quindi il lato inferiore è percorso verso destra, quello destro verso l'alto, quello superiore verso sinistra e quello sinistro verso il basso: il bordo è percorso in senso antiorario.
2. $d\omega = (\partial_x R - \partial_y P) \, dx \wedge dy$. Per Fubini e il teorema fondamentale del calcolo integrale, $\int_Q \partial_x R = \int_0^1 (R(1, y) - R(0, y)) \, dy$, che è l'integrale di $R \, dy$ sul lato destro più quello sinistro, percorso verso il basso. La forma $R \, dy$ è $0$ sui lati orizzontali. Allo stesso modo $-\int_Q \partial_y P = \int_0^1 P(x, 0) \, dx - \int_0^1 P(x, 1) \, dx$, l'integrale di $P \, dx$ sul lato inferiore e su quello superiore, percorsi verso sinistra.
3. Scrivi $\omega = \sum_i f_i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$, quindi $d\omega = \sum_i (-1)^{i - 1} \partial_i f_i \, dx^1 \wedge \dots \wedge dx^n$. Sulle facce $x^i = 0$ e $x^i = 1$ solo il termine $f_i$ non è $0$. Il vettore esterno $\pm e_i$ passa davanti a $i - 1$ vettori, quindi queste facce hanno i segni $(-1)^i$ e $(-1)^{i - 1}$ nelle coordinate $x^j$, $j \ne i$. Fubini in $x^i$ dà $\int (-1)^{i-1} \partial_i f_i = (-1)^{i-1} \int (f_i|_{x^i = 1} - f_i|_{x^i = 0})$, che è la somma sulle due facce.
:::

::: solution exr:stk-lie-orientable
1. $L_g$ è un diffeomorfismo con inversa $L_{g^{-1}}$, quindi $d(L_g)_e$ è un isomorfismo, e $E_i(g) = d(L_g)_e E_i(e)$ è una base.
2. In una carta le componenti dei campi lisci $E_1, \dots, E_n$ formano una matrice liscia invertibile in ogni punto. Le righe della sua inversa danno le $1$-forme lisce $\theta^i$ con $\theta^i(E_j) = \delta^i_j$. Allora $\mu = \theta^1 \wedge \dots \wedge \theta^n$ soddisfa $\mu(E_1, \dots, E_n) = 1$, quindi è una forma di volume, e $G$ è orientabile per il @thm:stk-volume-form-orientable.
3. $SO(3)$ è un gruppo di Lie, quindi è orientabile. Il @thm:smf-so3 e la @prop:smf-so3-ball lo identificano con $\mathbb{R}P^3$, che è orientabile per la @prop:stk-projective poiché $3$ è dispari.
:::

::: solution exr:stk-klein-cover
1. Un calcolo dà $a b a^{-1} = b^{-1}$, quindi ogni elemento del gruppo è $(t, v) \mapsto (t + 2\pi k, (-1)^k v + 2\pi l)$, con determinante jacobiano $(-1)^k$. Associare all'elemento il segno $(-1)^k$ è un omomorfismo su $\{\pm 1\}$. Il suo nucleo, gli elementi con $k$ pari, ha indice $2$, ed è generato da $a^2(t, v) = (t + 4\pi, v)$ e $b$.
2. Il nucleo è il gruppo delle traslazioni per $4\pi\mathbb{Z} \times 2\pi\mathbb{Z}$, quindi il quoziente è un toro. Manda il suo punto $[t, v]$ in $([t, v]_K, o)$, dove $o$ è l'immagine dell'orientamento standard di $\mathbb{R}^2$. Il nucleo conserva questo orientamento, quindi l'applicazione è ben definita. L'elemento $a$ lo inverte, quindi le due controimmagini $[t, v]$ e $[t + 2\pi, -v]$ vanno nei due orientamenti distinti, e l'applicazione è iniettiva e suriettiva. Nelle carte è l'identità, come nell'@ex:stk-projective-cover.
3. Sì. Supponi che $\widetilde{M}$ abbia una componente $U$. Su un dominio di carta $V$ connesso, ognuno dei due insiemi $V^\pm$ è connesso, quindi sta in $U$ o lo esclude. Quindi il numero di punti di $\pi^{-1}(p) \cap U$ è localmente costante, e costante su $M$. Se è $2$, allora $U = \widetilde{M}$. Se è $1$, allora $p \mapsto$ l'orientamento del punto di $U$ sopra $p$ è un orientamento continuo di $M$, che non esiste.
:::

::: solution exr:stk-outward-normal
1. Per il teorema di separazione, $p$ è un punto di bordo di tutte e due le componenti. Nel cilindro $C$ in $p$, i punti sopra e sotto il grafico formano due insiemi connessi, e ogni componente incontra uno dei due. Quindi i due insiemi stanno in componenti diverse, ed esattamente una delle due normali unitarie punta nella componente non limitata.
2. In $C$, supponi che l'insieme sopra il grafico stia nella componente non limitata. Per $q \in M \cap C$, la normale $(-\nabla h, 1) / \sqrt{1 + |\nabla h|^2}$ punta sopra il grafico, quindi è $N(q)$. Questa normale è continua in $q$.
3. La dimostrazione del @thm:stk-jordan-brouwer parte dal campo normale del @thm:stk-compact-hypersurface, quindi questa dimostrazione è circolare. Per spezzare il cerchio, dimostra il teorema di separazione senza un campo normale. Le componenti sono almeno due, poiché $W(p + s\nu) \ne W(p - s\nu)$ per la parte 3 del @lem:stk-crossing. Sono al più due, poiché l'insieme dei punti $q \in M$ le cui due lati locali stanno nelle componenti dei due lati locali in $p$ è aperto e chiuso in $M$. Questa strada usa la parte 3 del lemma, come fa la dimostrazione di Samelson.
:::

::: solution exr:stk-katz1979
1. La domanda 8 chiede di dimostrare che $\iint_S (\operatorname{curl} \mathbf{F}) \cdot \mathbf{N} \, dA = \int_{\partial S} \mathbf{F} \cdot \mathbf{T} \, ds$, per un campo $\mathbf{F} = (X, Y, Z)$, una superficie limitata $S$ con la normale $\mathbf{N}$, e il suo bordo. Nel linguaggio della @prop:stk-classical-stokes, questo è $\int_S d\omega_{\mathbf{F}} = \int_{\partial S} \omega_{\mathbf{F}}$.
2. Gli enunciati classici lasciano implicito che la superficie sia a due lati e compatta, che la superficie e il suo bordo siano lisci, e come la direzione del bordo si accorda con la normale. Il @thm:stk-stokes richiede una varietà orientata con bordo e una forma a supporto compatto, e la @def:stk-boundary-orientation fissa la direzione: il vettore esterno viene per primo.
3. Per $\mathbf{F} = (P, Q, R)$ la formula di Ostrogradsky è $\iiint_D \operatorname{div} \mathbf{F} \, dV = \iint_{\partial D} (P \cos\lambda + Q \cos\mu + R \cos\nu) \, dA$, dove $\cos\lambda$, $\cos\mu$ e $\cos\nu$ sono le componenti di $\mathbf{N}$. Per il @lem:stk-dictionary il secondo membro è $\int_{\partial D} \Phi_{\mathbf{F}}$, e il primo è $\int_D d\Phi_{\mathbf{F}}$.
:::

::: solution exr:stk-samelson1969
1. La compattezza dà la costante $s_0$ uniforme della parte 2 del @lem:stk-crossing, per mezzo di una sottosuccessione convergente. Se $M$ è un sottoinsieme chiuso, lo stesso ragionamento su $M \cap \bar B_k$ dà una costante $s_k > 0$ che funziona per i punti di $M$ nella palla $B_k$ di raggio $k$. Una funzione continua $s_0(p) \le s_{k+1}$ su $M \cap \bar B_k$, costruita con una partizione dell'unità, sostituisce $s_0$. Anche il conteggio $W$ usa la compattezza, poiché $\deg_2 u_x$ richiede $M$ compatta. Per $M$ chiusa, sostituiscilo con la parità degli attraversamenti di un cammino da un punto fisso, che è invariante per omotopie che fissano gli estremi.
2. Il nastro aperto è l'immagine di $|v| < 1/2$ con l'@eq:surf-mobius. I punti $\mathbf{r}(u, v)$ con $v \to 1/2$ convergono a punti del bordo, che non stanno nel nastro aperto. Quindi non è chiuso.
3. $\mathbb{R}P^2$ è compatta, quindi la sua immagine è compatta e chiusa. Se l'immagine fosse una sottovarietà regolare, sarebbe un'ipersuperficie compatta senza bordo, orientabile per il @thm:stk-compact-hypersurface. Un diffeomorfismo trasporta l'orientamento, e questo contraddice la @prop:stk-projective.
:::

::: solution exr:stk-compute
1. $\operatorname{div} \mathbf{F} = 3x^2$, e $\iiint_{|x| \le 1} 3x^2 \, dV = \int_0^1 r^2 \cdot 4\pi r^2 \, dr = \frac{4\pi}{5}$. `SphereIntegral` fornisce questo valore entro l'errore di arrotondamento, come verifica `TestSphereExact`.
2. Per $20$ campi casuali di grado al più $4$ (seme $1$), con $8$ sottointervalli di $12$ nodi, la differenza massima è circa $1.5 \times 10^{-14}$. Le funzioni integrande nelle carte sono lisce, quindi l'errore della regola di Gauss-Legendre diminuisce rapidamente con il numero di nodi.
3. La carta angolare è positiva e la superficie si trova all'esterno del disco rimosso nella carta. Quindi il vettore uscente sulla circonferenza punta verso il disco e la circonferenza è percorsa in senso orario, come la circonferenza interna dell'@exr:stk-annulus. Quindi il codice prende l'opposto dell'integrale antiorario. La somma dei due lati sul buco e sul suo complementare è $\int_T d\omega = 0$.
4. L'errore è $-7.2$ con $1$ sottointervallo di $2$ nodi, $-1.8 \times 10^{-3}$ con $4$ nodi e $-6.6 \times 10^{-8}$ con $6$ nodi. Con $2$ sottointervalli di $6$ nodi resta vicino a $-7.6 \times 10^{-9}$ ($3.4 \times 10^{-11}$ relativo), l'errore delle differenze finite in `SO3Density`. `TestSO3` verifica la densità in un solo punto e il volume a $10^{-8}$.
:::

::: solution exr:stk-lean
```lean
example (f f' : ℝ → ℝ) (a b : ℝ) (hf : ∀ x ∈ Set.uIcc a b, HasDerivAt f (f' x) x)
    (hint : IntervalIntegrable f' MeasureTheory.volume a b) :
    ∫ x in a..b, f' x = f b - f a := by
  exact intervalIntegral.integral_eq_sub_of_hasDerivAt hf hint
```
Il file è stato verificato rispetto a Mathlib.
:::
