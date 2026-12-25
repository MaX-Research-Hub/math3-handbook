---
title: Soluzioni
source: content/F4-formal-mathematics/07-automation/solutions.md
source_hash: "6308614a"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:auto-simp
1. Sostituisce l'obiettivo con la forma normale e si ferma. La dimostrazione prosegue con il nuovo obiettivo. `simp` fallisce solo quando non riscrive proprio nulla, con `simp made no progress`.
2. Riscrive `2 * n` in `F4.double n`, e `F4.double_eq` riscrive `F4.double n` di nuovo in `2 * n`, quindi i due lemmi entrano in ciclo. Il suo membro destro non è nemmeno più semplice del membro sinistro.
3. La riga `simp only [...]` che `simp?` stampa. Quella riga nomina i suoi lemmi, così una modifica all'insieme di simp non cambia ciò che fa.
:::

::: answer chk:auto-numbers
1. `decide` valuta l'istanza di `Decidable (Nat.Prime n)` svolgendo le definizioni nel kernel, e per 1009 raggiunge il limite di ricorsione. `norm_num` dimostra la primalità con un fattore minimo e con l'aritmetica veloce del kernel sui numeri, quindi la grandezza del numero conta molto meno.
2. Sì per il primo: l'equazione $2x = 1$ non ha soluzione intera, poiché $2x$ è pari, e questo è un ragionamento lineare su `ℤ`. No per il secondo: per `omega`, `x * x` è un atomo $a$, e la tattica segnala il controesempio possibile $a \le -1$. Usa `nlinarith` oppure `positivity`.
3. No. Per $a = 5$ e $b = 7$ il membro sinistro è $0$ e quello destro è $-2$. È vero quando $b \le a$.
:::

::: answer chk:auto-algebra
1. Sì per il primo, poiché vale in ogni anello commutativo. No per il secondo: `ring` lascia `a * b * 2 + a ^ 2 + b ^ 2 = a ^ 2 + b ^ 2`, poiché la sua forma normale non usa il fatto che $2 = 0$ in `ZMod 2`. La tattica `grind` lo dimostra.
2. La differenza delle due equazioni: `linear_combination h1 - h2`, dove `h1 : 2 * x + y = 3` e `h2 : x + y = 2`.
3. In Lean, $x / 0 = 0$, quindi `x * (x + 1) / x = x + 1` è falso per $x = 0$. Una tattica non può dimostrare un obiettivo falso. `field_simp` usa le ipotesi nel contesto e dimostra condizioni laterali come $2 \ne 0$ sui numeri, ma $x \ne 0$ non è un fatto che possa calcolare.
:::

::: answer chk:auto-inequalities
1. Scrivi le ipotesi come $x - 2 \le 0$, $y - 3 \le 0$ e $6 - x - y \le 0$. La somma con coefficienti $1, 1, 1$ è $1 \le 0$.
2. Il punto $x = 8/7$, $y = 10/7$ soddisfa $x + 2y = 4$ e $3x - y = 2$, ed è $x > 1$. Una certificato per `x ≤ 1` dimostrerebbe che $x \le 1$ vale in ogni punto dell'insieme, quindi non può esistere.
3. `0 < x ^ 2` è falso per $x = 0$, e un quadrato ha soltanto il segno $\ge 0$. In `x ^ 2 + 1` il quadrato è $\ge 0$ e $1 > 0$, quindi la somma è $> 0$.
:::

::: answer chk:auto-search
1. No. Per $p$ falso e $q$ vero, $p \to q$ e $\neg p$ valgono, mentre $\neg q$ no. `tauto` fallisce, e il suo messaggio mostra l'obiettivo.
2. Le classi sono $\{b, f(a)\}$, $\{c, f(b)\}$, $\{a\}$ e $\{f(c)\}$, e l'obiettivo negato $f(c) \ne c$ non produce una contraddizione. L'obiettivo non è dimostrabile: prendi $f(n) = n + 1$, $a = 0$, $b = 1$ e $c = 2$.
3. La logica proposizionale è decidibile, e `tauto` è completa per essa. `aesop` cerca con un insieme finito di regole e con dei limiti, in una logica dove non esiste una ricerca completa, quindi può fermarsi prima di trovare una dimostrazione.
:::

