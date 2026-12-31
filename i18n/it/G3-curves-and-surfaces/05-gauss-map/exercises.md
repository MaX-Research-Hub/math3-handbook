---
title: Esercizi
source: content/G3-curves-and-surfaces/05-gauss-map/exercises.md
source_hash: "11358ca8"
translator: agent
reviewed_by: ""
---

::: exercise exr:gmap-cylinder {level=1}
Sia $C$ il cilindro $x^2 + y^2 = r^2$ con la normale esterna.

1. Dimostra che la sua applicazione di Gauss è $\mathbf{N}(x, y, z) = (x/r, y/r, 0)$ e che la sua immagine è l'equatore di $S^2$.
2. Calcola $d\mathbf{N}_{\mathbf{p}}$ sui vettori $(-y, x, 0)/r$ e $(0, 0, 1)$ di $T_{\mathbf{p}}C$, e dimostra che ha rango $1$.
3. Calcola le curvature principali e le direzioni principali, e la curvatura normale nella direzione che forma un angolo $\theta$ con il parallelo.
:::

::: exercise exr:gmap-graph {level=1}
Sia $h$ una funzione liscia su un insieme aperto di $\mathbb{R}^2$, e sia $\mathbf{x}(u, v) = (u, v, h(u, v))$ con $w = \sqrt{1 + h_u^2 + h_v^2}$.

1. Dimostra che la normale della carta è $\mathbf{N} = (-h_u, -h_v, 1)/w$ e che $e = h_{uu}/w$, $f = h_{uv}/w$, $g = h_{vv}/w$.
2. Usa l'@eq:gmap-det-trace per dimostrare che $k_1 k_2 = (h_{uu}h_{vv} - h_{uv}^2)/w^4$.
3. Dimostra che in un punto in cui $\nabla h = \mathbf{0}$ la matrice $B$ è la [[hessian-matrix|matrice hessiana]] di $h$, come nella @prop:gmap-height.
:::

::: exercise exr:gmap-sphere-radius {level=1}
Sia $S$ la sfera di raggio $r$ centrata in $\mathbf{c}$, con la normale esterna.

1. Dimostra che $\mathbf{N}(\mathbf{p}) = (\mathbf{p} - \mathbf{c})/r$, che $W_{\mathbf{p}} = -\frac{1}{r}\,\mathrm{id}$, e che ogni punto è un ombelico con $k_1 = k_2 = -1/r$.
2. Dimostra che ogni curva su $S$ ha curvatura $\kappa \ge 1/r$ in ogni punto. Quali circonferenze su $S$ hanno $\kappa = 1/r$?
:::

::: exercise exr:gmap-torus-meridian {level=2}
Sia $T$ il toro dell'@eq:gmap-torus con la normale esterna.

1. Il meridiano $u = u_0$ è una circonferenza di raggio $R$. Calcola la sua normale principale $\mathbf{n}$ e l'angolo $\theta$ tra $\mathbf{n}$ e $\mathbf{N}$, e dimostra che la sua curvatura normale è $-1/R$.
2. Il parallelo $v = v_0$ è una circonferenza di raggio $A + R\cos v_0$. Usa l'@eq:gmap-kn per dimostrare che la sua curvatura normale è $-\cos v_0/(A + R\cos v_0)$, e confronta con l'@eq:gmap-torus.
3. Quali paralleli sono curve asintotiche?
:::

::: exercise exr:gmap-hyperbolic-paraboloid {level=2}
Sia $S$ il paraboloide iperbolico $z = x^2 - y^2$.

1. Calcola le curvature principali e le direzioni asintotiche nell'origine.
2. Usa l'@eq:gmap-asymptotic-equation per dimostrare che le curve asintotiche di $S$ sono le curve su cui $x - y$ o $x + y$ è costante.
3. Dimostra che queste curve sono rette. Per ogni punto di $S$ passano due rette che stanno su $S$.
:::

::: exercise exr:gmap-all-parabolic {level=2}
1. Sia $h$ una funzione liscia di una variabile con $h'' \ne 0$. Dimostra che tutti i punti della superficie $\mathbf{x}(u, v) = (u, v, h(u))$ sono parabolici.
2. Sia $C$ il cono $\mathbf{x}(u, v) = v\,(\cos u, \sin u, 1)$, $v > 0$. Dimostra che $\mathbf{N} = (\cos u, \sin u, -1)/\sqrt{2}$, $e = -v/\sqrt2$ e $f = g = 0$, e che tutti i punti di $C$ sono parabolici.
3. Su tutte e due le superfici, trova le curve asintotiche.
:::

