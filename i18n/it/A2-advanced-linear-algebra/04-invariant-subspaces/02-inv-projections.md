---
title: Complementi e proiezioni
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/02-inv-projections.md
source_hash: "38e92097"
translator: agent
reviewed_by: ""
---

Una somma diretta $V = U \oplus W$ suddivide ogni vettore in una parte in $U$ e una parte in $W$. Questa sezione parte da un sottospazio $U$ e cerca un $W$ che lo completi. Poi studia le applicazioni che mantengono la parte in $U$ ed eliminano la parte in $W$.

::: definition def:inv-complement (Complemento)
Sia $U$ un sottospazio di $V$. Un sottospazio $W$ di $V$ è un **complemento** di $U$ quando $V = U \oplus W$.
:::

::: lean def:inv-complement
:::

::: theorem thm:inv-complement-exists (Esistenza dei complementi)
Sia $V$ a dimensione finita. Ogni sottospazio $U$ di $V$ ha un complemento, e ogni complemento di $U$ ha dimensione $\dim V - \dim U$.
:::

::: proof
Scegliamo una base $u_1, \dots, u_m$ di $U$. È linearmente indipendente in $V$, quindi si estende a una base $u_1, \dots, u_m, w_1, \dots, w_{n-m}$ di $V$ (A1, il @thm:basis-exists). Sia $W = \operatorname{span}(w_1, \dots, w_{n-m})$. Le basi unite di $U$ e $W$ formano una base di $V$, quindi $V = U \oplus W$ per il punto 5 del @thm:inv-direct-sum-many. Per ogni complemento $W$, il punto 4 dà $\dim U + \dim W = \dim V$.
:::

::: lean thm:inv-complement-exists
:::

Il teorema vale anche quando $V$ ha dimensione infinita. La dimostrazione è la stessa, con la base di $U$ estesa a una base di $V$ con il metodo del Capitolo 1.

Un sottospazio ha molti complementi. In $\mathbb{R}^2$, ogni retta per $0$ diversa da $U$ è un complemento della retta $U$, e la @fig:inv-many-complements ne mostra tre. La parte di un vettore in $U$ cambia quando cambia il complemento. Quindi «la parte di $v$ in $U$» non ha significato finché non si dice quale complemento si usa.

::: figure fig:inv-many-complements {fig=a2-inv-many-complements width=0.6}
Tre complementi $W_1$, $W_2$ e $W_3$ della retta $U$ in $\mathbb{R}^2$. Il vettore $v = (2, 2)$ ha tre parti diverse in $U$: $(2, 0)$, $(1, 0)$ e $(4, 0)$, una per ogni complemento.
:::

