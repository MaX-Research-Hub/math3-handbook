---
title: Esercizi
source: content/A5-galois-theory/02-splitting-fields/exercises.md
source_hash: "bd574225"
translator: agent
reviewed_by: ""
---

::: exercise exr:splf-x2-x-1 {level=1}
Trova il campo di spezzamento di $x^2 + x + 1$ su $\mathbb{Q}$ e su $\mathbb{F}_2$, e il suo grado in ciascun caso. Su $\mathbb{F}_3$, dimostra che $x^2 + x + 1 = (x - 1)^2$, quindi il campo di spezzamento è $\mathbb{F}_3$ e le due radici coincidono.
:::

::: exercise exr:splf-two-quadratics {level=1}
Trova il grado su $\mathbb{Q}$ del campo di spezzamento di $(x^2 - 2)(x^2 - 3)$ e di $(x^2 - 2)(x^2 - 8)$. Spiega la differenza.
:::

::: exercise exr:splf-sum-squares {level=1}
Scrivi $x^2 + y^2 + z^2$ e $x^2y^2 + x^2z^2 + y^2z^2$ come polinomi in $e_1$, $e_2$ e $e_3$, mediante l'algoritmo dell'@alg:splf-symmetric-reduce. Usa il primo per calcolare la somma dei quadrati delle radici di $x^3 - 4x^2 + x + 6$, e verifica il risultato con le radici $-1, 2, 3$.
:::

::: exercise exr:splf-aut-quadratic {level=1}
Sia $d \in \mathbb{Q}$ un numero che non è un quadrato. Dimostra che $\operatorname{Aut}(\mathbb{Q}(\sqrt d)/\mathbb{Q})$ ha due elementi, e scrivili. Dimostra anche che $\operatorname{Aut}(\mathbb{F}_4/\mathbb{F}_2)$ ha due elementi e che quello che non è l'identità è $\beta \mapsto \beta^2$.
:::

::: exercise exr:splf-x4-minus-2 {level=2}
Sia $\delta = \sqrt[4]{2}$ e $L = \mathbb{Q}(\delta, i)$, il campo di spezzamento di $x^4 - 2$ (@ex:splf-six).

1. Dimostra che $[L : \mathbb{Q}] = 8$.
2. Dimostra che $\operatorname{Aut}(L/\mathbb{Q})$ ha 8 elementi, ciascuno determinato dalla coppia $(\sigma(\delta), \sigma(i))$ con $\sigma(\delta) \in \{\pm\delta, \pm i\delta\}$ e $\sigma(i) = \pm i$.
3. Dimostra che gli automorfismi agiscono sul quadrato della @fig:splf-x4-minus-2-roots come le sue otto simmetrie, quindi il gruppo è il gruppo diedrale $D_4$ (@def:grp-dihedral).
:::

::: exercise exr:splf-x6-minus-1 {level=2}
Dimostra che il campo di spezzamento di $x^6 - 1$ su $\mathbb{Q}$ è $\mathbb{Q}(\omega)$ con $\omega = e^{2\pi i/3}$, di grado 2. (Suggerimento: scomponi $x^6 - 1$ in quattro fattori irriducibili.) Qual è il campo di spezzamento di $x^6 + 3$?
:::

::: exercise exr:splf-aut-fourth-root {level=2}
Dimostra che $\operatorname{Aut}(\mathbb{Q}(\sqrt[4]{2})/\mathbb{Q})$ ha ordine 2, benché il grado sia 4. Quale campo intermedio fissa?
:::

::: exercise exr:splf-f2-cubic {level=2}
Sia $\beta$ una radice di $x^3 + x + 1$ su $\mathbb{F}_2$, e sia $L = \mathbb{F}_2(\beta)$.

1. Dimostra che $L$ ha 8 elementi ed è il campo di spezzamento di $x^3 + x + 1$.
2. Dimostra che $\phi(\gamma) = \gamma^2$ è un $\mathbb{F}_2$-automorfismo di $L$, e che $\operatorname{Aut}(L/\mathbb{F}_2)$ è ciclico di ordine 3, generato da $\phi$.
:::