::: answer chk:auto-limits
1. L'obiettivo è falso; l'obiettivo è fuori dalla classe della tattica, per esempio a causa di un atomo; oppure la tattica è incompleta o esaurisce il tempo. Un controesempio, come quello che `omega` stampa, mostra il primo caso. Gli atomi nel messaggio di errore mostrano il secondo. Un caso più piccolo, oppure un `maxHeartbeats` più grande, mostra il terzo.
2. Gli heartbeat contano la memoria allocata, che è la stessa su ogni macchina. I secondi dipendono dalla macchina e dal suo carico, quindi un limite in secondi farebbe passare una dimostrazione su una macchina e fallirla su un'altra.
3. Dai un nome al lemma, oppure chiedi a `simpa` di chiudere l'obiettivo:

```lean
example (a b : ℕ) (h : a = b) : a + 0 = b := by rw [add_zero]; exact h
example (a b : ℕ) (h : a = b) : a + 0 = b := by simpa using h
```

La seconda forma usa comunque l'insieme di simp, ma chiude l'obiettivo, quindi una modifica all'insieme di simp non può lasciare un obiettivo diverso per la riga successiva.
:::

## Soluzioni

::: solution exr:auto-one-tactic
`ring` dimostra l'identità, e `norm_num` i numeri e il numero primo. `omega` dimostra i resti, `linarith` la catena, e `positivity` la somma di un esponenziale e di un quadrato. `tauto` dimostra la logica, `fun_prop` la continuità, `field_simp` la frazione con `hx`, e `gcongr` la somma.

```lean
example (x : ℝ) : (x + 1) ^ 2 = x ^ 2 + 2 * x + 1 := by ring
example : (7 : ℝ) / 2 - 1 / 2 = 3 := by norm_num
example (n : ℕ) (h : n % 4 = 3) : n % 2 = 1 := by omega
example (x y z : ℝ) (h1 : x < y) (h2 : y < z) : x < z + 1 := by linarith
example (x : ℝ) : 0 < Real.exp x + x ^ 2 := by positivity
example (p q : Prop) : p ∧ q → q ∧ p := by tauto
example : Continuous (fun x : ℝ => Real.exp x * x) := by fun_prop
example : Nat.Prime 101 := by norm_num
example (x : ℝ) (hx : x ≠ 0) : 1 / x * x = 1 := by field_simp
example (a b c : ℝ) (h : a ≤ b) : a + c ≤ b + c := by gcongr
```
:::

::: solution exr:auto-simp-question
Al pin di questo libro, `simp?` ha stampato queste righe, in ordine:

```text
simp only [List.append_nil]
simp only [mul_one, add_zero, pow_one]
simp only [lt_add_iff_pos_left, Order.lt_add_one_iff, zero_le]
simp only [Std.le_refl, inf_of_le_left]
simp only [ne_eq, Decidable.not_not]
```

La terza e la quarta sono difficili da indovinare. Per `0 < n + 1`, l'insieme di simp riscrive l'obiettivo per mezzo di un lemma sugli ordini, e `s ∩ s` è l'infimo `s ⊓ s` del reticolo degli insiemi. Un'altra versione di Mathlib potrebbe stampare altri nomi.
:::

::: solution exr:auto-which-tactic
La tabella dà il risultato al pin; una spunta significa che la tattica dimostra l'obiettivo.

