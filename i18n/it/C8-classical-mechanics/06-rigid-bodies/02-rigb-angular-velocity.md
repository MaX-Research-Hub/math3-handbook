---
title: Velocità angolare
source: content/C8-classical-mechanics/06-rigid-bodies/02-rigb-angular-velocity.md
source_hash: "adf8ec89"
translator: agent
reviewed_by: ""
---

La velocità della posizione $R(t)$ è la matrice $R'(t)$ con nove elementi. Solo tre di essi sono liberi, poiché $SO(3)$ ha dimensione $3$. Questa sezione trova i tre numeri. Richiamiamo da G4 la matrice antisimmetrica $\hat{\mathbf{w}}$ con $\hat{\mathbf{w}}\mathbf{x} = \mathbf{w} \times \mathbf{x}$ (@prop:lgp-so3-cross).

## Due vettori per una velocità

::: proposition prop:rigb-angular-velocity (Le due velocità angolari)
Sia $R(t) \in SO(3)$ liscia. Allora $R^{\mathsf T}R'$ e $R'R^{\mathsf T}$ sono antisimmetriche. Esistono quindi esattamente un $\boldsymbol{\Omega}(t)$ e un $\boldsymbol{\Omega}_s(t)$ in $\mathbb{R}^3$ tali che
$$ R' = R\,\hat{\boldsymbol{\Omega}} = \hat{\boldsymbol{\Omega}}_s\,R , \qquad \text{e} \qquad \boldsymbol{\Omega}_s = R\,\boldsymbol{\Omega} . $$ {#eq:rigb-angular-velocity}
:::

::: lean prop:rigb-angular-velocity
:::

