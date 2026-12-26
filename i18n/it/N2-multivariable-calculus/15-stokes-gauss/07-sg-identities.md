---
title: Gradiente, rotore e divergenza
source: content/N2-multivariable-calculus/15-stokes-gauss/07-sg-identities.md
source_hash: "0593d86d"
translator: agent
reviewed_by: ""
---

I tre operatori dell'analisi vettoriale formano una catena. Il gradiente trasforma una funzione in un campo vettoriale, il rotore trasforma un campo vettoriale in un campo vettoriale, e la divergenza trasforma un campo vettoriale in una funzione:
$$ \text{funzioni} \xrightarrow{\ \nabla \ } \text{campi vettoriali} \xrightarrow{\ \operatorname{curl} \ } \text{campi vettoriali} \xrightarrow{\ \operatorname{div} \ } \text{funzioni} . $$
Due passi consecutivi danno sempre 0, come mostra la @fig:sg-vector-identities.

::: figure fig:sg-vector-identities {fig=n2-vector-identities width=0.95}
La catena di gradiente, rotore e divergenza in $\mathbb{R}^3$. Ciascuna freccia è un operatore. Le due frecce curve sotto la catena mostrano le composizioni $\operatorname{curl} \nabla$ e $\operatorname{div} \operatorname{curl}$, che sono 0. Sopra la catena ci sono i teoremi che corrispondono a ciascun passo: il teorema del gradiente per le curve, il teorema di Stokes per le superfici e il teorema di Gauss per i solidi.
:::

::: proposition prop:curl-grad-zero (Il rotore di un gradiente è zero)
Sia $f$ di classe $C^2$ su un aperto $U \subseteq \mathbb{R}^3$. Allora $\operatorname{curl} \nabla f = \mathbf{0}$ su $U$.
:::

::: proof
Con $\nabla f = (f_x, f_y, f_z)$, la prima coordinata del rotore è $\partial_y f_z - \partial_z f_y = f_{zy} - f_{yz}$. È 0 per il teorema di Schwarz (@thm:schwarz). Le altre due coordinate si ottengono allo stesso modo, spostando le lettere in modo ciclico.
:::

::: lean prop:curl-grad-zero
:::

::: proposition prop:div-curl-zero (La divergenza di un rotore è zero)
Sia $\mathbf{F} = (P, Q, R)$ di classe $C^2$ su un aperto $U \subseteq \mathbb{R}^3$. Allora $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ su $U$.
:::

::: proof
Per l'@eq:sg-curl,
$$ \operatorname{div} \operatorname{curl} \mathbf{F} = (R_{yx} - Q_{zx}) + (P_{zy} - R_{xy}) + (Q_{xz} - P_{yz}) . $$
Per il teorema di Schwarz i sei termini si annullano a coppie.
:::

::: lean prop:div-curl-zero
:::

Le due identità vanno d'accordo con gli integrali. Se $\mathbf{F} = \nabla f$, allora la circolazione di $\mathbf{F}$ lungo ogni curva chiusa è 0 per il teorema del gradiente (@thm:gradient-theorem). Il teorema di Stokes dice allora che il flusso di $\operatorname{curl} \mathbf{F}$ attraverso ogni piccolo disco è 0, e quindi $\operatorname{curl} \mathbf{F} = \mathbf{0}$ per la @prop:sg-curl-circulation. Allo stesso modo, l'@eq:sg-closed-curl dice che il flusso di un rotore attraverso ogni superficie chiusa è 0, e allora l'@eq:sg-div-limit dà $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$.

## Le domande inverse

Ogni campo a rotore nullo è un gradiente? Ogni campo a divergenza nulla è un rotore? Su un insieme convesso, entrambe le risposte sono sì. Per il rotore questo è il @thm:poincare-lemma del Capitolo 12: un campo di classe $C^1$ con $\operatorname{curl} \mathbf{F} = \mathbf{0}$ su un aperto stellato, come un aperto convesso, è un gradiente. Per la divergenza lo dimostriamo su una scatola. Un campo $\mathbf{A}$ con $\operatorname{curl} \mathbf{A} = \mathbf{G}$ è un **potenziale vettoriale** di $\mathbf{G}$.

::: proposition prop:sg-vector-potential (Un potenziale vettoriale su una scatola) {lean="none: the proof needs differentiation under the integral sign in each coordinate, and it is long"}
Sia $U$ una scatola aperta, sia $\mathbf{G} = (G_1, G_2, G_3)$ di classe $C^2$ su $U$ con $\operatorname{div} \mathbf{G} = 0$, e sia $(x_0, y_0, z_0)$ un punto di $U$. Definiamo $\mathbf{A} = (A_1, A_2, 0)$ ponendo
$$ A_1 = \int_{z_0}^{z} G_2(x, y, t) \, dt - \int_{y_0}^{y} G_3(x, s, z_0) \, ds , \qquad A_2 = -\int_{z_0}^{z} G_1(x, y, t) \, dt . $$
Allora $\operatorname{curl} \mathbf{A} = \mathbf{G}$ su $U$.
:::

