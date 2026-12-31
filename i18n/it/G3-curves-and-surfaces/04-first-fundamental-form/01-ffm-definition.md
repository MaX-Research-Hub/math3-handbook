---
title: La prima forma fondamentale
source: content/G3-curves-and-surfaces/04-first-fundamental-form/01-ffm-definition.md
source_hash: "a560ecbc"
translator: agent
reviewed_by: ""
---

Una superficie eredita il prodotto scalare di $\mathbb{R}^3$ su ogni piano tangente. In una carta questo prodotto scalare diventa una matrice $2 \times 2$ di funzioni, e tutte le misure di questo capitolo vengono da qui.

## La forma e i suoi coefficienti

Il piano tangente $T_{\mathbf{p}}S$ della @def:rsf-tangent-plane è un piano per $\mathbf{0}$ in $\mathbb{R}^3$, quindi il [[inner-product|prodotto scalare]] $\langle \mathbf{w}_1, \mathbf{w}_2 \rangle = \mathbf{w}_1 \cdot \mathbf{w}_2$ di $\mathbb{R}^3$ si restringe a questo piano.

::: definition def:ffm-first-fundamental-form (Prima forma fondamentale)
Sia $S$ una superficie regolare e $\mathbf{p} \in S$. La **prima forma fondamentale** di $S$ in $\mathbf{p}$ è la [[quadratic-form|forma quadratica]] $I_{\mathbf{p}}(\mathbf{w}) = \langle \mathbf{w}, \mathbf{w} \rangle = \lVert \mathbf{w} \rVert^2$ su $T_{\mathbf{p}}S$.
:::

::: lean def:ffm-first-fundamental-form
:::

La forma $I_{\mathbf{p}}$ determina il prodotto scalare su $T_{\mathbf{p}}S$ con $2\langle \mathbf{w}_1, \mathbf{w}_2 \rangle = I_{\mathbf{p}}(\mathbf{w}_1 + \mathbf{w}_2) - I_{\mathbf{p}}(\mathbf{w}_1) - I_{\mathbf{p}}(\mathbf{w}_2)$. Chiamiamo prima forma fondamentale tutti e due.

