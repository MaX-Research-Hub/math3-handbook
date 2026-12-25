---
title: Esercizi
source: content/G2-classical-geometry/12-erlangen/exercises.md
source_hash: "b06eb8a6"
translator: agent
reviewed_by: ""
---

::: exercise exr:erl-stabilizer-euclidean {level=1}
Scrivi lo stabilizzatore del punto $p = (3, 0)$ in $\mathrm{E}(2)$ come insieme di applicazioni $u \mapsto Q u + t$. Poi trova tutti gli elementi di $\mathrm{E}(2)$ che mandano l'insieme $\{(1, 0), (-1, 0)\}$ in sé.
:::

::: exercise exr:erl-affine-triangles {level=1}
Trova la trasformazione affine che manda $(0, 0)$, $(1, 0)$ e $(0, 1)$ in $(1, 1)$, $(3, 2)$ e $(2, 4)$. Usala per dimostrare che «l'angolo in $A$ è retto» non è una proprietà invariante della geometria affine.
:::

::: exercise exr:erl-klein-half {level=1}
Calcola $d_K((0, 0), (\tfrac12, 0))$ e $d_K((-\tfrac12, 0), (\tfrac12, 0))$ usando la @def:erl-cayley-klein-distance, e confronta i due valori.
:::

::: exercise exr:erl-klein-to-poincare {level=2}
Sia $\sigma(x) = (x_1, x_2) / (1 + x_3)$ l'applicazione dell'@exr:hyb-stereographic da $\mathbf{H}^2$ al disco di Poincaré. Dimostra che $\sigma \circ \kappa^{-1}$ è l'applicazione $u \mapsto u / (1 + \sqrt{1 - |u|^2})$ dal modello di Klein al disco di Poincaré. Trova l'immagine di $(\tfrac12, 0)$, e dimostra che l'applicazione porta ogni punto verso il centro e fissa il centro.
:::

::: exercise exr:erl-elliptic-distance {level=2}
Siano $P = [1 : 0 : 1]$ e $Q = [0 : 1 : 1]$. Trova la loro distanza ellittica. Trova i due punti complessi $A$ e $B$ dove la retta $PQ$ incontra la conica $x_1^2 + x_2^2 + x_3^2 = 0$, e verifica la @prop:erl-elliptic-cayley-klein per questa coppia.
:::

::: exercise exr:erl-affine-from-euclidean {level=2}
Usa la @prop:erl-transfer con il gruppo affine per dimostrare due fatti. Primo: le diagonali di un parallelogramma si tagliano a metà. Secondo: il triangolo dei punti medi dei lati di un triangolo ha un quarto della sua area.
:::

::: exercise exr:erl-sphere-quotient {level=2}
Dimostra che $\mathrm{SO}(3)$ agisce transitivamente su $S^2$, che lo stabilizzatore di $e_3$ è il gruppo delle matrici $\operatorname{diag}(R_\theta, 1)$, e quindi che $S^2 = \mathrm{SO}(3) / \mathrm{SO}(2)$. Trova un $g$ in $\mathrm{SO}(3)$ con $g e_3 = (1, 0, 0)$, e scrivi lo stabilizzatore di $(1, 0, 0)$ come $g\,\mathrm{SO}(2)\,g^{-1}$.
:::

::: exercise exr:erl-form-reflection-example {level=2}
Sia $B(x, y) = x_1 y_1 - x_2 y_2$ su $\mathbb{R}^2$, e sia $v = (2, 1)$. Scrivi la matrice di $r_v$ usando l'@alg:erl-form-reflection. Verifica che $r_v$ fissa $(1, 2)$ e manda $v$ in $-v$. L'applicazione $r_v$ porta in sé il ramo $x_1^2 - x_2^2 = 1$, $x_1 > 0$ dell'iperbole?
:::

::: exercise exr:erl-compute-decompose {level=2 compute=true}
Usa la funzione `Decompose` del pacchetto `erlangen` con $\varepsilon = 0$ sulla glissoriflessione $u \mapsto (u_1 + 2, -u_2)$ e con $\varepsilon = -1$ su $B_1 R_{\pi/2}$. Di' quali sono le rette delle riflessioni, spiega il numero di riflessioni in ogni caso e controlla moltiplicando le riflessioni.
:::

::: exercise exr:erl-three-reflections-axis {level=3}
Dai una seconda dimostrazione del @thm:erl-three-reflections per $\mathrm{O}(3)$. Dimostra che ogni $A$ in $\mathrm{O}(3)$ ha un autovettore $u$ con autovalore $\det A$, calcolando $\det(A - \det A \cdot I)$. Poi usa $u$ al posto di $e_3$.
:::

::: exercise exr:erl-cd-sharp {level=3}
Dimostra che la rotazione $\operatorname{diag}(R_\theta, R_\varphi)$ di $\mathbb{R}^4$, dove né $\theta$ né $\varphi$ è multiplo di $2\pi$, è un prodotto di quattro riflessioni, e non di meno.
:::

