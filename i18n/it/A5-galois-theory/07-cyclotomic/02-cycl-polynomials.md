---
title: Polinomi ciclotomici
source: content/A5-galois-theory/07-cyclotomic/02-cycl-polynomials.md
source_hash: "dca09fc3"
translator: agent
reviewed_by: ""
---

Il polinomio minimo di $\zeta_n$ deve avere $\zeta_n$ come radice, e ogni sua radice è un coniugato di $\zeta_n$. L'ipotesi naturale è il prodotto di $x - \zeta$ sulle radici primitive $n$-esime $\zeta$. Questa sezione costruisce tale prodotto e mostra che i suoi coefficienti sono interi.

## Definizione e formula del prodotto

::: definition def:cycl-cyclotomic-polynomial (Polinomio ciclotomico)
Sia $n \geq 1$. Il **polinomio ciclotomico** $n$-esimo è
$$ \Phi_n(x) = \prod_{\substack{1 \leq a \leq n \\ \gcd(a, n) = 1}} (x - \zeta_n^a) , $$
il prodotto di $x - \zeta$ sulle radici primitive $n$-esime dell'unità $\zeta$ in $\mathbb{C}$.
:::

::: lean def:cycl-cyclotomic-polynomial
:::

Quindi $\Phi_n$ è monico di grado $\varphi(n)$. Per un primo $p$, ogni radice $p$-esima dell'unità diversa da 1 è primitiva, perciò
$$ \Phi_p(x) = \frac{x^p - 1}{x - 1} = x^{p-1} + x^{p-2} + \dots + x + 1 . $$
Questo è il polinomio di A4 (@prop:irrt-cyclotomic-prime). Inoltre $\Phi_1 = x - 1$, $\Phi_2 = x + 1$ e $\Phi_4 = (x - i)(x + i) = x^2 + 1$.

::: proposition prop:cycl-product (Formula del prodotto)
Per ogni $n \geq 1$,
$$ x^n - 1 = \prod_{d \mid n} \Phi_d(x) . $$
:::

::: proof
In $\mathbb{C}$, $x^n - 1$ è il prodotto di $x - a$ sulle $n$ radici dell'unità $a$. Ogni radice $a$ ha un ordine $d$ con $d \mid n$, e allora $a$ è una radice primitiva $d$-esima dell'unità. Viceversa ogni radice primitiva $d$-esima con $d \mid n$ è una radice $n$-esima. Raggruppando i fattori $x - a$ secondo l'ordine di $a$ si ottiene il prodotto dei $\Phi_d$.
:::

::: lean prop:cycl-product
:::

Confrontando i gradi si ottiene $\sum_{d \mid n} \varphi(d) = n$, che è di nuovo la @prop:cos-phi-sum. Per $n = 12$ la formula diventa
$$ x^{12} - 1 = \Phi_1\Phi_2\Phi_3\Phi_4\Phi_6\Phi_{12} = (x - 1)(x + 1)(x^2 + x + 1)(x^2 + 1)(x^2 - x + 1)(x^4 - x^2 + 1) . $$
La @fig:cycl-divisors colloca questi fattori sui divisori di 12. Il polinomio $x^d - 1$ per $d \mid 12$ è il prodotto dei fattori fino a $d$.

::: figure fig:cycl-divisors {fig=a5-cycl-divisors width=0.9}
I divisori di 12, ordinati per divisibilità, con $\Phi_d$ su ogni divisore $d$. Il prodotto dei fattori da $d$ in giù è $x^d - 1$. Per esempio $x^6 - 1 = \Phi_1\Phi_2\Phi_3\Phi_6$, la parte ombreggiata sotto 6.
:::

## Coefficienti interi

La definizione di $\Phi_n$ usa numeri complessi, ma gli esempi hanno coefficienti interi. La formula del prodotto spiega perché.

::: theorem thm:cycl-integer-coeffs (I polinomi ciclotomici hanno coefficienti interi)
Per ogni $n \geq 1$, $\Phi_n$ è un polinomio monico in $\mathbb{Z}[x]$.
:::