Sia $\mathbf{x} \colon U \to S$ una parametrizzazione con $\mathbf{x}(u, v) = \mathbf{p}$. Per il @thm:rsf-tangent-plane ogni $\mathbf{w} \in T_{\mathbf{p}}S$ è della forma $a\,\mathbf{x}_u + b\,\mathbf{x}_v$ per un'opportuna coppia $(a, b)$, e
$$ I_{\mathbf{p}}(a\,\mathbf{x}_u + b\,\mathbf{x}_v) = E a^2 + 2F ab + G b^2 , \qquad E = \langle \mathbf{x}_u, \mathbf{x}_u \rangle , \quad F = \langle \mathbf{x}_u, \mathbf{x}_v \rangle , \quad G = \langle \mathbf{x}_v, \mathbf{x}_v \rangle . $$ {#eq:ffm-efg}
Le tre funzioni lisce $E$, $F$, $G$ su $U$ sono i **coefficienti della prima forma fondamentale** nella carta $\mathbf{x}$. In forma matriciale,
$$ I_{\mathbf{p}}(\mathbf{w}) = \begin{pmatrix} a & b \end{pmatrix} M \begin{pmatrix} a \\ b \end{pmatrix} , \qquad M = \begin{pmatrix} E & F \\ F & G \end{pmatrix} = J^{\mathsf{T}} J , $$ {#eq:ffm-matrix}
dove $J$ è la matrice $3 \times 2$ con colonne $\mathbf{x}_u$ e $\mathbf{x}_v$. Le colonne sono indipendenti, quindi $M$ è [[positive-definite|definita positiva]]. Il suo determinante è
$$ EG - F^2 = \lVert \mathbf{x}_u \rVert^2 \lVert \mathbf{x}_v \rVert^2 - \langle \mathbf{x}_u, \mathbf{x}_v \rangle^2 = \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert^2 > 0 . $$ {#eq:ffm-gram}
L'uguaglianza centrale è l'identità di Lagrange per il [[cross-product|prodotto vettoriale]]. L'@exr:ffm-lean la verifica in Lean. I libri classici scrivono la forma come $ds^2 = E\,du^2 + 2F\,du\,dv + G\,dv^2$, il quadrato della lunghezza di un passo piccolo $(du, dv)$ nei parametri.

## Primi esempi

::: example ex:ffm-plane (Il piano e il cilindro)
1. La carta $\mathbf{x}(u, v) = \mathbf{p}_0 + u\,\mathbf{e}_1 + v\,\mathbf{e}_2$ di un piano, con $\mathbf{e}_1$, $\mathbf{e}_2$ ortonormali, ha $E = 1$, $F = 0$, $G = 1$.
2. Il piano in [[polar-coordinates|coordinate polari]], $\mathbf{x}(r, \theta) = (r\cos\theta, r\sin\theta, 0)$ con $r > 0$, ha $\mathbf{x}_r = (\cos\theta, \sin\theta, 0)$ e $\mathbf{x}_\theta = (-r\sin\theta, r\cos\theta, 0)$. Quindi $E = 1$, $F = 0$ e $G = r^2$.
3. Il cilindro $\mathbf{x}(u, v) = (\cos u, \sin u, v)$ ha $\mathbf{x}_u = (-\sin u, \cos u, 0)$ e $\mathbf{x}_v = (0, 0, 1)$. Quindi $E = 1$, $F = 0$, $G = 1$, come per il piano.
:::

La stessa superficie ha coefficienti diversi in carte diverse, come mostra il piano. Due superfici diverse possono avere gli stessi coefficienti, come mostrano il piano e il cilindro. La @sec:ffm-isometries spiega questo secondo fatto.

::: example ex:ffm-sphere (La sfera)
La carta dell'@eq:rsf-spherical con longitudine $\theta$ e latitudine $\varphi$ ha $\mathbf{x}_\theta = (-\cos\varphi\sin\theta, \cos\varphi\cos\theta, 0)$ e $\mathbf{x}_\varphi = (-\sin\varphi\cos\theta, -\sin\varphi\sin\theta, \cos\varphi)$. Quindi
$$ E = \cos^2\varphi , \qquad F = 0 , \qquad G = 1 . $$ {#eq:ffm-sphere}
Un passo $d\varphi$ lungo un meridiano ha lunghezza $d\varphi$, e un passo $d\theta$ lungo un parallelo ha lunghezza $\cos\varphi\,d\theta$, poiché il parallelo è una circonferenza di raggio $\cos\varphi$. La carta stereografica dell'@eq:rsf-stereo-inverse ha $E = G = 4/(1 + u^2 + v^2)^2$ e $F = 0$ per l'@eq:rsf-stereo-metric.
:::

## Superfici di rotazione, l'elicoide e il catenoide

::: proposition prop:ffm-revolution (Superfici di rotazione)
La carta dell'@eq:rsf-revolution di una superficie di rotazione con curva meridiana $(f(v), g(v))$ ha
$$ E = f^2 , \qquad F = 0 , \qquad G = f'^2 + g'^2 . $$
Se la curva meridiana ha velocità unitaria, allora $G = 1$.
:::

::: proof
Abbiamo $\mathbf{x}_u = (-f\sin u, f\cos u, 0)$ e $\mathbf{x}_v = (f'\cos u, f'\sin u, g')$. Quindi $E = f^2$, $F = -ff'\sin u\cos u + ff'\sin u\cos u = 0$ e $G = f'^2 + g'^2$.
:::

::: lean prop:ffm-revolution
:::

La sfera è il caso $f = \cos v$, $g = \sin v$, e il [[torus|toro]] con $f = A + R\cos v$ e $g = R\sin v$ ha $E = (A + R\cos v)^2$, $F = 0$ e $G = R^2$.

::: example ex:ffm-catenoid (Il catenoide e l'elicoide)
Il catenoide $\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ è la superficie di rotazione con $f = \cosh v$ e $g = v$. Per la @prop:ffm-revolution ha $E = \cosh^2 v$, $F = 0$ e $G = \sinh^2 v + 1 = \cosh^2 v$.

L'elicoide dell'@ex:rsf-ruled con $c = 1$ e con il parametro $\sinh v$ al posto di $v$ è $\mathbf{y}(u, v) = (\sinh v\cos u, \sinh v\sin u, u)$. Ha
$$ \mathbf{y}_u = (-\sinh v\sin u, \ \sinh v\cos u, \ 1) , \qquad \mathbf{y}_v = (\cosh v\cos u, \ \cosh v\sin u, \ 0) . $$
Quindi $E = \sinh^2 v + 1 = \cosh^2 v$, $F = 0$ e $G = \cosh^2 v$. Le due carte hanno gli stessi coefficienti.
:::

## Cambio di carta

Sia $\bar{\mathbf{x}} = \mathbf{x} \circ \boldsymbol{\phi}$ una seconda carta, dove $\boldsymbol{\phi}(\bar u, \bar v) = (u, v)$ è il cambio di parametri del @thm:rsf-change-of-parameters con la [[jacobian-matrix|matrice jacobiana]] $D\boldsymbol{\phi}$. La regola della catena dà $\bar J = J\,D\boldsymbol{\phi}$ per le matrici delle derivate parziali, quindi dall'@eq:ffm-matrix
$$ \bar M = (D\boldsymbol{\phi})^{\mathsf{T}} M \, D\boldsymbol{\phi} , \qquad \bar E \bar G - \bar F^2 = (EG - F^2) \, (\det D\boldsymbol{\phi})^2 . $$ {#eq:ffm-change}
Per il piano, $\boldsymbol{\phi}(r, \theta) = (r\cos\theta, r\sin\theta)$ trasforma la matrice identità $M$ nella matrice con diagonale $1, r^2$ dell'@ex:ffm-plane. La seconda formula dell'@eq:ffm-change è il motivo per cui le aree non dipendono dalla carta (@sec:ffm-area).

::: check chk:ffm-definition
1. Trova $E$, $F$, $G$ per la carta del grafico $\mathbf{x}(u, v) = (u, v, h(u, v))$.
2. Il cono $\mathbf{x}(r, \theta) = (r\cos\theta, r\sin\theta, r)$, $r > 0$, è una superficie di rotazione. Trova i suoi coefficienti.
:::
