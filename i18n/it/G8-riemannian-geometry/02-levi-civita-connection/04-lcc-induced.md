---
title: Nuove connessioni da connessioni vecchie
source: content/G8-riemannian-geometry/02-levi-civita-connection/04-lcc-induced.md
source_hash: "ef00eb6e"
translator: agent
reviewed_by: ""
---

Una connessione su $E$ e una su $F$ danno connessioni su tutti i fibrati che l'algebra lineare costruisce a partire da $E$ e $F$. La regola del prodotto le trova tutte.

::: proposition prop:lcc-induced (Connessioni indotte)
Siano $E$ e $F$ fibrati su $M$ con connessioni, tutte indicate con $\nabla$. Sui fibrati seguenti esiste una sola connessione con le regole date, per sezioni $s$ di $E$ e $u$ di $F$.

1. Su $E \oplus F$: $\nabla_X(s, u) = (\nabla_X s, \nabla_X u)$.
2. Sul duale $E^*$: $(\nabla_X \lambda)(s) = X(\lambda(s)) - \lambda(\nabla_X s)$.
3. Su $E \otimes F$: $\nabla_X(s \otimes u) = \nabla_X s \otimes u + s \otimes \nabla_X u$.
4. Su $\operatorname{Hom}(E, F)$: $(\nabla_X B)(s) = \nabla_X(Bs) - B(\nabla_X s)$.
5. Sul pullback $f^*E \to N$ con un'applicazione liscia $f \colon N \to M$: $\nabla_v(s \circ f) = \nabla_{df(v)} s$ per $v \in TN$.
:::

::: proof
La regola 1 non richiede dimostrazione. Nella regola 4 sostituisci $s$ con $hs$ per una funzione $h$. I termini $(Xh) Bs$ si cancellano, quindi il secondo membro è lineare nelle funzioni rispetto a $s$. Così si definisce una sezione $\nabla_X B$ di $\operatorname{Hom}(E, F)$. La regola del prodotto per $B$ segue da quella su $F$. La regola 2 è il caso $F = M \times \mathbb{R}$, oppure $M \times \mathbb{C}$ per un fibrato complesso, con la connessione banale.

Per la regola 3, prendi riferimenti $(s_j)$ e $(u_b)$, e definisci $\nabla_X$ su $s_j \otimes u_b$ con la regola e sulle combinazioni con la regola del prodotto. Allora la regola vale per tutti i prodotti $s \otimes u$, poiché tutti e due i membri cambiano nello stesso modo quando $s$ o $u$ viene moltiplicato per una funzione. Quindi la definizione non dipende dai riferimenti.

Per la regola 5, un riferimento $(s_j)$ di $E$ su $U$ dà il riferimento $(s_j \circ f)$ di $f^*E$ su $f^{-1}(U)$. La regola impone che la matrice della connessione sia $f^*\omega$. Per l'@eq:lcc-change-of-frame i pullback delle matrici in due riferimenti appartengono alla stessa connessione, poiché il pullback commuta con $d$ e con i prodotti.
:::

