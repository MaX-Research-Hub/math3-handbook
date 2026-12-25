---
title: Esercizi
source: content/F1-proofs/02-quantifiers/exercises.md
source_hash: "745764d3"
translator: agent
reviewed_by: ""
---

::: exercise exr:quant-truth-values {level=1}
Indica il valore di verità di ciascun enunciato. Per un enunciato vero con $\exists$, dai un testimone. Per un enunciato falso con $\forall$, dai un controesempio.

1. $\forall n \in \mathbb{N}, \; n^2 \ge 0$.
2. $\exists n \in \mathbb{N}, \; n + 5 = 2$.
3. $\exists x \in \mathbb{Z}, \; x + 5 = 2$.
4. $\forall x \in \mathbb{R}, \; x^2 + 1 > 0$.
5. $\forall n \in \mathbb{N}, \; n^2 + n$ è pari.
6. $\exists x \in \mathbb{Q}, \; x^2 = \tfrac94$.
7. $\forall x \in \mathbb{R}, \; |x| = x$.
:::

::: exercise exr:quant-truth-sets {level=1}
Il dominio è l'insieme dei numeri interi da 1 a 12. Indica l'insieme di verità di ciascun predicato.

1. $x$ divide 12.
2. $x^2 > 50$.
3. $x$ è pari e $x$ divide 12.
4. $x$ è dispari oppure $x > 9$.
5. $x^2 - 7x + 12 = 0$.
6. Se $x$ è pari, allora $x > 6$.
:::

::: exercise exr:quant-symbols {level=1}
Scrivi ciascuna frase in simboli. Di' qual è il dominio di ogni lettera.

1. Ogni intero è pari o dispari.
2. Esiste un numero reale uguale al proprio quadrato.
3. Nessun numero naturale è negativo.
4. Ogni numero reale positivo ha una radice quadrata.
5. Esiste un numero naturale più piccolo di tutti.
6. Non tutti i numeri primi sono dispari.
:::

::: exercise exr:quant-negate-words {level=1}
Nega ciascuna frase. Scrivi la negazione a parole semplici, spingendo il «non» il più possibile verso l'interno.

1. Ogni studente nella stanza ha un telefono.
2. Alcuni treni partono prima delle 7.
3. Per ogni intero $n$, $n^2 \ge n$.
4. Esiste un numero reale $x$ tale che $x^2 = -1$.
5. Ogni numero pari maggiore di 2 è somma di due primi.
6. Ogni giorno piove da qualche parte nel paese.
:::

::: exercise exr:quant-lean-read {level=1 lean=true}
Ecco quattro righe di Lean.

```lean
example : ∃ n : ℕ, n + n = 10 := ⟨5, rfl⟩
example : ∀ n : ℕ, 0 + n = n := fun n => Nat.zero_add n
example (h : ∀ x : ℤ, x * 0 = 0) : (7 : ℤ) * 0 = 0 := h 7
example : ∃ n : ℕ, n * n = 10 := ⟨3, rfl⟩
```

1. Scrivi l'enunciato di ogni riga nei simboli di questo libro.
2. In ogni riga con $\exists$, indica il testimone. Nella terza riga, di' a quale oggetto viene applicata la dimostrazione `h`.
3. Lean rifiuta una riga. Quale, e perché nessun altro testimone può rimediare?
:::

::: exercise exr:quant-nested-truth {level=2}
Indica il valore di verità di ciascun enunciato, con un motivo: un testimone, una regola per il Sostenitore o una mossa vincente per lo Scettico.

1. $\forall x \in \mathbb{N}, \; \exists y \in \mathbb{N}, \; y > x$.
2. $\exists x \in \mathbb{N}, \; \forall y \in \mathbb{N}, \; y \ge x$.
3. $\exists x \in \mathbb{Z}, \; \forall y \in \mathbb{Z}, \; y \ge x$.
4. $\forall x, y \in \mathbb{Q}, \; x < y \Rightarrow \exists z \in \mathbb{Q}, \; x < z < y$.
5. $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; x = 2y \vee x = 2y + 1$.
6. $\forall x \in \mathbb{Q}, \; x \ne 0 \Rightarrow \exists y \in \mathbb{Q}, \; xy = 1$.
7. $\forall x \in \mathbb{Z}, \; x \ne 0 \Rightarrow \exists y \in \mathbb{Z}, \; xy = 1$.
8. $\exists x \in \mathbb{R}, \; \forall y \in \mathbb{R}, \; xy = y$.
:::

