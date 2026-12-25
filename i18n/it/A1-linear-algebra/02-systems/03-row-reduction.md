---
title: Riduzione per righe
source: content/A1-linear-algebra/02-systems/03-row-reduction.md
source_hash: "87c27dc6"
translator: agent
reviewed_by: ""
---

L'eliminazione, così come la descrive la @sec:elimination, richiede un elemento non nullo sulla diagonale di ogni colonna. Ecco un sistema in cui questo non riesce, e nessuno scambio può rimediare:

$$ \begin{aligned} x_1 + 3x_2 \phantom{{}+ x_3} + 2x_4 &= 1 \\ 2x_1 + 6x_2 + x_3 + 7x_4 &= 4 \\ x_1 + 3x_2 + 2x_3 + 8x_4 &= 5 \end{aligned} $$ {#eq:free-example}

Annulla la colonna 1 con $R_2 \to R_2 - 2R_1$ e $R_3 \to R_3 - R_1$:

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 2 & 6 & 1 & 7 & 4 \\ 1 & 3 & 2 & 8 & 5 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 2 & 6 & 4 \end{array}\right]. $$

La seconda riga viene da $2 - 2 \cdot 1 = 0$, $6 - 2 \cdot 3 = 0$, $1 - 0 = 1$, $7 - 4 = 3$ e $4 - 2 = 2$. Ora la colonna 2 ha zeri nelle righe 2 e 3, e nessuno scambio può portarvi un elemento non nullo: l'incognita $x_2$ è sparita da ogni equazione sotto la prima. La via d'uscita è smettere di insistere sulla diagonale. Passa alla colonna 3, usa il suo elemento 1 nella riga 2 e annulla ciò che sta sotto con $R_3 \to R_3 - 2R_2$:

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 2 & 6 & 4 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]. $$

L'ultima riga dice $0 = 0$, che è vero per ogni scelta delle incognite. Le prime due righe dicono $x_1 + 3x_2 + 2x_4 = 1$ e $x_3 + 3x_4 = 2$. Ciascuna inizia con un'incognita che l'altra non contiene, così possiamo risolverle rispetto a $x_1$ e $x_3$ e lasciare $x_2$ e $x_4$ come sono. Il risultato non è un triangolo ma una scala.

## Forma a scala

Il primo elemento non nullo di una riga non nulla, contando da sinistra, è l'*elemento principale* della riga.

::: definition def:echelon-form (Forma a scala)
Una matrice è in **forma a scala** se valgono due condizioni. Ogni riga nulla si trova sotto ogni riga non nulla. L'elemento principale di ogni riga non nulla si trova a destra dell'elemento principale della riga sopra di essa.
:::

::: definition def:pivot (Pivot)
Un **pivot** di una matrice in forma a scala è l'elemento principale di una delle sue righe non nulli. Una colonna che contiene un pivot è una colonna pivot.
:::

Gli elementi principali scendono di una riga alla volta e si spostano a destra di una colonna o più, come nella @fig:echelon-staircase. Sotto la scala ogni elemento è nullo. La matrice alla fine del calcolo precedente è in forma a scala, con pivot 1 e 1 nelle colonne 1 e 3. La matrice triangolare dell'@ex:elimination-three è in forma a scala anch'essa, con pivot 1, $-1$ e 7 sulla diagonale.

::: figure fig:echelon-staircase {fig=a1-staircase width=0.75}
La scala di una forma a scala. (a) I pivot, disegnati come quadrati, scendono e si spostano a destra; le stelle sono numeri qualsiasi, e gli elementi sotto la scala sono nulli. (b) Nella forma a scala ridotta ogni pivot è 1 e il resto della sua colonna è nullo. Le colonne senza un pivot corrispondono alle variabili libere.
:::

Una forma a scala è sufficiente per la sostituzione all'indietro. Se continuiamo e ripuliamo anche le colonne dei pivot, possiamo leggere le soluzioni senza alcuna sostituzione.

