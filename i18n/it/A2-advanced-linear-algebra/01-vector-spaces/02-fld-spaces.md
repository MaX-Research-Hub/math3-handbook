---
title: Spazi vettoriali su un campo
source: content/A2-advanced-linear-algebra/01-vector-spaces/02-fld-spaces.md
source_hash: "78eddadc"
translator: agent
reviewed_by: ""
---

Uno spazio vettoriale su un campo $F$ è definito dalle otto regole della @def:vector-space, con gli scalari presi da $F$. A1, Sezione 4.7, ha fatto questa modifica e ha osservato che l'eliminazione funziona senza altre modifiche. In questo volume $F$ è sempre un campo, e «spazio» significa spazio vettoriale su $F$. Quando sono in gioco due campi, diciamo «spazio su $F$» oppure «$F$-spazio». Questa sezione raccoglie gli esempi che il resto del volume utilizza, e esamina i piani più piccoli che esistono.

## Gli esempi standard

Gli insiemi $F^n$ di $n$ elementi di $F$, con le operazioni elemento per elemento, formano uno spazio. Lo stesso vale per le matrici $F^{m \times n}$. Per ogni insieme $X$, le funzioni da $X$ a $F$ formano uno spazio $F^X$, con $(f + g)(x) = f(x) + g(x)$ e $(cf)(x) = cf(x)$. Due casi di $F^X$ tornano spesso: $X = \{1, \dots, n\}$ dà $F^n$, e $X = \mathbb{N} = \{0, 1, 2, \dots\}$ dà le successioni $F^{\mathbb{N}}$.

I polinomi $F[x]$ formano uno spazio, con la somma e il multiplo presi coefficiente per coefficiente. È un sottospazio delle successioni, se si legge un polinomio come la successione $(a_0, a_1, a_2, \dots)$ dei suoi coefficienti, che è nulla da un certo punto in poi.

::: pitfall pit:fld-polynomial-function (Un polinomio non è la sua funzione)
Su $\mathbb{R}$, due polinomi diversi hanno valori diversi in qualche punto, quindi A1 potrebbe identificare un polinomio con la sua funzione. Su un campo finito questo non vale. In $\mathbb{F}_2[x]$, il polinomio $x^2 + x$ non è nullo, ma il suo valore è $0$ in $x = 0$ e $1 + 1 = 0$ in $x = 1$. Quindi dà la funzione nulla su $\mathbb{F}_2$. In questo volume un polinomio è la sua lista di coefficienti, e $x^2 + x \neq 0$ in $\mathbb{F}_2[x]$.
:::

Un campo è uno spazio su ciascuno dei suoi sottocampi. Se $F$ è un sottocampo di $K$, gli elementi di $K$ si sommano, e il prodotto $ca$ con $c$ in $F$ e $a$ in $K$ è un multiplo. Le regole di uno spazio sono regole del campo $K$. Quindi $\mathbb{C}$ è uno spazio su $\mathbb{R}$, $\mathbb{R}$ è uno spazio su $\mathbb{Q}$, e $\mathbb{Q}(\sqrt{2})$ è uno spazio su $\mathbb{Q}$ con base $1$, $\sqrt{2}$. Questi spazi sono l'oggetto della @sec:fld-change-of-field.

## Eliminazione su qualsiasi campo

L'eliminazione di Gauss-Jordan (@alg:gauss-jordan) aggiunge multipli di righe e divide per i pivot. Non usa nessun'altra proprietà dei numeri, quindi funziona su qualsiasi campo con l'aritmetica di quel campo. La versione Go qui sotto prende il campo come parametro. Un `Field[E]` è qualsiasi cosa con le operazioni `Zero`, `One`, `Add`, `Neg`, `Mul`, `Inv` e `IsZero` su elementi di tipo `E`. Il pacchetto ha due campi: `Fp`, gli interi modulo un primo, e `Q`, i razionali esatti di `math/big`.

::: algorithm alg:fld-rref (Forma a scala ridotta su un campo)
1. Poni $\mathit{row} = 1$
2. per ogni colonna $\mathit{col}$, da sinistra a destra
3. | trova una riga $k \ge \mathit{row}$ con un elemento non nullo in $\mathit{col}$; se non ce n'è nessuna, passa alla colonna successiva
4. | scambia le righe $k$ e $\mathit{row}$, e dividi la riga $\mathit{row}$ per il suo pivot
5. | sottrai multipli della riga $\mathit{row}$ da tutte le altre righe, per azzerare la colonna
6. | registra $\mathit{col}$ come colonna pivot, e aumenta $\mathit{row}$ di 1
7. restituisci la matrice e le colonne pivot
:::

```go file=examples/A2/field/field.go region=rref
var pivots []int
row := 0
for col := 0; row < len(r) && col < len(r[0]); col++ {
    k := row // find a nonzero entry at or below row in this column
    for k < len(r) && f.IsZero(r[k][col]) {
        k++
    }
    if k == len(r) {
        continue // no pivot in this column
    }
    r[row], r[k] = r[k], r[row]
    inv := f.Inv(r[row][col])
    for j := range r[row] { // make the pivot 1
        r[row][j] = f.Mul(inv, r[row][j])
    }
    for i := range r { // clear the column above and below
        if i != row && !f.IsZero(r[i][col]) {
            c := f.Neg(r[i][col])
            for j := range r[i] {
                r[i][j] = f.Add(r[i][j], f.Mul(c, r[row][j]))
            }
        }
    }
    pivots = append(pivots, col)
    row++
}
```

