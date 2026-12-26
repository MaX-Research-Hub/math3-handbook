---
title: La forma di Jordan
source: content/A4-rings/10-canonical-forms/05-canf-jordan.md
source_hash: "00af12c8"
translator: agent
reviewed_by: ""
---

Quando il polinomio caratteristico si spezza, ogni divisore elementare è una potenza $(x - \lambda)^e$, e ogni addendo $F[x]/((x - \lambda)^e)$ ha una base in cui $x$ agisce come un blocco di Jordan. Questo dà la forma di Jordan di A2, Capitolo 6, a partire dal teorema di struttura.

::: theorem thm:canf-jordan (La forma di Jordan dai divisori elementari)
Sia $A$ una matrice $n \times n$ su un campo $F$, e supponiamo che $\chi_A$ si spezzi su $F$. Allora ogni divisore elementare di $A$ è della forma $(x - \lambda)^e$ per un autovalore $\lambda$ e un $e \geq 1$, e $A$ è simile alla somma diretta dei [[jordan-block|blocchi di Jordan]] $J_e(\lambda)$, uno per ogni divisore elementare $(x - \lambda)^e$. Due somme dirette di questo tipo sono simili esattamente quando hanno gli stessi blocchi, a meno del loro ordine.
:::

::: proof
Il prodotto dei fattori invarianti è $\chi_A$, a meno di un elemento invertibile (@sec:canf-presentation), quindi i loro fattori irriducibili sono fattori di $\chi_A$. Poiché $\chi_A$ si spezza, si tratta degli $x - \lambda$ con $\chi_A(\lambda) = 0$. Quindi i divisori elementari sono potenze $(x - \lambda)^e$.

Per il @thm:snf-elementary, $V_A$ è la somma diretta dei moduli $F[x]/((x - \lambda)^e)$ sui rispettivi divisori elementari. In un addendo poniamo $b_j = (x - \lambda)^{e - j}$ per $j = 1, \dots, e$. Queste classi formano una base su $F$, poiché i polinomi $(x - \lambda)^{e-j}$ hanno gradi $0, \dots, e - 1$, come nel @lem:canf-companion-basis. Ora
$$ x b_j = \lambda b_j + (x - \lambda)^{e - j + 1} = \lambda b_j + b_{j-1}, $$
con $b_0 = (x - \lambda)^e = 0$ nel quoziente. Quindi la colonna $j$ della matrice di $x$ ha $\lambda$ sulla diagonale e $1$ immediatamente sopra. Questa è $J_e(\lambda)$. Le basi di tutti gli addendi insieme danno una base di $V_A$ in cui $x$, cioè $A$, ha la matrice a blocchi diagonali del teorema.

Per l'ultima affermazione, i divisori elementari del singolo blocco $J_e(\lambda)$ sono $(x - \lambda)^e$, come si vede leggendo al contrario la base qui sopra. Quindi i blocchi di una somma diretta danno i suoi divisori elementari, e il @thm:snf-uniqueness insieme al @thm:canf-similarity completa la dimostrazione.
:::

Su un campo algebricamente chiuso come $\mathbb{C}$, ogni $\chi_A$ si spezza, quindi ogni matrice ha una forma di Jordan. Il teorema dà l'esistenza della forma di Jordan (@thm:jor-existence) e la sua unicità (@thm:jor-uniqueness) come corollari. A2 costruiva catene di vettori all'interno di ogni autospazio generalizzato. Qui le catene sono le basi $b_1, \dots, b_e$, ed è il teorema di struttura a trovarle.

La dimostrazione dell'unicità nel Capitolo 9 conta anche i blocchi. Per $p = x - \lambda$, il numero $c_k(p) = \dim p^{k-1}T / p^k T$ di quella dimostrazione è una differenza di ranghi.

::: proposition prop:canf-block-count (Blocchi dai ranghi)
Sia $A$ una matrice $n \times n$ su un campo $F$, sia $\lambda \in F$, e sia $r_k = \operatorname{rank}\, (A - \lambda I)^k$, con $r_0 = n$. Allora il numero di divisori elementari $(x - \lambda)^e$ di $A$ con $e \geq k$ è $r_{k-1} - r_k$. Il numero di quelli con $e = k$ è $r_{k-1} - 2r_k + r_{k+1}$. Se $\chi_A$ si spezza, questi sono i numeri di blocchi $J_e(\lambda)$ della forma di Jordan con $e \geq k$ e con $e = k$.
:::

::: proof
Sia $p = x - \lambda$. In $V_A$, il sottomodulo $p^k V_A$ è l'immagine di $(A - \lambda I)^k$, di dimensione $r_k$ su $F$. Dunque
$$ \dim_F\, p^{k-1}V_A / p^k V_A = r_{k-1} - r_k . $$
Qui $F[x]/(p) \cong F$ tramite $f \mapsto f(\lambda)$, quindi questo è il numero $c_k(p)$ nella dimostrazione del @thm:snf-uniqueness. Quella dimostrazione ha mostrato che $c_k(p)$ è il numero di divisori elementari $p^e$ con $e \geq k$. Il numero di quelli con $e = k$ è $c_k(p) - c_{k+1}(p)$. L'ultima affermazione è il @thm:canf-jordan.
:::