::: exercise exr:gmap-meusnier-circle {level=2}
Sia $S$ la sfera unitaria con la normale esterna, sia $\mathbf{p} \in S$ e sia $\mathbf{T}$ un versore tangente in $\mathbf{p}$.

1. Un piano per la retta $\mathbf{p} + t\mathbf{T}$ forma un angolo $\theta < \pi/2$ con $\mathbf{N}(\mathbf{p})$. Usa il teorema di Meusnier per dimostrare che incontra $S$ in una circonferenza di raggio $\cos\theta$.
2. Verifica il risultato con la distanza dal centro di $S$ al piano.
3. Calcola $\kappa$, $\mathbf{n}$ e $\theta$ per la circonferenza di latitudine $\varphi$, e verifica che $\kappa\cos\theta = -1$.
:::

::: exercise exr:gmap-revolution-lines {level=2}
Sia $S$ la superficie di rotazione dell'@ex:gmap-revolution.

1. Dimostra che i meridiani e i paralleli sono linee di curvatura.
2. Dimostra che un parallelo è una curva asintotica esattamente dove la tangente al profilo è orizzontale, $\psi' = 0$.
3. Dimostra che un meridiano è una curva asintotica su un intervallo esattamente quando lì il profilo è un segmento di retta.
:::

::: exercise exr:gmap-umbilical-proof {level=3}
Dimostra il @thm:gmap-umbilical nei seguenti passi.

1. Sia $\mathbf{x}$ una carta su un dominio connesso $U$. Dimostra che $\mathbf{N}_u = -\lambda\,\mathbf{x}_u$ e $\mathbf{N}_v = -\lambda\,\mathbf{x}_v$ per una funzione liscia $\lambda$ su $U$.
2. Deriva la prima equazione rispetto a $v$ e la seconda rispetto a $u$, e ricava $\lambda_v\,\mathbf{x}_u = \lambda_u\,\mathbf{x}_v$. Concludi che $\lambda$ è costante su $U$.
3. Dimostra che $\mathbf{x}(U)$ sta in un piano se $\lambda = 0$, e su una sfera di raggio $1/\lvert\lambda\rvert$ centrata nel punto fisso $\mathbf{x} + \mathbf{N}/\lambda$ se $\lambda \ne 0$.
4. Dimostra che $\lvert k_1 \rvert$ è costante su tutta $S$. Se non è $0$, dimostra che il centro $\mathbf{p} + \mathbf{N}(\mathbf{p})/k_1(\mathbf{p})$ è lo stesso in tutti i punti, e completa la dimostrazione.
:::

::: exercise exr:gmap-rodrigues-proof {level=3}
1. Dimostra il @thm:gmap-rodrigues.
2. Sia $\boldsymbol{\alpha}$ una linea di curvatura su cui la curvatura principale $k$ è una costante $k \ne 0$. Dimostra che $\boldsymbol{\alpha}$ sta su una sfera di raggio $1/\lvert k \rvert$.
3. Sia $\boldsymbol{\alpha}$ una curva regolare su $S$ con $(\mathbf{N} \circ \boldsymbol{\alpha})' \ne \mathbf{0}$. Dimostra che esiste un numero $s$ tale che $\boldsymbol{\alpha}'(t) + s\,(\mathbf{N} \circ \boldsymbol{\alpha})'(t) = \mathbf{0}$ se e solo se $\boldsymbol{\alpha}'(t)$ è una direzione principale. Concludi che allora i punti $\boldsymbol{\alpha}(t + h) + s\,\mathbf{N}(\boldsymbol{\alpha}(t + h))$ e $\boldsymbol{\alpha}(t) + s\,\mathbf{N}(\boldsymbol{\alpha}(t))$ differiscono di $O(h^2)$, quindi le normali in punti vicini si incontrano al primo ordine.
:::

::: exercise exr:gmap-joachimsthal {level=3}
Siano $S_1$ e $S_2$ superfici orientate che si incontrano lungo una curva regolare $\boldsymbol{\alpha}$, e siano le loro normali $\mathbf{N}_1$ e $\mathbf{N}_2$ linearmente indipendenti in ogni punto di $\boldsymbol{\alpha}$.