::: example ex:fld-system-f5 (Un sistema sul campo con cinque elementi)
Risolvi su $\mathbb{F}_5$:
$$ x + 2y + 3z = 1 , \qquad 2x + y + z = 0 , \qquad 3x + y = 2 . $$
Sottrai 2 volte la riga 1 dalla riga 2, e 3 volte la riga 1 dalla riga 3. Modulo 5 questo dà
$$ \left[\begin{array}{ccc|c} 1 & 2 & 3 & 1 \\ 0 & 2 & 0 & 3 \\ 0 & 0 & 1 & 4 \end{array}\right] , $$
dato che per esempio il secondo elemento della riga 2 è $1 - 2 \cdot 2 = -3 = 2$ e il terzo elemento della riga 3 è $0 - 3 \cdot 3 = -9 = 1$. L'inverso di 2 è 3, quindi la riga 2 per 3 dà $y = 9 = 4$. La riga 3 dice $z = 4$. Allora $x = 1 - 2 \cdot 4 - 3 \cdot 4 = -19 = 1$. L'unica soluzione è $(1, 4, 4)$, e il test in Go la verifica in ogni equazione: per la seconda, $2 + 4 + 4 = 10 = 0$.
:::

Il rango di una matrice dipende dal campo. Una matrice a interi è una matrice su $\mathbb{Q}$ e, dopo riduzione, su ogni $\mathbb{F}_p$. L'eliminazione su $\mathbb{F}_p$ è l'eliminazione su $\mathbb{Q}$ con i soli resti, purché nessun pivot sia un multiplo di $p$. Quando un pivot è un multiplo di $p$, il rango modulo $p$ può calare.

::: example ex:fld-rank-depends (Un rango che dipende dal campo)
La matrice di Vandermonde sui numeri 1, 2 e 6 è
$$ A = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 4 \\ 1 & 6 & 36 \end{bmatrix} , \qquad \det A = (2 - 1)(6 - 1)(6 - 2) = 20 . $$
Su $\mathbb{Q}$ il suo rango è 3. Su $\mathbb{F}_5$ il numero 6 diventa 1 e 36 diventa 1, quindi le righe 1 e 3 sono uguali, e il rango è 2. Su $\mathbb{F}_2$ le righe sono $(1, 1, 1)$, $(1, 0, 0)$, $(1, 0, 0)$, e il rango è di nuovo 2. Su $\mathbb{F}_3$ e $\mathbb{F}_7$ il rango è 3, poiché 3 e 7 non dividono 20. In generale, sia $r$ il rango su $\mathbb{Q}$. Il rango su $\mathbb{F}_p$ è al massimo $r$, ed è minore solo per i primi $p$ che dividono ogni minore $r \times r$, qui solo 2 e 5.
:::

## Il piano su un campo finito

Lo spazio $\mathbb{F}_q^2$, per un campo finito con $q$ elementi, ha $q^2$ punti. Una retta per l'origine è il sottospazio generato da un vettore non nullo $v$, cioè i $q$ multipli $tv$. Due vettori non nulli danno la stessa retta quando uno è un multiplo dell'altro, e ogni retta contiene $q - 1$ vettori non nulli. Quindi il piano ha
$$ \frac{q^2 - 1}{q - 1} = q + 1 $$
rette per l'origine. Per $\mathbb{F}_3$ questo è 4, le quattro rette della @fig:fld-opening. Una retta in generale è un insieme $p + \operatorname{span}(v)$, una retta per l'origine traslata da un punto $p$. Le copie traslate di una retta per l'origine sono parallele: non si incontrano e insieme coprono il piano. Ogni retta per l'origine ha $q^2 / q = q$ copie, quindi il piano su $\mathbb{F}_q$ ha $q(q + 1)$ rette, 12 per $q = 3$. La @fig:fld-finite-plane-lines mostra tutte e 12.

::: figure fig:fld-finite-plane-lines {fig=a2-fld-finite-plane-lines width=0.95}
Le dodici rette del piano su $\mathbb{F}_3$, in quattro classi di rette parallele. In ogni pannello le tre rette con una stessa direzione sono disegnate in tre colori, e insieme coprono i nove punti. Due rette di pannelli diversi si incontrano esattamente in un punto.
:::

La figura mostra gli assiomi di una geometria finita. Due punti stanno su esattamente una retta, e due rette con direzioni diverse si incontrano esattamente in un punto. Le dimostrazioni risolvono un sistema $2 \times 2$, come su $\mathbb{R}$. Questi piani vengono usati per progettare esperimenti, e l'@exr:fld-plane-design conta le loro parti.

::: check chk:fld-spaces
1. Elenca i punti della retta per $(0, 0)$ e $(1, 3)$ in $\mathbb{F}_5^2$. Quante rette per l'origine ha $\mathbb{F}_5^2$?
2. Trova un polinomio non nullo in $\mathbb{F}_3[x]$ la cui funzione su $\mathbb{F}_3$ è nulla.
3. Qual è il rango di $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ su $\mathbb{Q}$, su $\mathbb{F}_2$ e su $\mathbb{F}_3$?
:::
