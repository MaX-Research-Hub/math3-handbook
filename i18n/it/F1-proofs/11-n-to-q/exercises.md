---
title: Esercizi
source: content/F1-proofs/11-n-to-q/exercises.md
source_hash: "cf7e3609"
translator: agent
reviewed_by: ""
---

::: exercise exr:nq-peano-or-not {level=1}
Stabilisci se ogni insieme con un inizio $z$ e un passo $s$ è un sistema di Peano (@def:peano-system). Se non lo è, indica quale o quali assiomi non valgono, e dai un motivo.

1. Le potenze di 2, $\{1, 2, 4, 8, \dots\}$, con $z = 1$ e $s(x) = 2x$.
2. $\mathbb{Z}$ con $z = 0$ e $s(n) = n + 1$.
3. $\mathbb{N}$ con $z = 0$ e $s(n) = n + 2$.
4. L'insieme $\{0\}$ con $z = 0$ e $s(0) = 0$.
5. $\mathbb{N}$ con $z = 1$ e $s(n) = n + 1$.
:::

::: exercise exr:nq-compute-recursion {level=1}
1. Calcola $2 + 3$ e $3 \cdot 2$ a partire dall'@eq:nq-add e l'@eq:nq-mul, passo per passo, come nella @sec:nat-arithmetic. Scrivi ogni numero come un successore, per esempio $3 = s(2)$, quando ti serve.
2. Il teorema di ricorsione (@thm:recursion-theorem) con $X = \mathbb{N}$, $a = 3$ e $g(x) = x^2$ dà una funzione $f$. Calcola $f(0)$, $f(1)$, $f(2)$ e $f(3)$, e trova una formula per $f(n)$.
3. Quale funzione $f$ dà il teorema per $X = \{0, 1\}$, $a = 0$ e $g(x) = 1 - x$? Descrivi l'insieme dei $n$ tali che $f(n) = 1$.
:::

::: exercise exr:nq-add-assoc {level=1}
Dimostra che $(k + m) + n = k + (m + n)$ per ogni $k, m, n \in \mathbb{N}$. Usa l'induzione su $n$ e solo @eq:nq-add. Poi dimostra $s(n) = n + 1$ e $n + 1 = 1 + n$ a partire dai risultati della @sec:nat-arithmetic.
:::

::: exercise exr:nq-pairs-compute {level=1}
Calcola con i rappresentanti, e dai ogni risultato come un intero abituale o come una frazione ai minimi termini.

1. $[(3, 7)] + [(5, 1)]$ e $[(3, 7)] \cdot [(5, 1)]$ in $\mathbb{Z}$.
2. $-[(4, 9)]$, e l'intero $x$ tale che $x + [(6, 2)] = [(1, 8)]$.
3. $\frac23 + \frac{-1}{6}$ e $\frac{3}{-4} \cdot \frac{8}{9}$ in $\mathbb{Q}$, con l'@eq:nq-rat-ops.
4. L'inverso di $\frac{-4}{6}$, e una coppia $(a, b)$ con $b > 0$ nella sua classe.
:::

::: exercise exr:nq-decimals-compute {level=1 compute=true}
1. Usa la divisione in colonna per trovare gli sviluppi decimali di $\frac{1}{13}$, $\frac37$ e $\frac{1}{12}$. Segna il blocco che si ripete.
2. Scrivi $0.\overline{36}$ e $0.1\overline{6}$ come frazioni ai minimi termini.
3. Usa la funzione `Expand` della @sec:rationals per trovare ogni $q$ con $3 \leq q \leq 50$ per cui il blocco di $\frac{1}{q}$ ha $q - 1$ cifre, la lunghezza massima che @prop:nq-decimal-repeats consente. Che cosa hanno in comune questi numeri?
:::

::: exercise exr:nq-lean-add-assoc {level=1 lean=true}
Nel contesto della @sec:numbers-in-lean, completa la dimostrazione che l'addizione su `MyNat` è associativa:

```lean
theorem add_assoc' (a b c : MyNat) : add (add a b) c = add a (add b c) := by
  induction c with
  | zero => sorry
  | succ k ih => sorry
```

Confronta i passi con la tua dimostrazione dell'@exr:nq-add-assoc.
:::

::: exercise exr:nq-mul-comm {level=2}
Dimostra i punti 1, 3 e 4 della @prop:nq-mul-rules. Per il punto 3, usa l'induzione su $n$, e usa il punto 1 nel passo induttivo.
:::

