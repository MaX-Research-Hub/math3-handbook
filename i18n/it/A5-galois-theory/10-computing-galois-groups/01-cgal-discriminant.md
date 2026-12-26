---
title: Il discriminante
source: content/A5-galois-theory/10-computing-galois-groups/01-cgal-discriminant.md
source_hash: "2aa19453"
translator: agent
reviewed_by: ""
---

Il polinomio di secondo grado $ax^2 + bx + c$ ha discriminante $b^2 - 4ac$ (@def:qf-discriminant). Se $\alpha_1, \alpha_2$ sono le sue radici, allora $\alpha_1 + \alpha_2 = -b/a$ e $\alpha_1\alpha_2 = c/a$, quindi
$$ a^2(\alpha_1 - \alpha_2)^2 = a^2\big((\alpha_1 + \alpha_2)^2 - 4\alpha_1\alpha_2\big) = b^2 - 4ac . $$
Il discriminante è il quadrato della differenza delle radici, opportunamente moltiplicato per eliminare i denominatori. La stessa idea funziona in ogni grado.

::: definition def:cgal-discriminant (Discriminante di un polinomio)
Sia $K$ un campo e $f = a\prod_{i=1}^n (x - \alpha_i) \in K[x]$ di grado $n \geq 1$, con le sue radici $\alpha_i$ in un campo di spezzamento. Poniamo
$$ \delta = \prod_{1 \leq i < j \leq n} (\alpha_i - \alpha_j) . $$
Il **discriminante di un polinomio** $f$ è $\Delta(f) = a^{2n-2}\delta^2$. Scriviamo $\Delta$ quando $f$ è chiaro.
:::

::: lean def:cgal-discriminant
:::

Il discriminante è 0 esattamente quando due radici coincidono, cioè quando $f$ non è separabile. Una permutazione delle radici cambia al più il segno di $\delta$, quindi $\delta^2$ è un polinomio simmetrico nelle radici. Per il @cor:splf-symmetric-roots è un polinomio nei coefficienti di $f/a$, e dunque $\Delta(f)$ appartiene a $K$. Il fattore $a^{2n-2}$ rende $\Delta(f)$ un polinomio a coefficienti interi nei coefficienti di $f$. Per $n = 2$ si ottiene $b^2 - 4ac$, come dal calcolo sopra.

## Calcolo del discriminante

Le radici si conoscono di rado, quindi abbiamo bisogno di una formula nei coefficienti. La derivata ce ne fornisce una.

::: proposition prop:cgal-cubic-formula (Il discriminante dalla derivata)
Sia $f = a\prod_{i=1}^n (x - \alpha_i)$ con $n \geq 2$. Allora
$$ \Delta(f) = (-1)^{n(n-1)/2}\, a^{n-2} \prod_{i=1}^n f'(\alpha_i) = (-1)^{n(n-1)/2}\, \frac{\operatorname{Res}(f, f')}{a} . $$
Per il polinomio di terzo grado $x^3 + px + q$ si ha $\Delta = -4p^3 - 27q^2$. Per $ax^3 + bx^2 + cx + d$ dà
$$ \Delta = b^2c^2 - 4ac^3 - 4b^3d - 27a^2d^2 + 18abcd . $$
:::

