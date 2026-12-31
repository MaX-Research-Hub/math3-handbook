---
title: Alcune equazioni cubiche e di grado superiore
source: content/T1-elementary-number-theory/09-diophantine/05-dio-cubic.md
source_hash: "1e0e7376"
translator: agent
reviewed_by: ""
---

L'equazione $y^2 = x^3 + k$ chiede quando un quadrato e un cubo differiscono di $k$. Per ogni $k \neq 0$ ha un numero finito di soluzioni intere: è un teorema di Mordell, che va oltre questo libro. Due casi si risolvono a mano.

## L'equazione $y^2 = x^3 - 2$

Fermat affermò che $25 + 2 = 27$ è l'unico caso in cui un quadrato più 2 è un cubo. Eulero ne diede una spiegazione nella sua Algebra del 1770 [@euler1770]. Scompose $y^2 + 2 = (y + \sqrt{-2})(y - \sqrt{-2})$ e trattò i fattori come se obbedissero alla fattorizzazione unica. È così, ma serve una dimostrazione.

L'anello $\mathbb{Z}[\sqrt{-2}]$ è formato dai numeri $\alpha = a + b\sqrt{-2}$ con $a$ e $b$ interi, con norma $N(\alpha) = a^2 + 2b^2$. La norma è moltiplicativa e gli elementi invertibili sono $\pm 1$, gli elementi di norma 1. Come in $\mathbb{Z}[i]$ esiste la divisione con resto. Scrivi $\alpha / \beta = s + t\sqrt{-2}$ con $s, t$ razionali e arrotonda tutti e due agli interi più vicini $m, n$. Con $\kappa = m + n\sqrt{-2}$ il resto $\rho = \alpha - \kappa\beta$ soddisfa
$$
N(\rho) \leq \left( \tfrac14 + 2 \cdot \tfrac14 \right) N(\beta) = \tfrac34 N(\beta) .
$$
Così il ragionamento della @sec:sqs-gaussian si ripete alla lettera: algoritmo di Euclide, identità di Bézout, lemma di Euclide e fattorizzazione unica in primi a meno di elementi invertibili (@exr:dio-sqrt-minus-two).

::: proposition prop:dio-mordell-minus-two (Fermat, Eulero)
Le uniche soluzioni intere di $y^2 = x^3 - 2$ sono $(3, 5)$ e $(3, -5)$.
:::

::: proof
Se $y$ è pari, allora $x$ è pari e $y^2 + 2 \equiv 2 \pmod 4$, mentre $x^3 \equiv 0 \pmod 8$. Quindi $y$ e $x$ sono dispari. In $\mathbb{Z}[\sqrt{-2}]$,
$$
(y + \sqrt{-2})(y - \sqrt{-2}) = x^3 .
$$
Un divisore comune $\delta$ dei due fattori divide la loro differenza $2\sqrt{-2} = -(\sqrt{-2})^3$. L'elemento $\sqrt{-2}$ ha norma 2, quindi è primo. Se $\delta$ non è invertibile, allora $\sqrt{-2}$ divide $y + \sqrt{-2}$ e 2 divide $N(y + \sqrt{-2}) = y^2 + 2$, che è dispari. Quindi i fattori sono coprimi. Il loro prodotto è un cubo, quindi per la fattorizzazione unica ognuno è un cubo per un elemento invertibile. Gli elementi invertibili $\pm 1$ sono a loro volta cubi, quindi
$$
y + \sqrt{-2} = (a + b\sqrt{-2})^3 = (a^3 - 6ab^2) + (3a^2 b - 2b^3)\sqrt{-2} .
$$
Confrontando i coefficienti di $\sqrt{-2}$ ottieni $b(3a^2 - 2b^2) = 1$. Quindi $b = \pm 1$ e $3a^2 - 2 = \pm 1$, il che impone $b = 1$ e $a = \pm 1$. Allora $y = a^3 - 6a = \mp 5$ e $x = 3$.
:::

La @fig:dio-mordell mostra la curva. Tra $x = 2^{1/3}$ e $x = 4$ passa vicino a molti punti a coordinate intere, ma ne attraversa solo due.

::: figure fig:dio-mordell {fig=t1-dio-mordell width=0.45}
La curva $y^2 = x^3 - 2$ con i punti a coordinate intere vicini. Di questi, solo $(3, 5)$ e $(3, -5)$ appartengono alla curva.
:::

## L'equazione $y^2 = x^3 + 7$

