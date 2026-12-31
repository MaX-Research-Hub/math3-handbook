---
title: Le equazioni di Eulero
source: content/C8-classical-mechanics/06-rigid-bodies/04-rigb-euler.md
source_hash: "18b43415"
translator: agent
reviewed_by: ""
---

Un corpo rigido libero non ha energia potenziale che dipenda da $R$. La sua lagrangiana è l'energia cinetica. In questa sezione troviamo i suoi moti in due passaggi: un vettore costante nello spazio, e poi la sua immagine nel corpo.

## La lagrangiana e la sua simmetria

Su $Q = SO(3)$ poni
$$ L(R, R') = T = \tfrac12\,\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega} , \qquad \hat{\boldsymbol{\Omega}} = R^{\mathsf T}R' . $$ {#eq:rigb-lagrangian}
Poiché $\mathbb{I}$ è definita positiva, $2T$ è una metrica riemanniana su $SO(3)$ e $(SO(3), L)$ è un sistema naturale. Per la @prop:lagm-second-order-field ogni $R(0)$ e $R'(0)$ appartiene a un unico moto massimale.

Sia $B$ una rotazione costante. Allora $(BR)^{\mathsf T}(BR)' = R^{\mathsf T}B^{\mathsf T}BR' = R^{\mathsf T}R'$. Quindi $\boldsymbol{\Omega}$ e $L$ non cambiano sotto le traslazioni a sinistra $R \mapsto BR$. Ruotare prima il corpo, $R \mapsto RB$, trasforma $\boldsymbol{\Omega}$ in $B^{\mathsf T}\boldsymbol{\Omega}$ e in generale modifica $L$.

::: theorem thm:rigb-euler-equations (Le equazioni di Eulero)
Sia $\mathbb{I}$ definita positiva. Lungo ogni moto del corpo libero @eq:rigb-lagrangian il momento angolare $\mathbf{M}_s = R\,\mathbb{I}\boldsymbol{\Omega}$ nello spazio è costante, e nel corpo $\mathbf{M} = \mathbb{I}\boldsymbol{\Omega}$ soddisfa
$$ \mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} . $$ {#eq:rigb-euler}
Negli assi principali,
$$ \begin{aligned} I_1\Omega_1' &= (I_2 - I_3)\,\Omega_2\Omega_3 , \\ I_2\Omega_2' &= (I_3 - I_1)\,\Omega_3\Omega_1 , \\ I_3\Omega_3' &= (I_1 - I_2)\,\Omega_1\Omega_2 . \end{aligned} $$ {#eq:rigb-euler-components}
Viceversa, se $\boldsymbol{\Omega}$ soddisfa l'@eq:rigb-euler e $R' = R\hat{\boldsymbol{\Omega}}$ con $R(0) \in SO(3)$, allora $R$ è un moto del corpo libero.
:::

::: proof
Fissa $\mathbf{w} \in \mathbb{R}^3$. Le rotazioni $h_s(R) = e^{s\hat{\mathbf{w}}}R$ formano un gruppo a un parametro di simmetrie (@def:symn-symmetry). Per il teorema di Noether (@thm:symn-noether), la derivata di $L$ rispetto alla velocità nella direzione $\frac{d}{ds}\big|_{s=0}h_s(R) = \hat{\mathbf{w}}R$ è costante lungo un moto. La calcoliamo. Per l'@eq:rigb-cross-rotation, $\hat{\mathbf{w}}R = R\hat{\mathbf{u}}$ con $\mathbf{u} = R^{\mathsf T}\mathbf{w}$. Quindi la velocità $R' + s\hat{\mathbf{w}}R$ ha velocità angolare $\boldsymbol{\Omega} + s\mathbf{u}$, e
$$ \frac{d}{ds}\Big|_{s=0}\tfrac12\,\mathbb{I}(\boldsymbol{\Omega} + s\mathbf{u}) \cdot (\boldsymbol{\Omega} + s\mathbf{u}) = \mathbb{I}\boldsymbol{\Omega} \cdot R^{\mathsf T}\mathbf{w} = \mathbf{M}_s \cdot \mathbf{w} . $$
Questa quantità è costante per ogni $\mathbf{w}$, quindi $\mathbf{M}_s$ è costante. Ora deriviamo $\mathbf{M}_s = R\mathbf{M}$:
$$ \mathbf{0} = R'\mathbf{M} + R\mathbf{M}' = R\bigl(\boldsymbol{\Omega} \times \mathbf{M} + \mathbf{M}'\bigr) . $$
Quindi $\mathbf{M}' = -\boldsymbol{\Omega} \times \mathbf{M} = \mathbf{M} \times \boldsymbol{\Omega}$. La prima componente di $\mathbf{M} \times \boldsymbol{\Omega}$ è $M_2\Omega_3 - M_3\Omega_2 = (I_2 - I_3)\Omega_2\Omega_3$, e le altre si ottengono con una permutazione ciclica degli indici.

Per il viceversa, il moto con gli stessi $R(0)$ e $R'(0)$ dà un $\boldsymbol{\Omega}$ che soddisfa l'@eq:rigb-euler con la stessa condizione iniziale. Per l'unicità delle soluzioni (@thm:exu-picard-lindelof) questo è proprio il $\boldsymbol{\Omega}$ dato. Allora tutte e due le rotazioni soddisfano l'equazione lineare $R' = R\hat{\boldsymbol{\Omega}}$ con la stessa condizione iniziale, quindi sono uguali.
:::

::: lean thm:rigb-euler-equations
:::

Queste sono le **equazioni di Eulero per un corpo rigido** [@euler1765; @arnold1989, §29]. Non contengono $R$. Puoi quindi trovare prima $\boldsymbol{\Omega}$ e poi $R$. Nell'@exr:rigb-lagrange-so3 le ricavi dalle equazioni di Lagrange senza usare il teorema di Noether.

::: pitfall pit:rigb-sign (Il segno dipende dal riferimento)
Nello spazio $\mathbf{M}_s' = \mathbf{0}$. Nel corpo la stessa freccia soddisfa $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$, poiché il corpo ruota via da essa. Con $\boldsymbol{\Omega} \times \mathbf{M}$ al posto di $\mathbf{M} \times \boldsymbol{\Omega}$ si ottiene il moto con il tempo invertito.
:::

## Con un momento della forza

Sia la forza $\mathbf{F}_i$ applicata al punto $\mathbf{x}_i$, in componenti nello spazio, e i vincoli del corpo siano ideali. Allora
$$ \mathbf{M}_s' = \sum_i\mathbf{x}_i \times \mathbf{F}_i , \qquad \mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} + \mathbf{N} , \qquad \mathbf{N} = R^{\mathsf T}\sum_i\mathbf{x}_i \times \mathbf{F}_i . $$ {#eq:rigb-torque}
La dimostri nell'@exr:rigb-torque a partire dal principio di d'Alembert. Con $\mathbf{F}_i = \mathbf{0}$ si ottiene una seconda dimostrazione che $\mathbf{M}_s$ è costante. Le trottole della @sec:rigb-top ne hanno bisogno.

## Due integrali

::: proposition prop:rigb-integrals (Energia e modulo del momento angolare)
Siano $I_1, I_2, I_3 > 0$. Le funzioni
$$ 2E = I_1\Omega_1^2 + I_2\Omega_2^2 + I_3\Omega_3^2 , \qquad \lvert\mathbf{M}\rvert^2 = I_1^2\Omega_1^2 + I_2^2\Omega_2^2 + I_3^2\Omega_3^2 $$ {#eq:rigb-integrals}
sono primi integrali delle equazioni di Eulero. Tutte le soluzioni esistono per ogni $t \in \mathbb{R}$.
:::

::: lean prop:rigb-integrals
:::

La dimostrazione è nell'@exr:rigb-integrals. Il valore di $E$ è l'energia $T$. Il modulo $\lvert\mathbf{M}\rvert = \lvert\mathbf{M}_s\rvert$ è tutto ciò che il corpo può sapere del vettore costante $\mathbf{M}_s$, poiché non conosce la propria posizione.

::: example ex:rigb-symmetric (Il corpo libero simmetrico)
Sia $I_1 = I_2$. Allora $\Omega_3' = 0$. Ponendo $\kappa = \frac{I_3 - I_1}{I_1}\Omega_3$ costante, le altre equazioni sono $\Omega_1' = -\kappa\Omega_2$ e $\Omega_2' = \kappa\Omega_1$. Quindi $\boldsymbol{\Omega}$ ruota nel corpo attorno al terzo asse con velocità angolare $\kappa$.

Nello spazio, $\mathbf{M} = I_1\boldsymbol{\Omega} + (I_3 - I_1)\Omega_3\mathbf{e}_3$ dà $\boldsymbol{\Omega}_s = \mathbf{M}_s/I_1 - \kappa\,\mathbf{d}$, dove $\mathbf{d} = R\mathbf{e}_3$ è la direzione dell'asse del corpo. Quindi $\mathbf{d}' = \boldsymbol{\Omega}_s \times \mathbf{d} = (\mathbf{M}_s/I_1) \times \mathbf{d}$. L'asse si muove su un cono circolare attorno a $\mathbf{M}_s$ con velocità angolare costante $\lvert\mathbf{M}\rvert/I_1$. Questo moto è la precessione regolare. L'@exr:rigb-precession scrive $R(t)$ come prodotto di due rotazioni.
:::

::: check chk:rigb-euler
1. Quali soluzioni delle equazioni di Eulero ha un corpo con $I_1 = I_2 = I_3$? Come si muove nello spazio?
2. Sia $I = (1, 2, 3)$ e sia $\Omega_1\Omega_2\Omega_3 > 0$ in un certo istante. Quali dei tre numeri $\lvert\Omega_i\rvert$ crescono in quell'istante?
3. Il libro della domanda iniziale parte con $\boldsymbol{\Omega}$ vicino a $(0, 1, 0)$ e successivamente ha $\boldsymbol{\Omega}$ vicino a $(0, -1, 0)$. Nello spazio la direzione della rotazione non cambia molto. Che cosa ha ruotato?
:::