::: definition def:reduced-echelon-form (Forma a scala ridotta)
Una matrice è in **forma a scala ridotta** se è in forma a scala, ogni pivot è 1 e ogni pivot è l'unico elemento non nullo della sua colonna.
:::

Delle tre matrici

$$ \begin{bmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}, $$

la prima è in forma a scala ridotta. La seconda è in forma a scala ma non ridotta, perché il pivot 1 nella colonna 3 ha l'elemento 3 sopra di esso. La terza non è in forma a scala affatto: l'elemento principale della riga 2 si trova a sinistra dell'elemento principale della riga 1. Uno scambio delle due righe la porta in forma a scala ridotta.

## L'algoritmo di Gauss-Jordan

La **riduzione per righe** è l'uso di operazioni per righe per portare una matrice in forma a scala ridotta. L'algoritmo seguente lo fa colonna per colonna. Mantiene un contatore $r$, la riga in cui va il prossimo pivot. In ogni colonna cerca un elemento non nullo alla riga $r$ o sotto di essa. Se non ce n'è, la colonna resta senza pivot e l'algoritmo prosegue. Se ce n'è uno, scambia quella riga con la riga $r$, divide la riga per il suo elemento in modo che il pivot diventi 1, e annulla la colonna sopra e sotto il pivot. Durante tutto il processo, $a_{ik}$ indica l'elemento della matrice corrente, dopo i passi già eseguiti.

::: algorithm alg:gauss-jordan (Riduzione per righe di Gauss-Jordan)
1. Poni $r = 1$
2. per $k = 1, 2, \dots, n$
3. | se qualche riga $i \ge r$ ha $a_{ik} \neq 0$
4. | | scambia le righe $i$ e $r$
5. | | moltiplica la riga $r$ per $1 / a_{rk}$
6. | | per ogni riga $i \neq r$, poni $R_i \to R_i - a_{ik} R_r$
7. | | registra $k$ come colonna pivot e poni $r = r + 1$
8. restituisci la matrice e le sue colonne pivot
:::

::: example ex:gauss-jordan (Riduzione per righe con variabili libere)
Esegui l'@alg:gauss-jordan sulla matrice completa dell'@eq:free-example, con $n = 5$ colonne. Nella colonna 1 l'elemento alla riga 1 è già 1, quindi i passi 4 e 5 non cambiano nulla, e il passo 6 è la coppia $R_2 \to R_2 - 2R_1$, $R_3 \to R_3 - R_1$ dall'inizio di questa sezione. Ora $r = 2$. La colonna 2 ha zeri nelle righe 2 e 3, quindi resta senza pivot. Nella colonna 3 l'elemento alla riga 2 è 1; il passo 6 è $R_3 \to R_3 - 2R_2$, e l'elemento sopra il pivot è già 0. Ora $r = 3$. Le colonne 4 e 5 hanno uno zero alla riga 3, quindi restano senza pivot. Il risultato è l'ultima matrice che abbiamo calcolato, e le sue colonne pivot sono 1 e 3:

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]. $$ {#eq:free-example-rref}
:::

A mano è spesso più comodo lavorare in due passi. Prima esegui l'eliminazione fino a ottenere una forma a scala. Poi risali dal pivot più in basso verso l'alto, porta ogni pivot a 1 e annulla gli elementi sopra di esso. Per l'esempio guida, parti dalla forma a scala dell'@ex:elimination-three. I passi $R_2 \to -R_2$ e $R_3 \to \frac{1}{7}R_3$ rendono i pivot uguali a 1; poi $R_2 \to R_2 - 3R_3$ e $R_1 \to R_1 - R_3$ annullano la colonna 3, e $R_1 \to R_1 - R_2$ annulla la colonna 2:

$$ \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & -1 & -3 & -11 \\ 0 & 0 & 7 & 21 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & 1 & 3 & 11 \\ 0 & 0 & 1 & 3 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 0 & 3 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & 3 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & 3 \end{array}\right]. $$

L'ultima colonna è la soluzione $(1, 2, 3)$: la forma ridotta dice direttamente $x = 1$, $y = 2$, $z = 3$. I due passi eseguono le stesse operazioni per righe dell'algoritmo in un ordine diverso, e il @thm:rref-unique qui sotto dimostra che l'ordine non può cambiare il risultato.

