---
title: Esercizi
source: content/G4-manifolds/11-frobenius/exercises.md
source_hash: "1d469a5c"
translator: agent
reviewed_by: ""
---

::: exercise exr:frb-contact-forms {level=1}
Calcola $\theta \wedge d\theta$ per $\theta = dz - x \, dy + y \, dx$ e per $\theta = dz - \frac{1}{2}(x \, dy - y \, dx)$. Quali di queste sono forme di contatto? Dimostra che la seconda non cambia per le rotazioni attorno all'asse $z$.
:::

::: exercise exr:frb-sphere-rank {level=1}
Sia $\mathcal{D}_p = p^\perp$ su $\mathbb{R}^n \setminus \{0\}$. Trova il suo rango e dai un riferimento locale vicino a $(0, \dots, 0, 1)$ con l'@eq:frb-kernel-frame.
:::

::: exercise exr:frb-which-involutive {level=1}
Quali tra $\ker dz$, $\ker(dz + x \, dx)$ e $\ker(dz + x \, dy)$ su $\mathbb{R}^3$ sono involutive? Trova le superfici integrali di quelli che lo sono.
:::

::: exercise exr:frb-graph-frame {level=2}
Sia $h$ una funzione liscia su $\mathbb{R}^2$ e sia $\mathcal{D}$ il campo di piani formato dai piani tangenti alle superfici $z = h(x, y) + c$.

1. Dimostra che $X = \partial/\partial x + h_x \, \partial/\partial z$ e $Y = \partial/\partial y + h_y \, \partial/\partial z$ formano un riferimento di $\mathcal{D}$ con $[X, Y] = 0$.
2. Il riferimento $L_x, L_y$ dei piani $p^\perp$ vicino a $(0, 0, 1)$ non commuta. Spiega perché la sua parentesi appartiene comunque ai piani, con il @thm:frb-integrable-involutive.
:::

::: exercise exr:frb-radial-planes {level=2}
1. Dimostra che i piani ortogonali al campo radiale $x \, \partial/\partial x + y \, \partial/\partial y + z \, \partial/\partial z$ su $\mathbb{R}^3 \setminus \{0\}$ sono involutivi, con la @prop:frb-form-criterion.
2. I piani ortogonali a $-y \, \partial/\partial x + x \, \partial/\partial y + \partial/\partial z$ su $\mathbb{R}^3$ sono involutivi?
:::

::: exercise exr:frb-steering {level=2}
Un'auto con angolo di sterzo $\psi$ ha configurazioni $(x, y, \varphi, \psi)$ con $\lvert \psi \rvert < \pi/2$. Per una distanza tra gli assi $\ell > 0$, i campi con cui avanza e sterza sono
$$ V = \cos\varphi \, \frac{\partial}{\partial x} + \sin\varphi \, \frac{\partial}{\partial y} + \frac{\tan\psi}{\ell} \frac{\partial}{\partial \varphi} , \qquad S = \frac{\partial}{\partial \psi} . $$
Calcola $[V, S]$ e $[V, [V, S]]$ e mostra che $V$, $S$ e queste due parentesi generano lo spazio tangente in ogni punto. Che cosa dice il @thm:frb-chow?
:::

::: exercise exr:frb-compat-exp {level=2}
Mostra che $u_x = u$, $u_y = u$ soddisfa l'@eq:frb-compatibility e trova la soluzione per $(0, 0, c)$ con il metodo della @prop:frb-total-equation. $u_x = u$, $u_y = 2u$ è compatibile?
:::

::: exercise exr:frb-rank-two {level=3}
Dai una dimostrazione diretta del @thm:frb-frobenius per un campo di piani involutivo $\mathcal{D}$ vicino a $0$ in $\mathbb{R}^3$.

1. Usa il @thm:vff-flow-box per ottenere coordinate con un campo $\partial/\partial y^1$ in $\mathcal{D}$ e un secondo campo $Y = a \, \partial/\partial y^2 + b \, \partial/\partial y^3$ in $\mathcal{D}$ con $(a, b) \ne 0$.
2. Mostra che $[\partial/\partial y^1, Y]$ è un multiplo di $Y$ e concludi che la retta generata da $(a, b)$ non dipende da $y^1$.
3. Raddrizza il campo $a \, \partial/\partial y^2 + b \, \partial/\partial y^3$ in $y^1 = 0$ nel piano di $(y^2, y^3)$ e completa la dimostrazione.
:::

::: exercise exr:frb-two-forms {level=3}
Siano $\theta^1$ e $\theta^2$ due $1$-forme su $M$ indipendenti in ogni punto e sia $\mathcal{D} = \ker\theta^1 \cap \ker\theta^2$. Dimostra che $\mathcal{D}$ è involutiva se e solo se $d\theta^a \wedge \theta^1 \wedge \theta^2 = 0$ per $a = 1, 2$. Mostra che questa è l'@eq:frb-differential-ideal per due forme.
:::

::: exercise exr:frb-leaf-space {level=3}
Sia $\mathcal{D}$ la distribuzione di Kronecker della @prop:frb-kronecker-leaves e sia $T^2/\mathcal{D}$ l'insieme delle sue foglie, con la topologia quoziente.

1. Per $\alpha$ razionale, mostra che $T^2/\mathcal{D}$ è omeomorfo a una circonferenza.
2. Per $\alpha$ irrazionale, mostra che gli unici insiemi aperti di $T^2/\mathcal{D}$ sono l'insieme vuoto e l'intero spazio.
3. Mostra che per $\alpha$ irrazionale le sole funzioni lisce su $T^2$ costanti su ogni foglia sono le costanti.
:::

