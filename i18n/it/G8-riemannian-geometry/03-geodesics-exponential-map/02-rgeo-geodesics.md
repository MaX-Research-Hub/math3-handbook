---
title: Le geodetiche e il loro flusso
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/02-rgeo-geodesics.md
source_hash: "17f00e1a"
translator: agent
reviewed_by: ""
---

Sia $M$ una varietà riemanniana con la sua connessione di Levi-Civita $\nabla$ e la derivata $D_t$ lungo le curve.

::: definition def:rgeo-geodesic (Geodetica)
Una curva liscia $\gamma \colon I \to M$ su un intervallo $I$ è una **geodetica riemanniana** se $D_t \gamma' = 0$ su $I$.
:::

Diremo semplicemente «geodetica». Per l'@eq:lcc-along-chart una curva con coordinate $x^k(t)$ è una geodetica esattamente quando
$$ \ddot{x}^k + \Gamma^k_{ij}(x) \, \dot{x}^i \dot{x}^j = 0 \qquad (k = 1, \dots, n) . $$ {#eq:rgeo-geodesic}
Per una superficie in $\mathbb{R}^3$ questa è la @def:geo-geodesic. Dalla definizione seguono tre fatti.

- *Velocità costante.* La connessione è metrica, quindi $\frac{d}{dt} \langle \gamma', \gamma' \rangle = 2 \langle D_t \gamma', \gamma' \rangle = 0$. Una geodetica con velocità $0$ è una curva costante.
- *Cambio di tempo.* Se $\gamma$ è una geodetica, lo è anche $t \mapsto \gamma(at + b)$, poiché la sua derivata seconda è $a^2 D_t \gamma' = 0$. Nessun altro cambio di tempo è ammesso quando $\gamma$ non è costante: per $c = \gamma \circ \tau$ ottieni $D_t c' = \tau'' \gamma'(\tau)$.
- *Isometrie.* Un'isometria locale commuta con $D_t$ (@sec:lcc-levi-civita). Quindi manda geodetiche in geodetiche, e una curva è una geodetica esattamente quando la sua immagine lo è.

::: example ex:rgeo-half-plane (Una retta nel semipiano)
Nel semipiano con metrica $(dx^2 + dy^2)/y^2$ prendi $\gamma(t) = (0, e^t)$. Per l'@eq:lcc-half-plane-gamma la prima equazione dell'@eq:rgeo-geodesic è soddisfatta perché $\dot{x} = 0$, mentre la seconda è
$$ \ddot{y} - \frac{\dot{y}^2}{y} = e^t - \frac{e^{2t}}{e^t} = 0 . $$
Quindi $\gamma$ è una geodetica. La sua velocità è $\dot{y}/y = 1$. Quindi il tratto compreso tra le quote $1$ e $2$ ha lunghezza $\log 2$, e la retta è infinitamente lunga in tutti e due i versi.
:::

## Esistenza e flusso

L'@eq:rgeo-geodesic ha ordine due. La scriviamo come equazione del primo ordine nel punto e nella velocità insieme. La coppia è un punto di $TM$, così le geodetiche diventano le curve integrali di un campo vettoriale su $TM$.

::: theorem thm:rgeo-geodesic-flow (Il flusso geodetico)
Sia $M$ una varietà riemanniana.

1. Per ogni $v \in T_pM$ esiste esattamente una geodetica $\gamma_v \colon I_v \to M$ con $\gamma_v(0) = p$ e $\gamma_v'(0) = v$ su un intervallo aperto $I_v$ il più grande possibile. Ogni geodetica su un intervallo intorno a $0$ con la stessa condizione iniziale è una restrizione di $\gamma_v$.
2. L'insieme $\{(t, v) : v \in TM, \, t \in I_v\}$ è aperto in $\mathbb{R} \times TM$, e $(t, v) \mapsto \gamma_v'(t) \in TM$ è liscia su di esso. È il flusso di un campo vettoriale liscio su $TM$.
3. Per $s, t \in \mathbb{R}$ si ha $\gamma_{sv}(t) = \gamma_v(st)$ ogni volta che uno dei due membri è definito.
4. Se $M$ è compatta, allora $I_v = \mathbb{R}$ per ogni $v$.
:::

::: proof
Una carta $U$ di $M$ dà le coordinate $(x, y)$ su $TU$, per il vettore $y^k \partial_k$ in $x$. Definisci su $TU$
$$ Z = y^k \frac{\partial}{\partial x^k} - \Gamma^k_{ij}(x) \, y^i y^j \frac{\partial}{\partial y^k} . $$ {#eq:rgeo-geodesic-field}
Una curva $(x(t), y(t))$ è una curva integrale di $Z$ esattamente quando $\dot{x} = y$ e $\dot{y}^k = -\Gamma^k_{ij} y^i y^j$. Quindi le curve integrali di $Z$ sono esattamente le curve $\gamma'$ delle geodetiche $\gamma$ in $U$. Questa descrizione non usa alcuna carta. Due carte diano i campi $Z$ e $\tilde{Z}$, e sia $\gamma$ una geodetica con $\gamma'(0) = v$. In $v$ tutti e due i campi sono la velocità della curva $\gamma'$ in $TM$. Quindi i campi coincidono, e $Z$ è un campo liscio su tutto $TM$.

Per il @thm:vff-fundamental-flows il campo $Z$ ha un flusso su un aperto di $\mathbb{R} \times TM$, ed lì è liscio. La curva integrale che parte da $v$ è definita su un intervallo aperto massimo $I_v$. La sua proiezione su $M$ è $\gamma_v$. Questo dimostra 1 e 2.

Per 3, la curva $t \mapsto \gamma_v(st)$ è una geodetica con velocità $sv$ in $0$, quindi è una restrizione di $\gamma_{sv}$. Per $s \ne 0$ applica questo a $sv$ e a $1/s$ per ottenere la direzione inversa. Per $s = 0$ tutti e due i membri valgono $p$ per ogni $t$.

Per 4, poni $r = |v|$. Se $r = 0$, la geodetica è costante. Se $r > 0$, l'insieme $\{w \in TM : |w| = r\}$ è compatto perché $M$ è compatta. La curva $\gamma_v'$ resta lì dentro, poiché la velocità è costante. Una curva integrale che resta in un insieme compatto è definita per tutti i tempi (@prop:vff-escape).
:::

Il flusso nella parte 2 è il **flusso geodetico** di $M$, e $Z$ è il campo geodetico. Poiché le geodetiche hanno velocità costante, il flusso manda il fibrato tangente unitario $UM = \{v \in TM : |v| = 1\}$ in se stesso. Se $M$ non è compatta, una geodetica può terminare. Nel disco unitario aperto con la metrica di $\mathbb{R}^2$, la geodetica da $0$ con $|v| = 1$ è $tv$ con $I_v = (-1, 1)$. Il Capitolo 6 descrive le varietà su cui ogni geodetica esiste per tutti i tempi.

## Gli spazi modello

::: proposition prop:rgeo-model-geodesics (Geodetiche degli spazi modello)
Sia $p \in M$ e $v \in T_pM$ con $|v| = 1$. La geodetica $\gamma_v$ è
$$ p + tv \ \text{ in } \mathbb{R}^n, \qquad \cos t \, p + \sin t \, v \ \text{ in } S^n, \qquad \cosh t \, p + \sinh t \, v \ \text{ in } \mathbb{H}^n , $$ {#eq:rgeo-models}
per ogni $t \in \mathbb{R}$. Qui $S^n \subset \mathbb{R}^{n+1}$ è la sfera unitaria, e $\mathbb{H}^n \subset \mathbb{R}^{n,1}$ è l'iperboloide della @def:rmet-hyperbolic-space. Quindi le geodetiche di $S^n$ e $\mathbb{H}^n$ percorrono le sezioni con i piani per $0$.
:::

::: proof
In $\mathbb{R}^n$ tutti i $\Gamma^k_{ij}$ sono $0$, e $\ddot{x} = 0$ ha le soluzioni $p + tv$. Per gli altri due spazi usiamo una riflessione. Sia $\langle \cdot, \cdot \rangle_*$ il prodotto scalare di $\mathbb{R}^{n+1}$, oppure la forma di Lorentz di $\mathbb{R}^{n,1}$. Sia $P$ il piano generato da $p$ e $v$. La forma è non degenere su $P$, perché $\langle p, p \rangle_* = \pm 1$, $\langle v, v \rangle_* = 1$ e $\langle p, v \rangle_* = 0$. Esiste quindi un'applicazione lineare $A$ con $A = 1$ su $P$ e $A = -1$ sul complementare ortogonale di $P$. Conserva la forma e fissa $p$. Quindi manda $S^n$, o il ramo $\mathbb{H}^n$, in se stesso, ed è un'isometria lì.

La curva $A \circ \gamma_v$ è una geodetica con condizione iniziale $Av = v$. Per l'unicità $A \gamma_v(t) = \gamma_v(t)$, quindi $\gamma_v$ resta in $P$. Scrivi $\gamma_v = a p + b v$. Su $S^n$ si ha $a^2 + b^2 = 1$ e $a'^2 + b'^2 = 1$, con $a(0) = 1$, $b(0) = 0$ e $b'(0) = 1$. Quindi $a = \cos t$ e $b = \sin t$. Su $\mathbb{H}^n$ si ha $a^2 - b^2 = 1$, $a > 0$ e $b'^2 - a'^2 = 1$. Poni $b = \sinh \tau(t)$ e $a = \cosh \tau(t)$. Allora $\tau'^2 = 1$, quindi $\tau = t$. Questo dimostra le formule per $t \in I_v$. Le curve nell'@eq:rgeo-models hanno la stessa forma se si parte da un altro loro punto, quindi sono geodetiche per ogni $t$.
:::

Nel semipiano queste curve sono le rette verticali e i semicirconferenze con centro sull'asse $y = 0$ (@thm:ccs-hyperbolic-geodesics).

::: example ex:rgeo-torus-line (Rette sul toro piatto)
La proiezione $\mathbb{R}^2 \to T = \mathbb{R}^2/\mathbb{Z}^2$ è un'isometria locale. Quindi le geodetiche del toro quadrato sono le immagini delle rette. Considera la retta $t \mapsto (t, mt)$ di pendenza $m$. Torna al punto di partenza esattamente quando esiste $t > 0$ tale che $t \in \mathbb{Z}$ e $mt \in \mathbb{Z}$, cioè quando $m$ è razionale. Per $m = a/b$ ridotta ai minimi termini con $b > 0$ il primo istante di questo tipo è $t = b$, e la lunghezza è $\sqrt{a^2 + b^2}$. Anche una retta verticale si chiude.

Se $m$ è irrazionale, la retta è densa in $T$. Incontra la circonferenza $x = 0$ alle quote $km$ modulo $1$ per $k \in \mathbb{Z}$, e queste sono tutte distinte. Tra $N + 1$ di esse, due sono a distanza al più $1/N$. Quindi per qualche $j \ne 0$ il numero $jm$ è a distanza $\delta$ da un intero, con $0 < \delta \le 1/N$. I multipli di $jm$ passano quindi entro $1/N$ da ogni punto della circonferenza. Quindi le quote sono dense, e facendo scorrere la circonferenza lungo la retta si ottiene tutto $T$. La @fig:rgeo-torus-line mostra tutti e due i casi.
:::

::: figure fig:rgeo-torus-line {fig=g8-rgeo-torus-line width=0.9}
Geodetiche sul toro quadrato, disegnate nel quadrato $[0, 1]^2$ con i lati opposti incollati. (a) La pendenza $\frac23$. La geodetica si chiude dopo tre attraversamenti, con lunghezza $\sqrt{13} = 3.606$. (b) La pendenza $\frac{\sqrt5 - 1}{2} = 0.618\dots$, nei primi $25$ attraversamenti. Non si chiude mai, e le porzioni sempre più lunghe riempiono il quadrato in modo via via più denso.
:::

::: pitfall pit:rgeo-parameter (Una geodetica è una curva con un tempo)
«La semicirconferenza è una geodetica del semipiano» sta per «la semicirconferenza, a velocità costante, è una geodetica». Con un parametro di un altro tipo la curva percorre lo stesso insieme, ma non soddisfa l'@eq:rgeo-geodesic. L'@exr:rgeo-reparametrize dice quale equazione ha ogni parametro.
:::

::: check chk:rgeo-geodesics
1. Trova tutte le geodetiche di $\mathbb{R}$ con metrica $e^{2x} dx^2$. Per quali tempi sono definite?
2. Sia $\gamma$ una geodetica con $\gamma(0) = \gamma(1)$. Deve essere chiusa, cioè vale $\gamma(t + 1) = \gamma(t)$ per ogni $t$?
3. Su quale intervallo di tempo è definita $\gamma_{3v}$, se $\gamma_v$ è definita su $(-1, 6)$?
:::
