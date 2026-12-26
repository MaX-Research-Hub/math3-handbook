---
title: Esercizi
source: content/A5-galois-theory/10-computing-galois-groups/exercises.md
source_hash: "83f439bb"
translator: agent
reviewed_by: ""
---

::: exercise exr:cgal-x3-9x-9 {level=1}
Dimostra che $x^3 - 9x + 9$ è irriducibile su $\mathbb{Q}$, calcola il suo discriminante e trova il suo gruppo di Galois. Quante radici reali ha?
:::

::: exercise exr:cgal-x3-3x-3 {level=1}
Calcola il discriminante di $x^3 - 3x + 3$. Trova il suo gruppo di Galois su $\mathbb{Q}$ e su $\mathbb{Q}(\sqrt{-15})$.
:::

::: exercise exr:cgal-x3-2-patterns {level=1}
Scomponi $x^3 - 2$ modulo 17, 19 e 43. Indica il tipo di ciclo della permutazione di Frobenius in ogni caso e verifica che appartiene a $S_3$.
:::

::: exercise exr:cgal-x4-plus-3 {level=1}
Trova la risolvente cubica e il discriminante di $x^4 + 3$. Usa l'@alg:cgal-quartic per trovare il suo gruppo di Galois.
:::

::: exercise exr:cgal-x4-5x-5 {level=2}
Dimostra che $x^4 + 5x + 5$ è irriducibile su $\mathbb{Q}$ e che il suo gruppo di Galois è $C_4$. (Il suo discriminante è $5^3 \cdot 11^2$.)
:::

::: exercise exr:cgal-cyclic-cubic-7 {level=2}
Sia $c_k = 2\cos(2\pi k/7)$. Dimostra che $c_1, c_2, c_3$ sono le radici di $x^3 + x^2 - 2x - 1$ e che $c_1^2 - 2 = c_2$. Deduci che il gruppo di questo polinomio è $A_3$ senza usare il discriminante, e confronta con $\Delta = 49$ dell'@ex:cgal-cubic-discriminants.
:::

::: exercise exr:cgal-c3-c3 {level=2}
Siano $f_1 = x^3 + x^2 - 2x - 1$ e $f_2 = x^3 - 3x + 1$, con campi di spezzamento $L_1$ e $L_2$. Il loro risultante è $-1$. Usa le scomposizioni modulo 13, $f_1 \equiv (x + 3)(x + 5)(x + 6)$ con $f_2$ irriducibile, per dimostrare che $L_1 \neq L_2$. Deduci che $f_1f_2$ ha gruppo $C_3 \times C_3$.
:::

::: exercise exr:cgal-a4-patterns {level=2}
Spiega perché $x^4 + 8x + 12$ è riducibile modulo ogni primo $p \geq 5$. Quali schemi si presentano, e con quali densità?
:::

::: exercise exr:cgal-guess-from-shares {level=2 compute=true}
Usa la funzione `Shares` del pacchetto `examples/A5/galoisgroup` per contare gli schemi dei cinque polinomi dell'@ex:cgal-quartic-groups sui primi 2000 numeri primi. Per ciascuno, indovina il gruppo le cui quote di tipi di ciclo sono più vicine, e confronta l'ipotesi con `Group`. Il test `TestGuessFromShares` fa questo.
:::

::: exercise exr:cgal-lean-cubic-disc {level=2 lean=true}
Mathlib definisce un polinomio di terzo grado $ax^3 + bx^2 + cx + d$ come struttura `Cubic` con quattro campi, e il suo discriminante `Cubic.discr` mediante la formula della @prop:cgal-cubic-formula. Dimostra che il discriminante di $x^3 - 3x + 1$ è 81.

```lean
example : (⟨1, 0, -3, 1⟩ : Cubic ℚ).discr = 81 := by
  sorry
```
:::

::: lean exr:cgal-lean-cubic-disc
:::

::: exercise exr:cgal-biquadratic {level=3}
Sia $f = x^4 + bx^2 + d \in \mathbb{Q}[x]$ irriducibile. Dimostra che $R = (x - b)(x^2 - 4d)$ e $\Delta(f) = 16d(b^2 - 4d)^2$. Deduci che il gruppo di $f$ è $V_4$ quando $d$ è un quadrato, $C_4$ quando $d(b^2 - 4d)$ è un quadrato, e $D_4$ altrimenti.
:::