| obiettivo | `ring` | `linarith` | `omega` | `positivity` |
| --- | --- | --- | --- | --- |
| $(a + b)^2 = a^2 + 2ab + b^2$ | sì | sì | | |
| $2x \le x + y$ | | sì | | |
| $n - 3 \le n$ in `ℕ` | | | sì | |
| $0 \le x^2 + y^2$ | | | | sì |
| $n \% 2 = 0 \lor n \% 2 = 1$ | | | sì | |
| $x < 3 \to x \le 2$ in `ℤ` | | sì | sì | |
| $0 < 2^n$ | | | | sì |
| $a/2 + a/2 = a$ | | sì | | |
| $0 \le x^2 - 2x + 1$ | | | | |
| $n \cdot 0 + 5 = 5$ | sì | sì | sì | |

`omega` funziona solo su `ℕ` e `ℤ`, e `positivity` solo su obiettivi della forma `0 < e`, `0 ≤ e` oppure `e ≠ 0`. Due spunte sono sorprendenti. `linarith` dimostra la prima equazione, poiché sviluppa prodotti e potenze in monomi prima di iniziare. Ogni monomio di grado due diventa un atomo, e allora i due membri sono la stessa espressione lineare in questi atomi. `linarith` dimostra anche il sesto obiettivo, poiché su `ℤ` sostituisce $x < 3$ con $x + 1 \le 3$. L'obiettivo $0 \le x^2 - 2x + 1$ richiede il quadrato $(x - 1)^2$: `positivity` vede una differenza, e le altre non cercano quadrati.

```lean
example (x : ℝ) : 0 ≤ x ^ 2 - 2 * x + 1 := by nlinarith [sq_nonneg (x - 1)]
```
:::

::: solution exr:auto-simp-lemma
```lean
def F4.triple (n : ℕ) : ℕ := 3 * n

@[simp] theorem F4.triple_add (a b : ℕ) :
    F4.triple (a + b) = F4.triple a + F4.triple b := by
  unfold F4.triple; ring

example (a b c : ℕ) :
    F4.triple (a + b + c) = F4.triple a + F4.triple b + F4.triple c := by
  simp only [F4.triple_add]
```

`simp?` stampa `simp only [F4.triple_add, Nat.add_left_cancel_iff]`. Quando eseguiamo quella riga, il linter per gli argomenti di simp inutilizzati dice che `Nat.add_left_cancel_iff` non è necessario, quindi la dimostrazione qui sopra tiene solo `F4.triple_add`. Il lemma spinge `F4.triple` verso l'interno, sulle variabili, come `Nat.cast_add` spinge una conversione. Poi gli altri lemmi di simp possono lavorare sulle somme. Con la direzione opposta nello stesso insieme di simp, i due lemmi si riscrivono a vicenda, come fanno `F4.f_eq` e `F4.g_eq`.
:::

::: solution exr:auto-linear-combination
(a) $(x + 2y - 5) + 2(3x - y - 1) = 7x - 7$, quindi l'obiettivo $x - 1 = 0$ è la somma divisa per 7. (b) L'obiettivo è $(a - 1)^2 - 4 = 0$. Da $a - b - 1 = 0$ moltiplicato per $a - 1 + b$ si ottiene $(a - 1)^2 - b^2$, e $b^2 - 4$ è la seconda ipotesi.

```lean
example (x y : ℝ) (h1 : x + 2 * y = 5) (h2 : 3 * x - y = 1) : x = 1 := by
  linear_combination (h1 + 2 * h2) / 7
example (a b : ℝ) (h1 : a = b + 1) (h2 : b ^ 2 = 4) : a ^ 2 - 2 * a + 1 = 4 := by
  linear_combination (a - 1 + b) * h1 + h2
```
:::

::: solution exr:auto-casts
```lean
example (n : ℕ) : ((n * (n + 1) : ℕ) : ℝ) = (n : ℝ) ^ 2 + n := by push_cast; ring
example (n : ℕ) (h : 1 ≤ n) : ((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1 := by push_cast [h]; ring
example (n : ℕ) (h : 1 ≤ n) : ((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1 := by omega
example : ¬ ∀ n : ℕ, ((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1 := by
  intro h
  have h0 := h 0
  norm_num at h0
example (n : ℕ) (h : ((n : ℝ) - 1) ^ 2 = 0) : n = 1 := by
  have : (n : ℝ) = 1 := by nlinarith [sq_nonneg ((n : ℝ) - 1)]
  exact_mod_cast this
```