::: proof
Per induzione forte su $n$. Per $n = 1$, $\Phi_1 = x - 1$. Sia $n > 1$ e supponiamo che $\Phi_d \in \mathbb{Z}[x]$ per ogni $d < n$. Per la @prop:cycl-product, $x^n - 1 = \Phi_n g$ con
$$ g = \prod_{d \mid n, \ d < n} \Phi_d . $$
Per induzione $g$ è monico a coefficienti interi. La divisione per un polinomio monico non richiede divisioni tra coefficienti. Esistono quindi $q, r \in \mathbb{Z}[x]$ con $x^n - 1 = qg + r$ e $\deg r < \deg g$. In $\mathbb{C}[x]$ quoziente e resto sono unici, e $x^n - 1 = \Phi_n g + 0$. Quindi $\Phi_n = q$, che appartiene a $\mathbb{Z}[x]$.
:::

::: lean thm:cycl-integer-coeffs
:::

La dimostrazione è un algoritmo. Si parte da $x^n - 1$ e si divide per $\Phi_d$ per ogni divisore proprio $d$ di $n$, dal più piccolo al più grande. Ogni divisione è esatta e rimane in $\mathbb{Z}[x]$.

::: algorithm alg:cycl-phi (Polinomi ciclotomici per divisione)
1. $f \gets x^n - 1$
2. per ogni divisore $d$ di $n$ con $d < n$:
3. | calcola $\Phi_d$ con questo algoritmo e sostituisci $f$ con il quoziente $f/\Phi_d$
4. restituisci $f$, che è $\Phi_n$
:::

```go file=examples/A5/cyclotomic/cyclotomic.go region=phi
var memo = map[int]zpoly.Poly{}

// Phi returns the cyclotomic polynomial Phi_n over Z. Since x^n - 1 is the
// product of Phi_d over the divisors d of n, Phi_n is x^n - 1 divided by
// Phi_d for each proper divisor d. Each Phi_d is monic, so each division
// is exact over Z and leaves integer coefficients.
func Phi(n int) zpoly.Poly {
    if f, ok := memo[n]; ok {
        return f
    }
    f := zpoly.Monomial(1, n).Sub(zpoly.New(1)) // x^n - 1
    for d := 1; d < n; d++ {
        if n%d == 0 {
            q, r, err := zpoly.DivModMonic(f, Phi(d))
            if err != nil || !r.IsZero() {
                panic("cyclotomic: inexact division")
            }
            f = q
        }
    }
    memo[n] = f
    return f
}
```

La funzione conserva ogni $\Phi_d$ in una tabella, così che $\Phi_d$ venga calcolato una sola volta. I coefficienti sono interi grandi del pacchetto `zpoly` di A4. Il test `TestTable` controlla la tabella seguente, e `TestProduct` controlla il grado $\varphi(n)$ e la formula del prodotto per $n \leq 60$.

| $n$ | $\Phi_n(x)$ | $n$ | $\Phi_n(x)$ |
| --- | --- | --- | --- |
| 1 | $x - 1$ | 7 | $x^6 + x^5 + x^4 + x^3 + x^2 + x + 1$ |
| 2 | $x + 1$ | 8 | $x^4 + 1$ |
| 3 | $x^2 + x + 1$ | 9 | $x^6 + x^3 + 1$ |
| 4 | $x^2 + 1$ | 10 | $x^4 - x^3 + x^2 - x + 1$ |
| 5 | $x^4 + x^3 + x^2 + x + 1$ | 11 | $x^{10} + x^9 + \dots + x + 1$ |
| 6 | $x^2 - x + 1$ | 12 | $x^4 - x^2 + 1$ |