::: exercise exr:frb-frobenius1877 {level=4 source=frobenius1877}
Frobenius trattò il problema di Pfaff: scrivere una $1$-forma con il minor numero possibile di funzioni [@frobenius1877].

1. Mostra che se $\theta = g \, dh$ con $g \ne 0$, allora $\theta \wedge d\theta = 0$.
2. Viceversa, sia $\theta$ priva di zeri e $\theta \wedge d\theta = 0$. Mostra che $\theta = g \, dh$ vicino a ogni punto, con una carta piatta di $\ker\theta$.
3. Mostra che $dz - y \, dx$ non è della forma $g \, dh$ vicino a nessun punto, ma è della forma $dh_1 - h_2 \, dh_3$.
:::

::: exercise exr:frb-deahna1840 {level=4 source=deahna1840}
Deahna diede la prima dimostrazione che un'equazione di Pfaff con le condizioni opportune ha varietà integrali [@deahna1840]. In $\mathbb{R}^3$, l'equazione $a \, dx + b \, dy + c \, dz = 0$ si sapeva che ha superfici integrali quando ha un fattore integrante.

1. Mostra che $\theta \wedge d\theta = 0$ per $\theta = a \, dx + b \, dy + c \, dz$ equivale a $F \cdot \operatorname{curl} F = 0$ con $F = (a, b, c)$.
2. Verifica questa condizione per $\theta = yz \, dx + 2xz \, dy + 3xy \, dz$ e trova una funzione $\mu$ tale che $\mu\theta$ sia esatta dove $xyz \ne 0$. Quali sono le superfici integrali?
3. Mostra che una $\theta$ priva di zeri con $\theta \wedge d\theta = 0$ ha un fattore integrante vicino a ogni punto, con l'@exr:frb-frobenius1877.
:::

::: exercise exr:frb-reeb1952 {level=4 source=reeb1952}
Reeb studiò le foglie vicino a una foglia compatta [@reeb1952]. Il suo teorema di stabilità dice che una foglia compatta con gruppo fondamentale finito ha un intorno che è unione di foglie compatte.

1. Nella foliazione di Reeb del toro pieno, mostra che ogni foglia interna è l'immagine di un'immersione iniettiva del disco aperto la cui chiusura contiene il toro di bordo.
2. Considera l'arco $x \in [0, 1]$, $y = 0$, $z = 0$, trasversale alle foglie. Segui una foglia dal punto $(x_0, 0, 0)$ per un giro completo attorno al toro e trova dove incontra di nuovo l'arco.
3. Spiega perché la foglia toroidale non contraddice il teorema di stabilità.
:::

::: exercise exr:frb-chow1939 {level=4 source=chow1939}
Chow dimostrò il @thm:frb-chow per sistemi di equazioni lineari alle derivate parziali [@chow1939]. Dimostralo direttamente per i piani di contatto.

1. Mostra che una curva tangente a $\ker(dz - y \, dx)$ che parte da $(0, 0, 0)$ raggiunge ogni punto $(a, b, c)$. Usa un segmento dell'ombra da $(0, 0)$ a $(a, b)$ e un laccio con l'area giusta.
2. Mostra che per una $\mathcal{D}$ involutiva i punti raggiunti da $p$ con curve tangenti a $\mathcal{D}$ appartengono alla foglia per $p$.
3. Su $\mathbb{R}^3$, trova una distribuzione di rango $2$ che non è involutiva e le cui parentesi non generano tutto lo spazio in ogni punto.
:::

::: exercise exr:frb-compute-surface {level=2 compute=true}
Usa `SolveXY` e `SolveYX` del pacchetto `examples/G4/frobenius`.

1. Per $u_x = yu$, $u_y = xu$, $u(0, 0) = 1$, confronta i due ordini con $e^{ab}$ su una griglia di punti $(a, b)$ in $[-1, 1]^2$. Come varia l'errore con il numero di passi?
2. Per i piani di contatto $z_x = y$, $z_y = 0$, tabula la differenza tra i due ordini in $(a, b)$ e confrontala con $ab$.
3. Per $u_x = u$, $u_y = x$, che non è compatibile, calcola la differenza tra i due ordini in $(a, b)$ per $a$ e $b$ piccoli. Mostra che `SolveXY` meno `SolveYX` è $-ab$ per il difetto $f_y + f_u g - g_x - g_u f$ in $0$, a meno di termini di ordine superiore, e verifica la stessa regola nella parte 2.
:::

::: exercise exr:frb-lean {level=2 lean=true}
L'identità di Jacobi, l'@eq:vff-jacobi, nella forma $[U, [V, W]] = [[U, V], W] + [V, [U, W]]$, dice che la parentesi con $U$ è una derivazione della parentesi. In Mathlib questo è `VectorField.leibniz_identity_lieBracket`, per campi $E \to E$ su uno spazio normato. Dimostra l'enunciato seguente usando questo risultato, in un file che apre il namespace `VectorField`.

```lean
example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {U V W : E → E} {x : E}
    (hU : ContDiffAt ℝ 2 U x) (hV : ContDiffAt ℝ 2 V x) (hW : ContDiffAt ℝ 2 W x) :
    lieBracket ℝ U (lieBracket ℝ V W) x =
      lieBracket ℝ (lieBracket ℝ U V) W x + lieBracket ℝ V (lieBracket ℝ U W) x := by
  sorry
```
:::

::: lean exr:frb-lean
:::
