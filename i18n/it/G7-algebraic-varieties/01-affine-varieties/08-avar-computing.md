---
title: Altri campi e calcolo
source: content/G7-algebraic-varieties/01-affine-varieties/08-avar-computing.md
source_hash: "1413048f"
translator: agent
reviewed_by: ""
---

Il dizionario della @sec:avar-dictionary richiede un campo algebricamente chiuso. Questa sezione mostra che cosa non funziona su $\mathbb{R}$ e su un campo finito, e che cosa si può calcolare lì.

## Punti reali

Sia $V_{\mathbb{R}}(f)$ l'insieme degli zeri reali di un polinomio $f \in \mathbb{R}[x, y]$. La @fig:avar-real li mostra per $f = x^2 + y^2 - c$ e tre valori di $c$.

::: figure fig:avar-real {fig=g7-avar-real width=0.95}
I punti reali di $x^2 + y^2 = c$ per $c = 1$, $c = 0$ e $c = -1$: una circonferenza, un punto, nessun punto. Su $\mathbb{C}$ i tre insiemi degli zeri sono infiniti, e le rette $x = a$ incontrano ognuno di essi in due punti, tranne quando $a^2 = c$.
:::

Per $c = -1$ l'ideale $(x^2 + y^2 + 1)$ è primo in $\mathbb{R}[x, y]$ e non è l'ideale unità, ma il suo insieme degli zeri è vuoto. Per $c = 0$ l'insieme degli zeri è l'origine, e l'ideale dell'origine è $(x, y)$, non $(x^2 + y^2)$. Quindi gli ideali primi non corrispondono più agli insiemi chiusi irriducibili. Neppure un ideale massimale deve venire da un punto: l'ideale $(x^2 + 1)$ di $\mathbb{R}[x]$ ha come campo residuo $\mathbb{C}$.

Un disegno di punti reali può anche ingannare. Gli zeri reali di $f = y^2 - x^2(x - 1)$ sono l'origine e un ramo con $x \geq 1$. Eppure $f$ è irriducibile, anche su $\mathbb{C}$, per l'@exr:avar-square-irreducible. Su $\mathbb{C}$ l'isomorfismo $(x, y) \mapsto (-x, iy)$ del piano trasporta questa curva nella cubica nodale, e l'origine è il suo punto doppio.

Su $\mathbb{R}$ ogni insieme degli zeri di un numero finito di polinomi è l'insieme degli zeri di uno solo, la somma dei loro quadrati. Quindi $V_{\mathbb{R}}(x, y) = V_{\mathbb{R}}(x^2 + y^2)$. L'@exr:avar-real-one-equation indica per quali campi esiste un trucco di questo genere.

## Punti su un campo finito

Su $\mathbb{F}_q$ il polinomio $x^q - x$ si annulla in ogni elemento del campo e non è $0$. Quindi un polinomio è più della sua funzione sui punti di $\mathbb{F}_q$, e l'ideale dell'insieme $\mathbb{F}_q$ è $(x^q - x)$. Tutti gli insiemi di punti in $\mathbb{F}_q^n$ sono finiti, quindi tutti sono chiusi. La topologia non dà nessuna informazione.

Quello che resta è contare. Siano $f_1, \dots, f_r$ con coefficienti in $\mathbb{F}_q$, e sia $X = V(f_1, \dots, f_r)$ sulla chiusura algebrica di $\mathbb{F}_q$. I punti di $X$ con coordinate in $\mathbb{F}_q$ formano l'insieme finito $X(\mathbb{F}_q)$.

::: algorithm alg:avar-points (I punti di una varietà su $\mathbb{F}_p$)
Input: un numero primo $p$, e polinomi $f_1, \dots, f_r$ in $n$ variabili su $\mathbb{F}_p$. Output: l'elenco dei punti di $X(\mathbb{F}_p)$.

