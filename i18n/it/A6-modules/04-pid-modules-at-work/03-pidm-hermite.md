---
title: La forma normale di Hermite
source: content/A6-modules/04-pid-modules-at-work/03-pidm-hermite.md
source_hash: "b1a5525a"
translator: agent
reviewed_by: ""
---

## Solo mosse sulle righe

La forma normale di Smith usa mosse sulle righe e sulle colonne. Le mosse sulle righe mantengono invariato il sottogruppo generato dalle righe. Se $H = UA$ con $U$ invertibile su $\mathbb{Z}$, ogni riga di $H$ è una combinazione a coefficienti interi delle righe di $A$, e ogni riga di $A = U^{-1}H$ è una combinazione a coefficienti interi delle righe di $H$. Con sole mosse sulle righe in generale non si può raggiungere una matrice diagonale, ma si può raggiungere una forma a gradini e, con una regola in più, la forma a gradini è unica.

::: definition def:pidm-hermite-form (Forma normale di Hermite)
Una matrice a coefficienti interi $H$ di tipo $m \times n$ è in **forma normale di Hermite** quando, per un certo $r \geq 0$:

1. le righe $1, \dots, r$ sono non nulle e le righe $r + 1, \dots, m$ sono nulle;
2. il primo elemento non nullo della riga $i$, il suo pivot, si trova nella colonna $j_i$, con $j_1 < j_2 < \dots < j_r$;
3. ogni pivot è positivo;
4. al di sopra di ogni pivot gli elementi sono ridotte: $0 \leq h_{k j_i} < h_{i j_i}$ per $k < i$.
:::

::: lean def:pidm-hermite-form
:::

Le condizioni 1 e 2 producono una forma a gradini, quindi gli elementi sotto ogni pivot sono $0$. Il numero intero $r$ è il rango di $H$, e le righe non nulle sono linearmente indipendenti. Su $\mathbb{Z}$ un pivot in generale non può essere portato a $1$ con sole mosse sulle righe, e la condizione 4 sostituisce «gli elementi al di sopra di un pivot sono $0$» con «sono i resti della divisione per il pivot».

::: theorem thm:pidm-hermite (La forma normale di Hermite) {lean="none: Mathlib has no Hermite normal form"}
Sia $A$ una matrice a coefficienti interi di dimensione $m \times n$.

1. Esiste una matrice a coefficienti interi invertibile $U$ tale che $H = UA$ sia in forma normale di Hermite.
2. $H$ è determinata dal sottogruppo $\Lambda \subseteq \mathbb{Z}^n$ generato dalle righe di $A$. Quindi due matrici $A$ di tipo $m \times n$ e $B$ hanno la stessa forma normale di Hermite esattamente quando $B = VA$ per una matrice a coefficienti interi invertibile $V$.
:::

::: proof
1. Si scorrono le colonne da sinistra a destra e si tiene un conteggio $r$ dei pivot trovati, partendo da $r = 0$. Nella colonna $j$ si guardano gli elementi nelle righe $r + 1, \dots, m$. Se sono tutti $0$, si passa alla colonna successiva. Altrimenti si applica l'algoritmo di Euclide su di esse con mosse di riga. Si porta una riga con il minor valore non nullo di $|h_{ij}|$ alla riga $r + 1$ e si sottrae da ogni riga inferiore il multiplo della riga $r + 1$ dato dalla divisione con resto. Ogni giro o termina con zeri sotto la riga $r + 1$ o rende minore il minore valore assoluto non nullo, quindi si arresta. Si cambia il segno della riga $r + 1$ se la suo elemento è negativa. Poi, per ogni $k \leq r$, si sottrae $\lfloor h_{kj} / h_{r+1, j} \rfloor$ volte la riga $r + 1$ dalla riga $k$, il che porta $h_{kj}$ in $[0, h_{r+1, j})$, e si aggiunge $1$ a $r$. Queste mosse modificano le righe superiori solo nelle colonne $j$ e successive, quindi il lavoro sui pivot precedenti resta fatto. Ogni mossa è una moltiplicazione a sinistra per una matrice invertibile, e $U$ è il loro prodotto.

2. Sia $H$ in forma normale di Hermite con righe $h_1, \dots, h_m$ e pivot $p_i = h_{i j_i}$, e sia $\Lambda$ il sottogruppo generato dalle sue righe, che è anche quello generato dalle righe di $A$. Ogni $v \in \Lambda$ è della forma $v = \sum_{i \leq r} c_i h_i$ con $c_i$ interi. Se $c_s$ è il primo coefficiente non nullo, la forma a gradini mostra che il primo elemento non nullo di $v$ è $c_s p_s$ nella colonna $j_s$. Quindi le colonne dei pivot $j_1, \dots, j_r$ sono esattamente le colonne in cui qualche vettore di $\Lambda$ ha la sua prima elemento non nulla. Il pivot $p_s$ è l'minimo elemento positivo iniziale tra i vettori di $\Lambda$ che iniziano nella colonna $j_s$. Entrambi dipendono solo da $\Lambda$.

