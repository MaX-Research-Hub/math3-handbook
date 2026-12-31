---
title: Calcolo
source: content/G9-differential-topology/09-h-cobordism-theorem/09-hcob-computing.md
source_hash: "37c68f57"
translator: agent
reviewed_by: ""
---

La dimostrazione del @thm:hcob-basis dice che gli scorrimenti raggiungono ogni base. Un programma può trovare questi scorrimenti. In ingresso ha la matrice $D_{\lambda+1}$ di un cobordismo con manici di soli due indici. In uscita ha un elenco di scorrimenti che termina con la matrice identità. Una seconda funzione controlla l'elenco, così non serve fidarsi della prima.

## Dalla matrice all'elenco

Sia $W$ dotata di $c$ manici $g_1, \dots, g_c$ di indice $\lambda$ e $c$ manici $h_1, \dots, h_c$ di indice $\lambda + 1$, e di nessun altro. Se $W$ è un h-cobordismo, $\det D_{\lambda+1} = \pm 1$. La $i$-esima colonna corrisponde a $h_i$. Se $h_i$ scorre $|m|$ volte su $h_j$ con il segno di $m$, la colonna $i$ diventa la colonna $i$ più $m$ volte la colonna $j$.

::: algorithm alg:hcob-reduce (Scorrimenti fino alla matrice identità)
Ingresso: una matrice intera $c \times c$ $D$ con $\det D \neq 0$. Per ogni riga $k = 1, \dots, c$ esegui i Passi da 1 a 4.

1. Tra gli elementi $d_{kk}, \dots, d_{kc}$ scegli un elemento non nullo $d_{ks}$ di valore assoluto minimo.
2. Se $d_{ks}$ non divide tutti questi elementi, sottrai da ogni colonna $j \geq k$ con $j \neq s$ la colonna $s$, $q$ volte. Qui $q$ è il quoziente $d_{kj}/d_{ks}$, arrotondato verso $0$. Torna al Passo 1.
3. Sia $g = |d_{ks}|$. Se $k < c$, usa uno o due scorrimenti tra le colonne $k, \dots, c$ per portare $d_{kk}$ al valore $g$.
4. Sottrai multipli della colonna $k$ da tutte le altre colonne, in modo che gli altri elementi della riga $k$ siano compresi tra $0$ e $g - 1$.

Se alla fine $d_{cc} < 0$, cambia l'orientazione dell'ultimo manico.

Uscita: la nuova matrice, l'elenco degli scorrimenti e se l'orientazione è stata cambiata.
:::

*Perché è corretto.* Ogni scorrimento trasforma $D$ in $D(I + mE_{ji})$ e mantiene il determinante. Nel Passo 2 ogni resto è in valore assoluto minore di $|d_{ks}|$, e uno di essi non è $0$. Quindi il valore minimo nel Passo 1 diminuisce e il ciclo termina. Dopo il Passo 2 il numero $g$ è il massimo comun divisore di $d_{kk}, \dots, d_{kc}$. Nel Passo 3 tutti questi elementi sono multipli di $d_{ks}$. Se $s \neq k$, uno scorrimento di $h_k$ su $h_s$ dà il valore $g$. Se $s = k$ e $d_{kk} = -g$, uno scorrimento di $h_{k+1}$ su $h_k$ porta prima il valore $g$ nella colonna $k + 1$. Poiché $g$ divide $d_{kk}, \dots, d_{kc}$, il Passo 4 rende nulli gli elementi della riga $k$ dopo la diagonale. Gli scorrimenti successivi usano solo multipli di colonne dopo la colonna $k$, quindi non modificano la riga $k$.

Alla fine la matrice è triangolare. Il suo determinante è il prodotto dei $c$ valori $g$ e, a meno del segno, è il determinante di ingresso. Se questo è $\pm 1$, ogni $g$ vale $1$ e il Passo 4 lascia solo zeri accanto alla diagonale. Il risultato è la matrice identità.