1. Parti dal punto $a = (0, \dots, 0)$.
2. Se $f_1(a) = \dots = f_r(a) = 0$, aggiungi $a$ all'elenco.
3. Passa al punto successivo secondo l'ordine delle cifre: aumenta l'ultima coordinata di $1$ e, quando raggiunge $p$, mettila a $0$ e aumenta la coordinata che la precede. Se la prima coordinata raggiunge $p$, fermati. Altrimenti ripeti il passo 2.
:::

```go file=examples/G7/affine/affine.go region=points
a := make([]int, n) // the point (0, ..., 0)
for {
    if allZero(fs, a, p) {
        out = append(out, slices.Clone(a))
    }
    i := n - 1
    for i >= 0 && a[i] == p-1 {
        a[i] = 0
        i--
    }
    if i < 0 {
        return out
    }
    a[i]++
}
```

L'algoritmo verifica $p^n$ punti, quindi è adatto solo a $p$ e $n$ piccoli. Il programma produce questa tabella.

| Varietà | $p = 3$ | $p = 5$ | $p = 7$ | $p = 11$ | ogni $p$ dispari |
|---|---|---|---|---|---|
| retta $\mathbb{A}^1$ | 3 | 5 | 7 | 11 | $p$ |
| cuspide $y^2 = x^3$ | 3 | 5 | 7 | 11 | $p$ |
| nodo $y^2 = x^3 + x^2$ | 2 | 4 | 6 | 10 | $p - 1$ |
| iperbole $xy = 1$ | 2 | 4 | 6 | 10 | $p - 1$ |
| $\mathrm{SL}_2$ | 24 | 120 | 336 | 1320 | $p^3 - p$ |

Le formule hanno dimostrazioni brevi. L'iperbole ha un punto per ogni $x \neq 0$. L'applicazione $t \mapsto (t^2, t^3)$ dell'@ex:avar-cusp e la sua inversa, $0$ nella cuspide e $y/x$ altrove, mandano punti su $\mathbb{F}_p$ in punti su $\mathbb{F}_p$. Quindi la cuspide ha $p$ punti. Allo stesso modo, la @prop:avar-node-points conta i punti del nodo: ci sono $p$ valori di $t$, e due di essi danno l'origine. Per $\mathrm{SL}_2$ contiamo le soluzioni di $ad - bc = 1$. Se $a \neq 0$, allora $b$ e $c$ sono liberi e $d = (1 + bc)/a$, il che dà $(p - 1)p^2$ matrici. Se $a = 0$, allora $bc = -1$ e $d$ è libero, il che dà $(p - 1)p$ matrici. La somma è $p^3 - p$.

Varietà isomorfe hanno lo stesso numero di punti se l'isomorfismo e la sua inversa hanno coefficienti in $\mathbb{F}_p$. La cuspide mostra che il viceversa è falso.

## L'equazione di una curva polinomiale

Siano $u, v \in k[t]$ polinomi, non tutti e due costanti. L'applicazione $t \mapsto (u(t), v(t))$ manda la retta nel piano. Qual è l'equazione della sua immagine? Ci serve la condizione su $(a, b)$ affinché i polinomi $u(t) - a$ e $v(t) - b$ abbiano una radice comune. Il risultante (A5, @def:splf-resultant) la controlla.