::: proof
Il rotore di $(A_1, A_2, 0)$ è $(-\partial_z A_2, \ \partial_z A_1, \ \partial_x A_2 - \partial_y A_1)$. Per il teorema fondamentale del calcolo, $-\partial_z A_2 = G_1$ e $\partial_z A_1 = G_2$, perché il secondo termine di $A_1$ non dipende da $z$. Per la terza coordinata deriviamo sotto il segno di integrale, per il @lem:tech-differentiate-under, che si applica perché $\mathbf{G}$ è di classe $C^2$:
$$ \partial_x A_2 - \partial_y A_1 = -\int_{z_0}^{z} \big( \partial_x G_1 + \partial_y G_2 \big)(x, y, t) \, dt + G_3(x, y, z_0) . $$
Poiché $\operatorname{div} \mathbf{G} = 0$, l'integrando è $-\partial_t G_3(x, y, t)$, quindi l'integrale vale $G_3(x, y, z) - G_3(x, y, z_0)$, e la terza coordinata è $G_3(x, y, z)$.
:::

Un potenziale vettoriale non è unico. Se $\operatorname{curl} \mathbf{A} = \mathbf{G}$, allora anche $\operatorname{curl}(\mathbf{A} + \nabla f) = \mathbf{G}$ per ogni $f$ di classe $C^2$, per la @prop:curl-grad-zero.

::: example ex:sg-potential-rotation (Un potenziale per un campo costante)
Sia $\mathbf{G} = (0, 0, 1)$ e $(x_0, y_0, z_0) = \mathbf{0}$. La formula dà $A_1 = -y$ e $A_2 = 0$, quindi $\mathbf{A} = (-y, 0, 0)$, e infatti $\operatorname{curl} \mathbf{A} = (0, 0, 0 - (-1)) = (0, 0, 1)$. La rotazione $\frac{1}{2}(-y, x, 0)$ dell'@ex:sg-rotation è un altro potenziale. I due differiscono di $\frac{1}{2}(y, x, 0) = \nabla(\frac{1}{2} x y)$.
:::

Su insiemi con buchi la risposta può essere no. Il campo angolare attorno all'asse $z$ ha rotore $\mathbf{0}$ sullo spazio privato dell'asse, ma la sua circolazione lungo la circonferenza unitaria è $2\pi$, quindi lì non è un gradiente. Il campo inversamente proporzionale al quadrato della distanza $\mathbf{E}$ ha divergenza 0 su $\mathbb{R}^3 \setminus \{\mathbf{0}\}$. Se lì fosse un rotore, il suo flusso attraverso la sfera unitaria sarebbe 0 per l'@eq:sg-closed-curl. Il flusso è $4\pi$, quindi $\mathbf{E}$ non è un rotore su $\mathbb{R}^3 \setminus \{\mathbf{0}\}$. I buchi di un insieme decidono quali di queste domande hanno risposta affermativa. Questa idea porta alla coomologia di de Rham del volume G4.

## Il laplaciano e altre regole

La composizione $\operatorname{div} \nabla$ non è 0: è il laplaciano $\Delta f = f_{xx} + f_{yy} + f_{zz}$. Con il teorema di Gauss dà il flusso di un gradiente,
$$ \iint_{\partial E} \nabla f \cdot \mathbf{n} \, dS = \iiint_E \Delta f \, dV . $$ {#eq:sg-laplacian-flux}
L'integrando $\nabla f \cdot \mathbf{n}$ a sinistra è la derivata di $f$ nella direzione della normale esterna. Quindi se $f$ è armonica, la pendenza media di $f$ verso l'esterno su ogni sfera è 0. Nell'@exr:sg-green-identities ricavi da questa formula le identità di Green.

Gli operatori obbediscono anche a regole del prodotto, che seguono dalla regola del prodotto per le derivate parziali (@exr:sg-product-rules):
$$ \operatorname{div}(f \mathbf{F}) = \nabla f \cdot \mathbf{F} + f \operatorname{div} \mathbf{F} , \qquad \operatorname{curl}(f \mathbf{F}) = \nabla f \times \mathbf{F} + f \operatorname{curl} \mathbf{F} . $$ {#eq:sg-product-rules}

::: check chk:sg-identities
1. Verifica la @prop:div-curl-zero per $\mathbf{F} = (x^2 y, \ y z^2, \ x z)$ calcolando entrambi gli operatori.
2. Usa la formula della @prop:sg-vector-potential per trovare un potenziale vettoriale di $\mathbf{G} = (y, z, x)$, con $(x_0, y_0, z_0) = \mathbf{0}$. Prima controlla che $\operatorname{div} \mathbf{G} = 0$.
:::
