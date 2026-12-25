---
title: La formula di Liouville
source: content/N4-ordinary-differential-equations/04-dependence/05-dep-liouville.md
source_hash: "a2e78ea6"
translator: agent
reviewed_by: ""
---

La derivata $D\varphi_t(\boldsymbol{\xi})$ di un flusso è una matrice, e il suo determinante dice come l'applicazione all'istante $t$ cambia i volumi vicino a $\boldsymbol{\xi}$. Questo determinante soddisfa un'equazione lineare del primo ordine, il cui coefficiente è la divergenza del campo. Il pendolo dell'@ex:dep-variational-pendulum aveva $\det X(1.5) = 1$, e la formula di questa sezione lo spiega.

## Il determinante di una soluzione di un sistema lineare

Cominciamo da un fatto sui sistemi lineari che il Capitolo 5 userà di nuovo. Sia $A(t)$ una funzione continua su un intervallo $J$, a valori matrici $n \times n$. Ricorda che la traccia $\operatorname{tr} B$ di una matrice quadrata è la somma dei suoi elementi diagonali.

::: lemma lem:dep-det (Il determinante di una soluzione)
Sia $X \colon J \to \mathbb{R}^{n \times n}$ una soluzione di $X' = A(t) X$. Allora
$$ \frac{d}{dt} \det X(t) = \operatorname{tr} A(t) \, \det X(t) , \qquad \text{quindi} \qquad \det X(t) = \det X(t_0) \exp \int_{t_0}^t \operatorname{tr} A(s) \, ds . $$ {#eq:dep-det}
:::

::: proof
Mostriamo prima che $\det(I + hB) = 1 + h \operatorname{tr} B + O(h^2)$ per $h \to 0$, per una matrice fissata $B$. Il determinante è una somma di prodotti di $n$ elementi, uno per ogni riga e ogni colonna. Il prodotto degli elementi diagonali è $\prod_i (1 + h b_{ii}) = 1 + h \sum_i b_{ii} + O(h^2)$. Ognuno degli altri prodotti contiene almeno due elementi fuori diagonale, e ciascuno di questi ha il fattore $h$, quindi è $O(h^2)$.

Ora fissiamo $t$. Poiché $X$ è derivabile, $X(t + h) = X(t) + hA(t)X(t) + E(h)$ con $E(h)/h \to 0$, quindi $X(t + h) = \big(I + hA(t)\big) X(t) + E(h)$. Il determinante è un polinomio negli elementi, quindi è derivabile, e
$$ \det X(t + h) = \det\big( (I + hA(t)) X(t) \big) + o(h) = \big( 1 + h \operatorname{tr} A(t) \big) \det X(t) + o(h) . $$
Sottraiamo $\det X(t)$, dividiamo per $h$ e facciamo tendere $h \to 0$. Questa è la prima formula. La seconda è la soluzione dell'equazione lineare $u' = \operatorname{tr} A(t)\, u$ con $u = \det X$.
:::

In particolare $\det X(t)$ è sempre $0$ oppure non è mai $0$. Una matrice soluzione invertibile in un istante è invertibile in tutti gli istanti. Per una matrice costante $A$ e $X(t) = e^{tA}$ il lemma dà
$$ \det e^{tA} = e^{t \operatorname{tr} A} . $$ {#eq:dep-det-exp}

## La formula per un flusso

Per un campo $\mathbf{f} = (f_1, \dots, f_n)$ di classe $C^1$ la traccia della matrice jacobiana è la [[divergence|divergenza]]:
$$ \operatorname{div} \mathbf{f} = \operatorname{tr} D\mathbf{f} = \frac{\partial f_1}{\partial x_1} + \dots + \frac{\partial f_n}{\partial x_n} . $$
N2 l'aveva definita nel piano (@def:divergence-plane), e la formula è la stessa in $\mathbb{R}^n$.

::: theorem thm:dep-liouville (La formula di Liouville)
Sia $\mathbf{f}$ di classe $C^1$ sull'insieme aperto $W \subseteq \mathbb{R}^n$, con flusso $\varphi$ su $\Omega$. Allora per $(t, \boldsymbol{\xi}) \in \Omega$
$$ \det D\varphi_t(\boldsymbol{\xi}) = \exp \int_0^t \operatorname{div} \mathbf{f}\big( \varphi_s(\boldsymbol{\xi}) \big) \, ds . $$ {#eq:dep-liouville}
:::

::: proof
Per il @thm:dep-differentiable, $D\varphi_t(\boldsymbol{\xi}) = X(t)$, dove $X$ risolve l'equazione variazionale con $A(s) = D\mathbf{f}(\varphi_s(\boldsymbol{\xi}))$ e $X(0) = I$. Qui $\operatorname{tr} A(s) = \operatorname{div} \mathbf{f}(\varphi_s(\boldsymbol{\xi}))$ e $\det X(0) = 1$. Applichiamo il @lem:dep-det.
:::

Chiamiamo l'@eq:dep-liouville e l'@eq:dep-det **la formula di Liouville**. Per un sistema $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ che dipende dal tempo, la stessa dimostrazione dà $\det D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi}) = \exp \int_{t_0}^t \operatorname{div}_{\mathbf{x}} \mathbf{f}(s, \mathbf{x}(s; \boldsymbol{\xi})) \, ds$, con la divergenza nella variabile $\mathbf{x}$.

Il membro di destra dell'@eq:dep-liouville è positivo. Quindi la derivata di ogni applicazione all'istante $t$ ha determinante positivo: un flusso non capovolge lo spazio.

## Volume

Il determinante jacobiano di un'applicazione ne misura la variazione di volume (@thm:change-of-variables). Con la formula di Liouville questo diventa un enunciato sul flusso.

::: proposition prop:dep-volume (Il volume di una regione mobile)
Sia $\mathbf{f}$ di classe $C^1$ su $W$, sia $t$ un istante e sia $D \subseteq W_t$ compatto e misurabile secondo Jordan. Allora
$$ \operatorname{vol} \varphi_t(D) = \int_D \exp \Big( \int_0^t \operatorname{div} \mathbf{f}\big( \varphi_s(\boldsymbol{\xi}) \big) \, ds \Big) \, d\boldsymbol{\xi} . $$
In particolare:

1. Se $\operatorname{div} \mathbf{f} = 0$ su $W$, allora $\operatorname{vol} \varphi_t(D) = \operatorname{vol} D$.
2. Se $\operatorname{div} \mathbf{f} = c$ è costante, allora $\operatorname{vol} \varphi_t(D) = e^{ct} \operatorname{vol} D$.
3. Se $\operatorname{div} \mathbf{f} \le -c < 0$ su $W$, allora $\operatorname{vol} \varphi_t(D) \le e^{-ct} \operatorname{vol} D$ per $t \ge 0$.
:::

::: proof
L'applicazione all'istante $t$ è un diffeomorfismo dell'insieme aperto $W_t$ su $W_{-t}$ (@sec:dep-differentiable). Il @thm:change-of-variables con la funzione $1$ dà $\operatorname{vol} \varphi_t(D) = \int_D |\det D\varphi_t|$. Sostituiamo l'@eq:dep-liouville, che è positiva. I tre casi seguono dalle maggiorazioni dell'integrando.
:::

Il volume varia alla velocità $\frac{d}{dt} \operatorname{vol} \varphi_t(D) = \int_{\varphi_t(D)} \operatorname{div} \mathbf{f}$, l'integrale della divergenza sulla regione mobile. Questo è l'@exr:dep-volume-rate, ed è coerente con il significato della divergenza in N2 come velocità con cui un campo crea area per unità di area.

## Campi che conservano il volume

Il pendolo $x' = v$, $v' = -\sin x$ ha divergenza $\partial v/\partial x + \partial(-\sin x)/\partial v = 0$. Quindi il suo flusso conserva l'area, il che spiega $\det X(1.5) = 1$ nell'@ex:dep-variational-pendulum. Lo stesso vale per ogni sistema
$$ x' = \frac{\partial H}{\partial v}(x, v) , \qquad v' = -\frac{\partial H}{\partial x}(x, v) $$ {#eq:dep-hamilton-form}
con una funzione $H$ di classe $C^2$, poiché la sua divergenza è $\partial^2 H / \partial x \partial v - \partial^2 H / \partial v \partial x = 0$. Il pendolo è di questa forma con $H = \tfrac12 v^2 - \cos x$, e così anche ogni equazione $x'' = g(x)$, con $H = \tfrac12 v^2 - G(x)$ e $G' = g$. Un sistema della forma @eq:dep-hamilton-form è un sistema hamiltoniano, e il Capitolo 10 li studia. La funzione $H$ è un primo integrale (@def:exu-first-integral), quindi le orbite stanno sulle sue curve di livello, e il flusso conserva l'area.

L'attrito elimina la seconda proprietà. Il pendolo smorzato $x' = v$, $v' = -\sin x - cv$ ha divergenza $-c$, e per la @prop:dep-volume il suo flusso moltiplica le aree per $e^{-ct}$. La @fig:dep-liouville mostra un disco di stati iniziali trasformato da entrambi i flussi. Senza attrito il disco viene stirato lungo le curve di livello di $H$, ma la sua area resta la stessa. Con $c = 0.4$ il disco si rimpicciolisce, e la sua area diminuisce del fattore $e^{-0.6} \approx 0.55$ a ogni passo di $1.5$ unità di tempo.

::: figure fig:dep-liouville {fig=n4-dep-liouville width=0.85}
Un disco di raggio $0.4$ centrato in $(0, 1.5)$ e le sue immagini sotto il flusso agli istanti $1.5$, $3$ e $4.5$. Le curve grigie sono curve di livello di $H = \tfrac12 v^2 - \cos x$. Nel pendolo senza attrito le immagini sono stirate, e ciascuna ha area $0.503$, quella del disco. Nel pendolo con attrito $c = 0.4$ le aree sono $0.276$, $0.151$ e $0.083$, cioè $0.503 e^{-0.4t}$.
:::

Un flusso che conserva il volume non può avere un equilibrio che attira tutti i punti di una palla che lo circonda, perché allora una palla verrebbe portata in una palla più piccola, con volume minore.

::: example ex:dep-liouville-linear (Un sistema lineare piano)
Per $\mathbf{x}' = A\mathbf{x}$ con $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ la divergenza è $a + d = \operatorname{tr} A$. Un punto di sella come $x' = x$, $y' = -y$ conserva l'area, e un fuoco con $\operatorname{tr} A < 0$ riduce le aree del fattore $e^{t \operatorname{tr} A}$.
:::

::: check chk:dep-liouville
1. Calcola $\det e^{tA}$ per $A = \begin{bmatrix} 1 & 2 \\ 3 & -4 \end{bmatrix}$ senza calcolare $e^{tA}$.
2. Il flusso di $x' = y$, $y' = x - x^3 - y$ conserva l'area? Trova l'area dell'immagine del quadrato unitario a $t = 2$.
3. Perché $\det D\varphi_t(\boldsymbol{\xi})$ non è mai negativo?
:::