::: exercise exr:quant-negate-nested {level=2}
Nega ciascuno di questi enunciati in simboli, spingendo il «non» fino in fondo. Poi stabilisci quale dei due è vero, l'enunciato o la sua negazione.

1. $\forall x \in \mathbb{R}, \; \exists y \in \mathbb{R}, \; x + y = 1$.
2. $\exists M \in \mathbb{R}, \; \forall n \in \mathbb{N}, \; n \le M$.
3. $\forall \varepsilon > 0, \; \exists \delta > 0, \; \delta < \varepsilon$, su $\mathbb{R}$.
4. $\forall x \in \mathbb{Z}, \; x \text{ pari} \Rightarrow \exists y \in \mathbb{Z}, \; x = 4y$.
:::

::: exercise exr:quant-condition {level=2}
Il dominio è $\mathbb{Z}$.

1. Scrivi $\forall x > 0, \; x^2 > x$ senza la forma abbreviata e stabilisci se è vero.
2. Scrivi $\exists x < 0, \; x^2 = 4$ senza la forma abbreviata e stabilisci se è vero.
3. Spiega perché $\exists x, \; x > 100 \Rightarrow x^2 < 0$ è vero, benché nessun intero $x > 100$ abbia $x^2 < 0$.
4. Spiega perché $\forall x, \; x > 0 \wedge x^2 > 0$ è falso, benché ogni intero $x > 0$ abbia $x^2 > 0$.
:::

::: exercise exr:quant-finite-domain {level=2}
Il dominio è l'insieme dei numeri 1, 2, 3 e $P(x, y)$ è «$x < y$».

1. Scrivi $\forall x \, \exists y \, P(x, y)$ usando «e» e «o» e i nove enunciati $P(a, b)$, senza quantificatori. È vero?
2. Fai lo stesso per $\exists y \, \forall x \, P(x, y)$.
3. Ripeti le domande 1 e 2 per il predicato «$x \le y$».
:::

::: exercise exr:quant-unique-proofs {level=2}
Dimostra o confuta ciascun enunciato. Per una dimostrazione, separa l'esistenza dall'unicità.

1. $\exists! \, x \in \mathbb{R}, \; 3x - 7 = 2$.
2. $\exists! \, x \in \mathbb{R}, \; x^2 - 2x + 1 = 0$.
3. $\exists! \, x \in \mathbb{Z}, \; x^2 = x$.
4. $\exists! \, n \in \mathbb{N}, \; n + n = n$.
:::

::: exercise exr:quant-limit-game {level=2}
Gioca il gioco del limite della @sec:nested-quantifiers come Sostenitore.

1. Per $a_n = \frac{1}{n + 1}$ e $\varepsilon = 0.01$, trova un indice $N$ tale che $|a_n| < \varepsilon$ per ogni $n \ge N$.
2. Per $a_n = \frac{3}{n}$ e $\varepsilon = 0.01$, trova un tale $N$.
3. Per $a_n = \frac3n$, dai una regola che determina $N$ a partire da un arbitrario $\varepsilon > 0$ e dimostra che vince.
4. Ora gioca come Scettico. Mostra che $b_n = 1 + \frac1n$ non tende a 0: trova un $\varepsilon > 0$ per cui ogni indice $N$ perde.
:::

::: exercise exr:quant-lean-push-neg {level=2 lean=true}
Sostituisci ogni `sorry` con una dimostrazione e prova la tua risposta nell'editor web. Dopo `push Not`, scrivi il nuovo obiettivo prima di procedere.

```lean
example : ¬ ∀ n : ℕ, n * n ≠ 16 := by
  push Not
  sorry

example : ¬ ∃ n : ℕ, n + 1 = 0 := by
  push Not
  sorry
```

Usa una coppia per un obiettivo con `∃` e le righe `intro n` e `omega` per un obiettivo con `∀`.
:::

::: exercise exr:quant-distribute {level=3}
Siano $P(x)$ e $Q(x)$ predicati su un dominio $D$.

1. Dimostra che $\forall x \, (P(x) \wedge Q(x))$ e $\forall x \, P(x) \wedge \forall x \, Q(x)$ hanno lo stesso valore di verità.
2. Dimostra che $\exists x \, (P(x) \vee Q(x))$ e $\exists x \, P(x) \vee \exists x \, Q(x)$ hanno lo stesso valore di verità.
3. Mostra che $\forall x \, (P(x) \vee Q(x))$ e $\forall x \, P(x) \vee \forall x \, Q(x)$ possono avere valori di verità diversi. Quale dei due implica l'altro?
4. Fai lo stesso per $\exists x \, (P(x) \wedge Q(x))$ e $\exists x \, P(x) \wedge \exists x \, Q(x)$.
:::

