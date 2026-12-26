---
title: Sottospazi come prodotti esterni e coordinate di Plücker
source: content/A2-advanced-linear-algebra/12-exterior-algebra/05-wedge-plucker.md
source_hash: "d6854838"
translator: agent
reviewed_by: ""
---

Un piano passante per 0 in $\mathbb{R}^3$ ha molte basi, e ogni base $u, v$ determina un prodotto esterno $u \wedge v$. Questi prodotti esterni differiscono solo per un fattore. Quindi il piano determina una retta in $\Lambda^2 \mathbb{R}^3$, e si può lavorare con quella retta al posto del piano. Questa sezione fa lo stesso per i sottospazi di dimensione qualsiasi.

::: proposition prop:wedge-subspace (Un sottospazio determina un prodotto esterno a meno di un fattore) {lean="none: the proof needs the wedge of k vectors under a change of basis by the matrix C, and it is long"}
Sia $U$ un sottospazio di $V$ con una base $u_1, \dots, u_k$.

1. Se $u_1', \dots, u_k'$ è un'altra base di $U$, con $u_j' = \sum_i c_{ij} u_i$, allora $u_1' \wedge \dots \wedge u_k' = \det C \; u_1 \wedge \dots \wedge u_k$, e $\det C \ne 0$.
2. Se $v_1, \dots, v_k$ sono vettori di $V$ tali che $v_1 \wedge \dots \wedge v_k = c \; u_1 \wedge \dots \wedge u_k$ per un numero $c \ne 0$, allora $v_1, \dots, v_k$ è una base di $U$.
:::

::: proof
Per la parte 1, si sviluppa $u_1' \wedge \dots \wedge u_k'$ per linearità in ogni fattore, come nella dimostrazione della @prop:wedge-top-forms. Si ottiene $\det C \; u_1 \wedge \dots \wedge u_k$, e $C$ è invertibile. Per la parte 2, i $v_j$ sono linearmente indipendenti per il @thm:wedge-independence, e per il @cor:wedge-span un vettore $v$ appartiene al sottospazio generato da loro se e solo se $v \wedge u_1 \wedge \dots \wedge u_k = 0$, cioè se e solo se $v \in U$.
:::

Quando $\det C = 1$ i due prodotti esterni sono uguali, come per le due basi nella @fig:wedge-same-plane. I parallelogrammi hanno forme diverse, ma lo stesso piano, la stessa area e lo stesso verso di rotazione.

::: figure fig:wedge-same-plane {fig=a2-wedge-same-plane width=0.55}
Il piano generato da $u = (1.2, 0, 0.3)$ e $v = (0, 1, 0.5)$ in $\mathbb{R}^3$. La seconda base è $u' = c\,(u + 0.8 v)$ e $v' = c\,(-0.5 u + 0.7 v)$ con $c = 1/\sqrt{1.1}$, quindi la matrice del cambio di base ha determinante 1. Il parallelogramma su $u$ e $v$, colorato, e quello su $u'$ e $v'$, tratteggiato, hanno lo stesso prodotto esterno.
:::

::: definition def:wedge-decomposable ($k$-vettori decomponibili e coordinate di Plücker)
Un $k$-vettore $\omega \in \Lambda^k V$ è **decomponibile** se $\omega = v_1 \wedge \dots \wedge v_k$ per certi vettori $v_1, \dots, v_k \in V$. Sia $U$ un sottospazio di $F^n$ di dimensione $k$, e sia $A$ la matrice $n \times k$ le cui colonne sono una base di $U$. I numeri $p_S = \det(A_S)$, per i sottoinsiemi $S$ di $\{1, \dots, n\}$ con $k$ elementi, sono le **coordinate di Plücker** di $U$.
:::

::: lean def:wedge-decomposable
:::

Per l'@eq:wedge-coords le coordinate di Plücker sono i coefficienti del prodotto esterno della base, e per la @prop:wedge-subspace un'altra base moltiplica tutti questi coefficienti per un numero non nullo. Quindi le coordinate di Plücker di $U$ sono determinate a meno di un fattore comune, e non sono tutte nulle. Per $k = 1$ sono le coordinate di un vettore che genera la retta $U$.

