---
title: Polinomi irriducibili su campi finiti
source: content/A4-rings/06-irreducibility/04-irrt-finite-fields.md
source_hash: "46cf4758"
translator: agent
reviewed_by: ""
---

Su $\mathbb{F}_p$ ci sono esattamente $p^n$ polinomi monici di grado $n$, poiché ciascuno degli $n$ coefficienti dopo quello direttore può assumere $p$ valori. Ci si può quindi chiedere quanti di essi siano irriducibili. Gauss trovò la risposta. Deriva da un solo polinomio, $x^{p^n} - x$, che contiene esattamente una volta ogni polinomio irriducibile monico il cui grado divide $n$.

## Il conteggio

Indichiamo con $N_p(n)$ il **numero di polinomi irriducibili** su $\mathbb{F}_p$ monici di grado $n$. Su $\mathbb{F}_2$ i primi valori si elencano facilmente:

- grado 1: $x$ e $x + 1$, quindi $N_2(1) = 2$;
- grado 2: solo $x^2 + x + 1$, quindi $N_2(2) = 1$;
- grado 3: $x^3 + x + 1$ e $x^3 + x^2 + 1$, quindi $N_2(3) = 2$;
- grado 4: $x^4 + x + 1$, $x^4 + x^3 + 1$ e $x^4 + x^3 + x^2 + x + 1$, quindi $N_2(4) = 3$.

Un polinomio di terzo grado è irriducibile esattamente quando non ha radici, per il @thm:irrt-degree-three, e un polinomio di quarto grado esattamente quando non ha radici e non è divisibile per $x^2 + x + 1$. La @fig:irrt-f2-tree mostra tutti i polinomi monici di grado al più 4 su $\mathbb{F}_2$, con gli irriducibili contrassegnati.

::: figure fig:irrt-f2-tree {fig=a4-irrt-f2-tree width=0.98}
I polinomi monici di grado da 1 a 4 su $\mathbb{F}_2$, rappresentati come un albero. Ogni polinomio è scritto con i suoi coefficienti, dal grado più alto al più basso, quindi $10011$ è $x^4 + x + 1$. I due figli di $f$ sono $xf$ e $xf + 1$. Gli irriducibili sono disegnati come cerchi pieni. La colonna $n$ contiene $2^n$ polinomi e $N_2(n)$ cerchi pieni: 2, 1, 2 e 3.
:::

## Il polinomio che ha come radici tutto un campo

Il fatto principale è una scomposizione. La sua dimostrazione usa la derivata formale di un polinomio su un campo $F$: per $f = \sum a_i x^i$, poniamo $Df = \sum i a_i x^{i - 1}$. Non servono limiti. La derivata è lineare e vale la regola del prodotto $D(fg) = (Df) g + f (Dg)$. Entrambi i membri della regola del prodotto sono lineari in $f$ e in $g$, quindi basta verificarla per $f = x^i$ e $g = x^j$, dove entrambi i membri valgono $(i + j) x^{i + j - 1}$.

::: lemma lem:irrt-squarefree (Un fattore quadrato divide la derivata)
Sia $F$ un campo e $f, g \in F[x]$. Se $g^2$ divide $f$, allora $g$ divide $Df$.
:::

::: proof
Scriviamo $f = g^2 h$. Per la regola del prodotto, $Df = 2g(Dg)h + g^2 Dh = g \cdot (2(Dg)h + g Dh)$.
:::

::: lean lem:irrt-squarefree
:::

::: proposition prop:irrt-frobenius-product (I fattori di $x^{p^n} - x$)
Sia $p$ un primo e $n \geq 1$. In $\mathbb{F}_p[x]$,
$$ x^{p^n} - x = \prod g , $$
dove $g$ varia tra tutti i polinomi irriducibili monici su $\mathbb{F}_p$ il cui grado divide $n$, ciascuno preso una volta.
:::

::: proof
Sia $F = x^{p^n} - x$. Ci sono tre passi.

*Nessun fattore quadrato.* Supponiamo che $g^2 \mid F$ con $\deg g \geq 1$. Per il @lem:irrt-squarefree, $g$ divide $DF = p^n x^{p^n - 1} - 1$. Ma $p^n = 0$ in $\mathbb{F}_p$, quindi $DF = -1$, e nessun polinomio di grado almeno 1 divide $-1$.

