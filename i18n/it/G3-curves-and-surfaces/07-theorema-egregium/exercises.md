---
title: Esercizi
source: content/G3-curves-and-surfaces/07-theorema-egregium/exercises.md
source_hash: "0817ab04"
translator: agent
reviewed_by: ""
---

::: exercise exr:egr-sphere-symbols {level=1}
Sia $\mathbf{x}(u, v) = r(\cos v\cos u, \cos v\sin u, \sin v)$ la carta della sfera di raggio $r$ per $-\pi/2 < v < \pi/2$.

1. Trova $E$, $F$, $G$ e dimostra che gli unici simboli di Christoffel non nulli sono $\Gamma^2_{11} = \sin v\cos v$ e $\Gamma^1_{12} = -\tan v$.
2. Dimostra che l'@eq:egr-gauss dà $K = 1/r^2$.
3. Trova $K$ una seconda volta con l'@eq:egr-orthogonal.
:::

::: exercise exr:egr-half-plane-symbols {level=1}
Sia $E = G = 1/v^2$ e $F = 0$ sul semipiano $v > 0$, come nell'@ex:egr-half-plane.

1. Trova i sei simboli di Christoffel.
2. Verifica che l'@eq:egr-gauss dà $K = -1$.
3. Dimostra che la metrica $du^2 + e^{2u}\,dv^2$ su $\mathbb{R}^2$ ha $K = -1$. Dimostra che la sostituzione $w = e^{-u}$ la trasforma in $(dv^2 + dw^2)/w^2$ per $w > 0$.
:::

::: exercise exr:egr-parabolic {level=1}
Sia $\mathbf{x}(u, v) = (u^2 - v^2, 2uv, 0)$ per $u > 0$, una carta di un insieme aperto del piano.

1. Dimostra che $E = G = 4(u^2 + v^2)$ e $F = 0$.
2. Trova i sei simboli di Christoffel. Sono nulli?
3. Dimostra con l'@eq:egr-isothermal che $K = 0$.
:::

::: exercise exr:egr-torus-brioschi {level=2}
Sia $E = (A + R\cos v)^2$, $F = 0$, $G = R^2$ la metrica del toro dell'@eq:gmap-torus, con $A > R > 0$.

1. Usa l'@eq:egr-orthogonal per trovare $K$ e confronta con l'@eq:gcv-torus.
2. Trova $K$ una seconda volta con l'@eq:egr-brioschi. Sviluppa i due determinanti e dimostra che $K = -\varphi''/(\varphi G)$, dove $\varphi(v) = A + R\cos v$.
3. Su quali circonferenze del toro è $K = 0$? Usa il @thm:egr-theorema-egregium per dimostrare che nessun insieme aperto del toro che incontra la circonferenza $v = 0$ è localmente isometrico a un insieme aperto del piano.
:::

::: exercise exr:egr-codazzi-revolution {level=2}
Sia $\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$ con $\varphi > 0$ e $\varphi'^2 + \psi'^2 = 1$, come nella @prop:gcv-revolution.

1. Dimostra che la normale della carta dà $e = -\varphi\psi'$, $f = 0$ e $g = \varphi''\psi' - \varphi'\psi''$.
2. Con l'@ex:egr-revolution, dimostra che la prima riga dell'@eq:egr-codazzi è l'equazione $\psi'(\varphi'\varphi'' + \psi'\psi'') = 0$. Perché è soddisfatta?
3. Dimostra che la seconda riga dell'@eq:egr-codazzi dice $0 = 0$.
:::

::: exercise exr:egr-flat-metrics {level=2}
Per ogni metrica, dimostra che $K = 0$ usando solo la metrica. Poi verifica che la carta la realizza.

1. $E = 1$, $F = \cos\alpha$, $G = 1$ con una costante $0 < \alpha < \pi$, e la carta $(u + v\cos\alpha, \ v\sin\alpha, \ 0)$.
2. $E = 1$, $F = 0$, $G = u^2$ con $u > 0$, e la carta $u\big(\sin a\cos(v/\sin a), \ \sin a\sin(v/\sin a), \ \cos a\big)$ di un cono, con una costante $0 < a < \pi/2$.
3. $E = G = e^{2u}$, $F = 0$, e la carta $(e^u\cos v, \ e^u\sin v, \ 0)$.
:::

::: exercise exr:egr-log-helicoid {level=2}
Questo esercizio verifica la @prop:egr-same-k-not-isometric con le formule del Capitolo 6.

