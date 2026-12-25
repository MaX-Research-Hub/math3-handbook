---
title: Algebra
source: content/F4-formal-mathematics/07-automation/03-auto-algebra.md
source_hash: "9b339ff2"
translator: agent
reviewed_by: ""
---

Per sviluppare $(a + b)^2$ a mano, si usano la proprietà distributiva e la commutatività e si sommano i termini simili. La tattica `ring` fa questo per qualsiasi espressione in un anello commutativo. Questa sezione spiega come funziona e presenta le tattiche per i campi, per le combinazioni lineari di ipotesi e per i gruppi.

## ring

```lean
example (a b : ℝ) : (a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2 := by ring
example (a b : ℝ) : (a + b) * (a - b) = a ^ 2 - b ^ 2 := by ring
example (a b : ℕ) : (a + b) ^ 3 = a ^ 3 + 3 * a ^ 2 * b + 3 * a * b ^ 2 + b ^ 3 := by ring
example {R : Type*} [CommRing R] (a b : R) : (a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2 := by ring
```

`ring` funziona in ogni anello commutativo e in ogni semianello commutativo come `ℕ`, dove non esiste la sottrazione. Quando l'equazione è falsa, `ring` fallisce e mostra le forme normali dei due membri:

```text
example (a b : ℝ) : (a + b) ^ 2 = a ^ 2 + b ^ 2 := by ring
Try this:
  [apply] ring_nf

  The `ring` tactic failed to close the goal. Use `ring_nf` to obtain a normal form.

  Note that `ring` works primarily in *commutative* rings. If you have a noncommutative ring, abelian group or module, consider using `noncomm_ring`, `abel` or `module` instead.
error: unsolved goals
a b : ℝ
⊢ a * b * 2 + a ^ 2 + b ^ 2 = a ^ 2 + b ^ 2
```

Dal membro di sinistra si legge il termine $2ab$ che manca a quello di destra. La tattica `ring_nf` porta l'obiettivo, o un'ipotesi con `ring_nf at h`, in questa forma normale e la lascia lì.

## La forma normale di un polinomio

Ogni espressione costruita a partire da variabili, interi, `+`, `-`, `*` e potenze con esponenti costanti è uguale a una somma di monomi. Un monomio è un coefficiente moltiplicato per un prodotto di variabili. Si sviluppa ogni prodotto con la proprietà distributiva, si ordinano le variabili di ogni monomio secondo un ordine fisso e si sommano i coefficienti dei monomi uguali. Si eliminano i monomi con coefficiente $0$ e si ordinano anche i monomi secondo un ordine fisso. Il risultato è la forma normale, e la @fig:auto-ring-normal la mostra per due espressioni.

::: figure fig:auto-ring-normal {fig=f4-auto-ring-normal width=1.0}
Due espressioni con la stessa forma normale. Ogni membro viene sviluppato in monomi, i monomi vengono ordinati e i monomi uguali vengono sommati. Entrambi i membri danno $a^2 + 2ab + b^2$, quindi sono uguali in ogni anello commutativo.
:::

::: proposition prop:auto-ring-normal-form (Uguaglianza per forma normale) {lean="none: a statement about all commutative rings at once, proved with the polynomial ring"}
Siano $e_1$ ed $e_2$ espressioni costruite a partire dalle variabili $x_1, \dots, x_n$, interi, addizione, sottrazione, moltiplicazione e potenze con esponenti costanti. Allora $e_1 = e_2$ vale per tutti i valori delle variabili in ogni anello commutativo se e solo se $e_1$ ed $e_2$ hanno la stessa forma normale.
:::

::: proof
Ogni passaggio che calcola la forma normale usa un assioma di un anello commutativo: la proprietà distributiva, l'associatività, la commutatività oppure le regole per $0$ e $1$. Quindi in ogni anello commutativo ogni espressione è uguale alla sua forma normale, per tutti i valori delle variabili. Se le forme normali di $e_1$ ed $e_2$ coincidono, allora $e_1 = e_2$ in ogni anello commutativo.