Alcuni casi richiedono solo una congruenza e un residuo quadratico. V. A. Lebesgue dimostrò nel 1850, con gli interi gaussiani, che $x^m = y^2 + 1$ non ha soluzioni con $y \neq 0$ [@lebesgue1850]. La dimostrazione seguente usa $y^2 + 1$ in modo analogo.

::: proposition prop:dio-lebesgue
L'equazione $y^2 = x^3 + 7$ non ha soluzioni intere.
:::

::: proof
Se $x$ è pari, allora $y^2 \equiv 7 \pmod 8$, il che è impossibile. Quindi $x$ è dispari. Aggiungi 1 a tutti e due i membri:
$$
y^2 + 1 = x^3 + 8 = (x + 2)(x^2 - 2x + 4) .
$$
Il secondo fattore è $(x - 1)^2 + 3$. Poiché $x$ è dispari, $(x - 1)^2 \equiv 0 \pmod 4$, quindi questo fattore è positivo e $\equiv 3 \pmod 4$. Un intero positivo congruente a $3 \pmod 4$ ha un fattore primo $q \equiv 3 \pmod 4$, poiché un prodotto di primi congruenti a $1 \pmod 4$ è ancora congruente a $1 \pmod 4$. Allora $q$ divide $y^2 + 1$, quindi $-1$ è un quadrato modulo $q$. Questo contraddice il @thm:qres-supplements.
:::

## Alla ricerca di punti

Una ricerca al calcolatore trova le soluzioni piccole di $y^2 = x^3 + k$, ma non può dimostrare che non ce ne sono altre. Un filtro poco costoso la rende più veloce: $x^3 + k$ può essere un quadrato solo se è un quadrato rispetto a moduli piccoli.

::: algorithm alg:dio-search (Punti interi di $y^2 = x^3 + k$)
1. dati $k$ e un limite $B$
2. per $x = -B, \dots, B$
3. | sia $n = x^3 + k$; se $n < 0$, passa al successivo $x$
4. | se $n$ non è un quadrato modulo 64, 63, 65 o 11, passa al successivo $x$
5. | se $n = y^2$ con $y = \lfloor \sqrt n \rfloor$, restituisci $(x, \pm y)$
:::

Un intero casuale supera i quattro controlli con probabilità di circa $1/120$, quindi la radice quadrata viene calcolata raramente. La funzione Go `Search` segue l'algoritmo, e i suoi test confermano che $y^2 = x^3 - 2$ ha solo $(3, \pm 5)$ per $|x| \leq 10^4$:

```go file=examples/T1/dio/dio.go region=search
// Search returns the integer points (x, y) of y^2 = x^3 + k with
// |x| <= bound, ordered by x and then by y. A value n = x^3 + k is
// tested for being a square only if it is a square modulo 64, 63, 65
// and 11; most values fail one of these tests and cost no square root.
func Search(k, bound int64) []Point {
    var out []Point
    for x := -bound; x <= bound; x++ {
        n := x*x*x + k
        if n < 0 {
            continue
        }
        ok := true
        for _, m := range filterMods {
            if !squareMod[m][n%m] {
                ok = false
                break
            }
        }
        if !ok {
            continue
        }
        if y := isqrt(n); y*y == n {
            if y > 0 {
                out = append(out, Point{x, -y})
            }
            out = append(out, Point{x, y})
        }
    }
    return out
}
```

La ricerca riserva sorprese. Per $k = 17$ ci sono otto soluzioni con $y > 0$, la più grande è $5234^3 + 17 = 378661^2$.

## La congettura di Catalan

I numeri 8 e 9 sono consecutivi e tutti e due sono potenze. Nel 1844 Catalan affermò, senza dimostrarlo, che questo non accade altrove [@catalan1844]. In altri termini, $x^p - y^q = 1$ ha l'unica soluzione $3^2 - 2^3 = 1$ in interi $x, y, p, q \geq 2$. Il teorema di Lebesgue è il caso $q = 2$. Preda Mihăilescu dimostrò la congettura nel 2002, usando l'aritmetica dei campi ciclotomici, e la dimostrazione apparve nel 2004 [@mihailescu2004].

::: check chk:dio-cubic
1. Calcola $(1 + \sqrt{-2})^3$ e ricava da ciò una soluzione di $y^2 = x^3 - 2$.
2. Mostra lavorando modulo 4 che $y^2 = x^3 + 7$ non ha soluzioni con $x$ pari.
3. Perché un intero positivo $\equiv 3 \pmod 4$ ha un fattore primo $\equiv 3 \pmod 4$?
:::