In riferimenti con matrici $\omega_E$ e $\omega_F$, una sezione di $\operatorname{Hom}(E, F)$ è una matrice $B$ di funzioni, e la regola 4 diventa
$$ \nabla B = dB + \omega_F B - B \, \omega_E . $$ {#eq:lcc-hom-matrix}
La matrice su $E^*$ è $-\omega_E^{\mathsf{T}}$. Per una curva $c \colon I \to M$ e il campo $d/dt$ su $I$, la regola 5 dà una connessione su $c^*E$, ed è l'applicazione $D_t$ del @thm:lcc-along-curve.

Per una forma bilineare $h$ su $E$, sezione di $E^* \otimes E^*$, le regole 2 e 3 danno
$$ (\nabla_X h)(s, u) = X\big( h(s, u) \big) - h(\nabla_X s, u) - h(s, \nabla_X u) . $$ {#eq:lcc-bilinear}

## Connessioni che conservano una metrica

Sia $E$ dotato di una metrica, una famiglia liscia di prodotti scalari $\langle \cdot, \cdot \rangle$ sulle fibre. Su un fibrato complesso si prendono prodotti scalari hermitiani, lineari nel primo argomento.

::: definition def:lcc-metric (Connessione metrica)
Una **connessione metrica** è una connessione su $E$ tale che
$$ X \langle s, u \rangle = \langle \nabla_X s, u \rangle + \langle s, \nabla_X u \rangle $$ {#eq:lcc-metric}
per tutti i campi vettoriali $X$ e tutte le sezioni $s$ e $u$.
:::

Per l'@eq:lcc-bilinear questo dice che $\nabla \langle \cdot, \cdot \rangle = 0$: la metrica stessa è parallela.

::: proposition prop:lcc-metric (Tre modi di dire metrica)
Per una connessione $\nabla$ su un fibrato $E$ dotato di metrica, le seguenti condizioni sono equivalenti.

1. $\nabla$ è una connessione metrica.
2. Per ogni curva $c$ da $p$ a $q$, il trasporto $P_c \colon E_p \to E_q$ conserva i prodotti scalari.
3. In ogni riferimento ortonormale, $\omega^i_j = -\overline{\omega^j_i}$. Per un fibrato reale questo dice che $\omega$ è antisimmetrica.
:::

Per 1 implica 2, deriva $\langle s, u \rangle$ per due sezioni parallele lungo $c$. Per 3, sostituisci le sezioni di un riferimento ortonormale nell'@eq:lcc-metric. L'@exr:lcc-prove-metric chiede i dettagli.

Ogni fibrato dotato di metrica ha una connessione metrica. Sul dominio di un riferimento ortonormale, la connessione banale ne è una. Una somma $\sum_\alpha \chi_\alpha \nabla^\alpha$ come nella dimostrazione della @prop:lcc-affine conserva l'@eq:lcc-metric, poiché l'equazione è lineare in $\nabla$ e $\sum_\alpha \chi_\alpha = 1$.

::: example ex:lcc-subbundle (Sottofibrati)
Sia $E \subseteq M \times \mathbb{R}^N$ un sottofibrato, con il prodotto scalare di $\mathbb{R}^N$ sulle sue fibre. La connessione per proiezione è metrica: $X \langle s, u \rangle = \langle Xs, u \rangle + \langle s, Xu \rangle$, e $u$ sta nella fibra, quindi conta solo la proiezione di $Xs$. Lo stesso vale in $M \times \mathbb{C}^N$.
:::

::: example ex:lcc-tautological (Il fibrato in rette)
Un punto di $\mathbb{C}P^1$ è una retta in $\mathbb{C}^2$ per $0$. Il fibrato in rette $L \subseteq \mathbb{C}P^1 \times \mathbb{C}^2$ ha questa retta come fibra, come nel caso reale (@def:vbd-tautological). Prendi la connessione per proiezione. Sulle rette $[1 : z]$ con $z \in \mathbb{C}$, la sezione $s = (1, z)$ è un riferimento. La sua derivata è $ds = (0, dz)$. La proiezione di $(0, dz)$ sulla retta di $s$ è $\frac{\langle (0, dz), s \rangle}{\langle s, s \rangle} s$, quindi
$$ \omega = \frac{\bar{z} \, dz}{1 + |z|^2} . $$ {#eq:lcc-tautological-form}
:::

::: check chk:lcc-induced
1. Sia $\nabla$ una connessione su $E$. Quale sezione di $\operatorname{End} E$ è sempre parallela?
2. Calcola $\nabla(dx^k)$ su $T^*M$ a partire dai simboli di Christoffel di una connessione su $TM$.
3. Sia $c$ una curva chiusa in una superficie orientabile dotata di metrica riemanniana, e sia $\nabla$ una connessione metrica sul fibrato tangente. Perché $P_c$ è una rotazione?
:::