Per (c), $n = 0$ dà $0 - 1 = 0$ in `ℕ`, quindi il membro sinistro è $0$ e quello destro è $-1$. In (d), `nlinarith` dimostra l'equazione su `ℝ` a partire da due disuguaglianze, e `exact_mod_cast` elimina la conversione.
:::

::: solution exr:auto-gcongr
```lean
example (x y : ℝ) (hx : 0 ≤ x) (h : x ≤ y) : x ^ 3 + 1 ≤ y ^ 3 + 1 := by gcongr
example (b c : ℝ) (hb : 0 < b) (h : b ≤ c) : 1 / c ≤ 1 / b := by gcongr
example (x y : ℝ) (h : x ≤ y) : Real.exp x ≤ Real.exp y := by gcongr
```

Senza `hb`, `gcongr` lascia l'obiettivo `0 < b`. L'enunciato è allora falso: per $b = -1$ e $c = 1$ afferma $1 \le -1$.
:::

::: solution exr:auto-congruence-by-hand
Scrivi $f^k(a)$ per $f$ applicato $k$ volte. Per la prima ipotesi e per la congruenza, $f^5(a) = f^2(f^3(a)) = f^2(a)$, quindi la seconda ipotesi dà $f^2(a) = a$. Poi $f^3(a) = f(f^2(a)) = f(a)$, e la prima ipotesi dà $f(a) = a$.

```lean
example (f : ℕ → ℕ) (a : ℕ) (h1 : f (f (f a)) = a)
    (h2 : f (f (f (f (f a)))) = a) : f a = a := by grind
example (f : ℕ → ℕ) (a : ℕ) (h1 : f (f (f a)) = a)
    (h2 : f (f (f (f (f a)))) = a) : f a = a := by
  have h3 : f (f a) = a := by rw [h1] at h2; exact h2
  rw [h3] at h1; exact h1
```

Il primo `rw` sostituisce nell'ipotesi `h2` l'interno `f (f (f a))` con `a`, e il secondo sostituisce nell'ipotesi `h1` l'interno `f (f a)` con `a`.
:::

::: solution exr:auto-farkas-two
(a) $1 \cdot (3 - 2x) + 2 \cdot (x - 1) = 1$, quindi la somma di $3 - 2x \le 0$ e di due volte $x - 1 \le 0$ è $1 \le 0$. (b) Con i coefficienti $1, 1, 2$ per $4 - x - y \le 0$, $x - y \le 0$ e $y - 1 \le 0$, la somma è $2 \le 0$. (c) Il limite superiore è $y \le 1$, e quelli inferiori sono $y \ge 4 - x$ e $y \ge x$. Le due coppie danno $4 - x \le 1$ e $x \le 1$, cioè $x \ge 3$ e $x \le 1$. L'eliminazione di $x$ dà $3 \le 1$. I moltiplicatori che questa eliminazione raccoglie sono di nuovo $1, 1, 2$.

```lean
example (x : ℝ) (h1 : 2 * x ≥ 3) (h2 : x ≤ 1) : False := by linarith
example (x y : ℝ) (h1 : x + y ≥ 4) (h2 : x - y ≤ 0) (h3 : y ≤ 1) : False := by linarith
```
:::

::: solution exr:auto-simp-loop
`add_comm` permuta soltanto le sue variabili, e `simp` usa un lemma di questo tipo solo quando il risultato è più piccolo in un ordine fisso sui termini. Quindi riscrive `b + a` in `a + b` o viceversa, ma mai di nuovo indietro. `F4.f_eq` e `F4.g_eq` non sono permutazioni: cambiano la funzione, e entrambi i risultati sono ugualmente grandi, quindi `simp` li usa ogni volta. Tieni una direzione e svolgi l'altra funzione:

```lean
example (a b : ℕ) : a + b = b + a := by simp [add_comm]

def F4.f (n : ℕ) : ℕ := n
def F4.g (n : ℕ) : ℕ := n
theorem F4.f_eq (n : ℕ) : F4.f n = F4.g n := rfl

example (n : ℕ) : F4.f n = n := by simp [F4.f_eq, F4.g]
```
:::

::: solution exr:auto-omega-linarith
`omega` dimostra tutti e tre gli obiettivi. `linarith` fallisce su (a) e (b), anche con l'ipotesi $b \le a$: per essa, `a - b` è un atomo, una nuova variabile senza alcuna relazione con $a$ e $b$. `omega` conosce la regola della sottrazione su `ℕ`: distingue il caso $b \le a$, dove $a - b$ è la differenza abituale, e il caso $a < b$, dove $a - b = 0$. Su `ℝ`, `linarith` dimostra $(a - b) + b = a$ subito. Il lemma per (b) è `Nat.sub_add_cancel`.

```lean
example (a b : ℕ) : a ≤ a - b + b := by omega
example (a b : ℕ) (h : b ≤ a) : a - b + b = a := by omega
example (a b : ℕ) : a - (a - b) = min a b := by omega
example (a b : ℝ) : a - b + b = a := by linarith
example (a b : ℕ) (h : b ≤ a) : a - b + b = a := Nat.sub_add_cancel h
```
:::

::: solution exr:auto-ringnf-compute
La funzione `counts` nei test del pacchetto calcola le potenze con le variabili $a, b, c, d$, e il test `TestCounts` ne stampa i risultati:

```go file=examples/F4/ringnf/ringnf_test.go region=count
// counts returns the number of monomials and the sum of the coefficients
// of the normal form of (x1 + ... + xk)^n, with the variables a, b, c, d.
func counts(k, n int) (int, *big.Int) {
    vars := []string{"a", "b", "c", "d"}
    sum := variable(vars[0])
    for _, v := range vars[1:k] {
        sum = Add(sum, variable(v))
    }
    p := Pow(sum, n)
    total := new(big.Int)
    for _, c := range p {
        total.Add(total, c)
    }
    return len(p), total
}
```

Per $k = 3$ stampa i numeri $3, 6, 10, 15, 21, 28$ e le somme $3, 9, 27, 81, 243, 729$; per $k = 4$ i numeri $4, 10, 20, 35, 56, 84$ e le somme $4^n$. Il numero di monomi è $\binom{n + k - 1}{k - 1}$, e la somma dei coefficienti è $k^n$.

Un monomio di grado $n$ in $k$ variabili è una lista di esponenti $e_1 + \dots + e_k = n$ con $e_i \ge 0$. Scrivi $n$ stelle e $k - 1$ barre in fila; le stelle prima della prima barra danno $e_1$, le stelle tra la prima e la seconda barra danno $e_2$, e così via. Questa è una biiezione, e ci sono $\binom{n + k - 1}{k - 1}$ file di questo tipo. Per la somma, poni ogni variabile uguale a $1$: la potenza diventa $k^n$, e ogni monomio diventa il suo coefficiente.

Per $(a + b + c)^n$ il numero è $(n + 1)(n + 2)/2$, che cresce da 6 a 153 tra $n = 2$ e $n = 16$, e i coefficienti crescono come $3^n$. `ring` costruisce la forma normale di entrambi i membri, quindi il suo tempo cresce con entrambi, più in fretta del numero dei monomi: nella @fig:auto-timing cresce di un fattore di circa 70.
:::

::: solution exr:auto-fm-compute
Il test `TestPugh` scrive ogni limite come un `Ineq`, risolve il sistema, elimina $y$ e cerca i punti interi vicino all'ombra:

```go file=examples/F4/fm/fm_test.go region=pugh
sys := []Ineq{
    ineq(false, -27, -11, -13), // 27 <= 11x + 13y
    ineq(false, 45, 11, 13),    // 11x + 13y <= 45
    ineq(false, 10, -7, 9),     // -10 <= 7x - 9y
    ineq(false, 4, 7, -9),      // 7x - 9y <= 4
}
x, _ := Solve(sys, 2)
t.Logf("rational solution %v", x)
// eliminate y and print the inequalities without y
rows := make([]row, len(sys))
for i, q := range sys {
    rows[i] = row{Ineq: q}
}
for _, r := range eliminate(rows, 1) {
    t.Logf("%v x <= %v", r.A[0], r.B)
}
// search the integer points with x in [0, 3] and y in [-5, 5]
found := 0
for i := int64(0); i <= 3; i++ {
    for j := int64(-5); j <= 5; j++ {
        if Satisfies(sys, []*big.Rat{rat(i), rat(j)}) {
            found++
        }
    }
}
t.Logf("integer solutions: %d", found)
```

```text
rational solution [3/2 3/2]
0/1 x <= 234/1
190/1 x <= 457/1
-190/1 x <= -113/1
0/1 x <= 126/1
integer solutions: 0
```

Quindi le soluzioni razionali hanno $113/190 \le x \le 457/190$, circa $0{,}59 \le x \le 2{,}41$. Gli interi in questo intervallo sono $1$ e $2$. Per $x = 1$ i limiti su $y$ sono $16/13 \le y \le 17/9$, circa da $1{,}23$ a $1{,}89$, e per $x = 2$ sono $10/9 \le y \le 23/13$, circa da $1{,}11$ a $1{,}77$. Nessun intervallo contiene un intero, quindi il sistema non ha soluzione intera. `linarith` lavora sui campi ordinati, e per il lemma di Farkas un certificato esiste solo quando non c'è soluzione razionale. Qui $(3/2, 3/2)$ è una soluzione, quindi nessun certificato esiste.
:::

::: solution exr:auto-nlinarith-hints
(a) $((a + b)/2)^2 - ab = (a - b)^2/4$. (b) $a^2 + b^2 + c^2 - ab - bc - ca = \frac{1}{2}((a - b)^2 + (b - c)^2 + (c - a)^2)$. (c) $a^3 + b^3 - a^2 b - a b^2 = (a + b)(a - b)^2$, un prodotto di due fattori non negativi. Senza suggerimenti, `nlinarith` fallisce su (b).

```lean
example (a b : ℝ) : a * b ≤ ((a + b) / 2) ^ 2 := by nlinarith [sq_nonneg (a - b)]
example (a b c : ℝ) : a * b + b * c + c * a ≤ a ^ 2 + b ^ 2 + c ^ 2 := by
  nlinarith [sq_nonneg (a - b), sq_nonneg (b - c), sq_nonneg (c - a)]
example (a b : ℝ) (ha : 0 ≤ a) (hb : 0 ≤ b) : a ^ 3 + b ^ 3 ≥ a ^ 2 * b + a * b ^ 2 := by
  nlinarith [mul_nonneg (add_nonneg ha hb) (sq_nonneg (a - b))]
```
:::

::: solution exr:auto-aesop-rule
Senza una regola per `F4.Od`, `aesop` fallisce subito:

```text
error: Tactic `aesop` failed, made no progress
Initial goal:
  ⊢ F4.Od 5
```

Con la clausola, dimostra l'obiettivo, e `aesop?` stampa i passi:

```lean
inductive F4.Od : ℕ → Prop
  | one : F4.Od 1
  | step (n : ℕ) : F4.Od n → F4.Od (n + 2)

example : F4.Od 5 := by aesop (add safe constructors F4.Od)
example : F4.Od 5 := by
  apply F4.Od.step
  apply F4.Od.step
  apply F4.Od.one
```

