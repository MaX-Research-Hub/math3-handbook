---
title: La base duale
source: content/A2-advanced-linear-algebra/03-duality/02-dual-basis.md
source_hash: "969d7873"
translator: agent
reviewed_by: ""
---

Una base di $V$ dà le coordinate, e ogni coordinata è un funzionale. Questi funzionali coordinate formano una base di $V^{*}$ quando $V$ è di dimensione finita. Questa sezione lo dimostra e calcola la base duale di una base di $F^n$.

## Le coordinate sono funzionali

Sia $b_1, \dots, b_n$ una base di $V$. Ogni $v$ in $V$ è $v = c_1 b_1 + \dots + c_n b_n$ per una sola lista di scalari, le sue [[coordinate-vector|coordinate]]. L'applicazione $v \mapsto c_i$ è lineare, poiché le coordinate di $u + v$ sono le somme delle coordinate. Essa manda $b_i$ in 1 e gli altri $b_j$ in 0.

::: definition def:dual-basis (Base duale)
Sia $b_1, \dots, b_n$ una base di $V$. La **base duale** è la lista dei funzionali $\varphi_1, \dots, \varphi_n$ con
$$ \varphi_i(b_j) = \delta_{ij} = \begin{cases} 1 & \text{se } i = j , \\ 0 & \text{se } i \neq j . \end{cases} $$ {#eq:dual-delta}
:::

::: lean def:dual-basis
:::

Per il @thm:fld-free-on-basis esiste esattamente un'applicazione lineare $\varphi_i \colon V \to F$ con questi valori sulla base, quindi la definizione ha senso. Il funzionale $\varphi_i$ è la $i$-esima coordinata: $\varphi_i(v) = c_i$. Il simbolo $\delta_{ij}$ è il delta di Kronecker.

::: theorem thm:dual-basis (La base duale è una base)
Sia $b_1, \dots, b_n$ una base di $V$, con base duale $\varphi_1, \dots, \varphi_n$. Allora $\varphi_1, \dots, \varphi_n$ è una base di $V^{*}$, e per ogni $\varphi$ in $V^{*}$ e ogni $v$ in $V$
$$ \varphi = \sum_{i=1}^{n} \varphi(b_i) \, \varphi_i , \qquad v = \sum_{i=1}^{n} \varphi_i(v) \, b_i . $$ {#eq:dual-expansions}
In particolare $\dim V^{*} = \dim V$.
:::

::: proof
La seconda formula dice che $\varphi_i(v)$ è la $i$-esima coordinata di $v$, come abbiamo visto sopra. Per la prima, entrambi i membri sono applicazioni lineari $V \to F$, e su $b_j$ il membro di destra dà $\sum_i \varphi(b_i) \delta_{ij} = \varphi(b_j)$. Due applicazioni lineari che coincidono su una base sono uguali (@thm:fld-free-on-basis). Quindi i $\varphi_i$ generano $V^{*}$. Sono linearmente indipendenti: se $\sum_i a_i \varphi_i = 0$, applichiamo entrambi i membri a $b_j$ per ottenere $a_j = 0$.
:::

::: lean thm:dual-basis
:::

La prima formula dell'@eq:dual-expansions dice che le coordinate di un funzionale nella base duale sono i suoi valori sulla base. Le due formule sono l'una lo specchio dell'altra.

## La base duale di $F^n$

Sia $b_1, \dots, b_n$ una base di $F^n$, e sia $B$ la matrice con colonne $b_1, \dots, b_n$. È invertibile. Per l'@ex:dual-rows ogni funzionale $\varphi_i$ è una riga. Le condizioni dell'@eq:dual-delta dicono che la riga $i$ per la colonna $j$ di $B$ è $\delta_{ij}$. Metti le righe $\varphi_1, \dots, \varphi_n$ in una matrice $\Phi$. Allora le condizioni dicono $\Phi B = I$, cioè $\Phi = B^{-1}$.

::: algorithm alg:dual-basis (Base duale di una base di $F^n$)
1. forma la matrice $n \times 2n$ $[B \mid I]$, dove le colonne di $B$ sono $b_1, \dots, b_n$
2. portala in forma a scala ridotta con l'@alg:fld-rref
3. se il blocco sinistro non è $I$, fermati: i $b_j$ non formano una base
4. il blocco destro è $B^{-1}$; restituiscine le righe $\varphi_1, \dots, \varphi_n$
:::

```go file=examples/A2/dual/dual.go region=dualbasis
m := make([][]E, n) // the n by 2n matrix [B | I]
for i := 0; i < n; i++ {
    m[i] = make([]E, 2*n)
    for j := 0; j < n; j++ {
        m[i][j] = b[j][i] // column j of B is the vector b_j
        m[i][n+j] = f.Zero()
    }
    m[i][n+i] = f.One()
}
r, piv := field.RREF(f, m)
if len(piv) < n || piv[n-1] != n-1 {
    return nil, ErrNotBasis // B is singular
}
phi := make([][]E, n) // r is [I | B^-1]; row i of B^-1 is phi_i
for i := 0; i < n; i++ {
    phi[i] = r[i][n:]
}
```

Il programma funziona su qualsiasi campo del Capitolo 1. I suoi test verificano $\varphi_i(b_j) = \delta_{ij}$ per basi casuali di $\mathbb{F}_7^4$ e di $\mathbb{Q}^3$. Il costo è quello di una riduzione per righe, circa $n^3$ operazioni.

::: example ex:dual-skew (Una base obliqua del piano)
Prendi $b_1 = (2, 1)$ e $b_2 = (1, 1)$ in $\mathbb{R}^2$. Allora
$$ B = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \qquad B^{-1} = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}, $$
quindi $\varphi_1(x, y) = x - y$ e $\varphi_2(x, y) = -x + 2y$. Verifica: $\varphi_1(b_1) = 1$, $\varphi_1(b_2) = 0$, $\varphi_2(b_1) = 0$, $\varphi_2(b_2) = 1$. Il vettore $v = (3, 1)$ ha coordinate $\varphi_1(v) = 2$ e $\varphi_2(v) = -1$, e infatti $2 b_1 - b_2 = (3, 1)$.
:::

La @fig:dual-basis-skew disegna questo esempio. La curva di livello $\varphi_1 = 0$ è la retta per $b_2$, e la retta $\varphi_1 = 1$ passa per la punta di $b_1$. Quindi $\varphi_1$ misura quanto un vettore si estende nella direzione di $b_1$, contato lungo la direzione di $b_2$.

::: figure fig:dual-basis-skew {fig=a2-dual-basis-skew width=1}
La base duale di $b_1 = (2, 1)$, $b_2 = (1, 1)$. (a) Le linee di livello di $\varphi_1 = x - y$ sono parallele a $b_2$; la retta $\varphi_1 = 0$ contiene $b_2$ e la retta $\varphi_1 = 1$ contiene la punta di $b_1$. (b) Le linee di livello di $\varphi_2 = -x + 2y$ sono parallele a $b_1$, con i ruoli scambiati.
:::

::: pitfall pit:dual-depends-on-all (Il funzionale $\varphi_1$ dipende da tutta la base)
È naturale pensare che $\varphi_1$ sia fissato da $b_1$. Non è così. Mantieni $b_1 = (2, 1)$ dall'@ex:dual-skew e sostituisci $b_2$ con $(0, 1)$. La nuova matrice inversa dà $\varphi_1(x, y) = x/2$, non $x - y$. Le linee di livello di $\varphi_1$ sono parallele a $b_2$, quindi ruotano quando $b_2$ ruota. Non esiste una cosa come «il funzionale duale del vettore $b_1$» senza il resto della base.
:::

## Matrici e traccia

Lo spazio $F^{n \times n}$ ha la base delle matrici elementari $E_{ij}$, con l'elemento 1 in posizione $(i, j)$ e 0 altrove. Per il @thm:dual-basis la base duale è formata dai funzionali che leggono un elemento, $X \mapsto x_{ij}$. Quindi ogni funzionale su $F^{n \times n}$ è $f(X) = \sum_{i, j} f(E_{ij}) \, x_{ij}$. La regola di prodotto $E_{ij} E_{kl} = \delta_{jk} E_{il}$ determina allora la traccia.

::: proposition prop:dual-trace-unique (La traccia è l'unico funzionale con f(XY) = f(YX)) {lean="none: Mathlib has the trace, but not this property that fixes it up to a scalar; the proof is a computation with the matrix units"}
Sia $f$ un funzionale su $F^{n \times n}$ tale che $f(XY) = f(YX)$ per tutte le matrici $X$ e $Y$. Allora $f = c \operatorname{tr}$ per uno scalare $c$.
:::

::: proof
Sia $i \neq j$. Allora $E_{ij} = E_{ii} E_{ij}$, mentre $E_{ij} E_{ii} = 0$, quindi $f(E_{ij}) = f(E_{ij} E_{ii}) = f(0) = 0$. Inoltre $E_{ij} E_{ji} = E_{ii}$ e $E_{ji} E_{ij} = E_{jj}$, quindi $f(E_{ii}) = f(E_{jj})$. Chiamiamo questo valore comune $c$. Allora $f(X) = \sum_{i, j} f(E_{ij}) x_{ij} = c \sum_i x_{ii} = c \operatorname{tr} X$.
:::

La traccia soddisfa $\operatorname{tr}(XY) = \operatorname{tr}(YX)$, quindi la proposizione dice che, a meno di un fattore, è l'unico funzionale con questa regola. Questo è un motivo per cui la traccia appare così spesso: è la regola a imporla.

## Dimensione infinita

Nel @thm:dual-basis la base è finita, e la dimostrazione usa questo fatto nella prima formula dell'@eq:dual-expansions, una somma finita. Senza di esso il teorema non vale.

::: example ex:dual-polys-not-basis (I funzionali dei coefficienti non generano)
Sia $V = F[x]$ con la base $1, x, x^2, \dots$, e sia $\varphi_k$ il funzionale che legge il coefficiente di $x^k$. Questi $\varphi_k$ soddisfano l'@eq:dual-delta e sono linearmente indipendenti. Non generano $V^{*}$. Il funzionale $\operatorname{ev}_1(p) = p(1)$, la somma di tutti i coefficienti, non è una combinazione finita $\sum_{k \leq N} a_k \varphi_k$: una tale combinazione è 0 su $x^{N+1}$, mentre $\operatorname{ev}_1(x^{N+1}) = 1$.
:::

Quindi in dimensione infinita i funzionali coordinate sono linearmente indipendenti, ma $V^{*}$ è più grande del loro sottospazio generato. Un funzionale su $F[x]$ è libera sulla base $x^k$, quindi può assumere valori qualsiasi $\varphi(x^k)$, anche infiniti valori non nulli. Un esercizio di livello 4 mostra che $V^{*}$ ha persino dimensione maggiore di $V$.

::: check chk:dual-basis
1. Trova la base duale di $b_1 = (1, 0)$, $b_2 = (1, 1)$ in $\mathbb{R}^2$.
2. Con questa base duale, trova le coordinate di $v = (5, 3)$.
3. Siano $\varphi_1, \varphi_2, \varphi_3$ la base duale di una base di $V$. Scrivi il funzionale $\varphi$ con $\varphi(b_1) = 2$, $\varphi(b_2) = 0$, $\varphi(b_3) = -1$ nella base duale.
:::