La proposizione vale su ogni campo e non richiede la forma di Jordan. A2 ha dimostrato lo stesso conteggio (@thm:jor-uniqueness) restringendo $A - \lambda I$ all'autospazio generalizzato. I ranghi diminuiscono al crescere di $k$, e smettono di diminuire all'esponente di $x - \lambda$ in $m_A$.

::: example ex:canf-ranks (Leggere i blocchi dai ranghi)
Sia
$$ A = \begin{pmatrix} 0 & 1 & -1 & 0 \\ -2 & 3 & -1 & 0 \\ 2 & -1 & 3 & 0 \\ 1 & 1 & -1 & -1 \end{pmatrix} . $$
I suoi fattori invarianti sono $x - 2$ e $(x - 2)^2(x + 1)$, quindi $\chi_A = (x - 2)^3(x + 1)$. Per $\lambda = 2$,
$$ A - 2I = \begin{pmatrix} -2 & 1 & -1 & 0 \\ -2 & 1 & -1 & 0 \\ 2 & -1 & 1 & 0 \\ 1 & 1 & -1 & -3 \end{pmatrix}, \qquad (A - 2I)^2 = \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ -9 & 0 & 0 & 9 \end{pmatrix} , $$
e un breve calcolo dà $(A - 2I)^3 = -3(A - 2I)^2$. Quindi i ranghi sono $r_0, r_1, r_2, r_3 = 4, 2, 1, 1$. I cali $2, 1, 0$ dicono: due blocchi di dimensione almeno $1$, uno di dimensione almeno $2$, e nessuno di dimensione almeno $3$. Quindi i blocchi per $2$ sono $J_2(2)$ e $J_1(2)$. Per $\lambda = -1$ i ranghi sono $4, 3, 3$, quindi c'è un blocco $J_1(-1)$. La forma di Jordan è $J_2(2) \oplus J_1(2) \oplus J_1(-1)$, con divisori elementari $(x - 2)^2$, $x - 2$ e $x + 1$. La @fig:canf-ranks mostra i ranghi per $\lambda = 2$.
:::

::: figure fig:canf-ranks {fig=a4-canf-ranks width=0.8}
I ranghi $r_k$ di $(A - 2I)^k$ per la matrice dell'@ex:canf-ranks, per $k = 0, 1, 2, 3$. I cali tra i valori consecutivi, $2$, $1$ e $0$, sono i numeri di blocchi di Jordan per l'autovalore $2$ di dimensione almeno $1$, $2$ e $3$.
:::

Per una matrice nilpotente tutti i divisori elementari sono potenze di $x$. un elenco di dimensioni di blocchi $e_1 \geq e_2 \geq \dots$ con somma $n$ è una partizione di $n$, e la disegniamo come un diagramma con una riga di $e_i$ caselle per ogni blocco. La colonna $k$ del diagramma ha $r_{k-1} - r_k$ caselle. Quindi le righe sono i blocchi, e le colonne sono i cali di rango, come nella @fig:canf-jordan-blocks. Le classi di similitudine delle matrici nilpotenti $n \times n$ corrispondono alle partizioni di $n$ (@cor:jor-nilpotent-classes). Questo diagramma è il [[dot-diagram|diagramma a punti]] di A2, girato di lato.

::: figure fig:canf-jordan-blocks {fig=a4-canf-jordan-blocks width=0.9}
A sinistra: la matrice nilpotente $N = J_3(0) \oplus J_1(0) \oplus J_1(0) \oplus J_1(0)$, di dimensioni $6 \times 6$, con i suoi blocchi ombreggiati. A destra: il diagramma delle dimensioni dei blocchi $3, 1, 1, 1$, una riga per ogni blocco. I ranghi di $N^0, N^1, N^2, N^3$ sono $6, 2, 1, 0$, e i cali $4, 1, 1$ sono le lunghezze delle colonne.
:::

Il metodo dei ranghi richiede gli autovalori in $F$. Su $\mathbb{Q}$ troviamo le radici razionali di $m_A = d_s$ con il teorema delle radici razionali. Per ogni radice $\lambda$, calcoliamo i ranghi di $(A - \lambda I)^k$ finché non diminuiscono più, e leggiamo i blocchi.

::: algorithm alg:canf-jordan (La forma di Jordan sui razionali)
Ingressi: una matrice $A$, di dimensioni $n \times n$, su $\mathbb{Q}$. Output: i blocchi di Jordan di $A$ per i suoi autovalori razionali, e se riempiono $\mathbb{Q}^n$.