La funzione Go `RREF` negli esempi è l'algoritmo per matrici di numeri `float64`. La prima parte sceglie la riga pivot. È diversa dal passo 3 per due motivi. Tra le righe alla riga $r$ o sotto di essa prende quella il cui elemento ha il valore assoluto maggiore, e considera un elemento nullo quando il suo valore assoluto è inferiore a una piccola tolleranza `tol`. La @sec:cost spiega entrambe le scelte.

```go file=examples/A1/rref/rref.go region=pivot
p := row // the row with the largest entry in this column
for i := row + 1; i < m; i++ {
    if math.Abs(r[i][col]) > math.Abs(r[p][col]) {
        p = i
    }
}
if math.Abs(r[p][col]) <= tol {
    for i := row; i < m; i++ {
        r[i][col] = 0 // treat round-off as an exact zero
    }
    continue // no pivot: this column has a free variable
}
r[row], r[p] = r[p], r[row] // swap rows
```

La seconda parte corrisponde ai passi da 5 a 7. Le righe e le colonne sono numerate a partire da 0, e il contatore $r$ è la variabile `row`.

```go file=examples/A1/rref/rref.go region=eliminate
pv := r[row][col]
for j := col; j < n; j++ {
    r[row][j] /= pv // scale the pivot row: the pivot becomes 1
}
for i := 0; i < m; i++ {
    if i == row || r[i][col] == 0 {
        continue
    }
    f := r[i][col]
    for j := col; j < n; j++ {
        r[i][j] -= f * r[row][j] // row i minus f times the pivot row
    }
    r[i][col] = 0
}
pivots = append(pivots, col)
row++
```

Il test del pacchetto esegue `RREF` sugli esempi svolti di questo capitolo. Per l'@eq:free-example la versione in virgola mobile parte diversamente: l'elemento più grande della colonna 1 è il 2 della riga 2, quindi scambia prima le righe 1 e 2. Arriva comunque all'@eq:free-example-rref.

::: theorem thm:rref-exists (Esistenza della forma a scala ridotta)
Ogni matrice è equivalente per righe a una matrice in forma a scala ridotta.
:::

::: proof
Sia $A$ una matrice $m \times n$ ed eseguiamo su di essa l'@alg:gauss-jordan. L'algoritmo si ferma dopo $n$ iterazioni del ciclo e usa solo operazioni per righe, quindi il suo risultato è equivalente per righe ad $A$. Mostriamo che il risultato è in forma a scala ridotta verificando un'affermazione dopo ogni iterazione. L'affermazione dopo l'iterazione relativa alla colonna $k$, con $r$ il valore del contatore in quel momento, ha due parti. Le prime $k$ colonne della matrice corrente formano una matrice in forma a scala ridotta, e le righe da $r$ a $m$ sono nulle in queste colonne. Prima della prima iterazione $k = 0$ e $r = 1$, e l'affermazione non dice nulla.

Supponiamo che l'affermazione valga dopo la colonna $k$ e consideriamo l'iterazione per la colonna $k + 1$. Se le righe da $r$ in giù sono nulle nella colonna $k + 1$, non cambia nulla. Allora le righe da $r$ a $m$ sono nulle nelle colonne da $1$ a $k + 1$, e la colonna $k + 1$ non ha elemento principale, quindi le prime $k + 1$ colonne sono ancora in forma a scala ridotta. Altrimenti l'iterazione scambia due righe alla riga $r$ o sotto, scala la riga $r$ e sottrae multipli della riga $r$ dalle altre righe. Le righe da $r$ a $m$ sono nulle nelle colonne da $1$ a $k$, quindi nessuno di questi passi cambia le prime $k$ colonne. Dopo di ciò la riga $r$ ha il suo elemento principale 1 nella colonna $k + 1$, a destra di ogni pivot precedente. La colonna $k + 1$ è nulla tranne per questo 1, e le righe da $r + 1$ a $m$ sono nulle nelle colonne da $1$ a $k + 1$. Quindi l'affermazione vale dopo la colonna $k + 1$, con $r + 1$ al posto di $r$. Dopo l'iterazione per la colonna $n$ l'affermazione dice che l'intera matrice è in forma a scala ridotta.
:::