Sia ora $H'$ una seconda matrice in forma normale di Hermite con righe $h'_i$ che generano $\Lambda$. Ha le stesse colonne dei pivot e gli stessi pivot. Supponiamo che $h_i \neq h'_i$ per un certo $i \leq r$. La differenza $d = h_i - h'_i$ appartiene a $\Lambda$ ed è $0$ nelle colonne fino a $j_i$, poiché entrambe le righe iniziano con $p_i$ in quella posizione. Scriviamo $d = \sum c_k h_k$. Per il paragrafo precedente il primo coefficiente non nullo è un qualche $c_s$ con $s > i$, e l'elemento di $d$ nella colonna $j_s$ è $c_s p_s \neq 0$. Ma sia $h_{i j_s}$ sia $h'_{i j_s}$ stanno in $[0, p_s)$ per la condizione 4, quindi la loro differenza ha valore assoluto minore di $p_s$. Questa è una contraddizione, dunque $H = H'$.

Se $B = VA$, le righe di $A$ e di $B$ generano lo stesso $\Lambda$, quindi hanno la stessa forma normale di Hermite. Viceversa, se $UA = H = U'B$, allora $B = U'^{-1}UA$.
:::

Il teorema fornisce una forma normale per i sottogruppi di $\mathbb{Z}^n$, poiché ogni sottogruppo è generato da un numero finito di vettori (@thm:fab-subgroup-free). La forma normale di Smith non può farlo: essa descrive il quoziente $\mathbb{Z}^n / \Lambda$ a meno di isomorfismo, e molti sottogruppi diversi hanno quozienti isomorfi.

::: example ex:pidm-hermite-circulant (La matrice circolante)
Prendiamo le righe della matrice circolante dell'@ex:pidm-circulant. La colonna $1$ ha come elemento minimo $2$ nella riga $2$. Scambiamo $R_1$ e $R_2$, poi $R_2 - 2R_1$ e $R_3 - 3R_1$:
$$ \begin{pmatrix} 4 & 6 & 2 \\ 2 & 4 & 6 \\ 6 & 2 & 4 \end{pmatrix} \to \begin{pmatrix} 2 & 4 & 6 \\ 0 & -2 & -10 \\ 0 & -10 & -14 \end{pmatrix} \to \begin{pmatrix} 2 & 4 & 6 \\ 0 & -2 & -10 \\ 0 & 0 & 36 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & -14 \\ 0 & 2 & 10 \\ 0 & 0 & 36 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 22 \\ 0 & 2 & 10 \\ 0 & 0 & 36 \end{pmatrix} . $$
Il secondo passaggio è $R_3 - 5R_2$. Il terzo cambia il segno di $R_2$ e riduce $4$ al di sopra del nuovo pivot $2$ con $R_1 - 2R_2$. L'ultimo riduce gli elementi al di sopra di $36$: $-14 = (-1) \cdot 36 + 22$, quindi $R_1 + R_3$, e $10$ è già in $[0, 36)$. Il prodotto dei pivot è $2 \cdot 2 \cdot 36 = 144 = \det A$.
:::

## L'algoritmo

::: algorithm alg:pidm-hermite (La forma normale di Hermite) {lean="none: the proof that the method is correct rests on the Hermite normal form, which is not in Lean yet"}
Ingressi: una matrice a coefficienti interi $A$ di tipo $m \times n$. Uscita: $H$ in forma normale di Hermite e una matrice invertibile $U$ con $H = UA$, e il rango $r$.

1. $H \gets A$, $U \gets I_m$, $r \gets 0$
2. per $j = 1, 2, \dots, n$ finché $r < m$
3. | ripeti: tra le righe $i > r$ con $h_{ij} \neq 0$, porta quella con $|h_{ij}|$ minore alla riga $r + 1$ e sottrai $\operatorname{quo}(h_{ij}, h_{r+1, j})$ volte la riga $r + 1$ da ogni riga $i > r + 1$, finché $h_{ij} = 0$ per tutti gli $i > r + 1$
4. | se $h_{r+1, j} = 0$, passa al $j$ successivo
5. | se $h_{r+1, j} < 0$, cambia il segno della riga $r + 1$
6. | per $k = 1, \dots, r$: sottrai $\lfloor h_{kj} / h_{r+1, j} \rfloor$ volte la riga $r + 1$ dalla riga $k$
7. | $r \gets r + 1$
8. restituisci $H$, $U$, $r$

