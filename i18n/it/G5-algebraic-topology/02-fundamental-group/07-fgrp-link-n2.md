---
title: "Collegamento: numeri di avvolgimento"
source: content/G5-algebraic-topology/02-fundamental-group/07-fgrp-link-n2.md
source_hash: "b62d95a5"
translator: agent
reviewed_by: ""
---

N2 conta quante volte una curva chiusa gira attorno a un punto con un integrale di linea, mentre N5 e N10 contano le rotazioni di una curva o di un'applicazione della circonferenza unitaria nei loro modi rispettivi. Questa sezione mostra che tutti questi conteggi sono il grado della @sec:fgrp-circle. I capitoli successivi non ne dipendono.

## Il grado è il numero di avvolgimento {#sec:fgrp-link-winding link=N2,N5,N10}

N2 definisce il numero di avvolgimento $w(\boldsymbol{\gamma}, \mathbf{p})$ di una curva chiusa liscia a tratti $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$ attorno a un punto $\mathbf{p}$ esterno alla sua traccia come $1/2\pi$ volte l'integrale di linea del campo angolare (@def:winding-number, @eq:li-winding). Sia $\hat{\gamma}(s) = \boldsymbol{\gamma}(a + s(b - a)) - \mathbf{p}$, un laccio in $\mathbb{R}^2 \setminus \{ 0 \}$.

::: proposition prop:fgrp-winding-degree (Numero di avvolgimento e grado) {lean="none: the statement uses the winding number of a loop in the plane around a point, which Mathlib does not have"}
$w(\boldsymbol{\gamma}, \mathbf{p}) = \deg \hat{\gamma}$, il grado di $\hat{\gamma}$ attorno a $0$.
:::

::: proof
La dimostrazione del @thm:winding-integer costruisce una funzione continua $\theta \colon [a, b] \to \mathbb{R}$ tale che $\boldsymbol{\gamma}(t) - \mathbf{p} = r(t)(\cos\theta(t), \sin\theta(t))$, con $r(t) > 0$, e tale che $\theta(b) - \theta(a) = 2\pi \, w(\boldsymbol{\gamma}, \mathbf{p})$. Quindi $s \mapsto \theta(a + s(b - a)) / 2\pi$ è un sollevamento del laccio $\hat{\gamma} / |\hat{\gamma}|$, nel senso della @sec:fgrp-circle. Per la @def:fgrp-loop-degree il suo grado è $(\theta(b) - \theta(a)) / 2\pi = w(\boldsymbol{\gamma}, \mathbf{p})$.
:::

Quindi il grado estende il numero di avvolgimento alle curve chiuse continue, dove l'integrale di linea non ha significato. Spiega anche il comportamento di $w$. Muovi $\mathbf{p}$ lungo un cammino $\mathbf{q}(t)$ che non incontra la traccia. I lacci $\hat{\gamma}$ con $\mathbf{q}(t)$ al posto di $\mathbf{p}$ formano un'omotopia di lacci in $\mathbb{R}^2 \setminus \{ 0 \}$, quindi i loro gradi coincidono per il @lem:fgrp-degree-homotopy. Così $w(\boldsymbol{\gamma}, \cdot)$ è costante su ogni componente connessa per archi del complementare della traccia. Per la limaçon della @fig:li-winding-number assume i valori $2$, $1$ e $0$.

N5 conta gli zeri con l'indice $n(\gamma, a) = \frac{1}{2\pi i} \oint_\gamma dz / (z - a)$ della @def:cint-index. Per $a = 0$, scrivi $z = x + i y$. Allora $dz / z = (x \, dx + y \, dy) / (x^2 + y^2) + i (-y \, dx + x \, dy) / (x^2 + y^2)$. La parte reale è il gradiente di $\log |z|$, quindi il suo integrale lungo una curva chiusa è $0$, e la parte immaginaria è il campo angolare. Quindi $n(\gamma, 0) = w(\gamma, 0)$. Il principio dell'argomento (@thm:argp-argument-principle) dice allora, nella forma @eq:argp-winding, che il numero degli zeri meno i poli di $f$ all'interno di $\gamma$ è il grado del laccio $f \circ \gamma$ attorno a $0$. La dimostrazione del @cor:fgrp-algebra ha usato questo conteggio per un polinomio e una circonferenza grande, con omotopie al posto degli integrali.

N10 scrive la circonferenza unitaria come $\mathbb{S} = \mathbb{R}/\mathbb{Z}$ e definisce il grado $d$ di un'applicazione della circonferenza $f$ con un sollevamento $F$ con $F(x + 1) = F(x) + d$ (@def:orb-degree). Sotto l'omeomorfismo $\mathbb{S} \cong S^1$ di N10, indotto da $p$, la restrizione di $F$ a $I$ è un sollevamento del laccio $s \mapsto f(p(s))$. Quindi il grado di N10 è $F(1) - F(0)$, il grado di questo laccio.

::: example ex:fgrp-cubic (Conteggio degli zeri di una cubica)
Sia $g(z) = z^3 + \frac12 z$ e $\gamma_r(s) = r e^{2\pi i s}$. Sulla circonferenza $|z| = \frac12$ ottieni $|z^3| = \frac18 < \frac14 = |\frac12 z|$. Quindi $g_t(z) = t z^3 + \frac12 z$ non ha zeri sulla circonferenza per $t \in I$, e come nella dimostrazione del @cor:fgrp-algebra, $\deg(g \circ \gamma_{1/2}) = \deg(\frac12 \gamma_{1/2}) = 1$. Sulla circonferenza $|z| = 1$ ottieni $|\frac12 z| = \frac12 < 1 = |z^3|$, e l'omotopia $z^3 + \frac{t}{2} z$ dà $\deg(g \circ \gamma_1) = \deg \omega_3 = 3$. Per il principio dell'argomento, $g$ ha uno zero nel disco $|z| < \frac12$ e tre in $|z| < 1$, contati con ordine. Questo coincide con gli zeri $0$ e $\pm i / \sqrt{2}$, dove $1 / \sqrt{2} \approx 0.707$. Il confronto dei due termini è l'idea del teorema di Rouché (@thm:argp-rouche). Il test `TestCubicImage` prende $64$ punti di ogni curva immagine come laccio poligonale, e tutti e due gli algoritmi danno i gradi $1$ e $3$.
:::

::: check chk:fgrp-link-n2
1. Sia $\boldsymbol{\gamma}$ la curva che percorre due volte la circonferenza unitaria. Quanto valgono $w(\boldsymbol{\gamma}, (\tfrac12, 0))$ e $w(\boldsymbol{\gamma}, (2, 0))$?
2. Sia $f(z) = z^3$ e sia $\gamma$ la circonferenza unitaria. Qual è il grado di $f \circ \gamma$, e che cosa dice il principio dell'argomento?
:::
