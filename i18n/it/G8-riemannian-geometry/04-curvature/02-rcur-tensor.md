---
title: Il tensore di curvatura
source: content/G8-riemannian-geometry/04-curvature/02-rcur-tensor.md
source_hash: "dfefcce9"
translator: agent
reviewed_by: ""
---

Sia $(M, g)$ una varietà riemanniana con la connessione di Levi-Civita $\nabla$.

::: definition def:rcur-tensor (Tensore di curvatura di Riemann)
Il **tensore di curvatura di Riemann** di $M$ è la curvatura di $\nabla$,
$$ R(X, Y) Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z . $$ {#eq:rcur-tensor}
Usiamo la stessa lettera per la forma $4$-lineare $R(X, Y, Z, W) = \langle R(X, Y) Z, W \rangle$. Le sue componenti in una carta sono $R_{ijkl} = \langle R(\partial_i, \partial_j) \partial_k, \partial_l \rangle$.
:::

Il valore in $p$ dipende solo dai vettori in $p$ (@def:lcc-curvature). Un'isometria locale manda la connessione di Levi-Civita di una varietà in quella dell'altra, perché il @thm:lcc-levi-civita dice che ce n'è una sola. Quindi manda i tensori di curvatura l'uno nell'altro.

## Le componenti in una carta

Sia $\Gamma_{l,ij} = \langle \nabla_{\partial_i} \partial_j, \partial_l \rangle = \frac{1}{2} (\partial_i g_{jl} + \partial_j g_{il} - \partial_l g_{ij})$. I campi $\partial_i$ commutano, quindi la parentesi di Lie nell'@eq:rcur-tensor si annulla. La connessione è metrica, quindi
$$ \langle \nabla_{\partial_i} \nabla_{\partial_j} \partial_k, \partial_l \rangle = \partial_i \Gamma_{l,jk} - \langle \nabla_{\partial_j} \partial_k, \nabla_{\partial_i} \partial_l \rangle = \partial_i \Gamma_{l,jk} - g^{mp} \, \Gamma_{m,jk} \Gamma_{p,il} . $$
Scambia $i$ e $j$ e sottrai. Il termine $\partial_i \partial_j g_{kl}$ si cancella, e si ottiene
$$ R_{ijkl} = \tfrac{1}{2} \big( \partial_i \partial_k g_{jl} + \partial_j \partial_l g_{ik} - \partial_i \partial_l g_{jk} - \partial_j \partial_k g_{il} \big) + g^{mp} \big( \Gamma_{m,ik} \Gamma_{p,jl} - \Gamma_{m,jk} \Gamma_{p,il} \big) . $$ {#eq:rcur-chart}
In un punto con $g_{ij} = \delta_{ij}$ e $\partial_k g_{ij} = 0$, la componente $R_{1221}$ è il secondo membro dell'@eq:rcur-brioschi. Quindi per $n = 2$ il numero $R_{1221}$ è la curvatura gaussiana in quel punto.

::: pitfall pit:rcur-sign (Due segni e due ordini)
Alcuni libri usano $-R(X, Y)Z$, e altri scrivono $R_{ijkl}$ per quello che qui è $R_{ijlk}$. Verifica ogni formula sulla sfera unitaria. Lì $\langle R(X, Y)Y, X \rangle = +1$ per $X$, $Y$ ortonormali nella nostra convenzione (@eq:lcc-sphere-curvature).
:::

## Le simmetrie

::: proposition prop:rcur-symmetries (Simmetrie del tensore di curvatura)
Per tutti i vettori $X, Y, Z, W$ in un punto:

1. $R(X, Y, Z, W) = -R(Y, X, Z, W)$ e $R(X, Y, Z, W) = -R(X, Y, W, Z)$;
2. $R(X, Y) Z + R(Y, Z) X + R(Z, X) Y = 0$;
3. $R(X, Y, Z, W) = R(Z, W, X, Y)$.
:::

::: proof
La prima metà della parte 1 è chiara dall'@eq:rcur-tensor. Per la seconda metà prendi un riferimento ortonormale. La connessione è metrica, quindi la sua matrice $\omega$ è antisimmetrica per la @prop:lcc-metric. La matrice di curvatura è $\Omega = d\omega + \omega \wedge \omega$ (@thm:lcc-structure), e
$$ \Omega^j_i = d\omega^j_i + \omega^j_k \wedge \omega^k_i = -d\omega^i_j + \omega^k_j \wedge \omega^i_k = -\big( d\omega^i_j + \omega^i_k \wedge \omega^k_j \big) = -\Omega^i_j . $$

Per la parte 2 basta prendere i campi coordinati, poiché tutti e due i membri sono tensori. La somma dei tre termini è
$$ \nabla_i (\nabla_j \partial_k - \nabla_k \partial_j) + \nabla_j (\nabla_k \partial_i - \nabla_i \partial_k) + \nabla_k (\nabla_i \partial_j - \nabla_j \partial_i) , $$
dove $\nabla_i = \nabla_{\partial_i}$. Ogni parentesi di Lie è $0$, perché $\nabla$ non ha torsione.

Per la parte 3 guarda l'@eq:rcur-chart. Scambia $i$ con $k$ e $j$ con $l$. Le prime due derivate seconde non cambiano, le ultime due si scambiano di posto, e tutti e due i prodotti di simboli non cambiano, perché $\Gamma_{m,ij} = \Gamma_{m,ji}$ e $g^{mp} = g^{pm}$.
:::

La parte 2 è la prima delle due **identità di Bianchi**. La seconda è il @thm:rcur-bianchi. La parte 3 segue anche da 1 e 2 per via algebrica (@exr:rcur-pair-symmetry). Ora possiamo confrontare con l'@eq:rcur-count. Sia $V$ uno spazio vettoriale reale di dimensione $n$, e sia $\mathcal{R}(V)$ lo spazio delle forme $4$-lineari su $V$ con le proprietà 1, 2 e 3.

::: proposition prop:rcur-dimension (Il numero di componenti)
La dimensione di $\mathcal{R}(V)$ è $\frac{1}{12} n^2(n^2 - 1)$.
:::

::: proof
Per 1 e 3 una forma di questo tipo è una forma bilineare simmetrica su $\Lambda^2 V$, uno spazio di dimensione $N = \frac{1}{2} n(n-1)$. Lo spazio $S$ di queste forme ha dimensione $\frac{1}{2} N(N+1)$. Per $T \in S$ sia
$$ b(T)(x, y, z, w) = T(x, y, z, w) + T(y, z, x, w) + T(z, x, y, w) . $$
Questa forma è antisimmetrica in $x, y, z$. È inoltre antisimmetrica in $z, w$: per $z = w$ il primo termine è $0$ e gli altri due si cancellano per 3 e 1. Quindi $b$ manda $S$ in $\Lambda^4 V^*$. Se $T$ sta in $\Lambda^4 V^*$, allora $T \in S$ e $b(T) = 3T$, quindi $b$ è suriettiva. Il suo nucleo è $\mathcal{R}(V)$, e $\frac{1}{2} N(N+1) - \binom{n}{4} = \frac{1}{12} n^2(n^2-1)$.
:::

## Metriche piatte

::: theorem thm:rcur-flat (Metriche piatte)
Il tensore di curvatura di $M$ si annulla se e solo se ogni punto di $M$ ha un intorno isometrico a un insieme aperto di $\mathbb{R}^n$.
:::

::: proof
Le derivate delle funzioni costanti $\delta_{ij}$ si annullano, quindi $\mathbb{R}^n$ ha $R = 0$, e le isometrie locali conservano $R$.

Sia $R = 0$ e $p \in M$. Per il @thm:lcc-flat esiste un riferimento parallelo in un intorno di $p$. Con un cambio costante del riferimento lo possiamo rendere ortonormale in $p$. Le funzioni $\langle e_i, e_j \rangle$ sono costanti su un intorno connesso, perché $\nabla$ è metrica e $\nabla e_i = 0$. Quindi il riferimento è ortonormale su tutto l'intorno. Le sue forme di connessione sono $0$. Per l'@eq:lcc-cartan-first le forme duali soddisfano $d\theta^i = 0$. Su un intorno $U$ di $p$ che una carta manda su una palla, le $1$-forme chiuse sono esatte (@thm:drc-poincare-lemma), quindi $\theta^i = dx^i$ con funzioni $x^1, \dots, x^n$. Le differenziali $dx^i$ sono indipendenti in $p$. Quindi $x = (x^1, \dots, x^n)$ è un diffeomorfismo da un intorno più piccolo su un insieme aperto di $\mathbb{R}^n$, e $g = \sum_i (\theta^i)^2 = \sum_i (dx^i)^2$.
:::

Il teorema è locale. I tori piatti della Sezione 1.5 hanno $R = 0$, e sono compatti, quindi non sono isometrici a $\mathbb{R}^n$.

## Trasporto lungo un piccolo laccio

Prendi una carta attorno a $p$ e percorri il quadrato con lati $s \, \partial_1$ e $t \, \partial_2$, prima lungo $\partial_1$. Per l'@exr:lcc-small-square il trasporto lungo il quadrato è $P_{s,t} = 1 - st \, R(\partial_1, \partial_2) + {}$ termini dell'ordine $3$ in $(s, t)$. Quindi $-R(\partial_1, \partial_2) w$ è il limite di $\frac{1}{st} (P_{s,t} w - w)$. La @fig:rcur-loop mostra questo sulla sfera unitaria, con $s = t = h$ nelle coordinate di latitudine e longitudine.

::: figure fig:rcur-loop {fig=g8-rcur-loop width=1.0}
Trasporto lungo un quadratino sulla sfera unitaria. (a) Il vettore $w$ compie il giro del quadrato e ritorna come $P w$ (in colore), ruotato di un angolo. (b) La lunghezza della differenza tra $\frac{1}{h^2}(Pw - w)$ e $-R(\partial_1, \partial_2)w$ per quadrati di lato $h$ nelle coordinate. Tende a $0$ in modo proporzionale a $h$.
:::

::: check chk:rcur-tensor
1. Quali delle componenti $R_{1212}$, $R_{1221}$, $R_{1122}$, $R_{1123}$ sono $0$ su ogni varietà riemanniana?
2. Sia $n = 3$. Indica sei componenti di $R$ che determinano tutte le altre.
3. Un cono in $\mathbb{R}^3$ privo del vertice è piatto. È isometrico a un insieme aperto del piano?
:::
