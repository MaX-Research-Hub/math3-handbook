---
title: Il triedro di Frenet e la torsione
source: content/N2-multivariable-calculus/03-curves/05-cur-frenet.md
source_hash: "cc29a2a7"
translator: agent
reviewed_by: ""
---

Una curva nello spazio può curvarsi e può anche torcersi fuori da un piano. Un'elica fa entrambe le cose: si curva attorno al proprio asse e sale. In questa sezione associamo a ogni punto di una curva dello spazio tre vettori ortonormali che si muovono con essa, e il modo in cui ruotano fornisce due numeri, la curvatura e la torsione.

## Il triedro

Sia $\boldsymbol{\beta}$ una curva a velocità unitaria in $\mathbb{R}^3$ di classe $C^3$, con curvatura $\kappa(s) > 0$ per ogni $s$. Come nel piano, $\mathbf{T} = \boldsymbol{\beta}'$ è il versore tangente e $\mathbf{T}'$ è ortogonale a $\mathbf{T}$, con $\lVert \mathbf{T}' \rVert = \kappa$.

::: definition def:frenet-frame (Triedro di Frenet)
Il **triedro di Frenet** di $\boldsymbol{\beta}$ in $s$ è la terna di vettori
$$ \mathbf{T} = \boldsymbol{\beta}' , \qquad \mathbf{N} = \frac{\mathbf{T}'}{\kappa} , \qquad \mathbf{B} = \mathbf{T} \times \mathbf{N} , $$
tutti valutati in $s$. Il vettore $\mathbf{N}$ è la [normale principale]{.idx} e $\mathbf{B}$ è la [binormale]{.idx}.
:::

::: lean def:frenet-frame
:::

I vettori $\mathbf{T}$ e $\mathbf{N}$ sono unitari e ortogonali. Per la @prop:cross-orthogonal, $\mathbf{B}$ è ortogonale a entrambi, e $\lVert \mathbf{B} \rVert^2 = \lVert \mathbf{T} \rVert^2 \lVert \mathbf{N} \rVert^2 - (\mathbf{T} \cdot \mathbf{N})^2 = 1$. Quindi il triedro di Frenet è una base ortonormale di $\mathbb{R}^3$ in ogni punto, con la stessa orientazione della base standard. I vettori $\mathbf{T}$ e $\mathbf{N}$ generano il [piano osculatore]{.idx}, il piano che contiene la circonferenza osculatrice. Per una curva regolare con un parametro qualsiasi, il triedro di Frenet in $t$ è il triedro della sua parametrizzazione per lunghezza d'arco in $s(t)$.

Il triedro richiede $\kappa > 0$. Su un tratto di retta, $\mathbf{T}' = \mathbf{0}$ e nessuna direzione è quella normale.

## Torsione

La binormale $\mathbf{B}$ è ortogonale al piano osculatore. Se la curva sta in un piano, $\mathbf{B}$ è un vettore normale costante di quel piano. Quindi la variazione di $\mathbf{B}$ misura quanto rapidamente la curva abbandona il proprio piano osculatore. Calcoliamola. Per la regola del prodotto applicata al prodotto vettoriale (@eq:cur-product-rules),
$$ \mathbf{B}' = \mathbf{T}' \times \mathbf{N} + \mathbf{T} \times \mathbf{N}' = \kappa \, \mathbf{N} \times \mathbf{N} + \mathbf{T} \times \mathbf{N}' = \mathbf{T} \times \mathbf{N}' . $$
Quindi $\mathbf{B}'$ è ortogonale a $\mathbf{T}$. È anche ortogonale a $\mathbf{B}$, poiché $\lVert \mathbf{B} \rVert = 1$. Nella base ortonormale $\mathbf{T}, \mathbf{N}, \mathbf{B}$ rimane solo la direzione di $\mathbf{N}$, e $\mathbf{B}'$ è un multiplo di $\mathbf{N}$.

::: definition def:torsion (Torsione)
La **torsione** di $\boldsymbol{\beta}$ in $s$ è il numero $\tau(s)$ tale che
$$ \mathbf{B}'(s) = -\tau(s) \, \mathbf{N}(s) . $$
:::

