---
title: Geometrie di Cayley-Klein
source: content/G2-classical-geometry/12-erlangen/04-erl-cayley-klein.md
source_hash: "fc7ccdda"
translator: agent
reviewed_by: ""
---

Nel Capitolo 10 la proiezione centrale $\kappa(x) = (x_1 / x_3, x_2 / x_3)$ mandava $\mathbf{H}^2$ sul disco unitario aperto e le sue rette sulle corde (@sec:hyb-parallels). Ora leggiamo questa figura dentro $\mathbb{RP}^2$, con una distanza costruita da un birapporto. Cayley trovò questa distanza nel 1859 [@cayley1859] e Klein vide nel 1871 che dà il piano iperbolico [@klein1871].

In tutto il capitolo, $\langle x, y \rangle = x_1 y_1 + x_2 y_2 - x_3 y_3$ è la forma di Lorentz e $J = \operatorname{diag}(1, 1, -1)$ è la sua matrice. La conica $C = \{[x] : \langle x, x \rangle = 0\}$ della @def:pmap-projective-conic è la circonferenza unitaria della carta $z \ne 0$. Non ha punti sulla retta $z = 0$, poiché $x_3 = 0$ e $x_1^2 + x_2^2 = 0$ danno $x = 0$.

::: definition def:erl-klein-model (Modello di Klein)
Il **modello di Klein** del piano iperbolico è il disco unitario aperto $D = \{[x] \in \mathbb{RP}^2 : \langle x, x \rangle < 0\}$, che è $\{u \in \mathbb{R}^2 : |u| < 1\}$ nella carta. Le sue rette sono le corde, gli insiemi non vuoti $D \cap \ell$ per le rette $\ell$ di $\mathbb{RP}^2$. I suoi moti sono le trasformazioni proiettive di $\mathbb{RP}^2$ che mandano $C$ su sé stessa.
:::

::: lean def:erl-klein-model
:::

Una retta per un punto $P$ di $D$ incontra la circonferenza $C$ esattamente in due punti, i suoi estremi. La distanza di due punti usa i due estremi della loro corda, come nella @fig:erl-klein-model.

::: definition def:erl-cayley-klein-distance (Distanza di Cayley-Klein) {lean="none: the definition uses the cross ratio of four points of a line in the projective plane, which this library has not defined yet"}
Siano $P \ne Q$ punti di $D$ e siano $A$ e $B$ i due punti in cui la retta $PQ$ incontra $C$. La **distanza di Cayley-Klein** di $P$ e $Q$ è
$$d_K(P, Q) = \tfrac12 \left| \log (A, B; P, Q) \right|,$$
e $d_K(P, P) = 0$.
:::

Scambiare $A$ e $B$ inverte il birapporto (@thm:pmap-six-values), il che cambia solo il segno del logaritmo, quindi $d_K$ non dipende dai nomi degli estremi. Se $A, P, Q, B$ stanno in questo ordine con le coordinate $a < p < q < b$ lungo la retta, allora per il @lem:pmap-cross-ratio-coordinates
$$(A, B; P, Q) = \frac{(p - a)(b - q)}{(b - p)(q - a)},$$
un numero compreso tra $0$ e $1$. Quando $Q$ si avvicina a $B$, il fattore $b - q$ tende a $0$ e la distanza cresce senza limite.

::: figure fig:erl-klein-model {fig=g2-erl-klein-model width=0.55}
Il modello di Klein. La corda per $P = (-0.2, 0.1)$ e $Q = (0.5, 0.3)$ ha estremi in $A$ e $B$ sulla circonferenza $C$. Il birapporto $(A, B; P, Q)$ vale $0.196$, quindi $d_K(P, Q) = \tfrac12 \left| \log 0.196 \right| = 0.815$.
:::

::: theorem thm:erl-klein-distance (La distanza di Klein è la distanza iperbolica) {lean="none: the statement uses the Cayley-Klein distance, which this library has not defined yet"}
Per ogni $x$ e $y$ in $\mathbf{H}^2$ vale $d(x, y) = d_K(\kappa(x), \kappa(y))$.
:::

