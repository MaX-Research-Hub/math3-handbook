---
title: Vicino a un equilibrio
source: content/C8-classical-mechanics/04-small-oscillations/01-sosc-opening.md
source_hash: "03134963"
translator: agent
reviewed_by: ""
---

Nel suo punto più basso un pendolo può fermarsi, e una piccola spinta produce un piccolo moto. Anche nel punto più alto può fermarsi, ma la minima spinta lo fa cadere. Questa sezione dice quali equilibri sono del primo tipo.

## Dove un sistema può fermarsi

Sia $(Q, L)$ un sistema meccanico naturale con $L = T - U$. La matrice $(g_{ij}(q))$ dell'energia cinetica è definita positiva, quindi per la @prop:lagm-second-order-field i moti sono le curve integrali di un campo vettoriale liscio $Z$ su $TQ$. Un punto $p \in Q$ è un equilibrio del sistema se la curva costante $\gamma(t) = p$ è un moto. Lo stato del sistema è allora il punto $(p, 0)$ di $TQ$, con la posizione $p$ e la velocità $0$.

::: proposition prop:sosc-equilibria (Equilibri di un sistema naturale)
Il punto $p \in Q$ è un equilibrio di $L = T - U$ esattamente quando $p$ è un punto critico di $U$, cioè $dU(p) = 0$. Gli zeri del campo $Z$ sono i punti $(p, 0)$ con $dU(p) = 0$.
:::

Lo dimostri nell'@exr:sosc-equilibria. Il pendolo doppio dell'@ex:lagm-double-pendulum ha $U = -2\cos\theta_1 - \cos\theta_2$. I punti critici hanno $\sin\theta_1 = \sin\theta_2 = 0$. Quindi ci sono quattro equilibri sul toro, con ogni asta in basso o in alto.

## Un minimo è stabile

La stabilità è una proprietà dello stato, quindi riguarda la posizione e la velocità. L'equilibrio $p$ è stabile se $(p, 0)$ è un equilibrio stabile di $Z$ (@def:lyap-stable) in una carta naturale. In altre parole, una condizione iniziale vicina a $p$ con una piccola velocità dà un moto che resta vicino a $p$ con velocità piccole, per ogni $t \ge 0$. Ogni carta dà la stessa risposta, poiché un cambio di carta è continuo in tutte e due le direzioni.

::: theorem thm:sosc-lagrange-dirichlet (Lagrange e Dirichlet)
Se l'energia potenziale $U$ di un sistema meccanico naturale ha un minimo locale stretto in $p$, allora $p$ è un equilibrio stabile.
:::

