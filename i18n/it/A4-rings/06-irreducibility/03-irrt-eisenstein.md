---
title: Il criterio di Eisenstein
source: content/A4-rings/06-irreducibility/03-irrt-eisenstein.md
source_hash: "73e5bbda"
translator: agent
reviewed_by: ""
---

Il criterio della sezione precedente richiede una riduzione irriducibile. Il criterio di Eisenstein lavora nella situazione opposta: la riduzione modulo $p$ è il più riducibile possibile, una costante per $x^n$. Un'ulteriore condizione sul termine noto vieta allora una scomposizione su $\mathbb{Z}$.

## Il criterio

::: definition def:irrt-eisenstein (Polinomio di Eisenstein)
Sia $f = a_n x^n + \dots + a_1 x + a_0$ in $\mathbb{Z}[x]$ di grado $n \geq 1$, e sia $p$ un primo. Allora $f$ è un **polinomio di Eisenstein** in $p$ quando

1. $p$ divide $a_0, a_1, \dots, a_{n-1}$;
2. $p$ non divide $a_n$;
3. $p^2$ non divide $a_0$.
:::

::: lean def:irrt-eisenstein
:::

Per esempio, $x^3 + 6x^2 - 9x + 3$ è un polinomio di Eisenstein in 3, e $2x^5 - 10x + 15$ lo è in 5. Il polinomio $x^2 + 2x + 4$ non lo è in 2, poiché $4$ è divisibile per $2^2$.

::: theorem thm:irrt-eisenstein (Criterio di Eisenstein)
Un polinomio di Eisenstein $f$ in un primo $p$ è irriducibile in $\mathbb{Q}[x]$. Se $f$ è anche primitivo, allora è irriducibile in $\mathbb{Z}[x]$.
:::

L'enunciato è il **criterio di Eisenstein**. La dimostrazione riduce modulo $p$ e usa la fattorizzazione unica in $\mathbb{F}_p[x]$.

::: proof
Sia $c$ il contenuto di $f$ e $f_0 = f/c$, un polinomio primitivo. Il primo $p$ non divide $c$, poiché $c$ divide $a_n$. Quindi $f_0$ è anche un polinomio di Eisenstein in $p$. Infatti $p \mid a_i$ e $p \nmid c$ danno $p \mid a_i / c$ per $i < n$, il primo $p$ non divide $a_n / c$, e $p^2 \mid a_0/c$ darebbe $p^2 \mid a_0$.

Supponiamo che $f$, e quindi $f_0$, si scomponga in $\mathbb{Q}[x]$ in fattori di gradi $m \geq 1$ e $k \geq 1$. Per la @prop:pring-irreducible-over-fraction-field, $f_0 = gh$ in $\mathbb{Z}[x]$ con $\deg g = m$ e $\deg h = k$. Riduciamo modulo $p$. Tutti i coefficienti di $f_0$ tranne quello direttore si annullano, quindi
$$ \overline{g} \, \overline{h} = \overline{f_0} = \overline{b} \, x^n , $$
dove $b \neq 0$ in $\mathbb{F}_p$ è la classe del coefficiente direttore di $f_0$. Il polinomio $x$ è irriducibile, quindi per la fattorizzazione unica i fattori monici di $\overline{g}$ e $\overline{h}$ sono potenze di $x$. I gradi di $\overline{g}$ e $\overline{h}$ sono al più $m$ e $k$, e la loro somma è $n = m + k$. Quindi $\overline{g} = u x^m$ e $\overline{h} = v x^k$ con costanti $u$ e $v$.

Poiché $m \geq 1$ e $k \geq 1$, i termini noti di $\overline{g}$ e $\overline{h}$ sono $0$. Quindi $p$ divide i termini noti $g(0)$ e $h(0)$, e $p^2$ divide il loro prodotto $g(0) h(0) = a_0 / c$. Questo contraddice la terza condizione. Quindi $f$ è irriducibile in $\mathbb{Q}[x]$.