Una regola è sicura quando non trasforma mai un obiettivo dimostrabile in uno non dimostrabile. Il costruttore `step` si applica solo a un obiettivo `F4.Od (n + 2)`, e lascia `F4.Od n`. Se `F4.Od (n + 2)` è dimostrabile, la sua dimostrazione deve terminare con `step`, poiché `one` dimostra solo `F4.Od 1`, quindi anche `F4.Od n` è dimostrabile. Il costruttore `one` non lascia obiettivi.
:::

::: solution exr:auto-omega-shadows
Nella notazione dell'esercizio, il sistema ha due limiti inferiori su $y$, $27 - 11x \le 13y$ e $7x - 4 \le 9y$, e due limiti superiori, $13y \le 45 - 11x$ e $9y \le 7x + 10$. Le quattro coppie danno:

| coppia | ombra reale | ombra scura |
| --- | --- | --- |
| $27 - 11x \le 13 y$, $13 y \le 45 - 11x$ | $234 \ge 0$ | $234 \ge 144$ |
| $27 - 11x \le 13 y$, $9 y \le 7x + 10$ | $190x \ge 113$ | $190x \ge 209$ |
| $7x - 4 \le 9 y$, $13 y \le 45 - 11x$ | $190x \le 457$ | $190x \le 361$ |
| $7x - 4 \le 9 y$, $9 y \le 7x + 10$ | $126 \ge 0$ | $126 \ge 64$ |

L'ombra reale è $113/190 \le x \le 457/190$, che contiene gli interi 1 e 2. L'ombra scura è $209/190 \le x \le 361/190$, circa da $1{,}1$ a $1{,}9$, che non contiene interi. Un punto intero dell'ombra scura dimostrerebbe che una soluzione esiste, e un'ombra reale vuota dimostrerebbe che non ne esiste nessuna. Qui nessuna delle due cose accade, quindi il test di Omega deve cercare nell'ombra grigia: un insieme finito di problemi più piccoli, ognuno con un'equazione per $y$, che risolve esattamente. L'`omega` di Lean al pin non ha né l'ombra scura né quella grigia, come dice la sua documentazione. Non trova contraddizione nell'ombra reale, quindi segnala un possibile controesempio.
:::

::: solution exr:auto-grind-congruence
I termini sono $a, f(a), f^2(a), f^3(a), f^4(a), f^5(a)$, ciascuno nella propria classe all'inizio.

1. L'ipotesi $f^3(a) = a$ fonde $\{a, f^3(a)\}$.
2. Congruenza: $f^3(a)$ e $a$ stanno in una classe, quindi anche $f^4(a)$ e $f(a)$: $\{f(a), f^4(a)\}$.
3. Congruenza: $f^4(a)$ e $f(a)$ stanno in una classe, quindi anche $f^5(a)$ e $f^2(a)$: $\{f^2(a), f^5(a)\}$.
4. L'ipotesi $f^5(a) = a$ fonde $\{a, f^2(a), f^3(a), f^5(a)\}$.
5. Congruenza: $f^2(a)$ e $a$ stanno in una classe, quindi anche $f^3(a)$ e $f(a)$. Ora tutti e sei i termini stanno in un'unica classe, quindi $f(a) = a$.

Correttezza: dimostriamo per induzione sui passi che due termini qualsiasi della stessa classe sono uguali per le ipotesi e le quattro regole. All'inizio ogni classe ha un solo termine, e $t = t$ vale per riflessività. Una fusione per un'ipotesi $s = t$ unisce la classe di $s$ e la classe di $t$. Per $u$ nella prima e $v$ nella seconda, $u = s$ e $t = v$ valgono per induzione, e $u = v$ segue per transitività. Una fusione per congruenza unisce le classi di $f(s)$ e $f(t)$, dove $s = t$ vale per induzione; la congruenza dà $f(s) = f(t)$, e il resto è come prima. La simmetria dà le equazioni nell'altro verso.
:::
