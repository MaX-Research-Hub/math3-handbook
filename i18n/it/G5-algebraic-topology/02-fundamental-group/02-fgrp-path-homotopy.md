---
title: Omotopia di cammini
source: content/G5-algebraic-topology/02-fundamental-group/02-fgrp-path-homotopy.md
source_hash: "f504e6a8"
translator: agent
reviewed_by: ""
---

Questa sezione definisce le deformazioni di cammini che mantengono fissi gli estremi. Costruisce un prodotto di cammini e un inverso, e dimostra le leggi di un gruppo a meno di deformazione. Ogni legge deriva da una variazione di velocità lungo il cammino.

## Omotopia con estremi fissi

::: definition def:fgrp-path-homotopy (Omotopia di cammini)
Siano $f$ e $g$ cammini in $X$ da $x_0$ a $x_1$. Un'**omotopia di cammini** da $f$ a $g$ è un'applicazione $H \colon I \times I \to X$ tale che
$$ H(s, 0) = f(s) , \quad H(s, 1) = g(s) , \quad H(0, t) = x_0 , \quad H(1, t) = x_1 $$
per ogni $s, t \in I$. Quando esiste un'omotopia di cammini, $f$ e $g$ si dicono omotopi come cammini, e scriviamo $f \simeq_p g$.
:::

Un'omotopia di cammini è un'omotopia relativa a $\{ 0, 1 \}$ nel senso della @def:htpy-rel. Perciò $\simeq_p$ è una relazione di equivalenza sui cammini da $x_0$ a $x_1$, per l'osservazione dopo quella definizione. La classe di $f$ è la sua classe di omotopia $[f]$. La @fig:fgrp-path-homotopy rappresenta $H$ come un quadrato: il lato inferiore è $f$, quello superiore è $g$, e $H$ manda il lato sinistro in $x_0$ e quello destro in $x_1$. Ogni retta orizzontale $t = \text{cost}$ è un cammino da $x_0$ a $x_1$.

::: figure fig:fgrp-path-homotopy {fig=g5-fgrp-path-homotopy width=0.9}
Un'omotopia di cammini. (a) Il quadrato $I \times I$ con i suoi quattro lati: $f$ in basso, $g$ in alto, e i cammini costanti in $x_0$ e $x_1$ a sinistra e a destra. (b) L'immagine nel piano privo di un disco: i cammini $H(\cdot, t)$ scorrono da $f$ a $g$ con tutti e due gli estremi fissi. Non attraversano il buco.
:::

I cammini in un insieme convesso forniscono il primo esempio. Sia $C \subseteq \mathbb{R}^n$ convesso e siano $f$ e $g$ cammini in $C$ da $x_0$ a $x_1$. Coincidono in $0$ e in $1$, quindi per la @prop:htpy-convex l'omotopia rettilinea $H(s, t) = (1 - t) f(s) + t g(s)$ è un'omotopia di cammini. Due cammini qualsiasi in $C$ con gli stessi estremi sono omotopi come cammini.

## Prodotto e inverso

