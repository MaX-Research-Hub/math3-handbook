---
title: Circolazione e flusso
source: content/N2-multivariable-calculus/13-green/06-green-flux.md
source_hash: "c7473a1e"
translator: agent
reviewed_by: ""
---

Pensa a un campo vettoriale $\mathbf{F}$ nel piano come alla velocità di un sottile strato di fluido. Una curva chiusa nel fluido dà due numeri. Il primo misura quanto il fluido scorre lungo la curva, e il secondo misura quanto fluido attraversa la curva. Il teorema di Green fornisce un integrale doppio per ciascuno dei due.

## Circolazione

Sia $\boldsymbol{\gamma}$ una curva chiusa regolare con il versore tangente $\mathbf{T}$, e sia $ds$ l'elemento di lunghezza d'arco. Allora $d\mathbf{r} = \mathbf{T} \, ds$, quindi
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot \mathbf{T} \, ds . $$
L'integrando è la componente del campo lungo la curva. L'integrale è la [circolazione]{.idx} di $\mathbf{F}$ attorno a $\boldsymbol{\gamma}$. In questo linguaggio il teorema di Green dice che la circolazione attorno a $\partial D$ è l'integrale del rotore scalare su $D$:
$$ \int_{\partial D} \mathbf{F} \cdot \mathbf{T} \, ds = \iint_D \operatorname{curl} \mathbf{F} \, dA . $$ {#eq:green-circulation}

Applichiamo questo a un quadratino $R_h$ di lato $h$ con centro $\mathbf{p}$. Il rotore scalare è continuo, quindi su $R_h$ differisce da $\operatorname{curl} \mathbf{F}(\mathbf{p})$ di una quantità piccola quando $h$ è piccolo. Così
$$ \operatorname{curl} \mathbf{F}(\mathbf{p}) = \lim_{h \to 0} \frac{1}{h^2} \int_{\partial R_h} \mathbf{F} \cdot \mathbf{T} \, ds . $$ {#eq:green-curl-limit}
Il rotore scalare in un punto è la circolazione per unità di area attorno al punto. Una piccola ruota a palette immersa nel fluido in $\mathbf{p}$ ruota in senso antiorario quando $\operatorname{curl} \mathbf{F}(\mathbf{p}) > 0$ e in senso orario quando è negativo. La @fig:green-circulation-cells mostra come le circolazioni dei quadratini si sommano alla circolazione lungo il bordo.

Un campo può far girare la ruota a palette senza scorrere in cerchio. Il flusso di taglio $\mathbf{F} = (y, 0)$ sposta il fluido verso destra sopra l'asse $x$ e verso sinistra sotto l'asse. Le sue linee di flusso sono rette, ma $\operatorname{curl} \mathbf{F} = 0 - 1 = -1$. Una ruota a palette sente una corrente più veloce sul lato superiore che su quello inferiore, quindi ruota in senso orario. Viceversa, il campo angolare dell'@eq:green-angle-field scorre in cerchio, ma il suo rotore scalare è 0 lontano dall'origine.

## Flusso

Per una curva che percorre in senso antiorario il bordo di una regione, il versore normale uscente dalla regione è $\mathbf{T}$ ruotato di un quarto di giro in senso orario:
$$ \mathbf{n} = (T_2, -T_1) . $$
Infatti, $\mathbf{T}$ ruotato in senso antiorario punta nella regione per la @def:positively-oriented-boundary, quindi $\mathbf{n}$ è il vettore opposto a quello.

::: definition def:flux-plane (Flusso attraverso una curva)
Sia $\boldsymbol{\gamma}$ una curva chiusa regolare con il versore tangente $\mathbf{T}$ e la normale $\mathbf{n} = (T_2, -T_1)$, e sia $\mathbf{F} = (P, Q)$ continuo sulla sua immagine. Il **flusso** di $\mathbf{F}$ attraverso $\boldsymbol{\gamma}$ è
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot \mathbf{n} \, ds = \int_{\boldsymbol{\gamma}} P \, dy - Q \, dx . $$
:::

::: lean def:flux-plane
:::

Le due forme coincidono: $\mathbf{T} \, ds = (dx, dy)$, quindi $\mathbf{n} \, ds = (dy, -dx)$, e $\mathbf{F} \cdot \mathbf{n} \, ds = P \, dy - Q \, dx$. Se $\mathbf{F}$ è la velocità del fluido, $\mathbf{F} \cdot \mathbf{n} \, ds$ è l'area di fluido che attraversa un elemento di lunghezza $ds$ della curva per unità di tempo, contata positivamente quando fluisce verso l'esterno.

::: definition def:divergence-plane (Divergenza nel piano)
Sia $\mathbf{F} = (P, Q)$ un campo vettoriale di classe $C^1$ su un insieme aperto $U \subseteq \mathbb{R}^2$. La **divergenza** di $\mathbf{F}$ è la funzione
$$ \operatorname{div} \mathbf{F} = \frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} \quad \text{su } U . $$
:::

::: lean def:divergence-plane
:::

::: proposition prop:green-flux-form (Teorema di Green in forma di flusso)
Siano $D$ e $\mathbf{F} = (P, Q)$ come nel @thm:green-general, e sia $\mathbf{n}$ il versore normale di $\partial D$ uscente da $D$. Allora
$$ \int_{\partial D} \mathbf{F} \cdot \mathbf{n} \, ds = \iint_D \operatorname{div} \mathbf{F} \, dA . $$ {#eq:green-flux}
:::

::: proof
Applichiamo il teorema di Green al campo $\mathbf{G} = (-Q, P)$, che è $\mathbf{F}$ ruotato di un quarto di giro in senso antiorario. Il suo rotore scalare è $\partial P / \partial x - \partial (-Q) / \partial y = \operatorname{div} \mathbf{F}$, e il suo integrale di linea è $\int_{\partial D} -Q \, dx + P \, dy$, il flusso di $\mathbf{F}$ attraverso $\partial D$.
:::

::: lean prop:green-flux-form
:::

Nella @fig:green-flux-boundary il campo $\mathbf{F}(x, y) = (x, y)/2$ attraversa il bordo di un disco. La sua divergenza è $1/2 + 1/2 = 1$, quindi il flusso è l'area del disco.

::: figure fig:green-flux-boundary {fig=n2-flux-boundary width=0.7}
Il campo $\mathbf{F}(x, y) = (x, y)/2$ e il disco di raggio $1.5$. In otto punti del bordo il campo è disegnato a colori. Lì è uguale a $0.75 \, \mathbf{n}$, dove $\mathbf{n}$ è il versore normale uscente. Il campo fluisce verso l'esterno del disco ovunque, e la sua divergenza è 1 in ogni punto, quindi il flusso è l'area $2.25\pi$ del disco.
:::

Lo stesso ragionamento del rotore dà il significato della divergenza. È il flusso uscente da un quadratino per unità di area:
$$ \operatorname{div} \mathbf{F}(\mathbf{p}) = \lim_{h \to 0} \frac{1}{h^2} \int_{\partial R_h} \mathbf{F} \cdot \mathbf{n} \, ds . $$
Dove $\operatorname{div} \mathbf{F} > 0$ il fluido si diffonde a partire da una sorgente, e dove $\operatorname{div} \mathbf{F} < 0$ confluisce in un pozzo. Un fluido incomprimibile e senza sorgenti ha $\operatorname{div} \mathbf{F} = 0$, e allora il flusso attraverso ogni curva chiusa che è bordo di una regione in $U$ è 0.

::: example ex:green-radial-rotation (Un campo radiale e un campo di rotazione)
Per il campo radiale $\mathbf{F} = (x, y)$ si ha $\operatorname{div} \mathbf{F} = 2$ e $\operatorname{curl} \mathbf{F} = 0$. Sulla circonferenza di raggio $r$ il campo è $r\mathbf{n}$, quindi il flusso è $r \cdot 2\pi r = 2\pi r^2$, che è il doppio dell'area. La circolazione è 0, poiché $\mathbf{F} \cdot \mathbf{T} = 0$.

Per il campo di rotazione $\mathbf{G} = (-y, x)$ i ruoli si invertono: $\operatorname{div} \mathbf{G} = 0$ e $\operatorname{curl} \mathbf{G} = 2$. Sulla circonferenza il campo è $r\mathbf{T}$, quindi il flusso è 0 e la circolazione è $2\pi r^2$.
:::

::: check chk:green-flux
1. Calcola $\operatorname{div} \mathbf{F}$ e $\operatorname{curl} \mathbf{F}$ per $\mathbf{F} = (x^2 - y, \ xy)$.
2. Calcola il flusso di $\mathbf{F} = (x^3, y^3)$ attraverso il bordo del quadrato $[0, 1]^2$ usando la @prop:green-flux-form.
:::