1. trova i fattori invarianti di $A$ con l'@alg:canf-rational, e le radici razionali dell'ultimo, $d_s = m_A$
2. per ogni radice $\lambda$
3. | $r_0 \gets n$, $k \gets 1$
4. | $r_k \gets \operatorname{rank}\, (A - \lambda I)^k$; se $r_k < r_{k-1}$, aumenta $k$ e ripeti il passo 4
5. | per ogni $k$, aggiungi $(r_{k-1} - r_k) - (r_k - r_{k+1})$ blocchi $J_k(\lambda)$
6. restituisci i blocchi, e se le loro dimensioni hanno somma $n$
:::

Le dimensioni hanno somma $n$ esattamente quando $\chi_A$ si spezza su $\mathbb{Q}$. I test del pacchetto costruiscono somme dirette casuali di blocchi di Jordan con autovalori piccoli, le nascondono con una similitudine casuale, e verificano che l'algoritmo ritrovi i blocchi. Confrontano anche il risultato con i divisori elementari letti dai fattori invarianti.

```go file=examples/A4/canonical/jordan.go region=jordan
// Jordan returns the Jordan blocks of a, for each rational root lambda of
// the minimal polynomial in increasing order and with the larger blocks
// first. The number of blocks of size at least k is r_{k-1} - r_k, where r_k
// is the rank of (a - lambda I)^k. The second result is false when the
// sizes add up to less than n, that is when the characteristic polynomial
// of a does not split over Q; then the blocks cover only the part of Q^n
// that belongs to the rational eigenvalues.
func Jordan(a Matrix) ([]Block, bool) {
    n := len(a)
    ds := InvariantFactors(a)
    var blocks []Block
    total := 0
    for _, lam := range RationalRoots(ds[len(ds)-1]) {
        b := Zero(n) // b = a - lambda I
        for i := range n {
            for j := range n {
                b[i][j].Set(a[i][j])
            }
            b[i][i].Sub(b[i][i], lam)
        }
        ranks := []int{n}
        power := b
        for {
            r := Rank(power)
            if r == ranks[len(ranks)-1] {
                break
            }
            ranks = append(ranks, r)
            power = Mul(power, b)
        }
        // atLeast[k] = r_{k-1} - r_k blocks have size at least k.
        atLeast := make([]int, len(ranks)+1)
        for k := 1; k < len(ranks); k++ {
            atLeast[k] = ranks[k-1] - ranks[k]
        }
        for k := len(ranks) - 1; k >= 1; k-- {
            for range atLeast[k] - atLeast[k+1] {
                blocks = append(blocks, Block{Lambda: lam, Size: k})
                total += k
            }
        }
    }
    return blocks, total == n
}
```

Quando $\chi_A$ non si spezza, $A$ non ha forma di Jordan su $F$, ma ne ha una su un campo più grande in cui $\chi_A$ si spezza. I blocchi sul campo più grande formano la forma di Jordan di $A$ su di esso, e per la @prop:canf-field-extension la forma razionale resta la stessa.

::: example ex:canf-field-change (Una matrice reale con forma di Jordan complessa)
La matrice $A = \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$ dell'@ex:canf-field-extension ha $\chi_A = x^2 - 2x + 2$, senza radici reali. Non ha autovettori reali: ruota ogni vettore di $\mathbb{R}^2$ di $45$ gradi e lo dilata di $\sqrt{2}$. Su $\mathbb{C}$, i divisori elementari sono $x - (1 + i)$ e $x - (1 - i)$, quindi la forma di Jordan è $\operatorname{diag}(1 + i, 1 - i)$, con autovettori $(1, -i)$ e $(1, i)$. La @fig:canf-field-change mostra i due punti di vista. La [[real-jordan-form|forma di Jordan reale]] di A2 (@thm:jor-real) mantiene la matrice reale usando $C(x^2 - 2x + 2)$ o un blocco di rotazione al posto dei due blocchi complessi.
:::

::: figure fig:canf-field-change {fig=a4-canf-field-change width=0.9}
La matrice reale $A$ dell'@ex:canf-field-change. A sinistra: $A$ che agisce su $\mathbb{R}^2$, ruotando ogni vettore di $45$ gradi e dilatandolo di $\sqrt{2}$, quindi nessuna retta per $0$ viene mandata in sé. A destra: i suoi autovalori $1 + i$ e $1 - i$ nel piano complesso, che danno la forma di Jordan $\operatorname{diag}(1 + i, 1 - i)$ su $\mathbb{C}$.
:::

::: check chk:canf-jordan
1. Una matrice su $\mathbb{C}$ ha divisori elementari $(x - 3)^2$, $x - 3$ e $(x + 1)^3$. Scrivi la sua forma di Jordan e i suoi fattori invarianti.
2. Per una matrice nilpotente $5 \times 5$, i ranghi di $N^k$ sono $5, 2, 0$. Trova le dimensioni dei blocchi.
3. Spiega perché $r_{k-1} - r_k$ non aumenta mai al crescere di $k$.
:::