*Ogni $g$ di grado che divide $n$ divide $F$.* Sia $g$ irriducibile monico di grado $d$. Per il @thm:rquo-adjoin-root, $K = \mathbb{F}_p[x]/(g)$ è un campo, e ogni elemento è $c_0 + c_1 \alpha + \dots + c_{d-1}\alpha^{d-1}$ in modo unico, con $c_i$ in $\mathbb{F}_p$ e $\alpha$ la classe di $x$. Quindi $K$ ha $p^d$ elementi, e il suo gruppo degli elementi non nulli ha $p^d - 1$ elementi. Per il teorema di Lagrange (@cor:cos-order-divides), $\beta^{p^d - 1} = 1$ per ogni $\beta \neq 0$ in $K$. Quindi $\beta^{p^d} = \beta$ per ogni $\beta$ in $K$, anche per $\beta = 0$. In termini dell'applicazione di Frobenius, $\operatorname{Fr}^d$ è l'identità di $K$. Se $d \mid n$, allora $\operatorname{Fr}^n = (\operatorname{Fr}^d)^{n/d}$ è anch'essa l'identità. Quindi $\alpha^{p^n} = \alpha$, vale a dire la classe di $F$ in $K$ è $0$, e $g \mid F$.

*Ogni fattore irriducibile di $F$ ha grado che divide $n$.* Sia $g$ un fattore irriducibile monico di $F$ di grado $d$, e siano $K$ e $\alpha$ come prima. Allora $\alpha^{p^n} = \alpha$. L'applicazione $\operatorname{Fr}^n$ è un omomorfismo di anelli (@prop:idom-frobenius-hom), e fissa ogni $c$ in $\mathbb{F}_p$, poiché $c^p = c$ (@cor:idom-fermat). Fissa anche $\alpha$, quindi fissa ogni $c_0 + c_1 \alpha + \dots + c_{d-1}\alpha^{d-1}$. Quindi $\operatorname{Fr}^n$ è l'identità di $K$, e allo stesso modo $\operatorname{Fr}^d$. Dividiamo: $n = qd + r$ con $0 \leq r < d$. Allora $\operatorname{Fr}^r = \operatorname{Fr}^n \circ (\operatorname{Fr}^d)^{-q}$ è anch'essa l'identità, quindi tutti i $p^d$ elementi di $K$ sono radici di $x^{p^r} - x$. Se $r \geq 1$, questo polinomio ha grado $p^r < p^d$, e ha al più $p^r$ radici (@thm:pring-roots). Quindi $r = 0$, e $d \mid n$.

Il polinomio $F$ è monico, quindi è il prodotto dei suoi fattori irriducibili monici (@prop:minp-unique-factorization). Per i tre passi, questi sono esattamente gli irriducibili monici $g$ di grado che divide $n$, ciascuno una volta.
:::

Per $p = 2$ e $n = 3$ la proposizione dice
$$ x^8 - x = x (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1) , $$
e infatti i gradi hanno somma $1 + 1 + 3 + 3 = 8$. Il polinomio di secondo grado irriducibile $x^2 + x + 1$ non compare, poiché $2 \nmid 3$.

## La formula di Gauss

::: theorem thm:irrt-count (Conteggio di Gauss dei polinomi irriducibili)
Per ogni primo $p$ e ogni $n \geq 1$,
$$ \sum_{d \mid n} d \, N_p(d) = p^n . $$
:::

::: proof
Confrontiamo i gradi dei due membri della @prop:irrt-frobenius-product. Il membro di sinistra ha grado $p^n$. A destra, ogni divisore $d$ di $n$ contribuisce con $N_p(d)$ fattori di grado $d$.
:::

L'identità determina $N_p(n)$ a partire dai valori nei divisori propri di $n$, quindi fornisce una ricorsione. È la **formula di Gauss**. Alcuni casi:

- $N_p(1) = p$, i polinomi $x - c$;
- $N_p(2) = (p^2 - p)/2$;
- $N_p(\ell) = (p^\ell - p)/\ell$ per un primo $\ell$, poiché i divisori di $\ell$ sono $1$ e $\ell$;
- $N_p(4) = (p^4 - p^2)/4$, poiché $p^4 = N_p(1) + 2N_p(2) + 4N_p(4)$ e $N_p(1) + 2N_p(2) = p^2$.

Nella terza riga ritroviamo il piccolo teorema di Fermat: $N_p(\ell)$ è un intero, quindi $\ell$ divide $p^\ell - p$. L'inversione di Möbius trasforma la ricorsione in una formula chiusa (@exr:irrt-count-formula).

