---
title: Il processo di Gram-Schmidt
source: content/A1-linear-algebra/10-orthogonality/05-gram-schmidt.md
source_hash: "c5e0ae0c"
translator: agent
reviewed_by: ""
---

Le formule delle due sezioni precedenti sono brevi quando la base è ortonormale. Ma le basi che si incontrano in pratica sono raramente ortonormali: le colonne di una matrice, i monomi $1, x, x^2$, le soluzioni speciali di un sistema. Questa sezione trasforma qualsiasi base in una base ortonormale dello stesso spazio, un vettore alla volta. Ogni passo è una proiezione: dal vettore successivo si toglie la sua proiezione sul sottospazio generato dai vettori già costruiti e si riduce a lunghezza 1 ciò che resta.

## Il processo su tre vettori

Prendiamo $\mathbf{a}_1 = (1, 1, 0)$, $\mathbf{a}_2 = (1, 0, 1)$ e $\mathbf{a}_3 = (0, 1, 1)$ in $\mathbb{R}^3$. La @fig:gram-schmidt-steps mostra i tre passi.

Passo 1. Riduciamo $\mathbf{a}_1$ a lunghezza 1: $\mathbf{q}_1 = \mathbf{a}_1 / \sqrt2 = (1, 1, 0)/\sqrt2$.

Passo 2. Togliamo da $\mathbf{a}_2$ la sua proiezione sulla retta di $\mathbf{q}_1$. Poiché $\mathbf{a}_2 \cdot \mathbf{q}_1 = 1/\sqrt2$,
$$ \mathbf{v}_2 = \mathbf{a}_2 - (\mathbf{a}_2 \cdot \mathbf{q}_1)\mathbf{q}_1 = (1, 0, 1) - (\tfrac12, \tfrac12, 0) = (\tfrac12, -\tfrac12, 1) . $$
Verifica: $\mathbf{v}_2 \cdot \mathbf{q}_1 = 0$. Allora $\lVert \mathbf{v}_2 \rVert = \sqrt{3/2}$ e $\mathbf{q}_2 = \mathbf{v}_2 / \lVert \mathbf{v}_2 \rVert = (1, -1, 2)/\sqrt6$.

Passo 3. Togliamo da $\mathbf{a}_3$ la sua proiezione sul piano di $\mathbf{q}_1$ e $\mathbf{q}_2$. Poiché $\mathbf{a}_3 \cdot \mathbf{q}_1 = 1/\sqrt2$ e $\mathbf{a}_3 \cdot \mathbf{q}_2 = 1/\sqrt6$, la proiezione è $(\tfrac12, \tfrac12, 0) + \tfrac16(1, -1, 2) = (\tfrac23, \tfrac13, \tfrac13)$, e
$$ \mathbf{v}_3 = (0, 1, 1) - (\tfrac23, \tfrac13, \tfrac13) = (-\tfrac23, \tfrac23, \tfrac23) . $$
Allora $\lVert \mathbf{v}_3 \rVert = 2/\sqrt3$ e $\mathbf{q}_3 = (-1, 1, 1)/\sqrt3$. Puoi verificare che i tre vettori $\mathbf{q}_i$ sono ortonormali.

::: figure fig:gram-schmidt-steps {fig=a1-gram-schmidt-steps width=0.95}
Il processo di Gram-Schmidt su $\mathbf{a}_1 = (1, 1, 0)$, $\mathbf{a}_2 = (1, 0, 1)$, $\mathbf{a}_3 = (0, 1, 1)$. (a) Il primo vettore è ridotto a lunghezza 1. (b) Il secondo perde la sua proiezione sulla retta di $\mathbf{q}_1$, e ciò che resta è ortogonale a $\mathbf{q}_1$. (c) Il terzo perde la sua proiezione sul piano di $\mathbf{q}_1$ e $\mathbf{q}_2$, e ciò che resta è ortogonale al piano.
:::

## Il processo

