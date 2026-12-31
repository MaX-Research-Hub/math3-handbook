---
title: La matrice
source: content/G9-differential-topology/09-h-cobordism-theorem/06-hcob-matrix.md
source_hash: "0c563578"
translator: agent
reviewed_by: ""
---

Il secondo teorema di cancellazione richiede un numero $\pm 1$ nella matrice, con un manico per la riga e una per la colonna. In generale i numeri sono più grandi. Ma la matrice dipende dai manici, e gli scorrimenti la cambiano. Fino a che punto possiamo arrivare con gli scorrimenti?

## Ogni base viene dai manici

Siano i $\lambda$-manici $h_1, \dots, h_c$. Uno scorrimento di $h_i$ su $h_j$ con segno $m = \pm 1$ sostituisce l'elemento di base $e_i$ di $C_\lambda$ con $e_i + m e_j$ (@prop:hndl-slide). La @fig:hcob-basis mostra come la sfera di attaccamento di $h_i$ passa sopra l'altra. Una nuova orientazione dell'anima di $h_i$ sostituisce $e_i$ con $-e_i$. Con queste due mosse si raggiunge ogni base.

::: figure fig:hcob-basis {fig=g9-hcob-basis width=1.0}
Uno scorrimento cambia la base. (a) Le sfere di attaccamento $S_1$ e $S_2$ di due manici in uno stesso livello. (b) La prima si muove sopra il secondo manico. La nuova sfera $S_1'$ è $S_1$, unita per un tubo sottile a una copia parallela di $S_2$. In omologia la sua classe è $[S_1] + [S_2]$.
:::

::: lemma lem:hcob-elementary (Le matrici elementari bastano) {lean="none: Mathlib has the reduction to a diagonal matrix by transvections for fields, not for the integers"}
Sia $P$ una matrice intera $c \times c$ con determinante $\pm 1$. Allora $P$ è un prodotto di matrici $I \pm E_{ji}$ con $i \neq j$ e, se $\det P = -1$, di una matrice diagonale con un elemento $-1$ e tutti gli altri uguali a $1$.
:::

::: proof
Moltiplicare $P$ a destra per $I + m E_{ji}$ significa aggiungere $m$ volte la colonna $j$ alla colonna $i$. Mostriamo che questi passaggi trasformano $P$ in una matrice diagonale con elementi $1, \dots, 1, \det P$. L'inversa di $I + m E_{ji}$ è $I - m E_{ji}$, quindi questo dimostra l'enunciato.

Sia $c \geq 2$. Guarda la prima riga. Finché due dei suoi elementi non sono $0$, sottrai la colonna con il valore assoluto minore dall'altra, oppure aggiungila, in modo che il valore assoluto maggiore diminuisca. Si arriva così a un solo elemento $g \neq 0$. Divide $\det P$, quindi $g = \pm 1$. Se $g$ si trova nella colonna $j \neq 1$, aggiungi $g$ volte la colonna $j$ alla colonna $1$. Se $g$ si trova nella colonna $1$ e $g = -1$, prima sottrai la colonna $1$ dalla colonna $2$, poi aggiungi la colonna $2$ alla colonna $1$ due volte. In tutti e due i casi il primo elemento della riga è ora $1$. Con la colonna $1$ si eliminano gli altri elementi della riga.

La prima riga è $(1, 0, \dots, 0)$. Le colonne $2, \dots, c$ senza la prima riga formano una matrice con lo stesso determinante. Per induzione, i passaggi con queste colonne la portano alla forma diagonale. Alla fine si sottraggono multipli delle colonne $2, \dots, c$ dalla colonna $1$ finché gli elementi sotto il primo $1$ sono $0$.
:::