::: exercise exr:splf-newton-cubes {level=2}
Usa le identità di Newton per scrivere $p_3 = \sum x_i^3$ e $p_4 = \sum x_i^4$ in $n \geq 4$ variabili come polinomi negli $e_k$. Verifica che il risultato per $p_3$ coincide con quello dell'@ex:splf-sum-cubes quando $n = 3$. Il test `TestNewtonSymbolic` del pacchetto `symmetric` verifica $p_4$.
:::

::: exercise exr:splf-resultant-sextic {level=2 compute=true}
Usa `ResultantY` del pacchetto `examples/A5/symmetric` per calcolare $h(y) = \operatorname{Res}_x\bigl(x^2 - 2, (y - x)^3 - 3\bigr)$. Come `Bivariate`, $(y - x)^3 - 3$ ha coefficienti $y^3 - 3$, $-3y^2$, $3y$ e $-1$ rispetto a $x^0, \dots, x^3$. Verifica che
$$ h(y) = y^6 - 6y^4 - 6y^3 + 12y^2 - 36y + 1 , $$
che $h$ ha la radice $\sqrt 2 + \sqrt[3]{3}$, e che è il polinomio minimo trovato nell'@exr:fext-sqrt2-cbrt3-minpoly. Perché $h$ è irriducibile? (Suggerimento: @ex:fext-sqrt2-cbrt3.)
:::

::: exercise exr:splf-lean-algebraic {level=2 lean=true}
In Mathlib, `Algebra.IsAlgebraic K L` afferma che ogni elemento di $L$ è algebrico su $K$, e `FiniteDimensional K L` afferma che $L/K$ è finita. Il teorema che un'estensione finita è algebrica (@thm:fext-finite-algebraic) è `Algebra.IsAlgebraic.of_finite`. Completa la dimostrazione.

```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L] :
    Algebra.IsAlgebraic K L := by
  sorry
```

Quale risultato di questo capitolo se ne ricava per un campo di spezzamento?
:::

::: lean exr:splf-lean-algebraic
:::

::: exercise exr:splf-extension-count {level=3}
Sia $L/K$ un'estensione finita e $M/K$ un'estensione qualsiasi. Dimostra che esistono al più $[L : K]$ omomorfismi $L \to M$ che fissano $K$. (Suggerimento: scrivi $L = K(\gamma_1, \dots, \gamma_r)$ e usa la seconda parte del @thm:splf-extension un generatore alla volta, con la legge della torre.)
:::

::: exercise exr:splf-uniqueness-tower {level=3}
Sia $L$ un campo di spezzamento di $f$ su $K$, e sia $E$ un campo con $K \subseteq E \subseteq L$.

1. Dimostra che $L$ è un campo di spezzamento di $f$ su $E$.
2. Sia $\sigma \colon E \to L$ un omomorfismo che fissa $K$. Dimostra che $\sigma$ si estende a un automorfismo di $L$. (Suggerimento: $L$ è un campo di spezzamento di $f = f^\sigma$ anche su $\sigma(E)$.)
3. Deduci che l'immersione $\mathbb{Q}(\sqrt[3]{2}) \to \mathbb{Q}(\sqrt[3]{2}, \omega)$ con $\sqrt[3]{2} \mapsto \omega\sqrt[3]{2}$ si estende in esattamente due modi a un automorfismo.
:::

::: exercise exr:splf-symmetric-induction {level=3}
Dai una seconda dimostrazione dell'esistenza nel @thm:splf-symmetric-fundamental, per induzione sul numero $n$ di variabili e poi sul grado totale. Sia $p$ simmetrico in $n$ variabili, e sia $\bar p = p(x_1, \dots, x_{n-1}, 0)$.

1. Dimostra che $\bar p$ è simmetrico, e scrivi $\bar p = \bar q(\bar e_1, \dots, \bar e_{n-1})$ per induzione, dove $\bar e_k$ è $e_k$ con $x_n = 0$.
2. Dimostra che $p - \bar q(e_1, \dots, e_{n-1})$ è simmetrico e divisibile per $x_n$, quindi per $e_n = x_1 \cdots x_n$.
3. Concludi per induzione sul grado totale.
:::

