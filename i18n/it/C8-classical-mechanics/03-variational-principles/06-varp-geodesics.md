---
title: Moto libero e geodetiche
source: content/C8-classical-mechanics/03-variational-principles/06-varp-geodesics.md
source_hash: "30620c3c"
translator: agent
reviewed_by: ""
---

Un punto che scorre su una superficie senza altre forze che quella della superficie ha azione $\int \frac12\lvert v \rvert^2 \, dt$. Questa sezione mostra che segue le curve stazionarie della lunghezza. Poi rimette il potenziale con un cambio di metrica [@arnold1989, §45].

## Moto libero

Sia $(Q, g)$ una varietà riemanniana. Un moto libero è un moto del sistema naturale con $U = 0$, cioè di $L = \frac12\lvert v \rvert_g^2$. In una carta, le equazioni di Lagrange sono $\sum_j \frac{d}{dt}\big(g_{ij}\,(q^j)'\big) = \frac12\sum_{j,k} \partial_i g_{jk}\,(q^j)'(q^k)'$. Svolgi la derivata e moltiplica per la matrice inversa $(g^{ij})$:
$$ (q^k)'' + \sum_{i,j} \Gamma^k_{ij}\,(q^i)'(q^j)' = 0 , \qquad \Gamma^k_{ij} = \frac12\sum_l g^{kl} \big( \partial_i g_{jl} + \partial_j g_{il} - \partial_l g_{ij} \big) . $$ {#eq:varp-geodesic-equation}

La lunghezza $L_g(\gamma) = \int \lvert\gamma'\rvert_g \, dt$ dell'@eq:tlie-length ha lagrangiana $\lvert v \rvert_g$, liscia dove $v \ne 0$. Possiamo quindi chiederci se una curva regolare sia stazionaria per la lunghezza, con le variazioni della @def:varp-action. La lunghezza non dipende dal parametro, l'azione sì.

::: proposition prop:varp-free-motion (Il moto libero è moto geodetico) {lean="none: Mathlib has no geodesics of a Riemannian metric"}
Sia $\gamma \colon [a, b] \to Q$ liscia.

1. Se $\gamma$ è un moto libero, allora la sua velocità $\lvert\gamma'\rvert_g$ è costante.
2. Se $\gamma$ ha velocità costante $c > 0$, allora è un moto libero esattamente quando è stazionaria per la lunghezza.
3. Una curva regolare è stazionaria per la lunghezza esattamente quando diventa un moto libero percorsa a velocità costante.
:::

::: proof
*Parte 1.* L'energia $\frac12\lvert\gamma'\rvert_g^2$ è costante per la @prop:varp-beltrami, in ogni carta e quindi su $[a, b]$.

*Parte 2.* Sia $\gamma_s$ una variazione a estremi fissi. Per $\lvert s \rvert$ piccolo la velocità $B(s, t) = \lvert\gamma_s'(t)\rvert_g$ è positiva, quindi $B$ è liscia. Per $s = 0$ si ha $B = c$, quindi $\partial_s(\frac12 B^2) = c \, \partial_s B$. Integra su $[a, b]$. La derivata dell'azione in $s = 0$ è $c$ volte la derivata della lunghezza. Quindi una è $0$ esattamente quando lo è l'altra, e il @thm:varp-hamilton-principle dà la tesi.

*Parte 3.* Sia $\sigma = \gamma \circ \varphi$ a velocità costante, dove $\varphi$ è liscia con $\varphi' > 0$. Se $\gamma_s$ è una variazione di $\gamma$, allora $\gamma_s \circ \varphi$ è una variazione di $\sigma$ con le stesse lunghezze. Quindi $\gamma$ è stazionaria per la lunghezza esattamente quando lo è $\sigma$. Usa la parte 2.
:::

Le curve della parte 2 si chiamano [geodetiche]{.idx}. Anche una curva costante è un moto libero. Le equazioni @eq:varp-geodesic-equation sono le [equazioni geodetiche]{.idx}.

::: example ex:varp-great-circles (Circonferenze massime)
Sia $Q$ la sfera unitaria in $\mathbb{R}^3$ con la metrica indotta (@prop:tlie-induced-metric). Una variazione di una curva $\mathbf{x}(t)$ sulla sfera ha un campo $\mathbf{h}(t)$ tangente alla sfera, quindi $\mathbf{h} \cdot \mathbf{x} = 0$. Integrando per parti si ottiene
$$ \delta S = \int_a^b \mathbf{x}' \cdot \mathbf{h}' \, dt = -\int_a^b \mathbf{x}'' \cdot \mathbf{h} \, dt . $$
Siano $\mathbf{p}$ e $\mathbf{w}$ versori ortogonali e $c > 0$. La curva $\mathbf{x} = \cos(ct)\,\mathbf{p} + \sin(ct)\,\mathbf{w}$ ha $\mathbf{x}'' = -c^2\mathbf{x}$, quindi $\delta S = 0$. È un moto libero, sulla circonferenza massima nel piano generato da $\mathbf{p}$ e $\mathbf{w}$. Ha posizione $\mathbf{p}$ e velocità $c\mathbf{w}$ in $t = 0$, e un moto è determinato dal suo stato iniziale. Quindi le circonferenze massime, a velocità costante, sono tutti i moti liberi non fermi. La @fig:varp-great-circles ne mostra tre. Un arco di circonferenza massima più lungo di $\pi$ è stazionario, ma non è il cammino più breve tra i suoi estremi.
:::

::: figure fig:varp-great-circles {fig=c8-varp-great-circles width=0.6}
Tre moti liberi sulla sfera unitaria da un punto con la stessa velocità, calcolati dalle equazioni @eq:varp-geodesic-equation in latitudine e longitudine. I punti sono a intervalli di tempo uguali. Ogni moto resta in un piano passante per il centro.
:::

## La metrica di Jacobi

Ora sia $L = \frac12\lvert v \rvert_g^2 - U$ un sistema naturale su $Q$. Un moto di energia $E$ ha $\frac12\lvert v \rvert_g^2 = E - U \ge 0$, quindi resta nella regione $U \le E$.

::: definition def:varp-jacobi-metric (Metrica di Jacobi)
Sia $E$ un numero e sia $Q_E = \{p \in Q : U(p) < E\}$, un sottoinsieme aperto di $Q$. La **metrica di Jacobi** dell'energia $E$ è la metrica riemanniana su $Q_E$
$$ g_E = 2(E - U)\,g . $$ {#eq:varp-jacobi-metric}
:::

::: lean def:varp-jacobi-metric
:::

::: theorem thm:varp-jacobi-metric (I moti di una data energia sono geodetiche) {lean="none: Mathlib has no geodesics of a Riemannian metric"}
Sia $\gamma \colon [a, b] \to Q_E$ una curva liscia con $\frac12\lvert\gamma'(t)\rvert_g^2 + U(\gamma(t)) = E$ per ogni $t$. Allora $\gamma$ è un moto del sistema naturale esattamente quando $\gamma$ è stazionaria per la lunghezza della metrica di Jacobi $g_E$.
:::

La dimostrazione è l'@exr:varp-jacobi-metric. Confronta $\sqrt{2(E - U)}$ e $\lvert\gamma'\rvert_g$, che sono uguali lungo $\gamma$, ma non lungo le sue variazioni. Per $U = 0$ la metrica $g_E$ è una costante volta $g$, e il teorema è la parte 2 della @prop:varp-free-motion. Il teorema divide un problema di meccanica in due. La geometria di $g_E$ dà l'orbita, e poi $dt = \lvert d\gamma\rvert_g/\sqrt{2(E - U)}$ dà il tempo. La @fig:varp-jacobi mostra quattro moti di una stessa energia.

::: figure fig:varp-jacobi {fig=c8-varp-jacobi width=0.6}
Moti con energia $E = 1$ nella buca $U = \frac12(x^2 + 2y^2)$, da un punto in quattro direzioni. Tutti restano nella regione $U \le 1$ dentro l'ellisse. La metrica di Jacobi vive sulla regione aperta. Dove un moto tocca l'ellisse, si ferma e torna indietro.
:::

::: pitfall pit:varp-jacobi-boundary (La metrica finisce dove il moto si ferma)
La metrica $g_E$ richiede $U < E$ lungo tutta la curva. Dove $U = E$, la velocità è $0$ e $g_E$ è $0$, non una metrica. Un pendolo che oscilla raggiunge punti di questo tipo nei suoi due punti di inversione (@eq:nwtn-pendulum). Per esso il teorema vale solo sui pezzi tra i punti di inversione (@fig:varp-jacobi).
:::

::: example ex:varp-jacobi-kepler (Il problema di Keplero all'energia dell'orbita di esempio)
Sia $m = k = 1$, $U = -1/r$ ed $E = -0.28$, come per l'orbita di esempio del Capitolo 1. La metrica di Jacobi è $g_E = 2(1/r - 0.28)(dx^2 + dy^2)$ sul disco senza il centro $0 < r < 1/0.28 = 3.571429$. L'orbita di esempio ha $r \le 18/7 = 2.571429$, quindi resta dentro. La sua lunghezza per $g_E$ su un periodo è $\int \lvert\mathbf{x}'\rvert^2 \, dt$, il doppio dell'integrale dell'energia cinetica. Per l'@exr:nwtn-virial la media dell'energia cinetica è $-E$. Con il periodo $14.993321$ si ottiene
$$ 0.56 \cdot 14.993321 = 8.396260 = 2\pi\sqrt a , \qquad a = \tfrac{25}{14} . $$
Il valore dipende solo da $a$. Tutte le ellissi di energia $E$ sono geodetiche chiuse di $g_E$ con la stessa lunghezza.
:::

::: check chk:varp-geodesics
1. Scrivi le equazioni del moto libero nel piano in coordinate polari, con $g = dr^2 + r^2 d\theta^2$. Quali $\Gamma^k_{ij}$ non sono $0$?
2. Trova i moti liberi sul cilindro $x^2 + y^2 = 1$ in $\mathbb{R}^3$. Quante geodetiche collegano $(1, 0, 0)$ a $(1, 0, 1)$?
3. Misura $y$ verso il basso, e poni $U = -gy$ ed $E = 0$ sul semipiano $y > 0$, per una massa unitaria. Confronta la metrica di Jacobi con la metrica la cui lunghezza è il tempo di discesa.
:::