Sia $f$ un cammino da $x_0$ a $x_1$ e $g$ un cammino da $x_1$ a $x_2$. Il loro prodotto è il cammino da $x_0$ a $x_2$
$$ (f \cdot g)(s) = \begin{cases} f(2s) & 0 \le s \le \tfrac12 , \\ g(2s - 1) & \tfrac12 \le s \le 1 . \end{cases} $$ {#eq:fgrp-product}
percorre prima $f$ e poi $g$, ognuno a velocità doppia. In $s = \tfrac12$ tutte e due le formule danno $x_1$, quindi $f \cdot g$ è continuo per il lemma di incollaggio (@thm:tmap-pasting). L'inverso di $f$ è il cammino $\bar{f}(s) = f(1 - s)$ da $x_1$ a $x_0$.

::: lemma lem:fgrp-product-classes (Le classi si moltiplicano)
Se $f \simeq_p f'$ e $g \simeq_p g'$, e $f(1) = g(0)$, allora $f \cdot g \simeq_p f' \cdot g'$ e $\bar{f} \simeq_p \bar{f'}$.
:::

::: proof
Sia $F$ un'omotopia di cammini da $f$ a $f'$ e $G$ una da $g$ a $g'$. Poni $H(s, t) = F(2s, t)$ per $s \le \tfrac12$ e $H(s, t) = G(2s - 1, t)$ per $s \ge \tfrac12$. In $s = \tfrac12$ tutte e due danno $f(1) = g(0)$, poiché $F$ e $G$ fissano gli estremi. Quindi $H$ è continua per il lemma di incollaggio, ed è un'omotopia di cammini da $f \cdot g$ a $f' \cdot g'$. L'applicazione $(s, t) \mapsto F(1 - s, t)$ è un'omotopia di cammini da $\bar{f}$ a $\bar{f'}$.
:::

Perciò il prodotto $[f] [g] = [f \cdot g]$ e l'inverso $[f]^{-1} = [\bar{f}]$ delle classi di omotopia sono ben definiti.

## Le leggi per riparametrizzazione

Un cammino $f$ percorso a un'altra velocità è $f \circ \varphi$, dove $\varphi \colon I \to I$ è un'applicazione con $\varphi(0) = 0$ e $\varphi(1) = 1$. Non cambia la classe.

::: lemma lem:fgrp-reparametrize (Variazione di velocità)
Sia $f$ un cammino e sia $\varphi \colon I \to I$ un'applicazione con $\varphi(0) = 0$ e $\varphi(1) = 1$. Allora $f \circ \varphi \simeq_p f$.
:::

::: proof
L'intervallo $I$ è convesso, e $\varphi$ coincide con $\mathrm{id}_I$ in $0$ e in $1$. Per la @prop:htpy-convex l'applicazione $(s, t) \mapsto (1 - t) \varphi(s) + t s$ è un'omotopia da $\varphi$ a $\mathrm{id}_I$ relativa a $\{ 0, 1 \}$. Composta con $f$, dà un'omotopia di cammini da $f \circ \varphi$ a $f$.
:::

::: proposition prop:fgrp-path-laws (Le leggi per i cammini)
Sia $f$ un cammino da $x$ a $y$, $g$ un cammino da $y$ a $z$ e $h$ un cammino da $z$ a $u$. Allora

1. $(f \cdot g) \cdot h \simeq_p f \cdot (g \cdot h)$;
2. $c_x \cdot f \simeq_p f \simeq_p f \cdot c_y$;
3. $f \cdot \bar{f} \simeq_p c_x$ e $\bar{f} \cdot f \simeq_p c_y$.
:::

::: proof
1. Sia $\varphi$ l'applicazione lineare su $[0, \tfrac14]$, $[\tfrac14, \tfrac12]$ e $[\tfrac12, 1]$, con $\varphi(0) = 0$, $\varphi(\tfrac14) = \tfrac12$, $\varphi(\tfrac12) = \tfrac34$ e $\varphi(1) = 1$. Su $[0, \tfrac14]$ sia $(f \cdot g) \cdot h$ sia $(f \cdot (g \cdot h)) \circ \varphi$ valgono $f(4s)$. Su $[\tfrac14, \tfrac12]$ tutti e due valgono $g(4s - 1)$, e su $[\tfrac12, 1]$ tutti e due valgono $h(2s - 1)$. Perciò $(f \cdot g) \cdot h = (f \cdot (g \cdot h)) \circ \varphi$, e si applica il @lem:fgrp-reparametrize.
2. Sia $\varphi(s) = \max(0, 2s - 1)$. Allora $c_x \cdot f = f \circ \varphi$. Sia $\psi(s) = \min(2s, 1)$. Allora $f \cdot c_y = f \circ \psi$.
3. Poni
$$ H(s, t) = \begin{cases} f(2s(1 - t)) & 0 \le s \le \tfrac12 , \\ f((2 - 2s)(1 - t)) & \tfrac12 \le s \le 1 . \end{cases} $$
In $s = \tfrac12$ tutte e due danno $f(1 - t)$, quindi $H$ è continua. Vale $H(s, 0) = (f \cdot \bar{f})(s)$, $H(s, 1) = x$ e $H(0, t) = H(1, t) = x$. Quindi $H$ è un'omotopia di cammini da $f \cdot \bar{f}$ a $c_x$. All'istante $t$ il cammino percorre $f$ fino a $f(1 - t)$ e poi ritorna indietro. La seconda affermazione è la prima applicata a $\bar{f}$, poiché l'inverso di $\bar{f}$ è $f$.
:::

La @fig:fgrp-associativity rappresenta nel quadrato l'omotopia della parte 1. Il lato inferiore è diviso in $\tfrac14$ e $\tfrac12$ e quello superiore in $\tfrac12$ e $\tfrac34$. Lungo i segmenti che uniscono i punti di divisione, l'omotopia percorre lo stesso punto di $f$, $g$ o $h$, così il quadrato si spezza in tre pezzi, uno per ogni cammino.

::: figure fig:fgrp-associativity {fig=g5-fgrp-associativity width=0.75}
L'omotopia da $(f \cdot g) \cdot h$ in basso a $f \cdot (g \cdot h)$ in alto. I segmenti obliqui uniscono i punti di divisione $\tfrac14$ e $\tfrac12$ ai punti $\tfrac12$ e $\tfrac34$. Ogni retta orizzontale percorre a turno $f$, $g$ e $h$, con le velocità determinate dai tre pezzi del quadrato.
:::

Le tre leggi dicono che le classi di omotopia si compongono come le frecce di una categoria in cui ogni freccia è invertibile, un gruppoide nel senso di F6. La Sezione 2.3 considera i lacci in un punto, dove il prodotto è sempre definito.

::: check chk:fgrp-path-homotopy
1. Sia $f(s) = (\cos \pi s, \sin \pi s)$ e $g(s) = (\cos \pi s, -\sin \pi s)$, due cammini da $(1, 0)$ a $(-1, 0)$. Sono omotopi come cammini in $\mathbb{R}^2$? L'omotopia rettilinea resta in $\mathbb{R}^2 \setminus \{ 0 \}$?
2. $(f \cdot g) \cdot h$ è uguale a $f \cdot (g \cdot h)$ come applicazione? In quale punto si trova $(f \cdot g) \cdot h$ all'istante $s = \tfrac12$?
3. Scrivi $f \cdot c_y$ come $f \circ \psi$ e verifica la formula per $\psi$ su $[0, \tfrac12]$ e su $[\tfrac12, 1]$.
:::