Se $f$ è primitivo, una scomposizione in $\mathbb{Z}[x]$ in fattori non invertibili non ha altri fattori costanti oltre a $\pm 1$, come nella dimostrazione del @thm:irrt-mod-p. Avrebbe quindi due fattori di grado almeno 1, che abbiamo escluso.
:::

::: lean thm:irrt-eisenstein
:::

La dimostrazione usa la terza condizione solo alla fine, e la condizione è necessaria. Il polinomio $x^2 - 4 = (x - 2)(x + 2)$ soddisfa le prime due condizioni per il primo 2. I suoi fattori si riducono a $x$ e $x$, e $2^2$ divide $-4$.

## Due conseguenze

::: corollary cor:irrt-x-n-minus-p (I polinomi $x^n - p$)
Per ogni $n \geq 1$ e ogni primo $p$, il polinomio $x^n - p$ è irriducibile su $\mathbb{Q}$.
:::

::: proof
Il polinomio è un polinomio di Eisenstein in $p$: il primo $p$ divide tutti i coefficienti sotto quello direttore, il coefficiente direttore è 1, e $p^2 \nmid -p$.
:::

::: lean cor:irrt-x-n-minus-p
:::

Quindi $\mathbb{Q}[x]$ ha polinomi irriducibili di ogni grado. Su $\mathbb{C}$ compare solo il grado 1, per il teorema fondamentale dell'algebra, e su $\mathbb{R}$ solo i gradi 1 e 2. Il corollario mostra anche che $\sqrt[n]{p}$ è irrazionale per $n \geq 2$. Una radice razionale di $x^n - p$ darebbe un fattore di grado 1. La stessa dimostrazione funziona per $x^n - m$ quando un certo primo $p$ divide $m$ e $p^2$ non lo divide.

Il criterio si può disegnare. Segniamo il punto $(i, v_i)$ per ogni coefficiente non nullo $a_i$, dove $v_i$ è l'esponente di $p$ in $a_i$. Per un polinomio di Eisenstein il punto $(n, 0)$ sta sulla riga inferiore, il punto $(0, 1)$ sta sulla seconda riga, e tutti gli altri punti sono ad altezza almeno 1 (@fig:irrt-eisenstein-newton). Il segmento da $(0, 1)$ a $(n, 0)$ ha pendenza $-1/n$ e non passa per alcun altro punto a coordinate intere. Questo disegno è il poligono di Newton di $f$ in $p$. I suoi segmenti descrivono i fattori di $f$ sul campo dei numeri $p$-adici, e un segmento senza punti del reticolo al suo interno corrisponde a un solo fattore.

::: figure fig:irrt-eisenstein-newton {fig=a4-irrt-eisenstein-newton width=0.9}
Gli esponenti di $p = 3$ nei coefficienti di $f = x^5 + 9x^4 + 3x^3 + 18x^2 + 27x + 6$. Il punto sopra $i$ è ad altezza $v_i$, l'esponente di $3$ in $a_i$. A sinistra: tutti i punti stanno sul segmento da $(0, 1)$ a $(5, 0)$ o sopra, che è il bordo inferiore della loro chiusura convessa. A destra: il polinomio $x^4 - 9 = (x^2 - 3)(x^2 + 3)$. Il suo segmento da $(0, 2)$ a $(4, 0)$ passa per il punto del reticolo $(2, 1)$, il criterio di Eisenstein non si applica, e il polinomio si scompone.
:::

## Sostituzione della variabile

Molti polinomi non sono di Eisenstein in alcun primo, ma lo diventano dopo un cambio di variabile.