::: exercise exr:erl-klein-perpendicular {level=3}
Siano $L_m$ e $L_n$ due rette di $\mathbf{H}^2$ che si intersecano, e sia $[m]$ il polo della retta di $\kappa(L_m)$ rispetto a $C$ (@def:pmap-polar). Usa la @prop:hyb-two-reflections per dimostrare che le rette sono perpendicolari esattamente quando la retta di $\mathbb{RP}^2$ che contiene la corda $\kappa(L_n)$ passa per $[m]$. Trova il polo della corda $u_1 = \tfrac12$, e dimostra che è il punto d'incontro delle tangenti a $C$ negli estremi della corda.
:::

::: exercise exr:erl-degenerate {level=3}
Sia $B(x, y) = x_1 y_1 + x_2 y_2$ su $\mathbb{R}^3$, una forma degenere. Dimostra che ogni riflessione $r_v$ di $B$ fissa $e_3$ e ha la forma $(x', x_3) \mapsto (H x', x_3 + c \cdot x')$, dove $x' = (x_1, x_2)$, $H$ è in $\mathrm{O}(2)$ e $c$ è in $\mathbb{R}^2$. Trova un elemento di $\mathrm{O}(B)$ che non è un prodotto di riflessioni.
:::

::: exercise exr:erl-principal-group {level=4 source=klein1872}
Klein chiama gruppo principale il gruppo dei moti, delle similitudini e delle riflessioni dello spazio, e chiama proprietà geometriche quelle che il gruppo conserva. Dimostra che nel piano questo gruppo è $\mathrm{Sim}(2)$, e che lo stabilizzatore di $0$ è il gruppo delle applicazioni $u \mapsto k Q u$ con $k > 0$ e $Q$ in $\mathrm{O}(2)$. Quale delle proprietà «il triangolo $ABC$ ha un angolo retto» e «il segmento $AB$ ha lunghezza $1$» è geometrica nel senso di Klein?
:::

::: exercise exr:erl-laguerre {level=4 source=cayley1859}
La costruzione di Cayley dà anche l'angolo euclideo. Siano $I = [1 : i : 0]$ e $\bar I = [1 : -i : 0]$, i due punti complessi della retta $z = 0$ su ogni circonferenza $x^2 + y^2 = r^2 z^2$. Siano due rette per $0$ con direzioni $(\cos \alpha, \sin \alpha)$ e $(\cos \beta, \sin \beta)$, e siano $L_\alpha = [\cos \alpha : \sin \alpha : 0]$ e $L_\beta$ i loro punti su $z = 0$. Dimostra che $(I, \bar I; L_\alpha, L_\beta) = e^{2 i (\alpha - \beta)}$, quindi l'angolo tra le rette è $\tfrac{1}{2i} \log$ di un birapporto, a meno del segno e di multipli di $\pi$.
:::

::: exercise exr:erl-transfer-conic {level=4 source=hawkins1984}
Il programma di Klein confronta due geometrie tramite una biiezione che trasporta l'azione di un gruppo in quella dell'altro. Sia $\nu(t) = [1 : t : t^2]$ per $t$ in $\mathbb{R}$, e $\nu(\infty) = [0 : 0 : 1]$. Dimostra che $\nu$ è una biiezione da $\mathbb{RP}^1$ sulla conica $y^2 = x z$. Per $g(t) = (a t + b) / (c t + d)$ con $a d - b c \ne 0$, trova una matrice $M$, $3 \times 3$, tale che $\nu(g(t)) = [M (1, t, t^2)^{\mathsf T}]$. Quindi la retta proiettiva con $\mathrm{PGL}_2(\mathbb{R})$ è una conica con le trasformazioni proiettive che la conservano.
:::

::: exercise exr:erl-product-geometry {level=4 source=thurston1982}
Sia $X = S^2 \times \mathbb{R}$, e $G = \mathrm{O}(3) \times \mathrm{E}(1)$ agisca con $(A, h) \cdot (x, s) = (A x, h(s))$, dove $\mathrm{E}(1)$ è il gruppo delle applicazioni $s \mapsto \pm s + c$. Dimostra che l'azione è transitiva, trova lo stabilizzatore di $(e_3, 0)$, e scrivi $X$ come $G / H$. Dimostra che nessun elemento dello stabilizzatore manda, nel punto $(e_3, 0)$, una direzione lungo $\mathbb{R}$ in una direzione lungo $S^2$.
:::

## Parliamone

- Il programma di Klein mette il gruppo al primo posto e lo spazio al secondo. C'è un teorema di questo volume che formuleresti più facilmente in termini del gruppo che in termini dei punti?
- I tre piani metrici hanno lo stesso stabilizzatore $\mathrm{O}(2)$, e il @thm:erl-three-reflections ha una sola dimostrazione per tutti e tre. Nelle dimostrazioni di questo volume, in quali casi ha contato il segno della curvatura e in quali no?