::: lean def:torsion
:::

Il segno meno rende positiva la torsione di un'elica che si avvolge come una comune vite, come mostra l'@ex:cur-helix-frenet. A differenza della curvatura, la torsione ha un segno. Una curva e la sua immagine speculare hanno torsioni di segno opposto.

::: theorem thm:frenet-equations (Equazioni di Frenet)
Sia $\boldsymbol{\beta}$ una curva a velocità unitaria in $\mathbb{R}^3$ di classe $C^3$ con $\kappa > 0$. Allora
$$ \mathbf{T}' = \kappa \mathbf{N} , \qquad \mathbf{N}' = -\kappa \mathbf{T} + \tau \mathbf{B} , \qquad \mathbf{B}' = -\tau \mathbf{N} . $$ {#eq:cur-frenet}
:::

::: proof
La prima equazione è la definizione di $\mathbf{N}$, e la terza è la definizione di $\tau$. Per la seconda scriviamo $\mathbf{N}'$ nella base ortonormale, $\mathbf{N}' = (\mathbf{N}' \cdot \mathbf{T})\mathbf{T} + (\mathbf{N}' \cdot \mathbf{N})\mathbf{N} + (\mathbf{N}' \cdot \mathbf{B})\mathbf{B}$. Deriviamo i prodotti costanti $\mathbf{N} \cdot \mathbf{T} = 0$, $\mathbf{N} \cdot \mathbf{N} = 1$ e $\mathbf{N} \cdot \mathbf{B} = 0$:
$$ \mathbf{N}' \cdot \mathbf{T} = -\mathbf{N} \cdot \mathbf{T}' = -\kappa , \qquad \mathbf{N}' \cdot \mathbf{N} = 0 , \qquad \mathbf{N}' \cdot \mathbf{B} = -\mathbf{N} \cdot \mathbf{B}' = \tau . $$
Questi sono i tre coefficienti.
:::

::: lean thm:frenet-equations
:::

In forma matriciale, le equazioni dicono che il triedro ruota secondo una matrice antisimmetrica:
$$ \frac{d}{ds} \begin{pmatrix} \mathbf{T} \\ \mathbf{N} \\ \mathbf{B} \end{pmatrix} = \begin{pmatrix} 0 & \kappa & 0 \\ -\kappa & 0 & \tau \\ 0 & -\tau & 0 \end{pmatrix} \begin{pmatrix} \mathbf{T} \\ \mathbf{N} \\ \mathbf{B} \end{pmatrix} . $$
La matrice è antisimmetrica perché il triedro resta ortonormale. La curvatura è il tasso con cui $\mathbf{T}$ ruota verso $\mathbf{N}$, e la torsione è il tasso con cui $\mathbf{N}$ ruota verso $\mathbf{B}$, una rotazione attorno alla tangente.

::: example ex:cur-helix-frenet (Il triedro di Frenet di un'elica)
Prendiamo l'elica parametrizzata per lunghezza d'arco dall'@ex:cur-arc-length-examples, $\boldsymbol{\beta}(s) = (r\cos(s/w), \, r\sin(s/w), \, cs/w)$ con $r > 0$ e $w = \sqrt{r^2 + c^2}$. Scriviamo $\theta = s/w$. Allora
$$ \mathbf{T} = \tfrac{1}{w}(-r\sin\theta, \, r\cos\theta, \, c) , \qquad \mathbf{T}' = \tfrac{1}{w^2}(-r\cos\theta, \, -r\sin\theta, \, 0) . $$
Quindi $\kappa = r/w^2 = r/(r^2 + c^2)$, e $\mathbf{N} = (-\cos\theta, -\sin\theta, 0)$ punta dalla curva all'asse, orizzontalmente. La binormale è
$$ \mathbf{B} = \mathbf{T} \times \mathbf{N} = \tfrac{1}{w}(c\sin\theta, \, -c\cos\theta, \, r) , \qquad \mathbf{B}' = \tfrac{c}{w^2}(\cos\theta, \sin\theta, 0) = -\tfrac{c}{w^2}\mathbf{N} . $$
Quindi $\tau = c/(r^2 + c^2)$. Sia la curvatura sia la torsione sono costanti. Per $c > 0$ l'elica si avvolge in senso antiorario mentre sale, come una comune vite, e la sua torsione è positiva. Per $c = 0$ l'elica è una circonferenza di raggio $r$, con $\kappa = 1/r$ e $\tau = 0$. La @fig:cur-helix-frenet mostra il triedro in tre punti.
:::

::: figure fig:cur-helix-frenet {fig=n2-helix-frenet width=0.7}
Due giri dell'elica $(\cos t, \sin t, 0.25\,t)$ con il suo triedro di Frenet in tre punti. La tangente $\mathbf{T}$ segue la curva, la normale principale $\mathbf{N}$ punta orizzontalmente verso l'asse, e la binormale $\mathbf{B}$ è vicina alla direzione dell'asse. Tutti i triedri sono congruenti, poiché $\kappa$ e $\tau$ sono costanti.
:::

## Curve piane

La torsione misura quanto una curva abbandona un piano. La proposizione seguente lo rende esatto in una direzione, e l'@exr:cur-planar-torsion chiede l'altra.

::: proposition prop:cur-torsion-zero-planar (Torsione nulla implica una curva piana) {lean="none: the proof needs the second and third Frenet equations, which this library has not stated yet"}
Sia $\boldsymbol{\beta}$ una curva a velocità unitaria in $\mathbb{R}^3$ di classe $C^3$ su un intervallo, con $\kappa > 0$ e $\tau = 0$ in ogni punto. Allora $\boldsymbol{\beta}$ sta in un piano.
:::

::: proof
Poiché $\mathbf{B}' = -\tau \mathbf{N} = \mathbf{0}$, la binormale è un vettore costante $\mathbf{B}_0$ per la @prop:zero-derivative-constant, applicata a ogni coordinata. Fissiamo un parametro $s_0$ e poniamo $g(s) = (\boldsymbol{\beta}(s) - \boldsymbol{\beta}(s_0)) \cdot \mathbf{B}_0$. Allora $g' = \mathbf{T} \cdot \mathbf{B}_0 = 0$, quindi $g$ è costante, e $g(s_0) = 0$. Quindi ogni punto $\boldsymbol{\beta}(s)$ sta nel piano passante per $\boldsymbol{\beta}(s_0)$ con vettore normale $\mathbf{B}_0$.
:::

Per una curva con qualsiasi parametro esiste una formula simile all'@eq:cur-curvature-space,
$$ \tau = \frac{(\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'') \cdot \boldsymbol{\gamma}'''}{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2} , $$ {#eq:cur-torsion-formula}
che si ricava nell'@exr:cur-torsion-formula. Il numeratore è un determinante con colonne $\boldsymbol{\gamma}'$, $\boldsymbol{\gamma}''$, $\boldsymbol{\gamma}'''$. Esso vale 0 quando le tre derivate sono complanari, quindi una curva che sta in un piano ha torsione 0.

::: remark rem:cur-fundamental-theorem (Curvatura e torsione determinano la curva)
Le equazioni di Frenet (@eq:cur-frenet) costituiscono un sistema lineare di equazioni differenziali per il triedro. Un teorema su tali sistemi garantisce che per funzioni continue $\kappa > 0$ e $\tau$ su un intervallo esiste una curva a velocità unitaria con questa curvatura e questa torsione. Due tali curve differiscono per una rotazione seguita da una traslazione. Questo è il teorema fondamentale della teoria locale delle curve. In particolare, una curva con $\kappa > 0$ costante e $\tau \ne 0$ costante è un'elica.
:::

::: check chk:cur-frenet
1. Per l'elica $(\cos t, \sin t, t)$ trova $\mathbf{T}$, $\mathbf{N}$, $\mathbf{B}$, $\kappa$ e $\tau$ in $t = 0$.
2. Una curva a velocità unitaria ha $\mathbf{N}' = -\kappa\mathbf{T}$ in ogni punto. Qual è la sua torsione, e che cosa puoi dire sulla sua forma?
:::