```go file=examples/G9/hcobordism/reduce.go region=slides
// Slide says that the handle H slides over the handle Over, M times with the
// sign of M. Column H becomes column H plus M times column Over.
type Slide struct {
    H, Over int
    M       *big.Int
}

func (d Matrix) do(s Slide) {
    t := new(big.Int)
    for i := range d {
        d[i][s.H].Add(d[i][s.H], t.Mul(s.M, d[i][s.Over]))
    }
}

// flip changes the orientation of the core of the last handle.
func (d Matrix) flip() {
    for i := range d {
        d[i][len(d)-1].Neg(d[i][len(d)-1])
    }
}

// Reduction is the result of Reduce.
type Reduction struct {
    D       Matrix
    Slides  []Slide
    Flip    bool // one change of orientation at the end
    Largest *big.Int
}
```

Nel programma una riga dell'elenco contiene il numero $m$ di scorrimenti in una direzione. I numeri sono interi di qualsiasi dimensione. Le tre funzioni dopo `Reduce` nel file trovano l'elemento minimo, verificano la divisione e calcolano $-q$.

```go file=examples/G9/hcobordism/reduce.go region=reduce
// Reduce brings d to the unit matrix if the determinant is 1 or -1. For
// another determinant that is not 0 it ends with a triangular matrix whose
// diagonal is positive. It returns false if the determinant is 0.
func Reduce(d Matrix) (Reduction, bool) {
    r := Reduction{D: d.Copy(), Largest: d.Largest()}
    d = r.D
    slide := func(h, over int, m *big.Int) {
        if m.Sign() == 0 {
            return
        }
        r.Slides = append(r.Slides, Slide{h, over, m})
        d.do(r.Slides[len(r.Slides)-1])
        if l := d.Largest(); l.Cmp(r.Largest) > 0 {
            r.Largest = l
        }
    }
    last := len(d) - 1
    for k, row := range d {
        s := pivot(row, k)
        for s >= 0 && !divides(row, k, s) {
            for j := k; j <= last; j++ {
                if j != s {
                    slide(j, s, minusQuo(row[j], row[s]))
                }
            }
            s = pivot(row, k)
        }
        if s < 0 {
            return r, false
        }
        g := new(big.Int).Abs(row[s])
        if s == k && row[k].Sign() < 0 && k < last {
            s = k + 1
            slide(s, k, minusQuo(new(big.Int).Sub(row[s], g), row[k]))
        }
        if s != k {
            slide(k, s, minusQuo(new(big.Int).Sub(row[k], g), row[s]))
        }
        for j := 0; j <= last; j++ {
            if j != k {
                q := new(big.Int).Div(row[j], row[k])
                slide(j, k, q.Neg(q))
            }
        }
    }
    if d[last][last].Sign() < 0 {
        r.Flip = true
        d.flip()
    }
    return r, true
}
```

## Un controllo indipendente

::: algorithm alg:hcob-check (Controllo di un elenco di scorrimenti)
Ingresso: la matrice $D$, la matrice finale $D'$ e l'elenco.

1. Parti da $D'$. Se l'orientazione è stata cambiata, riportala indietro. Poi scorri l'elenco dalla fine, usando $-m$ al posto di $m$. Confronta il risultato con $D$.
2. Parti dalla matrice identità ed esegui tutti i passi dell'elenco in ordine. Se l'orientazione è stata cambiata, cambia anche il segno dell'ultima colonna. Si ottiene una matrice $P$. Confronta $DP$ con $D'$.

Uscita: sì, se tutti e due i confronti riescono.
:::

*Perché è corretto.* Lo scorrimento con $-m$ è l'inverso dello scorrimento con $m$. Quindi il Passo 1 ritrova esattamente $D$ se l'elenco conduce da $D$ a $D'$. I passi e il cambio di segno moltiplicano a destra, quindi il prodotto delle loro matrici è $P$ e $DP = D'$. Questo è il cambio di base del @thm:hcob-basis.