::: exercise exr:quant-unique-forms {level=3}
Sia $P(x)$ un predicato. Dimostra che l'enunciato della @def:unique-existence,
$$ \exists x \, \bigl( P(x) \wedge \forall y \, (P(y) \Rightarrow y = x) \bigr) , $$
ha lo stesso valore di verità della seconda forma della @sec:unique-existence,
$$ \exists x \, P(x) \; \wedge \; \forall b \, \forall c \, \bigl( P(b) \wedge P(c) \Rightarrow b = c \bigr) . $$
:::

::: exercise exr:quant-bounded {level=3}
Una funzione $f$ da $\mathbb{R}$ a $\mathbb{R}$ è limitata quando $\exists M \in \mathbb{R}, \; \forall x \in \mathbb{R}, \; |f(x)| \le M$.

1. Mostra che $\forall x \in \mathbb{R}, \; \exists M \in \mathbb{R}, \; |f(x)| \le M$ è vero per ogni funzione $f$. Perché questo non rende ogni funzione limitata?
2. Scrivi la negazione di «$f$ è limitata» in simboli e a parole.
3. Dimostra che $f(x) = x^2$ non è limitata.
4. Dimostra che $f(x) = \frac{1}{1 + x^2}$ è limitata.
:::

::: exercise exr:quant-unique-numbers {level=3}
Dimostra ciascun enunciato di esistenza e unicità sui numeri reali.

1. Esiste esattamente un numero reale $e$ tale che $e \cdot x = x$ per ogni numero reale $x$.
2. Per ogni numero reale $a$ esiste esattamente un numero reale $b$ tale che $a + b = 0$.
3. Per ogni $a \ne 0$ e per ogni $b$ e $c$, esiste esattamente un numero reale $x$ tale che $ax + b = c$.
4. Scrivi in simboli l'enunciato del punto 2. È ancora vero quando $\forall a$ e $\exists! \, b$ si scambiano di posto?
:::

::: exercise exr:quant-prenex {level=4 source=enderton2001}
Una formula è in forma prenessa quando tutti i suoi quantificatori stanno all'inizio, come in $\forall x \, \exists y \, (P(x) \Rightarrow Q(y))$. Sia $P(x)$ un predicato su un dominio $D$ che ha almeno un oggetto e sia $S$ un enunciato in cui la lettera $x$ non compare.

1. Dimostra che $\forall x \, P(x) \wedge S$ e $\forall x \, (P(x) \wedge S)$ hanno lo stesso valore di verità, e che lo stesso vale con $\exists$ e con $\vee$.
2. Dimostra che $(\forall x \, P(x)) \Rightarrow S$ e $\exists x \, (P(x) \Rightarrow S)$ hanno lo stesso valore di verità. Dove ti serve che $D$ non sia vuoto?
3. Trova una forma prenessa di $\forall x \, P(x) \Rightarrow \exists y \, Q(y)$.
4. Spiega perché ogni formula costruita con predicati mediante $\neg$, $\wedge$, $\vee$, $\Rightarrow$ e quantificatori ha una formula equivalente in forma prenessa.

La forma prenessa è un passo standard nella logica matematica [@enderton2001, Capitolo 2].
:::

## Parliamone

- Spiega a un amico la differenza tra il direttore e l'addetto alle pulizie della pagina iniziale. Trova un'altra coppia di frasi quotidiane che differiscono solo per l'ordine di «ogni» e «alcuni».
- Raccogli tre definizioni dai tuoi libri di scuola, come «un numero è pari» o «un triangolo è isoscele». Quali quantificatori nascondono?
- Gioca il gioco del limite con un compagno per $a_n = \frac1n$ e per $b_n = (-1)^n$. Chi vince ogni gioco e come lo decide il vincitore?
- «Non tutto ciò che luccica è oro.» Discuti che cosa significa il proverbio e che cosa dicono alla lettera le sue parole, e scrivi entrambi in simboli.
- Discuti con un compagno perché «per ogni $x$» su un dominio vuoto è vero. Questo è coerente con la verità «a vuoto» di un'implicazione con ipotesi falsa del Capitolo 1?