::: algorithm alg:gram-schmidt (Gram-Schmidt)
1. dati: vettori linearmente indipendenti $\mathbf{a}_1, \dots, \mathbf{a}_n$ di uno spazio con prodotto interno
2. per $j = 1, \dots, n$:
3. | $\mathbf{v}_j \leftarrow \mathbf{a}_j$
4. | per $i = 1, \dots, j - 1$:
5. | | $r_{ij} \leftarrow \langle \mathbf{a}_j, \mathbf{q}_i \rangle$
6. | | $\mathbf{v}_j \leftarrow \mathbf{v}_j - r_{ij}\mathbf{q}_i$
7. | $r_{jj} \leftarrow \lVert \mathbf{v}_j \rVert$
8. | $\mathbf{q}_j \leftarrow \mathbf{v}_j / r_{jj}$
9. restituisci $\mathbf{q}_1, \dots, \mathbf{q}_n$ e i numeri $r_{ij}$
:::

I passi da 3 a 6 calcolano $\mathbf{v}_j = \mathbf{a}_j - \sum_{i<j} \langle \mathbf{a}_j, \mathbf{q}_i \rangle \mathbf{q}_i$, che è $\mathbf{a}_j$ meno la sua proiezione, l'@eq:orth-projection, su $\operatorname{span}(\mathbf{q}_1, \dots, \mathbf{q}_{j-1})$. Questo è il **processo di Gram-Schmidt**.

::: theorem thm:gram-schmidt (Gram-Schmidt)
Siano $\mathbf{a}_1, \dots, \mathbf{a}_n$ vettori linearmente indipendenti di uno spazio con prodotto interno. Allora ogni $r_{jj}$ dell'@alg:gram-schmidt è positivo, i vettori $\mathbf{q}_1, \dots, \mathbf{q}_n$ sono ortonormali e
$$ \operatorname{span}(\mathbf{q}_1, \dots, \mathbf{q}_j) = \operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_j) \quad\text{per } j = 1, \dots, n . $$ {#eq:orth-gs-span}
:::

::: proof
Usiamo l'induzione su $j$. Supponiamo che $\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$ siano ortonormali e che il loro sottospazio generato $S$ sia $\operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_{j-1})$; per $j = 1$ la lista è vuota e $S = \{\mathbf{0}\}$.

Il vettore $\mathbf{v}_j$ non è $\mathbf{0}$. Altrimenti $\mathbf{a}_j = \sum_{i<j} r_{ij}\mathbf{q}_i$ starebbe in $S = \operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_{j-1})$, e gli $\mathbf{a}$ sarebbero dipendenti per la @prop:independence-criterion. Quindi $r_{jj} = \lVert \mathbf{v}_j \rVert > 0$, e $\mathbf{q}_j$ è un versore.

Per $k < j$, poiché nella somma resta solo il termine $i = k$,
$$ \langle \mathbf{v}_j, \mathbf{q}_k \rangle = \langle \mathbf{a}_j, \mathbf{q}_k \rangle - \sum_{i<j} \langle \mathbf{a}_j, \mathbf{q}_i \rangle \langle \mathbf{q}_i, \mathbf{q}_k \rangle = \langle \mathbf{a}_j, \mathbf{q}_k \rangle - \langle \mathbf{a}_j, \mathbf{q}_k \rangle = 0 . $$
Quindi $\mathbf{q}_j$ è ortogonale a $\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$, e $\mathbf{q}_1, \dots, \mathbf{q}_j$ sono ortonormali.

Per i sottospazi generati: $\mathbf{q}_j = (\mathbf{a}_j - \sum_{i<j} r_{ij}\mathbf{q}_i)/r_{jj}$ è una combinazione di $\mathbf{a}_j$ e di vettori di $S$, quindi appartiene a $\operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_j)$. Viceversa, $\mathbf{a}_j = r_{1j}\mathbf{q}_1 + \dots + r_{j-1,j}\mathbf{q}_{j-1} + r_{jj}\mathbf{q}_j$ appartiene a $\operatorname{span}(\mathbf{q}_1, \dots, \mathbf{q}_j)$. Ciascun sottospazio generato contiene i vettori dell'altro, quindi i due sottospazi generati sono uguali.
:::

::: lean thm:gram-schmidt
:::

La dimostrazione dice qualcosa di più dell'enunciato: il processo sa anche scoprire la dipendenza. Se i vettori dati sono dipendenti, qualche $\mathbf{v}_j$ è $\mathbf{0}$, e il primo $j$ di questo tipo indica il primo $\mathbf{a}_j$ che appartiene al sottospazio generato dai vettori che lo precedono.

