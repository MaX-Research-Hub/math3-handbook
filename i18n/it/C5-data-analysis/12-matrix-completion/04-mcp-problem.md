---
title: Il problema del completamento
source: content/C5-data-analysis/12-matrix-completion/04-mcp-problem.md
source_hash: "68c7bb5b"
translator: agent
reviewed_by: ""
---

Questa sezione enuncia il problema, mostra che il rango basso non basta e stabilisce quando la norma nucleare trova esattamente gli elementi nascosti.

## Campionamento

::: definition def:mcp-sampling (Operatore di campionamento)
Sia $\Omega \subseteq \{1, \dots, m\} \times \{1, \dots, n\}$ un insieme di posizioni. L'**operatore di campionamento** $P_\Omega$ conserva gli elementi in $\Omega$ e pone gli altri a zero: $P_\Omega(A)_{ij} = A_{ij}$ per $(i, j) \in \Omega$ e $0$ altrimenti. Il suo complemento è $P_{\Omega^\perp} = I - P_\Omega$. Nel modello di Bernoulli ogni posizione appartiene a $\Omega$ in modo indipendente con probabilità $q$.
:::

::: lean def:mcp-sampling
:::

$P_\Omega$ è la proiezione ortogonale di $\mathbb{R}^{m \times n}$ sulle matrici che si annullano fuori da $\Omega$: $P_\Omega^2 = P_\Omega$ e $\langle P_\Omega(A), B \rangle = \langle A, P_\Omega(B) \rangle$. Le maschere della @sec:mcp-opening seguono il modello di Bernoulli con $q = f$.

Dato $P_\Omega(M)$ per una $M$ ignota di rango basso, il problema naturale consiste nel trovare la matrice di rango minimo che coincide con i campioni. Il rango non è convesso e in generale questo problema è difficile. La sua versione convessa rilassata è
$$ \text{minimizza } \lVert Z \rVert_* \quad \text{con il vincolo} \quad P_\Omega(Z) = P_\Omega(M) . $$ {#eq:mcp-nuclear-min}

## Matrici che non si possono completare

::: proposition prop:mcp-unrecoverable (Matrici irrecuperabili)
Supponi che $\Omega$ segua il modello di Bernoulli con $q < 1$ in $\mathbb{R}^{m \times n}$.

1. Per $M = e_1 e_1^{\mathsf T}$, con probabilità $1 - q$ si ha $P_\Omega(M) = P_\Omega(0)$. In questo caso nessuna regola che associa ai campioni una matrice restituisce sia $M$ per $M$ sia $0$ per $0$.
2. Se $\Omega$ non ha alcuna posizione nella riga $i$ e la riga $i$ di $M$ non è nulla, la matrice $M'$ che raddoppia la riga $i$ di $M$ soddisfa $M' \ne M$, $\operatorname{rank} M' = \operatorname{rank} M$ e $P_\Omega(M') = P_\Omega(M)$. La riga $i$ è vuota con probabilità $(1 - q)^n$.
:::

::: lean prop:mcp-unrecoverable
:::

La dimostrazione è nell'@exr:mcp-unrecoverable. La parte 1 afferma che una matrice la cui massa è concentrata in pochi elementi richiede quasi tutti gli elementi. La parte 2 afferma che ogni riga e ogni colonna devono contenere un campione. Per la disuguaglianza di Boole, tutte le $m$ righe ne contengono una con probabilità almeno $1 - m (1 - q)^n \ge 1 - m e^{-q n}$, e questo richiede $q n$ dell'ordine di $\log m$. Quindi servono circa $n \log n$ campioni anche per il rango uno, come nel problema del collezionista di figurine.

La @fig:mcp-coherent mostra entrambi i tipi di matrice di rango uno sulla maschera $10 \times 10$ del seme 12 con $f = \frac12$. Osserva 47 elementi, ma non l'elemento $(1, 1)$. La matrice $e_1 e_1^{\mathsf T}$ sembra la matrice nulla. La matrice $x y^{\mathsf T}$ con elementi $\pm 1$ ha un campione in ogni riga e ogni colonna. I suoi campioni fissano i prodotti $x_i y_j$, e lungo una catena di campioni fissano ogni segno di $x$ e $y$ a meno di un segno comune, che non modifica $x y^{\mathsf T}$.

::: figure fig:mcp-coherent {fig=c5-mcp-coherent width=0.9}
Due matrici $10 \times 10$ di rango uno, con punti sui 47 elementi osservati. (a) $e_1 e_1^{\mathsf T}$, il cui unico elemento non nullo è nascosto. (b) $x y^{\mathsf T}$ con elementi $+1$ (blu) e $-1$ (arancione), segni generati con il seme 7.
:::

## Incoerenza

La differenza tra le due matrici sta in quanto i loro spazi delle righe e delle colonne sono lontani dai vettori della base canonica.

