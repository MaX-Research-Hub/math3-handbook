---
title: Polinomi ciclotomici modulo un primo
source: content/A5-galois-theory/07-cyclotomic/07-cycl-mod-q.md
source_hash: "28499eaa"
translator: agent
reviewed_by: ""
---

$\Phi_n$ è irriducibile su $\mathbb{Q}$, ma può scomporsi modulo un primo $q$. A4 ha trovato i gradi dei fattori quando $q \nmid n$ (@prop:irrt-cyclotomic-mod-q). Qui l'automorfismo di Frobenius del Capitolo 5 dà la stessa risposta in una riga. Un corollario è una dimostrazione alla maniera di Euclide per i primi $q \equiv 1 \pmod n$.

## La scomposizione

Sia $q$ un primo con $q \nmid n$, e sia $e$ l'ordine di $q$ modulo $n$, il più piccolo $e \geq 1$ tale che $q^e \equiv 1 \pmod n$. Indichiamo con $\bar\Phi_n$ l'immagine di $\Phi_n$ in $\mathbb{F}_q[x]$.

::: theorem thm:cycl-mod-q (Polinomi ciclotomici modulo un primo)
Sia $q$ un primo con $q \nmid n$, e sia $e$ l'ordine di $q$ modulo $n$. Allora $\bar\Phi_n$ è un prodotto di $\varphi(n)/e$ polinomi monici irriducibili distinti in $\mathbb{F}_q[x]$, ciascuno di grado $e$. In particolare:

1. $\bar\Phi_n$ è un prodotto di fattori lineari esattamente quando $q \equiv 1 \pmod n$;
2. $\bar\Phi_n$ è irriducibile esattamente quando $q$ genera $(\mathbb{Z}/n\mathbb{Z})^\times$.
:::

::: proof
Sia $F$ un campo di spezzamento di $x^n - 1$ su $\mathbb{F}_q$. Per la @prop:cycl-roots-cyclic le sue radici $n$-esime dell'unità formano un gruppo ciclico di ordine $n$. Mostriamo prima che $\bar\Phi_d$ è il prodotto di $x - \beta$ al variare di $\beta \in F$ di ordine $d$, per ogni $d \mid n$. Riducendo la @prop:cycl-product modulo $q$ si ottiene $x^d - 1 = \prod_{c \mid d} \bar\Phi_c$. Raggruppando le radici di $x^d - 1$ secondo l'ordine si ottiene ancora $x^d - 1 = \prod_{c \mid d} \prod_{\operatorname{ord}\beta = c} (x - \beta)$. Per induzione su $d$ i fattori per $c < d$ coincidono, e cancellandoli in $F[x]$ si ottiene l'affermazione per $d$.

Sia $\beta \in F$ di ordine $n$. Per la @prop:ffld-conjugates, i coniugati di $\beta$ su $\mathbb{F}_q$ sono $\beta, \beta^q, \beta^{q^2}, \dots$, la sua orbita sotto l'automorfismo di Frobenius. Ora $\beta^{q^k} = \beta$ esattamente quando $q^k \equiv 1 \pmod n$, quindi l'orbita ha $e$ elementi. Dunque il polinomio minimo di $\beta$ ha grado $e$. Ciascun fattore irriducibile di $\bar\Phi_n$ è il polinomio minimo di una delle sue radici, quindi ha grado $e$. I fattori sono distinti, poiché $x^n - 1$ non ha radici multiple. Il loro numero è $\varphi(n)/e$.

Il punto 1 è il caso $e = 1$. Il punto 2 è il caso $e = \varphi(n)$, quando le potenze di $q$ riempiono il gruppo di ordine $\varphi(n)$.
:::

::: lean thm:cycl-mod-q
:::

La dimostrazione è la corrispondenza di Galois in piccolo. L'automorfismo di Frobenius di $F$ agisce sulle radici primitive come $\beta \mapsto \beta^q$, l'azione di $q \in (\mathbb{Z}/n\mathbb{Z})^\times$. I fattori di $\bar\Phi_n$ corrispondono alle classi laterali del sottogruppo generato da $q$.

::: example ex:cycl-phi7-mod-q (Il polinomio $\Phi_7$ modulo primi piccoli)
Le potenze di 2 modulo 7 sono $2, 4, 1$, quindi $e = 3$, e $\Phi_7$ è un prodotto di due polinomi di terzo grado modulo 2:
$$ x^6 + x^5 + \dots + 1 \equiv (x^3 + x + 1)(x^3 + x^2 + 1) \pmod 2 . $$
Per $q = 3$ l'ordine è 6, e $\Phi_7$ è irriducibile modulo 3. Per $q = 13$ l'ordine è 2, e si hanno tre fattori di secondo grado. Per $q = 29 = 4 \cdot 7 + 1$ l'ordine è 1, e $\Phi_7$ ha sei radici in $\mathbb{F}_{29}$, gli elementi di ordine 7. La @fig:cycl-mod-q mostra lo schema per i primi minori di 50.
:::