::: proposition prop:irrt-shift (Le sostituzioni conservano l'irriducibilità)
Sia $R$ un dominio, $f \in R[x]$ e $a \in R$. Allora $f(x)$ è irriducibile in $R[x]$ esattamente quando $f(x + a)$ è irriducibile in $R[x]$.
:::

::: proof
L'applicazione $\sigma : R[x] \to R[x]$ con $\sigma(g)(x) = g(x + a)$ è un omomorfismo di anelli, poiché la sostituzione rispetta somme e prodotti. L'applicazione $\tau$ con $\tau(g)(x) = g(x - a)$ è anch'essa un omomorfismo, e $\sigma$ e $\tau$ sono inverse l'una dell'altra. Quindi $\sigma$ è un isomorfismo di anelli. Un isomorfismo manda gli elementi invertibili in elementi invertibili e i prodotti in prodotti. Quindi manda gli elementi irriducibili in elementi irriducibili, e lo stesso fa la sua inversa.
:::

::: lean prop:irrt-shift
:::

L'esempio principale è il polinomio $\Phi_p(x) = x^{p - 1} + x^{p - 2} + \dots + x + 1 = (x^p - 1)/(x - 1)$ per un primo $p$. Le sue radici sono le radici $p$-esime dell'unità diverse da $1$.

::: proposition prop:irrt-cyclotomic-prime (Il polinomio $\Phi_p$)
Per ogni primo $p$ il polinomio $\Phi_p(x) = x^{p-1} + \dots + x + 1$ è irriducibile su $\mathbb{Q}$.
:::

::: proof
Per la @prop:irrt-shift basta mostrare che $\Phi_p(x + 1)$ è irriducibile. Da $(x - 1)\Phi_p(x) = x^p - 1$ si ricava $x \, \Phi_p(x + 1) = (x + 1)^p - 1$. Il teorema del binomio dà
$$ \Phi_p(x + 1) = \frac{(x + 1)^p - 1}{x} = \sum_{k=1}^{p} \binom{p}{k} x^{k - 1} = x^{p-1} + \binom{p}{p-1} x^{p-2} + \dots + \binom{p}{2} x + p . $$
Il coefficiente direttore è 1. Ogni altro coefficiente $\binom{p}{k}$ con $1 \leq k \leq p - 1$ è divisibile per $p$ (@lem:idom-binomial-mod-p), e il termine noto $p$ non è divisibile per $p^2$. Quindi $\Phi_p(x + 1)$ è un polinomio di Eisenstein in $p$, ed è irriducibile. La @fig:irrt-shift mostra il caso $p = 5$.
:::

::: lean prop:irrt-cyclotomic-prime
:::

::: figure fig:irrt-shift {fig=a4-irrt-shift width=0.9}
I coefficienti di $\Phi_5(x) = x^4 + x^3 + x^2 + x + 1$ e di $\Phi_5(x + 1) = x^4 + 5x^3 + 10x^2 + 10x + 5$, come colonne sopra gli esponenti da $0$ a $4$. A sinistra: prima della sostituzione, ogni coefficiente è $1$, e nessun primo li divide. A destra: dopo la sostituzione, i coefficienti sono i coefficienti binomiali $\binom{5}{k}$. Tutti tranne quello direttore sono divisibili per $5$, e il termine noto $5$ non è divisibile per $25$.
:::

La riduzione modulo $p$ spiega perché la traslazione di 1 sia quella giusta. L'applicazione di Frobenius dà $(x + 1)^p \equiv x^p + 1$ modulo $p$, quindi $\Phi_p(x + 1) \equiv x^{p - 1}$. Allo stesso modo, $\Phi_p(x) \equiv (x - 1)^{p-1}$ modulo $p$. Un polinomio che diventa un polinomio di Eisenstein in $p$ dopo la sostituzione $x \mapsto x + a$ ha sempre la forma $(x - a)^n$ per una costante modulo $p$. Questo dà un modo rapido di escludere una sostituzione.

::: example ex:irrt-no-shift (Nessuna sostituzione funziona per $x^5 - x - 1$)
Sia $f = x^5 - x - 1$, e supponiamo che $f(x + a)$ sia un polinomio di Eisenstein in $p$. Allora $f \equiv (x - a)^5$ modulo $p$. Il coefficiente di $x^4$ dà $5a \equiv 0$, e quello di $x$ dà $5a^4 \equiv -1$. Se $p = 5$, la seconda congruenza diventa $0 \equiv -1$. Se $p \neq 5$, la prima dà $a \equiv 0$, e allora la seconda diventa di nuovo $0 \equiv -1$. Quindi non funziona nessuna sostituzione, con nessun primo, e per questo polinomio ci è servito la @sec:irrt-mod-p.
:::

## Alla ricerca di un primo e di una sostituzione

Per un polinomio a coefficienti interi, un computer può provare le sostituzioni $a = 0, 1, -1, 2, -2, \dots$ fino a un limite. Per ogni sostituzione, i primi candidati sono i fattori primi del termine noto $f(a)$ di $f(x + a)$.

::: algorithm alg:irrt-eisenstein (Ricerca del criterio di Eisenstein)
1. per $a = 0, 1, -1, 2, -2, \dots$ fino a un limite
2. | calcola $g(x) = f(x + a)$ con la regola di Horner
3. | per ogni primo $p$ fino a un limite che divide $g(0)$
4. | | se $g$ è un polinomio di Eisenstein in $p$, restituisci $p$ e $a$
5. restituisci "nessun primo e nessuna sostituzione trovati"
:::

```go file=examples/A4/irreducible/irreducible.go region=eisenstein
// IsEisenstein reports whether f = a_n x^n + ... + a_0 of degree n >= 1
// satisfies Eisenstein's criterion at the prime p: p divides a_0, ...,
// a_(n-1), p does not divide a_n, and p^2 does not divide a_0.
func IsEisenstein(f zpoly.Poly, p int64) bool {
    n := f.Deg()
    if n < 1 {
        return false
    }
    bp := big.NewInt(p)
    r := new(big.Int)
    for i := 0; i < n; i++ {
        if r.Rem(f.Coeff(i), bp).Sign() != 0 {
            return false
        }
    }
    if r.Rem(f.Lead(), bp).Sign() == 0 {
        return false
    }
    return r.Rem(f.Coeff(0), new(big.Int).Mul(bp, bp)).Sign() != 0
}

// EisensteinSearch looks for a shift a with |a| <= maxShift, in the order
// 0, 1, -1, 2, -2, ..., and a prime p such that f(x + a) satisfies
// Eisenstein's criterion at p. The candidates for p are the prime factors of
// the constant term of f(x + a), found by trial division up to primeBound.
// It returns ok = false when no pair is found.
func EisensteinSearch(f zpoly.Poly, maxShift, primeBound int64) (p, a int64, ok bool) {
    for k := int64(0); k <= 2*maxShift; k++ {
        a = (k + 1) / 2
        if k%2 == 0 {
            a = -a
        }
        g := Shift(f, a)
        c := new(big.Int).Abs(g.Coeff(0))
        for _, q := range primesUpTo(primeBound) {
            if new(big.Int).Rem(c, big.NewInt(q)).Sign() == 0 && IsEisenstein(g, q) {
                return q, a, true
            }
        }
    }
    return 0, 0, false
}
```

La ricerca è un criterio a senso unico. Quando riesce, $f$ è irriducibile. Quando fallisce, non impariamo nulla: $x^4 + 4$ è riducibile, e $x^5 - x - 1$ è irriducibile, e la ricerca fallisce in entrambi i casi. I test del pacchetto verificano che la ricerca trovi $p$ e la sostituzione $1$ per $\Phi_p$ con $p \leq 31$, e il primo $3$ con la sostituzione $1$ per $\Phi_9 = x^6 + x^3 + 1$.

::: check chk:irrt-eisenstein
1. Quali tra $x^4 - 6x + 3$, $x^4 + 4x^2 + 8$, $5x^3 + 7x + 14$ e $x^3 + 9x + 18$ sono polinomi di Eisenstein, e in quali primi?
2. Dimostra che $x^2 + x + 2$ diventa un polinomio di Eisenstein dopo una sostituzione.
3. Dimostra che $x^{10} - 6$ è irriducibile su $\mathbb{Q}$.
4. Calcola $\Phi_3(x + 1)$, e verifica che sia un polinomio di Eisenstein in 3.
:::
