---
title: Soluzioni
source: content/G8-riemannian-geometry/01-riemannian-metrics/solutions.md
source_hash: "145eeb43"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rmet-opening
1. La velocità è $1$, quindi la lunghezza è $2\pi$.
2. È piatta: nelle coordinate $(\theta, z)$ la sua metrica è $d\theta^2 + dz^2$. Non è limitata, quindi non ha un punto più lontano dall'origine.
:::

::: answer chk:rmet-frames
1. È $(dx + x \, dy)^2 + dy^2$. Quindi $\omega^1 = dx + x \, dy$, $\omega^2 = dy$ è un coriferimento ortonormale, e il suo riferimento è $E_1 = \partial_x$, $E_2 = \partial_y - x \, \partial_x$.
2. $\nabla x = e^{-2x} \partial_x$, quindi $|\nabla x| = e^{x} e^{-2x} = e^{-x}$.
:::

::: answer chk:rmet-warped
1. Sì. La funzione $\tanh$ è dispari e liscia, con derivata $1$ in $0$.
2. No. Per $r > 0$ la funzione è $r + r^2$. Un'estensione dispari sarebbe $r - r^2$ per $r < 0$, e la sua derivata seconda salta da $-2$ a $2$ in $0$.
3. $2\pi \sin \frac{\pi}{6} = \pi$.
:::

::: answer chk:rmet-submersions
1. Il sollevamento orizzontale di $\partial_t$ è $(\frac12, \frac12)$, con quadrato $\frac12$. Quindi $c = \frac12$.
2. $2\pi$, poiché sono circonferenze massime della sfera unitaria.
3. No. Il sollevamento orizzontale di $\partial_x$ in $(x, y)$ è $\partial_x$, con lunghezza $\frac1y$, che varia lungo la fibra.
:::

::: answer chk:rmet-quotients
1. Sì, i due reticoli sono uguali, poiché $(1, 2) = (1, 0) + (0, 2)$.
2. La base $(1, 1), (1, -1)$ è ridotta, con i numeri $2, 0, 2$. È un toro quadrato con lato $\sqrt2$.
:::

::: answer chk:rmet-hyperbolic
1. $(\tanh \frac12, 0, \dots, 0)$, con $\tanh \frac12 = 0.4621$.
2. $\kappa(0) = -e + 2e = e$.
3. $\int_1^5 \frac{dy}{y} = \ln 5$.
:::

::: answer chk:rmet-symmetry
1. Sì. Usa una rotazione nel primo fattore e una traslazione nel secondo.
2. Lì $R_h = L_h$ per ogni $h$.
3. $\cosh d = 2$, quindi $d = \operatorname{arcosh} 2 = 1.3170$.
:::

::: answer chk:rmet-volume
1. $\frac12 \, \mathrm{vol}(S^3) = \pi^2$.
2. $2\pi \int_0^R \sinh r \, dr = 2\pi(\cosh R - 1)$.
3. $\int_0^1 \int_1^\infty \frac{dy}{y^2} \, dx = 1$.
:::

::: answer chk:rmet-computing
1. Sono $16$: gli $8$ passi per $m = 1$ e gli $8$ passi $(\pm 1, \pm 2)$, $(\pm 2, \pm 1)$.
2. Un cammino nel grafo è una spezzata, una curva liscia a tratti da $p$ a $q$, e la distanza è l'estremo inferiore delle lunghezze di tutte queste curve.
:::

## Esercizi

::: solution exr:rmet-sphere-matrix
Le derivate della parametrizzazione in $\theta$ e $\varphi$ sono ortogonali, con lunghezze $1$ e $\sin\theta$. Quindi $(g_{ij}) = \begin{pmatrix} 1 & 0 \\ 0 & \sin^2\theta \end{pmatrix}$.

