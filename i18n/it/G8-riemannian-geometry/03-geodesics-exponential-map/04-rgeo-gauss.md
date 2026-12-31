---
title: Minime per tempi brevi
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/04-rgeo-gauss.md
source_hash: "431f98cf"
translator: agent
reviewed_by: ""
---

Le coordinate normali conservano la lunghezza di ogni semiretta da $p$. Cambiano le lunghezze nelle altre direzioni, ma mantengono l'angolo retto tra una semiretta e queste direzioni. Questo è il lemma di Gauss, ed è ciò che decide quali curve sono minime.

::: theorem thm:rgeo-gauss-lemma (Lemma di Gauss)
Sia $v \in \mathcal{E}_p$ e $w \in T_pM$, e sia $A = d(\exp_p)_v \colon T_pM \to T_{\exp_p v}M$. Allora
$$ \langle A v, A w \rangle = \langle v, w \rangle . $$ {#eq:rgeo-gauss}
:::

::: proof
L'insieme $\mathcal{E}_p$ è aperto e stellato, quindi $f(s, t) = \exp_p(t(v + sw))$ è definito per $0 \le t \le 1$ e $|s|$ piccolo. Per $s$ fisso è una geodetica con velocità $v + sw$ in $t = 0$. In $(s, t) = (0, 1)$ si ha $\partial_t f = Av$ e $\partial_s f = Aw$. Sia $h(t) = \langle \partial_t f, \partial_s f \rangle$ in $s = 0$. La connessione è metrica, $D_t \partial_t f = 0$, e $D_t \partial_s f = D_s \partial_t f$ per l'@eq:lcc-symmetry. Quindi
$$ h'(t) = \langle \partial_t f, D_s \partial_t f \rangle = \tfrac12 \, \partial_s |\partial_t f|^2 = \tfrac12 \, \partial_s |v + sw|^2 \big|_{s = 0} = \langle v, w \rangle . $$
Qui abbiamo usato che la velocità di una geodetica è costante. Poiché $f(s, 0) = p$, vale $h(0) = 0$. Quindi $\langle Av, Aw \rangle = h(1) = \langle v, w \rangle$.
:::

Sia $U = \exp_p(B_\rho(0))$ una palla normale. Su $U$ definisci $r(\exp_p v) = |v|$, e su $U \setminus \{p\}$ sia $\partial_r$ il campo velocità delle geodetiche di velocità unitaria da $p$. In $\exp_p v$ è $A(v/|v|)$. Per un vettore tangente $u = Aw$ in questo punto, $dr(u) = \langle v, w \rangle / |v| = \langle \partial_r, u \rangle$. Quindi
$$ \operatorname{grad} r = \partial_r , \qquad |\partial_r| = 1 . $$ {#eq:rgeo-grad-r}
Le geodetiche da $p$ incontrano le sfere geodetiche $r = \text{cost}$ ad angolo retto, come nella @fig:rgeo-gauss.

::: figure fig:rgeo-gauss {fig=g8-rgeo-gauss width=1.0}
Circonferenze geodetiche e geodetiche radiali. (a) Attorno a un punto dell'ellissoide con semiassi $2$, $1.5$ e $1$, con raggi $0.3, 0.6, \dots, 1.5$. (b) Attorno a $p = (0, 1)$ nel semipiano, con raggi $0.4, 0.8, 1.2$. Sono circonferenze euclidee con centri diversi. In tutti e due i disegni le due famiglie si incontrano ad angolo retto.
:::

::: theorem thm:rgeo-locally-shortest (Le geodetiche radiali sono minime)
Sia $U = \exp_p(B_\rho(0))$ una palla normale e $q = \exp_p v$ con $|v| < \rho$.

1. Ogni curva liscia a tratti da $p$ a $q$ in $M$ ha lunghezza almeno $|v|$. È uguale solo per le curve $\exp_p(\tau v)$, dove $\tau$ va da $0$ a $1$ e non decresce mai. Quindi $d(p, q) = |v|$.
2. $U$ è l'insieme di tutti i $q' \in M$ con $d(p, q') < \rho$.
:::

::: proof
Per $v = 0$ la parte 1 è chiara. Sia $v \ne 0$ e $R = |v|$, e sia $c \colon [0, 1] \to M$ una curva da $p$ a $q$. Sia $b$ il primo istante in cui $c$ esce da $\exp_p(B_R(0))$. Allora $c(b)$ appartiene al compatto $\exp_p(\overline{B_R(0)}) \subset U$ ma non a $\exp_p(B_R(0))$, quindi $r(c(b)) = R$. Sia $a < b$ l'ultimo istante prima di $b$ con $c(a) = p$. Su $(a, b)$ la curva sta in $U \setminus \{p\}$, e
$$ L(c) \ge \int_a^b |c'| \, dt \ge \int_a^b \langle c', \partial_r \rangle \, dt = \int_a^b (r \circ c)' \, dt = R . $$ {#eq:rgeo-shortest}

Supponi che $L(c) = R$. Allora $c$ è costante su $[0, a]$ e su $[b, 1]$, quindi $c(b) = q$. Inoltre $|c'| = \langle c', \partial_r \rangle$ su $(a, b)$, quindi $c' = \lambda \partial_r$ con $\lambda = |c'| \ge 0$. Scrivi $c = \exp_p(\tilde{c})$. Allora $\tilde{c}' = \lambda \tilde{c}/|\tilde{c}|$, quindi la direzione $\tilde{c}/|\tilde{c}|$ è costante. All'istante $b$ è $v/|v|$. Quindi $\tilde{c} = \tau v$ con $\tau = |\tilde{c}|/R$, e $\tau' = \lambda/R \ge 0$.

Per la parte 2, i punti di $U$ hanno distanza minore di $\rho$ per la parte 1. Sia $q' \notin U$. Una curva da $p$ a $q'$ esce da $\exp_p(B_R(0))$ per ogni $R < \rho$. La prima parte della dimostrazione dà $L(c) \ge R$ per tutti questi $R$, e quindi $d(p, q') \ge \rho$.
:::

D'ora in poi $B_\rho(p)$ è la palla rispetto alla distanza $d$. La parte 2 dice che è una palla normale quando questa esiste.

::: corollary cor:rgeo-shortest-is-geodesic (Geodetiche e curve minime)
1. Sia $\gamma \colon I \to M$ una geodetica e $t_0 \in I$. Per $t_1 < t_2$ abbastanza vicini a $t_0$, $\gamma$ è una curva minima da $\gamma(t_1)$ a $\gamma(t_2)$.
2. Una curva liscia a tratti di velocità costante che è minima tra i suoi estremi è una geodetica. In particolare è liscia.
:::

::: proof
Prendi $W$ e $\varepsilon$ dal @lem:rgeo-uniformly-normal per il punto $\gamma(t_0)$. Per la parte 1, siano $t_1 < t_2$ abbastanza vicini a $t_0$ che $q = \gamma(t_1) \in W$ e $(t_2 - t_1)|\gamma'| < \varepsilon$. Allora $\gamma(t_2) = \exp_q((t_2 - t_1)\gamma'(t_1))$ sta nella palla normale di raggio $\varepsilon$ attorno a $q$, e il @thm:rgeo-locally-shortest si applica.

Per la parte 2, sia $c$ la curva e prendi $W$ per il punto $c(t_0)$. Per $t_1 \le t_0 \le t_2$ vicini a $t_0$, sia $c(t_1)$ sia $c(t_2)$ stanno in $W$. La parte di $c$ tra loro è minima, altrimenti una parte più corta darebbe una curva totale più corta. Il punto $c(t_2)$ sta in una palla normale attorno a $c(t_1)$, quindi per il teorema questa parte è $\exp(\tau v)$ con $\tau$ non decrescente. La velocità è costante, quindi $\tau$ è lineare, e $c$ è una geodetica vicino a $t_0$. Se $t_0$ è un estremo dell'intervallo, prendi $t_1 = t_0$ oppure $t_2 = t_0$.
:::

Il corollario non dice che una curva minima esista. In $\mathbb{R}^2 \setminus \{0\}$ nessuna curva minima va da $(-1, 0)$ a $(1, 0)$. Il Capitolo 6 dà una condizione per l'esistenza.

## Raggio di iniettività

::: definition def:rgeo-injectivity-radius (Raggio di iniettività)
Il **raggio di iniettività** $\operatorname{inj}(p) \in (0, \infty]$ in $p$ è l'estremo superiore di tutti i $\rho > 0$ per cui $\exp_p$ è definita su $B_\rho(0)$ ed è un diffeomorfismo sulla sua immagine. Il raggio di iniettività di $M$ è $\operatorname{inj}(M) = \inf_{p} \operatorname{inj}(p)$.
:::

Se $d(p, q) < \operatorname{inj}(p)$, esiste esattamente una geodetica minima da $p$ a $q$, a meno del suo parametro.

::: proposition prop:rgeo-injectivity-compact (Varietà compatte)
Se $M$ è compatta, allora $\operatorname{inj}(M) > 0$.
:::

::: proof
Per ogni $p \in M$ prendi $W_p$ e $\varepsilon_p$ dal @lem:rgeo-uniformly-normal. Allora $\operatorname{inj}(q) \ge \varepsilon_p$ per ogni $q \in W_p$. Un numero finito di insiemi $W_p$ copre $M$, e $\operatorname{inj}(M)$ è almeno il minimo dei loro $\varepsilon_p$.
:::

::: example ex:rgeo-injectivity (Quattro raggi di iniettività)
*La sfera unitaria* ha $\operatorname{inj} = \pi$. Per l'@eq:rgeo-exp-sphere, il punto $q = \exp_p v \ne \pm p$ con $|v| < \pi$ determina $|v| = \arccos \langle p, q \rangle$ e la direzione $v/|v|$, che è il versore lungo $q - \langle p, q \rangle p$. Quindi $\exp_p$ è iniettiva per $|v| < \pi$, e la sua derivata ha fattori $1$ lungo la semiretta e $\sin|v|/|v| > 0$ in direzione trasversale. Tutti i $v$ con $|v| = \pi$ vanno in $-p$.

*Lo spazio proiettivo* $\mathbb{RP}^n$ ha $\operatorname{inj} = \frac{\pi}{2}$. Supponi che $|v|, |w| < \frac{\pi}{2}$ diano lo stesso punto. Allora $\exp_p v = \pm \exp_p w$ su $S^n$. I prodotti con $p$ sono $\cos|v| > 0$ e $\pm\cos|w|$, quindi il segno è $+$ e $v = w$. Ma $v$ e $-v$ con $|v| = \frac{\pi}{2}$ danno punti antipodali di $S^n$, che sono un solo punto di $\mathbb{RP}^n$.

*Il toro quadrato* $\mathbb{R}^2/\mathbb{Z}^2$ ha $\operatorname{inj} = \frac12$. Per $|v|, |w| < \frac12$ la differenza ha $|v - w| < 1$, quindi sta in $\mathbb{Z}^2$ solo se $v = w$. I vettori $(\pm\frac12, 0)$ danno un solo punto.

*Lo spazio proiettivo complesso* $\mathbb{CP}^n$ ha $\operatorname{inj} = \frac{\pi}{2}$. Lo mostriamo nell'@ex:rgeo-cpn.
:::

::: pitfall pit:rgeo-injectivity-zero (L'estremo inferiore può essere zero)
Ogni $\operatorname{inj}(p)$ è positivo, ma $\operatorname{inj}(M)$ può essere $0$ se $M$ non è compatta. Nel disco unità aperto di $\mathbb{R}^2$, $\exp_p$ è definita su $B_\rho(0)$ solo per $\rho \le 1 - |p|$. Quindi $\operatorname{inj}(p) = 1 - |p|$. Può accadere anche quando tutte le geodetiche esistono per tutti i tempi, come per la metrica $dr^2 + e^{-2r} d\theta^2$ su $\mathbb{R} \times S^1$ (@exr:rgeo-cylinder).
:::

::: check chk:rgeo-gauss
1. In $\mathbb{R}^n$ il lemma di Gauss è banale. Perché?
2. Per $p \in S^2$ e $|v| = 1$, $w \perp v$, calcola $|Aw|^2$ nel lemma di Gauss. $A$ è un'isometria?
3. Trova il raggio di iniettività di $\mathbb{R}^2/(\mathbb{Z} \oplus 3\mathbb{Z})$.
:::
