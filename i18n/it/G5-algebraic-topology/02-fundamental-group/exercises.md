---
title: Esercizi
source: content/G5-algebraic-topology/02-fundamental-group/exercises.md
source_hash: "20e16366"
translator: agent
reviewed_by: ""
---

::: exercise exr:fgrp-star-shaped {level=1}
Un insieme $A \subseteq \mathbb{R}^n$ è stellato rispetto a $a \in A$ quando il segmento da $a$ a ogni punto di $A$ appartiene ad $A$. Dimostra che $A$ è semplicemente connesso. Scrivi l'omotopia di cammini da un laccio in $a$ al laccio costante. Tratta poi un laccio in un altro punto $x_0$ con il @thm:fgrp-basepoint.
:::

::: exercise exr:fgrp-power-degree {level=1}
Sia $n \ge 1$. Dimostra che $\omega_n \simeq_p \omega_1 \cdot \omega_1 \cdots \omega_1$, con $n$ fattori, cosicché $[\omega_1]^n = [\omega_n]$. Sia $g \colon S^1 \to S^1$ l'applicazione $g(z) = z^n$ in notazione complessa, per $n \in \mathbb{Z}$. Dimostra che $g \circ \omega_1 = \omega_n$, e che $g_*$ è la moltiplicazione per $n$ su $\pi_1(S^1, (1, 0)) \cong \mathbb{Z}$. Per quali valori di $n$ l'applicazione $g_*$ è un isomorfismo?
:::

::: exercise exr:fgrp-torus-meridian {level=1}
Sia $a$ il meridiano dell'@ex:fgrp-torus-loops. Per quali interi $m$ e $n$ il laccio $(\omega_m, \omega_n)$ è omotopo come cammino a $a$? Dimostra che il laccio $s \mapsto (\omega_1(s), \omega_1(2s(1 - s)))$ è omotopo come cammino a $a$, e che lo stesso vale per il laccio che percorre $a \cdot b$ e poi $\bar{b}$.
:::

::: exercise exr:fgrp-punctured-plane {level=1}
Calcola il grado attorno a $0$ dell'ellisse $\gamma(s) = (3 \cos 2\pi s, \sin 2\pi s)$, e il grado attorno a $0$ del laccio $\gamma - (5, 0)$. Dimostra che due lacci in $\mathbb{R}^2 \setminus \{ 0 \}$ nel punto $(1, 0)$ sono omotopi come cammini esattamente quando hanno lo stesso grado attorno a $0$.
:::

::: exercise exr:fgrp-lean-circle {level=1 lean=true}
Dimostra in Lean che il gruppo fondamentale della circonferenza è $\mathbb{Z}$. In Mathlib la circonferenza è `AddCircle (1 : ℝ)`, la retta modulo $1$, e il gruppo fondamentale in `x` è `FundamentalGroup (AddCircle (1 : ℝ)) x`. È un gruppo moltiplicativo, quindi $\mathbb{Z}$ compare come `Multiplicative ℤ`.

```lean
import Mathlib.Topology.Covering.FundamentalGroupCircle

example (x : AddCircle (1 : ℝ)) :
    Nonempty (FundamentalGroup (AddCircle (1 : ℝ)) x ≃* Multiplicative ℤ) := by
  sorry
```
:::

::: exercise exr:fgrp-basepoint-iso {level=2}
Sia $h$ un cammino da $x_0$ a $x_1$ e $k$ un cammino da $x_1$ a $x_2$. Dimostra che $\beta_{h \cdot k} = \beta_k \circ \beta_h$, e che $\beta_h$ è l'identità quando $h$ è un laccio con $[h] = 1$. Deduci ancora una volta che $\beta_h$ è un isomorfismo, con inverso $\beta_{\bar{h}}$. Scrivi le omotopie di cammini che usi in ogni passaggio.
:::

