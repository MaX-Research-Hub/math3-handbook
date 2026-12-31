---
title: Calcolo
source: content/G9-differential-topology/08-cobordism/07-cobd-computing.md
source_hash: "e4a9927d"
translator: agent
reviewed_by: ""
---

La segnatura di una forma, la dimensione di un gruppo di cobordismo e la classe di un prodotto di spazi proiettivi sono tutti facili da calcolare, se si calcola con numeri esatti. Una segnatura ricavata da autovalori in virgola mobile è un'ipotesi quando un autovalore è vicino a $0$.

## La segnatura di una forma intera

Una forma è data da una matrice simmetrica $A$ a interi. Un cambio di base sostituisce $A$ con $C^\top A C$ e, per il teorema d'inerzia (@thm:form-sylvester), i segni sulla diagonale non dipendono dal modo in cui si diagonalizza $A$.

::: algorithm alg:cobd-signature (Segnatura per riduzione esatta)
*Input.* Una matrice simmetrica $A$ a interi.

*Procedura.* Lavora con numeri razionali. Ripeti finché la matrice non è vuota oppure $0$:

1. Se un elemento diagonale $a_{rr}$ non è $0$, prendilo come pivot. Se la diagonale è $0$ e $a_{rc} \neq 0$, aggiungi il vettore di base $c$ al vettore di base $r$. Allora $a_{rr} = 2a_{rc} \neq 0$ è il pivot.
2. Conta il segno del pivot.
3. Per ogni $i \neq r$ aggiungi $-a_{ir}/a_{rr}$ volte il vettore di base $r$ al vettore di base $i$. Ora la riga $r$ e la colonna $r$ sono nulle fuori dalla diagonale. Cancellale.

*Output.* Il numero dei pivot positivi e quello dei pivot negativi.
:::

*Perché è corretto.* Ogni passo è un cambio di base su $\mathbb{Q}$, fatto nelle righe e nelle colonne. Alla fine la matrice è diagonale, con i pivot e con degli zeri. Per una matrice con $n$ righe, i passi sulle righe richiedono circa $n^3/3$ moltiplicazioni. Il programma esegue anche i passi sulle colonne, quindi richiede circa $2n^3/3$. I numeratori e i denominatori sono limitati da minori di $A$, così restano di dimensione moderata.

```go file=examples/G9/cobordism/signature.go region=signature
// Signature returns the numbers of positive and of negative squares of the
// quadratic form with the symmetric matrix a. Their sum is the rank.
func Signature(a [][]int64) (pos, neg int, err error) {
    q, err := rational(a)
    if err != nil {
        return 0, 0, err
    }
    for len(q) > 0 {
        r, c := pivot(q)
        if r < 0 {
            return pos, neg, nil
        }
        if r != c {
            add(q, r, c, big.NewRat(1, 1))
        }
        p := q[r][r]
        if p.Sign() > 0 {
            pos++
        } else {
            neg++
        }
        for i := range q {
            if i != r {
                m := new(big.Rat).Quo(q[i][r], p)
                add(q, i, r, m.Neg(m))
            }
        }
        q = remove(q, r)
    }
    return pos, neg, nil
}

// pivot returns the place of a diagonal entry that is not 0. If there is
// none, it returns the place of another entry that is not 0, or -1, -1.
func pivot(q [][]*big.Rat) (r, c int) {
    r, c = -1, -1
    for i := range q {
        if q[i][i].Sign() != 0 {
            return i, i
        }
        for j := range i {
            if q[i][j].Sign() != 0 {
                r, c = i, j
            }
        }
    }
    return r, c
}

// add replaces the basis vector i by itself plus m times the basis vector j:
// first in the rows, then in the columns.
func add(q [][]*big.Rat, i, j int, m *big.Rat) {
    for k := range q {
        q[i][k] = new(big.Rat).Add(q[i][k], new(big.Rat).Mul(m, q[j][k]))
    }
    for k := range q {
        q[k][i] = new(big.Rat).Add(q[k][i], new(big.Rat).Mul(m, q[k][j]))
    }
}
```