::: proof
Il punto $\kappa(x)$ è il punto $[x]$ di $\mathbb{RP}^2$ nella carta. Quindi per $A$ in $\mathrm{O}^+(2,1)$ si ha $\kappa(A x) = f_A(\kappa(x))$, dove $f_A$ è la trasformazione proiettiva di $A$. Poiché $\langle A x, A x \rangle = \langle x, x \rangle$, $f_A$ manda $C$ su $C$. Quindi manda la retta per $\kappa(x)$ e $\kappa(y)$ e i suoi due estremi nella retta per $\kappa(A x)$ e $\kappa(A y)$ e i suoi due estremi. Per il @thm:pmap-cross-ratio-invariant,
$$d_K(\kappa(A x), \kappa(A y)) = d_K(\kappa(x), \kappa(y)).$$
Anche il primo membro $d(x, y)$ è invariato. Per il punto 1 della @prop:erl-invariants-pairs possiamo quindi supporre $x = e_3$ e $y = (\sinh t, 0, \cosh t)$ con $t = d(x, y) > 0$. Allora $\kappa(x) = (0, 0)$ e $\kappa(y) = (\tanh t, 0)$. La corda è il primo asse, con estremi di coordinate $a = -1$ e $b = 1$, e
$$(A, B; P, Q) = \frac{(0 + 1)(1 - \tanh t)}{(1 - 0)(\tanh t + 1)} = \frac{\cosh t - \sinh t}{\cosh t + \sinh t} = e^{-2t}.$$
Quindi $d_K(\kappa(x), \kappa(y)) = \tfrac12 \cdot 2t = t$.
:::

Dal punto base la formula dà $d_K(0, u) = \operatorname{artanh} |u|$. Quindi il punto $(\tfrac12, 0)$ si trova alla distanza $\operatorname{artanh} \tfrac12 = \tfrac12 \log 3 \approx 0.549$ dal centro.

::: theorem thm:erl-klein-isometric (Il modello di Klein è il piano iperbolico) {lean="none: the statement uses the Cayley-Klein distance, which this library has not defined yet"}
1. L'applicazione $\kappa$ è una biiezione da $\mathbf{H}^2$ a $D$. Manda ogni retta di $\mathbf{H}^2$ su una corda, e ogni corda è immagine di una retta.
2. Una trasformazione proiettiva $f$ di $\mathbb{RP}^2$ manda $C$ su sé stessa esattamente quando $f = f_A$ per un qualche $A$ in $\mathrm{O}^+(2,1)$, e allora $A$ è unico.
3. Quindi $\kappa$ è un'isometria da $\mathbf{H}^2$ a $(D, d_K)$, e trasporta le isometrie di $\mathbf{H}^2$ nei moti del modello di Klein.
:::