```go file=examples/G9/hcobordism/reduce.go region=check
// Undo starts from the reduced matrix and makes all steps backwards.
func Undo(r Reduction) Matrix {
    d := r.D.Copy()
    if r.Flip {
        d.flip()
    }
    for i := len(r.Slides) - 1; i >= 0; i-- {
        s := r.Slides[i]
        d.do(Slide{s.H, s.Over, new(big.Int).Neg(s.M)})
    }
    return d
}

// Basis returns the matrix P of the new basis. Its columns are the classes
// of the handles after the slides, written in the old basis.
func Basis(r Reduction) Matrix {
    p := Identity(len(r.D))
    for _, s := range r.Slides {
        p.do(s)
    }
    if r.Flip {
        p.flip()
    }
    return p
}

// Check says whether the steps lead from d to the reduced matrix.
func Check(d Matrix, r Reduction) bool {
    return Undo(r).Equal(d) && d.Times(Basis(r)).Equal(r.D)
}
```

Il secondo confronto segue dal primo. Noi facciamo tutti e due, poiché $P$ è utile di per sé: le sue colonne indicano quali combinazioni deli vecchi manici sono quelli nuovi.

::: example ex:hcob-list (Un elenco per la dimensione 3)
Per la matrice a sinistra il programma restituisce la matrice identità dopo sette righe:
$$ \begin{pmatrix} 7 & 5 & 3 \\ 4 & 3 & 2 \\ 5 & 3 & 2 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 2 \\ 1 & 1 & 2 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 2 \\ 1 & -1 & -1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & -1 & 1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} . $$ {#eq:hcob-list}
Prima $h_1$ scorre su $h_3$ due volte e $h_2$ su $h_3$ una volta, tutte e due con segno $-1$. Poi $h_2$ scorre su $h_1$ due volte e $h_3$ su $h_1$ tre volte, e $h_3$ scorre su $h_2$ due volte, tutte con segno $-1$. Alla fine $h_1$ scorre su $h_3$ una volta con segno $-1$ e $h_2$ su $h_3$ una volta con segno $+1$. Quindi un cobordismo di dimensione almeno $6$ con questa matrice e con gruppi fondamentali banali è un cilindro.
:::

Per la matrice $(2)$ l'elenco è vuoto e il risultato è $(2)$, come deve essere secondo l'@ex:hcob-matrix-two. Per determinante $2$ il programma termina con una matrice triangolare che ha un elemento $2$ sulla diagonale.

## Quanto è lunga l'elenco?

Abbiamo generato 500 matrici casuali di determinante $1$. Una matrice di dimensione $c$ è un prodotto di $6c$ matrici casuali $I \pm E_{ji}$. Il programma le ha tutte ridotte alla matrice identità e ogni elenco ha superato il controllo.

| dimensione | matrici | righe, media | righe, massimo | cifre prima | cifre nel percorso |
| --- | --- | --- | --- | --- | --- |
| 2 | 72 | 3.5 | 9 | 3 | 3 |
| 3 | 72 | 9.2 | 14 | 2 | 2 |
| 4 | 72 | 16.2 | 22 | 2 | 4 |
| 5 | 71 | 24.2 | 36 | 2 | 5 |
| 6 | 71 | 35.6 | 56 | 2 | 5 |
| 7 | 71 | 51.2 | 71 | 2 | 9 |
| 8 | 71 | 67.1 | 88 | 2 | 10 |

Le ultime due colonne danno il numero di cifre dell'elemento più grande, nelle matrici iniziali e in tutte le matrici del percorso. Il numero di righe è circa $c^2$. Ma gli elementi crescono: matrici di dimensione $8$ iniziano con al massimo due cifre e raggiungono dieci cifre. Una riga con un $m$ grande corrisponde a $|m|$ scorrimenti. Quindi l'elenco è breve da scrivere e lungo da realizzare con i manici.

Il programma funziona per l'algebra della dimostrazione. Non trova gli archi degli scorrimenti né i dischi di Whitney. Per questi il teorema dà solo l'esistenza.

::: check chk:hcob-computing
1. Porta $\begin{pmatrix} 5 & 2 \\ 7 & 3 \end{pmatrix}$ alla matrice identità a mano con l'@alg:hcob-reduce. Quante righe ha l'elenco e quanti scorrimenti?
2. Perché una matrice con determinante $2$ non raggiunge la matrice identità, nemmeno con un cambio di orientazione?
3. Un elenco ha superato il controllo. L'elenco da solo dà il moto dei manici che trasforma $W$ in un cilindro?
:::
