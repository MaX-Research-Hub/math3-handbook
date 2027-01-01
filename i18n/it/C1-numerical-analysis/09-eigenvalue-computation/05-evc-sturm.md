---
title: Matrici tridiagonali simmetriche, successioni di Sturm e Jacobi
source: content/C1-numerical-analysis/09-eigenvalue-computation/05-evc-sturm.md
source_hash: "829861b9"
translator: agent
reviewed_by: ""
---

Per una matrice reale simmetrica gli autovalori sono reali e ben condizionati (@cor:man-weyl), e il lavoro comincia con una riduzione. Le riflessioni di Householder del @thm:nla-hessenberg, applicate a una matrice $A$ simmetrica, producono una matrice Hessenberg simmetrica, che è tridiagonale. Sfruttando la simmetria, la riduzione costa circa $\frac{4}{3} n^{3}$ flop [@golubvanloan2013, Sezione 8.3]. Questa sezione conta gli autovalori della matrice tridiagonale senza calcolarli, e poi ritorna al metodo più antico di Jacobi, che opera sulla matrice piena.

## Il conteggio di Sturm

Sia $T$ tridiagonale simmetrica con diagonale $a_1, \dots, a_n$ e fuori diagonale $b_1, \dots, b_{n - 1}$, e sia $T_i$ il suo blocco principale $i \times i$.