1. Supponi che $\boldsymbol{\alpha}$ sia una linea di curvatura di $S_1$. Dimostra che è una linea di curvatura di $S_2$ se e solo se $\langle \mathbf{N}_1, \mathbf{N}_2 \rangle$ è costante lungo $\boldsymbol{\alpha}$. Questo è il teorema di Joachimsthal.
2. Concludi che una curva lungo la quale una superficie incontra un piano o una sfera con angolo costante è una linea di curvatura della superficie.
3. Usa la parte 2 per dare una seconda dimostrazione che i paralleli di una superficie di rotazione sono linee di curvatura.
:::

::: exercise exr:gmap-ellipsoid-umbilics {level=3}
Sia $S$ l'ellissoide $F(x, y, z) = x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$ con $a > b > c > 0$ e la normale esterna $\mathbf{N} = \nabla F/\lVert \nabla F \rVert$.

1. Sia $\boldsymbol{\alpha}$ una curva su $S$ con $\boldsymbol{\alpha}(0) = \mathbf{p}$ e $\boldsymbol{\alpha}'(0) = \mathbf{w}$. Deriva due volte $F(\boldsymbol{\alpha}(t)) = 1$, e dimostra che $II_{\mathbf{p}}(\mathbf{w}) = -2Q(\mathbf{w})/\lVert \nabla F(\mathbf{p}) \rVert$ con $Q(\mathbf{w}) = w_1^2/a^2 + w_2^2/b^2 + w_3^2/c^2$.
2. Dimostra che $\mathbf{p}$ è un ombelico esattamente quando $Q = \mu\,\lVert \mathbf{w} \rVert^2$ su $T_{\mathbf{p}}S$ per un numero $\mu$. Usa il quoziente di Rayleigh per dimostrare che allora $\mu = 1/b^2$.
3. Dimostra che $Q(\mathbf{w}) - \lVert \mathbf{w} \rVert^2/b^2$ si annulla esattamente su due piani per l'asse $y$. Concludi che gli ombelichi di $S$ sono i quattro punti
$$ \Big( \pm a\sqrt{\frac{a^2 - b^2}{a^2 - c^2}}, \ 0, \ \pm c\sqrt{\frac{b^2 - c^2}{a^2 - c^2}} \Big) . $$
:::

::: exercise exr:gmap-euler1767 {level=4 source=euler1767b}
Nella memoria «Recherches sur la courbure des surfaces», tra le memorie di Berlino del 1760, stampata nel 1767 [@euler1767b], Eulero taglia una superficie con i piani per la sua normale in un punto. Nel §23 trova che il raggio $r$ della sezione all'angolo $\phi$ ha la forma $1/r = L + M\cos 2\phi + N\sin 2\phi$. Nel §25 osserva che tre sezioni determinano tutte le altre. Nella terza Réflexion afferma che le sezioni di curvatura massima e minima sono perpendicolari. Nella sesta scrive $r = 2fg/(f + g + (f - g)\cos 2\phi)$, con $f$ il raggio massimo e $g$ quello minimo.

1. Siano $\mathbf{u}_1$, $\mathbf{u}_2$ una base ortonormale di $T_{\mathbf{p}}S$ in cui $II$ ha la matrice $\begin{pmatrix} \ell & m \\ m & n \end{pmatrix}$. Dimostra che $k_n(\cos\phi\,\mathbf{u}_1 + \sin\phi\,\mathbf{u}_2) = L + M\cos 2\phi + N\sin 2\phi$, e trova $L$, $M$, $N$.
2. Dimostra che quando $(M, N) \ne (0, 0)$, i valori massimo e minimo si ottengono in due direzioni perpendicolari. Dimostra che la formula di Eulero della sesta Réflexion è l'@eq:gmap-euler con $f = 1/k_2$ e $g = 1/k_1$, per $k_1 > k_2 > 0$.
3. Tre sezioni normali agli angoli $0^\circ$, $60^\circ$, $120^\circ$ hanno curvature $c_0$, $c_1$, $c_2$. Ricava $L$, $M$ e $N$ da queste curvature.
:::

::: exercise exr:gmap-meusnier1785 {level=4 source=meusnier1785}
Meusnier lesse il suo «Mémoire sur la courbure des surfaces» all'Accademia di Parigi nel febbraio 1776, e fu pubblicato nel 1785 [@meusnier1785]. Nell'Articolo 18 confronta una sezione di una superficie con un piano obliquo con la sezione normale per la stessa tangente. Trova $R = R'\sin\omega$, dove $R$ e $R'$ sono i raggi di curvatura delle due sezioni e $\omega$ è l'angolo tra il piano obliquo e il piano tangente.