::: corollary cor:irrt-exists (Polinomi irriducibili di ogni grado)
Per ogni primo $p$ e ogni $n \geq 1$,
$$ \frac{p^n - p^{\lfloor n/2 \rfloor + 1}}{n} < N_p(n) \leq \frac{p^n}{n} . $$
In particolare $N_p(n) \geq 1$, ed esiste un campo con $p^n$ elementi.
:::

::: proof
la limitazione superiore vale poiché ogni termine della somma nel @thm:irrt-count è almeno $0$. Ogni divisore proprio $d$ di $n$ è al più $m = \lfloor n/2 \rfloor$, e $d N_p(d) \leq p^d$ per la limitazione superiore per $d$. Quindi
$$ p^n - n N_p(n) = \sum_{d \mid n,\, d < n} d \, N_p(d) \leq \sum_{d=1}^{m} p^d = \frac{p^{m+1} - p}{p - 1} < p^{m + 1} . $$
Questa è la limitazione inferiore. Poiché $m + 1 \leq n$, la limitazione inferiore è almeno $0$, quindi $N_p(n) \geq 1$. Per un irriducibile $g$ di grado $n$, il campo $\mathbb{F}_p[x]/(g)$ ha $p^n$ elementi.
:::

Quasi esattamente una frazione $1/n$ dei polinomi monici di grado $n$ è irriducibile. La @fig:irrt-count confronta $N_2(n)$ con $2^n/n$. C'è una somiglianza con i numeri primi. Un numero con $n$ cifre è primo con probabilità circa $1/(n \ln 10)$, per il teorema dei numeri primi, e un polinomio di grado $n$ è irriducibile con probabilità circa $1/n$. Per i polinomi il termine d'errore è piccolo e facile da dimostrare.

::: figure fig:irrt-count {fig=a4-irrt-count width=0.9}
Il numero $N_2(n)$ di polinomi irriducibili monici di grado $n$ su $\mathbb{F}_2$ per $n = 1, \dots, 12$, come punti, accanto alla curva $2^n/n$, su scala logaritmica. I valori sono $2, 1, 2, 3, 6, 9, 18, 30, 56, 99, 186, 335$. Da $n = 5$ in poi, i punti sono difficili da distinguere dalla curva.
:::

## Conteggio per ricerca

Un programma può contare i polinomi irriducibili controllando ogni polinomio monico con l'@alg:irrt-finite-field. Questo è lento, poiché controlla $p^n$ polinomi, ma è indipendente dalla teoria e verifica la formula.

::: algorithm alg:irrt-count (Conteggio degli irriducibili monici di grado n)
1. imposta $N = 0$
2. per ciascuno dei $p^n$ polinomi monici $f$ di grado $n$ su $\mathbb{F}_p$
3. | se $f$ è irriducibile per l'@alg:irrt-finite-field, aggiungi 1 a $N$
4. restituisci $N$
:::

```go file=examples/A4/irreducible/irreducible.go region=count
// CountIrreducible returns the number of monic irreducible polynomials of
// degree n over F_p, by testing each of the p^n monic polynomials.
func CountIrreducible(p, n int) int {
    count := 0
    for _, f := range Monics(p, n) {
        if IsIrreducibleFp(f) {
            count++
        }
    }
    return count
}

// GaussCount returns the same number by Gauss's formula, in the form
// p^n = sum of d N(d) over the divisors d of n: N(n) is p^n minus the
// terms of the proper divisors, divided by n.
func GaussCount(p, n int) int {
    pw := func(k int) int {
        r := 1
        for i := 0; i < k; i++ {
            r *= p
        }
        return r
    }
    s := pw(n)
    for d := 1; d < n; d++ {
        if n%d == 0 {
            s -= d * GaussCount(p, d)
        }
    }
    return s / n
}
```

I test del pacchetto confrontano le due funzioni per $p = 2$ e $n \leq 10$, per $p = 3$ e $n \leq 6$, per $p = 5$ e $n \leq 4$, e per $p = 7$ e $n \leq 3$. Concordano in ogni caso. Per esempio, esistono $N_3(3) = (27 - 3)/3 = 8$ polinomi irriducibili monici di terzo grado su $\mathbb{F}_3$.

::: check chk:irrt-finite-fields
1. Calcola $N_3(2)$ e $N_5(2)$, ed elenca i polinomi di secondo grado irriducibili monici su $\mathbb{F}_3$.
2. Calcola $N_2(6)$ dalla formula.
3. Scomponi $x^4 - x$ su $\mathbb{F}_2$, e verifica la @prop:irrt-frobenius-product per $n = 2$.
4. Perché $x^9 - x$ su $\mathbb{F}_3$ non è divisibile per $x^3 - x + 1$?
:::