Sia $\rho = \cot\frac{\theta}{2}$. Allora $1 + \rho^2 = \sin^{-2}\frac{\theta}{2}$ e $d\rho = -\frac12 \sin^{-2}\frac{\theta}{2} \, d\theta$, quindi $d\theta = -\frac{2 \, d\rho}{1 + \rho^2}$. Inoltre $\sin\theta = 2\sin\frac{\theta}{2}\cos\frac{\theta}{2} = \frac{2\rho}{1 + \rho^2}$. Quindi
$$ g = d\theta^2 + \sin^2\theta \, d\varphi^2 = \frac{4}{(1 + \rho^2)^2} \big( d\rho^2 + \rho^2 d\varphi^2 \big) = \frac{4(du^2 + dv^2)}{(1 + u^2 + v^2)^2} , $$
e la matrice è $\frac{4}{(1 + u^2 + v^2)^2}$ volte la matrice identità.
:::

::: solution exr:rmet-three-circles
La circonferenza $r = 1$ in $dr^2 + f(r)^2 d\theta^2$ ha lunghezza $2\pi f(1)$. In $S^2$ è $2\pi\sin 1 = 5.2871$, in $\mathbb{R}^2$ è $2\pi = 6.2832$, e in $\mathbb{H}^2$ è $2\pi\sinh 1 = 7.3840$.
:::

::: solution exr:rmet-saddle
Le derivate sono $(1, 0, y)$ e $(0, 1, x)$. Quindi $g_{11} = 1 + y^2$, $g_{12} = xy$, $g_{22} = 1 + x^2$. Il determinante è $(1 + y^2)(1 + x^2) - x^2y^2 = 1 + x^2 + y^2$, e la densità è $\sqrt{1 + x^2 + y^2}$.
:::

::: solution exr:rmet-double-sine
La funzione $f(r) = \sin 2r$ è dispari, ma $f'(0) = 2$. Per la @prop:rmet-rotational la metrica non è liscia in $r = 0$. Intorno a $0$, $f(r)$ è vicina a $2r$. Quindi la metrica assomiglia al cono dell'@ex:rmet-cone con $a = 2$, che ha angolo totale $4\pi$: due piani, tagliati lungo una semiretta e incollati a croce.
:::

::: solution exr:rmet-inversion
Come nell'@eq:rmet-inversion, $d\iota_x v = \frac{1}{|x|^2} \big( v - 2\frac{x \cdot v}{|x|^2} x \big)$, e la parentesi è una riflessione di $v$. Quindi $|d\iota_x v| = |x|^{-2} |v|$, che è la tesi. Con $e^{2u} = |x|^{-2}$, cioè $u = -\ln|x|$,
$$ \iota^*(e^{2u}\bar{g}) = |\iota(x)|^{-2} \, \iota^*\bar{g} = |x|^2 |x|^{-4} \bar{g} = |x|^{-2} \bar{g} = e^{2u}\bar{g} . $$
In coordinate polari con $t = \ln r$ questa metrica è $dt^2 + ds^2$, un cilindro, e $\iota$ è $t \mapsto -t$.
:::

::: solution exr:rmet-ball-volume
Per l'@eq:rmet-hyperbolic-polar e l'@eq:rmet-warped-volume il volume è $4\pi \int_0^r \sinh^2 t \, dt$. Poiché $\sinh^2 t = \frac12(\cosh 2t - 1)$, vale $4\pi \big( \frac14 \sinh 2r - \frac12 r \big) = \pi(\sinh 2r - 2r)$. Per la formula di Taylor è $\frac43\pi r^3 + \frac{4}{15}\pi r^5 + \dots$, quindi per $r$ piccolo è leggermente maggiore del volume $\frac43\pi r^3$ della palla euclidea. Per $r = 2$ è $73.167$, mentre la palla euclidea dà $33.510$.
:::

::: solution exr:rmet-lens-volume
L'applicazione $S^3 \to L(p, q)$ è un'isometria locale e un rivestimento a $p$ fogli, quindi $2\pi^2 = \mathrm{vol}(S^3) = p \, \mathrm{vol}(L(p, q))$. Un'isometria conserva il volume (@prop:rmet-density). Quindi gli spazi lenticolari isometrici hanno lo stesso $p$.
:::

