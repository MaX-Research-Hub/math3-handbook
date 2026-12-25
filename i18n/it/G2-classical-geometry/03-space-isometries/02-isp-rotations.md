---
title: Rotazioni dello spazio
source: content/G2-classical-geometry/03-space-isometries/02-isp-rotations.md
source_hash: "4045f573"
translator: agent
reviewed_by: ""
---

Tieni una palla con il centro fermo, falla ruotare attorno a una direzione, poi attorno a una seconda. Alla fine la palla è ruotata attorno a una sola terza direzione. La composizione di due rotazioni attorno a rette per $0$ è una rotazione attorno a una retta per $0$, e in questa sezione lo dimostriamo. Lo strumento è un autovettore di una matrice ortogonale.

::: theorem thm:isp-euler (Teorema di rotazione di Eulero) {lean="none: the proof is long and is left to a later pass"}
Ogni matrice $A$ in $SO(3)$ è una rotazione $R_{\mathbf{u}, \theta}$ attorno a una retta per $0$, con un versore $\mathbf{u}$ e un angolo $\theta$ con $0 \le \theta \le \pi$. Se $A \ne I$, i vettori fissati da $A$ sono esattamente i multipli di $\mathbf{u}$.
:::

::: proof
Troviamo prima un vettore fisso. Poiché $A^{\mathsf{T}} A = I$,
$$A - I = A (I - A^{\mathsf{T}}) = A (I - A)^{\mathsf{T}}.$$
Prendiamo i determinanti, con $\det A = 1$: $\det(A - I) = \det(I - A) = (-1)^3 \det(A - I)$. Quindi $\det(A - I) = 0$ ed esiste un versore $\mathbf{u}$ tale che $A\mathbf{u} = \mathbf{u}$.

Il piano $\mathbf{u}^\perp$ dei vettori perpendicolari a $\mathbf{u}$ è portato in sé: se $x \cdot \mathbf{u} = 0$ allora $Ax \cdot \mathbf{u} = Ax \cdot A\mathbf{u} = x \cdot \mathbf{u} = 0$. Scegliamo una base ortonormale $\mathbf{v}, \mathbf{w}$ di $\mathbf{u}^\perp$ con $\mathbf{v} \times \mathbf{w} = \mathbf{u}$. Nella base $\mathbf{v}, \mathbf{w}, \mathbf{u}$ la matrice di $A$ è
$$\begin{pmatrix} B & 0 \\ 0 & 1 \end{pmatrix},$$
dove $B$ è una matrice ortogonale $2 \times 2$ con $\det B = \det A = 1$. Per la @prop:ipl-o2, $B$ è una matrice di rotazione $R_\theta$, quindi $A = R_{\mathbf{u}, \theta}$. Se $\theta$ appartiene a $(\pi, 2\pi)$, sostituiamo $\mathbf{u}$ con $-\mathbf{u}$ e $\theta$ con $2\pi - \theta$. Così si ottiene $0 \le \theta \le \pi$.

Se $A \ne I$ allora $\theta \ne 0$, quindi $R_\theta - I$ è invertibile e $A$ non fissa alcun vettore non nullo di $\mathbf{u}^\perp$. Un vettore fisso $a\mathbf{u} + x$ con $x$ in $\mathbf{u}^\perp$ soddisfa $Ax = x$, quindi $x = 0$.
:::

::: definition def:isp-axis (Asse e angolo)
Per $A \ne I$ in $SO(3)$, la retta $\mathbb{R}\mathbf{u}$ del @thm:isp-euler è l'**asse di rotazione** di $A$, e $\theta$ è il suo angolo.
:::

::: lean def:isp-axis
:::

La @fig:isp-euler mostra una rotazione di questo tipo. La dimostrazione ha una seconda conseguenza. In dimensione dispari lo stesso trucco con il determinante trova l'autovalore $1$, quindi una rotazione di $\mathbb{R}^3$ fissa sempre una retta. In $\mathbb{R}^2$ e $\mathbb{R}^4$ può fissare solo $0$.

::: figure fig:isp-euler {fig=g2-isp-euler width=0.55}
Una rotazione dello spazio attorno all'asse $\mathbb{R}\mathbf{u}$. Il piano perpendicolare a $\mathbf{u}$ ruota in sé dell'angolo $\theta$, e un punto $x$ si muove su una circonferenza attorno all'asse fino ad $Ax$.
:::

## L'asse e l'angolo dalla matrice