::: proposition prop:avar-implicit (L'equazione implicita) {lean="none: Mathlib has the resultant of two polynomials, but not that its zero set is the image of a parametrized curve"}
Siano $u, v \in k[t]$ non costanti, e sia
$$ R(x, y) = \operatorname{Res}_t(u(t) - x, \, v(t) - y) \in k[x, y] . $$ {#eq:avar-implicit}
Allora $V(R)$ è l'immagine dell'applicazione $\varphi(t) = (u(t), v(t))$. Quindi l'immagine è chiusa. Esistono un polinomio irriducibile $F$, una costante $c \neq 0$ e un $e \geq 1$ tali che $R = cF^e$, e $I(\varphi(\mathbb{A}^1)) = (F)$.
:::

::: proof
I coefficienti direttori di $u(t) - x$ e $v(t) - y$ come polinomi in $t$ sono costanti, poiché $u$ e $v$ non sono costanti. Il risultante è un polinomio nei coefficienti, il determinante di Sylvester (A5, @sec:splf-symmetric). Quindi il valore $R(a, b)$ è il risultante di $u(t) - a$ e $v(t) - b$. È $0$ esattamente quando questi due polinomi hanno una radice comune $t$ in $k$, cioè quando $(a, b) = \varphi(t)$ per qualche $t$. Quindi $V(R) = \varphi(\mathbb{A}^1)$.

Questo insieme è irriducibile, essendo l'immagine di uno spazio irriducibile con un'applicazione continua. È infinito, poiché $u$ assume ogni valore, e non è il piano, poiché solo un numero finito di $t$ soddisfa $u(t) = 0$. Quindi $R$ non è né $0$ né costante. Per la @prop:avar-hypersurface, $V(R)$ ha tante componenti quanti sono i fattori irriducibili distinti di $R$. Quindi $R = cF^e$ e l'ideale di $V(R)$ è $(F)$.
:::

L'esponente $e$ può essere maggiore di $1$. Per $\varphi(t) = (t^2, t^4)$ ogni punto dell'immagine tranne l'origine proviene da due valori di $t$ (in caratteristica diversa da $2$), e $R = (y - x^2)^2$.

Con il determinante di Sylvester un programma può calcolare $R$ senza le radici.

::: algorithm alg:avar-implicit (L'equazione di una curva polinomiale)
Input: polinomi non costanti $u, v \in \mathbb{Z}[t]$ di gradi $m$ e $n$. Output: il polinomio $R(x, y) = \operatorname{Res}_t(u(t) - x, v(t) - y)$ in $\mathbb{Z}[x, y]$.

1. Costruisci la matrice di Sylvester di dimensione $m + n$. Ha $n$ righe con i coefficienti di $u(t) - x$ e $m$ righe con quelli di $v(t) - y$, ogni riga spostata di una posizione a destra rispetto alla precedente.
2. Esamina gli insiemi $S$ di colonne, con ogni sottoinsieme di $S$ prima di $S$. Per un insieme $S$ di $s$ colonne calcola il minore $d(S)$ delle prime $s$ righe e delle colonne in $S$. Parti da $d(\emptyset) = 1$ ed espandi lungo l'ultima riga.
3. Restituisci $d(S)$ per l'insieme $S$ di tutte le colonne.
:::

```go file=examples/G7/affine/affine.go region=implicit
mat := sylvester(u, v) // the entries are polynomials in x and y
size := len(mat)
minor := make([]Poly, 1<<size) // S is a set of columns, as a bit mask
minor[0] = Poly{{0, 0}: 1}
for S := 1; S < 1<<size; S++ {
    row := mat[bits.OnesCount(uint(S))-1] // the last row of the minor
    d, sign := Poly{}, int64(1)
    for j := size - 1; j >= 0; j-- {
        if S>>j&1 == 1 {
            d.addMul(sign, row[j], minor[S&^(1<<j)])
            sign = -sign
        }
    }
    minor[S] = d
}
return minor[1<<size-1]
```

Non avviene alcuna divisione, quindi il risultato si può ridurre modulo un numero primo qualsiasi che non divida i coefficienti direttori di $u$ e $v$. Il programma restituisce $y^2 - x^3 - x^2$ per il nodo e $y^2 - x^3$ per la cuspide.

::: check chk:avar-computing
1. Calcola $\operatorname{Res}_t(t^2 - x, t^3 - y)$ con la formula del prodotto di A5.
2. Trova l'ideale di tutti i polinomi in $\mathbb{F}_3[x]$ che si annullano in ogni punto di $\mathbb{F}_3$.
3. Confronta l'insieme degli zeri di $x^2 + y^2$ su $\mathbb{R}$ e su $\mathbb{C}$. Quali sono le componenti?
:::