::: solution exr:rmet-product-composition
1. Lo spazio verticale in $(x_1, x_2)$ è la somma dei due spazi verticali, quindi lo spazio orizzontale è la somma dei due spazi orizzontali. Il differenziale $d\pi_1 \oplus d\pi_2$ conserva il prodotto scalare su ogni addendo, e gli addendi sono ortogonali.
2. Sia $p \in M$. Il nucleo di $d(\rho \circ \pi)_p$ è formato dai $v$ con $d\pi_p v \in \ker d\rho$. Contiene $\ker d\pi_p$. Quindi un vettore orizzontale $v$ di $\rho \circ \pi$ è orizzontale per $\pi$. Per $w \in \ker d\rho$ con sollevamento orizzontale $\bar{w}$ in $p$, $\bar{w}$ sta nel nucleo di $d(\rho \circ \pi)_p$, quindi $\langle d\pi_p v, w \rangle = \langle v, \bar{w} \rangle = 0$. Quindi $d\pi_p v$ è orizzontale per $\rho$. Quindi $|d\rho \, d\pi_p v| = |d\pi_p v| = |v|$.
:::

::: solution exr:rmet-hopf-volume
Le derivate in $\chi, \alpha, \beta$ sono ortogonali con lunghezze $1$, $\cos\chi$, $\sin\chi$. Quindi $g = d\chi^2 + \cos^2\chi \, d\alpha^2 + \sin^2\chi \, d\beta^2$, e
$$ \mathrm{vol}(S^3) = \int_0^{2\pi} \! \int_0^{2\pi} \! \int_0^{\pi/2} \cos\chi \sin\chi \, d\chi \, d\alpha \, d\beta = 4\pi^2 \cdot \tfrac12 = 2\pi^2 . $$
Le fibre sono le curve lungo cui $\alpha$ e $\beta$ crescono alla stessa velocità, quindi $T = \partial_\alpha + \partial_\beta$ è verticale, e $|T| = 1$. La parte orizzontale di $\partial_\alpha$ è $\partial_\alpha - \cos^2\chi \, T = \sin^2\chi \, \partial_\alpha - \cos^2\chi \, \partial_\beta$, con quadrato $\sin^4\chi\cos^2\chi + \cos^4\chi\sin^2\chi = \sin^2\chi\cos^2\chi$. È il sollevamento orizzontale di $\partial_\delta$, dove $\delta = \alpha - \beta$. Quindi la metrica di $\mathbb{C}P^1$ è $d\chi^2 + \frac14 \sin^2 2\chi \, d\delta^2$, e la sua area è $2\pi \int_0^{\pi/2} \frac12 \sin 2\chi \, d\chi = \pi$. Le fibre hanno lunghezza $2\pi$, e $2\pi \cdot \pi = 2\pi^2$.
:::

::: solution exr:rmet-torus-isometries
Per la dimostrazione della @prop:rmet-flat-tori ogni isometria si solleva a $x \mapsto Ax + c$ con $A \in O(2)$ e $A\Lambda = \Lambda$. Per l'@eq:rmet-lattice-minima e $|a| < |b|$, i vettori non nulli più corti di $\Lambda$ sono $a$ e $-a$. Quindi $Aa = \pm a$. Se serve passando a $-A$ possiamo assumere $Aa = a$. Allora $A$ è l'identità o la riflessione rispetto alla retta di $a$. La riflessione manda $b$ in $\frac{2\langle a, b \rangle}{|a|^2} a - b$. Questo sta in $\Lambda$ solo se $\frac{2\langle a, b \rangle}{|a|^2}$ è un intero, ma sta strettamente tra $0$ e $1$. Quindi $A = \pm 1$.

Se $\langle a, b \rangle = 0$, la riflessione manda $b$ in $-b$. Se $2\langle a, b \rangle = |a|^2$, essa manda $b$ in $a - b$. Se $|a| = |b|$, la riflessione che scambia $a$ e $b$ manda $\Lambda$ in se stessa. In questi casi ci sono altre isometrie. Il gruppo delle matrici $A$ ha almeno $4$ elementi, e ne ha $8$ per il reticolo quadrato e $12$ per quello esagonale.
:::