::: proposition prop:isp-trace-angle (L'angolo dalla traccia)
Sia $A = R_{\mathbf{u}, \theta}$ in $SO(3)$. Allora
$$\operatorname{tr} A = 1 + 2 \cos\theta,$$
e l'asse è lo spazio nullo di $A - I$ quando $A \ne I$. Inoltre
$$(a_{32} - a_{23},\; a_{13} - a_{31},\; a_{21} - a_{12}) = 2 \sin\theta \; \mathbf{u}.$$
:::

::: proof
La traccia non cambia al variare della base (@prop:similar-trace), e nella base $\mathbf{v}, \mathbf{w}, \mathbf{u}$ la diagonale è $\cos\theta$, $\cos\theta$, $1$. Lo spazio nullo di $A - I$ è la retta dei vettori fissi, per il @thm:isp-euler. Per l'ultima formula, sia $K$ la matrice dell'applicazione $x \mapsto \mathbf{u} \times x$. Nella base $\mathbf{v}, \mathbf{w}, \mathbf{u}$ si ha $\mathbf{u} \times \mathbf{v} = \mathbf{w}$ e $\mathbf{u} \times \mathbf{w} = -\mathbf{v}$, quindi in quella base $A - A^{\mathsf{T}} = 2 \sin\theta \, K$. Entrambi i membri sono matrici di applicazioni lineari, e il prodotto vettoriale è lo stesso in ogni base ortonormale con $\mathbf{v} \times \mathbf{w} = \mathbf{u}$. Quindi $A - A^{\mathsf{T}} = 2\sin\theta\, K$ anche nella base canonica. Nella base canonica
$$K = \begin{pmatrix} 0 & -u_3 & u_2 \\ u_3 & 0 & -u_1 \\ -u_2 & u_1 & 0 \end{pmatrix},$$
e gli elementi sotto la diagonale danno la formula.
:::

::: lean prop:isp-trace-angle
:::

Quando $0 < \theta < \pi$ l'ultima formula dà $\mathbf{u}$ con il segno corretto. Quando $\theta = \pi$ dà $0$, ma in tal caso $A = 2\mathbf{u}\mathbf{u}^{\mathsf{T}} - I$, e ogni colonna non nulla di $A + I$ è un multiplo di $\mathbf{u}$.

::: example ex:isp-cyclic
La matrice di permutazione
$$C = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$$
manda $\mathbf{e}_1 \mapsto \mathbf{e}_2 \mapsto \mathbf{e}_3 \mapsto \mathbf{e}_1$. La sua traccia è $0$, quindi $\cos\theta = -1/2$ e $\theta = 2\pi/3$. Il vettore della proposizione è $(1, 1, 1)$, quindi l'asse è la retta per $(1, 1, 1)$ e, vista da quel punto, la rotazione avviene in senso antiorario di $2\pi/3$.
:::

La rotazione con un dato asse e un dato angolo ha una formula chiusa.

::: theorem thm:isp-rodrigues (Formula di Rodrigues)
Sia $\mathbf{u}$ un versore. La rotazione di angolo $\theta$ attorno a $\mathbf{u}$ è
$$R_{\mathbf{u}, \theta}\, x = \cos\theta \; x + \sin\theta \; (\mathbf{u} \times x) + (1 - \cos\theta)(\mathbf{u} \cdot x)\, \mathbf{u}.$$
Come matrice, $R_{\mathbf{u}, \theta} = I + \sin\theta \, K + (1 - \cos\theta) K^2$, con $K$ come nella @prop:isp-trace-angle.
:::

::: proof
Scriviamo $x = (\mathbf{u} \cdot x)\mathbf{u} + x_\perp$ con $x_\perp$ in $\mathbf{u}^\perp$. La rotazione fissa la prima componente. Nel piano $\mathbf{u}^\perp$ il vettore $\mathbf{u} \times x_\perp$ è $x_\perp$ ruotato di $\pi/2$ in senso positivo, poiché $\mathbf{u} \times \mathbf{v} = \mathbf{w}$ e $\mathbf{u} \times \mathbf{w} = -\mathbf{v}$. Quindi la rotazione manda $x_\perp$ in $\cos\theta \, x_\perp + \sin\theta \, (\mathbf{u} \times x_\perp)$. Usiamo ora $x_\perp = x - (\mathbf{u} \cdot x)\mathbf{u}$ e $\mathbf{u} \times x_\perp = \mathbf{u} \times x$. Per la forma matriciale, $K^2 x = \mathbf{u} \times (\mathbf{u} \times x) = (\mathbf{u} \cdot x)\mathbf{u} - x$.
:::

::: lean thm:isp-rodrigues
:::

## Rotazioni da riflessioni

::: proposition prop:isp-two-reflections (Due riflessioni rispetto a piani) {lean="none: the proof is long and is left to a later pass"}
Siano $\Pi_1$ e $\Pi_2$ piani. Se si intersecano lungo una retta $\ell$ con angolo $\varphi$, allora $\sigma_{\Pi_2} \sigma_{\Pi_1}$ è la rotazione attorno a $\ell$ di angolo $2\varphi$. Se sono paralleli, è la traslazione del doppio del vettore da $\Pi_1$ a $\Pi_2$.
:::

::: proof
Per piani incidenti, poniamo un punto di $\ell$ in $0$ e prendiamo la base $\mathbf{v}, \mathbf{w}, \mathbf{u}$ con $\mathbf{u}$ lungo $\ell$. Entrambe le riflessioni fissano $\mathbf{u}$ e ciascuna manda $\mathbf{u}^\perp$ in sé. Su $\mathbf{u}^\perp$ sono le riflessioni rispetto alle rette dove i piani incontrano $\mathbf{u}^\perp$, e tali rette si intersecano con angolo $\varphi$. Per la @prop:ipl-two-reflections il loro prodotto è la rotazione di $\mathbf{u}^\perp$ di angolo $2\varphi$. Per piani paralleli, prendiamo $\mathbf{n}$ normale a entrambi. Le due riflessioni cambiano solo la coordinata lungo $\mathbf{n}$, e su quella retta sono riflessioni rispetto a due punti a distanza $d$. Il loro prodotto è lo spostamento di $2d$.
:::

Quindi ogni rotazione è un prodotto di due riflessioni, rispetto a due piani qualsiasi per il suo asse con angolo pari alla metà dell'angolo di rotazione. Questo spiega il fatto enunciato all'inizio. Siano $A$ e $A'$ rotazioni attorno ad assi per $0$, e sia $\Pi$ un piano che contiene entrambi gli assi. Scriviamo $A' = \sigma_\Pi \sigma_{\Pi_1}$ e $A = \sigma_{\Pi_2} \sigma_\Pi$, con $\Pi_1$ per l'asse di $A'$ e $\Pi_2$ per l'asse di $A$. Allora $AA' = \sigma_{\Pi_2} \sigma_\Pi \sigma_\Pi \sigma_{\Pi_1} = \sigma_{\Pi_2} \sigma_{\Pi_1}$. I piani $\Pi_1$ e $\Pi_2$ passano per $0$, quindi $AA'$ è una rotazione attorno alla loro retta comune.

## La classificazione

::: theorem thm:isp-classification (Classificazione delle isometrie dello spazio) {lean="none: the proof is long and is left to a later pass"}
Ogni isometria diretta dello spazio è l'identità, una traslazione, una rotazione attorno a una retta o un moto elicoidale. Ogni isometria opposta è una riflessione rispetto a un piano, una glissoriflessione o una rotoriflessione.
:::

::: proof
Sia $f(x) = Ax + b$. Sia prima $\det A = 1$. Se $A = I$, allora $f$ è l'identità o una traslazione. Altrimenti $A = R_{\mathbf{u}, \theta}$ con $\theta \ne 0$ per il @thm:isp-euler. Scriviamo $b = t\mathbf{u} + b_\perp$ con $b_\perp$ in $\mathbf{u}^\perp$. Su $\mathbf{u}^\perp$ l'applicazione $I - A$ è invertibile, quindi esiste $c$ in $\mathbf{u}^\perp$ tale che $c - Ac = b_\perp$. Allora
$$f(x) = A(x - c) + c + t\mathbf{u}.$$
L'applicazione $x \mapsto A(x - c) + c$ è la rotazione attorno alla retta per $c$ nella direzione $\mathbf{u}$. Se $t = 0$ questa è $f$; se $t \ne 0$, allora $f$ è questa rotazione seguita dalla traslazione di vettore $t\mathbf{u}$ lungo l'asse, un moto elicoidale.

Ora sia $\det A = -1$. Allora $-A$ è in $SO(3)$, quindi $-A = R_{\mathbf{u}, \alpha}$ per il @thm:isp-euler, e $A = R_{\mathbf{u}, \alpha + \pi} M$, dove $M$ è la matrice di riflessione $I - 2\mathbf{u}\mathbf{u}^{\mathsf{T}}$ rispetto al piano $\mathbf{u}^\perp$. Poniamo $\theta = \alpha + \pi$. Se $\theta \equiv 0$, allora $A = M$ fissa il piano $\mathbf{u}^\perp$. Scriviamo $b = t\mathbf{u} + b_\perp$. L'applicazione $x \mapsto Mx + t\mathbf{u}$ è la riflessione rispetto al piano $\mathbf{u} \cdot x = t/2$, quindi $f$ è una riflessione se $b_\perp = 0$ e una glissoriflessione altrimenti. Se $\theta \not\equiv 0$, gli autovalori di $A$ sono $-1$ ed $e^{\pm i\theta}$, quindi $I - A$ è invertibile e $f$ ha un unico punto fisso $c$ con $c - Ac = b$. Allora $f(x) = A(x - c) + c$ è la rotazione di angolo $\theta$ attorno alla retta per $c$ nella direzione $\mathbf{u}$, seguita dalla riflessione rispetto al piano per $c$ perpendicolare ad essa.
:::

Il teorema dà il numero di riflessioni che serve a ogni tipo. Per la @prop:isp-two-reflections un prodotto di due riflessioni è una rotazione o una traslazione. Un moto elicoidale non fissa alcun punto e non è una traslazione, quindi richiede quattro riflessioni. Una glissoriflessione e una rotoriflessione non sono riflessioni, quindi ne richiedono tre.

::: check chk:isp-rotations
1. Trova l'asse e l'angolo della matrice con righe $(0, -1, 0)$, $(1, 0, 0)$, $(0, 0, 1)$.
2. Una matrice in $SO(3)$ ha traccia $-1$. Qual è il suo angolo, e quanto vale il suo quadrato?
3. L'applicazione $(x, y, z) \mapsto (-y, x, z + 1)$ è una rotazione o un moto elicoidale?
:::
