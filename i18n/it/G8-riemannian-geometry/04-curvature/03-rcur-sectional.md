---
title: Curvature sezionale
source: content/G8-riemannian-geometry/04-curvature/03-rcur-sectional.md
source_hash: "932129b0"
translator: agent
reviewed_by: ""
---

::: definition def:rcur-sectional (Curvatura sezionale)
Sia $\sigma \subseteq T_pM$ un piano, cioè un sottospazio di dimensione $2$, con base $u, v$. La **curvatura sezionale** di $\sigma$ è
$$ K(\sigma) = K(u, v) = \frac{\langle R(u, v) v, u \rangle}{|u|^2 |v|^2 - \langle u, v \rangle^2} . $$ {#eq:rcur-sectional}
:::

Il denominatore è il quadrato dell'area del parallelogramma di $u$ e $v$. Un cambio di base con una matrice di determinante $d$ moltiplica numeratore e denominatore per $d^2$, perché $R(u, v, z, w)$ è antisimmetrica in $u, v$ e in $z, w$. Quindi $K(\sigma)$ dipende solo dal piano.

Per $n = 2$ esiste un solo piano in ogni punto, e $K$ è una funzione su $M$. La chiamiamo curvatura gaussiana anche quando $M$ non è contenuta in $\mathbb{R}^3$. Per una superficie in $\mathbb{R}^3$ è la [[gauss-curvature|curvatura gaussiana]] di G3, come abbiamo visto dopo l'@eq:rcur-chart. L'@ex:lcc-warped-frame dà $K = -f''/f$ per la metrica $dr^2 + f(r)^2 d\theta^2$.

::: example ex:rcur-spheroid (Uno sferoide)
Ruota l'ellisse con semiassi $1$ e $c$ attorno all'asse di semi-lunghezza $c$. Il punto $(\sin\varphi \cos\theta, \sin\varphi \sin\theta, c \cos\varphi)$ dà la metrica $w^2 d\varphi^2 + \sin^2\varphi \, d\theta^2$ con $w^2 = \cos^2\varphi + c^2 \sin^2\varphi$. La lunghezza d'arco $r$ del meridiano soddisfa $dr = w \, d\varphi$. Con $f = \sin\varphi$ ottieni $\frac{df}{dr} = \frac{\cos\varphi}{w}$. Poiché $w^2 + (c^2 - 1) \cos^2\varphi = c^2$, la derivata seconda è $-\frac{c^2 \sin\varphi}{w^4}$, e $K = \frac{c^2}{w^4}$. Ai poli $K = c^2$, e all'equatore $K = 1/c^2$.
:::

## I piani determinano il tensore

::: proposition prop:rcur-sectional-determines (La curvatura sezionale determina il tensore)
Siano $R$ e $R'$ in $\mathcal{R}(V)$. Se $R(u, v, v, u) = R'(u, v, v, u)$ per ogni $u, v \in V$, allora $R = R'$.
:::

::: proof
La differenza $D = R - R'$ sta in $\mathcal{R}(V)$, e $D(u, v, v, u) = 0$ per ogni $u, v$. Sostituisci $u + w$ al posto di $u$. I termini misti danno $D(u, v, v, w) + D(w, v, v, u) = 0$. Per le simmetrie i due termini sono uguali: $D(w, v, v, u) = D(v, u, w, v) = D(u, v, v, w)$. Quindi $D(u, v, v, w) = 0$. Ora sostituisci $v + z$ al posto di $v$. Si ottiene $D(u, v, z, w) = -D(u, z, v, w)$, quindi $D$ è antisimmetrico nel secondo e nel terzo argomento. È antisimmetrico anche nel primo e nel secondo argomento. Quindi non cambia con uno scambio ciclico dei primi tre argomenti, e la prima identità di Bianchi dà $3D = 0$.
:::

::: corollary cor:rcur-constant (Curvature costante)
In un punto $p$ tutti i piani hanno curvatura sezionale $k$ se e solo se
$$ R(X, Y) Z = k \big( \langle Y, Z \rangle X - \langle X, Z \rangle Y \big) \qquad \text{per ogni } X, Y, Z \in T_pM . $$ {#eq:rcur-constant}
:::

::: proof
Il secondo membro dell'@eq:rcur-constant, moltiplicato scalarmente per $W$, è una forma in $\mathcal{R}(T_pM)$ con $K(\sigma) = k$. Per la @prop:rcur-sectional-determines è l'unica.
:::

In una carta $R_{ijkl} = k \, (g_{il} g_{jk} - g_{ik} g_{jl})$. Diciamo che $M$ ha curvatura costante $k$ se tutti i piani in tutti i punti hanno $K(\sigma) = k$.

::: example ex:rcur-models (I tre spazi modello)
Sia $\kappa$ uguale a $1$, $0$ o $-1$, e prendi la metrica $g = \big( 1 + \frac{\kappa}{4} |x|^2 \big)^{-2} \sum_i (dx^i)^2$. Per $\kappa = 1$ è la sfera unitaria $S^n$ nella carta di proiezione stereografica, e per $\kappa = -1$ è $\mathbb{H}^n$ nel modello a palla della @prop:rmet-hyperbolic-models. In tutti e due i casi abbiamo posto $\frac{x}{2}$ al posto delle coordinate abituali. Poiché $g_{ij} = \big( 1 - \frac{\kappa}{2} |x|^2 + \dots \big) \delta_{ij}$, in $x = 0$ le derivate prime si annullano, e $\partial_k \partial_l g_{ij} = -\kappa \, \delta_{kl} \delta_{ij}$. Per l'@eq:rcur-chart
$$ R_{ijkl} = \tfrac{\kappa}{2} \big( {-\delta_{ik} \delta_{jl}} - \delta_{jl} \delta_{ik} + \delta_{il} \delta_{jk} + \delta_{jk} \delta_{il} \big) = \kappa \, ( \delta_{il} \delta_{jk} - \delta_{ik} \delta_{jl} ) . $$
Quindi tutti i piani in questo punto hanno curvatura $\kappa$. Per la @prop:rmet-models-symmetric un'isometria manda questo punto in qualunque altro. Quindi $S^n$, $\mathbb{R}^n$ e $\mathbb{H}^n$ hanno curvature costanti $1$, $0$ e $-1$.
:::

Se moltiplichi $g$ per una costante $c^2$, allora $\nabla$ e $R(X, Y)Z$ non cambiano, e $K$ viene diviso per $c^2$. Quindi $S^n(r)$ ha curvatura $1/r^2$.

## Un prodotto

::: example ex:rcur-two-spheres (Piani in un prodotto di due sfere)
Sia $M = S^2 \times S^2$ con la metrica prodotto, e scrivi $u = u_1 + u_2$ per le componenti di un vettore nei due fattori. Per l'@exr:lcc-product il tensore di curvatura è la somma dei due tensori, quindi
$$ \langle R(u, v)v, u \rangle = |u_1 \wedge v_1|^2 + |u_2 \wedge v_2|^2 , \qquad |a \wedge b|^2 = |a|^2 |b|^2 - \langle a, b \rangle^2 . $$ {#eq:rcur-product}
Per $u, v$ ortonormali questa è $K(u, v)$. Con $|u_1|^2 = a$ e $|v_1|^2 = b$ ottieni $0 \le K(u, v) \le ab + (1 - a)(1 - b) \le 1$. Il valore $1$ si ha per i due piani tangenti dei fattori. Il valore $0$ si ha per un piano con una direzione da ogni fattore. Questo è tangente a un toro piatto, il prodotto di due circonferenze massime.

Per vedere i valori intermedi, siano $(e_1, e_2)$ e $(f_1, f_2)$ basi ortonormali nei due fattori, e prendi il piano di $u = \cos\alpha \, e_1 + \sin\alpha \, f_1$ e $v = \cos\beta \, e_2 + \sin\beta \, f_2$. Allora $K = \cos^2\alpha \cos^2\beta + \sin^2\alpha \sin^2\beta$ (@fig:rcur-planes).
:::

::: figure fig:rcur-planes {fig=g8-rcur-planes width=1.0}
La curvatura sezionale dei piani di $S^2 \times S^2$ nell'@ex:rcur-two-spheres. (a) Linee di livello di $K$ in funzione degli angoli $\alpha$ e $\beta$. Il valore $1$ è in due angoli opposti, e $0$ negli altri due. (b) $K$ lungo la diagonale $\alpha = \beta$ e lungo $\alpha + \beta = 90^\circ$. Tutti i piani con $\alpha = 45^\circ$ hanno $K = \frac{1}{2}$.
:::

::: check chk:rcur-sectional
1. Calcola $K$ per la metrica $dr^2 + e^{2r} d\theta^2$.
2. Quali sono le curvature sezionali di $S^2(r) \times \mathbb{R}$?
3. Trova una coppia ortonormale in $S^2 \times S^2$ con $K(u, v) = \frac{1}{4}$.
:::