::: solution exr:rmet-sl2
Supponi che esista, e siano $h = \begin{pmatrix} 2 & 0 \\ 0 & \frac12 \end{pmatrix}$ e $X = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$, un vettore tangente all'elemento neutro, poiché $\det(1 + tX) = 1$. Allora $\operatorname{Ad}(h)X = hXh^{-1} = 4X$. Per l'@eq:rmet-ad-invariant, $|X| = |4X| = 4|X|$, quindi $X = 0$, il che è falso.
:::

::: solution exr:rmet-so3-invariant
Sia $\bar{g}$ la metrica rotonda e $N$ il polo nord. Le rotazioni attorno all'asse per $N$ agiscono su $T_NS^2$ come tutte le rotazioni di questo piano. Quindi $g_N(u, u)$ ha lo stesso valore $c$ per ogni vettore $u$ con $\bar{g}(u, u) = 1$, e $g_N = c \, \bar{g}_N$. Per $p \in S^2$ esiste $A \in SO(3)$ con $AN = p$. È un'isometria per tutte e due le metriche, quindi $g_p = c \, \bar{g}_p$.
:::

::: solution exr:rmet-berger
1. La metrica abbia il valore $B$ nell'elemento neutro $e$. Per $h \in SU(2)$ sia $C_h(x) = hxh^{-1}$ e sia $B'(X, Y) = B(\operatorname{Ad}(h)X, \operatorname{Ad}(h)Y)$. Poiché $C_h \circ L_x = L_{C_h(x)} \circ C_h$, l'applicazione $C_h$ è un'isometria dalla metrica invariante a sinistra di $B'$ a quella di $B$: questo vale in $e$ e le traslazioni a sinistra lo estendono a ogni punto.

Resta da scegliere $h$. Su $T_eSU(2)$ la base $X_1, X_2, X_3$ è ortonormale rispetto a $\frac12 \operatorname{Re} \operatorname{tr}(X^*Y)$. Per il teorema spettrale esiste una seconda base ortonormale $w_1, w_2, w_3$ rispetto a questo prodotto che è ortogonale rispetto a $B$. Dopo un cambio di segno di $w_3$, l'applicazione $X_i \mapsto w_i$ è una rotazione. Per il @thm:lgp-su2-so3 ogni rotazione è $\operatorname{Ad}(h)$ per un opportuno $h$. Per questo $h$, $B'(X_i, X_j) = B(w_i, w_j) = 0$ per $i \ne j$.
2. Sia $k$ la matrice diagonale con elementi $\lambda, \bar{\lambda}$, con $|\lambda| = 1$. Allora $\operatorname{Ad}(k)X_1 = X_1$ e $\operatorname{Ad}(k)$ ruota il piano generato da $X_2$ e $X_3$. Quindi lascia invariata $B$ e $R_k$ è un'isometria, come nella dimostrazione dell'@eq:rmet-ad-invariant. Per l'@eq:lgp-su2, $Ak$ ha prima colonna $(\lambda\alpha, \lambda\beta)$, quindi le fibre di $H$ sono gli insiemi $\{ Ak \}$. Lo spazio verticale in $A$ è generato da $d(L_A)X_1$ e quello orizzontale da $d(L_A)X_2$, $d(L_A)X_3$. Nessuno dei due dipende da $\epsilon$, e nemmeno la metrica sullo spazio orizzontale. Per $\epsilon = 1$ la metrica è quella di $S^3$ e $\frac12 H$ è una submersione riemanniana. Lo è quindi per ogni $\epsilon$. La fibra $t \mapsto A \exp(tX_1)$, $0 \le t \le 2\pi$, ha lunghezza $2\pi\epsilon$.
:::