1. La superficie $S_1$ è il grafico di $h(x, y) = \frac12\log(x^2 + y^2)$. Usa la @prop:gcv-graph per dimostrare che $K = -1/(1 + r^2)^2$ nei punti sopra $r = \sqrt{x^2 + y^2}$.
2. Per la carta $\mathbf{y}$ dell'elicoide, dimostra che $e = g = 0$ e $f = -1/\sqrt{1 + u^2}$, e trova $K$ con il @thm:gcv-formulas.
3. Trova la lunghezza della curva $v = 0$ da $u = 1$ a $u = 2$ su tutte e due le superfici. Una primitiva di $\sqrt{1 + u^2}/u$ è $\sqrt{1 + u^2} - \operatorname{arsinh}(1/u)$. La dimostrazione della @prop:egr-same-k-not-isometric mostra che un'isometria locale manderebbe questa curva su una curva $v = b$ dell'elicoide con lo stesso intervallo di $u$. Perché è impossibile?
:::

::: exercise exr:egr-isothermal-gauss {level=3}
Sia $E = G = \lambda$ e $F = 0$, e siano $a = \lambda_u/(2\lambda)$ e $b = \lambda_v/(2\lambda)$.

1. Dimostra che $\Gamma^1_{11} = \Gamma^2_{12} = a$, $\Gamma^2_{22} = \Gamma^1_{12} = b$, $\Gamma^1_{22} = -a$ e $\Gamma^2_{11} = -b$.
2. Dimostra che il primo membro dell'@eq:egr-gauss è $a_u + b_v$. Questo dimostra l'@eq:egr-isothermal senza la formula di Brioschi.
3. Dimostra che l'@eq:egr-gauss-f vale per ogni $\lambda$.
4. Trova $K$ per la metrica $4(du^2 + dv^2)/(1 - u^2 - v^2)^2$ sul disco unitario, e confronta con l'@ex:egr-sphere-stereo.
:::

::: exercise exr:egr-gradient-k {level=3}
Il gradiente di $K$ è il vettore tangente $\nabla K$ tale che $\langle \nabla K, \mathbf{w} \rangle = dK(\mathbf{w})$ per ogni vettore tangente $\mathbf{w}$.

1. In una carta, dimostra che
$$ \lVert \nabla K \rVert^2 = \frac{G K_u^2 - 2F K_u K_v + E K_v^2}{EG - F^2} , $$
e concludi che $\lVert \nabla K \rVert$ è una proprietà intrinseca.
2. Calcola $\lVert \nabla K \rVert^2$ sulle due superfici della @prop:egr-same-k-not-isometric come funzioni di $u$.
3. Usa il risultato per dare una seconda dimostrazione che nessun insieme aperto di $S_1$ è localmente isometrico a un insieme aperto di $S_2$.
:::

::: exercise exr:egr-constant-principal {level=3}
Sia $\mathbf{x}$ una carta con $F = f = 0$, come nell'@ex:egr-codazzi-lines, e supponi che $k_1 = e/E$ sia una costante $c \ne 0$ e che $k_2 \ne k_1$ in tutti i punti.

1. Dimostra che $E_v = 0$.
2. Dimostra che $\mathbf{x} + \mathbf{N}/c$ è costante lungo ogni curva $v = v_0$.
3. Cambia $u$ in modo che $E = 1$. Dimostra che $\mathbf{x}_{uu} = -c^2(\mathbf{x} - \mathbf{m})$ lungo ogni curva $v = v_0$, dove $\mathbf{m}$ è il punto costante della parte 2. Concludi che queste curve sono archi di circonferenze di raggio $1/\lvert c \rvert$.
4. Quale curvatura principale del toro dell'@eq:gmap-torus è costante, e quali circonferenze dà la parte 3?
:::

::: exercise exr:egr-normal-mixed {level=3}
Questo esercizio dimostra l'affermazione dopo il @thm:egr-codazzi che le derivate miste di $\mathbf{N}$ non danno nulla di nuovo.

1. Usa $\langle \mathbf{N}_u, \mathbf{x}_u \rangle = -e$, $\langle \mathbf{N}_v, \mathbf{x}_u \rangle = -f$ e l'@eq:egr-frame per dimostrare che
$$ \langle \mathbf{N}_{uv} - \mathbf{N}_{vu}, \mathbf{x}_u \rangle = f_u - e_v + e\,\Gamma^1_{12} + f\,(\Gamma^2_{12} - \Gamma^1_{11}) - g\,\Gamma^2_{11} . $$
2. Trova $\langle \mathbf{N}_{uv} - \mathbf{N}_{vu}, \mathbf{x}_v \rangle$ nello stesso modo.
3. Dimostra che $\langle \mathbf{N}_{uv}, \mathbf{N} \rangle = \langle \mathbf{N}_{vu}, \mathbf{N} \rangle$ per ogni carta. Concludi che $\mathbf{N}_{uv} = \mathbf{N}_{vu}$ è equivalente all'@eq:egr-codazzi.
:::

