---
title: Esercizi
source: content/F1-proofs/03-proofs/exercises.md
source_hash: "2d5b7f1f"
translator: agent
reviewed_by: ""
---

::: exercise exr:pf-parity-facts {level=1}
Siano $m$ e $n$ interi. Dimostra ciascun enunciato a partire dalla @def:even e dalla @def:odd.

1. Se $m$ è pari, allora $mn$ è pari.
2. Se $m$ è pari e $n$ è dispari, allora $m + n$ è dispari.
3. Se $n$ è dispari, allora $n + 1$ è pari.
4. Se $m$ e $n$ sono entrambi dispari, allora $m - n$ è pari.
5. Se $n$ è pari, allora $-n$ è pari.
:::

::: exercise exr:pf-odd-square {level=1}
Dimostra direttamente, senza usare la @prop:pf-odd-product, che il quadrato di un intero dispari è dispari. Poi dimostra che $n^2 + 3n$ è pari per ogni intero dispari $n$.
:::

::: exercise exr:sum-of-two-evens {level=1 lean=true}
Dimostra che la somma di due interi pari è pari. Scrivi prima la dimostrazione su carta. Poi completa la dimostrazione in Lean qui sotto. Usa il primo listato della @sec:proofs-in-lean come modello.

```lean
example : ∀ m n : ℤ, Even m → Even n → Even (m + n) := by
  intro m n hm hn
  sorry
```

Ricorda che Mathlib scrive `Even m` come «esiste un `r` tale che `m = r + r`».
:::

::: exercise exr:pf-write-contrapositive {level=1}
Scrivi il contronominale di ciascun enunciato. Poi indica quale delle due forme è più facile da dimostrare e dimostrala.

1. Se $n^2$ è dispari, allora $n$ è dispari.
2. Se $3n + 1$ è pari, allora $n$ è dispari.
3. Sia $x$ un numero reale. Se $x^2 + x < 0$, allora $x < 0$.
:::

::: exercise exr:pf-find-counterexamples {level=1}
Dai un controesempio per ciascun enunciato.

1. Per ogni numero naturale $n$, il numero $2^n + 1$ è primo.
2. Per tutti gli interi $a$ e $b$, se $a$ divide $b^2$, allora $a$ divide $b$.
3. Per ogni numero reale $x > 0$, $\frac1x \le x$.
4. Ogni numero pari maggiore di 2 è somma di due primi distinti.
:::

::: exercise exr:pf-lean-change-line {level=1 lean=true}
Ecco il primo listato della @sec:proofs-in-lean.

```lean
example : ∀ m n : ℤ, Odd m → Odd n → Even (m + n) := by
  intro m n hm hn
  rcases hm with ⟨k, hk⟩
  rcases hn with ⟨l, hl⟩
  exact ⟨k + l + 1, by omega⟩
```

Modifica l'enunciato e un'altra riga in modo che dimostri quanto segue:

1. la differenza $m - n$ di due interi dispari è pari;
2. il numero $m + n + 4$ è pari quando $m$ e $n$ sono entrambi dispari.
:::

::: exercise exr:pf-sqrt-three {level=2}
Dimostra che non esiste un numero razionale $x$ tale che $x^2 = 3$. Prima dimostra che se $n^2$ è un multiplo di 3, allora $n$ è un multiplo di 3. Usa il contronominale e i casi $n = 3k + 1$ e $n = 3k + 2$.
:::

::: exercise exr:pf-sqrt-six {level=2}
Dimostra che non esiste un numero razionale $x$ tale che $x^2 = 6$.
:::

::: exercise exr:pf-two-and-three {level=2}
Dimostra che non esistono interi positivi $a$ e $b$ tali che $2^a = 3^b$.
:::

::: exercise exr:pf-squares-mod-three {level=2}
Dimostra che il quadrato di ogni intero ha la forma $3j$ oppure $3j + 1$ per un intero $j$. Deduci che nessun intero della forma $3j + 2$ è un quadrato.
:::

