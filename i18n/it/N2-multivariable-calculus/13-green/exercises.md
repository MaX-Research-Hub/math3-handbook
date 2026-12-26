---
title: Esercizi
source: content/N2-multivariable-calculus/13-green/exercises.md
source_hash: "0ea7674b"
translator: agent
reviewed_by: ""
---

::: exercise exr:green-verify-rectangle {level=1}
Sia $R = [0, 1] \times [0, 2]$ e $\mathbf{F} = (x^2 y, \ x y^2)$. Calcola $\int_{\partial R} \mathbf{F} \cdot d\mathbf{r}$ lato per lato, calcola $\iint_R \operatorname{curl} \mathbf{F} \, dA$ e verifica che i due valori coincidano.
:::

::: exercise exr:green-compute {level=1}
Usa il teorema di Green per calcolare gli integrali di linea. Ogni curva è percorsa in senso antiorario.

1. $\int_C (x + y) \, dx + (2x - y) \, dy$, dove $C$ è il bordo del triangolo di vertici $(0, 0)$, $(1, 0)$ e $(0, 1)$.
2. $\int_C (3y - e^{\sin x}) \, dx + (7x + \sqrt{y^4 + 1}) \, dy$, dove $C$ è la circonferenza $x^2 + y^2 = 4$.
3. $\int_C xy \, dx + (x^2 + y^2) \, dy$, dove $C$ è il bordo del quadrato $[0, 2]^2$.
:::

::: exercise exr:green-curl-div {level=1}
Calcola $\operatorname{curl} \mathbf{F}$ e $\operatorname{div} \mathbf{F}$.

1. $\mathbf{F} = (x - y, \ x + y)$.
2. $\mathbf{F} = (e^x \cos y, \ -e^x \sin y)$.
3. $\mathbf{F} = \nabla f$ con $f(x, y) = x^2 y - y^3/3$.
:::

::: exercise exr:green-orientation {level=1}
Per ogni regione, descrivi il bordo orientato positivamente: le curve e il verso di ciascuna.

1. Il quadrato $[-3, 3]^2$ privato del disco aperto di raggio 1 centrato nell'origine.
2. Il disco di raggio 4 centrato nell'origine privato dei dischi aperti di raggio 1 centrati in $(2, 0)$ e $(-2, 0)$.
3. Il semidisco $\{ (x, y) : x^2 + y^2 \le 1, \ y \ge 0 \}$.
:::

::: exercise exr:green-cycloid-area {level=2}
1. Usa la @prop:area-line-integral per trovare l'area dell'ellisse $(3\cos t, 2\sin t)$ in due modi: con $\int x \, dy$ e con $-\int y \, dx$.
2. Un arco della cicloide è $(t - \sin t, \ 1 - \cos t)$ per $0 \le t \le 2\pi$. Trova l'area della regione compresa tra questo arco e l'asse $x$. Fai attenzione al verso del bordo.
:::

::: exercise exr:green-astroid {level=2}
L'astroide è la curva $(\cos^3 t, \ \sin^3 t)$ per $0 \le t \le 2\pi$. Dimostra che l'area interna è $3\pi/8$.
:::

::: exercise exr:green-shoelace-practice {level=2}
1. Calcola l'area del quadrilatero di vertici $(1, 0)$, $(5, 1)$, $(4, 4)$ e $(0, 3)$, in quest'ordine, con la formula dei lacci delle scarpe.
2. Verifica il risultato: taglia il quadrilatero in due triangoli con una diagonale e calcola le loro aree con i determinanti.
3. Che cosa restituisce la formula se si prendono i vertici nell'ordine $(1, 0)$, $(4, 4)$, $(5, 1)$, $(0, 3)$? Disegna questo poligono.
:::

::: exercise exr:green-flux-practice {level=2}
Sia $\mathbf{F} = (x^3, y^3)$ e sia $C$ la circonferenza unitaria, percorsa in senso antiorario.

1. Calcola il flusso $\int_C \mathbf{F} \cdot \mathbf{n} \, ds$ direttamente, con la normale esterna $\mathbf{n} = (\cos t, \sin t)$.
2. Calcolalo di nuovo con la @prop:green-flux-form.
:::

::: exercise exr:green-annulus-zero {level=2}
Sia $\mathbf{F} = \big( \ln(x^2 + y^2), \ 0 \big)$ su $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ e sia $A$ la corona circolare $1 \le \lVert \mathbf{x} \rVert \le 2$.

1. Calcola $\operatorname{curl} \mathbf{F}$ e $\iint_A \operatorname{curl} \mathbf{F} \, dA$.
2. Calcola gli integrali di linea di $\mathbf{F}$ lungo le due circonferenze di raggio 1 e 2, percorse in senso antiorario, e verifica l'@eq:green-annulus.
:::

::: exercise exr:green-shoelace-compute {level=2 compute=true}
Scrivi un programma per l'@alg:shoelace, oppure usa la funzione `Area` degli esempi.

1. Calcola l'area del poligono inscritto nell'ellisse $(2\cos t, \sin t)$ con vertici in $t_k = 2\pi k/m$ per $m = 8, 16, 32, 64$, e il suo errore rispetto a $2\pi$.
2. Dimostra che quest'area è $m \sin(2\pi/m)$ e spiega perché l'errore diminuisce di un fattore circa 4 quando $m$ raddoppia.
:::

::: exercise exr:green-angle-field {level=3}
Sia $\mathbf{A}$ il campo angolare dell'@eq:green-angle-field.

