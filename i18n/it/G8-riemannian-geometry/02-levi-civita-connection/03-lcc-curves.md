---
title: Lungo una curva
source: content/G8-riemannian-geometry/02-levi-civita-connection/03-lcc-curves.md
source_hash: "0146d461"
translator: agent
reviewed_by: ""
---

Una connessione deriva anche un vettore che è definito solo nei punti di una curva. L'equazione «la derivata è $0$» è lineare, e le sue soluzioni trasportano vettori da fibra in fibra, come nella @fig:lcc-transport.

## La derivata lungo una curva

Sia $c \colon I \to M$ una curva liscia. Una sezione di $E$ lungo $c$ è un'applicazione liscia $s \colon I \to E$ con $s(t) \in E_{c(t)}$.

::: theorem thm:lcc-along-curve (Derivata covariante lungo una curva)
Sia $\nabla$ una connessione su $E \to M$, e sia $c \colon I \to M$ una curva liscia. Esiste una sola applicazione $D_t$ da sezioni lungo $c$ a sezioni lungo $c$ che è additiva e ha queste proprietà:

1. $D_t(fs) = f' s + f D_t s$ per ogni funzione liscia $f$ su $I$, reale o, per un fibrato complesso, complessa;
2. se $s(t) = \tilde{s}(c(t))$ per una sezione $\tilde{s}$ di $E$ su un insieme aperto di $M$, allora $D_t s = \nabla_{c'(t)} \tilde{s}$.
:::

L'applicazione $D_t$ è la **derivata covariante lungo una curva**.

::: proof
*Unicità.* Per la regola 1 e una funzione a gobba su $I$, come nel @lem:lcc-local, il valore $(D_t s)(t_0)$ dipende solo da $s$ vicino a $t_0$. Prendi un riferimento $s_1, \dots, s_r$ di $E$ vicino a $c(t_0)$ con le forme di connessione $\omega^i_j$, e scrivi $s(t) = y^j(t) \, s_j(c(t))$ per $t$ vicino a $t_0$. La curva potrebbe uscire dal dominio del riferimento. Moltiplica quindi ogni $s_j$ per una funzione a gobba su $M$ che vale $1$ vicino a $c(t_0)$, e usa la regola 2 per il prodotto. Vicino a $t_0$ le regole impongono
$$ D_t s = \big( \dot{y}^i + \omega^i_j(c'(t)) \, y^j \big) \, s_i(c(t)) . $$ {#eq:lcc-along-curve}

*Esistenza.* Su un intervallo in cui $c$ è a valori nel dominio di un riferimento, definisci $D_t s$ con l'@eq:lcc-along-curve. È additiva, e la regola 1 è la regola del prodotto. La regola 2 è l'@eq:lcc-local-formula e la regola della catena. Sull'intersezione di due intervalli di questo tipo le definizioni coincidono, per unicità.
:::

In una carta di $M$, la derivata di un campo vettoriale $V = V^k \partial_k$ lungo $c$ è
$$ D_t V = \big( \dot{V}^k + \Gamma^k_{ij} \, \dot{c}^i V^j \big) \partial_k . $$ {#eq:lcc-along-chart}
La curva potrebbe stare ferma. Lungo una curva costante, $s$ è una curva in uno spazio vettoriale, e $D_t s$ è la sua derivata ordinaria. Per la connessione per proiezione dell'@ex:lcc-projection, $D_t V$ è la proiezione di $V'(t)$ su $T_{c(t)}M$.

## Trasporto parallelo

::: definition def:lcc-parallel (Sezione parallela)
Una **sezione parallela** lungo $c$ è una sezione $s$ lungo $c$ con $D_t s = 0$. Lungo una curva liscia a tratti è una sezione continua che è parallela su ogni tratto liscio. Una sezione $s$ di $E$ su un insieme aperto è parallela quando $\nabla_X s = 0$ per ogni campo vettoriale $X$.
:::

::: figure fig:lcc-transport {fig=g8-lcc-transport width=1.0}
Trasporto sull'ellissoide con semiassi $2$, $1.5$ e $1$. (a) Una curva chiusa e un vettore, trasportato lungo di essa nel senso della freccia. (b) Il piano tangente nel punto in cui la curva inizia e finisce. Il vettore ritorna ruotato di $37.6^\circ$.
:::

::: theorem thm:lcc-parallel-transport (Trasporto parallelo)
Sia $\nabla$ una connessione su $E$, sia $c \colon [a, b] \to M$ una curva liscia a tratti, e sia $v \in E_{c(a)}$. Esiste una sola sezione parallela $s$ lungo $c$ con $s(a) = v$. L'applicazione $P_c \colon E_{c(a)} \to E_{c(b)}$ con $P_c(v) = s(b)$ è un isomorfismo lineare.
:::

::: proof
Poiché $[a, b]$ è compatto, è unione di un numero finito di intervalli $[t_{m-1}, t_m]$, su ognuno dei quali $c$ è liscia e resta nel dominio di un riferimento. Lì $D_t s = 0$ dice
$$ \dot{y}(t) = -\omega(c'(t)) \, y(t) . $$ {#eq:lcc-parallel-equation}
La matrice è continua su un intervallo compatto, quindi il secondo membro è lipschitziano in $y$. Per il @thm:cmap-picard-lindelof esiste una sola soluzione su tutto $[t_{m-1}, t_m]$ per ogni dato iniziale. Il valore alla fine di ogni intervallo è il dato iniziale per quello successivo.

Una combinazione lineare di soluzioni è una soluzione, quindi $P_c$ è lineare. Il trasporto lungo la curva inversa è l'inverso di $P_c$, poiché $s(a + b - t)$ è parallela lungo la curva inversa.
:::

L'applicazione $P_c$ è il trasporto parallelo lungo $c$, come per le superfici in G3 (@def:geo-parallel-transport). Un cambio di parametro moltiplica tutti e due i membri dell'@eq:lcc-parallel-equation per lo stesso fattore, quindi $P_c$ dipende solo dal cammino e dal suo verso. Se a $c$ segue $c_1$, il trasporto lungo tutte e due è $P_{c_1} P_c$. La soluzione dipende in modo liscia dai parametri nei coefficienti. Per vederlo, aggiungi $t$ e i parametri come incognite con le derivate $1$ e $0$. Allora l'@eq:lcc-parallel-equation diventa un campo vettoriale, e il suo flusso è liscio su un dominio aperto (@thm:vff-fundamental-flows). L'equazione è lineare, quindi ogni soluzione arriva alla fine dell'intervallo, e il dominio contiene tutti questi tempi.

::: proposition prop:lcc-from-transport (La connessione dal suo trasporto)
Sia $c$ una curva liscia con $c(0) = p$ e $c'(0) = v$, e sia $P_t$ il trasporto lungo $c$ da $E_p$ a $E_{c(t)}$. Per ogni sezione $s$ di $E$ vicino a $p$
$$ \nabla_v s = \frac{d}{dt} \Big|_{t = 0} P_t^{-1} \big( s(c(t)) \big) . $$ {#eq:lcc-from-transport}
:::

::: proof
Trasporta una base di $E_p$ lungo $c$. Questo dà sezioni parallele $u_1(t), \dots, u_r(t)$ che formano una base di $E_{c(t)}$. Scrivi $s(c(t)) = y^i(t) \, u_i(t)$. Allora $D_t(s \circ c) = \dot{y}^i u_i$, poiché $D_t u_i = 0$. E $P_t^{-1}(s(c(t))) = y^i(t) \, u_i(0)$, la cui derivata in $0$ è $\dot{y}^i(0) \, u_i(0) = \nabla_v s$.
:::

## Lungo un parallelo

::: example ex:lcc-latitude (I paralleli)
Prendi la connessione per proiezione sulla sfera unitaria, e il parallelo $\varphi = \text{cost}$ con $\theta = t$. Per l'@eq:lcc-sphere-forms le componenti di un campo parallelo nel riferimento $e_1, e_2$ soddisfano $\dot{y}^1 = \cos\varphi \, y^2$ e $\dot{y}^2 = -\cos\varphi \, y^1$. Quindi il vettore ruota con velocità costante $\cos\varphi$ in senso contrario al riferimento, da $e_2$ verso $e_1$. Dopo un giro ha ruotato di $-2\pi\cos\varphi$, e questa è la stessa rotazione di
$$ 2\pi (1 - \cos\varphi) . $$ {#eq:lcc-latitude-angle}
Per $\varphi = 60^\circ$ l'angolo è $\pi$: ogni vettore ritorna come il suo opposto. Per $\varphi = 30^\circ$ è $0.8418$, cioè $48.2^\circ$. Sull'equatore è $2\pi$, che non è una rotazione. Questo angolo è l'area della calotta interna alla curva, come dice il @thm:lgb-holonomy per $K = 1$. La @fig:lcc-latitude mostra i tre paralleli.
:::

::: figure fig:lcc-latitude {fig=g8-lcc-latitude width=1.0}
Trasporto lungo tre paralleli, a $30^\circ$, $60^\circ$ e $90^\circ$ dal polo. Il vettore parte dal davanti e punta verso nord, e va verso est lungo il parallelo. La freccia spessa è il vettore al ritorno, ruotato di $48.2^\circ$, di $180^\circ$ e di $0$.
:::

Puoi vedere l'angolo senza un'equazione. Il cono che tocca la sfera lungo il parallelo ha lì gli stessi piani tangenti, quindi dà lo stesso trasporto. Un cono senza il vertice si srotola nel piano, e nel piano un vettore parallelo è costante. L'apotema del cono è $\tan\varphi$ e la lunghezza del parallelo è $2\pi\sin\varphi$. Quindi il cono si srotola in un settore di angolo $2\pi \sin\varphi / \tan\varphi = 2\pi\cos\varphi$ (@fig:lcc-cone).

::: figure fig:lcc-cone {fig=g8-lcc-cone width=1.0}
Lo stesso trasporto su un foglio di carta piatto. (a) Il cono che tocca la sfera lungo il parallelo a $60^\circ$ dal polo. (b) Il cono tagliato lungo la linea spessa e srotolato: un settore di angolo $2\pi\cos 60^\circ = \pi$. Le frecce sono parallele nel piano. Al primo bordo la freccia punta verso il vertice, e all'ultimo bordo punta lontano da esso.
:::

::: check chk:lcc-curves
1. Sia $c$ costante, $c(t) = p$, e sia $s(t) = (\cos t) u + (\sin t) v$ con $u, v \in E_p$. Calcola $D_t s$. Quali sezioni lungo $c$ sono parallele?
2. Per quali angoli $\varphi$ dal polo ogni vettore ritorna a se stesso dopo un giro del parallelo? Dopo due giri?
3. Sia $E = M \times \mathbb{R}$ con $\nabla_X s = Xs + \alpha(X) s$ per una $1$-forma $\alpha$. Calcola $P_c$ per una curva $c$.
:::
