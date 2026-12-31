---
title: Punti fissi e zeri
source: content/G9-differential-topology/04-oriented-intersection/07-oint-poincare-hopf.md
source_hash: "37d73830"
translator: agent
reviewed_by: ""
---

Un punto fisso di $f \colon M \to M$ è un punto in cui il grafico di $f$ incontra la diagonale. Uno zero di un campo vettoriale è un punto fisso del suo flusso. Quindi un numero di intersezione conta tutti e due, e la coomologia lo calcola.

## La classe della diagonale

Sia $M$ una varietà compatta, connessa e orientabile di dimensione $m \geq 1$ senza bordo. La varietà $M \times M$ ha l'orientazione prodotto, e la diagonale $\Delta$ ha l'orientazione di $M$. Indichiamo con $H^q(M)$ la coomologia di de Rham. Sia $a_1, a_2, \dots$ una base di $H^*(M)$, dove $a_i$ ha grado $q_i$. Per la dualità di Poincaré (@prop:drc-poincare-duality) esiste una base duale $b_1, b_2, \dots$, dove $b_j$ ha grado $m - q_j$ e
$$ \int_M a_i \wedge b_j = \delta_{ij} . $$ {#eq:oint-dual-basis}
Per gradi diversi $q_i \neq q_j$ la forma $a_i \wedge b_j$ non ha grado $m$, e l'integrale è $0$ per definizione. Siano $\pi_1, \pi_2 \colon M \times M \to M$ le proiezioni. La varietà $M$ è un complesso CW finito per il @thm:pou-triangulation. Il Capitolo 6 dà il tipo di omotopia di un tale complesso senza una triangolazione. Per la formula di Künneth (@thm:cup-kunneth) e il teorema di de Rham (@thm:drc-de-rham) i prodotti $\pi_1^*a_k \wedge \pi_2^*b_l$ formano una base di $H^*(M \times M)$. In questa base
$$ [\eta_\Delta] = \sum_i (-1)^{q_i m} \, \pi_1^* b_i \wedge \pi_2^* a_i . $$ {#eq:oint-diagonal-class}

Verifichiamo questa formula. Per la @prop:oint-dual-form basta verificare la regola @eq:oint-dual-rule per le forme $\omega = \pi_1^*a_k \wedge \pi_2^*b_l$ di grado $m$, quindi per $q_k = q_l = q$. Sulla diagonale tutte e due le proiezioni sono l'identità di $M$. Quindi $\int_\Delta \omega = \int_M a_k \wedge b_l = \delta_{kl}$. D'altra parte
$$ \pi_1^* b_i \wedge \pi_2^* a_i \wedge \pi_1^*a_k \wedge \pi_2^*b_l = (-1)^{q_i q} \, \pi_1^*(b_i \wedge a_k) \wedge \pi_2^*(a_i \wedge b_l) . $$
L'integrale su $M \times M$ è $(-1)^{q_i q} \int_M b_i \wedge a_k \int_M a_i \wedge b_l$. È $0$ per $i \neq l$. Per $i = l$ si ha $q_i = q$ e $b_i \wedge a_k = (-1)^{(m - q)q} a_k \wedge b_i$, quindi è $(-1)^{q^2 + (m - q)q} \delta_{kl} = (-1)^{qm} \delta_{kl}$. Il fattore $(-1)^{q_i m}$ nell'@eq:oint-diagonal-class trasforma questo in $\delta_{kl}$, come richiede la regola.

## Conteggio dei punti fissi

Un punto fisso $x$ di un'applicazione liscia $f$ è non degenere se $\det(1 - df_x) \neq 0$, cioè se $1$ non è un autovalore di $df_x \colon T_xM \to T_xM$. Il numero di Lefschetz $L(f)$ è la somma alternata delle tracce di $f$ sui gruppi di omologia (@def:lef-number). La **formula ai punti fissi di Lefschetz** afferma che $L(f)$ conta i punti fissi di $f$ con i segni.

::: theorem thm:oint-lefschetz-count (Formula ai punti fissi di Lefschetz) {lean="none: Mathlib has no Lefschetz number and no intersection theory"}
Sia $M$ una varietà compatta, connessa e orientabile di dimensione $m \geq 1$ senza bordo. Sia $f \colon M \to M$ continua con applicazione grafico $\gamma_f(x) = (x, f(x))$.

1. $I(\gamma_f, \Delta) = L(f)$.
2. Se $f$ è liscia e tutti i suoi punti fissi sono non degeneri, allora sono in numero finito e
$$ \sum_{f(x) = x} \operatorname{sign} \det(1 - df_x) = L(f) . $$ {#eq:oint-lefschetz}
:::

::: proof
1. Tutti e due i membri dipendono solo dalla classe di omotopia di $f$, quindi possiamo supporre che $f$ sia liscia. Per il @thm:oint-intersection-form e l'@eq:oint-diagonal-class
$$ I(\gamma_f, \Delta) = \int_M \gamma_f^* \eta_\Delta = \sum_i (-1)^{q_i m} \int_M b_i \wedge f^* a_i . $$
Sia $f^*a_i = \sum_j c_{ji} a_j$, dove compaiono solo i $j$ con $q_j = q_i$. Allora $\int_M b_i \wedge f^*a_i = c_{ii} (-1)^{(m - q_i) q_i}$. Il segno $(-1)^{q_i m + (m - q_i) q_i}$ è $(-1)^{q_i}$. Quindi la somma è $\sum_q (-1)^q \operatorname{tr}(f^* | H^q(M))$. Lo spazio $H^q(M)$ è duale di $H_q(M; \mathbb{R})$, e $f^*$ è la trasposta di $f_*$ (@thm:drc-de-rham, @thm:coh-uct). Quindi le tracce sono quelle di $f_*$, anche su $\mathbb{Q}$, e la somma è $L(f)$.

2. Sia $A = df_x$ in una base positiva di $T_xM$. Per l'@eq:oint-sign il segno dell'intersezione di $\gamma_f$ e $\Delta$ in $x$ è quello di
$$ \det \begin{pmatrix} I & I \\ A & I \end{pmatrix} = \det \begin{pmatrix} I & I \\ 0 & I - A \end{pmatrix} = \det (I - A) . $$ {#eq:oint-graph-det}
Quindi $\gamma_f \pitchfork \Delta$ esattamente quando tutti i punti fissi sono non degeneri. Il primo membro dell'@eq:oint-lefschetz è $I(\gamma_f, \Delta)$.
:::

Il risultato @thm:lef-lefschetz afferma che $f$ ha un punto fisso se $L(f) \neq 0$. Per un'applicazione liscia con punti fissi non degeneri sappiamo ora quanti sono, con i segni.

::: example ex:oint-fixed-points (Tre applicazioni)
*Una rotazione di $S^2$* di un angolo $s$ che non è multiplo di $2\pi$ fissa i due poli. In un polo $df$ è la rotazione di $\pm s$, e $\det(1 - df) = 2 - 2\cos s > 0$. La somma è $2$, e $L = 1 + 1 = 2$.

*L'applicazione di $T^2$ con la matrice $A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$.* Qui $\det(1 - A) = (-1) \cdot 0 - 1 = -1$. Per il @thm:lef-torus c'è un punto fisso, $\mathbf{0}$, con segno $-1$. Le tracce su $H_0$, $H_1$, $H_2$ sono $1$, $3$, $1$, quindi $L = 1 - 3 + 1 = -1$.

*L'applicazione $z \mapsto z^d$ di $S^1$.* Le tracce sono $1$ e $d$, quindi $L = 1 - d$. Per $d \neq 1$ ci sono $|d - 1|$ punti fissi con $df = d$. Ognuno ha segno $1 - d$.
:::

## Il flusso di un campo

Sia $V$ un campo liscio su una varietà compatta senza bordo, e $\theta_t$ il suo flusso, definito per ogni $t$ (@thm:vff-compact-complete). Uno zero di $V$ è un punto fisso di ogni $\theta_t$. Un'orbita chiusa con periodo $t$ consiste anch'essa di punti fissi di $\theta_t$, ma per $t \neq 0$ piccolo non ci sono orbite di questo tipo. La @fig:oint-flow mostra l'esempio più semplice.

::: figure fig:oint-flow {fig=g9-oint-flow width=0.95}
(a) Il campo $v(x) = \frac{1}{2\pi}\sin(2\pi x)$ sulla circonferenza $\mathbb{R}/\mathbb{Z}$. Lascia $0$ e va a $\frac{1}{2}$. (b) Il grafico $\Gamma$ di $\theta_{-t}$ per $t = 0.8$ incontra la diagonale $\Delta$ solo nei due zeri. In $0$ la pendenza di $\Gamma$ è minore di $1$, quindi $1 - \theta_{-t}' > 0$. In $\frac{1}{2}$ è maggiore di $1$. I segni sono gli indici.
:::

::: lemma lem:oint-short-time (Punti fissi del flusso per tempi brevi) {lean="none: Mathlib has no index of a zero of a vector field"}
Sia $M$ una varietà compatta di dimensione $m \geq 1$ senza bordo, e $V$ un campo liscio i cui zeri sono tutti non degeneri, con flusso $\theta_t$. Esiste un $\varepsilon > 0$ tale che

1. per $0 < |t| < \varepsilon$ i punti fissi di $\theta_t$ sono esattamente gli zeri di $V$;
2. per $0 < t < \varepsilon$ e per ogni zero $p$, il segno di $\det \bigl( 1 - d(\theta_{-t})_p \bigr)$ è $\operatorname{ind}_p(V)$.
:::

::: proof
Sia $x_0 \in M$ e lavoriamo in una carta in $x_0$. Per $|t|$ piccolo e $x$ vicino a $x_0$
$$ \theta_t(x) - x = \int_0^1 \frac{\partial}{\partial s} \theta_{st}(x) \, ds = t \, G(t, x) , \qquad G(t, x) = \int_0^1 V(\theta_{st}(x)) \, ds . $$ {#eq:oint-quotient}
La funzione $G$ è liscia, e $G(0, x) = V(x)$. Per $t \neq 0$ il punto $x$ è fisso per $\theta_t$ esattamente se $G(t, x) = \mathbf{0}$.

*Vicino a uno zero $p$.* L'applicazione $(t, x) \mapsto (t, G(t, x))$ ha derivata invertibile in $(0, p)$, poiché $dV_p$ è invertibile. Quindi è iniettiva per $|t| < \varepsilon_p$ e $x$ in un intorno $O_p$ (@thm:tgt-inverse-function). Vale $G(t, p) = \mathbf{0}$ per tutti questi $t$, quindi nessun altro $x \in O_p$ soddisfa $G(t, x) = \mathbf{0}$.

*Lontano dagli zeri.* Se $V(x_0) \neq \mathbf{0}$, allora $G(t, x) \neq \mathbf{0}$ per ogni $(t, x)$ vicino a $(0, x_0)$. L'insieme $M \setminus \bigcup_p O_p$ è compatto, quindi un numero finito di questi intorni lo copre. Gli zeri sono pure in numero finito, quindi esiste un $\varepsilon$ comune per la parte 1.

*Il segno.* Deriviamo l'@eq:oint-quotient con $-t$ al posto di $t$ nel punto $p$. Si ottiene $1 - d(\theta_{-t})_p = t \, D_xG(-t, p)$. Il determinante è $t^m \det D_xG(-t, p)$. Per $t > 0$ piccolo ha il segno di $\det D_xG(0, p) = \det dV_p$, che è l'indice per il @lem:oint-index-diffeo.
:::

Il tempo $-t$ è quello giusto. Per il tempo $t > 0$ il segno di $\det(1 - d\theta_t)$ è $(-1)^m \operatorname{ind}_p(V)$.

## Il teorema di Poincaré e Hopf

Applica ora la formula al flusso di un campo vettoriale. Il risultato è il **teorema di Poincaré-Hopf per le varietà**.

::: theorem thm:oint-poincare-hopf (Teorema di Poincaré-Hopf per le varietà) {lean="none: Mathlib has no index of a zero of a vector field"}
Sia $M$ una varietà compatta senza bordo, e $V$ un campo vettoriale continuo su $M$ con un numero finito di zeri. Allora
$$ \sum_{V(p) = 0} \operatorname{ind}_p(V) = \chi(M) . $$ {#eq:oint-poincare-hopf}
:::

::: proof
Per $m = 0$ tutti e due i membri sono il numero dei punti. Sia $m \geq 1$. Tutti e due i membri sono additivi rispetto alle componenti, quindi possiamo supporre che $M$ sia connessa. Per il @thm:pou-triangulation $\chi(M)$ è definito, e per la @prop:lef-homotopy-invariance è $L(\mathrm{id}_M)$.

*$M$ è orientabile.* Il Passo 1 della dimostrazione del @thm:oint-index-sum dà un campo liscio con zeri non degeneri e la stessa somma di indici. Quindi sia $V$ un tale campo, e scegli $t$ con $0 < t < \varepsilon$ come nel @lem:oint-short-time. L'applicazione $\theta_{-t}$ è omotopa all'identità con $\theta_{-st}$, $s \in [0, 1]$. Quindi
$$ \chi(M) = L(\theta_{-t}) = \sum_{\theta_{-t}(p) = p} \operatorname{sign} \det \bigl( 1 - d(\theta_{-t})_p \bigr) = \sum_{V(p) = 0} \operatorname{ind}_p(V) . $$

*$M$ non è orientabile.* Sia $\pi \colon \widetilde{M} \to M$ il doppio rivestimento di orientazione (@prop:stk-double-cover). È una varietà compatta orientabile, e $\pi$ è un diffeomorfismo locale. Il campo $\widetilde{V}(q) = d\pi_q^{-1}(V(\pi(q)))$ ha due zeri sopra ogni zero $p$ di $V$, e tutti e due hanno indice $\operatorname{ind}_p(V)$ per il @lem:oint-index-diffeo. Quindi il doppio della somma per $V$ è la somma per $\widetilde{V}$, che è $\chi(\widetilde{M})$. Per la @prop:cell-covering-euler $\chi(\widetilde{M}) = 2\chi(M)$.
:::

Per le superfici orientabili questo è un teorema di G3. G5 dimostra una conseguenza in generale: una varietà chiusa con $\chi(M) \neq 0$ non ha un campo senza zeri (@thm:lef-euler). Ora ogni campo con un numero finito di zeri calcola $\chi(M)$.

## Campi senza zeri

Se $\chi(M) = 0$, gli zeri di un campo possono ancora esserci, ma i loro indici si cancellano. Il teorema sul grado ci permette di rimuoverli.

::: theorem thm:oint-hopf-field (Campi senza zeri) {lean="none: Mathlib has no index of a zero of a vector field"}
Sia $M$ una varietà compatta e connessa di dimensione $m \geq 1$ senza bordo. Allora $M$ ammette un campo vettoriale liscio senza zeri esattamente se $\chi(M) = 0$.
:::

::: proof
Se esiste un campo senza zeri, allora $\chi(M) = 0$ per il @thm:oint-poincare-hopf. Ora supponi $\chi(M) = 0$. Per $m = 1$ la varietà è una circonferenza, e ammette il campo $\partial_\theta$. Sia $m \geq 2$. Come nel Passo 2 della dimostrazione del @thm:oint-index-sum, scegli campi lisci $w_i$ che generano $T_xM$ in ogni $x$. Per il @thm:trnv-parametric qualche campo $V = \sum_i s_i w_i$ è trasversale alla sezione nulla, quindi i suoi zeri sono non degeneri. Per il @lem:oint-move-points esiste un diffeomorfismo $\phi$ di $M$ che porta tutti gli zeri nell'interno di una palla chiusa $B$ in una carta. Sostituisci $V$ con il campo $\phi_*V$, che ha gli stessi indici. Su $B$ è un'applicazione $v \colon B \to \mathbb{R}^m$. Per il @lem:oint-direction il grado di $v/|v|$ su $\partial B$ è la somma degli indici, che è $\chi(M) = 0$. Quindi, come nel Passo 1 della dimostrazione del @thm:oint-hopf-degree, esiste un'applicazione continua $g \colon B \to \mathbb{R}^m$ senza zeri e con $g = v$ su $\partial B$. Il campo che è $g$ su $B$ e $V$ fuori da $B$ è continuo e non ha zeri. La sua lunghezza ha un minimo positivo su $M$. Quindi un campo liscio abbastanza vicino a questo non ha zeri nemmeno lui.
:::

In dimensione $0$ l'unico campo è quello nullo, e $\chi(M) > 0$. Quindi tra tutte le superfici chiuse e connesse solo il toro e la bottiglia di Klein ammettono un campo senza zeri. Ogni varietà chiusa di dimensione dispari ne ammette uno, per la @prop:pdual-odd-euler. Per $S^1$ e $S^3$ possiamo scriverlo esplicitamente; per una $3$-varietà generica il teorema lo garantisce senza una formula.

::: check chk:oint-poincare-hopf
1. Un campo su una superficie chiusa ha tre zeri, con indici $2$, $-1$ e $-3$. Quali superfici sono possibili?
2. Perché il campo sulla circonferenza nella @fig:oint-flow ha somma $0$, e che cosa afferma l'@eq:oint-lefschetz per il suo flusso?
3. Esiste un'applicazione $f \colon S^2 \to S^2$ di grado $1$ senza punti fissi? E di grado $-1$?
:::
