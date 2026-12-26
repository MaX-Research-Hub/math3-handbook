---
title: Operatori nilpotenti
source: content/A2-advanced-linear-algebra/06-jordan-form/03-jor-nilpotent.md
source_hash: "05209850"
translator: agent
reviewed_by: ""
---

Su ogni autospazio generalizzato $G_\lambda$, l'operatore $T - \lambda$ è nilpotente. Quindi la forma di Jordan si riduce a una domanda: che aspetto ha un operatore nilpotente in una buona base? In questa sezione $N$ è un operatore nilpotente su $V$, con $\dim V = n$. I suoi ranghi sono $r_k = \operatorname{rank} N^k$, con $r_0 = n$.

::: definition def:jor-chain (Catena di Jordan)
Sia $u \neq 0$, e sia $k \geq 1$ il più piccolo esponente con $N^k u = 0$. La lista
$$ N^{k-1} u, \; N^{k-2} u, \; \dots, \; N u, \; u $$
è la **catena di Jordan** di $N$ generata da $u$, o semplicemente la catena di $u$. La sua lunghezza è $k$. Il primo vettore $N^{k-1} u$ è un autovettore di $N$ relativo all'autovalore $0$. Una **base a catene** di $V$ rispetto a $N$ è una base che è unione di catene disgiunte.
:::

::: lean def:jor-chain
:::

L'operatore $N$ sposta ogni vettore di una catena di una posizione verso sinistra, e manda il primo vettore a $0$. Quindi in una base a catene, la matrice di $N$ è a blocchi diagonali, con un blocco per ogni catena. Il blocco di una catena di lunghezza $k$ è la matrice $k \times k$ con uni subito sopra la diagonale e zeri altrove. La sua colonna $j$ è $e_{j-1}$, poiché $N$ manda il $j$-esimo vettore della catena nel $(j-1)$-esimo. Queste sono le matrici della @fig:jor-opening.

::: example ex:jor-chains (Una base a catene)
Prendiamo $N = A - 2I$ dell'@ex:jor-four. Il vettore $e_1$ genera la catena
$$ N^2 e_1 = (1, 0, 1, 2), \qquad N e_1 = (0, -1, 0, -1), \qquad e_1, $$
di lunghezza $3$, poiché $N^3 = 0$. L'autovettore $N^2 e_1$ appartiene al piano $\ker N$, generato da $(1, 0, 1, 0)$ ed $e_4$. Il vettore $e_4$ è anch'esso in $\ker N$, e non è un multiplo di $N^2 e_1$. Quindi $e_4$ genera una catena di lunghezza $1$. I quattro vettori formano una base a catene. Con $S = [\, N^2 e_1 \mid N e_1 \mid e_1 \mid e_4 \,]$,
$$ S^{-1} N S = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}. $$
La @fig:jor-chain-basis disegna le due catene.
:::

::: figure fig:jor-chain-basis {fig=a2-jor-chain-basis width=0.85}
La base a catene dell'@ex:jor-chains. Ogni freccia rappresenta un passo di $N = A - 2I$. La catena di $e_1$ ha lunghezza $3$ e la catena di $e_4$ ha lunghezza $1$. Entrambe le catene terminano in $\ker N$, e le ultime frecce vanno a $0$.
:::

::: lemma lem:jor-chain-independent (Una catena è indipendente) {lean="none: this library proves it only inside the chain basis theorem, and it has not stated it alone yet"}
I vettori di una catena sono linearmente indipendenti.
:::

::: proof
Sia $\sum_{j=0}^{k-1} a_j N^j u = 0$, e supponiamo che qualche $a_j$ sia diverso da $0$. Sia $i$ il più piccolo con $a_i \neq 0$. Applichiamo $N^{k-1-i}$. Ogni termine con $j > i$ diventa $a_j N^{k-1-i+j} u = 0$, poiché $k - 1 - i + j \geq k$. Ciò che resta è $a_i N^{k-1} u = 0$. Ma $N^{k-1} u \neq 0$, quindi $a_i = 0$, una contraddizione.
:::

Una catena non riempie sempre $V$, come mostra l'@ex:jor-chains. Il teorema seguente dice che un certo insieme di catene lo fa sempre.

::: theorem thm:jor-nilpotent-structure (Esistenza di basi a catene)
Ogni operatore nilpotente $N$ su uno spazio a dimensione finita $V \neq \{0\}$ ammette una base a catene.
:::

::: proof
Procediamo per induzione su $n = \dim V$. Se $N = 0$, allora ogni base è una base a catene, con catene di lunghezza $1$. Questo copre il caso $n = 1$. Sia $N \neq 0$. Un operatore nilpotente non è iniettivo, quindi $W = N(V)$ ha dimensione minore di $n$. È invariante rispetto a $N$, e $N|_W$ è nilpotente. Se $W = \{0\}$ allora $N = 0$, quindi $W \neq \{0\}$, e per induzione $W$ ha una base a catene con catene di lunghezza $k_1, \dots, k_s$, generate da $w_1, \dots, w_s$.

Ogni $w_i$ appartiene a $N(V)$, quindi $w_i = N u_i$ per un certo $u_i$. La catena di $u_i$ è la catena di $w_i$ con $u_i$ aggiunto in fondo, e ha lunghezza $k_i + 1$. Il suo primo vettore $N^{k_i} u_i = N^{k_i - 1} w_i$ appartiene a $\ker N$. Questi $s$ primi vettori sono parte della base di $W$, quindi sono indipendenti. Estendiamoli a una base di $\ker N$ con vettori $z_1, \dots, z_t$, ciascuno una catena di lunghezza $1$.

