---
title: Il gruppo fondamentale
source: content/G5-algebraic-topology/02-fundamental-group/03-fgrp-group.md
source_hash: "2e2e54fb"
translator: agent
reviewed_by: ""
---

Il prodotto di due lacci in $x_0$ è di nuovo un laccio in $x_0$. Così le proprietà della @prop:fgrp-path-laws fanno delle classi di cammini dei lacci in un punto un gruppo. Questa sezione lo definisce, mostra che non dipende dal punto base a meno di isomorfismo e lo calcola per gli insiemi convessi.

## Il gruppo dei lacci

::: definition def:fgrp-fundamental-group (Gruppo fondamentale)
Sia $x_0 \in X$. Il **gruppo fondamentale** $\pi_1(X, x_0)$ è l'insieme delle classi di cammini $[f]$ dei lacci $f$ in $x_0$, con il prodotto $[f] [g] = [f \cdot g]$.
:::

::: theorem thm:fgrp-group (Il gruppo fondamentale è un gruppo)
$\pi_1(X, x_0)$ è un gruppo. Il suo elemento neutro è la classe del laccio costante $c_{x_0}$, e l'inverso di $[f]$ è $[\bar{f}]$.
:::

::: proof
Il prodotto è ben definito per il @lem:fgrp-product-classes, e $f \cdot g$ è un laccio in $x_0$ quando lo sono $f$ e $g$. La parte 1 della @prop:fgrp-path-laws dà la proprietà associativa, la parte 2 dice che $[c_{x_0}]$ è un elemento neutro, e la parte 3 dice che $[\bar{f}]$ è un inverso di $[f]$.
:::

Le potenze di una classe di laccio sono classi di lacci percorsi più volte. Per esempio $[\omega_1]^n = [\omega_n]$ in $\pi_1(S^1, (1, 0))$ per $n \ge 1$, per l'@exr:fgrp-power-degree. Il gruppo non deve essere abeliano. Il Capitolo 3 mostra che la figura a otto ha un gruppo in cui le due circonferenze danno classi che non commutano.

::: example ex:fgrp-convex (Insiemi convessi)
Sia $C \subseteq \mathbb{R}^n$ convesso e $x_0 \in C$. Due lacci qualsiasi in $x_0$ sono omotopi come cammini, per l'omotopia rettilinea della @sec:fgrp-path-homotopy. Quindi $\pi_1(C, x_0)$ è il gruppo banale. Vale per $\mathbb{R}^n$ e per i dischi $D^n$.
:::

## Cambio del punto base

Sia $h$ un cammino da $x_0$ a $x_1$. Un laccio $f$ in $x_0$ dà il laccio $\bar{h} \cdot f \cdot h$ in $x_1$: torna indietro lungo $h$ fino a $x_0$, percorri $f$ e ritorna lungo $h$ (@fig:fgrp-basepoint). Per la parte 1 della @prop:fgrp-path-laws le parentesi in un prodotto di più cammini non cambiano la classe, così le omettiamo.

::: figure fig:fgrp-basepoint {fig=g5-fgrp-basepoint width=0.7}
Il cambio del punto base lungo un cammino $h$ da $x_0$ a $x_1$. Un laccio $f$ in $x_0$ gira attorno al foro di un anello. Il laccio $\bar{h} \cdot f \cdot h$ in $x_1$ percorre $\bar{h}$ da $x_1$ a $x_0$, poi $f$, poi $h$ per tornare a $x_1$. È disegnato leggermente di lato rispetto a $h$, così che i due percorsi lungo $h$ si possano vedere.
:::

::: theorem thm:fgrp-basepoint (Cambio del punto base)
Sia $h$ un cammino da $x_0$ a $x_1$. La regola
$$ \beta_h [f] = [\bar{h} \cdot f \cdot h] $$
è un isomorfismo ben definito $\beta_h \colon \pi_1(X, x_0) \to \pi_1(X, x_1)$. Dipende solo dalla classe di cammini di $h$.
:::