## Una forma ridotta per ogni matrice

L'ordine delle operazioni per righe è una scelta nostra, e ordini diversi passano per matrici intermedie diverse. Anche la forma a scala dipende dall'ordine: le matrici $\left[\begin{smallmatrix} 1 & 1 \\ 0 & 1 \end{smallmatrix}\right]$ e $\left[\begin{smallmatrix} 1 & 2 \\ 0 & 1 \end{smallmatrix}\right]$ sono entrambe in forma a scala, e $R_1 \to R_1 + R_2$ trasforma la prima nella seconda. La forma ridotta è diversa. Qualunque strada seguiamo, arriviamo alla stessa matrice. La dimostrazione che segue è la più difficile del capitolo; alla prima lettura puoi dare per buono il teorema, continuare a leggere e tornare alla dimostrazione dopo la @sec:homogeneous.

::: theorem thm:rref-unique (Unicità della forma a scala ridotta)
Una matrice è equivalente per righe a esattamente una matrice in forma a scala ridotta.
:::

::: proof
Sappiamo dal @thm:rref-exists che ce n'è almeno una. Sia $A$ una matrice $m \times n$ e supponiamo $A \sim B$ e $A \sim C$ con $B$ e $C$ in forma a scala ridotta. Allora $B \sim C$, e mostriamo $B = C$ per induzione sul numero di colonne $n$. La dimostrazione segue Yuster (1984) [@yuster1984]. Il piano è questo: togliamo l'ultima colonna e usiamo l'induzione per il resto, poi mostriamo che le ultime colonne coincidono esaminando le soluzioni di $B\mathbf{x} = \mathbf{0}$.

Un'operazione per righe non trasforma mai una colonna nulla in una colonna non nulla, e la sua inversa è un'operazione per righe, quindi le operazioni preservano il fatto che una colonna sia nulla o non nulla. Per $n = 1$ le uniche matrici in forma a scala ridotta sono la colonna nulla e la colonna $(1, 0, \dots, 0)$. Una di esse è nulla e l'altra no, quindi $B \sim C$ impone $B = C$.

Sia $n \ge 2$ e siano $B'$ e $C'$ le matrici $B$ e $C$ private dell'ultima colonna. Un'operazione per righe agisce su ogni colonna separatamente, quindi le stesse operazioni che trasformano $B$ in $C$ trasformano $B'$ in $C'$, e $B' \sim C'$. Togliere l'ultima colonna a una matrice in forma a scala ridotta lascia una matrice in forma a scala ridotta. Per l'ipotesi induttiva $B' = C'$. Quindi $B$ e $C$ possono differire solo nell'ultima colonna.

Supponiamo che differiscano, diciamo alla riga $i$. I sistemi omogenei $B\mathbf{x} = \mathbf{0}$ e $C\mathbf{x} = \mathbf{0}$ hanno le stesse soluzioni, per il @thm:row-operations-preserve applicato a $[B \mid \mathbf{0}] \sim [C \mid \mathbf{0}]$. Se $\mathbf{x}$ è una soluzione comune, allora la riga $i$ di $B\mathbf{x} - C\mathbf{x} = \mathbf{0}$ si legge $(b_{in} - c_{in})x_n = 0$, perché i primi $n - 1$ elementi della riga $i$ sono gli stessi in $B$ e in $C$. Quindi ogni soluzione ha $x_n = 0$.