::: exercise exr:egr-gauss1827 {level=4 source=gauss1827}
Nell'Articolo 11 delle sue *Disquisitiones* [@gauss1827], Gauss scrive l'elemento lineare come $ds^2 = E\,dp^2 + 2F\,dp\,dq + G\,dq^2$ nelle coordinate $p$, $q$. Trova la misura di curvatura $k$ da
$$ \begin{aligned} 4(EG - F^2)^2\,k &= E\big( E_qG_q - 2F_pG_q + G_p^2 \big) + G\big( E_pG_p - 2E_pF_q + E_q^2 \big) \\ &\quad + F\big( E_pG_q - E_qG_p - 2E_qF_q + 4F_pF_q - 2F_pG_p \big) - 2(EG - F^2)\big( E_{qq} - 2F_{pq} + G_{pp} \big) , \end{aligned} $$
dove gli indici in basso indicano derivate parziali. Nell'Articolo 12 conclude: se una superficie curva viene sviluppata su un'altra superficie qualsiasi, la misura di curvatura in ogni punto rimane la stessa. La chiama *theorema egregium*.

1. Dimostra che per $F = 0$ la formula è quella nella dimostrazione del @thm:egr-orthogonal.
2. Con $p = u$ e $q = v$, sviluppa i due determinanti dell'@eq:egr-brioschi, e dimostra che $4(EG - F^2)^2$ volte il secondo membro dell'@eq:egr-brioschi è il secondo membro della formula di Gauss.
3. Gauss osserva anche, nell'Articolo 12, che la curvatura integrale di una figura sulla superficie non cambia quando la superficie viene sviluppata. Dimostra questo con il @thm:egr-theorema-egregium.
:::

::: exercise exr:egr-brioschi1852 {level=4 source=brioschi1852}
In una lettera a Tortolini pubblicata nel 1852 [@brioschi1852], Brioschi scrive che stava studiando proprietà dei determinanti. Vide che il teorema sul prodotto di due determinanti dà l'espressione di Gauss per il prodotto reciproco $1/(R_1R_2)$ dei raggi principali di curvatura. Parte da
$$ \frac{1}{R_1R_2} = \frac{DD_1 - D'^2}{(EG - F^2)^2} , $$
dove $D$, $D'$ e $D_1$ sono i determinanti con le righe $\mathbf{x}_{uu}$, $\mathbf{x}_{uv}$ e $\mathbf{x}_{vv}$, ognuna seguita dalle righe $\mathbf{x}_u$ e $\mathbf{x}_v$.

1. Dimostra che $D = \sqrt{EG - F^2}\,e$, $D' = \sqrt{EG - F^2}\,f$ e $D_1 = \sqrt{EG - F^2}\,g$, e che il punto di partenza di Brioschi è l'@eq:gcv-formulas per $K$.
2. Applica la sua formula a un grafico $(x, y, h(x, y))$, e ottieni la @prop:gcv-graph per $K$.
3. La dimostrazione del @thm:egr-brioschi richiede la differenza $\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle - \lvert \mathbf{x}_{uv} \rvert^2$. Sia $s = (u + v)/\sqrt2$ e $t = (u - v)/\sqrt2$. Confronta la carta $(s, t, 0)$ del piano con la carta $(\cos s, \sin s, t)$ di un cilindro. Dimostra che hanno gli stessi $E$, $F$, $G$, che $\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle$ differisce, e che invece la differenza qui sopra è la stessa.
:::

::: exercise exr:egr-codazzi1868 {level=4 source=codazzi1868}
Nella seconda parte della sua memoria del 1868 [@codazzi1868], Codazzi scrive le condizioni su una superficie con i coseni direttivi delle curve coordinate. Alla fine prende curve coordinate ortogonali. Dice che le equazioni di questo caso sono quelle che usò per la questione sulle superfici applicabili che l'Accademia di Parigi propose per il suo premio del 1860. Aggiunge che Bonnet le aveva pubblicate, con una dimostrazione geometrica, in una nota del 16 novembre 1863.

1. Usa l'@eq:egr-christoffel-orthogonal per scrivere l'@eq:egr-codazzi per $F = 0$ come
$$ \begin{aligned} e_v - f_u &= \frac{E_v}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) - \frac{f}{2}\Big( \frac{E_u}{E} - \frac{G_u}{G} \Big) , \\ g_u - f_v &= \frac{G_u}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) - \frac{f}{2}\Big( \frac{G_v}{G} - \frac{E_v}{E} \Big) . \end{aligned} $$
2. Prendi $f = 0$, e ottieni le due equazioni dell'@ex:egr-codazzi-lines.
3. Sia una carta con $F = f = 0$ e curvature principali costanti $k_1 = e/E$ e $k_2 = g/G$ con $k_1 \ne k_2$. Dimostra che $E_v = G_u = 0$, e concludi con l'@eq:egr-orthogonal che $k_1k_2 = 0$. Quali superfici hanno carte di questo tipo?
:::

