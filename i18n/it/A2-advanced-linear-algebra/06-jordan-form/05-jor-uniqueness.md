---
title: Unicità e similitudine
source: content/A2-advanced-linear-algebra/06-jordan-form/05-jor-uniqueness.md
source_hash: "9132e07a"
translator: agent
reviewed_by: ""
---

Una base di Jordan ammette molte scelte, ma i blocchi no. I ranghi delle potenze di $T - \lambda$ li contano. Per ogni $\lambda$ in $F$ e $k \geq 0$, poniamo
$$ r_k(\lambda) = \operatorname{rank} (T - \lambda)^k, \qquad r_0(\lambda) = n. $$
Questi numeri dipendono solo da $T$, non da una base.

::: theorem thm:jor-uniqueness (Unicità della forma di Jordan)
Sia $J$ una forma di Jordan di $T$, sia $\lambda$ un elemento di $F$ e sia $k \geq 1$. Il numero di blocchi di $J$ con autovalore $\lambda$ e dimensione almeno $k$ è
$$ r_{k-1}(\lambda) - r_k(\lambda), $$
e quello dei blocchi di dimensione esattamente $k$ è $r_{k-1}(\lambda) - 2 r_k(\lambda) + r_{k+1}(\lambda)$. Quindi due forme di Jordan di $T$ hanno gli stessi blocchi e differiscono solo per il loro ordine.
:::

::: proof
La matrice $(J - \lambda I)^k$ è a blocchi diagonali, con blocchi $J_{k_j}(\mu_j - \lambda)^k$. Il suo rango è la somma dei loro ranghi. Se $\mu_j \neq \lambda$, il blocco è invertibile e il suo rango è $k_j$ per ogni $k$. Se $\mu_j = \lambda$, il blocco è $N_{k_j}^k$, che manda $e_i$ in $e_{i-k}$ per $i > k$ e in $0$ per $i \leq k$. Quindi il suo rango è $\max(k_j - k, 0)$. Nella differenza $r_{k-1}(\lambda) - r_k(\lambda)$ i blocchi invertibili si annullano. Un blocco con $\mu_j = \lambda$ aggiunge $\max(k_j - k + 1, 0) - \max(k_j - k, 0)$, che vale $1$ se $k_j \geq k$ e $0$ altrimenti. Questo dimostra la prima formula. La seconda è la prima per $k$ meno la prima per $k + 1$.
:::

::: lean thm:jor-uniqueness
:::

Per un operatore nilpotente $N$ il teorema ridice ciò che afferma la @prop:jor-dot-rows: la riga $k$ del diagramma a punti ha $r_{k-1} - r_k$ punti. La successione dei ranghi $r_0(\lambda), r_1(\lambda), \dots$ decresce e si ferma a $n - a_\lambda$, dove $a_\lambda$ è la molteplicità algebrica di $\lambda$. Anche le sue differenze decrescono, poiché il numero di blocchi di dimensione almeno $k$ diminuisce al crescere di $k$.

::: example ex:jor-uniqueness (Le matrici iniziali)
Per $N_1$ e $N_2$ all'inizio del capitolo, i ranghi delle potenze sono $4, 2, 0$ e $4, 1, 0$. Per $N_1$ il diagramma a punti ha righe con $2$ e $2$ punti, quindi $N_1 = J_2(0) \oplus J_2(0)$. Per $N_2$ ha righe con $3$ e $1$ punti, quindi $N_2 = J_2(0) \oplus J_1(0) \oplus J_1(0)$. Le due matrici hanno forme di Jordan diverse.
:::

Poiché matrici simili hanno gli stessi ranghi, esse hanno la stessa forma di Jordan. Vale anche il viceversa, perché una matrice è simile a ciascuna delle sue forme di Jordan. Così rispondiamo alla domanda sulla similitudine posta all'inizio.

::: theorem thm:jor-similarity (Il criterio di similitudine) {lean="none: the proof needs the Jordan form of both matrices and a bridge from ranks of matrices to ranks of operators, and it is long"}
Siano $A$ e $B$ matrici $n \times n$ su $F$ i cui polinomi caratteristici si spezzano su $F$. Sono equivalenti:

1. $A$ e $B$ sono simili.
2. $A$ e $B$ hanno la stessa forma di Jordan, a meno dell'ordine dei blocchi.
3. $\chi_A = \chi_B$ e $\operatorname{rank} (A - \lambda I)^k = \operatorname{rank} (B - \lambda I)^k$ per ogni radice $\lambda$ di $\chi_A$ e per ogni $k$ da $1$ a $n$.
:::

::: proof
Se $B = P^{-1} A P$, allora $(B - \lambda I)^k = P^{-1} (A - \lambda I)^k P$, quindi i ranghi coincidono e così pure i polinomi caratteristici. Questo dà 1 ⇒ 3. Supposto 3, il @thm:jor-uniqueness legge gli stessi blocchi dagli stessi ranghi, e le radici di $\chi_A$ sono i soli autovalori. Questo dà 3 ⇒ 2. Supposto 2, $A$ e $B$ sono entrambe simili a una stessa matrice di Jordan $J$, quindi sono simili tra loro. Questo dà 2 ⇒ 1.
:::