::: exercise exr:splf-degree-divides {level=3}
Dimostra che il grado del campo di spezzamento di un polinomio di grado $n$ divide $n!$, non solo che è al più $n!$. (Suggerimento: induzione su $n$ per tutti i campi insieme. Se $f$ è irriducibile, aggiungi una radice. Se $f = gh$ con $\deg g = k$, usa che $k!\,(n - k)!$ divide $n!$.)
:::

::: exercise exr:splf-sylvester {level=3}
Siano $f$ e $g$ monici di gradi $m$ e $n$, con radici $\alpha_1, \dots, \alpha_m$ e $\beta_1, \dots, \beta_n$. Tratta gli $\alpha_i$ e i $\beta_j$ come variabili, in modo che i coefficienti di $f$ e $g$ siano $\pm$ i loro polinomi simmetrici elementari.

1. Dimostra che $\det S(f, g) = 0$ quando $\alpha_i = \beta_j$ per certi $i$ e $j$. (Suggerimento: se $f$ e $g$ hanno il fattore comune $x - \gamma$, allora $(g/(x - \gamma))f - (f/(x - \gamma))g = 0$ dà una dipendenza lineare tra le righe di $S$.)
2. Deduci che $\det S(f, g)$ è divisibile per $\prod_{i, j}(\alpha_i - \beta_j)$.
3. Dimostra che entrambi hanno grado totale $mn$ negli $\alpha_i$ e nei $\beta_j$, e che entrambi valgono $(-1)^{mn}(\beta_1 \cdots \beta_n)^m$ quando ogni $\alpha_i = 0$. Concludi che $\operatorname{Res}(f, g) = \det S(f, g)$.
:::

::: exercise exr:splf-lagrange {level=4 source=lagrange1771}
Lagrange studiò le espressioni nelle radici che assumono pochi valori quando le radici vengono permutate. Siano $\alpha_1, \alpha_2, \alpha_3$ le radici di $x^3 + px + q$, in modo che $e_1 = 0$, $e_2 = p$ e $e_3 = -q$. Poni
$$ t = \alpha_1 + \omega\alpha_2 + \omega^2\alpha_3, \qquad t' = \alpha_1 + \omega^2\alpha_2 + \omega\alpha_3 . $$

1. Dimostra che le sei permutazioni delle radici mandano $t^3$ in $t^3$ o in $t'^3$.
2. Dimostra che $tt' = e_1^2 - 3e_2 = -3p$ e $t^3 + t'^3 = 2e_1^3 - 9e_1e_2 + 27e_3 = -27q$.
3. Deduci che $t^3$ e $t'^3$ sono le radici di $z^2 + 27qz - 27p^3$, e che $\alpha_1 = (t + t')/3$. Questa è la formula di Cardano, trovata con le funzioni simmetriche.
:::

::: exercise exr:splf-newton-arithmetica {level=4 source=newton1707}
Newton enunciò le identità della @prop:splf-newton-identities nella sua *Arithmetica Universalis* come una regola per le somme di potenze delle radici, senza dimostrazione.

1. Sia $m \geq n$. Moltiplica $x_i^n - e_1x_i^{n-1} + \dots + (-1)^ne_n = 0$ per $x_i^{m-n}$ e somma su $i$. Dimostra che si ottiene l'identità per $p_m$.
2. Sia $m < n$, e sia $P$ il membro di sinistra dell'identità per $p_m$, un polinomio simmetrico di grado $m$ in $n$ variabili. Dimostra che $P$ diventa il membro di sinistra dell'identità in $m$ variabili quando $x_{m+1} = \dots = x_n = 0$, e quindi diventa 0 per il punto 1.
3. Dimostra che un polinomio simmetrico di grado $m < n$ che si annulla quando $x_{m+1} = \dots = x_n = 0$ è nullo. Così hai una dimostrazione completa delle identità che non usa la derivata.
4. Usa la regola per trovare $p_5$ e $p_6$ per le radici di $x^3 - 6x^2 + 11x - 6$, e verificali con le radici $1, 2, 3$.
:::