::: exercise exr:fgrp-product-group {level=2}
Scrivi la dimostrazione della @prop:fgrp-product con tutte le omotopie di cammini. Calcola poi $\pi_1$ del toro $(S^1)^n$ di dimensione $n$, di $S^1 \times S^2$, di $S^1 \times D^2$ e del cilindro $S^1 \times I$. Quali di questi spazi sono semplicemente connessi?
:::

::: exercise exr:fgrp-abelian-basepoint {level=2}
Sia $X$ connesso per archi. Dimostra che $\pi_1(X, x_0)$ è abeliano esattamente quando $\beta_h = \beta_{h'}$ per due cammini qualsiasi $h$ e $h'$ da $x_0$ a $x_1$, per ogni punto $x_1$.
:::

::: exercise exr:fgrp-topological-group {level=2}
Sia $G$ un gruppo topologico (@def:spq-topological-group) con elemento identità $e$. Per lacci $f$ e $g$ in $e$ poni $(f \ast g)(s) = f(s) g(s)$, il prodotto in $G$. Dimostra che $f \cdot g \simeq_p f \ast g \simeq_p g \cdot f$. Scrivi $f \cdot g$ come $(f \cdot c_e) \ast (c_e \cdot g)$. Concludi che $\pi_1(G, e)$ è abeliano, e verifica il fatto per $S^1 \subseteq \mathbb{C}$ e per il toro.
:::

::: exercise exr:fgrp-simply-connected-paths {level=2}
Dimostra che uno spazio connesso per archi $X$ è semplicemente connesso esattamente quando due cammini qualsiasi in $X$ con gli stessi estremi sono omotopi come cammini.
:::

::: exercise exr:fgrp-mobius-boundary {level=2}
Sia $M$ il nastro di Möbius dell'@ex:htpy-mobius, con la sua circonferenza centrale $C$ e il suo bordo $E$, immagine dei due lati $y = \pm 1$. Dimostra che $E$ è una circonferenza, e che un laccio che percorre una volta $E$ è omotopo in $M$ a un laccio che percorre due volte $C$. Deduci che l'inclusione $E \to M$ induce la moltiplicazione per $2$ su $\mathbb{Z}$, e che non esiste una retrazione di $M$ su $E$.
:::

::: exercise exr:fgrp-compute-polygons {level=2 compute=true}
Usa le funzioni `Steps`, `Crossings` e `Signs` del pacchetto Go `winding` su questi lacci poligonali. Il primo è il quadrato con vertici $(-0.8, -1.1)$, $(-0.8, 0.9)$, $(1.2, 0.9)$ e $(1.2, -1.1)$, in questo ordine. Poi prendi il pentagramma dell'@ex:fgrp-pentagram, e lo stesso pentagramma ruotato in modo che un vertice sia in $(1, 0)$. Poi prendi il poligono di $\omega_3$ con $12$ vertici e quello di $\omega_{-2}$ con $9$ vertici. L'ultimo è il quadrato con vertici $(2, -1)$, $(2, 1)$, $(3, 1)$ e $(3, -1)$. Fornisci i gradi, le somme degli angoli e il numero di intersezioni verso l'alto e verso il basso. Poi spiega perché il poligono di $\omega_n$ con $m$ vertici ha grado $n$ solo quando $m > 2|n|$.
:::

::: exercise exr:fgrp-homotopy-lifting {level=3}
Dai una seconda dimostrazione dell'esistenza nella @prop:fgrp-homotopy-lifting, con una formula che non richiede una griglia. Scegli $\delta > 0$ tale che $|F(z) - F(z')| < 2$ quando $|z - z'| < \delta$, e un intero $N > \sqrt{2} / \delta$. Per $z \in I \times I$ poni $z_k = (k/N) z$. Poni
$$ \tilde{F}(z) = \tilde{x}_0 + \frac{1}{2\pi} \sum_{k=0}^{N-1} \sigma(F(z_k), F(z_{k+1})) , $$
con l'angolo orientato $\sigma$ dell'@eq:fgrp-step. Dimostra che $\tilde{F}$ è continua e che $p \circ \tilde{F} = F$.
:::