::: theorem thm:hcob-basis (Ogni base viene dai manici) {lean="none: Mathlib has no handle decompositions"}
Sia $W$ una varietà compatta $n$-dimensionale con $\partial W = V \sqcup V'$, dove $V$ è connessa e non vuota. Prendi una decomposizione ordinata in manici relativa a $V$ in cui tutti gli indici sono compresi tra $2$ e $n - 2$. Sia $\lambda$ uno di questi indici, $c$ il numero di $\lambda$-manici e $P$ una matrice intera $c \times c$ con $\det P = \pm 1$. Allora $W$ ammette una decomposizione ordinata relativa a $V$ con lo stesso numero di manici e con le matrici
$$ D_\lambda' = D_\lambda P , \qquad D_{\lambda+1}' = P^{-1} D_{\lambda+1} , $$ {#eq:hcob-basis}
mentre tutte le altre matrici restano invariate.
:::

::: proof
*I livelli sono connessi.* Sia un manico di indice $\mu$ con $2 \leq \mu \leq n - 2$ attaccato a un livello connesso $N$ lungo la sfera $S$. La codimensione di $S$ in $N$ è $n - \mu \geq 2$. Quindi $N \setminus S$ è connesso, per la parte 1 della @prop:trnv-complement. Per l'@eq:hcob-complements è diffeomorfo a $N' \setminus B$. La sfera di cintura $B$ ha codimensione $\mu \geq 2$, quindi $N' \setminus B$ è denso in $N'$ e $N'$ è connesso. Poiché $V$ è connessa, tutti i livelli lo sono.

*Le mosse.* Per la parte 3 della @prop:hndl-slide, per ogni coppia $i \neq j$ e per ogni segno $m$ esiste uno scorrimento di $h_i$ su $h_j$. Per la parte 2 esso cambia le matrici come nell'@eq:hcob-basis, con $I + mE_{ji}$ al posto di $P$. Una nuova orientazione dell'anima di $h_i$ cambia il segno della colonna $i$ di $D_\lambda$ e della riga $i$ di $D_{\lambda+1}$. Questo corrisponde all'@eq:hcob-basis per la matrice diagonale con $-1$ nella posizione $i$.

*Il prodotto.* Scrivi $P = P_1 P_2 \cdots P_m$ come nel @lem:hcob-elementary, e fai le mosse in quest'ordine. La matrice $D_\lambda$ diventa $D_\lambda P_1 P_2 \cdots P_m = D_\lambda P$, e $D_{\lambda+1}$ diventa $P_m^{-1} \cdots P_1^{-1} D_{\lambda+1} = P^{-1} D_{\lambda+1}$.
:::

::: example ex:hcob-two-slides (Due scorrimenti)
Siano due $\lambda$-manici $g_1$, $g_2$ e due $(\lambda+1)$-manici $h_1$, $h_2$ con la matrice $D_{\lambda+1}$ a sinistra:
$$ \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} . $$ {#eq:hcob-two-slides}
Prima $h_1$ scorre su $h_2$ con segno $-1$: la colonna $1$ diventa la colonna $1$ meno la colonna $2$. Poi $h_2$ scorre su $h_1$ con segno $-1$. Ora $h_1$ passa su $g_1$ una volta e su $g_2$ $0$ volte in tutto, contando con i segni.
:::

::: example ex:hcob-matrix-two (La matrice (2))
Sia $W$ dotata di un $\lambda$-manico e un $(\lambda+1)$-manico con $D_{\lambda+1} = (2)$. Le matrici intere $1 \times 1$ con determinante $\pm 1$ sono $(1)$ e $(-1)$. Si ottengono quindi solo $(2)$ e $(-2)$. Non serve aggiungere prima coppie standard. Infatti il conucleo di $D_{\lambda+1}$ è $H_\lambda(W, V) = \mathbb{Z}/2$, e nessuna decomposizione di $W$ può cambiarlo. Un cilindro ha omologia relativa $0$, quindi $W$ non è un cilindro.
:::

## La fine della dimostrazione

Ora tutte le parti sono pronte. Il @thm:hcob-h-cobordism richiede le ipotesi che $W$, $V$ e $V'$ siano semplicemente connesse, che $H_*(W, V) = 0$ e che $n \geq 6$.

::: proof (Dimostrazione del teorema dell'h-cobordismo)
*Piano.* I manici seguono l'ordine degli indici, dal più basso. Gli ultimi due indici $n - 3$ e $n - 2$ sono fuori dall'intervallo del @thm:hcob-second-cancellation. Per questi capovolgiamo $W$. Vedi la @fig:hcob-plan.

*Passo 1. La parte centrale.* Per la @prop:hcob-index-0-1 esiste una decomposizione ordinata relativa a $V$ con tutti gli indici compresi tra $2$ e $n - 2$. Siano $D_\mu$ le sue matrici. Per la parte 3 del @thm:hndl-boundary-operator il complesso $C$ è esatto, poiché $H_*(W, V) = 0$.

*Passo 2. Dal basso.* Sia $\lambda$ l'indice più basso con $c_\lambda > 0$, e sia $\lambda \leq n - 4$. Poiché $C_{\lambda-1} = 0$ e $H_\lambda(C) = 0$, l'applicazione $D_{\lambda+1} \colon C_{\lambda+1} \to C_\lambda$ è suriettiva. Scegli per ogni elemento di base $e_\alpha$ di $C_\lambda$ un elemento $b_\alpha$ con $D_{\lambda+1} b_\alpha = e_\alpha$. Il nucleo di $D_{\lambda+1}$ è un sottogruppo di un gruppo abeliano libero di rango finito, quindi ammette una base finita. Insieme ai $b_\alpha$ forma una base di $C_{\lambda+1}$: ogni $x$ è la somma di $\sum_\alpha x_\alpha b_\alpha$ e di un elemento del nucleo, dove $D_{\lambda+1} x = \sum_\alpha x_\alpha e_\alpha$, e questa decomposizione è unica. Sia $P$ la matrice con questi elementi di base come colonne. Allora
$$ D_{\lambda+1} P = \begin{pmatrix} I & 0 \end{pmatrix} . $$ {#eq:hcob-identity-block}
Per il @thm:hcob-basis con l'indice $\lambda + 1 \leq n - 3$ possiamo supporre che $D_{\lambda+1}$ abbia questa forma. Quindi il primo $(\lambda+1)$-manico e il primo $\lambda$-manico hanno numero di intersezione $1$. Poiché $2 \leq \lambda$ e $\lambda + 1 \leq n - 3$, il @thm:hcob-second-cancellation li elimina tutti e due. Nella nuova decomposizione la matrice $D_{\lambda+1}$ può avere un aspetto diverso, ma il nuovo complesso è di nuovo esatto. Ripetiamo quindi il passo e, dopo $c_\lambda$ giri, non c'è più nessun $\lambda$-manico. Poi si passa all'indice successivo.

*Passo 3. Dall'alto.* Alla fine restano solo gli indici $n - 3$ e $n - 2$. Il complesso è esatto, quindi $D_{n-2}$ è un isomorfismo. Capovolgi la decomposizione. Relativamente a $V'$ essa ha solo manici di indici $2$ e $3$. Poiché $W$ è semplicemente connessa, è orientabile (@prop:pdual-orientation-cover, applicata all'interno di $W$). Per l'@eq:hndl-dual-matrix la matrice $D_3^*$ è la trasposta di $D_{n-2}$ a meno di un segno, quindi è anch'essa un isomorfismo. Ora $V'$ è semplicemente connessa e $2 \leq n - 4$. Quindi il Passo 2 funziona per $V'$ al posto di $V$ con $\lambda = 2$. Così vanno via tutti i manici di indice $2$. Allora $D_3^*$ è un isomorfismo su $0$ e non restano manici di indice $3$.

*Passo 4. Il cilindro.* Una decomposizione senza manici è un diffeomorfismo $\Psi \colon W \to V' \times [0, 1]$ con $\Psi(x) = (x, 0)$ su $V'$. Manda $V$ su $V' \times 1$ con un diffeomorfismo $x \mapsto (\psi(x), 1)$. Quindi $W \to V \times [0, 1]$, $\Psi^{-1}(y, t) \mapsto (\psi^{-1}(y), 1 - t)$, è un diffeomorfismo che manda $x \in V$ in $(x, 0)$.
:::

Per $n = 6$ gli indici sono $2$, $3$ e $4$. Il Passo 2 elimina i 2-manici insieme ad altrettanti 3-manici. Gli altri 3-manici e i 4-manici, visti da $V'$, sono manici di indice $3$ e $2$. Qui $\lambda + 1 = n - 3$, l'ultimo caso consentito. Per $n = 5$ esistono solo gli indici $2$ e $3$, e $2 + 1 \leq n - 3$ è falso.

::: check chk:hcob-matrix
1. Quale mossa di manici corrisponde alla matrice $\begin{pmatrix} 1 & 0 \\ -3 & 1 \end{pmatrix}$ al posto di $P$?
2. Perché la matrice $P$ nel Passo 2 della dimostrazione è invertibile su $\mathbb{Z}$?
3. Nel Passo 2 la nuova matrice dopo una cancellazione può avere elementi diversi da $0$ o $1$. Perché questo non è un problema?
4. Dove la dimostrazione usa che $V'$ è semplicemente connessa?
:::