::: definition def:mcp-incoherence (Coerenza)
Sia $\mathcal{U}$ un sottospazio di $\mathbb{R}^n$ di dimensione $r \ge 1$, con proiezione ortogonale $P_{\mathcal U}$. La sua coerenza è
$$ \mu(\mathcal{U}) = \frac{n}{r} \max_{1 \le i \le n} \lVert P_{\mathcal U} e_i \rVert^2 . $$
Soddisfa $1 \le \mu(\mathcal{U}) \le n / r$. Un sottospazio con coerenza piccola è **incoerente**, e una coerenza piccola degli spazi delle righe e delle colonne di una matrice è chiamata **incoerenza**.
:::

::: lean def:mcp-incoherence
:::

Le disuguaglianze valgono perché $\sum_i \lVert P_{\mathcal U} e_i \rVert^2 = \operatorname{tr} P_{\mathcal U} = r$, quindi il termine più grande è almeno $r / n$, e $\lVert P_{\mathcal U} e_i \rVert \le 1$. Lo spazio generato da $e_1$ ha la coerenza massima $n$. Lo spazio generato da $(1, \dots, 1)$, che contiene le colonne di $x y^{\mathsf T}$, ha la coerenza minima 1.

## Teorema di ricostruzione

Il teorema seguente è la forma data da Recht del risultato di Candès e Recht. Lo enunciamo senza dimostrazione. In esso $M$ ha la SVD compatta $U \Sigma V^{\mathsf T}$ e $\lVert A \rVert_\infty$ è il massimo di $|A_{ij}|$.

::: theorem thm:mcp-recovery (Ricostruzione esatta) {lean="none: the proof uses the noncommutative Bernstein inequality and the golfing scheme, and Mathlib has no concentration inequalities for random matrices"}
Sia $M \in \mathbb{R}^{n_1 \times n_2}$ di rango $r$, con $n_1 \le n_2$. Supponi che il suo spazio delle colonne e il suo spazio delle righe abbiano coerenza al più $\mu_0$, e che $\lVert U V^{\mathsf T} \rVert_\infty \le \mu_1 \sqrt{r / (n_1 n_2)}$. Sia $\Omega$ un insieme di $m$ posizioni scelte uniformemente a caso. Se, per un certo $\beta > 1$,
$$ m \ge 32 \max(\mu_1^2, \mu_0) \, r (n_1 + n_2) \, \beta \log^2 (2 n_2) , $$
allora $M$ è l'unica soluzione dell'@eq:mcp-nuclear-min con probabilità almeno $1 - 6 \log(n_2) (n_1 + n_2)^{2 - 2\beta} - n_2^{2 - 2\sqrt\beta}$ [@recht2011].
:::

Il numero di campioni è $r (n_1 + n_2)$, l'ordine dei gradi di libertà, moltiplicato per $\log^2 n_2$ e per le coerenze. La parte 2 della @prop:mcp-unrecoverable mostra che un fattore $\log n_2$ non si può eliminare. Candès e Tao hanno dimostrato che per $n_1 = n_2 = n$ sono necessari dell'ordine di $\mu_0 n r \log n$ campioni, quindi il teorema è vicino al miglior risultato possibile [@candes2010]. Il teorema sceglie $m$ posizioni in modo uniforme, mentre le nostre maschere conservano ogni posizione in modo indipendente con probabilità $q$. Se $q$ è leggermente superiore a $m / (n_1 n_2)$, per esempio $q n_1 n_2 \ge 2 m$, le maschere contengono almeno $m$ posizioni con alta probabilità. Allora il teorema vale per esse con una probabilità leggermente minore [@candes2010].

La @fig:mcp-phase verifica il teorema su matrici simulate $30 \times 30$ $A B^{\mathsf T}$ di rango $r$, con $A$ e $B$ a elementi normali standard estratti con il seme $1000 r + t$ e maschere del seme $2000 r + t$, per i tentativi $t = 0, \dots, 4$. Il metodo soft-impute della @sec:mcp-soft-impute con una piccola penalità finale approssima l'@eq:mcp-nuclear-min. Una matrice di rango 1 è ricostruita in tutti e cinque i tentativi da $f = 0.5$. Una matrice di rango 6 è ricostruita in tutti e cinque solo con $f = 0.9$. Il confine sta a destra della curva dei gradi di libertà, come dice il teorema.

::: figure fig:mcp-phase {fig=c5-mcp-phase width=0.95}
Ricostruzione simulata di matrici $30 \times 30$ di rango $r$ alla frazione osservata $f$: il numero di tentativi su cinque con errore relativo inferiore a $10^{-3}$. La curva tratteggiata è $r (2n - r) / n^2$, la frazione dei gradi di libertà.
:::

::: check chk:mcp-problem
1. Trova la coerenza dello spazio generato da $e_1 + e_2$ in $\mathbb{R}^4$.
2. Una maschera $100 \times 100$ ha $q = 0.05$. Maggiora la probabilità che qualche riga sia vuota.
3. Perché il teorema richiede una condizione sia sullo spazio delle righe sia su quello delle colonne?
:::