Ora supponiamo che la colonna $n$ di $B$ non abbia un pivot. Siano i pivot di $B$ nelle righe $1, \dots, r$ e nelle colonne $p_1, \dots, p_r$. Poniamo $x_n = 1$, $x_{p_i} = -b_{in}$ per $i = 1, \dots, r$, e ogni altro elemento di $\mathbf{x}$ a 0. La riga $i \le r$ di $B\mathbf{x}$ è allora $x_{p_i} + b_{in}x_n = 0$. Ciò vale perché il pivot 1 è l'unico elemento non nullo della colonna $p_i$ e gli altri elementi di $\mathbf{x}$ fuori dalle colonne pivot sono nulli. Le righe sotto $r$ sono nulli. Questo $\mathbf{x}$ risolve $B\mathbf{x} = \mathbf{0}$ con $x_n = 1$, cosa che abbiamo escluso. Quindi la colonna $n$ di $B$ ha un pivot, e nello stesso modo la colonna $n$ di $C$ ha un pivot.

Sia $s$ il numero di righe non nulle di $B' = C'$. In $B$ il pivot della colonna $n$ è l'elemento principale di una riga che è nulla in $B'$, e si trova subito sotto le righe dei pivot di $B'$, quindi è alla riga $s + 1$. Essendo un pivot di una forma a scala ridotta, è un 1 e il resto della colonna $n$ è nullo. Lo stesso vale per $C$. Quindi le ultime colonne di $B$ e $C$ sono entrambe la colonna con 1 alla riga $s + 1$ e zeri altrove, e $B = C$, contro la nostra ipotesi.
:::

La matrice in forma a scala ridotta equivalente per righe ad $A$ è la forma a scala ridotta di $A$, scritta $\operatorname{rref}(A)$. I pivot di $A$ e le sue colonne pivot sono quelli di $\operatorname{rref}(A)$. Una forma a scala di $A$ ha i pivot nelle stesse posizioni, perché la risalita che la trasforma in $\operatorname{rref}(A)$ riscala righe e annulla elementi senza spostare alcun elemento principale.

## Variabili pivot e variabili libere

Torniamo all'@eq:free-example-rref. Le sue due righe non nulle sono le equazioni

$$ x_1 + 3x_2 + 2x_4 = 1, \qquad x_3 + 3x_4 = 2. $$

Ciascuna incognita pivot, $x_1$ o $x_3$, compare in una sola equazione, perché la sua colonna ha un solo 1. Le altre incognite, $x_2$ e $x_4$, non sono vincolate da nulla. Scegli per loro numeri qualsiasi, e le equazioni danno $x_1 = 1 - 3x_2 - 2x_4$ e $x_3 = 2 - 3x_4$. Ogni soluzione si ottiene così. Per esempio $x_2 = 0$, $x_4 = 0$ dà $(1, 0, 2, 0)$, e $x_2 = 1$, $x_4 = 1$ dà $(-4, 1, -1, 1)$; puoi verificare entrambe nell'@eq:free-example.

::: definition def:free-variable (Variabili pivot e variabili libere)
Sia $A\mathbf{x} = \mathbf{b}$ un sistema lineare con $n$ incognite. L'incognita $x_j$ è una **variabile pivot** se la colonna $j$ di $A$ è una colonna pivot, ed è una **variabile libera** se non lo è.
:::

Nell'@eq:free-example le variabili pivot sono $x_1$ e $x_3$, e le variabili libere sono $x_2$ e $x_4$. I pivot sono quelli di $A$, non di $[A \mid \mathbf{b}]$; la @sec:general-solution mostra che cosa significa un pivot nell'ultima colonna di $[A \mid \mathbf{b}]$.

Il sistema omogeneo $A\mathbf{x} = \mathbf{0}$ ha le stesse variabili pivot e libere. La sua forma ridotta è l'@eq:free-example-rref con un'ultima colonna nulla, quindi le sue soluzioni sono $x_1 = -3x_2 - 2x_4$ e $x_3 = -3x_4$. Due di esse meritano un nome. Poni una variabile libera a 1 e l'altra a 0:

$$ x_2 = 1,\ x_4 = 0: \quad \mathbf{s}_1 = \begin{bmatrix} -3 \\ 1 \\ 0 \\ 0 \end{bmatrix}, \qquad x_2 = 0,\ x_4 = 1: \quad \mathbf{s}_2 = \begin{bmatrix} -2 \\ 0 \\ -3 \\ 1 \end{bmatrix}. $$

