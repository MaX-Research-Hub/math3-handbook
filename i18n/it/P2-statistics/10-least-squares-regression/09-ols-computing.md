---
title: Calcolo
source: content/P2-statistics/10-least-squares-regression/09-ols-computing.md
source_hash: "7557c74e"
translator: agent
reviewed_by: ""
---

La formula $\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y}$ suggerisce un programma: formare $X^{\mathsf T}X$ e risolvere le equazioni normali. Per alcuni insiemi di dati questo dà numeri senza neanche una cifra corretta, e nessun avviso. Questa sezione mostra perché e calcola l'adattamento con la QR di Householder, come fanno i programmi statistici.

## Due strade verso la stessa stima

La prima strada forma $X^{\mathsf T}X$ e $X^{\mathsf T}\mathbf{y}$ e risolve le equazioni normali con il metodo di Cholesky, poiché $X^{\mathsf T}X$ è definita positiva. La seconda strada fattorizza $X = Q_1R$, dove $Q_1$ è una matrice $n \times p$ a colonne ortonormali e $R$ è triangolare superiore, e risolve $R\hat{\boldsymbol{\beta}} = Q_1^{\mathsf T}\mathbf{y}$ per sostituzione all'indietro (@thm:least-squares-qr). In aritmetica esatta le due danno la stessa risposta, poiché $R^{\mathsf T}R = X^{\mathsf T}X$.

In virgola mobile differiscono. Un programma che risolve un sistema con matrice $A$ può perdere circa $\log_{10}\kappa(A)$ cifre decimali sulle circa 16 cifre della precisione doppia, dove $\kappa$ è il numero di condizione della @def:condition-number. I valori singolari di $X^{\mathsf T}X$ sono i quadrati di quelli di $X$, quindi
$$ \kappa(X^{\mathsf T}X) = \kappa(X)^2 . $$
Le equazioni normali raddoppiano il numero di cifre perse prima ancora di iniziare. La strada QR lavora con $X$ stessa e il suo errore dipende da $\kappa(X)$ per un adattamento con residui piccoli.

::: example ex:ols-ill-conditioned (Un polinomio su un intervallo breve)
Prendi i 30 punti $x_i = 10 + \frac{i}{29}$, $i = 0, \dots, 29$, le colonne $1, x, x^2, x^3, x^4$, tutti i coefficienti uguali a 1, e $\mathbf{y} = X\boldsymbol{\beta}$ senza rumore. Le colonne sono quasi parallele, poiché $x^4$ differisce poco da una combinazione di potenze inferiori su $[10, 11]$. Qui $\kappa(X) = 3.0 \cdot 10^{10}$ e $\kappa(X^{\mathsf T}X) = 3.1 \cdot 10^{19}$, più dell'inverso $4.5 \cdot 10^{15}$ della precisione della macchina. Il test `TestIllConditioned` del pacchetto risolve il problema con tutti e due i metodi. La QR di Householder dà $\hat{\boldsymbol{\beta}}$ con errore relativo $9.6 \cdot 10^{-7}$. Le equazioni normali danno un vettore con errore relativo 45: nessuna cifra è corretta. Per grado 5, $\kappa(X^{\mathsf T}X) = 4.3 \cdot 10^{21}$ e il metodo di Cholesky si interrompe, perché la $X^{\mathsf T}X$ calcolata non è definita positiva.
:::

I numeri di condizione crescono rapidamente con il grado: $\kappa(X)$ vale $1.6 \cdot 10^5$, $6.8 \cdot 10^7$, $3.0 \cdot 10^{10}$ e $1.3 \cdot 10^{13}$ per i gradi da 2 a 5. Gran parte del problema ce la siamo cercata. Sostituisci $x$ con $t = \frac{x - \bar x}{s_x}$ prima di formare le potenze e la matrice del disegno di grado 4 ha $\kappa = 14.7$. I valori previsti sono gli stessi, poiché le colonne generano lo stesso spazio.

## QR di Householder

Una riflessione di Householder $I - 2\frac{\mathbf{v}\mathbf{v}^{\mathsf T}}{\mathbf{v}^{\mathsf T}\mathbf{v}}$ trasforma un vettore scelto in un multiplo di $\mathbf{e}_1$ (@def:householder-reflection). Applicati alle colonne di $X$ un'alla volta, queste riflessioni rendono $X$ triangolare superiore. Ogni riflessione è ortogonale, quindi conserva le lunghezze e non aumenta il numero di condizione. Alston Householder introdusse questo metodo per rendere triangolare una matrice nel 1958 [@householder1958] e Gene Golub lo usò nel 1965 per risolvere problemi di minimi quadrati senza la matrice delle equazioni normali [@golub1965b].

::: algorithm alg:ols-qr (Minimi quadrati con QR di Householder)
In ingresso: una matrice $X$ di dimensioni $n \times p$ con $n \ge p$, e $\mathbf{y} \in \mathbb{R}^n$. In uscita: $\hat{\boldsymbol{\beta}}$, oppure un avviso che le colonne sono linearmente dipendenti.