Ogni mossa su $H$ viene eseguita anche su $U$. Ogni numero che l'algoritmo scrive è un elemento di un prodotto di matrici a coefficienti interi invertibili per $A$, ma questi elementi possono crescere rapidamente per matrici di grandi dimensioni.
:::

I passi da 5 a 7 in `examples/A6/pidwork`, che mantiene $U$ accanto a $H$:

```go file=examples/A6/pidwork/pidwork.go region=hermite
if h[r][j].Sign() < 0 { // make the pivot positive
    for k := range h[r] {
        h[r][k].Neg(h[r][k])
    }
    for k := range u[r] {
        u[r][k].Neg(u[r][k])
    }
}
for i := 0; i < r; i++ {
    q := new(big.Int).Div(h[i][j], h[r][j]) // floor, as h[r][j] > 0
    subRow(h, i, r, q)
    subRow(u, i, r, q)
}
r++
```

La funzione `Div` di `math/big` arrotonda verso $-\infty$ quando il divisore è positivo, cioè calcola la parte intera del passo 6.

## Reticoli piani

Un sottogruppo $\Lambda \subseteq \mathbb{Z}^2$ di indice finito $n$ ha rango $2$. La sua forma normale di Hermite ha due righe non nulle e, per la forma a gradini, è
$$ \begin{pmatrix} a & b \\ 0 & d \end{pmatrix}, \qquad a, d > 0, \quad 0 \leq b < d , $$
con $ad = n$, poiché l'indice è il valore assoluto del determinante (@prop:fab-index-det). Per il @thm:pidm-hermite ogni $\Lambda$ ha esattamente una base di questo tipo. Questo è l'elenco della @prop:snf-sublattice-count, quindi A4 aveva già scritto la forma normale di Hermite nel piano, e il suo conteggio $\sigma(n) = \sum_{d \mid n} d$ è il numero di queste matrici. La @fig:pidm-hermite mostra un sottogruppo con due sue basi, e la @fig:pidm-sublattices i sette reticoli di indice $4$ dell'@ex:snf-index-four.

::: figure fig:pidm-hermite {fig=a6-pidm-hermite width=0.9}
Il sottogruppo $\Lambda \subseteq \mathbb{Z}^2$ di indice $8$ generato da $(3, 1)$ e $(1, 3)$. A sinistra: la cella di questa base. A destra: la cella della sua base di Hermite $(1, 3)$, $(0, 8)$, l'unica base della forma $(a, b)$, $(0, d)$ con $0 \leq b < d$. Entrambe le celle hanno area $8$, e $\Lambda$ è l'insieme delle coppie $(x, y)$ con $y \equiv 3x \pmod 8$.
:::

::: figure fig:pidm-sublattices {fig=a6-pidm-sublattices width=0.95}
I sette sottogruppi di indice $4$ in $\mathbb{Z}^2$, ciascuno con la sua base di Hermite $(a, b)$, $(0, d)$ e il suo quoziente. Sei quozienti sono $\mathbb{Z}/4$; il sottogruppo $2\mathbb{Z}^2$ in mezzo ha quoziente $\mathbb{Z}/2 \oplus \mathbb{Z}/2$.
:::

In $\mathbb{Z}^3$ lo stesso conteggio funziona con matrici triangolari superiori. L'@exr:pidm-hermite-count conta i sottogruppi di indice $p$.

## Sistemi lineari a coefficienti interi

La forma normale di Smith risolve equazioni lineari a coefficienti interi. Sia $R$ un dominio a ideali principali, $A$ una matrice $m \times n$ a coefficienti in $R$ e $b \in R^m$. Cerchiamo tutti gli $x \in R^n$ con $Ax = b$.

::: theorem thm:pidm-integer-systems (Sistemi lineari su un dominio a ideali principali) {lean="none: this library has not stated the divisibility test and the form of the solutions yet"}
Sia $D = PAQ$ la forma normale di Smith di $A$, con elementi diagonali non nulli $d_1, \dots, d_r$, e sia $c = Pb$.

