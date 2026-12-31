---
title: Dalle velocità ai momenti
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/01-hmec-opening.md
source_hash: "4e61fadb"
translator: agent
reviewed_by: ""
---

Le equazioni di Lagrange hanno la forma $\frac{d}{dt}(\partial L/\partial v^i) = \partial L/\partial q^i$. La quantità la cui derivata è data a sinistra non è la velocità. È la derivata di $L$ rispetto alla velocità, e il @pit:lagm-canonical-momentum l'ha chiamata momento coniugato.

## Il momento è un covettore

Sia $L$ una [[lagrangian-function|lagrangiana]] su una varietà $Q$ di dimensione $n$ (@def:lagm-lagrangian). Nello spazio tangente $T_qQ$ la funzione $v \mapsto L(q, v)$ è una funzione liscia su uno spazio vettoriale. La sua derivata in $v$ è un'applicazione lineare $T_qQ \to \mathbb{R}$, cioè un elemento dello [[cotangent-bundle|spazio cotangente]] $T_q^*Q$ della @def:tgt-cotangent-space.

::: definition def:hmec-legendre-map (Applicazione di Legendre)
L'**applicazione di Legendre** di una lagrangiana $L$ su $Q$ è l'applicazione $\mathbb{F}L \colon TQ \to T^*Q$ data da
$$ \mathbb{F}L(q, v)(w) = \frac{d}{ds}L(q, v + sw)\Big|_{s = 0} , \qquad v, w \in T_qQ . $$ {#eq:hmec-legendre-map}
Il covettore $p = \mathbb{F}L(q, v)$ è l'**momento coniugato** in $(q, v)$. In una carta naturale le sue componenti sono
$$ p_i = \frac{\partial L}{\partial v^i}(q, v) , \qquad i = 1, \dots, n . $$ {#eq:hmec-momentum}
Se $L$ dipende da $t$, c'è un'applicazione di questo tipo per ogni istante.
:::

La definizione usa solo lo spazio vettoriale $T_qQ$, quindi non dipende da una carta. Le componenti lo mostrano. Con un cambio di carta $\tilde{q} = \tau(q)$ le velocità si trasformano in $\tilde{v} = D\tau(q)v$. La regola della catena dà $p = D\tau(q)^{\mathsf T}\tilde{p}$, che è la regola @eq:tgt-covector-change per i covettori. Una velocità e un momento non sono vettori dello stesso tipo, e si possono confrontare solo quando $L$ è assegnata.

::: example ex:hmec-polar-momentum (Momenti in coordinate polari)
Per un punto libero di massa $m$ nel piano, $L = \frac12m(r'^2 + r^2\theta'^2)$. Quindi $p_r = mr'$ e $p_\theta = mr^2\theta'$. Il secondo è il momento angolare dell'@eq:nwtn-m-polar. Non è la massa per una componente della velocità, e ha unità diverse da quelle di $p_r$. Il prodotto $p_r \cdot r' + p_\theta \cdot \theta'$ ha le unità di un'energia, come in ogni carta.
:::

## Lagrangiane regolari e iperregolari

Per usare $(q, p)$ al posto di $(q, v)$ dobbiamo poter tornare indietro. In una carta naturale sia $W = (\partial^2L/\partial v^i\partial v^j)$ la matrice della @prop:lagm-second-order-field. La derivata di $\mathbb{F}L$ nelle coordinate $(q, v)$ e $(q, p)$ è
$$ \begin{pmatrix} I & 0 \\ * & W \end{pmatrix} , \qquad \text{con determinante} \quad \det W . $$ {#eq:hmec-fl-derivative}

::: definition def:hmec-hyperregular (Lagrangiane regolari e iperregolari)
Una lagrangiana $L$ su $Q$ si dice **regolare** se $W$ è invertibile in ogni punto di $TQ$. Si dice **lagrangiana iperregolare** se $\mathbb{F}L \colon TQ \to T^*Q$ è un diffeomorfismo. Se $L$ dipende da $t$, ciò deve valere a ogni istante.
:::

Per l'@eq:hmec-fl-derivative e il teorema della funzione inversa (@thm:inverse-function), $L$ è regolare esattamente quando $\mathbb{F}L$ è un [[local-diffeomorphism|diffeomorfismo locale]]. Quindi una $L$ iperregolare è regolare, ma il viceversa è falso.

::: example ex:hmec-three-lagrangians (Tre lagrangiane sulla retta)
1. Per $L = \frac12mv^2 - U(q)$ con $m > 0$ si ha $p = mv$. Questa $L$ è iperregolare.
2. Per $L = e^v$ si ha $p = e^v$ e $W = e^v > 0$. Questa $L$ è regolare. Ma compaiono solo i momenti $p > 0$, quindi $L$ non è iperregolare.
3. Per $L = \frac14v^4$ si ha $p = v^3$. L'applicazione è una biiezione, ma $W = 3v^2$ vale $0$ in $v = 0$, e l'inversa $v = p^{1/3}$ non è liscia lì. Quindi $L$ non è regolare.
:::

Per un sistema meccanico l'energia cinetica è una [[riemannian-metric|metrica riemanniana]], e tutto si comporta bene.

::: proposition prop:hmec-natural-legendre (L'applicazione di Legendre di un sistema naturale)
Sia $L = \frac12\langle v, v\rangle_q - U(q)$ la lagrangiana di un [[natural-mechanical-system|sistema meccanico naturale]]. Allora $L$ è iperregolare e
$$ \mathbb{F}L(q, v) = \langle v, \cdot\,\rangle_q . $$
In una carta naturale $p = W(q)v$, dove $W(q) = (g_{ij}(q))$ è la matrice della metrica. Quindi $\mathbb{F}L$ è su ogni spazio tangente l'isomorfismo lineare $T_qQ \to T_q^*Q$ che la metrica determina.
:::

::: proof
Si ha $L(q, v + sw) = L(q, v) + s\langle v, w\rangle_q + \frac12s^2\langle w, w\rangle_q$. La derivata in $s = 0$ è $\langle v, w\rangle_q$. In una carta questa vale $\sum g_{ij}(q)v^iw^j$, quindi $p = W(q)v$ e la matrice della @def:hmec-hyperregular è $W(q)$. È definita positiva, quindi $v = W(q)^{-1}p$. Così $\mathbb{F}L$ è una biiezione e la sua inversa ha componenti lisce, poiché gli elementi di $W(q)^{-1}$ sono lisce.
:::

La @fig:hmec-legendre-map mostra questa applicazione per una perlina su un'ellisse. Nello spazio delle configurazioni c'è una circonferenza, mentre $TQ$ e $T^*Q$ sono tutti e due cilindri. Ma una circonferenza a velocità costante in $TQ$ non è una circonferenza a momento costante in $T^*Q$.

::: figure fig:hmec-legendre-map {fig=c8-hmec-legendre-map width=1.0}
L'applicazione di Legendre di una perlina libera di massa $1$ su un'ellisse, nel punto $(1.3\cos q, 0.7\sin q)$. (a) Il fibrato tangente con le curve $v = 0$, $v = \pm\frac12$ e $v = \pm1$. (b) Le loro immagini nel fibrato cotangente, con $p = (1.69\sin^2q + 0.49\cos^2q)\,v$. Ogni retta verticale va nella retta verticale con lo stesso $q$ per mezzo di un'applicazione lineare, e il fattore dipende da $q$.
:::

Per il pendolo il fattore è costante: $p = m\ell^2v$. Per questo i suoi due ritratti di fase si somigliano.

::: check chk:hmec-opening
1. Trova il momento coniugato per $L = \frac12m\ell^2v^2 + bv$ con $b$ costante. $L$ è iperregolare?
2. Un punto si muove con $L = -mc_0^2\sqrt{1 - v^2/c_0^2}$ per $\lvert v\rvert < c_0$. Dimostra che $v \mapsto p$ è una biiezione di $(-c_0, c_0)$ su $\mathbb{R}$ e trova $v$ in funzione di $p$.
3. In coordinate polari, esprimi $p_r$ e $p_\theta$ in termini di $x$, $y$, $p_x$ e $p_y$.
:::