::: exercise exr:cgal-trinomial {level=3}
Dimostra che
$$ \Delta(x^n + ax + b) = (-1)^{n(n-1)/2}\big(n^nb^{n-1} + (-1)^{n-1}(n - 1)^{n-1}a^n\big) . $$
(Per una radice $\alpha$, dimostra che $\alpha f'(\alpha) = -(n - 1)a\alpha - nb$, e prendi il prodotto sulle radici.) Verifica i casi $n = 2, 3$.
:::

::: exercise exr:cgal-sn-every-n {level=3}
Sia $n \geq 4$. Dimostra che esiste un polinomio monico $f \in \mathbb{Z}[x]$ di grado $n$ con gruppo $S_n$, nel modo seguente. Scegli polinomi monici $f_2, f_3, f_5$ di grado $n$ con queste scomposizioni. Modulo 2, $f_2$ è irriducibile. Modulo 3, $f_3$ è il prodotto di un fattore lineare e di un fattore irriducibile di grado $n - 1$. Modulo 5, $f_5$ è il prodotto di un polinomio irriducibile di secondo grado e di fattori irriducibili di gradi dispari distinti. Poni $f = -15f_2 + 10f_3 + 6f_5$.

1. Dimostra che $f$ è monico e $f \equiv f_p \pmod p$ per $p = 2, 3, 5$.
2. Dimostra che $G$ è transitivo e contiene un $(n - 1)$-ciclo e una trasposizione.
3. Dimostra che un sottogruppo transitivo di $S_n$ con questi due elementi è $S_n$.
:::

::: exercise exr:cgal-q8 {level=3}
Sia $u = (2 + \sqrt 2)(3 + \sqrt 3)$, $K = \mathbb{Q}(\sqrt 2, \sqrt 3)$ e $a = \sqrt u$.

1. Dimostra che $u$ non è un quadrato in $K$, quindi $L = K(a)$ ha grado 8.
2. Dimostra che i coniugati di $u$ su $\mathbb{Q}$ sono quadrati in $L$, quindi $L/\mathbb{Q}$ è di Galois. (Calcola $u\,s(u)$, dove $s$ cambia il segno di $\sqrt 2$.)
3. Dimostra che ogni elemento di $\operatorname{Gal}(L/\mathbb{Q})$ che sposta $\sqrt 2$ o $\sqrt 3$ ha ordine 4, con quadrato $a \mapsto -a$. Deduci che il gruppo è $Q_8$.
:::

::: exercise exr:cgal-stickelberger {level=3}
Sia $f \in \mathbb{Z}[x]$ monico di grado $n$, sia $p$ un primo dispari con $p \nmid \Delta(f)$, e sia $r$ il numero di fattori irriducibili di $f$ modulo $p$. Dimostra che $\Delta(f)$ è un quadrato modulo $p$ esattamente quando $n - r$ è pari. (La dimostrazione del @thm:cgal-discriminant-square funziona ancora su $\mathbb{F}_p$, poiché $\bar f$ è separabile e $2 \neq 0$ in $\mathbb{F}_p$. Applicala a $\bar f$.) Verifica per $x^3 - 2$ e $p = 5, 7$.
:::

::: exercise exr:cgal-frobenius-divisions {level=4 source=frobenius1896}
Frobenius [@frobenius1896] non ordinò gli elementi di $G$ in classi di coniugio ma in divisioni. Due elementi $\sigma, \tau$ appartengono alla stessa divisione quando $\langle\sigma\rangle$ e $\langle\tau\rangle$ sono sottogruppi coniugati. Il suo teorema dà la densità dei primi la cui classe di Frobenius appartiene a una data divisione.

1. Dimostra che una divisione è un'unione di classi di coniugio, e che gli elementi di una divisione hanno lo stesso tipo di ciclo.
2. Dimostra che in $S_n$ ogni divisione è una classe di coniugio.
3. Per il polinomio con gruppo ciclico dell'@ex:cgal-sextic-four, con gruppo $C_5$, trova le divisioni e le classi di coniugio. Che cosa dice il teorema di Chebotarev che il teorema di Frobenius non dice?
:::

::: exercise exr:cgal-hilbert-x5-x-t {level=4 source=hilbert1892}
Hilbert [@hilbert1892] dimostrò che un polinomio irriducibile in $x$ e $t$ resta irriducibile per molti valori razionali di $t$. Poni $f_t = x^5 - x - t$.

1. Dimostra che $f_1 = x^5 - x - 1$ ha gruppo $S_5$, dalle sue scomposizioni modulo 2 e 3. Il suo discriminante è $2869 = 19 \cdot 151$.
2. Dimostra che $f_0$ e $f_{30}$ sono riducibili su $\mathbb{Q}$. Quindi per alcuni valori di $t$ il gruppo diventa più piccolo.
:::