Questo è il **teorema di Lagrange-Dirichlet**. L'idea è che l'energia è una [[lyapunov-function|funzione di Ljapunov]] (@def:lyap-function). Prendi
$$ V(q, v) = E(q, v) - U(p) = T(q, v) + \bigl( U(q) - U(p) \bigr) $$ {#eq:sosc-lyapunov}
per $q$ vicino a $p$. Tutti e due i termini sono positivi o nulli. Sono tutti e due nulli solo in $(p, 0)$, poiché il minimo è stretto. L'energia è costante lungo ogni moto, quindi $\dot{V} = 0$. Scrivi la dimostrazione nell'@exr:sosc-lagrange-dirichlet. La @fig:sosc-well mostra il motivo in un grado di libertà: un moto con energia piccola è intrappolato nella buca.

::: figure fig:sosc-well {fig=c8-sosc-well width=0.95}
Il sistema $q'' = -U'(q)$ con $U = \frac12q^2 - \frac13q^3$. (a) Il potenziale ha un minimo stretto in $0$ e un massimo in $1$ con altezza $\frac16$. (b) Le curve di livello di $E = \frac12v^2 + U$ per $E = 0.02$, $0.07$ e $0.13$ contengono curve chiuse attorno a $(0, 0)$ (linee piene). Il livello $\frac16$ (linea tratteggiata) passa per $(1, 0)$. Ogni moto con $E > \frac16$ fugge.
:::

La matrice hessiana di $U$ dà un test rapido. Se la matrice delle derivate seconde di $U$ nel punto critico $p$ è definita positiva, allora $U$ ha un minimo locale stretto lì (@thm:second-derivative-test-rn), e $p$ è stabile. Per il pendolo doppio con tutte e due le aste in basso questa matrice è la matrice diagonale con elementi $2$ e $1$. Quindi questo equilibrio è stabile.

## Un massimo è instabile

::: proposition prop:sosc-maximum-unstable (Instabilità in un massimo)
Sia $p$ un punto critico di $U$ la cui matrice delle derivate seconde in una carta è definita negativa. Allora $p$ è un equilibrio instabile.
:::

::: proof
Prendi una carta con $q(p) = 0$, e sia $U_0$ la matrice delle derivate seconde di $U$ in $0$. Usiamo il teorema di Chetaev (@thm:lyap-chetaev) con la funzione
$$ V(q, v) = \sum_i q^i p_i , \qquad p_i = \frac{\partial L}{\partial v^i} = \sum_j g_{ij}(q)v^j . $$
Lungo un moto $p_i' = \partial L/\partial q^i$, quindi
$$ \dot{V} = \sum_i v^i p_i + \sum_i q^i\frac{\partial L}{\partial q^i} = 2T(q, v) + \tfrac12\sum_{i,j,k} q^i\frac{\partial g_{jk}}{\partial q^i}v^j v^k - \sum_i q^i\frac{\partial U}{\partial q^i} . $$
Vicino a $0$ esistono costanti $c, C > 0$ con $2T \ge c\lVert v\rVert^2$, e il secondo termine è almeno $-C\lVert q\rVert\lVert v\rVert^2$. Il terzo termine è $-q \cdot U_0q$ più un errore che è $o(\lVert q\rVert^2)$. Poiché $-U_0$ è definita positiva, è almeno $c'\lVert q\rVert^2$ vicino a $0$ per qualche $c' > 0$. Quindi esiste una palla $B_r$ attorno a $(0, 0)$, con chiusura contenuta nel dominio della carta, tale che $\dot{V} > 0$ su $B_r$ tranne che al centro.

Sia $G$ l'insieme dei punti di $B_r$ con $V > 0$. È aperto. Per $s > 0$ piccolo e ogni $x \ne 0$ il punto $(sx, sx)$ appartiene a $G$, poiché $V(sx, sx) = s^2\sum g_{ij}(sx)x^i x^j > 0$. Quindi ogni palla attorno a $(0, 0)$ interseca $G$. Su $G$ sia $V$ sia $\dot{V}$ sono positivi, e nei punti di frontiera di $G$ in $B_r$ si ha $V = 0$ per continuità. Quindi $(0, 0)$ è instabile.
:::

Il pendolo doppio con tutte e due le aste in alto è instabile per questa proposizione. Negli altri due equilibri la matrice hessiana ha un elemento positivo e uno negativo, e nessuno dei due risultati si applica. La Sezione 4.3 torna su questi.

::: pitfall pit:sosc-converse (Che cosa il teorema non dice)
Il minimo deve essere stretto. Per $Q = \mathbb{R}$, $L = \frac12v^2$ e $U = 0$, ogni punto è un minimo locale. Ma i moti sono $q = a + bt$, e con $b \ne 0$ lasciano ogni intorno limitato. Quindi nessun punto è stabile.

Il viceversa è falso. Sia $U(q) = e^{-1/q^2}\cos(1/q)$ per $q \ne 0$ e $U(0) = 0$. Questa funzione è liscia, e assume valori negativi in punti vicini a $0$ quanto si vuole, quindi $0$ non è un minimo locale. Eppure $0$ è stabile. Nei punti $\pm a$ con $a = 1/(2\pi k)$, $k \ge 1$, il potenziale ha valore $h = e^{-1/a^2}$, e $\lvert U\rvert \le h$ tra i due punti. Un moto che inizia lì con energia minore di $h$ non raggiunge mai $\pm a$, e $\frac12v^2 = E - U(q) < 2h$. Al crescere di $k$, sia $a$ sia $h$ tendono a $0$.
:::

::: check chk:sosc-opening
1. Trova gli equilibri di $L = \frac12v^2 - \frac14(q^2 - 1)^2$ su $\mathbb{R}$, e stabilisci la stabilità di ognuno.
2. Una pallina è appoggiata su un tavolo orizzontale. La sua energia potenziale ha un minimo là. Questo equilibrio è stabile nel senso della @def:lyap-stable?
3. Nella dimostrazione della @prop:sosc-maximum-unstable, calcola $V$ e $\dot{V}$ per il pendolo $L = \frac12v^2 - \cos q$ nel suo punto più alto $q = 0$.
:::
