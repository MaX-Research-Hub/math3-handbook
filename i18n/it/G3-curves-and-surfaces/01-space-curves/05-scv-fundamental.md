---
title: Il teorema fondamentale delle curve
source: content/G3-curves-and-surfaces/01-space-curves/05-scv-fundamental.md
source_hash: "947e4119"
translator: agent
reviewed_by: ""
---

N2 ha enunciato in un'osservazione che la curvatura e la torsione determinano una curva (@rem:cur-fundamental-theorem). Ora lo dimostriamo. La dimostrazione inverte le equazioni di Frenet. Invece di leggere $\kappa$ e $\tau$ da un triedro dato, risolviamo le equazioni rispetto al triedro con $\kappa$ e $\tau$ assegnate, e poi integriamo il vettore tangente per ottenere la curva. Due punti richiedono attenzione. La soluzione delle equazioni deve essere un triedro ortonormale, e la curva costruita con lui deve avere la curvatura e la torsione assegnate.

## Il triedro resta ortonormale

Scriviamo il triedro come matrice $F$ le cui righe sono $\mathbf{T}$, $\mathbf{N}$ e $\mathbf{B}$. Le equazioni di Frenet dell'@eq:cur-frenet dicono $F' = KF$ con
$$ K = \begin{pmatrix} 0 & \kappa & 0 \\ -\kappa & 0 & \tau \\ 0 & -\tau & 0 \end{pmatrix} , \qquad K^{\mathsf T} = -K . $$ {#eq:scv-frenet-matrix}
Un triedro è ortonormale esattamente quando $F$ è una matrice ortogonale, cioè $FF^{\mathsf T} = I$. Una matrice $K$ antisimmetrica conserva questa proprietà.

::: lemma lem:scv-skew-orthonormal (I sistemi antisimmetrici mantengono i triedri ortonormali)
Sia $K : [a, b] \to \mathbb{R}^{3 \times 3}$ continua con $K(s)^{\mathsf T} = -K(s)$ per ogni $s$, e sia $F$ soluzione di $F' = KF$ con $F(s_0)$ ortogonale. Allora $F(s)$ è ortogonale e $\det F(s) = \det F(s_0)$ per ogni $s \in [a, b]$.
:::

::: proof
Sia $P = FF^{\mathsf T}$. Per la regola del prodotto e $K^{\mathsf T} = -K$,
$$ P' = F'F^{\mathsf T} + F(F')^{\mathsf T} = KFF^{\mathsf T} + FF^{\mathsf T}K^{\mathsf T} = KP - PK . $$
Questo è un sistema lineare per le nove componenti di $P$, a coefficienti continui, con $P(s_0) = I$. La funzione costante $I$ risolve lo stesso sistema, poiché $KI - IK = 0$. Per la parte di unicità del @thm:scv-linear-ode, $P(s) = I$ per ogni $s$. Quindi $F(s)$ è ortogonale e $\det F(s) = \pm 1$. Una funzione continua a valori in $\{1, -1\}$ su un intervallo è costante, per il teorema dei valori intermedi.
:::

## Il teorema

::: theorem thm:scv-fundamental (Teorema fondamentale della teoria locale delle curve)
Sia $I$ un intervallo, $\kappa : I \to \mathbb{R}$ di classe $C^1$ con $\kappa > 0$, e $\tau : I \to \mathbb{R}$ continua.

1. Esiste una curva $\boldsymbol{\beta} : I \to \mathbb{R}^3$ di classe $C^3$, parametrizzata per lunghezza d'arco, con curvatura $\kappa$ e torsione $\tau$.
2. Per $s_0 \in I$, un punto $\mathbf{p}_0$ e un triedro ortonormale $\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$ con $\mathbf{B}_0 = \mathbf{T}_0 \times \mathbf{N}_0$, esiste esattamente una curva di questo tipo con $\boldsymbol{\beta}(s_0) = \mathbf{p}_0$ e il triedro $\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$ in $s_0$.
3. Due curve su $I$ parametrizzate per lunghezza d'arco, con curvatura $\kappa$ e torsione $\tau$ differiscono per un moto rigido proprio: $\boldsymbol{\beta}_2 = M \circ \boldsymbol{\beta}_1$.
:::

::: proof
*Esistenza.* Supponiamo prima $I = [a, b]$. Sia $F$ la soluzione di $F' = KF$ su $I$ con $K$ data dall'@eq:scv-frenet-matrix e $F(s_0)$ la matrice le cui righe sono $\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$ (@thm:scv-linear-ode). Chiamiamo le sue righe $\mathbf{T}, \mathbf{N}, \mathbf{B}$. Per il @lem:scv-skew-orthonormal formano un triedro ortonormale per ogni $s$, con $\det F = \det F(s_0) = 1$, quindi $\mathbf{B} = \mathbf{T} \times \mathbf{N}$. Sia
$$ \boldsymbol{\beta}(s) = \mathbf{p}_0 + \int_{s_0}^s \mathbf{T}(u)\,du . $$
Allora $\boldsymbol{\beta}' = \mathbf{T}$ ha lunghezza $1$, e $\boldsymbol{\beta}'' = \mathbf{T}' = \kappa\mathbf{N}$. Poiché $\kappa$ e $\mathbf{N}$ sono di classe $C^1$, $\boldsymbol{\beta}$ è di classe $C^3$. La sua curvatura è $\lVert \kappa\mathbf{N} \rVert = \kappa$, la sua normale principale è $\mathbf{T}'/\kappa = \mathbf{N}$, e la sua binormale è $\mathbf{T} \times \mathbf{N} = \mathbf{B}$. Da $\mathbf{B}' = -\tau\mathbf{N}$, la sua torsione è $\tau$ (@def:torsion).

*Unicità.* Sia $\tilde{\boldsymbol{\beta}}$ un'altra curva di questo tipo, con lo stesso punto e lo stesso triedro in $s_0$. Per il @thm:frenet-equations il suo triedro $\tilde F$ soddisfa $\tilde F' = K\tilde F$ con la stessa $K$ e lo stesso valore in $s_0$. Per il @thm:scv-linear-ode, $\tilde F = F$. Quindi $\tilde{\boldsymbol{\beta}}' = \mathbf{T} = \boldsymbol{\beta}'$, e le due curve coincidono in $s_0$, quindi coincidono ovunque.

*Ogni intervallo.* Se $I$ non è chiuso e limitato, è l'unione di intervalli chiusi $[a_n, b_n]$ che contengono $s_0$ e crescono con $n$. Le curve su questi intervalli coincidono sulle intersezioni, per unicità, e insieme formano la curva su $I$.

*Moti rigidi.* Siano $\boldsymbol{\beta}_1$ e $\boldsymbol{\beta}_2$ con curvatura $\kappa$ e torsione $\tau$, e triedri $F_1$ e $F_2$. Sia $Q$ la matrice che trasforma il triedro di $\boldsymbol{\beta}_1$ in $s_0$ in quello di $\boldsymbol{\beta}_2$: $Q = F_2(s_0)^{\mathsf T}F_1(s_0)$. È ortogonale, e $\det Q = 1 \cdot 1 = 1$. Sia $M(\mathbf{x}) = Q\mathbf{x} + \boldsymbol{\beta}_2(s_0) - Q\boldsymbol{\beta}_1(s_0)$. Per la @prop:scv-invariance la curva $M \circ \boldsymbol{\beta}_1$ ha curvatura $\kappa$, torsione $\tau$, e il triedro $QF_1(s_0)$ come righe in $s_0$. Questo è il triedro di $\boldsymbol{\beta}_2$ in $s_0$, e $M(\boldsymbol{\beta}_1(s_0)) = \boldsymbol{\beta}_2(s_0)$. Per la parte 2, $M \circ \boldsymbol{\beta}_1 = \boldsymbol{\beta}_2$.
:::

Il teorema afferma che la forma di una curva nello spazio con $\kappa > 0$ è determinata da due funzioni, la sua curvatura e la sua torsione come funzioni della lunghezza d'arco. Queste sono le sue [equazioni naturali]{.idx}. Due curve con la stessa $\kappa$ e torsione $\tau$ di segno opposto sono immagini speculari. L'immagine speculare della prima ha torsione $-\tau$ per la @prop:scv-invariance, e per la parte 3 differisce dalla seconda per un moto proprio. Quindi le due differiscono per un moto improprio.

## Curvatura e torsione costanti

::: corollary cor:scv-helix-unique (Curve con curvatura e torsione costanti)
Siano $\kappa > 0$ e $\tau$ costanti. Ogni curva parametrizzata per lunghezza d'arco con curvatura $\kappa$ e torsione $\tau$ è, a meno di un moto rigido proprio, l'elica
$$ \boldsymbol{\beta}(s) = \big(r\cos(s/w), \, r\sin(s/w), \, cs/w\big) , \qquad r = \frac{\kappa}{\kappa^2 + \tau^2} , \quad c = \frac{\tau}{\kappa^2 + \tau^2} , \quad w = \sqrt{r^2 + c^2} . $$
Per $\tau = 0$ è una circonferenza di raggio $1/\kappa$.
:::

::: proof
Per l'@ex:cur-helix-frenet questa elica ha curvatura $r/w^2$ e torsione $c/w^2$, anche per $c \le 0$. Con i valori dati di $r$ e $c$, $w^2 = r^2 + c^2 = 1/(\kappa^2 + \tau^2)$, quindi $r/w^2 = \kappa$ e $c/w^2 = \tau$. La parte 3 del @thm:scv-fundamental completa la dimostrazione.
:::

Quindi l'elica ha tra le curve dello spazio il ruolo che la circonferenza gioca tra le curve piane: è l'unica curva che ha aspetto identico in ogni punto. Un moto rigido che trasla l'elica lungo se stessa, un movimento elicoidale, porta il punto in $s$ nel punto in $s + \ell$ per ogni $\ell$. La @fig:scv-helix-family mostra eliche con $\kappa = 1$. Al crescere di $\tau$ da $0$, la circonferenza si apre in un'elica il cui raggio si riduce e il cui passo prima cresce e poi decresce.

::: figure fig:scv-helix-family {fig=g3-scv-helix-family width=1.0}
Cinque curve parametrizzate per lunghezza d'arco, della stessa lunghezza, con curvatura $\kappa = 1$ e torsioni $0$, $0.3$, $0.7$, $1.2$ e $2$. Ognuna è un'elica di raggio $\kappa/(\kappa^2 + \tau^2)$, e la prima è la circonferenza unitaria.
:::

Lo stesso ragionamento vale per le funzioni periodiche. Se $\kappa$ e $\tau$ hanno periodo $\ell$, la curva $s \mapsto \boldsymbol{\beta}(s + \ell)$ ha la stessa curvatura e la stessa torsione di $\boldsymbol{\beta}$.

::: corollary cor:scv-periodic (Curvatura e torsione periodiche)
Se $\kappa$ e $\tau$ sono definite su $\mathbb{R}$ e hanno periodo $\ell > 0$, esiste un moto rigido proprio $M$ tale che $\boldsymbol{\beta}(s + \ell) = M(\boldsymbol{\beta}(s))$ per ogni $s$. La curva è chiusa con periodo $\ell$ esattamente quando $M$ è l'identità.
:::

::: proof
La parte 3 del @thm:scv-fundamental, applicata a $\boldsymbol{\beta}$ e $s \mapsto \boldsymbol{\beta}(s + \ell)$, dà $M$. Se $M$ è l'identità, $\boldsymbol{\beta}(s + \ell) = \boldsymbol{\beta}(s)$. Viceversa, supponiamo che la curva sia chiusa con periodo $\ell$. Allora $M$ fissa il punto $\boldsymbol{\beta}(s_0)$, e la sua parte lineare $Q$ fissa il triedro in $s_0$. Quindi $Q = I$, e $M$ è l'identità.
:::

Per quasi tutte le $\kappa$ e $\tau$ periodiche il moto $M$ non è l'identità, e la curva non è chiusa. I tratti che corrispondono ai periodi sono congruenti tra loro, come mostra la curva della @fig:scv-rebuild.

::: check chk:scv-fundamental
1. Quali curve parametrizzate per lunghezza d'arco hanno $\kappa = 2$ e $\tau = 0$? Quali hanno $\kappa = 1$ e $\tau = -1$?
2. Nella dimostrazione del @lem:scv-skew-orthonormal, dove si usa $K^{\mathsf T} = -K$?
3. Una curva parametrizzata per lunghezza d'arco ha $\kappa(s) = 1$ e $\tau(s) = 0$ per $s \le 0$, e $\kappa(s) = 1$, $\tau(s) = 1$ per $s > 0$. Descrivila.
:::