::: proof
1. L'inversa di $\kappa$ è $u \mapsto (u_1, u_2, 1) / \sqrt{1 - |u|^2}$. La retta $L_n$ con $n$ di tipo spazio (@prop:hyb-line-normal) è l'insieme dei punti con $\langle x, n \rangle = 0$, e va in $D \cap \ell$, dove $\ell$ è la retta dei punti $[x]$ con $n_1 x_1 + n_2 x_2 - n_3 x_3 = 0$. Viceversa sia $\ell$ la retta $\alpha u + \beta v = \gamma$ della carta che incontra $D$. La sua distanza $|\gamma| / \sqrt{\alpha^2 + \beta^2}$ da $0$ è minore di $1$, quindi $n = (\alpha, \beta, \gamma)$ è di tipo spazio e $D \cap \ell = \kappa(L_n)$. La retta $z = 0$ non incontra $D$.
2. Abbiamo visto che ogni $f_A$ con $A$ in $\mathrm{O}(2,1)$ manda $C$ in sé. Viceversa supponiamo che $f = f_M$ mandi $C$ in sé e poniamo $S = M^{\mathsf T} J M$. Allora $x^{\mathsf T} S x = \langle M x, M x \rangle = 0$ per $x = (\cos \theta, \sin \theta, 1)$ e per ogni $\theta$. Con $\cos^2 \theta = (1 + \cos 2\theta)/2$ e $\sin^2 \theta = (1 - \cos 2\theta)/2$ questo diventa
$$\tfrac12 (s_{11} + s_{22}) + s_{33} + \tfrac12 (s_{11} - s_{22}) \cos 2\theta + s_{12} \sin 2\theta + 2 s_{13} \cos \theta + 2 s_{23} \sin \theta = 0.$$
Le funzioni $1$, $\cos \theta$, $\sin \theta$, $\cos 2\theta$ e $\sin 2\theta$ sono linearmente indipendenti, quindi $s_{12} = s_{13} = s_{23} = 0$ e $s_{11} = s_{22} = -s_{33} = \lambda$, cioè $S = \lambda J$. Qui $\lambda \ne 0$ poiché $M$ è invertibile. La forma $S$ è congruente a $J$, quindi per il @thm:form-sylvester ha un quadrato negativo, mentre $\lambda J$ con $\lambda < 0$ ne ha due. Quindi $\lambda > 0$, e $A = \pm M / \sqrt{\lambda}$ soddisfa $A^{\mathsf T} J A = J$ e $f_A = f_M$. Scegliamo il segno in modo che $a_{33} > 0$; allora $A$ sta in $\mathrm{O}^+(2,1)$ per il @lem:hyb-keep-sheet. Se inoltre $f_{A'} = f_A$ con $A'$ in $\mathrm{O}^+(2,1)$, allora $A' = c A$, $c^2 = 1$, e il segno di $a_{33}$ dà $c = 1$.
3. Segue dal @thm:erl-klein-distance, dal punto 2 e dal @thm:hyb-isometries.
:::

Quindi la geometria iperbolica è la geometria del piano proiettivo con una conica fissa, che Cayley chiamò l'assoluto. Le rette sono vere rette nel modello di Klein, ma gli angoli non lo sono: due corde si incontrano con l'angolo vero solo nel centro. Il Capitolo 11 disegna lo stesso piano nel disco di Poincaré, dove gli angoli sono veri ma le rette sono archi. L'applicazione dal modello di Klein al disco di Poincaré è $u \mapsto u / (1 + \sqrt{1 - |u|^2})$, come mostra l'@exr:erl-klein-to-poincare. La @fig:erl-klein-disc confronta le due figure.

::: figure fig:erl-klein-disc {fig=g2-erl-klein-disc width=0.9}
Le stesse tre rette di $\mathbf{H}^2$ per un punto $P$, e una quarta retta che non le incontra, nel modello di Klein (a sinistra) e nel disco di Poincaré del Capitolo 11 (a destra). Nel disco le rette sono archi di circonferenze che incontrano il bordo ad angolo retto. Gli estremi sulla circonferenza di bordo sono gli stessi nelle due figure.
:::

## Il piano ellittico e il piano euclideo

La costruzione di Cayley funziona anche con altre coniche. La conica $x_1^2 + x_2^2 + x_3^2 = 0$ non ha punti reali, ma ogni retta reale la incontra in due punti complessi. Il birapporto è allora un numero complesso e il suo argomento dà la distanza del piano ellittico (@def:sph-elliptic-plane).

::: proposition prop:erl-elliptic-cayley-klein (La distanza ellittica come birapporto) {lean="none: the statement uses the cross ratio of complex points, which this library has not defined yet"}
Siano $P = [x]$ e $Q = [y]$ punti distinti di $\mathbb{RP}^2$, alla distanza ellittica $\theta = \arccos \left( |x \cdot y| / (|x|\,|y|) \right)$. La retta $PQ$ incontra la conica $x_1^2 + x_2^2 + x_3^2 = 0$ in due punti complessi $A$ e $B$, e $(A, B; P, Q) = e^{\pm 2 i \theta}$. Quindi $\theta = \tfrac12 \left| \arg (A, B; P, Q) \right|$, con l'argomento in $(-\pi, \pi]$.
:::

::: proof
Scaliamo $x$ e $y$ a versori con $x \cdot y \ge 0$, e siano $e = x$ e $f$ una base ortonormale del loro sottospazio generato con $y = \cos \theta \, e + \sin \theta \, f$, dove $0 < \theta \le \pi/2$. I punti della retta su $\mathbb{C}$ sono $[e + w f]$ per $w$ in $\mathbb{C}$, e $[f]$. Allora $P$ ha coordinata $w = 0$, e $Q$ ha $w = \tan \theta$, oppure $\infty$ se $\theta = \pi/2$. Il punto $[e + w f]$ sta sulla conica quando $(e + w f) \cdot (e + w f) = 1 + w^2 = 0$, cioè $w = \pm i$, mentre $[f]$ non ci sta. Con $a = i$ e $b = -i$, il @lem:pmap-cross-ratio-coordinates, che vale su ogni campo, dà
$$(A, B; P, Q) = \frac{(0 - i)(\tan \theta + i)}{(0 + i)(\tan \theta - i)} = -\frac{\sin \theta + i \cos \theta}{\sin \theta - i \cos \theta} = -\frac{i e^{-i\theta}}{-i e^{i\theta}} = e^{-2 i \theta}.$$
Per $\theta = \pi/2$ i fattori con $\infty$ si eliminano e il valore è $(0 - i)/(0 + i) = -1 = e^{-i\pi}$. Scambiando $A$ e $B$ si ottiene $e^{2 i \theta}$.
:::

Cayley scrisse i due casi con una sola formula. La distanza è una costante per il logaritmo di un birapporto con l'assoluto, con fattore $\tfrac12$ per il piano iperbolico e $\tfrac{1}{2i}$ per il piano ellittico. Il piano euclideo entra nello schema come limite, quando l'assoluto si allontana all'infinito.

::: proposition prop:erl-euclidean-limit (Il piano euclideo come limite) {lean="none: this library has not stated it yet"}
Per $R > 0$ sia $d_R(P, Q) = \tfrac{R}{2} \left| \log (A, B; P, Q) \right|$, dove $A$ e $B$ sono gli estremi della corda $PQ$ sulla circonferenza $|u| = R$. Per punti fissi $P$ e $Q$ di $\mathbb{R}^2$, $d_R(P, Q) \to |PQ|$ per $R \to \infty$.
:::

::: proof
Sia $R > c = \max(|P|, |Q|)$ e usiamo sulla retta una coordinata che misura la lunghezza, con $a < p < q < b$ e $\delta = q - p = |PQ|$. Allora
$$-\log (A, B; P, Q) = \log \frac{q - a}{p - a} + \log \frac{b - p}{b - q} = \log \Big(1 + \frac{\delta}{p - a}\Big) + \log \Big(1 + \frac{\delta}{b - q}\Big).$$
Qui $p - a = |PA|$ e $b - q = |QB|$ stanno tra $R - c$ e $R + c$, poiché $A$ e $B$ stanno sulla circonferenza di raggio $R$. Quindi $R / (p - a) \to 1$, e poiché $\log(1 + s) / s \to 1$ per $s \to 0$, il primo termine moltiplicato per $R/2$ tende a $\delta / 2$. Lo stesso vale per il secondo termine, e la somma tende a $\delta$.
:::

L'applicazione $u \mapsto u / R$ conserva i birapporti, quindi il disco di raggio $R$ con $d_R$ è il piano iperbolico con tutte le distanze moltiplicate per $R$. Per il @thm:pdh-area-defect l'area di un triangolo di $\mathbf{H}^2$ è il suo difetto, quindi nel piano così ingrandito un triangolo ha somma degli angoli $\pi - \text{area} / R^2$. Al crescere di $R$ i difetti tendono a $0$ e la geometria di una regione fissa tende a quella euclidea. Allo stesso modo la sfera di raggio $R$ tende al piano.

::: check chk:erl-cayley-klein
1. Calcola $d_K(0, (0.6, 0))$ nel modello di Klein.
2. L'applicazione $u \mapsto -u$ del disco è un moto del modello di Klein? Quale matrice di $\mathrm{O}^+(2,1)$ la dà?
3. Trova la distanza ellittica di $[1 : 0 : 0]$ e $[1 : 1 : 0]$, e il birapporto della @prop:erl-elliptic-cayley-klein.
:::