Due schemi della tabella valgono in generale. Per una potenza di un primo, $\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$, come in $\Phi_8 = \Phi_2(x^4)$ e $\Phi_9 = \Phi_3(x^3)$. Per $m > 1$ dispari, $\Phi_{2m}(x) = \Phi_m(-x)$, come in $\Phi_6$ e $\Phi_{10}$. Entrambi si dimostrano confrontando le radici, come chiede l'@exr:cycl-small-phi.

Ogni $\Phi_n$ con $n \geq 2$ è palindromo: i suoi coefficienti letti al contrario sono gli stessi. Poniamo $x = 0$ nella formula del prodotto: $-1 = \prod_{d \mid n} \Phi_d(0)$ con $\Phi_1(0) = -1$. L'induzione su $n$ dà $\Phi_n(0) = 1$ per $n \geq 2$. Il polinomio reciproco $x^{\varphi(n)}\Phi_n(1/x)$ ha allora coefficiente direttore 1, e le sue radici sono gli inversi delle radici primitive. Queste sono di nuovo le radici primitive, quindi il polinomio reciproco è $\Phi_n$.

## Coefficienti più grandi

Nella tabella ogni coefficiente è $0$, $1$ oppure $-1$. Lo schema dura a lungo (@fig:cycl-phi-table), e poi si rompe.

::: figure fig:cycl-phi-table {fig=a5-cycl-phi-table width=0.95}
I coefficienti di $\Phi_n$ per $n \leq 30$, una riga per ogni $n$, dal termine noto, a sinistra. Le caselle scure sono $1$, quelle chiare sono $-1$ e le caselle vuote sono 0. Sotto, i primi coefficienti di $\Phi_{105}$, con il $-2$ in $x^7$ evidenziato.
:::

::: proposition prop:cycl-phi105 (Un coefficiente di valore assoluto 2) {lean="none: the statement is a computation of the coefficients of a polynomial of degree 48, which is left to a later pass"}
I coefficienti di $\Phi_{105}$ in $x^7$ e in $x^{41}$ sono entrambi $-2$.
:::

::: proof
Sia $N$ il prodotto di $x^m - 1$ per $m = 105, 3, 5, 7$, e $D$ il prodotto per $m = 1, 15, 21, 35$. Per la @prop:cycl-product ogni $x^m - 1$ è il prodotto dei $\Phi_d$ con $d \mid m$. Un divisore $d$ di 105 diverso da 105 divide tanti $m$ del numeratore quanti del denominatore. Per esempio $d = 3$ divide 105 e 3 sopra, 15 e 21 sotto. Quindi $\Phi_{105} = N/D$.

Ora calcoliamo modulo $x^8$. Lì $x^m - 1 \equiv -1$ per $m \geq 8$. I segni si cancellano, e
$$ \Phi_{105} \equiv \frac{(1 - x^3)(1 - x^5)(1 - x^7)}{1 - x} \equiv (1 - x^3 - x^5 - x^7)(1 + x + \dots + x^7) \pmod{x^8} . $$
Il coefficiente di $x^7$ a destra è $1 - 1 - 1 - 1 = -2$. Poiché $\Phi_{105}$ è palindromo di grado $\varphi(105) = 48$, il coefficiente di $x^{48 - 7} = x^{41}$ è anch'esso $-2$.
:::

Lo stesso calcolo dà $\Phi_{105} = 1 + x + x^2 - x^5 - x^6 - 2x^7 - \dots$. Il numero $105 = 3 \cdot 5 \cdot 7$ è il più piccolo $n$ con tre fattori primi dispari distinti. Il test `TestPhi105` verifica che ogni $\Phi_n$ con $n < 105$ ha coefficienti in $\{-1, 0, 1\}$, e che $\Phi_{105}$ ha $-2$ esattamente in $x^7$ e $x^{41}$.

::: check chk:cycl-polynomials
1. Usa la formula del prodotto per calcolare $\Phi_{15}$ da $x^{15} - 1$.
2. Quanto vale $\Phi_n(1)$ per $n = 2, 3, 4, 6$?
3. Perché la dimostrazione del @thm:cycl-integer-coeffs richiede che il divisore $g$ sia monico?
:::