Il criterio non ha bisogno di alcuna base. Richiede gli autovalori e alcuni ranghi e, su $\mathbb{Q}$, entrambi si possono calcolare esattamente. I ranghi per $k > a_\lambda$ non aggiungono nulla, poiché a quel punto la successione si è già fermata.

::: algorithm alg:jor-structure (Struttura di Jordan dai ranghi)
1. per ogni autovalore $\lambda$
2. | calcola $r_0 = n$, $r_1 = \operatorname{rank}(A - \lambda I)$, $r_2, \dots$ finché due valori consecutivi non sono uguali
3. | per $k = 1, 2, \dots$, ci sono $r_{k-1} - r_k$ blocchi $J_\cdot(\lambda)$ di dimensione almeno $k$
4. | quindi ci sono $(r_{k-1} - r_k) - (r_k - r_{k+1})$ blocchi di dimensione esattamente $k$
5. se le dimensioni per tutti i $\lambda$ danno una somma minore di $n$, allora $\chi_A$ non si spezza sul campo: fermati
6. restituisci i blocchi
:::

Il pacchetto `examples/A2/jordan` lo esegue su $\mathbb{Q}$, con i ranghi esatti provenienti da `examples/A2/minpoly`. Il passo centrale è il conteggio delle dimensioni dei blocchi a partire dalla successione dei ranghi.

```go file=examples/A2/jordan/jordan.go region=structure
// atLeast[k] = r_{k-1} - r_k is the number of blocks of size at least k (k >= 1).
atLeast := make([]int, len(r)+1)
for k := 1; k < len(r); k++ {
    atLeast[k] = r[k-1] - r[k]
}
var sizes []int
for k := len(r) - 1; k >= 1; k-- {
    for range atLeast[k] - atLeast[k+1] { // blocks of size exactly k
        sizes = append(sizes, k)
    }
}
```

::: example ex:jor-rank-data (Una forma di Jordan dai ranghi)
Una matrice $A$ di dimensione $7 \times 7$ ha $\chi_A = (x - 1)^5 (x + 3)^2$. Per $\lambda = 1$, i ranghi di $(A - I)^k$ sono $7, 4, 3, 2, 2$. Per $\lambda = -3$, i ranghi di $(A + 3I)^k$ sono $7, 6, 5, 5$. Per $\lambda = 1$, le differenze $3, 1, 1$ dicono: tre blocchi di dimensione almeno $1$, uno di dimensione almeno $2$, uno di dimensione almeno $3$. Quindi i blocchi sono $J_3(1)$, $J_1(1)$ e $J_1(1)$, con $3 + 1 + 1 = 5$. Per $\lambda = -3$ le differenze $1, 1$ danno un blocco $J_2(-3)$. Quindi
$$ A \sim J_3(1) \oplus J_1(1) \oplus J_1(1) \oplus J_2(-3), \qquad m_A = (x - 1)^3 (x + 3)^2. $$
:::

Per le matrici nilpotenti, il teorema conta le classi di similitudine. Una matrice nilpotente $n \times n$ ha l'unico autovalore $0$, e i suoi blocchi hanno dimensioni $k_1 \geq k_2 \geq \dots$ con somma $n$: una [partizione]{.idx} di $n$. Ogni partizione compare, come elenco delle dimensioni dei blocchi di una matrice di Jordan, e partizioni diverse danno matrici non simili.

::: corollary cor:jor-nilpotent-classes (Classi nilpotenti e partizioni) {lean="none: Mathlib has the partitions of n, but not their link with the similarity classes of nilpotent matrices"}
Le classi di similitudine delle matrici nilpotenti $n \times n$ su un campo $F$ corrispondono in biiezione alle partizioni di $n$. Il loro numero è $p(n)$, il numero delle partizioni di $n$, e non dipende da $F$.
:::

Per $n = 4$ ci sono $p(4) = 5$ classi, le cinque matrici della @fig:jor-opening. Per $n = 1, \dots, 7$ i numeri sono $1, 2, 3, 5, 7, 11, 15$. Il diagramma a punti rende visibile una seconda corrispondenza: le colonne danno le dimensioni dei blocchi, e le righe danno i numeri $r_{k-1} - r_k$. Ogni partizione di $n$ è l'elenco delle lunghezze delle righe di un solo diagramma, quindi i dati sui ranghi di una matrice nilpotente sono un altro modo di dare un nome alla sua classe.

::: pitfall pit:jor-charmin (Il polinomio caratteristico e quello minimo non bastano)
Per $n \leq 3$, i polinomi $\chi_A$ e $m_A$ decidono la forma di Jordan, e quindi decidono la similitudine. Da $n = 4$ non è più così: $N_1$ e $N_2$ dell'apertura del capitolo li hanno uguali. Il motivo è che $\chi_A$ dà la somma delle dimensioni dei blocchi per ogni $\lambda$, e $m_A$ dà la dimensione massima. Per $n \leq 3$ questi due numeri fissano la partizione. Per $4 = 2 + 2 = 2 + 1 + 1$ non lo fanno.
:::

::: check chk:jor-uniqueness
Le matrici $\begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ e $\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ sono simili? Usa i ranghi di $A - I$.
:::
