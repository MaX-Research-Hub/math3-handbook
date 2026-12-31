---
title: Funzioni a gobba
source: content/G4-manifolds/04-partitions-whitney/01-pou-bumps.md
source_hash: "ff93a279"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha costruito su una varietà una funzione che vale $1$ vicino a un punto e $0$ lontano da esso (@lem:tgt-bump). Questo capitolo ha bisogno di molte funzioni di questo tipo, controllando dove valgono $1$ e dove valgono $0$. Questa sezione raccoglie le funzioni di una variabile con cui si costruiscono tutte le altre, e le funzioni a gobba su $\mathbb{R}^n$.

## Una funzione piatta in 0

Sia
$$ g(t) = \begin{cases} e^{-1/t} , & t > 0 , \\ 0 , & t \le 0 . \end{cases} $$ {#eq:pou-flat}
Per $t > 0$ la funzione $g$ è positiva e liscia, e $g(t) \to 1$ per $t \to \infty$. Per $t \le 0$ vale $0$. La domanda è che cosa accade in $t = 0$, dove le due formule si incontrano. N1 ha risposto a questa domanda per la funzione $e^{-1/x^2}$ (nell'@ex:tay-flat), e la dimostrazione funziona qui con piccole modifiche.

::: lemma lem:pou-flat (Una funzione liscia con tutte le derivate nulle in 0)
La funzione $g$ dell'@eq:pou-flat è liscia su $\mathbb{R}$, e $g^{(k)}(0) = 0$ per ogni $k \ge 0$. Per $t > 0$,
$$ g^{(k)}(t) = p_k(1/t) \, e^{-1/t} , $$
dove $p_0 = 1$ e $p_{k+1}(s) = s^2 \big( p_k(s) - p_k'(s) \big)$. Ogni $p_k$ è un polinomio di grado $2k$.
:::

::: proof
Poni $s = 1/t$ per $t > 0$, cosicché $ds/dt = -s^2$. Se $g^{(k)}(t) = p_k(s) e^{-s}$, allora la regola della catena dà
$$ g^{(k+1)}(t) = -s^2 \big( p_k'(s) - p_k(s) \big) e^{-s} = p_{k+1}(s) \, e^{-s} . $$
Questo dimostra la formula per $t > 0$ per induzione, e il grado di $p_{k+1}$ è $2 + \deg p_k$. Per $t < 0$ tutte le derivate valgono $0$.

In $t = 0$ mostriamo per induzione che $g^{(k)}(0) = 0$. Per $k = 0$ questa è la definizione. Supponi che $g^{(k)}(0) = 0$. Il rapporto incrementale da sinistra $\big( g^{(k)}(t) - g^{(k)}(0) \big)/t$ vale $0$ per $t < 0$. Quello da destra è
$$ \frac{g^{(k)}(t)}{t} = s \, p_k(s) \, e^{-s} \longrightarrow 0 \qquad (t \to 0^+, \ s \to \infty) , $$
poiché $e^{s}$ cresce più in fretta di ogni polinomio in $s$. Quindi $g^{(k+1)}(0) = 0$. Lo stesso limite mostra che $g^{(k+1)}(t) \to 0$ per $t \to 0^+$, quindi ogni derivata è continua in $0$.
:::

::: lean lem:pou-flat
:::

I primi polinomi sono $p_1(s) = s^2$ e $p_2(s) = s^4 - 2s^3$. Quindi $g'(t) = e^{-1/t}/t^2$ e $g''(t) = (1 - 2t) e^{-1/t}/t^4$ per $t > 0$. La @fig:pou-bump (a) disegna $g$, $g'$ e $g''$. Tutte e tre lasciano l'asse in $0$ così lentamente che nessuna derivata si accorge del punto di raccordo.

La serie di Taylor di $g$ in $0$ è $0$, e $g$ non vale $0$ per $t > 0$. Quindi $g$ è liscia ma non analitica in $0$. Questo non è un difetto. Una funzione analitica su un intervallo che si annulla su un intervallo aperto più piccolo si annulla su tutto l'intervallo. Quindi una funzione analitica non può mai valere $1$ vicino a un punto e $0$ vicino a un altro, e le funzioni a gobba devono essere funzioni lisce che non sono analitiche. Questo è il motivo principale per cui la teoria delle varietà lisce usa le funzioni lisce e non quelle analitiche.

## Un gradino liscio

Da $g$ costruiamo una funzione liscia che sale da $0$ a $1$ su $[0, 1]$ ed è costante altrove.

::: lemma lem:pou-step (Un gradino liscio)
Sia
$$ h(t) = \frac{g(t)}{g(t) + g(1 - t)} . $$ {#eq:pou-step}
Allora $h$ è liscia su $\mathbb{R}$, $h(t) = 0$ per $t \le 0$, $h(t) = 1$ per $t \ge 1$, e $0 < h(t) < 1$ per $0 < t < 1$. Inoltre $h(t) + h(1 - t) = 1$ per ogni $t$, e $h$ è crescente.
:::

::: proof
Il denominatore è positivo in ogni $t$: per $t > 0$ il termine $g(t)$ è positivo, e per $t \le 0$ il termine $g(1 - t)$ è positivo. Quindi $h$ è un rapporto di funzioni lisce con un denominatore che non è mai $0$, ed è liscia. Per $t \le 0$ il numeratore vale $0$. Per $t \ge 1$ si ha $g(1 - t) = 0$ e $h(t) = 1$. Per $0 < t < 1$ tutti e due i termini sono positivi, quindi $0 < h(t) < 1$. La somma $h(t) + h(1 - t)$ ha numeratore $g(t) + g(1 - t)$, uguale al denominatore. Infine, $1/h(t) = 1 + g(1 - t)/g(t)$ per $0 < t < 1$, e $g(1 - t)/g(t) = \exp\big( 1/t - 1/(1 - t) \big)$ decresce al crescere di $t$.
:::

::: lean lem:pou-step
:::

La @fig:pou-bump (b) disegna $h$ e la sua derivata. La derivata è una funzione liscia che è positiva su $(0, 1)$ e vale $0$ altrove, con tutte le sue derivate nulle in $0$ e in $1$.

## Funzioni a gobba nello spazio euclideo

Per $0 < r < R$, sia
$$ b_{r,R}(\mathbf{x}) = h\Big( \frac{R^2 - \lVert \mathbf{x} \rVert^2}{R^2 - r^2} \Big) , \qquad \mathbf{x} \in \mathbb{R}^n . $$ {#eq:pou-bump-rn}
Questa è la funzione della dimostrazione del @lem:tgt-bump, con $R = 2r$. È liscia, come composizione di $h$ e di un polinomio. L'argomento di $h$ è almeno $1$ quando $\lVert \mathbf{x} \rVert \le r$ ed è al più $0$ quando $\lVert \mathbf{x} \rVert \ge R$. Quindi $b_{r,R} = 1$ sulla palla chiusa $\bar{B}_r$ e $b_{r,R} = 0$ fuori dalla palla aperta $B_R$, e $0 \le b_{r,R} \le 1$ ovunque. La @fig:pou-bump (c) disegna $b_{1,2}$ su $\mathbb{R}^2$.

::: figure fig:pou-bump {fig=g4-pou-bump width=1.0}
(a) La funzione piatta $g(t) = e^{-1/t}$ dell'@eq:pou-flat con le sue due derivate prime $g'$ e $g''$, tutte uguali a $0$ per $t \le 0$. (b) Il gradino liscio $h$ dell'@eq:pou-step e la sua derivata $h'$. (c) La funzione a gobba $b_{1,2}$ dell'@eq:pou-bump-rn su $\mathbb{R}^2$, uguale a $1$ sul disco di raggio $1$ e a $0$ all'esterno del disco di raggio $2$.
:::

Una traslazione $b_{r,R}(\mathbf{x} - \mathbf{a})$ vale $1$ su $\bar{B}_r(\mathbf{a})$ e $0$ fuori da $B_R(\mathbf{a})$. Il supporto di $b_{r,R}$, cioè la chiusura dell'insieme dove non vale $0$ (@def:ury-support), è la palla chiusa $\bar{B}_R$. Con queste funzioni possiamo dare il nome all'oggetto generale.

::: definition def:pou-bump (Funzione a gobba)
Sia $M$ una varietà liscia, sia $A \subseteq M$ un insieme chiuso, e sia $U \supseteq A$ un insieme aperto. Una **funzione a gobba** per $A$ con supporto contenuto in $U$ è una funzione liscia $\psi \colon M \to [0, 1]$ con $\psi = 1$ su $A$ e $\operatorname{supp} \psi \subseteq U$.
:::

::: lean def:pou-bump
:::

Quindi $b_{r,R}$ è una funzione a gobba per $\bar{B}_r$ con supporto contenuto in ogni insieme aperto che contiene $\bar{B}_R$, per esempio in $B_{R'}$ con $R' > R$. La funzione del @lem:tgt-bump è una funzione a gobba per un intorno chiuso di un punto, con supporto contenuto in un dato intorno aperto $W$. Su una varietà, le funzioni a gobba per i punti si ottengono dalle funzioni a gobba su $\mathbb{R}^n$ mediante una carta. Le funzioni a gobba per insiemi chiusi arbitrari richiedono molte carte contemporaneamente, e la @prop:pou-cutoff le costruisce con una partizione dell'unità.

Il supporto conta per dimostrare che queste funzioni sono lisce su tutto $M$. Una funzione $\psi$ che è liscia su un insieme aperto $U$ e vale $0$ fuori da un insieme chiuso $K \subseteq U$ è liscia su $M$: gli insiemi aperti $U$ e $M \setminus K$ coprono $M$. La funzione $\psi$ è liscia su ognuno di essi. La dimostrazione del @lem:tgt-bump ha usato questo fatto con $K$ compatto, e allora $K$ è chiuso perché $M$ è di Hausdorff. Lo useremo molte volte e lo chiamiamo regola di incollamento dei supporti.

::: check chk:pou-bumps
1. Calcola $p_3$, e verifica che $\deg p_3 = 6$.
2. Dimostra che $t \mapsto h(2t + 1) \, h(1 - 2t)$ è una funzione liscia su $\mathbb{R}$ che vale $1$ in $t = 0$ e $0$ fuori da $(-1/2, 1/2)$. Dove è uguale a $1$?
3. Perché $\lVert \mathbf{x} \rVert \mapsto h(2 - \lVert \mathbf{x} \rVert)$ è liscia su $\mathbb{R}^n$, benché $\lVert \mathbf{x} \rVert$ non sia liscia in $\mathbf{0}$?
:::