::: exercise exr:nq-int-order {level=2}
Per gli interi, si dice $[(a, b)] \leq [(c, d)]$ se $a + d \leq b + c$, come nella @sec:integer-pairs.

1. Dimostra che la relazione è ben definita: se $(a, b) \sim (a', b')$ e $(c, d) \sim (c', d')$, allora $a + d \leq b + c$ vale se e solo se $a' + d' \leq b' + c'$.
2. Dimostra che è un ordine totale su $\mathbb{Z}$.
3. Dimostra che $x \leq y$ implica $x + w \leq y + w$ per tutti gli interi $x, y, w$.
:::

::: exercise exr:nq-minus-times-minus {level=2}
1. Usa solo le regole 1 e 2 della @prop:nq-int-rules per dimostrare che $x \cdot 0 = 0$, $(-x) y = -(xy)$ e $(-x)(-y) = xy$ per tutti gli interi $x, y$.
2. Sia $\odot$ qualsiasi moltiplicazione su $\mathbb{Z}$ per cui valgono le regole 1 e 2 della @prop:nq-int-rules, con $\odot$ al posto del prodotto. Supponiamo che $\odot$ coincida con il prodotto di $\mathbb{N}$ sulla copia di $\mathbb{N}$: $m \odot n = mn$ per ogni $m, n \in \mathbb{N}$. Dimostra che $x \odot y = xy$ per tutti gli interi $x$ e $y$.
3. Spiega che cosa dice il punto 2 circa la regola «meno per meno fa più».
:::

::: exercise exr:nq-rat-order {level=2}
Per i razionali con denominatori positivi $b, d > 0$, si dice $\frac{a}{b} \leq \frac{c}{d}$ se $ad \leq bc$, come nella @sec:rationals.

1. Dimostra che la relazione è ben definita. Usa il fatto che $u \leq v$ e $w > 0$ danno $uw \leq vw$ in $\mathbb{Z}$, e il viceversa.
2. Dimostra che $x \leq y$ implica $x + w \leq y + w$, e che $0 \leq x$ e $0 \leq y$ implicano $0 \leq xy$.
3. Dimostra che $\frac{a}{b} > 0$ vale esattamente quando $a$ e $b$ hanno lo stesso segno.
:::

::: exercise exr:nq-dense {level=2}
1. Siano $x < y$ numeri razionali. Dimostra che $x < \frac{x + y}{2} < y$.
2. Concludi che tra $x$ e $y$ ci sono infiniti numeri razionali.
3. Dimostra che nessun numero razionale $x > 0$ è il più piccolo razionale positivo.
4. Dimostra che, per ogni numero razionale $x > 0$, esiste un numero naturale $n$ tale che $\frac{1}{n + 1} < x$.
:::

::: exercise exr:nq-lean-succ-mul {level=2 lean=true}
Nel contesto della @sec:numbers-in-lean, con `mul` definita lì, completa la dimostrazione:

```lean
theorem succ_mul (m n : MyNat) : mul (succ m) n = add (mul m n) n := by
  induction n with
  | zero => rfl
  | succ k ih =>
    show add (mul (succ m) k) (succ m) = add (add (mul m k) m) (succ k)
    sorry
```

Usa `ih`, `add_succ`, `add_assoc` e `add_comm`. Quale parte della @prop:nq-mul-rules è questa?
:::

::: exercise exr:nq-decimals-rational {level=3}
1. Sia $x = 0.\overline{b_1 b_2 \cdots b_l}$, un decimale il cui blocco di $l$ cifre si ripete fin dalla prima cifra decimale. Sia $B$ il numero naturale con le cifre $b_1 b_2 \cdots b_l$. Dimostra che $x = \frac{B}{10^l - 1}$. Puoi usare il fatto che $(10^l - 1) x = B$, come nell'esempio $0.\overline{27}$ della @sec:rationals.
2. Estendi il risultato a un decimale $0.a_1 \cdots a_k \overline{b_1 \cdots b_l}$ che si ripete dalla posizione $k + 1$.
3. Concludi che un numero reale è razionale se e solo se il suo sviluppo decimale si ripete. Che cosa dà la formula del punto 1 per $0.\overline{9}$?
:::

::: exercise exr:nq-gap-three {level=3}
Sia $B = \{q \in \mathbb{Q} : q^2 < 3\}$.

1. Dimostra che nessun numero razionale ha quadrato 3.
2. Trova un'applicazione $M(b)$ come l'applicazione $N$ della @sec:gaps-in-q, e dimostra le due identità che sostituiscono @eq:nq-newton.
3. Dimostra che $B$ non ha estremo superiore in $\mathbb{Q}$.
4. Parti dal punto 2 e applica $M$ tre volte. Quanto è vicino a $\sqrt3$ il risultato?
:::