::: exercise exr:pf-fourth-powers {level=2}
Dimostra che la quarta potenza $n^4$ di un intero $n$ termina con la cifra 0, 1, 5 oppure 6. Usa una dimostrazione per esaustione, come nell'@ex:pf-last-digit.
:::

::: exercise exr:pf-find-the-error {level=2}
Ogni «dimostrazione» contiene un errore. Trovalo e indica se l'enunciato è vero.

1. Enunciato: il prodotto di due interi dispari è un quadrato. Dimostrazione: sia $m = 2k + 1$ e $n = 2k + 1$. Allora $mn = (2k + 1)^2$, che è un quadrato.
2. Enunciato: se $n^2$ è un multiplo di 4, allora $n$ è un multiplo di 4. Dimostrazione: se $n = 4k$, allora $n^2 = 16k^2 = 4(4k^2)$.
3. Enunciato: per ogni intero $n$, $n^2 \ge n$. Dimostrazione: per $n = 0, 1, 2, 3$ si ottiene $0 \ge 0$, $1 \ge 1$, $4 \ge 2$ e $9 \ge 3$.
:::

::: exercise exr:pf-lean-parity {level=2 lean=true}
Completa ciascuna dimostrazione in Lean. Usa `rcases` per scomporre un'ipotesi, `exact` con un testimone e `omega` o `ring` per l'equazione.

```lean
example (n : ℤ) (h : Odd n) : Odd (n + 2) := by
  sorry

example (n : ℤ) (h : Even n) : Even (n * n) := by
  sorry

example (n : ℤ) : Odd (2 * n + 7) := by
  sorry
```
:::

::: exercise exr:pf-sqrt2-plus-sqrt3 {level=3}
Dimostra che $\sqrt2 + \sqrt3$ è irrazionale. Puoi usare il @thm:no-rational-square-two e l'@exr:pf-sqrt-six.
:::

::: exercise exr:pf-four-consecutive {level=3}
Dimostra che il prodotto di quattro interi consecutivi più uno è un quadrato: $n(n + 1)(n + 2)(n + 3) + 1$ è un quadrato per ogni intero $n$. Trova prima il quadrato per $n = 1, 2, 3$.
:::

::: exercise exr:pf-sum-of-two-squares {level=3}
Dimostra che nessun intero della forma $4j + 3$ è somma di due quadrati di interi.
:::

::: exercise exr:pf-primes-six {level=3}
Dimostra che ogni numero primo maggiore di 3 ha la forma $6k + 1$ oppure $6k + 5$ per un intero $k$. È vero il viceversa?
:::

::: exercise exr:pf-irrational-power {level=4 source=jarden1953}
Dimostra che esistono numeri irrazionali $a$ e $b$ tali che $a^b$ sia razionale. Considera il numero $\sqrt2^{\sqrt2}$. È razionale oppure è irrazionale. In ciascun caso, trova $a$ e $b$.

Poi spiega perché la dimostrazione non ti dice quale dei due casi vale. Una dimostrazione di questo tipo mostra che un oggetto esiste senza esibirlo.
:::

## Parliamone

- Spiega a un amico perché un milione di verifiche non dimostra che la somma di due numeri dispari è pari, mentre i punti della pagina iniziale sì.
- Trova un enunciato di un libro scolastico che potresti dimostrare sia direttamente sia per contronominale. Quale dimostrazione preferisci e perché?
- Alcuni matematici accettano una dimostrazione di esistenza solo se fornisce l'oggetto. Discuti l'@exr:pf-irrational-power da questo punto di vista.
- Una dimostrazione per esaustione con un computer può avere milioni di casi. Ti fideresti di una simile dimostrazione? Che cosa vorresti verificare?
- Discuti con un compagno: qual è la differenza tra un enunciato che non ha una dimostrazione nota e un enunciato falso?