::: definition def:evc-sturm (Successione di Sturm)
La **successione di Sturm** di $T$ nel punto $x$ è $q_0(x), q_1(x), \dots, q_n(x)$, dove $q_i(x) = \det(T_i - xI)$. Soddisfa
$$ q_0 = 1 , \qquad q_1 = a_1 - x , \qquad q_i = (a_i - x) \, q_{i - 1} - b_{i - 1}^{2} \, q_{i - 2} \quad (i \ge 2) . $$ {#eq:evc-sturm}
Il [conteggio di Sturm]{.idx} $\nu(x)$ è il numero di cambi di segno nella successione.
:::

::: lean def:evc-sturm
:::

La ricorrenza deriva dallo sviluppo di $\det(T_i - xI)$ lungo l'ultima riga. Ha la stessa forma della ricorrenza a tre termini dei polinomi ortogonali (@eq:bap-three-term), e questo non è casuale, come mostra la Sezione 6. In virgola mobile non calcoliamo i $q_i$, che vanno in overflow. Calcoliamo i rapporti $d_i = q_i / q_{i - 1}$, che sono i pivot dell'eliminazione gaussiana su $T - xI$:
$$ d_1 = a_1 - x , \qquad d_i = a_i - x - \frac{b_{i - 1}^{2}}{d_{i - 1}} . $$
La successione cambia di segno da $q_{i - 1}$ a $q_i$ esattamente quando $d_i < 0$, quindi $\nu(x)$ è il numero dei pivot negativi.

::: theorem thm:evc-sturm-count (Conteggio di Sturm) {lean="none: the proof needs Cauchy interlacing for the leading submatrices, which Mathlib does not have"}
Sia $T$ tridiagonale reale simmetrica e sia $x$ un numero reale con $q_i(x) \ne 0$ per $i = 1, \dots, n$. Allora $\nu(x)$ è il numero degli autovalori di $T$ minori di $x$.
:::

::: proof
Sia $\nu_i$ il numero degli autovalori di $T_i$ minori di $x$, e sia $\nu_0 = 0$. Poiché $q_i(x) = \prod (\mu - x)$ sul prodotto degli autovalori $\mu$ di $T_i$, e nessun fattore è nullo, il segno di $q_i(x)$ è $(-1)^{\nu_i}$. Ora $T_{i - 1}$ è $T_i$ con l'ultima riga e l'ultima colonna eliminate, quindi per il @cor:man-interlacing gli autovalori $\mu'_1 \le \dots \le \mu'_{i - 1}$ di $T_{i - 1}$ e $\mu_1 \le \dots \le \mu_i$ di $T_i$ soddisfano $\mu_j \le \mu'_j \le \mu_{j + 1}$. Sia $m = \nu_{i - 1}$. Se $m \ge 1$ allora $\mu_m \le \mu'_m < x$, quindi $\nu_i \ge m$. Se $m + 2 \le i$ allora $\mu_{m + 2} \ge \mu'_{m + 1} \ge x$, quindi $\nu_i \le m + 1$. Quindi $\nu_i - \nu_{i - 1}$ vale 0 oppure 1, e vale 1 esattamente quando $q_{i - 1}(x)$ e $q_i(x)$ hanno segni opposti. Sommando su $i$ ottieni $\nu_n = \nu(x)$.
:::

Esiste una seconda dimostrazione. L'eliminazione senza pivoting scrive $T - xI = L D L^{\mathsf T}$ con $D = \operatorname{diag}(d_1, \dots, d_n)$, e per il teorema di inerzia di Sylvester $D$ e $T - xI$ hanno lo stesso numero di autovalori negativi. Il codice gestisce un pivot nullo spostando $x$ di una quantità minima verso destra.

## Bisezione

Quindi il $k$-esimo autovalore più piccolo $\lambda_{(k)}$ è minore di $x$ esattamente quando $\nu(x) \ge k$. Si parte da un intervallo $[\ell, h]$ che contiene tutti gli autovalori, per esempio l'unione degli intervalli di Gershgorin (@thm:man-gershgorin), e lo si dimezza:

```go file=examples/C1/eigen/eigen.go region=sturm-bisect
for hi-lo > tol {
    mid := (lo + hi) / 2
    if mid <= lo || mid >= hi {
        break // the interval holds no more floating point numbers
    }
    if SturmCount(a, b, mid) >= k {
        hi = mid // at least k eigenvalues lie below mid
    } else {
        lo = mid
    }
}
```

Ogni passo costa $O(n)$ flop e fa guadagnare un bit, quindi circa 50 passi forniscono l'autovalore con precisione pari all'unità di arrotondamento rispetto a $\lVert T \rVert$. La @fig:evc-sturm mostra il conteggio come una scala a gradini che sale di uno a ogni autovalore, e i primi intervalli di bisezione per $\lambda_{(3)}$.

::: figure fig:evc-sturm {fig=c1-evc-sturm width=0.8}
Il conteggio di Sturm $\nu(x)$ per la matrice tridiagonale $6 \times 6$ con diagonale $(2, -1, 3, 0, 1, 4)$ e fuori diagonale 1. Sale di uno a ogni autovalore (tacche in colore). Le barre sotto l'asse sono i primi cinque intervalli di bisezione per il terzo autovalore $1.2245$, a partire dall'intervallo di Gershgorin $[-3, 5]$.
:::

Il conteggio calcolato è quello esatto per una matrice tridiagonale i cui elementi differiscono da quelli di $T$ di poche unità di arrotondamento in senso relativo. Quindi gli autovalori calcolati hanno errori dell'ordine di $u \lVert T \rVert$ [@parlett1998]. La bisezione ha tre ulteriori utilizzi. Trova solo gli autovalori in un dato intervallo, oppure solo $\lambda_{(k)}$. Autovalori diversi possono essere trovati in parallelo. Inoltre fornisce i buoni shift di cui l'iterazione inversa ha bisogno per gli autovettori (@pit:evc-rqi-target).

## Il metodo di Jacobi

Il **metodo degli autovalori di Jacobi** opera sulla matrice simmetrica piena [@jacobi1846]. Ogni passo è una rotazione $A \mapsto J^{\mathsf T} A J$ nel piano delle coordinate $p$ e $q$ che annulla $a_{pq}$, con l'angolo dell'@eq:jacobi-angle. A1 lo esegue nell'ordine ciclico (@alg:jacobi-eigen), e ogni passata su tutte le $n(n - 1)/2$ coppie è una [passata]{.idx}. Nella nostra versione in Go una passata è:

```go file=examples/C1/eigen/eigen.go region=jacobi-eig
for p := 0; p < n-1; p++ {
    for q := p + 1; q < n; q++ {
        if a[p][q] == 0 {
            continue
        }
        theta := (a[q][q] - a[p][p]) / (2 * a[p][q])
        t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1)) // the smaller root of t^2 + 2 theta t = 1
        if theta < 0 {
            t = -t
        }
        c := 1 / math.Sqrt(t*t+1)
        rotate(a, V, p, q, c, t*c) // A <- J^T A J makes a_pq zero
    }
}
```

Una rotazione successiva riempie elementi che una precedente ha annullato, quindi il metodo non termina. La misura del progresso è $\operatorname{off}(A)$, la norma di Frobenius della parte fuori diagonale.

::: proposition prop:evc-jacobi-off (Progresso di una rotazione di Jacobi) {lean="none: this library has no Jacobi rotation as a matrix yet, and the proof is a long computation"}
Una rotazione che annulla $a_{pq}$ dà $\operatorname{off}(A')^{2} = \operatorname{off}(A)^{2} - 2 a_{pq}^{2}$. Se $\lvert a_{pq} \rvert$ è l'elemento fuori diagonale di modulo massimo, allora
$$ \operatorname{off}(A')^{2} \le \Bigl( 1 - \frac{2}{n (n - 1)} \Bigr) \operatorname{off}(A)^{2} . $$ {#eq:evc-jacobi-off}
:::

::: proof
La norma di Frobenius non cambia sotto $A \mapsto J^{\mathsf T} A J$. La rotazione agisce sul blocco $2 \times 2$ nelle righe e colonne $p, q$ come una similarità, quindi nemmeno la norma di Frobenius di quel blocco cambia. I suoi elementi fuori diagonale passano da $a_{pq}$ a 0. Quindi $a_{pp}^{2} + a_{qq}^{2}$ cresce di $2 a_{pq}^{2}$. Gli altri elementi diagonali non cambiano, e il totale è fisso, quindi $\operatorname{off}^{2}$ diminuisce di $2 a_{pq}^{2}$. Ci sono $n(n - 1)$ elementi fuori diagonale, quindi $\operatorname{off}(A)^{2} \le n(n - 1) a_{pq}^{2}$ per quello di modulo massimo, il che dà l'@eq:evc-jacobi-off.
:::

Questa stima garantisce solo una convergenza lineare, con un fattore di circa $e^{-1/2}$ in $\operatorname{off}$ per ogni $n(n - 1)/2$ rotazioni. Cercare l'elemento di modulo massimo costa $O(n^{2})$, più della rotazione stessa, ed è per questo che si usa l'ordine ciclico. Quando $\operatorname{off}(A)$ è piccolo rispetto alle distanze tra gli autovalori, il metodo ciclico converge quadraticamente per passata [@wilkinson1965; @golubvanloan2013, Sezione 8.5]. La @fig:evc-jacobi mostra entrambe le fasi.

::: figure fig:evc-jacobi {fig=c1-evc-jacobi width=0.8}
$\operatorname{off}(A)$ dopo ogni rotazione del metodo di Jacobi ciclico, per una matrice simmetrica casuale $8 \times 8$; le linee tratteggiate indicano la fine delle passate di 28 rotazioni. Dopo ogni passata $\operatorname{off}(A)$ vale $5.4$, $2.6$, $0.29$, $8.4 \cdot 10^{-3}$, $1.5 \cdot 10^{-6}$ e $5 \cdot 10^{-14}$.
:::

Una passata costa circa $6 n^{3}$ moltiplicazioni con gli autovettori, e di solito servono da sei a dieci passate, quindi Jacobi è più lento della riduzione a forma tridiagonale seguita dal metodo QR. Sopravvive per due ragioni. Le sue rotazioni sono indipendenti a gruppi, il che si presta alle macchine parallele. Inoltre trova gli autovalori piccoli di alcune matrici con elevata precisione relativa, mentre il metodo QR dà solo precisione assoluta [@golubvanloan2013, Sezione 8.5].

::: check chk:evc-sturm
1. Calcola il conteggio di Sturm in $x = 0$ per la matrice tridiagonale con diagonale $(1, -2, 1)$ e fuori diagonale $(1, 1)$.
2. La bisezione parte da un intervallo di lunghezza 8. Quanti passi servono per ottenere un autovalore con precisione $10^{-10}$?
3. Una matrice simmetrica $3 \times 3$ ha $\operatorname{off}(A)^{2} = 6$ e l'elemento fuori diagonale di modulo massimo $a_{12} = \sqrt{2}$. Quanto vale $\operatorname{off}(A')^{2}$ dopo la rotazione nel piano $(1, 2)$?
:::