Affermiamo che le catene allungate e gli $z_l$ formano una base di $V$. Il loro numero è
$$ \sum_{i=1}^{s} (k_i + 1) + t = \dim W + (s + t) = \dim N(V) + \dim \ker N = n, $$
per il teorema del rango. Quindi basta mostrare che sono indipendenti. Sia
$$ \sum_{i=1}^{s} \sum_{j=0}^{k_i} a_{ij} N^j u_i + \sum_{l=1}^{t} c_l z_l = 0. $$
Applichiamo $N$. I termini con $j = k_i$ e gli $z_l$ vanno a $0$, e ciò che resta è $\sum_i \sum_{j < k_i} a_{ij} N^j w_i = 0$. Questi sono i vettori della base a catene di $W$, quindi $a_{ij} = 0$ per $j < k_i$. Ciò che resta è $\sum_i a_{i k_i} N^{k_i} u_i + \sum_l c_l z_l = 0$, una combinazione di una base di $\ker N$. Quindi tutti i coefficienti sono $0$.
:::

::: lean thm:jor-nilpotent-structure
:::

La dimostrazione è un algoritmo, ma esiste un modo più rapido di conoscere le lunghezze delle catene, senza alcuna base. Scrivi le catene come colonne di punti, affiancate, partendo da quella più lunga. Metti il primo vettore di ogni catena, l'autovettore, nella riga superiore. Allora $N$ sposta ogni punto di una riga verso l'alto, e manda i punti della riga superiore a $0$.

::: definition def:jor-dot-diagram (Diagramma a punti) {lean="none: the dot diagram is a picture of the lengths of the chains, and this library gives these lengths as numbers, not as a diagram"}
Sia $N$ un operatore con una base a catene formata da catene di lunghezza $k_1 \geq k_2 \geq \dots \geq k_s$. Il **diagramma a punti** della base a catene ha $s$ colonne di punti, allineate in alto, con $k_i$ punti nella colonna $i$.
:::

Le colonne del diagramma a punti danno le lunghezze $k_1 \geq \dots \geq k_s$, una [partizione]{.idx} di $n$. Le righe danno una seconda partizione di $n$, la partizione coniugata: la riga $j$ contiene un punto per ogni catena di lunghezza almeno $j$. La prossima proposizione ricava le righe dai ranghi.

::: proposition prop:jor-dot-rows (Le righe del diagramma a punti) {lean="none: the statement uses the rows of the dot diagram as sets of vectors, which this library does not have"}
Sia $N$ nilpotente, con ranghi $r_k = \operatorname{rank} N^k$. Nel diagramma a punti di ogni base a catene di $N$:

1. i punti nelle righe da $1$ a $k$ formano una base di $\ker N^k$;
2. la riga $k$ ha $r_{k-1} - r_k$ punti;
3. il numero di catene di lunghezza esattamente $k$ è $r_{k-1} - 2 r_k + r_{k+1}$.
:::

::: proof
L'operatore $N^k$ sposta ogni punto di $k$ righe verso l'alto, e manda a $0$ un punto quando lo farebbe uscire dalla riga superiore. Quindi $N^k$ manda a $0$ i punti nelle righe da $1$ a $k$, e manda gli altri punti in punti distinti del diagramma. Le immagini dei punti sotto la riga $k$ sono vettori distinti della base, quindi sono indipendenti, e il rango di $N^k$ è il numero di punti sotto la riga $k$. Quindi i punti nelle righe da $1$ a $k$ sono in numero $n - r_k = \dim \ker N^k$, e appartengono a $\ker N^k$. Questo dimostra la parte 1. La riga $k$ ha $(n - r_k) - (n - r_{k-1}) = r_{k-1} - r_k$ punti, che è la parte 2. Una catena ha lunghezza esattamente $k$ quando ha un punto nella riga $k$ e nessuno nella riga $k + 1$, il che dà la parte 3.
:::

Quindi il diagramma a punti non dipende dalla base a catene: ogni base a catene di $N$ ha lo stesso numero di catene di ogni lunghezza. La @fig:jor-dot-diagram disegna un operatore nilpotente su uno spazio di dimensione $7$ con catene di lunghezza $4$, $2$ e $1$.

::: figure fig:jor-dot-diagram {fig=a2-jor-dot-diagram width=0.8}
Il diagramma a punti di un operatore nilpotente $N$ con catene di lunghezza $4$, $2$ e $1$, quindi $n = 7$. I ranghi sono $r_0, \dots, r_4 = 7, 4, 2, 1, 0$. La riga $k$ ha $r_{k-1} - r_k$ punti: $3, 2, 1, 1$. Le colonne danno la partizione $4 + 2 + 1$ e le righe danno la partizione coniugata $3 + 2 + 1 + 1$.
:::

Per $N = A - 2I$ dell'@ex:jor-four, i ranghi $4, 2, 1, 0$ danno righe con $2$, $1$ e $1$ punti. Il diagramma ha una colonna di $3$ punti e una colonna di $1$, come nell'@ex:jor-chains. La lunghezza della catena più lunga è il numero di righe, il più piccolo $k$ con $N^k = 0$. Quindi $m_N = x^{k_1}$. Il numero di catene è la lunghezza della riga superiore, $\dim \ker N$.

::: check chk:jor-nilpotent
Una matrice nilpotente $N$ di dimensione $6 \times 6$ ha $\operatorname{rank} N = 3$, $\operatorname{rank} N^2 = 1$ e $N^3 = 0$. Disegna il suo diagramma a punti e indica le lunghezze delle sue catene.
:::