1. Il sistema $Ax = b$ ha una soluzione in $R^n$ esattamente quando $d_i \mid c_i$ per $i \leq r$ e $c_i = 0$ per $r < i \leq m$.
2. In tal caso le soluzioni sono
$$ x = Q y, \qquad y = (c_1/d_1, \dots, c_r/d_r, t_{r+1}, \dots, t_n), \qquad t_{r+1}, \dots, t_n \in R \text{ arbitrari} , $$ {#eq:pidm-solutions}
quindi formano $x_0 + Rq_{r+1} + \dots + Rq_n$, dove $x_0 = Q(c_1/d_1, \dots, c_r/d_r, 0, \dots, 0)$ e $q_{r+1}, \dots, q_n$ sono le ultime $n - r$ colonne di $Q$.
3. Tali colonne formano una base del modulo $\{x \in R^n : Ax = 0\}$.
:::

::: proof
Poiché $Q$ è invertibile su $R$, l'applicazione $y \mapsto Qy$ è una biiezione di $R^n$ su se stessa. Poiché $P$ è invertibile, $Ax = b$ vale esattamente quando $PAx = Pb$. Quindi $x = Qy$ risolve $Ax = b$ esattamente quando $Dy = c$. La riga $i$ di $Dy = c$ dice $d_i y_i = c_i$ per $i \leq r$ e $0 = c_i$ per $i > r$. Queste equazioni hanno una soluzione esattamente nelle condizioni del punto 1, poiché $R$ è un dominio d'integrità, e allora $y_i = c_i / d_i$ per $i \leq r$, mentre $y_{r+1}, \dots, y_n$ sono liberi. Questo è il punto 2. Per il punto 3 prendiamo $b = 0$, quindi $c = 0$: le soluzioni sono i vettori $Qy$ con $y = (0, \dots, 0, t_{r+1}, \dots, t_n)$, cioè le combinazioni $\sum t_k q_k$. I $q_k$ sono linearmente indipendenti, poiché sono colonne della matrice invertibile $Q$.
:::

Per una matrice quadrata $A$ con $\det A \neq 0$ il teorema fornisce il criterio dell'@exr:fab-smith-1861 in A3.

::: example ex:pidm-system (Un sistema di due equazioni in tre incognite)
Risolviamo negli interi $2x_1 + 4x_2 + 6x_3 = b_1$, $4x_1 + 6x_2 + 8x_3 = b_2$. Le mosse $C_2 - 2C_1$, $C_3 - 3C_1$, $R_2 - 2R_1$, $C_3 - 2C_2$ e $-R_2$ danno
$$ PAQ = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \end{pmatrix}, \qquad P = \begin{pmatrix} 1 & 0 \\ 2 & -1 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & -2 & 1 \\ 0 & 1 & -2 \\ 0 & 0 & 1 \end{pmatrix} . $$
Qui $c = Pb = (b_1, 2b_1 - b_2)$. Per il punto 1 esiste una soluzione esattamente quando $b_1$ e $2b_1 - b_2$ sono entrambi pari, cioè quando $b_1$ e $b_2$ sono entrambi pari. Per $b = (4, 2)$ si ha $c = (4, 6)$ e $y = (2, 3, t)$, quindi
$$ x = Q y = (-4, 3, 0) + t\,(1, -2, 1), \qquad t \in \mathbb{Z} . $$
Su $\mathbb{Q}$ il sistema ha una soluzione per ogni $b$, poiché $A$ ha rango $2$. Su $\mathbb{Z}$ il secondo membro $b = (1, 0)$ non ne ha alcuna, dato che $2x_1 + 4x_2 + 6x_3$ è pari.
:::

::: algorithm alg:pidm-solve (Soluzioni intere di un sistema lineare) {lean="none: the method needs the Smith form of an integer matrix as a product with invertible matrices, which Mathlib does not have"}
Ingressi: una matrice a coefficienti interi $A$ di tipo $m \times n$ e $b \in \mathbb{Z}^m$. Uscita: «nessuna soluzione», oppure $x_0$ e una base $q_{r+1}, \dots, q_n$ delle soluzioni di $Ax = 0$, come nell'@eq:pidm-solutions.

1. Calcola $D = PAQ$ con l'@alg:snf-smith, e il suo rango $r$
2. $c \gets Pb$
3. per $i = 1, \dots, m$: se $i > r$ e $c_i \neq 0$, oppure $i \leq r$ e $d_i \nmid c_i$, restituisci «nessuna soluzione»
4. $y \gets (c_1/d_1, \dots, c_r/d_r, 0, \dots, 0)$
5. restituisci $x_0 = Qy$ e le colonne $r + 1, \dots, n$ di $Q$
:::

Il passo 3 in `examples/A6/pidwork`, con la forma normale di Smith di `examples/A4/smith`:

```go file=examples/A6/pidwork/pidwork.go region=solve
for i := range c {
    if i >= s.Rank {
        if c[i].Sign() != 0 {
            return Solution{}, ErrNoSolution // the row 0 = c_i
        }
        continue
    }
    q, r := new(big.Int).QuoRem(c[i], s.D[i][i], new(big.Int))
    if r.Sign() != 0 {
        return Solution{}, ErrNoSolution // d_i does not divide c_i
    }
    y[i] = q
}
```

::: check chk:pidm-hermite
1. Trova la forma normale di Hermite di $\begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$.
2. Le righe $(1, 2), (3, 4)$ e le righe $(1, 0), (0, 2)$ generano lo stesso sottogruppo di $\mathbb{Z}^2$?
3. Trova tutte le soluzioni intere di $4x + 6y = 10$.
:::