La dimostrazione è nell'@exr:rigb-angular-velocity. Si deriva $R^{\mathsf T}R = I$ e si usa la regola
$$ R(\mathbf{a} \times \mathbf{b}) = R\mathbf{a} \times R\mathbf{b} \qquad \text{per } R \in SO(3) . $$ {#eq:rigb-cross-rotation}
Questa regola vale perché tutti e due i membri hanno lo stesso prodotto scalare con ogni $R\mathbf{c}$: i due prodotti sono $\det(\mathbf{a}, \mathbf{b}, \mathbf{c})$ e $\det(R\mathbf{a}, R\mathbf{b}, R\mathbf{c})$, e $\det R = 1$.

::: definition def:rigb-angular-velocity (Velocità angolare)
Il vettore $\boldsymbol{\Omega}$ dell'@eq:rigb-angular-velocity è la **velocità angolare** nel corpo, e $\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$ è la velocità angolare nello spazio.
:::

::: lean def:rigb-angular-velocity
:::

Sono le componenti della stessa freccia nei due sistemi di riferimento. Se $R(t) = R(\mathbf{n}, \nu t)$ ruota attorno a un asse fisso, allora $\boldsymbol{\Omega} = \boldsymbol{\Omega}_s = \nu\mathbf{n}$ per la formula di Rodrigues. Questo è il vettore di un sistema rotante nel Capitolo 2.

::: proposition prop:rigb-velocities (Velocità nel corpo)
Il punto $\mathbf{x} = R\mathbf{b}$ del corpo ha velocità $\mathbf{x}' = \boldsymbol{\Omega}_s \times \mathbf{x}$ nel sistema dello spazio. Le componenti nel corpo di questa velocità sono $R^{\mathsf T}\mathbf{x}' = \boldsymbol{\Omega} \times \mathbf{b}$.
:::

::: proof
Per l'@eq:rigb-angular-velocity, $\mathbf{x}' = R'\mathbf{b} = \hat{\boldsymbol{\Omega}}_sR\mathbf{b} = \boldsymbol{\Omega}_s \times \mathbf{x}$, e $\mathbf{x}' = R\hat{\boldsymbol{\Omega}}\mathbf{b} = R(\boldsymbol{\Omega} \times \mathbf{b})$.
:::

::: lean prop:rigb-velocities
:::

Quindi a ogni istante con $\boldsymbol{\Omega}_s \ne \mathbf{0}$ i punti fermi sono quelli sulla retta diretta da $\boldsymbol{\Omega}_s$, l'asse istantaneo. Gli altri punti si muovono in direzione perpendicolare a questo asse, con una velocità proporzionale alla distanza dall'asse.

## Velocità angolare con gli angoli di Eulero

Sia $R$ come nell'@eq:rigb-euler-angles. La regola del prodotto per $R^{\mathsf T}R'$ ha tre termini, uno per ogni angolo. Con $R_1 = R(\mathbf{e}_1, \theta)$ e $R_3 = R(\mathbf{e}_3, \psi)$ ottieni $\boldsymbol{\Omega} = \varphi' R_3^{\mathsf T}R_1^{\mathsf T}\mathbf{e}_3 + \theta' R_3^{\mathsf T}\mathbf{e}_1 + \psi'\mathbf{e}_3$. Qui $R_1^{\mathsf T}\mathbf{e}_3 = (0, \sin\theta, \cos\theta)$, quindi
$$ \boldsymbol{\Omega} = \begin{pmatrix} \varphi'\sin\theta\sin\psi + \theta'\cos\psi \\ \varphi'\sin\theta\cos\psi - \theta'\sin\psi \\ \varphi'\cos\theta + \psi' \end{pmatrix} . $$ {#eq:rigb-euler-omega}
In particolare $\Omega_1^2 + \Omega_2^2 = \theta'^2 + \varphi'^2\sin^2\theta$, senza $\psi$. Useremo questo per il giroscopio.

## Un punto che si muove nel corpo

Una formica cammina sul corpo rotante, quindi la sua posizione $\mathbf{b}(t)$ nel sistema del corpo dipende da $t$.

::: proposition prop:rigb-coriolis (Velocità e accelerazione in un sistema rotante)
Sia $\mathbf{x}(t) = R(t)\mathbf{b}(t)$ con $R$ e $\mathbf{b}$ lisci. Allora
$$ \begin{aligned} \mathbf{x}' &= R\bigl(\mathbf{b}' + \boldsymbol{\Omega} \times \mathbf{b}\bigr) , \\ \mathbf{x}'' &= R\bigl(\mathbf{b}'' + 2\,\boldsymbol{\Omega} \times \mathbf{b}' + \boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{b}) + \boldsymbol{\Omega}' \times \mathbf{b}\bigr) . \end{aligned} $$ {#eq:rigb-coriolis}
:::

::: proof
Per ogni $\mathbf{c}(t)$ liscio, la regola del prodotto e l'@eq:rigb-angular-velocity danno $(R\mathbf{c})' = R(\mathbf{c}' + \boldsymbol{\Omega} \times \mathbf{c})$. Con $\mathbf{c} = \mathbf{b}$ questa è la prima formula. Applicala di nuovo con $\mathbf{c} = \mathbf{b}' + \boldsymbol{\Omega} \times \mathbf{b}$. Allora $\mathbf{c}' = \mathbf{b}'' + \boldsymbol{\Omega}' \times \mathbf{b} + \boldsymbol{\Omega} \times \mathbf{b}'$, e $\boldsymbol{\Omega} \times \mathbf{c}$ aggiunge gli altri due termini.
:::

::: lean prop:rigb-coriolis
:::

Sia $m\mathbf{x}'' = \mathbf{F}_s$, e sia $\mathbf{F} = R^{\mathsf T}\mathbf{F}_s$ la forza nel sistema del corpo. Allora $m\mathbf{b}''$ è $\mathbf{F}$ meno gli ultimi tre termini, moltiplicato per $m$. Per $\boldsymbol{\Omega}$ costante questo è l'@eq:lagm-frame-equation, con la forza di Coriolis $-2m\,\boldsymbol{\Omega} \times \mathbf{b}'$ e la forza centrifuga. Il nuovo termine $-m\,\boldsymbol{\Omega}' \times \mathbf{b}$ compare quando la rotazione stessa varia [@arnold1989, §27].

::: pitfall pit:rigb-derivative (Prendi la derivata in un solo sistema)
Per un vettore con componenti nel corpo $\mathbf{c}$ e componenti nello spazio $\mathbf{c}_s = R\mathbf{c}$, le componenti di $\mathbf{c}_s'$ nel corpo sono $\mathbf{c}' + \boldsymbol{\Omega} \times \mathbf{c}$ e non $\mathbf{c}'$. Un vettore fisso nello spazio ha $\mathbf{c}' = \mathbf{c} \times \boldsymbol{\Omega}$. La velocità angolare è speciale: $\boldsymbol{\Omega}_s' = R\boldsymbol{\Omega}'$, poiché $\boldsymbol{\Omega} \times \boldsymbol{\Omega} = \mathbf{0}$.
:::

::: check chk:rigb-angular-velocity
1. Sia $R(t) = R(\mathbf{e}_3, t)R(\mathbf{e}_1, t)$. Trova $\boldsymbol{\Omega}_s$ e $\boldsymbol{\Omega}$ a $t = 0$ e a $t = \pi/2$.
2. Sostituisci $R(t)$ con $BR(t)$ con una rotazione costante $B$. Come cambiano $\boldsymbol{\Omega}$ e $\boldsymbol{\Omega}_s$?
3. Un corpo ruota con $\theta$ costante e $\psi' = 0$. Quali componenti di $\boldsymbol{\Omega}$ sono nulle per ogni $t$, se ce ne sono?
:::
