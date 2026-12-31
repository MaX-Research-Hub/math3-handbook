---
title: Momento d'inerzia
source: content/C8-classical-mechanics/06-rigid-bodies/03-rigb-inertia.md
source_hash: "178a42c5"
translator: agent
reviewed_by: ""
---

Un punto di massa $m$ ha energia cinetica $\frac12m\lvert\mathbf{v}\rvert^2$. Per un corpo in rotazione, la velocità angolare prende il posto di $\mathbf{v}$, e una matrice simmetrica prende il posto di $m$.

## Il tensore d'inerzia

Per la @prop:rigb-velocities il punto $\mathbf{b}_i$ ha velocità $\lvert\boldsymbol{\Omega} \times \mathbf{b}_i\rvert$, e vale $\lvert\boldsymbol{\Omega} \times \mathbf{b}\rvert^2 = \lvert\boldsymbol{\Omega}\rvert^2\lvert\mathbf{b}\rvert^2 - (\boldsymbol{\Omega} \cdot \mathbf{b})^2$ per la @prop:cross-orthogonal. Questa è una forma quadratica in $\boldsymbol{\Omega}$.

::: definition def:rigb-inertia-tensor (Tensore d'inerzia)
Il **tensore d'inerzia** del corpo rispetto a $\mathbf{0}$ è la matrice simmetrica
$$ \mathbb{I} = \sum_i m_i\bigl(\lvert\mathbf{b}_i\rvert^2\,I - \mathbf{b}_i\mathbf{b}_i^{\mathsf T}\bigr) . $$ {#eq:rigb-inertia}
:::

::: lean def:rigb-inertia-tensor
:::

L'energia cinetica è quindi
$$ T = \tfrac12\sum_i m_i\lvert\boldsymbol{\Omega} \times \mathbf{b}_i\rvert^2 = \tfrac12\,\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega} . $$ {#eq:rigb-kinetic}
Per un versore $\mathbf{n}$, il numero $\mathbb{I}\mathbf{n} \cdot \mathbf{n} = \sum_i m_i\lvert\mathbf{n} \times \mathbf{b}_i\rvert^2$ è la somma delle masse moltiplicate per i quadrati delle loro distanze dalla retta di direzione $\mathbf{n}$. Questo è il momento d'inerzia rispetto a questo asse (@def:moment-of-inertia). La matrice $\mathbb{I}$ è costante, poiché i vettori $\mathbf{b}_i$ lo sono. Nel sistema dello spazio la matrice sarebbe $R\,\mathbb{I}R^{\mathsf T}$, che varia con il corpo.

Il momento angolare ha la stessa matrice. Nello spazio, $\mathbf{M}_s = \sum_i m_i\,\mathbf{x}_i \times \mathbf{x}_i'$ (@def:nwtn-angular-momentum). Per la @prop:rigb-velocities e l'@eq:rigb-cross-rotation, vale $R\sum_i m_i\,\mathbf{b}_i \times (\boldsymbol{\Omega} \times \mathbf{b}_i)$. L'identità $\mathbf{b} \times (\boldsymbol{\Omega} \times \mathbf{b}) = \lvert\mathbf{b}\rvert^2\boldsymbol{\Omega} - (\mathbf{b} \cdot \boldsymbol{\Omega})\mathbf{b}$ dà
$$ \mathbf{M}_s = R\,\mathbf{M} , \qquad \mathbf{M} = \mathbb{I}\,\boldsymbol{\Omega} . $$ {#eq:rigb-momentum}
Il vettore $\mathbf{M}$ è il momento angolare nel sistema legato al corpo. In generale non è parallelo a $\boldsymbol{\Omega}$, e di questo si occupa il resto del capitolo.

::: definition def:rigb-principal-moments (Momenti principali d'inerzia)
Gli autovalori $I_1, I_2, I_3$ di $\mathbb{I}$ sono i **momenti principali d'inerzia** del corpo rispetto a $\mathbf{0}$. Le rette di una base ortonormale di autovettori sono i suoi assi principali.
:::

::: lean def:rigb-principal-moments
:::

Per il @cor:principal-axes una base di questo tipo esiste. Ruotiamo le coordinate del corpo in modo che questi assi coincidano con gli assi coordinati. Allora $\mathbb{I} = \operatorname{diag}(I_1, I_2, I_3)$ e $2T = I_1\Omega_1^2 + I_2\Omega_2^2 + I_3\Omega_3^2$.

Per l'@eq:rigb-kinetic, $\mathbb{I}\mathbf{w} \cdot \mathbf{w} \ge 0$, ed è uguale a $0$ solo se tutti i vettori $\mathbf{b}_i$ sono paralleli a $\mathbf{w}$. Quindi per un corpo rigido nel senso della @def:rigb-rigid-body la matrice $\mathbb{I}$ è definita positiva, e $I_1, I_2, I_3 > 0$. Se la massa è distribuita lungo una sola retta passante per $\mathbf{0}$, almeno un momento è $0$ e $\mathbb{I}$ non è invertibile. Le formule di questa sezione valgono anche per un corpo di questo tipo, ma le equazioni di Eulero che seguono richiedono $I_i > 0$.

## Calcolo dei momenti

::: example ex:rigb-rod-box-cube (Un'asta, una scatola e un cubo)
Tutti e tre hanno densità costante e massa $m$, e $\mathbf{0}$ è il centro.

1. Un'asta sottile di lunghezza $l$ lungo $\mathbf{e}_3$: $\int b_3^2 = \frac ml\int_{-l/2}^{l/2}z^2\,dz = \frac{1}{12}ml^2$. Quindi $I_1 = I_2 = \frac{1}{12}ml^2$ e $I_3 = 0$.
2. Una scatola con spigoli $a_1, a_2, a_3$ lungo gli assi: l'integrale di $\rho\,b_j^2$ è $\frac{1}{12}ma_j^2$, come per l'asta, e i prodotti $b_jb_k$ hanno integrale $0$ per simmetria. Quindi
$$ I_1 = \tfrac{1}{12}m(a_2^2 + a_3^2) , \qquad I_2 = \tfrac{1}{12}m(a_3^2 + a_1^2) , \qquad I_3 = \tfrac{1}{12}m(a_1^2 + a_2^2) . $$ {#eq:rigb-box}
3. Un cubo di spigolo $a$ ha $\mathbb{I} = \frac16ma^2I$. Quindi ogni asse passante per il centro è un asse principale, e il momento rispetto a una diagonale del cubo è anch'esso $\frac16ma^2$.
:::

Lo spigolo più lungo ha il momento minore. Un foglio di carta formato A4 ha lati in rapporto $\sqrt2$. Con $a_1 = \sqrt2\,a_2$ e $a_3 = 0$, la formula @eq:rigb-box dà i momenti $1 : 2 : 3$. Questo è il nostro corpo standard: $I = (1, 2, 3)$ in un'unità opportuna.

::: proposition prop:rigb-parallel-axis (Assi paralleli)
Sia $m$ la massa del corpo, $\mathbb{I}_c$ il tensore d'inerzia rispetto al centro di massa e $\mathbf{a}$ il vettore da un altro punto $P$ al centro di massa. Il tensore d'inerzia rispetto a $P$, con assi paralleli, è
$$ \mathbb{I}_P = \mathbb{I}_c + m\bigl(\lvert\mathbf{a}\rvert^2\,I - \mathbf{a}\mathbf{a}^{\mathsf T}\bigr) . $$ {#eq:rigb-parallel-axis}
:::

::: proof
Da $P$, i punti sono $\mathbf{a} + \mathbf{b}_i$ con $\sum_i m_i\mathbf{b}_i = \mathbf{0}$. Per un vettore $\mathbf{w}$,
$$ \mathbb{I}_P\mathbf{w} \cdot \mathbf{w} = \sum_i m_i\lvert\mathbf{w} \times \mathbf{a} + \mathbf{w} \times \mathbf{b}_i\rvert^2 = m\lvert\mathbf{w} \times \mathbf{a}\rvert^2 + \mathbb{I}_c\mathbf{w} \cdot \mathbf{w} . $$
Il termine misto è $2(\mathbf{w} \times \mathbf{a}) \cdot (\mathbf{w} \times \sum_i m_i\mathbf{b}_i) = 0$. Due matrici simmetriche con la stessa forma quadratica sono uguali.
:::

::: lean prop:rigb-parallel-axis
:::

Quindi per ogni direzione il momento rispetto all'asse passante per il centro di massa è il minore, e un asse alla distanza $d$ aggiunge $md^2$.

::: proposition prop:rigb-triangle (Quali momenti sono possibili)
I momenti principali d'inerzia soddisfano $I_1 + I_2 \ge I_3$, $I_2 + I_3 \ge I_1$ e $I_3 + I_1 \ge I_2$. L'uguaglianza $I_1 + I_2 = I_3$ vale esattamente quando tutta la massa sta nel piano $b_3 = 0$.
:::

::: lean prop:rigb-triangle
:::

La dimostrazione è nell'@exr:rigb-triangle. Quindi nessun corpo ha momenti $1, 1, 3$. I momenti $1, 2, 3$ sono il caso limite di un corpo piatto.

La @fig:rigb-ellipsoid mostra l'insieme $\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1$ per una scatola, il suo ellissoide d'inerzia. Nella direzione del versore $\mathbf{n}$, i suoi punti distano $1/\sqrt{\mathbb{I}\mathbf{n} \cdot \mathbf{n}}$ da $\mathbf{0}$. È allungato dove il momento è piccolo, quindi ha più o meno la forma del corpo.

::: figure fig:rigb-ellipsoid {fig=c8-rigb-ellipsoid width=0.7}
Una scatola con spigoli $1.6$, $1$, $0.5$ e il suo ellissoide d'inerzia $\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1$, disegnati in scala opportuna. Tutti e due hanno gli stessi assi principali, e l'asse più lungo dell'ellissoide è lungo lo spigolo più lungo.
:::

::: check chk:rigb-inertia
1. Quattro masse uguali stanno nei vertici di un quadrato con centro $\mathbf{0}$ nel piano $b_3 = 0$. Dimostra che $I_1 = I_2$ e $I_3 = 2I_1$.
2. Per quali corpi $\mathbb{I}$ non è definita positiva?
3. Il momento di un corpo rispetto a un certo asse è $5$, la sua massa è $2$, e l'asse dista $1$ dal centro di massa. Calcola il suo momento rispetto all'asse parallelo che dista $2$ dal centro di massa.
:::