::: example ex:cobd-signature (Tre forme piccole)
Per $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ la diagonale è $0$. Il passo 1 aggiunge il secondo vettore al primo e dà $\begin{pmatrix} 2 & 1 \\ 1 & 0 \end{pmatrix}$. I pivot sono $2$ e $-\tfrac12$, quindi la segnatura è $0$. Per
$$ A = \begin{pmatrix} 0 & 1 & 2 \\ 1 & 0 & 3 \\ 2 & 3 & 1 \end{pmatrix} $$
il primo pivot è $1$, nell'angolo in basso. Il resto è $\begin{pmatrix} -4 & -5 \\ -5 & -9 \end{pmatrix}$, con pivot $-4$ e $-\tfrac{11}{4}$. La segnatura è $-1$. Il determinante è il prodotto $1 \cdot (-4) \cdot (-\tfrac{11}{4}) = 11$, e questo è un controllo. Per la matrice $E_8$ dell'@ex:hndl-e8 tutti e otto i pivot sono positivi e la segnatura è $8$.
:::

I test del programma cambiano la base di 300 forme casuali con trasformazioni intere, e la segnatura resta la stessa. Verificano inoltre i prodotti e le somme del @thm:cobd-signature per 100 coppie di forme.

## Quanto sono grandi i gruppi?