::: corollary cor:orth-basis-exists (Esistenza di basi ortonormali)
Ogni spazio con prodotto interno $V$ di dimensione finita ammette una base ortonormale. Ogni lista ortonormale di $V$ si estende a una base ortonormale di $V$.
:::

::: proof
Applichiamo il processo a una base di $V$. Per il @thm:gram-schmidt il risultato è una lista ortonormale con lo stesso sottospazio generato $V$, quindi è una base ortonormale. Per la seconda affermazione, siano $\mathbf{q}_1, \dots, \mathbf{q}_k$ ortonormali. Per il @thm:orthogonal-independent la lista è linearmente indipendente, e per il @thm:basis-exists si estende a una base $\mathbf{q}_1, \dots, \mathbf{q}_k, \mathbf{a}_{k+1}, \dots, \mathbf{a}_n$ di $V$. Applichiamo il processo. Per $j \le k$, il vettore $\mathbf{q}_j$ è ortogonale a quelli che lo precedono, quindi $\mathbf{v}_j = \mathbf{q}_j$ e il processo lo lascia invariato. Il risultato è una base ortonormale che inizia con $\mathbf{q}_1, \dots, \mathbf{q}_k$.
:::

Ora il @thm:complement si estende da $\mathbb{R}^n$ a ogni spazio con prodotto interno di dimensione finita.

::: corollary cor:orth-complement-any (Complementi in uno spazio qualsiasi di dimensione finita)
Sia $W$ un sottospazio di uno spazio con prodotto interno $V$ di dimensione finita. Allora ogni $\mathbf{b}$ in $V$ ha una proiezione ortogonale su $W$, e
$$ V = W \oplus W^{\perp}, \qquad \dim W + \dim W^{\perp} = \dim V, \qquad (W^{\perp})^{\perp} = W . $$
:::

::: proof
Il sottospazio $W$ hdi dimensione finita per la @prop:subspace-dimension, e il prodotto interno di $V$ induce un prodotto interno su $W$. Per il @cor:orth-basis-exists, $W$ ha una base ortonormale, e la @prop:orth-projection-formula dà la proiezione $\mathbf{p}$ di ogni $\mathbf{b}$. Allora $\mathbf{b} = \mathbf{p} + (\mathbf{b} - \mathbf{p})$ con $\mathbf{p}$ in $W$ e $\mathbf{b} - \mathbf{p}$ in $W^{\perp}$, quindi $W + W^{\perp} = V$. La somma è diretta per il @thm:direct-sum-criterion, poiché $W \cap W^{\perp} = \{\mathbf{0}\}$, e il @thm:dimension-of-sum dà $\dim W + \dim W^{\perp} = \dim V$. L'ultima affermazione segue dalla seconda come nella dimostrazione del @thm:complement.
:::

## La fattorizzazione $A = QR$

Siano i vettori $\mathbf{a}_j$ le colonne di una matrice $A$ di dimensioni $m \times n$, con il prodotto scalare standard. L'ultima riga della dimostrazione del @thm:gram-schmidt dice che la colonna $j$ di $A$ è una combinazione delle prime $j$ colonne $\mathbf{q}_i$:
$$ \mathbf{a}_j = r_{1j}\mathbf{q}_1 + r_{2j}\mathbf{q}_2 + \dots + r_{jj}\mathbf{q}_j . $$
In forma matriciale, questo è $A = QR$, dove $Q$ ha per colonne i vettori $\mathbf{q}_j$ e la colonna $j$ di $R$ contiene i pesi $r_{1j}, \dots, r_{jj}$ seguiti da zeri, come mostra la @fig:qr-columns.

::: definition def:qr-factorization (Fattorizzazione QR)
Una **fattorizzazione QR** di una matrice $A$ di dimensioni $m \times n$ è un prodotto $A = QR$ in cui la matrice $Q$ di dimensioni $m \times n$ ha colonne ortonormali e la matrice $R$ di dimensioni $n \times n$ è triangolare superiore.
:::