::: proof
Per il @lem:fgrp-product-classes la classe $[\bar{h} \cdot f \cdot h]$ dipende solo da $[f]$ e $[h]$. Per la @prop:fgrp-path-laws,
$$ \beta_h [f] \, \beta_h [g] = [\bar{h} \cdot f \cdot h \cdot \bar{h} \cdot g \cdot h] = [\bar{h} \cdot f \cdot c_{x_0} \cdot g \cdot h] = [\bar{h} \cdot f \cdot g \cdot h] = \beta_h ([f] [g]) , $$
quindi $\beta_h$ è un omomorfismo. Le stesse proprietà danno $\beta_{\bar{h}} \beta_h [f] = [h \cdot \bar{h} \cdot f \cdot h \cdot \bar{h}] = [f]$, e analogamente $\beta_h \beta_{\bar{h}}$ è l'identità di $\pi_1(X, x_1)$. Quindi $\beta_h$ è un isomorfismo con inverso $\beta_{\bar{h}}$.
:::

Il **cambio del punto base** è l'isomorfismo $\beta_h$. Se $X$ è connesso per archi, i gruppi $\pi_1(X, x_0)$ in tutti i punti sono isomorfi, e spesso scriviamo $\pi_1(X)$ per uno qualsiasi di essi. L'isomorfismo dipende dalla classe di $h$. Se $h'$ è un altro cammino da $x_0$ a $x_1$ e $\gamma = [\bar{h} \cdot h']$, una classe di laccio in $x_1$, allora $\beta_{h'}[f] = \gamma^{-1} \, \beta_h[f] \, \gamma$. Quindi $\beta_h$ e $\beta_{h'}$ differiscono per una coniugazione, che è l'identità quando il gruppo è abeliano (@exr:fgrp-abelian-basepoint).

## Spazi semplicemente connessi

::: definition def:fgrp-simply-connected (Spazio semplicemente connesso)
Uno **spazio semplicemente connesso** è uno spazio connesso per archi $X$ con $\pi_1(X, x_0)$ banale per un punto $x_0$, e quindi, per il @thm:fgrp-basepoint, per ogni punto.
:::

Gli insiemi convessi sono semplicemente connessi, per l'@ex:fgrp-convex, e lo sono anche gli insiemi stellati (@exr:fgrp-star-shaped). In uno spazio semplicemente connesso due cammini qualsiasi con gli stessi estremi sono omotopi come cammini (@exr:fgrp-simply-connected-paths). La Sezione 2.4 mostra che ogni spazio contraibile è semplicemente connesso, e la Sezione 2.6 afferma lo stesso per le sfere $S^n$ con $n \ge 2$. La circonferenza e il toro non lo sono, come dimostra la Sezione 2.5.

Il gruppo vede solo la componente per archi del punto base. Sia $C$ l'insieme dei punti di $X$ che sono uniti a $x_0$ da un cammino. Un laccio in $x_0$ ha immagine connessa per archi che contiene $x_0$, quindi l'immagine sta in $C$. Lo stesso vale per un'omotopia per cammini di questi lacci, poiché $I \times I$ è connesso per archi. Quindi ogni laccio in $x_0$ sta in $C$, e un laccio che si rimpicciolisce in $X$ si rimpicciolisce in $C$. Così l'inclusione di $C$ induce un isomorfismo da $\pi_1(C, x_0)$ su $\pi_1(X, x_0)$. Per esempio, sia $X$ l'unione di una circonferenza e di un punto $y$ fuori dalla circonferenza. Allora $\pi_1(X, y)$ è banale, e la Sezione 2.5 mostra che $\pi_1(X, x_0) \cong \mathbb{Z}$ per $x_0$ sulla circonferenza.

Tutte le classi di cammini di uno spazio, fra tutte le coppie di punti, formano un gruppoide rispetto al prodotto dell'@eq:fgrp-product, per la @prop:fgrp-path-laws. Si chiama gruppoide fondamentale di $X$, e F6 lo incontra come esempio di gruppoide. Il gruppo $\pi_1(X, x_0)$ è formato dalle sue frecce da $x_0$ a $x_0$, e $\beta_h$ è la coniugazione con la freccia $[h]$. Il gruppoide conserva insieme l'informazione di tutti i punti base, e il Capitolo 3 lo usa per il teorema di van Kampen.

::: check chk:fgrp-group
1. Che cos'è $\pi_1(X, x_0)$ quando $X$ è un punto? Quando $X = \mathbb{R}^2 \setminus \{ (x, 0) : x \le 0 \}$?
2. Sia $h$ il cammino costante in $x_0$. Che cos'è $\beta_h$?
3. Sia $X$ l'unione di due dischi chiusi disgiunti nel piano. $X$ è semplicemente connesso? $\pi_1(X, x_0)$ è banale in ogni punto?
:::