Per ogni variabile libera $x_f$, la **soluzione speciale** $\mathbf{s}_f$ è la soluzione di $A\mathbf{x} = \mathbf{0}$ con $x_f = 1$ e tutte le altre variabili libere a 0. I suoi elementi pivot sono gli elementi della colonna $f$ di $\operatorname{rref}(A)$ con il segno cambiato, come mostra la @fig:special-solutions. Alla riga $i$ di $\operatorname{rref}(A)$ l'equazione dice $x_{p} + (\text{elemento nella colonna } f) \cdot 1 = 0$, dove $p$ è la colonna pivot di quella riga. Ogni soluzione di $A\mathbf{x} = \mathbf{0}$ qui sopra è $x_2\mathbf{s}_1 + x_4\mathbf{s}_2$; verifica gli elementi: $-3x_2 - 2x_4$, poi $x_2$, poi $-3x_4$, poi $x_4$.

::: figure fig:special-solutions {fig=a1-special-solutions width=0.65}
Come si leggono le soluzioni speciali da $R = \operatorname{rref}(A)$ per la matrice dell'@eq:free-example. Ciascuna colonna libera dà una soluzione speciale. Ha un 1 nella sua posizione, 0 nella posizione dell'altra variabile libera, e nelle posizioni pivot gli elementi della colonna libera con il segno cambiato.
:::

::: algorithm alg:special-solutions (Soluzioni speciali)
1. calcola $R = \operatorname{rref}(A)$ e le sue colonne pivot $p_1, \dots, p_r$
2. per ogni colonna $f$ che non è una colonna pivot
3. | poni $\mathbf{s} = \mathbf{0}$ in $\mathbb{R}^n$ e $s_f = 1$
4. | per $i = 1, \dots, r$, poni $s_{p_i} = -r_{if}$
5. | restituisci $\mathbf{s}$
:::

La funzione Go `SpecialSolutions` prende $R$ e le sue colonne pivot da `RREF` e fa lo stesso. Il suo test moltiplica $A$ per ogni soluzione speciale degli esempi e verifica che il prodotto sia $\mathbf{0}$.

```go file=examples/A1/rref/nullspace.go region=special
isPivot := make([]bool, n)
for _, p := range pivots {
    isPivot[p] = true
}
var out [][]float64
for f := 0; f < n; f++ {
    if isPivot[f] {
        continue
    }
    s := make([]float64, n)
    s[f] = 1
    for i, p := range pivots {
        s[p] = -r[i][f] // row i reads x_p + r[i][f] x_f = 0
    }
    out = append(out, s)
}
return out
```

## Rango

Per il @thm:rref-unique il numero di pivot dipende solo da $A$, non dalla strada che porta a $\operatorname{rref}(A)$. È il numero più usato di tutta l'algebra lineare.

::: definition def:rank (Rango)
Il **rango** di una matrice $A$ è il numero di pivot della sua forma a scala ridotta.
:::

Lo scriviamo $\operatorname{rank} A$. La matrice dell'@eq:free-example ha rango 2, la matrice dell'esempio guida ha rango 3, e la matrice nulla ha rango 0. Una matrice $m \times n$ ha al massimo un pivot per riga e al massimo uno per colonna, quindi il suo rango è al massimo $m$ e al massimo $n$. Il rango conta le variabili pivot, e $n$ meno il rango conta le variabili libere. Il teorema seguente dice che le variabili libere, attraverso le loro soluzioni speciali, descrivono tutte le soluzioni del sistema omogeneo.

::: theorem thm:rank-nullity (Rango e soluzioni speciali)
Sia $A$ una matrice $m \times n$ di rango $r$. Allora $A\mathbf{x} = \mathbf{0}$ ha $n - r$ soluzioni speciali, e ogni soluzione di $A\mathbf{x} = \mathbf{0}$ è una combinazione delle soluzioni speciali in modo unico.
:::