L'insieme delle rette per 0 in uno spazio $W$ è lo spazio proiettivo $\mathbb{P}(W)$. Un vettore non nullo di $W$ determina la retta che genera, e due vettori determinano la stessa retta esattamente quando sono proporzionali. Scriviamo $\mathrm{Gr}(k, V)$ per l'insieme dei sottospazi di dimensione $k$ di $V$, la Grassmanniana. La @prop:wedge-subspace afferma che l'applicazione
$$ \mathrm{Gr}(k, V) \to \mathbb{P}(\Lambda^k V), \qquad U \mapsto \text{la retta per } u_1 \wedge \dots \wedge u_k , $$
è ben definita e iniettiva. La sua immagine è l'insieme delle rette dei $k$-vettori decomponibili non nulli. Per $k = 2$ esiste un criterio di decomponibilità tramite equazioni di secondo grado.

::: theorem thm:wedge-decomposable (Relazioni di Plücker) {lean="none: Mathlib has no Plücker relations"}
Sia $V$ uno spazio con base $e_1, \dots, e_n$ e sia $\omega = \sum_{i < j} p_{ij}\, e_i \wedge e_j$ un 2-vettore. Allora $\omega$ è decomponibile se e solo se
$$ p_{ab}\, p_{cd} - p_{ac}\, p_{bd} + p_{ad}\, p_{bc} = 0 \quad \text{per ogni } a < b < c < d . $$
Se $1 + 1 \ne 0$ in $F$, ciò vale se e solo se $\omega \wedge \omega = 0$.
:::

::: proof
Se $\omega = u \wedge v$, allora $p_{ij} = u_i v_j - u_j v_i$. Sviluppiamo i tre prodotti: i dodici termini $\pm u_x v_y u_z v_w$ si annullano a coppie. Viceversa, supponiamo valide le relazioni e $\omega \ne 0$. Scegliamo $a < b$ con $p_{ab} \ne 0$, e riscaliamo $\omega$ in modo che $p_{ab} = 1$. Allora le relazioni danno $\omega = u \wedge v$ con
$$ u = \sum_{j} p_{aj}\, e_j , \qquad v = \sum_{j} p_{bj}\, e_j , $$
dove $p_{ji} = -p_{ij}$ e $p_{ii} = 0$. Infine, il coefficiente di $e_a \wedge e_b \wedge e_c \wedge e_d$ in $\omega \wedge \omega$ è il doppio del membro di sinistra della relazione. L'@exr:wedge-plucker-proof chiede i dettagli.
:::

Quindi i piani passanti per 0 di $F^n$ sono i punti di $\mathbb{P}(\Lambda^2 F^n)$ che soddisfano un sistema di equazioni di secondo grado. Per $k > 2$ esistono relazioni quadratiche con più termini [@harris1992, Lezione 6].

::: example ex:wedge-klein (Piani in $F^4$)
Per $n = 4$ c'è un solo insieme $\{1, 2, 3, 4\}$ di quattro indici, quindi c'è una sola relazione:
$$ p_{12}\, p_{34} - p_{13}\, p_{24} + p_{14}\, p_{23} = 0 . $$
I piani passanti per 0 in $F^4$ sono i punti dello spazio proiettivo 5-dimensionale $\mathbb{P}(\Lambda^2 F^4)$ su questa quadrica, la quadrica di Klein. Prendiamo $u = (1, 0, 1, 2)$ e $v = (0, 1, 3, 1)$. I minori $2 \times 2$ di $[u \; v]$ danno
$$ (p_{12}, p_{13}, p_{14}, p_{23}, p_{24}, p_{34}) = (1, 3, 1, -1, -2, -5) , $$
e $1 \cdot (-5) - 3 \cdot (-2) + 1 \cdot (-1) = 0$. Per $\omega = e_1 \wedge e_2 + e_3 \wedge e_4$ il membro di sinistra è 1, quindi $\omega$ non è decomponibile, come dicevano il @pit:wedge-not-every e il @pit:wedge-square.
:::

I conti sulle dimensioni tornano: un piano in $F^4$ in posizione generale ha una base $(1, 0, a, b)$, $(0, 1, c, d)$, quindi dipende da quattro numeri, e un'equazione in cinque rapporti ne lascia quattro.

In `examples/A2/exterior`, la funzione `Plucker` calcola i minori $k \times k$ della matrice con le colonne date, e `PluckerRelation` valuta la relazione per $n = 4$.

::: check chk:wedge-plucker
1. Trova le coordinate di Plücker del piano in $F^4$ generato da $(1, 1, 0, 0)$ e $(0, 0, 1, 1)$, e verifica la relazione.
2. Quale tra $e_1 \wedge e_2 + e_1 \wedge e_3 + e_1 \wedge e_4$ e $e_1 \wedge e_3 + e_2 \wedge e_4$ è decomponibile? Fattorizzalo.
3. Una base di $U$ viene cambiata da una matrice di determinante 3. Che cosa succede alle coordinate di Plücker di $U$?
:::