::: exercise exr:nq-recursion-parameter {level=3}
Sia $X$ un insieme, sia $a \in X$, e sia $h \colon \mathbb{N} \times X \to X$ una funzione.

1. Dimostra che esiste esattamente una funzione $f \colon \mathbb{N} \to X$ tale che $f(0) = a$ e $f(s(n)) = h(n, f(n))$ per ogni $n$. Applica il @thm:recursion-theorem all'insieme $Y = \mathbb{N} \times X$, all'inizio $(0, a)$ e al passo $g(n, x) = (s(n), h(n, x))$.
2. Usa il punto 1 per definire $n!$.
3. I numeri di Fibonacci soddisfano $F_0 = 0$, $F_1 = 1$ e $F_{n + 2} = F_{n + 1} + F_n$. Scegli un insieme $Y$, un inizio e un passo in modo che il @thm:recursion-theorem dia le coppie $(F_n, F_{n + 1})$.
:::

::: exercise exr:nq-lean-add-cancel {level=3 lean=true}
Nel contesto della @sec:numbers-in-lean, dimostra la cancellazione a destra:

```lean
theorem add_right_cancel' (m n k : MyNat) (h : add m k = add n k) : m = n := by
  sorry
```

Usa l'induzione su `k`. Lean ricava il lemma `MyNat.succ.inj : succ a = succ b → a = b` dalla definizione di `MyNat`. Quale assioma della @def:peano-system esprime questo lemma?
:::

::: exercise exr:nq-peano-unique {level=4 source=dedekind1888}
Siano $(P, z, s)$ e $(P', z', s')$ due sistemi di Peano.

1. Usa il @thm:recursion-theorem per ottenere una funzione $\varphi \colon P \to P'$ con $\varphi(z) = z'$ e $\varphi(s(n)) = s'(\varphi(n))$.
2. Dimostra che $\varphi$ è una biiezione.
3. Dimostra che $\varphi$ conserva somme e prodotti: $\varphi(m + n) = \varphi(m) + \varphi(n)$ e $\varphi(mn) = \varphi(m) \varphi(n)$, dove ogni sistema ha l'aritmetica della @sec:nat-arithmetic.

Quindi due sistemi di Peano qualsiasi differiscono solo per i nomi dei loro elementi. Dedekind dimostrò questo fatto nel 1888.
:::

::: exercise exr:nq-ordered-field-contains-q {level=4}
Sia $F$ un campo ordinato: un campo con un ordine totale per cui $x \leq y$ implica $x + w \leq y + w$, e $0 \leq x$ e $0 \leq y$ implicano $0 \leq xy$.

1. Dimostra che $0 < 1$ in $F$.
2. Definisci $\iota \colon \mathbb{N} \to F$ per ricorsione, con $\iota(0) = 0$ e $\iota(s(n)) = \iota(n) + 1$. Dimostra che $\iota$ conserva somme, prodotti e ordine, e che è iniettiva.
3. Estendi $\iota$ a $\mathbb{Z}$ ponendo $\iota([(a, b)]) = \iota(a) - \iota(b)$, e poi a $\mathbb{Q}$ ponendo $\iota(\frac{a}{b}) = \iota(a) \, \iota(b)^{-1}$. Dimostra che entrambe le regole sono ben definite, e che l'applicazione $\mathbb{Q} \to F$ è iniettiva e conserva somme, prodotti e ordine.

Quindi ogni campo ordinato contiene una copia di $\mathbb{Q}$. In particolare, $\mathbb{R}$ la contiene.
:::

## Parliamone

- Gli assiomi di Peano non dicono nulla su che cosa sia un numero. Dicono solo come i numeri sono collegati tra loro. Il numero 3 è un oggetto, o una posizione in una catena? Discuti con un amico se l'@exr:nq-peano-unique risolve la questione.
- La regola «meno per meno fa più» viene spesso insegnata come un fatto acquisito. Dopo l'@exr:nq-minus-times-minus, come la spiegheresti a uno studente più giovane senza usare le coppie?
- Il razionale $\frac12$ è un insieme di infinite coppie in questo capitolo, e una coppia ridotta in Lean. Entrambi danno la stessa aritmetica. Quale descrizione preferisci, e perché?
- I razionali hanno lacune, eppure ogni misurazione pratica dà un numero razionale. Perché ci servono i numeri reali? Raccogli argomenti a favore e contro.