1. Calcola $\int_C \mathbf{A} \cdot d\mathbf{r}$ direttamente, dove $C$ è il bordo del quadrato $[-1, 1]^2$, percorso in senso antiorario. Usa la simmetria del quadrato.
2. Spiega perché il teorema di Green per il quadrato non dà 0, benché $\operatorname{curl} \mathbf{A} = 0$ in ogni punto in cui $\mathbf{A}$ è definito.
3. Sia $C'$ il bordo del quadrato $[1, 2] \times [-1, 1]$. Trova $\int_{C'} \mathbf{A} \cdot d\mathbf{r}$ senza calcolare.
:::

::: exercise exr:green-curl-limit {level=3}
Sia $\mathbf{F}$ di classe $C^1$ su un insieme aperto $U$, sia $\mathbf{p} \in U$ e sia $R_h$ il quadrato di lato $h$ con centro $\mathbf{p}$. Dimostra l'@eq:green-curl-limit: mostra che
$$ \Big| \frac{1}{h^2} \int_{\partial R_h} \mathbf{F} \cdot d\mathbf{r} - \operatorname{curl} \mathbf{F}(\mathbf{p}) \Big| \le \max_{\mathbf{q} \in R_h} \big| \operatorname{curl} \mathbf{F}(\mathbf{q}) - \operatorname{curl} \mathbf{F}(\mathbf{p}) \big| $$
e che il secondo membro tende a 0 per $h \to 0$.
:::

::: exercise exr:green-identities {level=3}
Sia $D$ una regione per cui vale il teorema di Green, e sia $\mathbf{n}$ il versore normale esterno su $\partial D$. Siano $u$ e $v$ di classe $C^2$ su un insieme aperto che contiene $D$, sia $\Delta v = v_{xx} + v_{yy}$ e sia $\partial v / \partial n = \nabla v \cdot \mathbf{n}$.

1. Applica la @prop:green-flux-form al campo $u \nabla v$ per dimostrare la prima identità di Green
$$ \iint_D \big( u \, \Delta v + \nabla u \cdot \nabla v \big) \, dA = \int_{\partial D} u \, \frac{\partial v}{\partial n} \, ds . $$
2. Deduci la seconda identità di Green $\iint_D (u \, \Delta v - v \, \Delta u) \, dA = \int_{\partial D} \big( u \, \partial v / \partial n - v \, \partial u / \partial n \big) \, ds$.
3. Supponi che $\Delta u = 0$ su $D$ e $u = 0$ su $\partial D$. Dimostra che $u = 0$ su $D$.
:::

::: exercise exr:green-zero-curl {level=3}
Sia $\mathbf{F} = (P, Q)$ di classe $C^1$ su $\mathbb{R}^2$ con $\operatorname{curl} \mathbf{F} = 0$. Definisci $f(x, y)$ come l'integrale di linea di $\mathbf{F}$ lungo il cammino da $(0, 0)$ a $(x, 0)$ e poi a $(x, y)$, due segmenti paralleli agli assi.

1. Usa il teorema di Green per i rettangoli per mostrare che $f(x, y)$ è anche l'integrale di linea lungo il cammino da $(0, 0)$ a $(0, y)$ e poi a $(x, y)$.
2. Dimostra che $\nabla f = \mathbf{F}$.
3. Dove non funziona il ragionamento per il campo angolare su $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$?
:::

::: exercise exr:green-planimeter {level=3 compute=true}
Simula un planimetro lineare, come nella @sec:green-area, oppure usa la funzione `Planimeter` degli esempi.

1. Fai percorrere al tracciatore una volta il quadrato $[1, 2] \times [-1, 0]$ con un braccio di lunghezza $L = 3$. Verifica che $L$ volte la rotazione della ruota sia vicino a 1.
2. Trasla lo stesso quadrato in $[1, 2] \times [1, 2]$ e ripeti. Il risultato dipende dalla posizione del quadrato?
3. Fai percorrere al tracciatore il quadrato due volte, poi una volta in senso orario. Che cosa mostra lo strumento e perché?
:::

::: exercise exr:green-rectangle-lean {level=3 lean=true}
Mathlib dimostra la forma del flusso del teorema di Green su un rettangolo come `MeasureTheory.integral2_divergence_prod_of_hasFDerivAt` [@mathlib2026]. In questo enunciato il piano è `ℝ × ℝ` e il campo è una coppia di funzioni `f g : ℝ × ℝ → E`. L'integrale doppio è un integrale iterato `∫ x in a₁..b₁, ∫ y in a₂..b₂, _` e il termine di bordo è una somma di quattro integrali sui lati. Applicalo a $f = Q$ e $g = -P$ per enunciare e dimostrare il @thm:green-rectangle in Lean, per funzioni reali $P$ e $Q$ differenziabili in ogni punto di $\mathbb{R}^2$ con derivate continue.
:::

::: lean exr:green-rectangle-lean
:::

::: exercise exr:green-pick {level=4 source=pick1899}
Un poligono reticolare è un poligono i cui vertici hanno coordinate intere. Sia $P$ un poligono reticolare il cui bordo è una curva chiusa semplice, con $I$ punti reticolari interni e $B$ punti reticolari sul bordo. Dimostra il teorema di Pick:
$$ \operatorname{area}(P) = I + \frac{B}{2} - 1 . $$
Dimostra prima il teorema per un triangolo reticolare senza altri punti reticolari oltre ai vertici, e mostra che un triangolo di questo tipo ha area $1/2$. Poi taglia un poligono reticolare generico in triangoli di questo tipo e conta. Pick pubblicò il teorema nel 1899 [@pick1899].
:::
