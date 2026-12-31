---
title: La successione di Mayer-Vietoris
source: content/G4-manifolds/10-de-rham/03-drc-mayer-vietoris.md
source_hash: "0768ef3e"
translator: agent
reviewed_by: ""
---

La circonferenza è l'unione di due archi aperti $U$ e $V$. Ogni arco è diffeomorfo a un intervallo, quindi non ha coomologia in grado $1$. L'intersezione $U \cap V$ ha due componenti. Una forma chiusa su $S^1$ è esatta su $U$ e su $V$, e le due primitive differiscono di una costante su ogni componente di $U \cap V$. Se le due costanti differiscono, le primitive non si incollano. La classe della forma è proprio questa differenza. Questa sezione trasforma questa idea in una successione esatta che calcola i gruppi di de Rham di un'unione a partire da quelli dei suoi pezzi.

## Una successione esatta breve di forme

Sia $M = U \cup V$ con $U$ e $V$ aperti. La restrizione fornisce le applicazioni lineari
$$ 0 \to \Omega^k(M) \xrightarrow{\ \alpha\ } \Omega^k(U) \oplus \Omega^k(V) \xrightarrow{\ \beta\ } \Omega^k(U \cap V) \to 0 , $$ {#eq:drc-short-exact}
$$ \alpha(\omega) = (\omega|_U, \ \omega|_V), \qquad \beta(\mu, \nu) = \nu|_{U \cap V} - \mu|_{U \cap V} . $$

::: lemma lem:drc-short-exact (Esattezza) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
La successione dell'@eq:drc-short-exact è esatta, e $\alpha$ e $\beta$ commutano con $d$.
:::

::: proof
La restrizione commuta con $d$, poiché $d$ è locale. Se $\alpha(\omega) = 0$, allora $\omega = 0$ su $U$ e su $V$, quindi $\omega = 0$. Inoltre $\beta \circ \alpha = 0$. Se $\beta(\mu, \nu) = 0$, allora $\mu$ e $\nu$ coincidono su $U \cap V$ e si incollano in una forma $\omega$ su $M$ con $\alpha(\omega) = (\mu, \nu)$. Quindi la successione è esatta nel posto centrale. Per l'ultimo posto, sia $\{\rho_U, \rho_V\}$ una partizione dell'unità con $\operatorname{supp} \rho_U \subseteq U$ e $\operatorname{supp} \rho_V \subseteq V$ (@thm:pou-partition-exists). Sia $\sigma \in \Omega^k(U \cap V)$. La forma $\rho_V \sigma$ è $0$ vicino a ogni punto di $U \setminus V$, quindi il suo prolungamento con $0$ è una forma liscia su $U$. Allo stesso modo $\rho_U \sigma$ si prolunga con $0$ a $V$. Allora
$$ \beta(-\rho_V \sigma, \ \rho_U \sigma) = \rho_U \sigma + \rho_V \sigma = \sigma , $$
e $\beta$ è suriettiva.
:::

Nota gli indici incrociati: la funzione $\rho_V$, con supporto in $V$, moltiplica $\sigma$ dando una forma su $U$.

## L'applicazione di connessione

Sia $\sigma$ una $k$-forma chiusa su $U \cap V$. La solleviamo come nella dimostrazione: $\beta(-\rho_V\sigma, \rho_U\sigma) = \sigma$. Applica $d$. La coppia $\big( -d(\rho_V\sigma), \ d(\rho_U\sigma) \big)$ ha immagine $d\sigma = 0$ con $\beta$. Quindi per esattezza viene da una forma $\omega$ su $M$. Su $U \cap V$, $d\rho_V = -d\rho_U$ poiché $\rho_U + \rho_V = 1$, quindi
$$ \omega = \begin{cases} d\rho_U \wedge \sigma & \text{su } U \cap V , \\ 0 & \text{fuori da } U \cap V . \end{cases} $$ {#eq:drc-connecting}
Infatti $d(\rho_U\sigma) = d\rho_U \wedge \sigma$, e $d\rho_U$ è $0$ fuori da $\operatorname{supp}\rho_U \cap \operatorname{supp}\rho_V \subseteq U \cap V$. La forma $\omega$ è chiusa, poiché $\alpha(d\omega) = 0$.

::: definition def:drc-connecting-map (Applicazione di connessione) {lean="none: the definition uses de Rham cohomology, which Mathlib does not have"}
L'applicazione di connessione del ricoprimento $\{U, V\}$ è l'applicazione lineare $\delta \colon H^k(U \cap V) \to H^{k+1}(M)$ data da $\delta[\sigma] = [\omega]$, dove $\omega$ è la forma dell'@eq:drc-connecting.
:::

È un caso dell'omomorfismo di connessione dell'algebra omologica (@thm:exsq-long-exact). La classe $[\omega]$ non dipende dalle scelte. Qualsiasi sollevamento di $\sigma$ differisce da $(-\rho_V\sigma, \rho_U\sigma)$ di $\alpha(\tau)$ per una forma $\tau$ su $M$, e questo cambia $\omega$ della forma esatta $d\tau$. Se $\sigma = d\lambda$ è esatta, la coppia $d(-\rho_V\lambda, \rho_U\lambda)$ è un sollevamento di $\sigma$ la cui derivata esterna è $0$. Quindi in questo caso $\omega$ è esatta, e $\delta[\sigma] = 0$.

## La successione esatta lunga

::: theorem thm:drc-mayer-vietoris (Successione di Mayer-Vietoris) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
Sia $M = U \cup V$ con $U$ e $V$ aperti. La successione
$$ \cdots \to H^k(M) \xrightarrow{\ \alpha^*\ } H^k(U) \oplus H^k(V) \xrightarrow{\ \beta^*\ } H^k(U \cap V) \xrightarrow{\ \delta\ } H^{k+1}(M) \xrightarrow{\ \alpha^*\ } \cdots $$ {#eq:drc-mayer-vietoris}
è esatta. Inizia con $0 \to H^0(M)$, e $\alpha^*$, $\beta^*$ sono le applicazioni indotte da $\alpha$ e $\beta$.
:::

Questa è la **successione di Mayer-Vietoris**. Le successioni esatte sono quelle della @def:quo-exact-sequence: l'immagine di ogni applicazione è il nucleo della successiva. La @fig:drc-staircase disegna la successione come una scala, con un gradino per ogni grado.

::: proof
1. In $H^k(U) \oplus H^k(V)$. Poiché $\beta \circ \alpha = 0$, l'immagine di $\alpha^*$ è contenuta nel nucleo di $\beta^*$. Sia $(\mu, \nu)$ chiusa con $\beta(\mu, \nu) = d\lambda$ su $U \cap V$. Scrivi $\lambda = \beta(\lambda_U, \lambda_V)$ per il @lem:drc-short-exact. Allora $(\mu - d\lambda_U, \nu - d\lambda_V)$ è chiusa e ha immagine $0$ con $\beta$. Quindi è $\alpha(\omega)$ per una forma chiusa $\omega$ su $M$, e $\alpha^*[\omega] = [(\mu, \nu)]$.
2. In $H^k(U \cap V)$. Se $\sigma = \beta(\mu, \nu)$ con $\mu, \nu$ chiuse, scegli questo sollevamento. La sua derivata esterna è $0$, quindi $\omega = 0$ e $\delta[\sigma] = 0$. Viceversa, sia $\delta[\sigma] = 0$, quindi la forma $\omega$ dell'@eq:drc-connecting è $d\tau$. Allora la coppia $(-\rho_V\sigma, \rho_U\sigma) - \alpha(\tau)$ è chiusa e la sua immagine con $\beta$ è $\sigma$.
3. In $H^{k+1}(M)$. Per $\omega$ come nell'@eq:drc-connecting, $\alpha(\omega) = d(-\rho_V\sigma, \rho_U\sigma)$ è esatta, quindi $\alpha^* \circ \delta = 0$. Viceversa, sia $\omega$ chiusa con $\alpha(\omega) = d(\mu, \nu)$. Allora $\sigma = \beta(\mu, \nu)$ ha $d\sigma = \beta(\alpha(\omega)) = 0$. Con il sollevamento $(\mu, \nu)$ di $\sigma$, l'applicazione di connessione restituisce $\omega$, quindi $\delta[\sigma] = [\omega]$.
4. In $H^0(M)$. Una funzione su $M$ che è $0$ su $U$ e su $V$ è $0$.
:::

::: figure fig:drc-staircase {fig=g4-drc-staircase width=1.0}
La successione di Mayer-Vietoris di $S^2 = U \cup V$, dove $U$ e $V$ sono la sfera privata del polo nord e la sfera privata del polo sud. Ogni riga corrisponde a un grado, con $H^k(S^2)$, $H^k(U) \oplus H^k(V)$ e $H^k(U \cap V)$, e l'applicazione di connessione $\delta$ scende alla riga successiva. Le dimensioni sono scritte nelle caselle. Il gradino da $H^1(U \cap V) \cong \mathbb{R}$ a $H^2(S^2)$ è un isomorfismo.
:::

## Di nuovo la circonferenza

Siano $U$ e $V$ la circonferenza privata di $(0, -1)$ e quella privata di $(0, 1)$. Allora $U \cap V = A \sqcup B$, con $A$ la semicirconferenza aperta destra e $B$ la semicirconferenza aperta sinistra, come nella @fig:drc-mayer-vietoris. Ognuno dei due insiemi $U$ e $V$ è un arco, diffeomorfo a $\mathbb{R}$, quindi la sua coomologia è $\mathbb{R}$ in grado $0$ e $0$ in grado $1$. La successione diventa
$$ 0 \to H^0(S^1) \to \mathbb{R}^2 \xrightarrow{\ \beta^*\ } \mathbb{R}^2 \xrightarrow{\ \delta\ } H^1(S^1) \to 0 . $$
L'applicazione $\beta^*$ manda la coppia di costanti $(a, b)$ nella funzione $b - a$ su $A$ e su $B$, quindi la sua immagine è la diagonale, di dimensione $1$. Per esattezza $\delta$ è suriettiva con nucleo di dimensione $1$, e $H^1(S^1) \cong \mathbb{R}^2 / \text{diagonale} \cong \mathbb{R}$. Questo è coerente con la @prop:drc-circle.

::: figure fig:drc-mayer-vietoris {fig=g4-drc-mayer-vietoris width=1.0}
L'applicazione di connessione della circonferenza. (a) Gli archi $U$ e $V$ e la loro intersezione, con le due componenti $A$ a destra e $B$ a sinistra. (b) La funzione $\rho_U$ di una partizione dell'unità, in funzione dell'angolo. È $0$ vicino al punto inferiore, sale a $1$ in $A$, e ricade a $0$ in $B$. (c) La forma $\omega = d\rho_U \wedge \sigma$ per la funzione $\sigma$ uguale a $1$ su $A$ e $0$ su $B$. È una gobba in $A$ con integrale $1$.
:::

L'applicazione di connessione si può calcolare. Sia $\sigma$ uguale a $1$ su $A$ e $0$ su $B$, una $0$-forma chiusa su $U \cap V$. Per l'@eq:drc-connecting, $\delta[\sigma]$ è la classe della $1$-forma $d\rho_U$ su $A$, prolungata con $0$. La funzione $\rho_U$ si annulla vicino al punto inferiore, che $U$ non contiene. Poiché $\rho_U = 1 - \rho_V$, vale $1$ vicino al punto superiore, che $V$ non contiene. Percorrendo $A$ in senso antiorario, $\rho_U$ sale da $0$ vicino al punto più basso a $1$ vicino a quello più alto. Quindi
$$ \int_{S^1} \delta[\sigma] = \int_A d\rho_U = 1 - 0 = 1 , $$
e $\delta[\sigma] = \frac{1}{2\pi}[d\theta]$ per la @prop:drc-circle. Una forma a gobba con integrale $1$ genera $H^1(S^1)$, come fa $d\theta$.

::: check chk:drc-mayer-vietoris
1. Nell'esempio della circonferenza, trova il nucleo di $\delta$ in $H^0(U \cap V) \cong \mathbb{R}^2$ direttamente.
2. Sia $M = U \sqcup V$ un'unione disgiunta. Che cosa dice la successione di Mayer-Vietoris?
3. Perché nella dimostrazione del @lem:drc-short-exact si moltiplica $\sigma$ per $\rho_V$, e non per $\rho_U$, per ottenere una forma su $U$?
:::