1. Dimostra che $\sin\omega = \lvert\cos\theta\rvert$, con $\theta$ l'angolo tra $\mathbf{n}$ e $\mathbf{N}$, e ricava la formula di Meusnier dal @thm:gmap-meusnier.
2. Un piano per la tangente a un parallelo del cilindro $x^2 + y^2 = r^2$ forma un angolo $\omega$ con il piano tangente. Dimostra che incontra il cilindro in un'ellisse con semiassi $r$ e $r/\sin\omega$. Usa la curvatura di un'ellisse all'estremità dell'asse maggiore per verificare la formula di Meusnier.
3. Meusnier dimostra anche che l'unica superficie le cui due curvature principali sono uguali in tutti i punti è la sfera. A quale risultato di questo capitolo corrisponde, e quale caso manca nell'enunciato?
:::

::: exercise exr:gmap-dupin1813 {level=4 source=dupin1813}
Nei *Développements de géométrie* del 1813 [@dupin1813], Dupin introduce l'indicatrice. Osserva che il raggio di curvatura di una sezione normale è proporzionale al quadrato del diametro dell'indicatrice nella sua direzione. Chiama due tangenti coniugate quando stanno su diametri coniugati dell'indicatrice. Lungo due tangenti coniugate, trova che la somma dei raggi di curvatura è sempre la stessa. In questo esercizio, $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$ sono coniugate quando $\langle W\mathbf{w}_1, \mathbf{w}_2 \rangle = 0$.

1. Usa la @prop:gmap-dupin per dimostrare che il raggio di curvatura $1/\lvert k_n(\mathbf{T}) \rvert$ è il quadrato della distanza da $\mathbf{0}$ all'indicatrice nella direzione $\mathbf{T}$.
2. Dimostra che le direzioni principali sono coniugate, e che in un punto iperbolico ogni direzione asintotica è coniugata a se stessa.
3. Sia $\mathbf{p}$ un punto ellittico con $k_1, k_2 > 0$, e siano $\mathbf{w}_1$, $\mathbf{w}_2$ versori coniugati. Dimostra che $1/k_n(\mathbf{w}_1) + 1/k_n(\mathbf{w}_2) = 1/k_1 + 1/k_2$.
:::

::: exercise exr:gmap-ellipsoid-compute {level=2 compute=true}
Usa `Ellipsoid` e `Principal` del pacchetto `examples/G3/surface` per l'ellissoide con semiassi $a = 3$, $b = 2$, $c = 1$. Prendi i $400 \times 200$ punti medi di una griglia su $(0, 2\pi) \times (-\pi/2, \pi/2)$ e il passo $h = 10^{-4}$.

1. Confronta $k_1 k_2$ con $K = 1/\big(a^2b^2c^2\,(x^2/a^4 + y^2/b^4 + z^2/c^4)^2\big)$ in tutti i punti della griglia. Il Capitolo 6 dimostra questa formula.
2. Trova il punto della griglia dove $k_1 - k_2$ è minimo, e confrontalo con gli ombelichi dell'@exr:gmap-ellipsoid-umbilics.
3. Trova il valore minimo di $k_2$ e il valore massimo di $k_1$ sulla griglia. Spiega questi valori con le sezioni normali alle estremità degli assi.
:::

::: exercise exr:gmap-lean {level=2 lean=true}
Le curvature principali sono reali perché il discriminante di una matrice simmetrica $2 \times 2$ non è negativo. Per la formula di Eulero, le curvature normali in due direzioni ortogonali hanno somma $k_1 + k_2$. Completa la dimostrazione di tutti e due i fatti. I lemmi `Matrix.trace_fin_two_of`, `Matrix.det_fin_two_of`, `Real.cos_add_pi_div_two` e `Real.sin_add_pi_div_two` aiutano.

```lean
example (a b c k₁ k₂ θ : ℝ) :
    0 ≤ (Matrix.trace !![a, b; b, c]) ^ 2 - 4 * Matrix.det !![a, b; b, c] ∧
      (k₁ * Real.cos θ ^ 2 + k₂ * Real.sin θ ^ 2)
        + (k₁ * Real.cos (θ + Real.pi / 2) ^ 2 + k₂ * Real.sin (θ + Real.pi / 2) ^ 2) = k₁ + k₂ := by
  sorry
```
:::

::: lean exr:gmap-lean
:::