::: exercise exr:fgrp-borsuk-ulam {level=3}
1. Un'applicazione $h \colon S^1 \to S^1$ è pari quando $h(-z) = h(z)$ per ogni $z$. Dimostra, come nella dimostrazione del @lem:fgrp-odd-degree, che un'applicazione pari ha grado pari. Fornisci un'applicazione pari di grado $2$.
2. Verifica un passaggio della dimostrazione del @thm:fgrp-borsuk-ulam-two. Dimostra che la proiezione $(x_1, x_2, x_3) \mapsto (x_1, x_2)$ manda l'emisfero superiore chiuso omeomorficamente su $D^2$, e deduci che la restrizione $h$ della dimostrazione ha grado $0$.
3. Deduci che se $S^2$ è l'unione di tre insiemi chiusi $F_1$, $F_2$, $F_3$, uno di essi contiene due punti antipodali. Usa l'applicazione $x \mapsto (d(x, F_1), d(x, F_2))$.
:::

::: exercise exr:fgrp-sphere {level=3}
Dimostra la @prop:fgrp-sphere. Prima mostra che $S^n$ è connesso per archi per $n \ge 1$. Poi segui il piano dopo l'enunciato. Dimostra che la proiezione centrale $x \mapsto x / (x \cdot v)$ manda l'emisfero aperto $\{ x : x \cdot v > 0 \}$ omeomorficamente sul piano $\{ y : y \cdot v = 1 \}$ e manda archi di circonferenze massime in segmenti. Dimostra che un'unione finita di circonferenze massime non copre $S^n$ quando $n \ge 2$.
:::

::: exercise exr:fgrp-no-fixed-point {level=3}
Sia $g \colon S^1 \to S^1$ un'applicazione senza punti fissi. Dimostra che $g$ è omotopa all'applicazione antipodale $z \mapsto -z$, con un'omotopia che muove $g(z)$ lungo l'arco da $g(z)$ a $-z$ che evita $z$. Deduci che $\deg g = 1$. Mostra inoltre che un'applicazione $S^1 \to S^1$ di grado diverso da $1$ ha un punto fisso.
:::

::: exercise exr:fgrp-poincare {level=4 source=poincare1895}
 Nella Sezione 12 di *Analysis situs*, Poincaré segue i valori di diverse funzioni dei punti di una varietà che hanno più di un valore. Quando il punto percorre un contorno chiuso e ritorna, i valori vengono permutati o cambiati, e questi cambiamenti formano un gruppo. Scrivi ciò nel linguaggio di questo capitolo per $X = \mathbb{C} \setminus \{ 0 \}$. Prosegui $\log z$ lungo un laccio $\gamma$ in $1$, partendo dal valore $0$, e mostra che ritorna con il valore $2\pi i \deg \gamma$. Prosegui $\sqrt{z}$ nello stesso modo, e mostra che ritorna moltiplicato per $(-1)^{\deg \gamma}$. Deduci due omomorfismi da $\pi_1(X, 1)$, su $\mathbb{Z}$ e su $\{ \pm 1 \}$, e spiega perché un gruppo di cambiamenti di questo tipo è sempre un quoziente di $\pi_1$.
:::

::: exercise exr:fgrp-borsuk-antipodes {level=4 source=borsuk1933}
Borsuk dimostrò nel 1933 che se $S^n$ è l'unione di $n + 1$ insiemi chiusi, uno di essi contiene due punti antipodali. La parte 3 dell'@exr:fgrp-borsuk-ulam dimostra il caso $n = 2$. Mostra che il numero $n + 1$ è il migliore possibile per $n = 2$: proietta le quattro facce di un tetraedro regolare centrato in $0$ su $S^2$ dal centro. Mostra che nessuno dei quattro insiemi chiusi contiene due punti antipodali. Poi mostra che ogni applicazione $S^2 \to \mathbb{R}^2$ con $f(-x) = -f(x)$ ha uno zero.
:::