::: proof
Per la regola del prodotto, $f'(\alpha_i) = a\prod_{j \neq i}(\alpha_i - \alpha_j)$. Quindi $\prod_i f'(\alpha_i) = a^n \prod_{i \neq j}(\alpha_i - \alpha_j)$, un prodotto sulle coppie ordinate. Ogni coppia non ordinata $\{i, j\}$ con $i < j$ dà i due fattori $(\alpha_i - \alpha_j)(\alpha_j - \alpha_i) = -(\alpha_i - \alpha_j)^2$. Ci sono $n(n-1)/2$ coppie, dunque
$$ \prod_i f'(\alpha_i) = (-1)^{n(n-1)/2} a^n \delta^2 , $$
e moltiplicando per $a^{n-2}$ si ottiene la prima formula. Per la @def:splf-resultant, $\operatorname{Res}(f, f') = a^{n-1}\prod_i f'(\alpha_i)$, poiché $f'$ ha grado $n - 1$ in caratteristica 0. Questo dà la seconda formula.

Per $x^3 + px + q$, il punto 2 del @thm:kumm-cubic dà $\delta^2 = -4p^3 - 27q^2$. Per un polinomio generale di terzo grado, dividiamo per $a$ e sostituiamo $x = y - b/(3a)$. La traslazione non cambia le differenze tra le radici, e il risultato è $y^3 + py + q$ con $p = (3ac - b^2)/(3a^2)$ e $q = (2b^3 - 9abc + 27a^2d)/(27a^3)$. Allora $\Delta = a^4(-4p^3 - 27q^2)$ e sviluppando si ottiene la formula.
:::

::: lean prop:cgal-cubic-formula
:::

Il risultante è il determinante della matrice di Sylvester (@exr:splf-sylvester), quindi la seconda formula calcola $\Delta$ con aritmetica esatta, senza radici. Così fa il pacchetto `galoisgroup`, mediante la funzione `Resultant` del pacchetto `symmetric` del Capitolo 2.

::: algorithm alg:cgal-discriminant (Il discriminante dal risultante)
1. input un $f \in \mathbb{Z}[x]$ monico di grado $n \geq 2$
2. $r \gets \operatorname{Res}(f, f')$, tramite la matrice di Sylvester
3. se $n(n-1)/2$ è dispari, $r \gets -r$
4. restituisci $r$
:::

```go file=examples/A5/galoisgroup/galoisgroup.go region=discriminant
n := f.Deg()
r := symmetric.Resultant(toRat(f), toRat(Derivative(f))) // prod f'(a_i)
if (n*(n-1)/2)%2 == 1 {
    r.Neg(r) // the sign (-1)^(n(n-1)/2)
}
```

::: example ex:cgal-cubic-discriminants (Sei polinomi di terzo grado)
La formula $-4p^3 - 27q^2$ dà:

| $f$ | $p$ | $q$ | $\Delta(f)$ |
| --- | --- | --- | --- |
| $x^3 - 3x + 1$ | $-3$ | $1$ | $108 - 27 = 81 = 9^2$ |
| $x^3 - 2$ | $0$ | $-2$ | $-108$ |
| $x^3 - 7x + 7$ | $-7$ | $7$ | $1372 - 1323 = 49 = 7^2$ |
| $x^3 - x - 1$ | $-1$ | $-1$ | $4 - 27 = -23$ |
| $x^3 + x + 1$ | $1$ | $1$ | $-4 - 27 = -31$ |

Per $x^3 + x^2 - 2x - 1$, con $a = b = 1$, $c = -2$ e $d = -1$, la formula generale dà $4 + 32 + 4 - 27 + 36 = 49$.
:::

## Il segno del discriminante

Su $\mathbb{R}$ il segno di $\Delta$ conta le radici reali. Sia $f \in \mathbb{R}[x]$ con radici distinte, con $s$ coppie di radici complesse coniugate non reali. In $\delta^2$, un fattore $(\alpha_i - \alpha_j)^2$ con entrambe le radici reali è positivo. Una coppia coniugata $\beta, \overline\beta$ dà $(\beta - \overline\beta)^2 = (2i\operatorname{Im}\beta)^2 < 0$. I fattori rimanenti sono a coppie coniugate, come $(\gamma - \beta)^2$ e $(\gamma - \overline\beta)^2$ per $\gamma$ reale, e ogni coppia ha prodotto positivo. Quindi $\Delta$ ha segno $(-1)^s$.

Un polinomio di terzo grado reale ha $s = 0$ oppure $s = 1$. Quindi $x^3 + px + q$ ha tre radici reali quando $-4p^3 - 27q^2 > 0$, e una quando questo valore è negativo. La curva $4p^3 + 27q^2 = 0$ nel piano $(p, q)$ presenta una cuspide, e separa i due casi (@fig:cgal-discriminant).

::: figure fig:cgal-discriminant {fig=a5-cgal-discriminant width=0.8}
Il segno di $\Delta = -4p^3 - 27q^2$ per i polinomi di terzo grado $x^3 + px + q$. Dentro la cuspide ombreggiata $\Delta > 0$ e ci sono tre radici reali; fuori $\Delta < 0$ e ce n'è una. Sulla curva due radici coincidono. I punti sono quattro polinomi del capitolo. L'asse $q$ è disegnato alla metà della scala dell'asse $p$.
:::

## Il discriminante e il gruppo alternato

Il segno di $\delta$ dà più informazioni del semplice conteggio delle radici reali. Numeriamo le radici di un $f \in K[x]$ separabile come $\alpha_1, \dots, \alpha_n$, in modo che ogni $\sigma \in G = \operatorname{Gal}(f)$ sia una permutazione di $\{1, \dots, n\}$, con $\sigma(\alpha_i) = \alpha_{\sigma(i)}$.

::: theorem thm:cgal-discriminant-square (Il discriminante decide il gruppo alternato)
Sia $K$ di caratteristica 0, e sia $f \in K[x]$ separabile di grado $n \geq 2$, con campo di spezzamento $L$ e gruppo $G \leq S_n$. Allora:

1. $\sigma(\delta) = \operatorname{sgn}(\sigma)\,\delta$ per ogni $\sigma \in G$;
2. $G \subseteq A_n$ esattamente quando $\Delta(f)$ è un quadrato in $K$;
3. il campo fisso di $G \cap A_n$ è $K(\delta) = K(\sqrt{\Delta(f)})$.
:::

::: proof
1. Applichiamo $\sigma$ al prodotto: $\sigma(\delta) = \prod_{i < j}(\alpha_{\sigma(i)} - \alpha_{\sigma(j)})$. Ciascuna coppia non ordinata di radici vi compare una volta, nell'ordine di $\delta$ quando $\sigma(i) < \sigma(j)$ e nell'altro ordine quando $\sigma(i) > \sigma(j)$. Il secondo caso è un'inversione dell'elenco $\sigma(1), \dots, \sigma(n)$ e comporta un fattore $-1$. Quindi $\sigma(\delta) = (-1)^{N(\sigma)}\delta$, dove $N(\sigma)$ è il numero di inversioni, e questo è $\operatorname{sgn}(\sigma)\,\delta$ per la @def:permutation-sign.
2. Le radici sono distinte, quindi $\delta \neq 0$, e in caratteristica 0 si ha $\delta \neq -\delta$. Per il punto 1, $\sigma$ fissa $\delta$ esattamente quando $\sigma$ è pari. Il campo fisso di $G$ è $K$ (@thm:ftgt-galois-equiv), quindi $\delta \in K$ esattamente quando $G \subseteq A_n$. Poiché $a \in K^\times$, $\Delta = a^{2n-2}\delta^2$ è un quadrato in $K$ esattamente quando $\delta^2$ lo è, e le radici quadrate di $\delta^2$ in $L$ sono $\pm\delta$. Quindi $\Delta$ è un quadrato in $K$ esattamente quando $\delta \in K$.
3. Per il punto 1, il sottogruppo di $G$ che fissa $\delta$ è $G \cap A_n$. Per il teorema fondamentale (@thm:ftgt-fundamental) il suo campo fisso è il campo $K(\delta)$, e $K(\delta) = K(a^{n-1}\delta) = K(\sqrt\Delta)$.
:::

::: lean thm:cgal-discriminant-square
:::

Quindi il sottogruppo $G \cap A_n$ ha indice 1 oppure 2 in $G$, e il suo campo fisso è $K$ oppure il campo quadratico $K(\sqrt\Delta)$. Per i polinomi di terzo grado dell'@ex:cgal-cubic-discriminants, il gruppo di $x^3 - 3x + 1$ sta in $A_3$, mentre quello di $x^3 - 2$ non ci sta. La @sec:cgal-cubics completa entrambi i casi.

Il teorema vale anche in caratteristica $p \neq 2$ con la stessa dimostrazione, e non vale in caratteristica 2, dove $\delta = -\delta$.

::: check chk:cgal-discriminant
1. Calcola il discriminante di $x^3 - 4x + 1$ e stabilisci quante radici reali ha.
2. Calcola $\Delta(x^2 + 1)$ a partire dalle radici $\pm i$ e da $b^2 - 4ac$.
3. Sia $f = x^4 - 2$. Senza usare le radici, dimostra che $\Delta(f) = -2048$ per la @prop:cgal-cubic-formula. (Usa $f'(\alpha) = 4\alpha^3$, quindi $\prod f'(\alpha_i) = 4^4(\prod\alpha_i)^3$.) Il gruppo $\operatorname{Gal}(f)$ è contenuto in $A_4$?
:::