::: figure fig:cycl-mod-q {fig=a5-cycl-mod-q width=0.95}
I gradi dei fattori di $\Phi_7$ modulo ogni primo $q < 50$ con $q \neq 7$, come barre suddivise in fattori. Il colore è l'ordine $e$ di $q$ modulo 7: sei fattori lineari per $e = 1$ ($q = 29, 43$), tre fattori di secondo grado per $e = 2$, due di terzo grado per $e = 3$, uno di sesto grado per $e = 6$. Gli ordini dipendono solo da $q \bmod 7$.
:::

I gradi si possono calcolare senza scomporre il polinomio. L'algoritmo trova l'ordine di $q$ e restituisce $\varphi(n)/e$ copie di $e$. Il test `TestModQ` lo confronta con la scomposizione per divisioni di prova di A4. Verifica le 224 coppie con $n \leq 30$, $q < 50$, $q \nmid n$ e $q^{\varphi(n)/2} \leq 10^5$.

::: algorithm alg:cycl-mod-q (Gradi dei fattori di un polinomio ciclotomico modulo q)
1. $e \gets$ il più piccolo $k \geq 1$ con $q^k \equiv 1 \pmod n$
2. restituisci $\varphi(n)/e$ copie del grado $e$
:::

```go file=examples/A5/cyclotomic/cyclotomic.go region=modq
// ModQDegrees returns the degrees of the irreducible factors of Phi_n
// modulo a prime q that does not divide n: phi(n)/e factors, each of
// degree e, the order of q modulo n. The Frobenius map a -> a^q acts on
// the primitive n-th roots as zeta -> zeta^q, and its orbits have e
// elements.
func ModQDegrees(n, q int) []int {
    if n == 1 {
        return []int{1}
    }
    e := MultOrder(q, n)
    ds := make([]int, Totient(n)/e)
    for i := range ds {
        ds[i] = e
    }
    return ds
}
```

## Primi congruenti a 1

Il punto 1 del teorema ha una specie di viceversa per i valori di $\Phi_n$ sugli interi.

::: proposition prop:cycl-primes-1-mod-n (Primi congruenti a 1 modulo n)
1. Sia $a$ un intero e $q$ un primo con $q \nmid n$. Se $q$ divide $\Phi_n(a)$, allora $q \equiv 1 \pmod n$.
2. Per ogni $n \geq 1$ esistono infiniti primi $q \equiv 1 \pmod n$.
:::

::: proof
1. La classe $\bar a \in \mathbb{F}_q$ è una radice di $\bar\Phi_n$. Per la dimostrazione del @thm:cycl-mod-q, ha ordine $n$ in $\mathbb{F}_q^\times$. Per il teorema di Lagrange, $n$ divide $q - 1$.

2. Per $n = 1$ ogni primo va bene, quindi sia $n \geq 2$. Supponiamo che $q_1, \dots, q_r$ siano tutti i primi $\equiv 1 \pmod n$, e poniamo $a = nq_1 \cdots q_r$. Poiché $\Phi_n(0) = 1$, $\Phi_n(a) \equiv 1$ modulo ogni fattore primo di $a$. Inoltre $\lvert\Phi_n(a)\rvert > 1$: ogni radice primitiva $\zeta$ non è 1, quindi $\lvert a - \zeta\rvert^2 = a^2 - 2a\operatorname{Re}\zeta + 1 > (a - 1)^2 \geq 1$. Sia $q$ un fattore primo di $\Phi_n(a)$. Allora $q \nmid a$, quindi $q \nmid n$ e $q$ non è nessuno dei $q_i$. Per il punto 1, $q \equiv 1 \pmod n$, una contraddizione.
:::

::: lean prop:cycl-primes-1-mod-n
:::

Per $n = 7$ e $a = 7$, $\Phi_7(7) = (7^7 - 1)/6 = 137257 = 29 \cdot 4733$, ed entrambi i fattori sono $\equiv 1 \pmod 7$. Il test `TestPrimeFactors` verifica il punto 1 per molti valori di $n$ e $a$. Il teorema di Dirichlet dà infiniti primi in ogni progressione $a, a + n, a + 2n, \dots$ con $\gcd(a, n) = 1$. La sua dimostrazione richiede analisi, mentre per il caso $a = 1$ è bastato $\Phi_n$.

::: check chk:cycl-mod-q
1. In quanti fattori, e di quale grado, si scompone $\Phi_{12}$ modulo 5? Modulo 13?
2. Per quali primi $q$ il polinomio $\Phi_5$ è irriducibile modulo $q$?
3. Trova un fattore primo di $\Phi_5(2) = 31$ e di $\Phi_5(3)$, e verifica che ciascuno sia $\equiv 1 \pmod 5$.
:::
