---
title: Varietà di Schubert
source: content/G7-algebraic-varieties/10-grassmannians/06-grsm-schubert.md
source_hash: "65872804"
translator: agent
reviewed_by: ""
---

## Pivot

La riduzione a scalini dà a ogni sottospazio esattamente una matrice in forma a scalini ridotta. Se ordiniamo i sottospazi secondo le posizioni dei pivot, la grassmanniana si spezza in pezzi semplici.

Guarda $\mathrm{Gr}(2, 4)$. I due pivot stanno in due delle quattro colonne, quindi ci sono sei casi (@fig:grsm-cells). In ogni caso gli elementi segnati con un asterisco sono liberi.

::: figure fig:grsm-cells {fig=g7-grsm-cells width=0.95}
Le sei forme a scalini ridotte di $\mathrm{Gr}(2, 4)$ con le colonne $0, 1, 2, 3$, ordinate secondo il numero di elementi liberi. Un segmento va da una forma a una forma che si può ottenere come limite. I punti della cella inferiore stanno allora nella chiusura di quella superiore.
:::

I pivot hanno un significato anche senza matrici. Sia $E_i = \langle e_i, \dots, e_{n - 1} \rangle$ lo spazio dei vettori di $k^n$ i cui primi $i$ elementi sono $0$. Questi sottospazi formano una bandiera
$$ k^n = E_0 \supset E_1 \supset \dots \supset E_{n - 1} \supset E_n = 0 , \qquad \dim E_i = n - i . $$ {#eq:grsm-flag}
Teniamo fissa questa bandiera. Per $W \in \mathrm{Gr}(r, n)$ i numeri $\dim (W \cap E_i)$ scendono da $r$ a $0$. A ogni passo calano di $0$ oppure di $1$. Quindi ci sono esattamente $r$ salti.

::: definition def:grsm-schubert (Cella di Schubert)
Sia $0 < r < n$ e sia $I \subset \{ 0, \dots, n - 1 \}$ un insieme con $r$ elementi. La **cella di Schubert** $C_I$ è l'insieme di tutti i $W \in \mathrm{Gr}(r, n)$ per cui i numeri $i$ tali che $W \cap E_i \ne W \cap E_{i + 1}$ sono gli elementi di $I$. La chiusura $X_I$ di $C_I$ in $\mathrm{Gr}(r, n)$ è una **varietà di Schubert**.
:::

::: lean def:grsm-schubert
:::

::: theorem thm:grsm-cells (Celle della grassmanniana) {lean="none: Mathlib has no reduced echelon form of subspaces and no Grassmannian as a variety, so the cells and their dimensions have no statement there"}
Sia $0 < r < n$ e sia $I = \{ i_1 < \dots < i_r \}$ un sottoinsieme di $\{ 0, \dots, n - 1 \}$.

1. $W \in C_I$ se e solo se i pivot della matrice a scalini ridotta di $W$ stanno nelle colonne $I$. La cella $C_I$ è un sottoinsieme chiuso della carta $G_I$. È isomorfa a $\mathbb{A}^{d(I)}$, dove $d(I)$ è il numero delle coppie $(i, j)$ con $i \in I$, $j \notin I$ e $i < j$.
2. $\mathrm{Gr}(r, n)$ è unione disgiunta delle sue $\binom{n}{r}$ celle di Schubert.
3. Sia $k$ una chiusura algebrica di $\mathbb{F}_q$. Il numero dei punti di $\mathrm{Gr}(r, n)$ con coordinate in $\mathbb{F}_q$ è
$$ \sum_I q^{d(I)} = \prod_{i = 0}^{r - 1} \frac{q^n - q^i}{q^r - q^i} . $$ {#eq:grsm-count}
:::

::: proof
1. Sia $W \in C_I$. Per ogni $l$ scegli un vettore $w_l \in W \cap E_{i_l}$ che non sta in $E_{i_l + 1}$ e normalizzalo in modo che il suo elemento nella colonna $i_l$ sia $1$. Gli elementi di $w_l$ nelle colonne precedenti sono $0$. Quindi la matrice con righe $w_1, \dots, w_r$ è una matrice a scalini con i pivot nelle colonne $I$. Sottrai multipli delle righe inferiori da quelle superiori finché le colonne in $I$ formano la matrice identità. Si ottiene la matrice a scalini ridotta $X$ di $W$.

Viceversa, sia $X$ una matrice a scalini ridotta con i pivot in $I$ e sia $W$ il suo spazio delle righe. In una combinazione delle righe con alcuni coefficienti $\ne 0$, sia $l$ la prima riga con coefficiente $\ne 0$. Allora il primo elemento $\ne 0$ della combinazione sta nella colonna $i_l$. Quindi i salti di $W$ sono gli elementi di $I$.

   Le colonne $I$ di $X$ formano la matrice identità. Quindi $W$ sta nella carta $G_I$ e $X$ è la matrice della @prop:grsm-charts. Nelle coordinate $x_{lj}$ della carta, la cella è data dalle equazioni $x_{lj} = 0$ per $j < i_l$. Questo è un sottospazio lineare di $\mathbb{A}^{r(n - r)}$. Le sue coordinate libere sono gli $x_{lj}$ con $j \notin I$ e $j > i_l$, quindi sono $d(I)$.
2. Ogni $W$ ha un unico insieme di salti.
3. *Che cosa contiamo.* Sia $W$ con coordinate di Plücker in $\mathbb{F}_q$, dopo la moltiplicazione per un fattore comune. In una carta $G_I$ che contiene $W$, gli elementi della matrice $X$ sono $\pm p_J/p_I$ oppure $0$ oppure $1$. Quindi $W$ ha una base in $\mathbb{F}_q^n$. Viceversa, un sottospazio di $\mathbb{F}_q^n$ di dimensione $r$ ha una matrice a scalini ridotta su $\mathbb{F}_q$, e questa matrice dà un punto di $\mathrm{Gr}(r, n)$ con coordinate in $\mathbb{F}_q$. La matrice a scalini ridotta è determinata dal sottospazio. Quindi contiamo i sottospazi di dimensione $r$ di $\mathbb{F}_q^n$.

   *Due conti.* Per la parte 1 ce ne sono $q^{d(I)}$ con i pivot in $I$. Da qui viene la somma. Per il prodotto, conta gli elenchi di $r$ vettori indipendenti in $\mathbb{F}_q^n$. Dopo $i$ vettori, il successivo deve stare fuori da uno spazio con $q^i$ elementi. Quindi ci sono $\prod_{i = 0}^{r - 1} (q^n - q^i)$ elenchi. Ogni sottospazio ha $\prod_{i = 0}^{r - 1} (q^r - q^i)$ elenchi di questo tipo come basi.
:::

::: example ex:grsm-count (Rette nello spazio su un campo finito)
Scrivi $C_{01}$ per $C_{\{ 0, 1 \}}$, e così via. Per $\mathrm{Gr}(2, 4)$ i numeri $d(I)$ sono
$$ d(01) = 4 , \quad d(02) = 3 , \quad d(03) = d(12) = 2 , \quad d(13) = 1 , \quad d(23) = 0 . $$
Quindi il numero delle rette in $\mathbb{P}^3$ su $\mathbb{F}_q$ è
$$ q^4 + q^3 + 2q^2 + q + 1 = (q^2 + 1)(q^2 + q + 1) . $$ {#eq:grsm-lines-count}
La formula del prodotto dà lo stesso risultato: $(q^4 - 1)(q^4 - q)/((q^2 - 1)(q^2 - q)) = (q^2 + 1)(q^3 - 1)/(q - 1)$. Per $q = 2, 3, 4, 5$ si ottengono $35$, $130$, $357$ e $806$ rette (@fig:grsm-count). Il programma in `examples/G7/grassmannian` elenca tutte le coppie di punti per $q = 2$ e $q = 3$, calcola le loro coordinate di Plücker e trova $35$ e $130$ rette distinte.
:::

::: figure fig:grsm-count {fig=g7-grsm-count width=0.85}
Le rette di $\mathbb{P}^3$ su $\mathbb{F}_q$, ordinate secondo le celle di Schubert. Ogni barra mostra le quote delle celle e il numero totale è a destra. La quota della cella aperta cresce con $q$.
:::

## Sei posizioni di una retta

Per le rette di $\mathbb{P}^3$ la bandiera dell'@eq:grsm-flag è formata da un punto su una retta in un piano:
$$ P = [e_3] , \qquad M = \{ x_0 = x_1 = 0 \} , \qquad H = \{ x_0 = 0 \} , \qquad P \in M \subset H . $$
La cella di una retta $L$ dice in che posizione è $L$ rispetto a questa bandiera. Per esempio, $L \in C_{12}$ significa che $L$ è contenuta in $H = \mathbb{P}(E_1)$, incontra $M = \mathbb{P}(E_2)$ in un punto e non contiene $P$. Le varietà di Schubert sono date da condizioni più deboli.

| Cella | $d(I)$ | Rette $L$ nella cella $C_I$ | Rette $L$ nella chiusura $X_I$ |
| --- | --- | --- | --- |
| $C_{01}$ | $4$ | $L \cap M = \emptyset$ | tutte le rette |
| $C_{02}$ | $3$ | $L$ incontra $M$ in un punto, non in $P$, e $L \not\subset H$ | $L$ incontra $M$ |
| $C_{03}$ | $2$ | $P \in L$, $L \not\subset H$ | $P \in L$ |
| $C_{12}$ | $2$ | $L \subset H$, $P \notin L$ | $L \subset H$ |
| $C_{13}$ | $1$ | $P \in L \subset H$, $L \ne M$ | $P \in L \subset H$ |
| $C_{23}$ | $0$ | $L = M$ | $L = M$ |

Per l'ultima colonna servono le chiusure. Scriviamo $J \ge I$ se $j_l \ge i_l$ per ogni $l$, dove gli elementi di tutti e due gli insiemi sono in ordine crescente. Per i sottoinsiemi con due elementi di $\{ 0, 1, 2, 3 \}$ questo è l'ordine della @fig:grsm-cells, con gli insiemi più grandi in basso.

::: proposition prop:grsm-closure (Chiusure delle celle) {lean="none: Mathlib has no Zariski topology on the Grassmannian, so the closures of the Schubert cells have no statement there"}
1. Per ogni insieme $I$, l'unione delle celle $C_J$ con $J \ge I$ è chiusa in $\mathrm{Gr}(r, n)$. È formata dai punti con $p_J = 0$ per tutti i $J$ che non soddisfano $J \ge I$. Contiene $X_I$.
2. Per $\mathrm{Gr}(2, 4)$ questa unione coincide con $X_I$.
:::

::: proof
Dimostriamo la parte 1. La parte 2 è l'@exr:grsm-closure.

Sia $W \in C_I$ con matrice a scalini ridotta $X$, e sia $J$ un insieme con $j_l < i_l$ per qualche $l$. Nelle righe $l, \dots, r$ di $X$ tutti gli elementi nelle colonne prima di $i_l$ sono $0$. Quindi nella matrice $r \times r$ con le colonne $J$ queste $r - l + 1$ righe sono nulle nelle prime $l$ colonne. Hanno al più $r - l$ altre colonne, quindi sono dipendenti, e $p_J(W) = 0$. Quindi $p_J \ne 0$ su $C_I$ è possibile solo per $J \ge I$. D'altra parte $p_I(W) = 1$.

Sia $Z_I$ l'insieme chiuso dei punti con $p_J = 0$ per tutti i $J \not\ge I$. Un punto $W$ di una cella $C_{I'}$ con $I' \ge I$ sta in $Z_I$: se $p_J(W) \ne 0$, allora $J \ge I' \ge I$. Un punto $W$ di una cella $C_{I'}$ con $I' \not\ge I$ non sta in $Z_I$, poiché $p_{I'}(W) \ne 0$. Quindi $Z_I$ è l'unione della proposizione. Contiene $C_I$ ed è chiuso, quindi contiene $X_I$.
:::

Ogni cella è liscia, poiché è isomorfa a uno spazio affine. Ma una varietà di Schubert può essere singolare: $X_{02}$, l'insieme delle rette che incontrano $M$, ha un punto singolare in $M$ (@exr:grsm-cone).

::: check chk:grsm-schubert
1. In quale cella sta la retta per $[0 : 1 : 1 : 0]$ e $[0 : 1 : 0 : 1]$? Qual è la sua matrice a scalini ridotta?
2. Elenca i numeri $d(I)$ per $\mathrm{Gr}(2, 5)$ e trova il numero delle rette in $\mathbb{P}^4$ su $\mathbb{F}_2$ in due modi.
3. Quante rette su $\mathbb{F}_q$ incontrano la retta fissa $M$ in $\mathbb{P}^3$, inclusa $M$ stessa? Usa le celle.
:::