::: figure fig:qr-columns {fig=a1-qr-columns width=0.8}
Le forme in $A = QR$ per una matrice $5 \times 3$. La colonna 2 di $A$ è $r_{12}\mathbf{q}_1 + r_{22}\mathbf{q}_2$: usa solo le prime due colonne di $Q$, perché gli elementi di $R$ sotto la diagonale sono 0.
:::

::: theorem thm:qr (Fattorizzazione QR)
Sia $A$ una matrice $m \times n$ a colonne linearmente indipendenti. Allora esiste una e una sola fattorizzazione $A = QR$ in cui $Q$ è una matrice $m \times n$ a colonne ortonormali e $R$ è una matrice $n \times n$ triangolare superiore con elementi diagonali positivi. Il processo di Gram-Schmidt sulle colonne di $A$ la fornisce.
:::

::: proof
Il @thm:gram-schmidt fornisce $Q$ a colonne ortonormali e i numeri $r_{ij}$ per $i \le j$, con $r_{jj} > 0$, e l'equazione qui sopra dà $A = QR$.

Per l'unicità, supponiamo che $A = QR$ sia una fattorizzazione di questo tipo, con colonne $\mathbf{q}_j$ di $Q$. Dimostriamo per induzione su $j$ che le colonne $j$ di $Q$ e di $R$ sono quelle del processo. La colonna $j$ di $A = QR$ dà $\mathbf{a}_j = \sum_{i \le j} r_{ij}\mathbf{q}_i$. Supponiamo che $\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$ siano i vettori del processo. Il prodotto scalare con $\mathbf{q}_i$ per $i < j$ dà $r_{ij} = \mathbf{a}_j \cdot \mathbf{q}_i$, il numero del passo 5. Allora $r_{jj}\mathbf{q}_j = \mathbf{a}_j - \sum_{i<j} r_{ij}\mathbf{q}_i = \mathbf{v}_j$. Un versore $\mathbf{q}_j$ e un numero $r_{jj} > 0$ con $r_{jj}\mathbf{q}_j = \mathbf{v}_j$ devono essere $r_{jj} = \lVert \mathbf{v}_j \rVert$ e $\mathbf{q}_j = \mathbf{v}_j / \lVert \mathbf{v}_j \rVert$.
:::

::: lean thm:qr
:::

::: example ex:orth-qr (La fattorizzazione QR dell'esempio)
Per le colonne $(1, 1, 0)$, $(1, 0, 1)$, $(0, 1, 1)$ i numeri dei tre passi qui sopra danno
$$ \begin{bmatrix} 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix} = \begin{bmatrix} 1/\sqrt2 & 1/\sqrt6 & -1/\sqrt3 \\ 1/\sqrt2 & -1/\sqrt6 & 1/\sqrt3 \\ 0 & 2/\sqrt6 & 1/\sqrt3 \end{bmatrix} \begin{bmatrix} \sqrt2 & 1/\sqrt2 & 1/\sqrt2 \\ 0 & \sqrt{3/2} & 1/\sqrt6 \\ 0 & 0 & 2/\sqrt3 \end{bmatrix} . $$
Verifichiamo la colonna 2: $\tfrac{1}{\sqrt2}\mathbf{q}_1 + \sqrt{\tfrac32}\,\mathbf{q}_2 = (\tfrac12, \tfrac12, 0) + (\tfrac12, -\tfrac12, 1) = (1, 0, 1)$. Poiché $Q^{\mathsf T}Q = I$, puoi ottenere anche $R$ come $R = Q^{\mathsf T}A$ una volta nota $Q$.
:::

La fattorizzazione dà la proiezione su $C(A)$ in una forma che non richiede l'inversa. Per l'@eq:orth-gs-span le colonne di $Q$ generano $C(A)$, quindi la matrice di proiezione è $QQ^{\mathsf T}$. E le equazioni normali @eq:orth-normal-equations diventano $R^{\mathsf T}Q^{\mathsf T}QR\hat{\mathbf{x}} = R^{\mathsf T}Q^{\mathsf T}\mathbf{b}$, cioè $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$, un sistema triangolare che si risolve con la sostituzione all'indietro. Il Capitolo 11 usa questo fatto.

## Gram-Schmidt in Go