Per il @thm:cobd-ring una base di $\mathfrak{N}_n$ è l'insieme dei monomi di grado $n$ negli $x_i$. Un monomio di questo tipo corrisponde a una partizione di $n$ in parti che non sono della forma $2^j - 1$. Il rango di $\Omega_{4k}$ è il numero $p(k)$ di tutte le partizioni di $k$. Le funzioni generatrici sono
$$ \sum_n \dim \mathfrak{N}_n \, t^n = \prod_{i \neq 2^j - 1} \frac{1}{1 - t^i} , \qquad \sum_k \operatorname{rank} \Omega_{4k} \, t^k = \prod_{i \geq 1} \frac{1}{1 - t^i} . $$ {#eq:cobd-ranks}

::: algorithm alg:cobd-ranks (Conteggio dei monomi)
*Input.* Un numero $n$ e l'elenco dei gradi dei generatori.

*Passi.* Parti dall'elenco $c = (1, 0, 0, \dots, 0)$ di lunghezza $n + 1$. Per ogni grado $d$ e per $m = d, d + 1, \dots, n$, in questo ordine, sostituisci $c_m$ con $c_m + c_{m-d}$.

*Output.* $c_m$ è il numero dei monomi di grado $m$, per $m \leq n$.
:::

*Perché è corretto.* Il ciclo interno moltiplica la serie di potenze $\sum c_m t^m$ per $1/(1 - t^d)$: il nuovo elenco $c'$ soddisfa $c'_m - c'_{m-d} = c_m$.

```go file=examples/G9/cobordism/rings.go region=ranks
// Monomials returns, for n = 0, ..., top, the number of monomials of degree n
// in generators that have the degrees in the list, one for each degree.
func Monomials(top int, degrees []int) []*big.Int {
    count := make([]*big.Int, top+1)
    for n := range count {
        count[n] = new(big.Int)
    }
    count[0].SetInt64(1)
    for _, d := range degrees {
        for n := d; n <= top; n++ {
            count[n].Add(count[n], count[n-d])
        }
    }
    return count
}
```

La tabella seguente mostra il risultato e la @fig:cobd-ranks lo rappresenta. I gruppi di indice dispari sono piccoli, poiché il primo generatore di indice dispari è $x_5$.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $\dim \mathfrak{N}_n$ | 1 | 0 | 1 | 0 | 2 | 1 | 3 | 1 | 5 | 3 | 8 | 5 | 12 |
| $\operatorname{rank} \Omega_n$ | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 3 |

::: figure fig:cobd-ranks {fig=g9-cobd-ranks width=0.9}
La dimensione di $\mathfrak{N}_n$ su $\mathbb{F}_2$ per $n \leq 12$. Le barre relative agli $n$ dispari sono disegnate nel secondo colore.
:::

Per $n = 6$ i tre monomi sono $x_6$, $x_4x_2$ e $x_2^3$. In dimensione $100$ ce ne sono già 2665125 e $\Omega_{100}$ ha rango $p(25) = 1958$.

## Combinazioni di spazi proiettivi

Un prodotto di spazi proiettivi complessi è un elemento di $\Omega_*$. Se un fattore è $\mathbb{C}P^m$ con $m$ dispari, questo fattore ha dimensione $4j + 2$, quindi ha ordine finito, e il prodotto è $0$ a meno di torsione. Gli altri prodotti sono monomi nei generatori $[\mathbb{C}P^{2k}]$ di $\Omega_* \otimes \mathbb{Q}$. Così, per confrontare due somme, si ordinano i fattori e si sommano i coefficienti.

```go file=examples/G9/cobordism/rings.go region=combination
// Term is an integer times a product of complex projective spaces. The list
// Factors has the complex dimensions of the factors.
type Term struct {
    Coeff   int64
    Factors []int
}

// Class returns the class of a sum of terms in the ring of Omega modulo
// torsion, as the coefficients of the monomials in the classes of CP^2, CP^4,
// and so on. The key of a monomial has one byte for each factor, in order.
func Class(sum []Term) map[string]int64 {
    class := map[string]int64{}
    for _, t := range sum {
        var key []byte
        torsion := false
        for _, m := range t.Factors {
            torsion = torsion || m%2 != 0
            if m > 0 {
                key = append(key, byte(m))
            }
        }
        if torsion {
            continue
        }
        sort.Slice(key, func(i, j int) bool { return key[i] < key[j] })
        class[string(key)] += t.Coeff
        if class[string(key)] == 0 {
            delete(class, string(key))
        }
    }
    return class
}
```

Per $\mathbb{C}P^2 \times \mathbb{C}P^2 - \mathbb{C}P^4$ la risposta ha due coefficienti, $1$ e $-1$. La segnatura è $0$, ma la classe non lo è. Questo si basa sul @thm:cobd-ring, che non abbiamo dimostrato, e i numeri di Pontryagin lo mostrano direttamente.

::: example ex:cobd-hp2 (La classe del piano quaternionico)
Le classi di Pontryagin di $\mathbb{C}P^m$ sono i coefficienti di $(1 + a^2)^{m+1}$, dove $a$ genera $H^2$ [@milnorstasheff1974, Sezione 15]. Per un prodotto si moltiplicano. Questo dà le prime due righe della tabella. La terza riga è il piano quaternionico $\mathbb{H}P^2$, con $p_1 = 2u$ e $p_2 = 7u^2$ per un generatore $u \in H^4$ [@milnorstasheff1974, Sezione 20].

| $M$ | $p_1^2$ | $p_2$ | $\frac{1}{45}(7p_2 - p_1^2)$ | $\sigma$ | $\chi$ |
|---|---|---|---|---|---|
| $\mathbb{C}P^2 \times \mathbb{C}P^2$ | 18 | 9 | 1 | 1 | 9 |
| $\mathbb{C}P^4$ | 25 | 10 | 1 | 1 | 5 |
| $\mathbb{H}P^2$ | 4 | 7 | 1 | 1 | 3 |

Il determinante $18 \cdot 10 - 9 \cdot 25 = -45$ non è $0$, quindi le prime due classi sono indipendenti. Formano una base di $\Omega_8 \otimes \mathbb{Q}$, che ha dimensione $2$. Ora risolvi $18x + 25y = 4$ e $9x + 10y = 7$. La soluzione è $x = 3$, $y = -2$, quindi
$$ [\mathbb{H}P^2] = 3 [\mathbb{C}P^2 \times \mathbb{C}P^2] - 2 [\mathbb{C}P^4] \quad \text{in } \Omega_8 \otimes \mathbb{Q} . $$ {#eq:cobd-hp2}
Le segnature coincidono: $1 = 3 - 2$. Quindi un multiplo della 8-varietà $\mathbb{H}P^2 \sqcup 2\,\mathbb{C}P^4 \sqcup 3\,(-\mathbb{C}P^2 \times \mathbb{C}P^2)$ è bordo di una 9-varietà compatta orientata. Nessuno deve disegnarla.
:::

::: check chk:cobd-computing
1. Trova la segnatura di $\begin{pmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix}$ con l'@alg:cobd-signature. La forma è non degenere?
2. Elenca i monomi che formano una base di $\mathfrak{N}_8$.
3. Il prodotto $\mathbb{C}P^1 \times \mathbb{C}P^3$ è zero in $\Omega_8 \otimes \mathbb{Q}$? Dai una ragione diretta per cui è zero anche in $\Omega_8$.
:::