::: exercise exr:egr-bonnet1867 {level=4 source=bonnet1867}
La seconda parte della memoria di Bonnet sulle superfici che si possono piegare su una superficie data apparve nel 1867 [@bonnet1867]. Lì Bonnet dimostra che le due forme fissano una superficie a meno della sua posizione nello spazio quando soddisfano le equazioni di Gauss e di Codazzi e Mainardi. Questo esercizio trova le superfici con la prima forma del piano e una seconda forma con $f = g = 0$.

1. Sia $E = G = 1$, $F = 0$, $f = g = 0$ e $e = e(u, v)$ su un disco. Dimostra che l'@eq:egr-gauss vale, e che l'@eq:egr-codazzi vale esattamente quando $e$ dipende solo da $u$.
2. Sia $e = c$ una costante $c \ne 0$. Scrivi il sistema @eq:egr-frame-system. Dimostra che $\mathbf{x}_v$ è un versore costante, e che $\mathbf{x}_u$ soddisfa $\mathbf{x}_{uuu} = -c^2\mathbf{x}_u$. Concludi che la superficie è un pezzo di cilindro di raggio $1/\lvert c \rvert$.
3. Sia $e = e(u)$. Dimostra che la superficie è il cilindro $\boldsymbol{\gamma}(u) + v\mathbf{b}$ sopra una curva piana $\boldsymbol{\gamma}$ di velocità unitaria e curvatura $\lvert e(u) \rvert$, in un piano ortogonale al versore $\mathbf{b}$. Per $e(u) = u$ la curva è una clotoide, con una curvatura proporzionale alla lunghezza percorsa.
:::

::: exercise exr:egr-brioschi-compute {level=2 compute=true}
Usa `Metric`, `Induced`, `BrioschiK` ed `Ellipsoid` del pacchetto `examples/G3/surface`.

1. Per la metrica del semipiano $E = G = 1/v^2$, $F = 0$, trova l'errore di `BrioschiK` in $(0, v)$ per $v = 1$, $0.1$, $0.01$ con passi $h = 10^{-3}$ e $10^{-4}$. Dimostra che l'errore è circa $3(h/v)^2$ e che il passo $h = 10^{-3}v$ dà lo stesso errore in tutti e tre i punti. Perché l'errore dipende solo da $h/v$?
2. Sia $\mathbf{x}$ l'`Ellipsoid(3, 2, 1)`, la carta $(3\cos v\cos u, 2\cos v\sin u, \sin v)$. In $(0.3, 0.5)$ calcola `BrioschiK(Induced(x, h1), 0.3, 0.5, h2)` per $h_1 \in \{10^{-3}, 10^{-5}, 10^{-7}\}$ e $h_2 \in \{10^{-2}, 10^{-3}, 10^{-4}\}$ e confronta con il valore esatto ottenuto dalla formula dell'@exr:gcv-level-set. Quale coppia di passi è la migliore? Spiega gli errori con l'errore di arrotondamento $\varepsilon/h_1$ della metrica e con la divisione per $h_2^2$.
:::

::: exercise exr:egr-lean {level=2 lean=true}
La dimostrazione del @thm:egr-gauss-equation usa due identità dei coefficienti di Weingarten, e la dimostrazione del @thm:egr-orthogonal sviluppa due determinanti con $F = 0$. Completa le dimostrazioni. Scrivi $D = EG - F^2$ e usa il @thm:gmap-weingarten per i coefficienti $a_{ij}$. Le tattiche `field_simp` e `ring` e il lemma `Matrix.det_fin_three` aiutano.

```lean
example (E F G e f g : ℝ) (hD : E * G - F ^ 2 ≠ 0) :
    e * ((f * F - g * E) / (E * G - F ^ 2)) - f * ((e * F - f * E) / (E * G - F ^ 2))
        = -E * ((e * g - f ^ 2) / (E * G - F ^ 2)) ∧
      e * ((g * F - f * G) / (E * G - F ^ 2)) - f * ((f * F - e * G) / (E * G - F ^ 2))
        = F * ((e * g - f ^ 2) / (E * G - F ^ 2)) := by
  sorry

example (E G Eu Ev Gu Gv Evv Guu : ℝ) :
    Matrix.det !![-Evv / 2 - Guu / 2, Eu / 2, -Ev / 2; -Gu / 2, E, 0; Gv / 2, 0, G]
        - Matrix.det !![0, Ev / 2, Gu / 2; Ev / 2, E, 0; Gu / 2, 0, G]
      = -(Evv + Guu) * E * G / 2 + (Eu * Gu * G + Ev * Gv * E + Ev ^ 2 * G + Gu ^ 2 * E) / 4 := by
  sorry
```
:::

::: lean exr:egr-lean
:::