Per il viceversa, si consideri l'anello $\mathbb{Z}[x_1, \dots, x_n]$ dei polinomi a coefficienti interi e si dia a ogni variabile il valore $x_i$ stesso. Un polinomio è una somma finita di monomi con coefficienti interi e due polinomi sono uguali esattamente quando hanno lo stesso coefficiente per ogni monomio. Una forma normale è una somma di questo tipo, scritta in un ordine fisso. Quindi se le forme normali di $e_1$ ed $e_2$ differiscono, allora $e_1$ ed $e_2$ sono polinomi diversi e $e_1 = e_2$ non vale in questo anello.
:::

Quindi `ring` è un procedura di decisione per le equazioni degli anelli commutativi (la @def:auto-decision-procedure). Calcola le due forme normali e, quando coincidono, costruisce una dimostrazione che ogni membro è uguale alla forma comune. Poi il kernel controlla questa dimostrazione. La forma normale spiega anche che cosa `ring` non dimostra:

- In `ZMod 3`, l'equazione $a^3 = a$ vale per ogni $a$, ma non vale in ogni anello commutativo, quindi `ring` fallisce su di essa.
- In un anello non commutativo, $(a + b)^2 = a^2 + ab + ba + b^2$, e `ring` fallisce sulla forma commutativa. La tattica `noncomm_ring` gestisce questi anelli.
- In un campo, `ring` tratta $x^{-1}$ quasi come una nuova variabile. Fallisce su $x \cdot x^{-1} = 1$, che richiede $x \ne 0$.

## Un programma

Il programma `examples/F4/ringnf` calcola forme normali sugli interi. Un monomio è la lista ordinata delle sue variabili, con le ripetizioni, come `a*a*b` per $a^2 b$. Un polinomio è un'applicazione dai monomi ai coefficienti non nulli.

