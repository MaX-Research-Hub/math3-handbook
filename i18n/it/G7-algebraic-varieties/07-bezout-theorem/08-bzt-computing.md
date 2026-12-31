---
title: Calcolo dei numeri
source: content/G7-algebraic-varieties/07-bezout-theorem/08-bzt-computing.md
source_hash: "a1d6bc8f"
translator: agent
reviewed_by: ""
---

## Le sette regole come programma

La dimostrazione del @thm:bzt-rules è un algoritmo, ma suppone che il numero sia finito. Un programma non lo sa in anticipo. Il @thm:bzt-bezout aiuta: se $f$ e $g$ hanno gradi $d$ ed $e$ e $i_p(f, g)$ è finito, allora $i_p(f, g) \le de$. Per vederlo, dividi $f$ e $g$ per il loro massimo comune divisore. Non è $0$ in $p$, quindi il numero non cambia. Poi usa il teorema per i due quozienti.

::: algorithm alg:bzt-number (Il numero d'intersezione nell'origine)
*Input:* polinomi non nulli $f, g \in k[x, y]$ di gradi $d$ ed $e$. *Output:* $i_0(f, g)$, un intero o $\infty$.

1. Poni $n = 0$.
2. Se $f(0, 0) \ne 0$ oppure $g(0, 0) \ne 0$, restituisci $n$.
3. Siano $r$ e $s$ i gradi di $f(x, 0)$ e $g(x, 0)$, con $-1$ per il polinomio nullo. Se $r > s$, scambia $f$ e $g$.
4. Se $r = s = -1$, restituisci $\infty$.
5. Se $r = -1$, aggiungi a $n$ l'ordine dello zero di $g(x, 0)$ in $0$, e sostituisci $f$ con $f/y$.
6. Se $r \ge 0$, sostituisci $g$ con $g - cx^{s - r}f$, dove $c$ annulla il termine principale di $g(x, 0)$. Se il risultato è $0$, restituisci $\infty$.
7. Se $n > de$, restituisci $\infty$. Altrimenti torna al passo 2.
:::

```go file=examples/G7/bezout/bezout.go region=number
n := 0
for n <= limit {
    if f[[3]int{}] != 0 || g[[3]int{}] != 0 { // a constant term
        return n
    }
    r, a := f.bottom() // the degree of f(x, 0) and its leading coefficient
    s, b := g.bottom() // the degree is -1 if y divides the polynomial
    if r > s {
        f, g, r, s, a, b = g, f, s, r, b, a
    }
    if r < 0 && s < 0 {
        return Infinite // y divides both
    }
    if r < 0 { // f = y f_1, and i(y, g) is the order of g(x, 0)
        n += g.order()
        f = f.shift(0, -1)
        continue
    }
    g = g.minus(f.shift(s-r, 0), b*inverse(a, p), p)
    if len(g) == 0 {
        return Infinite // f divides g
    }
}
return Infinite
```

Il passo 5 aggiunge almeno $1$ a $n$. Il passo 6 abbassa $r + s$, quindi si esegue un numero finito di volte di seguito. Perciò l'algoritmo termina. Al passo 4 la retta $y = 0$ è una componente comune, e il risultato $0$ al passo 6 significa che $f$ divide $g$. Gli altri passi seguono le regole, quindi l'output è corretto.

Tutti i passi restano nel campo dei coefficienti, e danno il numero su un campo algebricamente chiuso che lo contiene. Il programma funziona su $\mathbb{F}_p$. Per un altro punto cambia prima le coordinate. Su $\mathbb{F}_{101}$ trova $4$ e $5$ per i due punti dell'@ex:bzt-cusp-node, $14$ per l'@ex:bzt-fourteen e $16$ per il @pit:bzt-points.

## Tutti i numeri da un solo risultante

La @prop:bzt-resultant dà i numeri di tutti i punti comuni da un solo determinante di una matrice di Sylvester (A5, @exr:splf-sylvester).

::: algorithm alg:bzt-resultant (Il risultante per interpolazione)
*Input:* forme $F$ e $G$ di gradi $d, e \ge 1$ con coefficienti in $\mathbb{F}_p$, dove $de < p$ e $[0 : 1 : 0]$ non appartiene a nessuna delle due. *Output:* il polinomio $R(x, 1)$ con $R = \operatorname{Res}_y(F, G)$.

1. Per $a = 0, 1, \dots, de$ calcola il determinante della matrice di Sylvester di $F(a, y, 1)$ e $G(a, y, 1)$. Questo è $R(a, 1)$.
2. Restituisci il polinomio di grado al più $de$ con questi valori.
:::

```go file=examples/G7/bezout/bezout.go region=resultant
values := make([]int, d*e+1)
for a := range values {
    values[a] = sylvester(f.column(a, d, p), g.column(a, e, p), p)
}
return interpolate(values, p)
```

Il passo 1 è corretto perché i coefficienti di $y^d$ in $F$ e di $y^e$ in $G$ sono costanti. Perciò l'ordine della matrice è la stessa per ogni $a$. Al passo 2 i $de + 1$ numeri $a$ sono distinti in $\mathbb{F}_p$, poiché $de < p$.

Se $R = 0$, le curve hanno una componente comune. Altrimenti dividi $R(x, 1)$ per $x - a$ quante volte è possibile, per ogni $a \in \mathbb{F}_p$. Questo dà l'ordine di $R$ in $[a : 1]$, e l'ordine in $[1 : 0]$ è $de - \deg R(x, 1)$. Il fattore che resta non ha zeri in $\mathbb{F}_p$ e corrisponde a punti comuni fuori da $\mathbb{P}^2(\mathbb{F}_p)$.

Per l'@ex:bzt-ellipses il programma restituisce i coefficienti di $9(5x^2 - 4)^2$. Abbiamo inoltre provato tutti e due i programmi su $100$ coppie casuali di curve di grado da $1$ a $4$ su $\mathbb{F}_{101}$. Le regole danno i numeri nei punti comuni in $\mathbb{P}^2(\mathbb{F}_{101})$. Per il risultante abbiamo cambiato le coordinate finché la somma dei suoi ordini negli zeri in $\mathbb{P}^1(\mathbb{F}_{101})$ coincideva con questi numeri. Questo accade quando nessun punto comune fuori da $\mathbb{P}^2(\mathbb{F}_{101})$ sta su uno di questi zeri. Il grado di $R$ è stato $de$ in ogni caso.

::: check chk:bzt-computing
1. Segui l'@alg:bzt-number per $f = y^2 - x^2$ e $g = y^2 - x^3$.
2. Seguilo per $f = x + xy$ e $g = x + x^2$. Che cosa succederebbe senza il passo 7?
3. Due coniche su $\mathbb{F}_{101}$ hanno risultante $R(x, 1) = (x - 3)q(x)$, dove $q$ è irriducibile su $\mathbb{F}_{101}$ di grado $3$. Quanti punti comuni hanno le due coniche, e quanti di questi stanno in $\mathbb{P}^2(\mathbb{F}_{101})$?
:::