::: solution exr:rmet-cpn-isotropic
Sia $U \in U(n + 1)$. È un'isometria di $S^{2n+1}$ e manda la circonferenza di $z$ nella circonferenza di $Uz$. Quindi induce una biiezione $[z] \mapsto [Uz]$, liscia per il @cor:sie-characteristic, così come la sua inversa. Manda spazi verticali in spazi verticali, quindi spazi orizzontali in spazi orizzontali, e conserva le loro lunghezze. Quindi è un'isometria di $\mathbb{C}P^n$.

Sia $u$ un versore tangente in $[z]$, e $u'$ uno in $[z']$, con sollevamenti orizzontali $v$ in $z$ e $v'$ in $z'$. Allora $z, v$ sono ortonormali rispetto al prodotto scalare complesso, e allo stesso modo $z', v'$. Estendile a basi ortonormali di $\mathbb{C}^{n+1}$. La matrice $U$ che manda la prima base nella seconda è unitaria, e $Uz = z'$, $Uv = v'$. Quindi l'isometria manda $u$ in $u'$.
:::

::: solution exr:rmet-isothermal
Sia $\omega = E \, dx + (F + iW) \, dy$. Poiché $F^2 + W^2 = EG$, vale $\omega\bar{\omega} = E^2 dx^2 + 2EF \, dx \, dy + EG \, dy^2 = E g$. Cerchiamo una funzione $w$ tale che $dw$ sia un multiplo di $\omega$.

La serie di potenze di $E$, $F$ e $W$ converge per $x, y$ complessi vicini a $0$. Sia $x = X(y, c)$ la soluzione di $\frac{dx}{dy} = -\frac{F + iW}{E}$ con $X(0, c) = c$. È analitica in $(y, c)$, e $\frac{\partial X}{\partial c} = 1$ in $y = 0$. Per il teorema della funzione implicita possiamo risolvere $x = X(y, c)$ rispetto a $c = w(x, y)$, una funzione analitica vicina a $0$ con $w(x, 0) = x$. È costante su ogni soluzione, quindi $-w_x \frac{F + iW}{E} + w_y = 0$. Quindi
$$ dw = w_x \, dx + w_y \, dy = \frac{w_x}{E} \, \omega . $$
Ora siano $x, y$ reali e $w = u + iv$. Allora $du^2 + dv^2 = dw \, d\bar{w} = \frac{|w_x|^2}{E^2} \, \omega\bar{\omega} = \frac{|w_x|^2}{E} \, g$. Poiché $w_x(0, 0) = 1$, il fattore è positivo vicino a $0$. Quindi $du^2 + dv^2$ è definita positiva, $du$ e $dv$ sono indipendenti, e $(u, v)$ sono coordinate vicino a $0$. In esse $g = \lambda(du^2 + dv^2)$ con $\lambda = \frac{E}{|w_x|^2}$.
:::