::: algorithm alg:auto-ring-normal-form (La forma normale di un'espressione polinomiale)
1. Data un'espressione $e$
2. Se $e$ è un intero $c$, restituire il polinomio $\{1 \mapsto c\}$, oppure l'applicazione vuota se $c = 0$
3. Se $e$ è una variabile $x$, restituire $\{x \mapsto 1\}$
4. Se $e = e_1 + e_2$, sommare i coefficienti delle forme di $e_1$ ed $e_2$ per ogni monomio ed eliminare gli zeri
5. Se $e = e_1 \cdot e_2$, allora per ogni termine $c_1 m_1$ della forma di $e_1$ e $c_2 m_2$ della forma di $e_2$
6. | sia $m$ la lista ordinata delle variabili di $m_1$ e $m_2$
7. | aggiungere $c_1 c_2$ al coefficiente in $m$, ed eliminarlo se diventa zero
8. Se $e = e_1^k$, moltiplicare $k$ copie della forma di $e_1$
9. Se $e = -e_1$ oppure $e = e_1 - e_2$, cambiare il segno dei coefficienti dove serve e sommare
:::

La riga 6 è l'unico punto in cui si usa la commutatività: le variabili di un prodotto vengono ordinate. In Go:

```go file=examples/F4/ringnf/ringnf.go region=mul
// Mul returns p * q. The product of two monomials joins their lists of
// variables and sorts the result; this is where commutativity is used.
func Mul(p, q Poly) Poly {
    r := Poly{}
    for k1, c1 := range p {
        for k2, c2 := range q {
            var vs []string
            if k1 != "" {
                vs = append(vs, strings.Split(k1, "*")...)
            }
            if k2 != "" {
                vs = append(vs, strings.Split(k2, "*")...)
            }
            sort.Strings(vs)
            r.addTerm(Mono(vs).key(), new(big.Int).Mul(c1, c2))
        }
    }
    return r
}
```

Il metodo `String` scrive i monomi in ordine di grado, così le forme sono facili da confrontare. I test verificano che $(a + b)(a - b) + b^2$ dia `a^2`, che $(a + b + c)^4$ e $(c + b + a)^4$ diano la stessa forma e che $(a - b)^2$ e $(b - a)^2 + 1$ diano forme diverse. La forma di $(a + b + c)^6$ ha 28 monomi e il coefficiente di $a^2 b^2 c^2$ è 90, il numero di modi per scegliere quali due dei sei fattori danno $a$ e quali due dei restanti danno $b$.

La tattica `ring` di Mathlib funziona nello stesso modo. La sua forma normale è una somma di prodotti di potenze di atomi, con numerali come coefficienti, dove un atomo è un sottotermine che non è costruito dalle operazioni dell'anello. Produce una dimostrazione di ogni passaggio allo stesso tempo. Una forma di dimensione $s$ richiede un tempo che cresce con $s$, e la Sezione 7.6 lo misura.

## Campi

In un campo, un'ipotesi $x \ne 0$ permette di eliminare un denominatore. La tattica `field_simp` elimina i denominatori che riesce a dimostrare non nulli e lascia un'equazione senza divisioni:

```lean
example (x : ℝ) (hx : x ≠ 0) : (x ^ 2 + x) / x = x + 1 := by field_simp
example (a b c d : ℝ) (hb : b ≠ 0) (hd : d ≠ 0) :
    a / b + c / d = (a * d + b * c) / (b * d) := by field_simp
```

Qui `field_simp` chiude da sola gli obiettivi. Quando lascia un'equazione senza divisioni, scrivi `ring` dopo di essa. Senza `hx`, `field_simp` non può eliminare $x$ e lascia l'obiettivo `x * (x + 1) / x = x + 1`.

## Combinazioni lineari di ipotesi

Da $x + y = 3$ e $x - y = 1$ si ottiene $x = 2$: si sommano le equazioni e si divide per 2. La tattica `linear_combination` prende questa combinazione e controlla il resto con `ring`:

```lean
example (x y : ℝ) (h1 : x + y = 3) (h2 : x - y = 1) : x = 2 := by
  linear_combination (h1 + h2) / 2
```

Precisamente, `linear_combination e` dimostra l'obiettivo $l = r$ quando $e$ è una dimostrazione di $a = b$ e $l - r - (a - b) = 0$ vale per `ring`. I coefficienti possono essere espressioni qualsiasi, non solo numeri. Da $xy = 1$ e $x = 2$ si ottiene $y = 1/2$, con il coefficiente $y$ sulla seconda equazione:

```lean
example (x y : ℝ) (h : x * y = 1) (hx : x = 2) : y = 1 / 2 := by
  linear_combination (h - y * hx) / 2
```

Qui $(xy - 1) - y(x - 2) = 2y - 1$, e la sua metà è $y - 1/2$. Con una combinazione sbagliata, `linear_combination` mostra ciò che `ring` non è riuscito a chiudere:

```text
example (x y : ℝ) (h1 : x + y = 3) (h2 : x - y = 1) : x = 2 := by
  linear_combination h1 + h2
error: ring failed, ring expressions not equal
x y : ℝ
h1 : x + y = 3
h2 : x - y = 1
⊢ 2 - x = 0
```

Il resto è $x - 2 - (2x - 4) = 2 - x$, che non è $0$: il coefficiente deve essere $1/2$. Si trovano i coefficienti a mano, come nell'eliminazione di A1, Capitolo 2, e `ring` li controlla.

## Gruppi

La tattica `abel` dimostra equazioni in gruppi additivi commutativi e `group` dimostra equazioni che seguono dagli assiomi di un gruppo:

```lean
example {G : Type*} [AddCommGroup G] (a b c : G) : a + b - (c + a) = b - c := by abel
example {G : Type*} [Group G] (a b : G) : a * b * b⁻¹ * a⁻¹ = 1 := by group
```

In un gruppo non commutativo, $a b a^{-1} b^{-1} = 1$ è falso in generale, e `group` lascia l'obiettivo `a * b * a ^ (-1) * b ^ (-1) = 1`. Questo è corretto: l'obiettivo è il commutatore di A3, che è $1$ solo quando $a$ e $b$ commutano.

::: check chk:auto-algebra
1. `ring` dimostra $(a + b)^2 = a^2 + 2ab + b^2$ in `ZMod 2`? Dimostra $(a + b)^2 = a^2 + b^2$ lì, che è vero?
2. Trova i coefficienti per `linear_combination` che dimostrano $x = 1$ da $2x + y = 3$ e $x + y = 2$.
3. Perché `field_simp` ha bisogno dell'ipotesi $x \ne 0$ e perché non può trovarla da sola nell'obiettivo?
:::