::: proof
Sia $R = \operatorname{rref}(A)$. Ha $r$ colonne pivot, quindi $n - r$ colonne sono libere, e ogni colonna libera $f$ dà una soluzione speciale $\mathbf{s}_f$. Per il @thm:row-operations-preserve, $A\mathbf{x} = \mathbf{0}$ e $R\mathbf{x} = \mathbf{0}$ hanno le stesse soluzioni, quindi lavoriamo con $R$.

Sia $\mathbf{x}$ una soluzione e poniamo $\mathbf{y} = \mathbf{x} - \sum_f x_f \mathbf{s}_f$, la somma sulle colonne libere $f$. Per la @prop:mulvec-linear, $R\mathbf{y} = R\mathbf{x} - \sum_f x_f R\mathbf{s}_f = \mathbf{0}$. Per una colonna libera $g$, l'elemento $g$ di $\mathbf{s}_f$ è 1 quando $f = g$ e 0 altrimenti, quindi l'elemento $g$ di $\mathbf{y}$ è $x_g - x_g = 0$. Quindi $\mathbf{y}$ è nullo in ogni posizione libera. La riga $i$ di $R\mathbf{y} = \mathbf{0}$, per $i \le r$, si legge $y_{p_i} + \sum_f r_{if}\,y_f = 0$, dove $p_i$ è la colonna pivot della riga $i$; gli elementi liberi sono nulli, quindi $y_{p_i} = 0$. Quindi $\mathbf{y} = \mathbf{0}$, cioè $\mathbf{x} = \sum_f x_f \mathbf{s}_f$.

Per l'unicità, supponiamo $\mathbf{x} = \sum_f c_f \mathbf{s}_f$ per alcuni numeri $c_f$. L'elemento $g$ del membro di destra, per una colonna libera $g$, è $c_g$. Quindi $c_g = x_g$, e i numeri sono determinati.
:::

La dimostrazione dà qualcosa di più del conteggio: i pesi della combinazione sono gli elementi liberi di $\mathbf{x}$ stesso. Nell'esempio, la soluzione di $A\mathbf{x} = \mathbf{0}$ con $x_2 = 5$ e $x_4 = -1$ è $5\mathbf{s}_1 - \mathbf{s}_2 = (-15 + 2, 5, 3, -1) = (-13, 5, 3, -1)$, senza ulteriore eliminazione. Nel linguaggio del Capitolo 5, le soluzioni speciali formano una base delle soluzioni di $A\mathbf{x} = \mathbf{0}$, e il teorema dice che questo spazio ha dimensione $n - r$. Quella formulazione dell'enunciato, $\operatorname{rank} A + \dim \{\mathbf{x} : A\mathbf{x} = \mathbf{0}\} = n$, è il teorema rango-nullità del Capitolo 6.

::: lean thm:rank-nullity
:::

::: pitfall pit:echelon-not-unique
Una forma a scala di una matrice non è unica, quindi due persone che riducono la stessa matrice a forma a scala possono entrambe avere ragione e ottenere comunque matrici diverse. Confronta le forme a scala ridotte, oppure confronta le colonne pivot, che coincidono.
:::

::: pitfall pit:rank-of-what
Il rango della matrice dei coefficienti $A$ di un sistema e il rango della sua matrice completa $[A \mid \mathbf{b}]$ possono differire. Il numero di variabili libere è $n$ meno il rango di $A$. Contare i pivot di $[A \mid \mathbf{b}]$ invece dà un conteggio sbagliato ogni volta che l'ultima colonna ha un pivot.
:::

::: check chk:row-reduction
1. La matrice $\begin{bmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$ è in forma a scala ridotta? Quali sono le sue colonne pivot?
2. Porta $\begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 7 \end{bmatrix}$ in forma a scala ridotta e determinane il rango.
3. Scrivi le soluzioni speciali di $x_1 + 2x_2 - x_3 = 0$, un sistema di un'equazione in tre incognite.
4. Una matrice $3 \times 5$ ha rango 3. Quante soluzioni speciali ha $A\mathbf{x} = \mathbf{0}$?
:::