::: solution exr:rmet-revolution
1. Le derivate di $F$ in $r$ e $\theta$ sono ortogonali, con quadrati $f'^2 + z'^2$ e $f^2$. Quindi $F$ induce $g$ esattamente quando $f'^2 + z'^2 = 1$.
2. Se $z' > 0$, allora $f'^2 = 1 - z'^2 < 1$. Viceversa, sia $|f'| < 1$ su $(0, L)$. Allora $z' = \sqrt{1 - f'^2}$ è liscia e positiva, e $F$ è iniettiva, poiché $z$ cresce. Dobbiamo studiare i centri. Intorno a $r = 0$, $f'$ è pari con $f'(0) = 1$, quindi $1 - f'(r)^2 = r^2\chi(r)$ con $\chi$ liscia e pari (@lem:rmet-even). Poiché $K = -\frac{f''}{f}$, la curvatura al centro è $-f'''(0)$, e $\chi(0) = -f'''(0) = K > 0$. Quindi $z' = r\sqrt{\chi(r)}$ si estende a una funzione dispari liscia, e $z$ a una funzione pari liscia di $r$. La funzione $\rho = f(r)$ è dispari con $f'(0) = 1$, quindi la sua inversa è liscia e dispari vicino a $0$, e $z$ è una funzione pari liscia $\zeta(\rho)$. Per il @lem:rmet-even, la superficie vicino al centro è il grafico $z = \zeta(\sqrt{x^2 + y^2})$ di una funzione liscia. L'altro centro è analogo.
3. Si ha $K \, dV_g = -\frac{f''}{f} f \, dr \, d\theta$, quindi l'integrale è $-2\pi(f'(s) - f'(0)) = 2\pi(1 - f'(s))$. Per la parte 1 esso sta tra $0$ e $4\pi$ per ogni $s$ se esiste un $F$. Prendi $f(r) = \sin r \, (1 + \sin^2 r)$ su $(0, \pi)$. È dispari, $f'(0) = 1$, e $f(\pi - r) = f(r)$, quindi $g$ si chiude in una metrica liscia su $S^2$. Ma $f(r) = r + \frac56 r^3 + \dots$, quindi $f'(r) > 1$ per $r > 0$ piccolo, e non esiste un $F$. Qui $K = -5$ nei centri.
:::

::: solution exr:rmet-grid-error
I risultati sono $1.763802$, $1.763767$ e $1.763746$, con errori $0.001055$, $0.001019$ e $0.000999$. Con $m = 10$ e $200$ passi il risultato è $1.762891$ e l'errore è $0.000144$, minore di un fattore $6.93$.

La grandezza di questo fattore ha una spiegazione. Una direzione in un intervallo di ampiezza $a$ tra due passi vicini comporta un eccesso di al più circa $a^2/8$. La pendenza della geodetica percorre tutti i valori da $1$ a $-1$, quindi la parte dell'arco con direzioni in questo intervallo è dell'ordine di $a$. L'intervallo aggiunge un termine dell'ordine di $a^3$ all'errore. Gli intervalli più ampi sono accanto alle pendenze $0$ e $\pm 1$. La loro ampiezza è circa $1/m$ accanto a $0$ e circa $1/(2m)$ accanto a $\pm 1$. Quindi l'errore è dell'ordine di $1/m^3$, e ci aspettiamo un fattore vicino a $8$ da $m = 5$ a $m = 10$. Anche la griglia aggiunge un errore, e la regola del punto medio ne nasconde una parte. Con pesi esatti il fattore a $200$ passi è solo $2.6$.
:::

::: solution exr:rmet-lean-speed
Per la regola del quoziente le derivate sono $\frac{2(1 - t^2)}{(1 + t^2)^2}$ e $\frac{-4t}{(1 + t^2)^2}$. La somma dei quadrati è $\frac{4(1 - t^2)^2 + 16t^2}{(1 + t^2)^4} = \frac{4(1 + t^2)^2}{(1 + t^2)^4}$, il quadrato di $\frac{2}{1 + t^2}$.

In Lean le prime due parti enunciano le derivate, e la terza è la somma dei quadrati.

```lean
example (t : ℝ) :
    HasDerivAt (fun s : ℝ => 2 * s / (1 + s ^ 2))
      (2 * (1 - t ^ 2) / (1 + t ^ 2) ^ 2) t ∧
    HasDerivAt (fun s : ℝ => (1 - s ^ 2) / (1 + s ^ 2))
      (-4 * t / (1 + t ^ 2) ^ 2) t ∧
    (2 * (1 - t ^ 2) / (1 + t ^ 2) ^ 2) ^ 2
      + (-4 * t / (1 + t ^ 2) ^ 2) ^ 2 = (2 / (1 + t ^ 2)) ^ 2 := by
  have h : 1 + t ^ 2 ≠ 0 := by positivity
  have hsq : HasDerivAt (fun s : ℝ => s ^ 2) (2 * t) t := by
    simpa using hasDerivAt_pow 2 t
  have hlin : HasDerivAt (fun s : ℝ => 2 * s) 2 t := by
    simpa using (hasDerivAt_id t).const_mul 2
  have hd := hsq.const_add 1
  refine ⟨?_, ?_, ?_⟩
  · refine (hlin.div hd h).congr_deriv ?_
    ring
  · refine ((hsq.const_sub 1).div hd h).congr_deriv ?_
    ring
  · field_simp
    ring
```
:::