Sia $V = U \oplus W$. Ogni vettore si spezza in un unico modo come $v = u + w$, con $u$ in $U$ e $w$ in $W$. L'applicazione $v \mapsto u$ è la proiezione su $U$ lungo $W$. È lineare: se $v = u + w$ e $v' = u' + w'$, allora $cv + v' = (cu + u') + (cw + w')$, e per l'unicità questa è la decomposizione di $cv + v'$. La proiezione manda ogni $u$ di $U$ in sé stesso, quindi applicarla due volte dà lo stesso risultato che applicarla una volta. Questa proprietà è la definizione.

::: definition def:inv-projection (Proiezione)
Un'applicazione lineare $P \colon V \to V$ è una **proiezione** quando $P^2 = P$.
:::

::: lean def:inv-projection
:::

::: theorem thm:inv-projection-correspondence (Proiezioni e complementi)
1. Sia $V = U \oplus W$ e sia $P$ la proiezione su $U$ lungo $W$. Allora $P$ è una proiezione, con immagine $U$ e nucleo $W$.
2. Sia $P$ una proiezione su $V$. Allora $V = \operatorname{im} P \oplus \ker P$, e $P$ è la proiezione su $\operatorname{im} P$ lungo $\ker P$.
3. L'applicazione $I - P$ è anch'essa una proiezione, con immagine $\ker P$ e nucleo $\operatorname{im} P$.

Quindi le proiezioni su $V$ corrispondono alle coppie $(U, W)$ con $V = U \oplus W$.
:::

::: proof
1. Abbiamo visto che $P$ è lineare. Per $u$ in $U$ la decomposizione è $u = u + 0$, quindi $Pu = u$. Ogni $Pv$ sta in $U$, quindi $P^2 v = Pv$, e l'immagine di $P$ è $U$. Il vettore $Pv$ è $0$ esattamente quando la parte di $v$ in $U$ è $0$, cioè quando $v$ sta in $W$.

2. Scriviamo $v = Pv + (v - Pv)$. Il primo termine sta in $\operatorname{im} P$. Il secondo sta in $\ker P$, perché $P(v - Pv) = Pv - P^2 v = 0$. Quindi $V = \operatorname{im} P + \ker P$. Se $v$ sta in entrambi, allora $v = Px$ per un certo $x$ e $Pv = 0$. Quindi $v = Px = P^2 x = Pv = 0$, e la somma è diretta. La decomposizione di $v$ è $Pv + (v - Pv)$, quindi la parte di $v$ in $\operatorname{im} P$ è $Pv$.

3. $(I - P)^2 = I - 2P + P^2 = I - P$. Inoltre, $(I - P)v = v$ per $v$ in $\ker P$, e $(I - P)v = v - Pv$ sta in $\ker P$ per la parte 2, quindi l'immagine di $I - P$ è $\ker P$. Infine, $(I - P)v = 0$ esattamente quando $Pv = v$, e ciò avviene esattamente quando $v$ sta in $\operatorname{im} P$.

Le parti 1 e 2 costruiscono una proiezione da una coppia e una coppia da una proiezione. Le due costruzioni sono inverse l'una dell'altra, quindi la corrispondenza è biunivoca.
:::

::: lean thm:inv-projection-correspondence
:::

La @fig:inv-projection-pair mostra le due proiezioni: $v = Pv + (I - P)v$ è la decomposizione di $v$ lungo $U \oplus W$.

::: figure fig:inv-projection-pair {fig=a2-inv-projection-pair width=0.6}
La proiezione $P$ su $U$ lungo $W$ e la proiezione $I - P$ su $W$ lungo $U$. Le due parti $Pv$ e $(I - P)v$ hanno somma $v$.
:::

In $F^n$ esiste una formula. Le colonne di una matrice $B$ di dimensione $n \times m$ siano una base di $U$, e quelle di una matrice $C$ di dimensione $n \times (n - m)$ una base di $W$. Allora $M = [\,B \; C\,]$ è invertibile, per il punto 5. Ogni $v$ è $Mx$ per un unico $x$, cioè $x = M^{-1}v$, e la parte di $v$ in $U$ è $B$ moltiplicata per le prime $m$ componenti di $x$. Quindi
$$ P = M \begin{bmatrix} I_m & 0 \\ 0 & 0 \end{bmatrix} M^{-1} . $$ {#eq:inv-oblique}
Questa è anche una diagonalizzazione: le colonne di $B$ sono autovettori di $P$ con autovalore $1$, e le colonne di $C$ sono autovettori con autovalore $0$.

::: example ex:inv-oblique-plane (Una proiezione nel piano)
Sia $U$ la retta per $(1, 0)$ e $W$ la retta per $(2, 1)$ in $\mathbb{R}^2$. Allora
$$ M = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}, \quad M^{-1} = \begin{bmatrix} 1 & -2 \\ 0 & 1 \end{bmatrix}, \quad P = \begin{bmatrix} 1 & -2 \\ 0 & 0 \end{bmatrix} . $$
Verifica: $P(1, 0) = (1, 0)$, $P(2, 1) = (0, 0)$, e $P^2 = P$. La proiezione ortogonale su $U$ è $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$, cioè la proiezione lungo $U^\perp$ (@fig:inv-oblique-projection).
:::

Il metodo è l'@alg:inv-oblique-projection. Richiede un'inversione di una matrice $n \times n$, circa $n^3$ operazioni, e poi $mn^2$ operazioni per il prodotto.

::: algorithm alg:inv-oblique-projection (Proiezione su U lungo W)
1. metti la base di $U$ e poi la base di $W$ come colonne di $M$
2. calcola $M^{-1}$
3. se $M$ è singolare, fermati: $U$ e $W$ non sono complementari
4. per $i, j = 1, \dots, n$
5. | poni $p_{ij}$ uguale alla somma di $m_{il} (M^{-1})_{lj}$ per $l = 1, \dots, m$
6. restituisci $P$
:::

```go file=examples/A2/proj/oblique.go region=oblique
p := make(Matrix, n)
for i := 0; i < n; i++ {
    p[i] = make([]float64, n)
    for j := 0; j < n; j++ {
        s := 0.0
        for l := 0; l < k; l++ { // only the coordinates along U survive
            s += m[i][l] * inv[l][j]
        }
        p[i][j] = s
    }
}
return p, nil
```

Quando $W = U^\perp$ in $\mathbb{R}^n$, la proiezione è la proiezione ortogonale di A1 (@def:orthogonal-projection). La sua matrice $P$ soddisfa $P^2 = P$ e $P^{\mathsf T} = P$ (A1, la @prop:orth-projection-matrix). La seconda equazione distingue le proiezioni ortogonali dalle altre.

::: proposition prop:inv-orthogonal-case (Proiezioni ortogonali) {lean="none: this library has no matrix form of an orthogonal projection on R to the n yet, and the proof needs the orthogonal decomposition of R to the n"}
Una matrice di proiezione $P$ su $\mathbb{R}^n$, con $P^2 = P$, è la proiezione ortogonale sulla sua immagine esattamente quando $P^{\mathsf T} = P$.
:::

::: proof
Sia $U = \operatorname{im} P$ e $W = \ker P$. Supponiamo $P^{\mathsf T} = P$. Per $x = Pa$ in $U$ e $y$ in $W$, $x \cdot y = Pa \cdot y = a \cdot P^{\mathsf T} y = a \cdot Py = 0$. Quindi $W \subseteq U^\perp$. Entrambi hanno dimensione $n - \dim U$, quindi $W = U^\perp$. Ora supponi $W = U^\perp$. Per ogni $x$ e $y$, il vettore $y - Py$ sta in $W$, quindi è ortogonale a $Px$. Quindi $Px \cdot y = Px \cdot Py$. Il membro di destra non cambia quando si scambiano $x$ e $y$, quindi $Px \cdot y = x \cdot Py$ per ogni $x, y$, e $P^{\mathsf T} = P$.
:::

::: pitfall pit:inv-longer (Una proiezione può allungare un vettore)
Una proiezione ortogonale non allunga mai un vettore: $\|v\|^2 = \|Pv\|^2 + \|v - Pv\|^2$. Una proiezione obliqua può farlo. Con $P$ dell'@ex:inv-oblique-plane, $v = (0, 1)$ ha lunghezza $1$, ma $Pv = (-2, 0)$ ha lunghezza $2$. Quando $W$ si avvicina a $U$, gli elementi di $P$ crescono senza limite.
:::

::: figure fig:inv-oblique-projection {fig=a2-inv-oblique-projection width=0.95}
(a) La proiezione su $U$ lungo $W$ sposta $v$ parallelamente a $W$. (b) La proiezione ortogonale sposta $v$ perpendicolarmente a $U$. Le due immagini dello stesso $v$ sono diverse.
:::

Una somma diretta di molti sottospazi dà molte proiezioni nello stesso modo.

::: proposition prop:inv-projection-family (Una famiglia di proiezioni) {lean="none: Mathlib has internal direct sums, but not the family of projections of a direct sum with these three properties"}
Sia $V = V_1 \oplus \dots \oplus V_k$ e sia $P_j$ l'applicazione che manda ogni vettore nella sua parte in $V_j$. Allora ogni $P_j$ è una proiezione con immagine $V_j$, $P_i P_j = 0$ per $i \neq j$, e $P_1 + \dots + P_k = I$.
:::

::: proof
$P_j$ è la proiezione su $V_j$ lungo la somma $W_j$ degli altri sottospazi, e $V = V_j \oplus W_j$ per il punto 2. Quindi $P_j$ è una proiezione con immagine $V_j$ per il @thm:inv-projection-correspondence. Per $i \neq j$, $P_j v$ sta in $V_j \subseteq W_i$, quindi $P_i P_j v = 0$. Infine $v = P_1 v + \dots + P_k v$ è la decomposizione di $v$.
:::

Vale anche il viceversa: proiezioni con $P_i P_j = 0$ per $i \neq j$ e con somma $I$ danno una somma diretta delle loro immagini (@exr:inv-projection-family).

::: check chk:inv-projections
La matrice $P = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ è una proiezione? Se lo è, su quale retta proietta, e lungo quale retta? È una proiezione ortogonale?
:::