1. Copia $X$ in $R$. Per $k = 1, \dots, p$:
2. Sia $\mathbf{a}$ il vettore degli elementi $k, \dots, n$ della colonna $k$ di $R$. Se $\lVert\mathbf{a}\rVert$ è inferiore a una piccola tolleranza moltiplicata per la dimensione di $X$, fermati: la colonna $k$ sta nello spazio generato dalle colonne precedenti.
3. Sia $\alpha = -\operatorname{sign}(a_1)\lVert\mathbf{a}\rVert$ e $\mathbf{v} = \mathbf{a} - \alpha\mathbf{e}_1$. Applica la riflessione di $\mathbf{v}$ alle righe $k, \dots, n$ delle colonne $k, \dots, p$ di $R$, e conserva $\mathbf{v}$.
4. Applica le $p$ riflessioni memorizzate, in ordine, a $\mathbf{y}$, e sia $\mathbf{c}$ il vettore dei primi $p$ elementi del risultato.
5. Risolvi il sistema triangolare $R\hat{\boldsymbol{\beta}} = \mathbf{c}$, con il blocco superiore $p \times p$ di $R$, per sostituzione all'indietro.
:::

Il segno di $\alpha$ è opposto al segno di $a_1$, così che $a_1 - \alpha$ è una somma di due numeri dello stesso segno e nessuna cifra si cancella. Il programma non forma $Q_1$ per risolvere il problema. Conserva i vettori $\mathbf{v}$ e applica le riflessioni a $\mathbf{y}$. Ecco il passo 3 in `HouseholderQR`:

```go file=examples/P2/regress/regress.go region=householder
norm := colNorm(R, k, k) // the length of the column below row k
if norm <= 1e-13*scale {
    return nil, ErrRank // column k is in the span of the others
}
alpha := -math.Copysign(norm, R[k][k])
v := make([]float64, n-k)
for i := k; i < n; i++ {
    v[i-k] = R[i][k]
}
v[0] -= alpha // v = a - alpha e_1, with no cancellation
vv := dot(v, v)
for j := k; j < p; j++ { // apply H = I - 2 v v^T / (v^T v)
    s := 0.0
    for i := k; i < n; i++ {
        s += v[i-k] * R[i][j]
    }
    s *= 2 / vv
    for i := k; i < n; i++ {
        R[i][j] -= s * v[i-k]
    }
}
```

La variabile `scale` è la massima lunghezza di colonna di $X$, e il test del passo 2 scopre una matrice del disegno difettosa, come quella con un indicatore di troppo del @pit:ols-dummy-trap, con l'errore `ErrRank`. La fattorizzazione costa circa $2np^2 - \frac23p^3$ operazioni, al massimo il doppio del costo di formare $X^{\mathsf T}X$.

## La diagnostica dalla fattorizzazione

La fattorizzazione dà le altre quantità del capitolo senza formare $X^{\mathsf T}X$. Da $X = Q_1R$ e $Q_1^{\mathsf T}Q_1 = I$,
$$ H = Q_1R(R^{\mathsf T}R)^{-1}R^{\mathsf T}Q_1^{\mathsf T} = Q_1Q_1^{\mathsf T} , \qquad (X^{\mathsf T}X)^{-1} = R^{-1}R^{-\mathsf T} . $$
Quindi il valore di leva $h_{ii}$ è il quadrato della lunghezza della riga $i$ di $Q_1$, e gli errori standard richiedono solo l'inversa della matrice triangolare $R$. `Fit` calcola i coefficienti, i residui, i valori di leva, $s^2$, gli errori standard e le statistiche $t$ in questo modo. I metodi del modello adattato danno le altre misure diagnostiche, gli intervalli per un coefficiente e gli errori standard per una nuova riga. `Ridge` risolve il problema ridge come problema di minimi quadrati con la matrice $\begin{bmatrix} X \\ \sqrt\lambda I \end{bmatrix}$ con la risposta $(\mathbf{y}, \mathbf{0})$, di nuovo con QR. Penalizza ogni colonna, quindi dagli colonne centrate e standardizzate senza intercetta.

::: pitfall pit:ols-raw-powers (Le potenze grezze rendono una matrice del disegno pessima)
Le potenze $x, x^2, x^3, \dots$ di una variabile lontana da 0 sono quasi parallele, come mostra l'@ex:ols-ill-conditioned. Prima centra e standardizza la variabile, oppure usa polinomi ortogonali. Il modello e i valori previsti non cambiano, ma il numero di condizione può diminuire di molti ordini di grandezza.
:::

::: check chk:ols-computing
1. Una matrice del disegno ha $\kappa(X) = 10^6$. Quante cifre possono perdere le equazioni normali? E la QR?
2. Perché $\kappa(X^{\mathsf T}X) = \kappa(X)^2$? Usa la SVD.
3. Per $X = Q_1R$, dimostra che $\sum_i h_{ii} = p$ da $Q_1^{\mathsf T}Q_1 = I$.
:::
