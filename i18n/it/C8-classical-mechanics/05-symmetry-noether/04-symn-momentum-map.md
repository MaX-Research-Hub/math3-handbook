---
title: L'applicazione momento
source: content/C8-classical-mechanics/05-symmetry-noether/04-symn-momentum-map.md
source_hash: "a7d499ab"
translator: agent
reviewed_by: ""
---

Le rotazioni dello spazio hanno tre assi indipendenti, quindi danno tre integrali. Un [[lie-group|gruppo di Lie]] $G$ di dimensione $d$ dà $d$ integrali. Sono le componenti di un'unica applicazione a valori in uno spazio vettoriale di dimensione $d$ [@marsdenratiu1999, Capitoli 11 e 12; @arnold1989, Appendice 5].

## La definizione

Il gruppo $G$ agisca in modo liscio su $Q$ a sinistra. Per $\xi$ nell'[[lie-algebra-of-group|algebra di Lie]] $\mathfrak{g}$, sia $\xi_Q$ il generatore infinitesimale
$$ \xi_Q(p) = \frac{d}{ds}\Big|_{s=0} \exp(s\xi) \cdot p , $$ {#eq:symn-xi-q}
che G4 scrive $V_\xi$ (@eq:lgp-generator). È l'immagine di $\xi$ con la derivata in $e$ dell'applicazione $g \mapsto g \cdot p$, quindi è lineare in $\xi$. Diciamo che $G$ conserva $L$ se ogni applicazione $p \mapsto g \cdot p$ è una simmetria di $(Q, L)$.

::: definition def:symn-momentum-map (Applicazione momento)
L'**applicazione momento** dell'azione è l'applicazione $J \colon TQ \to \mathfrak{g}^*$ nello [[dual-space|spazio duale]] di $\mathfrak{g}$ data da
$$ \langle J(p, v), \xi\rangle = \Bigl\langle\frac{\partial L}{\partial v}(p, v), \xi_Q(p)\Bigr\rangle , \qquad \xi \in \mathfrak{g} . $$ {#eq:symn-momentum-map}
:::

::: lean def:symn-momentum-map
:::

Per ogni $\xi$ il numero $\langle J, \xi\rangle$ è la funzione $I_{\xi_Q}$ della @def:symn-noether-integral. La definizione non richiede che $G$ conservi $L$. Il teorema successivo, invece, sì.

::: theorem thm:symn-momentum-map (L'applicazione momento è costante lungo i moti)
Supponi che $G$ agisca su $Q$ e conservi $L$. Allora $J$ è costante lungo ogni moto di $(Q, L)$. Se $L$ non dipende da $t$ e $W$ è invertibile su $TQ$, ogni componente di $J$ in una base di $\mathfrak{g}^*$ è un primo integrale.
:::

::: proof
Fissa $\xi \in \mathfrak{g}$. Per il @thm:lgp-exponential, $s \mapsto \exp(s\xi)$ è un sottogruppo a un parametro di $G$. Quindi $h_s(p) = \exp(s\xi) \cdot p$ è un gruppo a un parametro di simmetrie con generatore $\xi_Q$. Per il @thm:symn-noether, $\langle J, \xi\rangle$ è costante lungo ogni moto. Questo vale per tutti i $\xi$ in una base di $\mathfrak{g}$, e questi numeri determinano $J$.
:::

::: lean thm:symn-momentum-map
:::

::: example ex:symn-so2 (Rotazioni del piano)
Il gruppo $G = SO(2)$ agisce su $Q = \mathbb{R}^2$ per rotazioni, e sia $L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\lvert\mathbf{x}\rvert)$ con $U(\lvert\mathbf{x}\rvert)$ liscia. L'algebra di Lie ha dimensione $1$. Il suo elemento $\xi$ è la rotazione con velocità angolare $\xi$, quindi $\exp(s\xi)$ è la rotazione di angolo $s\xi$ e
$$ \xi_Q(\mathbf{x}) = \xi\,(-x_2, x_1) . $$
Con $\partial L/\partial\mathbf{v} = m\mathbf{v}$, l'applicazione momento è
$$ \langle J(\mathbf{x}, \mathbf{v}), \xi\rangle = \xi\,m(x_1v_2 - x_2v_1) . $$ {#eq:symn-so2}
Quindi $J$ è il momento angolare, quando identifichiamo $\mathfrak{g}^*$ con $\mathbb{R}$. Nell'origine ogni $\xi_Q$ è $0$, e lì $J = 0$. L'angolo polare non ha un valore nell'origine, ma $J$ è definita su tutto $TQ$.
:::

## Come J cambia sotto il gruppo

Se ruoti un moto, il suo momento angolare ruota con esso. Per un gruppo generale l'enunciato richiede l'azione di $G$ sulla propria algebra di Lie. Per $g \in G$ sia $\mathrm{Ad}_g \colon \mathfrak{g} \to \mathfrak{g}$ la derivata in $e$ dell'applicazione $h \mapsto ghg^{-1}$. Per un gruppo di matrici, $\mathrm{Ad}_g\xi = g\xi g^{-1}$. Il gruppo agisce su $\mathfrak{g}^*$ a sinistra con $(g \cdot \mu)(\xi) = \mu(\mathrm{Ad}_{g^{-1}}\xi)$. L'inverso è necessario per ottenere un'azione a sinistra.

::: proposition prop:symn-equivariance (L'applicazione momento segue l'azione)
Supponi che $G$ agisca su $Q$ e conservi $L$, e sia $g \cdot (p, v)$ il sollevamento tangente di $p \mapsto g \cdot p$. Allora
$$ \langle J(g \cdot (p, v)), \xi\rangle = \langle J(p, v), \mathrm{Ad}_{g^{-1}}\xi\rangle , \qquad g \in G , \ \xi \in \mathfrak{g} . $$ {#eq:symn-equivariance}
:::

::: lean prop:symn-equivariance
:::

In parole: prima agisci sullo stato con $g$ e poi prendi $J$, oppure prima prendi $J$ e poi agisci con $g$ su $\mathfrak{g}^*$. Il risultato è lo stesso. Lo dimostri nell'@exr:symn-equivariance. Per un gruppo commutativo $\mathrm{Ad}_g$ è l'identità, e $J$ non cambia affatto. È il caso dell'@ex:symn-so2.

::: proposition prop:symn-so3 (L'applicazione momento delle rotazioni è il momento angolare)
Sia $Q$ un insieme aperto di $(\mathbb{R}^3)^N$ invariante per $R \cdot (\mathbf{x}_1, \dots, \mathbf{x}_N) = (R\mathbf{x}_1, \dots, R\mathbf{x}_N)$, $R \in SO(3)$. Sia $L = \frac12\sum_i m_i\lvert\mathbf{v}_i\rvert^2 - U(\mathbf{x})$. Identifica $\mathfrak{so}(3)$ con $\mathbb{R}^3$ mediante $\mathbf{w} \mapsto \hat{\mathbf{w}}$, e il suo duale con $\mathbb{R}^3$ mediante il prodotto scalare. Allora
$$ J(\mathbf{x}, \mathbf{v}) = \mathbf{M} = \sum_i m_i\,\mathbf{x}_i \times \mathbf{v}_i , \qquad \mathbf{M}(R\mathbf{x}, R\mathbf{v}) = R\,\mathbf{M}(\mathbf{x}, \mathbf{v}) . $$ {#eq:symn-so3}
Se $U(R\mathbf{x}) = U(\mathbf{x})$ per ogni $R$, allora $\mathbf{M}$ è costante lungo ogni moto.
:::

::: proof
Per la @prop:lgp-so3-cross, $\mathbf{w} \mapsto \hat{\mathbf{w}}$ con $\hat{\mathbf{w}}\mathbf{x} = \mathbf{w} \times \mathbf{x}$ è un isomorfismo di $\mathbb{R}^3$ su $\mathfrak{so}(3)$. Quindi il generatore di $\xi = \hat{\mathbf{w}}$ è $\xi_Q(\mathbf{x}) = (\mathbf{w} \times \mathbf{x}_i)_i$. Il covettore $\partial L/\partial v$ è $(m_i\mathbf{v}_i)_i$. Come nell'@ex:symn-shift-rotation,
$$ \langle J, \hat{\mathbf{w}}\rangle = \sum_i m_i\mathbf{v}_i \cdot (\mathbf{w} \times \mathbf{x}_i) = \mathbf{w} \cdot \mathbf{M} . $$
Questa è la prima formula. La seconda vale perché $(R\mathbf{a}) \times (R\mathbf{b}) = R(\mathbf{a} \times \mathbf{b})$ per $R \in SO(3)$. Se $U$ è invariante, $SO(3)$ conserva $L$, e il @thm:symn-momentum-map dà l'ultimo enunciato.
:::

::: lean prop:symn-so3
:::

La seconda formula è coerente con l'@eq:symn-equivariance. Per matrici $R^{-1}\hat{\mathbf{w}}R$ è il cappello di $R^{-1}\mathbf{w}$, e $\mathbf{M} \cdot R^{-1}\mathbf{w} = R\mathbf{M} \cdot \mathbf{w}$. La proposizione spiega anche perché un momento angolare è un vettore solo in dimensione $3$. In $\mathbb{R}^n$ è un elemento del duale di $\mathfrak{so}(n)$, che ha dimensione $n(n-1)/2$.

## I dieci integrali

Ora prendi tutto il gruppo galileiano. Ha dimensione $10$ (@eq:nwtn-galilean): tre traslazioni, tre rotazioni, una traslazione temporale e tre moti uniformi.

::: proposition prop:symn-ten-integrals (Dieci integrali di $N$ punti)
Sia $Q \subseteq (\mathbb{R}^3)^N$ l'insieme delle posizioni senza collisioni. Sia $U \colon Q \to \mathbb{R}$ liscia e siano le forze $\mathbf{F}_i = -\partial U/\partial\mathbf{x}_i$.

1. Se la legge è invariante galileiana (@prop:nwtn-galilean-invariance), allora $U(R\mathbf{x}_1 + \mathbf{b}, \dots, R\mathbf{x}_N + \mathbf{b}) = U(\mathbf{x}_1, \dots, \mathbf{x}_N)$ per ogni $R \in SO(3)$ e $\mathbf{b} \in \mathbb{R}^3$.
2. Se $U$ ha questa proprietà, allora le componenti di $\mathbf{P}$ e $\mathbf{M}$ e l'energia $E = T + U$ sono costanti lungo ogni moto. Sono sette funzioni su $TQ$.
3. Le tre componenti di $\mathbf{K} = m\mathbf{X} - t\mathbf{P}$ sono anch'esse costanti lungo ogni moto, dove $m = \sum_i m_i$ e $\mathbf{X}$ è il centro di massa. Dipendono da $t$, e $\mathbf{K} = m\mathbf{X}(0)$.
:::

::: lean prop:symn-ten-integrals
:::

Lo dimostri nell'@exr:symn-ten-integrals. I boost danno $\mathbf{K}$, come mostrerà la @prop:symn-boost. L'ipotesi è un potenziale. Per forze senza potenziale abbiamo comunque una parte del risultato. Se le forze arrivano a coppie $\mathbf{F}_{ji} = -\mathbf{F}_{ij}$, allora $\mathbf{P}$ e $\mathbf{K}$ sono costanti (@prop:nwtn-momentum). Se ogni $\mathbf{F}_{ij}$ punta anche lungo la retta per i due punti, allora $\mathbf{M}$ è costante, poiché i momenti di ogni coppia di forze danno in somma $(\mathbf{x}_i - \mathbf{x}_j) \times \mathbf{F}_{ij} = \mathbf{0}$. L'energia richiede di più: l'attrito tra due punti lungo la loro retta conserva $\mathbf{P}$, $\mathbf{K}$ e $\mathbf{M}$, ma $E$ diminuisce.

::: algorithm alg:symn-integrals (I dieci integrali di $N$ punti)
1. in ingresso masse $m_i > 0$, posizioni distinte $\mathbf{x}_i$, velocità $\mathbf{v}_i$, il tempo $t$, e l'energia potenziale $u_{ij}(r)$ di ogni coppia, definita per $r > 0$
2. poni $\mathbf{P} = \mathbf{M} = \mathbf{K} = \mathbf{0}$ ed $E = 0$
3. per $i = 1, \dots, N$:
4. $\quad$ poni $\mathbf{q} = m_i\mathbf{v}_i$
5. $\quad$ aggiungi $\mathbf{q}$ a $\mathbf{P}$, $\mathbf{x}_i \times \mathbf{q}$ a $\mathbf{M}$, $m_i\mathbf{x}_i$ a $\mathbf{K}$ e $\frac12\mathbf{q} \cdot \mathbf{v}_i$ a $E$
6. $\quad$ per ogni $j < i$ aggiungi $u_{ij}(\lvert\mathbf{x}_i - \mathbf{x}_j\rvert)$ a $E$
7. restituisci $\mathbf{P}$, $\mathbf{M}$, $\mathbf{K} - t\mathbf{P}$ ed $E$
:::

Il pacchetto Go `examples/C8/noether` contiene questo algoritmo. Nel codice `l` è $\mathbf{M}$, `k` è $\mathbf{K}$ e `u` è il potenziale di coppia.

```go file=examples/C8/noether/noether.go region=integrals
for i := range m {
    q := v[i].Scale(m[i])
    p = p.Add(q)
    l = l.Add(x[i].Cross(q))
    k = k.Add(x[i].Scale(m[i]))
    e += q.Dot(v[i]) / 2
    for j := 0; j < i; j++ {
        e += u(i, j, x[i].Add(x[j].Scale(-1)).Norm())
    }
}
return p, l, k.Add(p.Scale(-t)), e
```

::: example ex:symn-three-bodies (I dieci integrali di tre corpi)
Tre corpi si attraggono con $u_{ij} = -m_im_j/r$. Per $t = 0$ poni

| Corpo | $m_i$ | $\mathbf{x}_i$ | $\mathbf{v}_i$ |
| --- | --- | --- | --- |
| 1 | $3$ | $(0, 0, 0)$ | $(0, 0, 0)$ |
| 2 | $2$ | $(2, 1, 0)$ | $(-1, 1, 0)$ |
| 3 | $1$ | $(-1, 2, 1)$ | $(-1, 0, 1)$ |

Allora $\mathbf{P} = (-2, 2, 0) + (-1, 0, 1) = (-3, 2, 1)$ e $\mathbf{M} = (0, 0, 6) + (2, 0, 2) = (2, 0, 8)$. Inoltre $\mathbf{K} = (4, 2, 0) + (-1, 2, 1) = (3, 4, 1)$. L'energia è
$$ E = 3 - \frac{6}{\sqrt5} - \frac{3}{\sqrt6} - \frac{2}{\sqrt{11}} = -1.51105 . $$
Il centro di massa si muove sulla retta $\mathbf{X}(t) = \frac16(3, 4, 1) + \frac t6(-3, 2, 1)$. La @fig:symn-three-body mostra il moto fino a $t = 5$, calcolato con il metodo di Runge-Kutta. La quantità di moto totale è costante entro gli errori di arrotondamento.
:::

::: figure fig:symn-three-body {fig=c8-symn-three-body width=0.85}
I tre corpi dell'@ex:symn-three-bodies, visti lungo l'asse $z$, per $0 \le t \le 5$. Le loro traiettorie si curvano l'una attorno all'altra. Il loro centro di massa (linea tratteggiata) si muove su una retta, e le tacche corrispondono a intervalli di tempo uguali.
:::

Perché la quantità di moto è esatta e l'energia no? Ogni passo di un metodo di Runge-Kutta somma velocità e forze, e le forze si sommano a $\mathbf{0}$. Quindi il metodo conserva ogni integrale lineare. Il momento angolare e l'energia non sono lineari, e il metodo commette un errore su di essi che misuri nell'@exr:symn-three-bodies.

::: check chk:symn-momentum-map
1. Il gruppo $\mathbb{R}^2$ agisce sul piano per traslazioni. Trova l'applicazione momento per $L = \frac12m\lvert\mathbf{v}\rvert^2$.
2. Sia $\mathbf{M} = (0, 0, 2)$ per uno stato. Ruota lo stato di $90$ gradi attorno all'asse $x$, con $\mathbf{e}_2 \mapsto \mathbf{e}_3$. Trova il nuovo $\mathbf{M}$.
3. Tre corpi si muovono nel campo di un sole fisso nell'origine e si attraggono a vicenda. Quali delle dieci quantità sono ancora costanti?
:::
