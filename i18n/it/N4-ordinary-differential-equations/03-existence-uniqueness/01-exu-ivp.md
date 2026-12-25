---
title: Il problema di Cauchy per i sistemi
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/01-exu-ivp.md
source_hash: "8d4bca7e"
translator: agent
reviewed_by: ""
---

N1 e N3 hanno dimostrato il teorema di Picard e Lindelöf in due forme. N1 lo ha dimostrato per una singola equazione su un intervallo breve (@thm:picard-lindelof), e N3 per un sistema su un rettangolo dove il membro di destra è limitato e lipschitziano (@thm:cmap-picard-local). Entrambe le forme richiedono i dati su un rettangolo attorno al punto iniziale. Le equazioni di questo libro sono definite su insiemi diversi: il pendolo su tutto $\mathbb{R}^2$, un modello di popolazione su un quadrante, un'equazione con una radice quadrata su un semipiano. Questa sezione fissa le ipotesi per l'intero capitolo.

## Sistemi su un insieme aperto

Sia $U$ un insieme aperto di $\mathbb{R} \times \mathbb{R}^n$, e sia $\mathbf{f} \colon U \to \mathbb{R}^n$ continua. Studiamo il sistema
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}) . $$ {#eq:exu-system}
Una soluzione è un'applicazione differenziabile $\mathbf{x} \colon J \to \mathbb{R}^n$ su un intervallo $J$ con più di un punto, tale che $(t, \mathbf{x}(t)) \in U$ e $\mathbf{x}'(t) = \mathbf{f}(t, \mathbf{x}(t))$ per ogni $t \in J$. In un estremo di $J$ che appartiene a $J$ la derivata è unilaterale. L'insieme dei punti $(t, \mathbf{x}(t))$ è il grafico della soluzione, ed è contenuto in $U$. Per un punto $(t_0, \mathbf{x}_0) \in U$, il problema di Cauchy chiede una soluzione con $t_0 \in J$ e
$$ \mathbf{x}(t_0) = \mathbf{x}_0 . $$ {#eq:exu-initial}
Una soluzione è continua, quindi $t \mapsto \mathbf{f}(t, \mathbf{x}(t))$ è continua, e così pure $\mathbf{x}'$. Ogni soluzione è di classe $C^1$.

Dotiamo $\mathbb{R}^n$ di una norma $\lVert \cdot \rVert$. Tutte le norme su $\mathbb{R}^n$ sono equivalenti (@prop:nsp-norms-equivalent), quindi ogni enunciato del capitolo che usa una norma vale per tutte le norme, con costanti diverse. N3 ha usato la norma del massimo, e nel piano la norma euclidea è spesso più naturale. L'integrale di un'applicazione continua $\mathbf{v} \colon [a, b] \to \mathbb{R}^n$ è il vettore degli integrali delle sue componenti, e $\lVert \int_a^b \mathbf{v} \rVert \le \int_a^b \lVert \mathbf{v} \rVert$ per ogni norma, poiché la disuguaglianza vale per le somme di Riemann e passa al limite.

Come in N1 e N3, il sistema è equivalente a un'equazione integrale. Sia $\mathbf{x} \colon J \to \mathbb{R}^n$ continua con grafico in $U$, e sia $t_0 \in J$. Allora $\mathbf{x}$ risolve @eq:exu-system e l'@eq:exu-initial esattamente quando
$$ \mathbf{x}(t) = \mathbf{x}_0 + \int_{t_0}^{t} \mathbf{f}(s, \mathbf{x}(s)) \, ds \qquad (t \in J) . $$ {#eq:exu-integral}
Questo è il @lem:ode-integral-equation per ogni componente. La forma integrale è quella che usiamo nelle dimostrazioni: richiede solo la continuità, e trasforma stime su $\mathbf{f}$ in stime su $\mathbf{x}$.

Un'equazione di ordine $n$ è un sistema della forma @eq:exu-system, come nel Capitolo 2. Per il pendolo $\theta'' = -\sin \theta$, le coordinate $x_1 = \theta$ e $x_2 = \theta'$ danno
$$ x_1' = x_2 , \qquad x_2' = -\sin x_1 , $$ {#eq:exu-pendulum}
con $U = \mathbb{R} \times \mathbb{R}^2$. Il membro di destra non dipende da $t$. Sistemi di questo tipo sono autonomi, come nel Capitolo 1, e la @sec:exu-flow li studia.

## Condizioni di Lipschitz

N3 chiedeva una condizione di Lipschitz in $\mathbf{x}$ sull'intera striscia $[a, b] \times \mathbb{R}^n$ (@eq:cmap-lipschitz), oppure su un rettangolo. Pochi sistemi non lineari soddisfano la prima, e la seconda dipende dal rettangolo. La condizione naturale è locale.

::: definition def:exu-locally-lipschitz (Lipschitz locale)
L'applicazione $\mathbf{f} \colon U \to \mathbb{R}^n$ è **localmente lipschitziana** in $\mathbf{x}$ se ogni punto di $U$ ha un intorno $V \subseteq U$ e un numero $L \ge 0$ tali che
$$ \lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le L \, \lVert \mathbf{x} - \mathbf{y} \rVert \qquad \text{for all } (t, \mathbf{x}), (t, \mathbf{y}) \in V . $$
:::

::: lean def:exu-locally-lipschitz
:::

La costante $L$ può variare da punto a punto. La funzione $f(t, x) = x^2$ su $\mathbb{R}^2$ è localmente lipschitziana, poiché $|x^2 - y^2| = |x + y| \, |x - y| \le 2R |x - y|$ per $|x|, |y| \le R$. Non soddisfa una condizione di Lipschitz su alcuna striscia $[a, b] \times \mathbb{R}$. La funzione $f(t, x) = |x|^{2/3}$ non è localmente lipschitziana: vicino a un punto $(t, 0)$ il rapporto $|x|^{2/3}/|x| = |x|^{-1/3}$ non è limitato. La @sec:exu-peano mostra che cosa accade per questa funzione.

La condizione vale per tutti i membri di destra lisci. Per un'applicazione $\mathbf{f}$ su $U$, indichiamo con $D_{\mathbf{x}}\mathbf{f}(t, \mathbf{x})$ la matrice $n \times n$ delle derivate parziali $\partial f_i/\partial x_j$ in $(t, \mathbf{x})$.

::: proposition prop:exu-c1-lipschitz (I campi lisci sono localmente lipschitziani)
Supponiamo che le derivate parziali $\partial f_i / \partial x_j$ esistano e siano continue su $U$. Allora $\mathbf{f}$ è localmente lipschitziana in $\mathbf{x}$.
:::

::: proof
Sia $(t_0, \mathbf{x}_0) \in U$. Poiché $U$ è aperto, esistono $a, r > 0$ tali che l'insieme $V = [t_0 - a, t_0 + a] \times \bar B$ sia contenuto in $U$, dove $\bar B$ è la palla chiusa di raggio $r$ centrata in $\mathbf{x}_0$. L'insieme $V$ è chiuso e limitato, quindi è compatto (@thm:cpt-heine-borel). La funzione $(t, \mathbf{x}) \mapsto \lVert D_{\mathbf{x}}\mathbf{f}(t, \mathbf{x}) \rVert$ è continua, quindi ammette un massimo $L$ su $V$ (@thm:mcont-extreme-value). Fissiamo $t$ con $|t - t_0| \le a$. L'applicazione $\mathbf{x} \mapsto \mathbf{f}(t, \mathbf{x})$ è differenziabile in un intorno della palla $\bar B$, poiché le sue derivate parziali sono continue, e la palla è convessa. Per il @cor:chain-convex-lipschitz, applicata alla palla aperta di raggio $r$ e poi estesa alla sua chiusura per continuità, si ha $\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ per $\mathbf{x}, \mathbf{y} \in \bar B$. L'interno di $V$ è un intorno di $(t_0, \mathbf{x}_0)$ con questa costante.
:::

::: lean prop:exu-c1-lipschitz
:::

Il pendolo @eq:exu-pendulum ha $D_{\mathbf{x}}\mathbf{f} = \begin{bmatrix} 0 & 1 \\ -\cos x_1 & 0 \end{bmatrix}$, con norma operatore al massimo $1$ rispetto alla norma euclidea. La maggiorazione vale su tutto $\mathbb{R}^2$, che è convesso, quindi il pendolo soddisfa una condizione di Lipschitz con $L = 1$ su tutto il piano. Un sistema lineare $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ con coefficienti continui ha $D_{\mathbf{x}}\mathbf{f} = A(t)$, quindi soddisfa una condizione di Lipschitz su ogni striscia $[a, b] \times \mathbb{R}^n$.

Un intorno è un oggetto locale. Le dimostrazioni delle sezioni successive hanno bisogno di una costante su insiemi più grandi: sul rettangolo del teorema locale, e su un insieme compatto che una soluzione potrebbe abbandonare.

::: lemma lem:exu-compact-lipschitz (Una costante su ogni insieme compatto)
Sia $\mathbf{f}$ continua e localmente lipschitziana in $\mathbf{x}$ su $U$, e sia $K \subseteq U$ compatto. Allora esiste un numero $L$ tale che $\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ per ogni $(t, \mathbf{x}), (t, \mathbf{y}) \in K$.
:::

::: proof
Supponiamo che non esista un tale $L$. Allora per ogni $k$ esistono punti $(t_k, \mathbf{x}_k)$ e $(t_k, \mathbf{y}_k)$ di $K$ tali che
$$ \lVert \mathbf{f}(t_k, \mathbf{x}_k) - \mathbf{f}(t_k, \mathbf{y}_k) \rVert > k \lVert \mathbf{x}_k - \mathbf{y}_k \rVert . $$
L'applicazione continua $\lVert \mathbf{f} \rVert$ ammette un massimo $M$ su $K$, quindi il membro di sinistra è al massimo $2M$, e $\lVert \mathbf{x}_k - \mathbf{y}_k \rVert < 2M/k$. Poiché $K$ è compatto, una sottosuccessione di $(t_k, \mathbf{x}_k)$ converge a un punto $(t^*, \mathbf{x}^*) \in K$ (@thm:cpt-sequential-equivalence). Lungo questa sottosuccessione $(t_k, \mathbf{y}_k)$ converge allo stesso punto. Siano $V$ e $L_V$ un intorno e una costante per $(t^*, \mathbf{x}^*)$ come nella @def:exu-locally-lipschitz. Per $k$ abbastanza grande nella sottosuccessione entrambi i punti appartengono a $V$, e allora il membro di sinistra è al massimo $L_V \lVert \mathbf{x}_k - \mathbf{y}_k \rVert$. Ciò contraddice la disuguaglianza per $k > L_V$.
:::

Le due condizioni differiscono solo per il luogo in cui vive la costante. Ogni applicazione localmente lipschitziana soddisfa una condizione di Lipschitz su ogni insieme compatto di $U$, e viceversa una condizione di Lipschitz su un intorno di ogni punto è la definizione stessa. Un'applicazione come $|x|$ è localmente lipschitziana ma non differenziabile in $0$, quindi la @prop:exu-c1-lipschitz fornisce una condizione sufficiente, non necessaria.

::: check chk:exu-ivp
1. Scrivi l'equazione $y'' = t y - (y')^3$ come sistema della forma @eq:exu-system, e calcola $D_{\mathbf{x}}\mathbf{f}$.
2. La funzione $f(t, x) = t\sqrt{|x|}$ è localmente lipschitziana in $x$ su $\mathbb{R}^2$? Lo è sull'insieme $x > 0$?
3. Trova una costante di Lipschitz per $f(t, x) = \sin(tx)$ sulla striscia $[-2, 2] \times \mathbb{R}$.
:::