La funzione Go `Classical` del pacchetto `qr` implementa l'@alg:gram-schmidt sulle colonne di una matrice. Memorizza i vettori $\mathbf{q}_j$ nelle colonne di `q` e i numeri $r_{ij}$ in `r`, e restituisce l'errore `ErrDependent` quando qualche $\mathbf{v}_j$ è esattamente $\mathbf{0}$.

```go file=examples/A1/qr/gramschmidt.go region=classical
for j := 0; j < n; j++ {
    aj := Column(a, j)
    v := Column(a, j)
    for i := 0; i < j; i++ {
        qi := Column(q, i)
        r[i][j] = Dot(qi, aj) // the coordinate of a_j along q_i
        for k := range v {
            v[k] -= r[i][j] * qi[k]
        }
    }
    r[j][j] = Norm(v) // what is left of a_j is orthogonal to q_1, ..., q_{j-1}
    if r[j][j] == 0 {
        return nil, nil, ErrDependent
    }
    for k := range v {
        q[k][j] = v[k] / r[j][j]
    }
}
```

C'è un secondo modo per calcolare gli stessi numeri. Nel passo 5 si prende il prodotto interno di $\mathbf{q}_i$ con il vettore $\mathbf{v}_j$ com'è in quel momento, non con $\mathbf{a}_j$. A quel momento $\mathbf{v}_j = \mathbf{a}_j - \sum_{l<i} r_{lj}\mathbf{q}_l$, e ogni $\mathbf{q}_l$ con $l < i$ è ortogonale a $\mathbf{q}_i$, quindi $\langle \mathbf{v}_j, \mathbf{q}_i \rangle = \langle \mathbf{a}_j, \mathbf{q}_i \rangle$. Con aritmetica esatta le due versioni danno le stesse $Q$ e $R$. La seconda è il processo di [Gram-Schmidt modificato]{.idx}, e la funzione `Modified` cambia solo il ciclo interno:

```go file=examples/A1/qr/gramschmidt.go region=modified
r[i][j] = Dot(qi, v) // v, not a_j: the part along q_1, ..., q_{i-1} is gone
for k := range v {
    v[k] -= r[i][j] * qi[k]
}
```

In virgola mobile i due processi danno risultati diversi. Ogni $\mathbf{q}_i$ calcolato è ortogonale agli altri solo entro gli errori di arrotondamento. La versione classica prende le coordinate di $\mathbf{a}_j$ rispetto a tutti questi vettori in una volta sola, e gli errori nella loro ortogonalità passano per intero in $\mathbf{v}_j$. La versione modificata toglie ogni parte dal vettore che resta, quindi rimuove di nuovo la parte che un errore precedente ha reintrodotto. La @fig:loss-of-orthogonality nella @sec:householder misura la differenza.

::: pitfall pit:orth-gs-order
Il risultato dipende dall'ordine dei vettori. Il primo vettore $\mathbf{q}_1$ è sempre $\mathbf{a}_1 / \lVert \mathbf{a}_1 \rVert$, e il processo non cambia mai la direzione del primo vettore. Per $(1, 0, 1)$, $(1, 1, 0)$, $(0, 1, 1)$, il vettore $\mathbf{q}_1$ è $(1, 0, 1)/\sqrt2$, che non è uno dei $\mathbf{q}_i$ qui sopra. Solo i sottospazi generati, l'@eq:orth-gs-span, sono determinati dalla lista.
:::

::: pitfall pit:orth-gs-normalize
Nel passo 5 i vettori $\mathbf{q}_i$ devono avere lunghezza 1. Se ometti la normalizzazione nel passo 8 e progetti sui vettori $\mathbf{v}_i$, devi dividere per $\langle \mathbf{v}_i, \mathbf{v}_i \rangle$, come nella @prop:orth-coordinates. Senza la divisione il risultato non è ortogonale.
:::

::: check chk:gram-schmidt
1. Applica il processo a $(3, 4)$ e $(1, 0)$ in $\mathbb{R}^2$.
2. Applica il processo a $1$ e $x$ con $\langle f, g \rangle = \int_0^1 f g \, dx$.
3. Le colonne di $A$ sono già ortonormali. Quali sono $Q$ e $R$ in $A = QR$?
:::
