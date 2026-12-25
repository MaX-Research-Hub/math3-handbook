---
title: Soluzioni
source: content/F4-formal-mathematics/05-mathlib-layout/solutions.md
source_hash: "d3508a68"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:mlib-what
1. Lean genera da sé dichiarazioni per molti comandi, come le definizioni ausiliarie di un `match` e le equazioni di una definizione ricorsiva. Nessuna persona le ha scritte e contarle farebbe sembrare la libreria più grande di quanto è.
2. Una definizione è utile solo insieme ai fatti su di essa. Ogni nuova nozione porta con sé molti piccoli lemmi: come si comporta con l'addizione, con l'ordine, con ogni applicazione e in ogni caso particolare.
3. Altre modifiche vengono integrate mentre una pull request è in attesa, e due modifiche che da sole si compilano possono rompere la libreria quando stanno insieme. Bors compila sopra il ramo `master` corrente, quindi il ramo `master` compila sempre.
:::

::: answer chk:mlib-folders
1. Le funzioni continue sono in `Topology`, le derivate in `Analysis` (in `Analysis/Calculus`) e i numeri primi in `Data/Nat/Prime`, con la teoria più profonda in `NumberTheory`.
2. Lean segnala l'errore `Unknown constant` quando elabora il comando, quindi il `#eval` non viene mai eseguito: il doppio apice inverso verifica il nome in quel momento. Il nome `nat.prime` appartiene a mathlib3; Mathlib 4 scrive `Nat.Prime`.
3. Il determinante richiede somme sulle permutazioni e i fatti a esse relativi. `Data/Matrix` contiene i dati di base così che molti file possano importarlo a basso costo, e la teoria delle permutazioni lo renderebbe costoso.
:::

::: answer chk:mlib-imports
1. `Mathlib.Logic.Basic` mantiene profondità 0 e `Mathlib.Order.Basic` mantiene profondità 1. `Mathlib.Algebra.Group` ora importa un file di profondità 1, quindi la sua profondità è 2, e `Mathlib.Algebra.Order` importa file di profondità 1 e 2, quindi la sua profondità è 3.
2. La profondità di ciascuno sarebbe una in più della profondità dell'altro, almeno, quindi sarebbe maggiore di sé stesso. Nessun numero ha questa proprietà. Il programma si interrompe con l'errore `import cycle through ...` e Lean rifiuta il secondo import.
3. Il file stesso soltanto. Nessun file si trova sopra di esso nel grafo, quindi nessun altro file dipende da esso.
:::

::: answer chk:mlib-namespaces
1. Significa `F4.double`. Fuori dal namespace si scrive `F4.double`, oppure `double` dopo `open F4`.
2. `Function.Injective.comp hf hg`, poiché il tipo di `hf` ha testa `Function.Injective`. Il teorema afferma che `f ∘ g` è iniettiva quando `f` e `g` lo sono.
3. Il tipo di `h` è `LT.lt a b`, quindi Lean cerca `LT.lt.trans`, che è un alias di `lt_trans`. Chi scrive deve sapere soltanto che `h` è una disuguaglianza stretta.
:::

::: answer chk:mlib-naming
1. `mul_comm`, e `add_nonneg`. Entrambi esistono in Mathlib con questi enunciati.
2. `m < n.succ ↔ m ≤ n`: il membro sinistro ha `lt` e `succ` in quest'ordine, e segue `iff`.
3. `a / a = 1`. Richiede `a ≠ 0`, poiché `0 / 0 = 0` in Lean. La risposta di `#check div_self` mostra l'ipotesi `(h : a ≠ 0)`.
:::

::: answer chk:mlib-style
1. Un avviso lascia procedere la compilazione, quindi gli errori si accumulerebbero. Come errore, un problema blocca la compilazione nella CI, e la pull request non può essere integrata finché l'autore non lo corregge o non contrassegna la dichiarazione con `@[nolint ...]` e una ragione.
2. `simp` riscrive `x * 1` in `x` tramite `mul_one` prima, quindi il membro sinistro non si presenta mai quando `simp` lo cerca. La regola dovrebbe essere enunciata per `x`.
3. Una rimozione romperebbe immediatamente ogni progetto che usa il nome. L'alias dà a ogni progetto il tempo di migrare, e l'avviso ne indica il nuovo nome.
:::

## Soluzioni

::: solution exr:mlib-guess-ten
```lean
#check add_comm
#check mul_assoc
#check add_zero
#check mul_zero
#check sub_self
#check lt_trans
#check le_antisymm
#check abs_nonneg
#check add_pos
#check lt_irrefl

example (a b : ℝ) (ha : 0 < a) (hb : 0 < b) : 0 < a + b := add_pos ha hb
```

Tutti e dieci i nomi esistono. Due di essi riservano una sorpresa. `mul_assoc` enuncia `a * b * c = a * (b * c)`: Lean legge `a * b * c` come `(a * b) * c`, quindi il teorema passa dal raggruppamento a sinistra a quello a destra, nel senso opposto rispetto al fatto dato. E `add_pos` al pin ha un enunciato più generale, `b < c → 0 < a → b < c + a`. Il fatto dato è il suo caso $b = 0$, e `add_pos ha hb` lo dimostra, poiché Lean trova questo caso per unificazione.
:::

::: solution exr:mlib-find-files
```lean
open Lean in
/-- The module that declares the constant `n`. -/
def F4.moduleOf (n : Name) : CoreM Name := do
  let env ← getEnv
  let some i := env.getModuleIdxFor? n | throwError "{n} is not imported"
  return env.header.moduleNames[i.toNat]!

#eval F4.moduleOf ``Finset.card
#eval F4.moduleOf ``Real.sqrt
#eval F4.moduleOf ``Matrix.det
#eval F4.moduleOf ``Nat.gcd
#eval F4.moduleOf ``ZMod
```

```text
`Mathlib.Data.Finset.Card
`Mathlib.Analysis.Real.Sqrt
`Mathlib.LinearAlgebra.Matrix.Determinant.Basic
`Init.Data.Nat.Gcd
`Mathlib.Data.ZMod.Defs
```

La radice quadrata si trova in `Analysis`, poiché Mathlib la definisce a partire dall'ordine e dalla completezza dei numeri reali, con gli strumenti dell'analisi. `Nat.gcd` è in Lean stesso, in `Init`, poiché serve a Lean per la propria aritmetica.
:::

::: solution exr:mlib-read-header
(a) `Mathlib.Algebra.Order.Ring.Lemmas`, `Mathlib.Data.Nat.Prime.Defs` e `Mathlib.Tactic.NormNum`, insieme a tutti i file che questi importano.

(b) `B` può usare le dichiarazioni pubbliche del file stesso e quelle dei due file che importa con `public import`. L'import semplice di `Mathlib.Tactic.NormNum` serve solo questo file, quindi `B` deve importarlo esso stesso per usarlo.

(c) Uno in più della massima profondità tra i suoi import: $55 + 1 = 56$.
:::

::: solution exr:mlib-dot-read
```lean
section

variable (a b c : ℝ) (h : a ≤ b) (h' : b ≤ c) (p : ℕ) (hp : p.Prime)

#check h.trans h'
#check h.antisymm
#check hp.two_le
#check hp.pos
#check p.succ

end
```

```text
LE.le.trans h h' : a ≤ c
LE.le.antisymm h : b ≤ a → a = b
Nat.Prime.two_le hp : 2 ≤ p
Nat.Prime.pos hp : 0 < p
p.succ : ℕ
```

`h.trans h'` è `LE.le.trans h h'`, una dimostrazione di `a ≤ c`. `h.antisymm` è `LE.le.antisymm h`, che attende ancora una dimostrazione di `b ≤ a` e poi dà `a = b`. `hp.two_le` e `hp.pos` sono `Nat.Prime.two_le hp` e `Nat.Prime.pos hp`. `p.succ` è il numero `Nat.succ p`, che Lean stampa come `p.succ`.
:::

::: solution exr:mlib-names-to-statements
`mul_self_nonneg a : 0 ≤ a * a`. `Nat.lt_succ_iff : m < n.succ ↔ m ≤ n`. `neg_add_cancel a : -a + a = 0`. `abs_sub_comm a b : |a - b| = |b - a|`. `Nat.le_of_lt_succ : m < n.succ → m ≤ n`. Ciascuno corrisponde alla risposta di `#check`, nella Sezione 5.5 o qui sotto:

```lean
#check abs_sub_comm
#check Nat.le_of_lt_succ
```

```text
abs_sub_comm.{u_1} {α : Type u_1} [Lattice α] [AddGroup α] (a b : α) : |a - b| = |b - a|
Nat.le_of_lt_succ {m n : ℕ} : m < n.succ → m ≤ n
```
:::

::: solution exr:mlib-import-chain
Una catena ha sette passaggi:

```text
Mathlib.LinearAlgebra.Dimension.Finrank
→ Mathlib.LinearAlgebra.Dimension.Basic
→ Mathlib.Data.Set.Card
→ Mathlib.SetTheory.Cardinal.Finite
→ Mathlib.Data.ZMod.Defs
→ Mathlib.Data.Nat.ModEq
→ Mathlib.Data.Int.GCD
→ Mathlib.Order.Basic
```

Nessuna catena è più corta: una ricerca nel grafo degli import a partire dal primo file dà sette come numero minimo di passaggi. Le profondità danno un limite più debole. `Dimension.Finrank` ha profondità 69 e `Order.Basic` ha profondità 20. Ogni passaggio abbassa la profondità di almeno uno (la @prop:mlib-depth), ma un passaggio può abbassarla di più, quindi le profondità da sole ammettono una catena di un passaggio. Esse danno un limite superiore alla lunghezza della catena più lunga: 49 passaggi.
:::

::: solution exr:mlib-namespace-file
```lean
namespace F4.Seq

/-- The sum of the first n odd numbers. -/
def oddSum : ℕ → ℕ
  | 0 => 0
  | n + 1 => oddSum n + (2 * n + 1)

theorem oddSum_eq_sq (n : ℕ) : oddSum n = n ^ 2 := by
  induction n with
  | zero => rfl
  | succ n ih =>
    rw [oddSum, ih]
    ring

end F4.Seq

example : F4.Seq.oddSum 10 = 100 := F4.Seq.oddSum_eq_sq 10

open F4.Seq in
example : oddSum 7 = 49 := oddSum_eq_sq 7
```
:::

::: solution exr:mlib-section-variables
```lean
section

variable {α : Type*} [LinearOrder α] (a b c : α)

theorem F4.min_le_left' : min a b ≤ a := min_le_left a b

theorem F4.min_comm' : min a b = min b a := min_comm a b

theorem F4.max_le_iff' : max a b ≤ c ↔ a ≤ c ∧ b ≤ c := max_le_iff

end

#check F4.min_le_left'
#check F4.min_comm'
#check F4.max_le_iff'
```

```text
F4.min_le_left'.{u_1} {α : Type u_1} [LinearOrder α] (a b : α) : min a b ≤ a
F4.min_comm'.{u_1} {α : Type u_1} [LinearOrder α] (a b : α) : min a b = min b a
F4.max_le_iff'.{u_1} {α : Type u_1} [LinearOrder α] (a b c : α) : max a b ≤ c ↔ a ≤ c ∧ b ≤ c
```

I primi due teoremi prendono `α`, l'istanza, `a` e `b`, non `c`, poiché i loro enunciati non lo usano. Il terzo prende tutti e tre.
:::

::: solution exr:mlib-lint-repair
Ci sono quattro difetti. La definizione `sq` non ha docstring, e `sq_pos` ha l'argomento inutilizzato `m`. La regola di simp `sq_add_zero` ha membro sinistro `sq (n + 0)`, che `simp` riscrive in `sq n` tramite `add_zero` prima. E `sq_le` ha l'ipotesi inutilizzata `h`, poiché `n ≤ n * n` vale per ogni numero naturale, $0$ incluso. Il file corretto segue; il resoconto di `#lint` conta tutte le dichiarazioni del file di queste soluzioni.

```lean
namespace F4

/-- The square of a natural number. -/
def sq (n : ℕ) : ℕ := n * n

theorem sq_pos (n : ℕ) (h : 0 < n) : 0 < sq n := by
  unfold sq
  exact Nat.mul_pos h h

@[simp] theorem sq_eq (n : ℕ) : sq n = n * n := rfl

theorem sq_le (n : ℕ) : n ≤ sq n := Nat.le_mul_self n

end F4

#lint only docBlame unusedArguments simpNF
```

```text
-- Found 0 errors in 10 declarations (plus 8 automatically generated ones) in the current file with 3 linters


-- All linting checks passed!
```
:::

::: solution exr:mlib-folder-count
`NumberTheory` ha 254 file e 79 557 righe al pin. Per contare i teoremi, aggiungi un campo `Theorems` a `File`, impostalo in `Read` al numero di righe che iniziano con `theorem ` o `lemma `, e sommalo in `Folders`. Tra le cartelle con almeno 40 file, il maggior numero di righe di teoremi per mille righe è in `SetTheory` (126), `Basic` (113), `Data` (111), `Order` (103) e `Logic` (95). Queste cartelle contengono molti lemmi brevi su oggetti di base. Il minor numero è in `Tactic` (16) e `CategoryTheory` (45), i cui file contengono programmi e costruzioni lunghe.

Una riga che inizia con `theorem` non è un teorema in tutti i casi. Un teorema può iniziare con `protected theorem`, `private theorem` o `@[simp] theorem` sulla stessa riga, e queste righe non vengono contate. L'attributo `to_additive` genera un secondo teorema da una sola riga. E una riga dentro un commento può iniziare con la parola.
:::

::: solution exr:mlib-rename
`positive_product` è `mul_pos`; `SquareNonneg` è `mul_self_nonneg`, in `snake_case` e con le parole per `a * a`; `le_from_lt` è `le_of_lt`; `prime_ge_2` è `Nat.Prime.two_le`, con `le` al posto di `ge` e nel namespace della sua ipotesi. Tutti e quattro esistono. Per `two_times`, il membro sinistro è `n + n`, quindi un nome inizierebbe con `add_self`. Mathlib non ha questa forma: enuncia `two_mul : 2 * n = n + n`, e una dimostrazione usa `(two_mul n).symm` o riscrive con `← two_mul`.
:::

::: solution exr:mlib-reverse-closure
Inverti ogni arco: costruisci un'applicazione da ogni file ai file che lo importano. Quindi una ricerca in ampiezza da $b$ sugli archi invertiti visita ogni file che importa $b$ direttamente o attraverso altri, e il conteggio è il numero di file visitati, $b$ escluso. Su `tiny`, i conteggi sono 3 per `Mathlib.Logic.Basic`, 1 per `Mathlib.Order.Basic` e `Mathlib.Algebra.Group`, e 0 per `Mathlib.Algebra.Order`. Al pin la ricerca dà 7933 e 1673, come nel testo.

Una modifica a un file fa ricompilare ogni file sopra di esso, quindi il costo della modifica cresce con il conteggio. La profondità di un file misura la catena sotto di esso, che deve essere compilata prima di esso, e quel lavoro non viene rifatto quando il file cambia. Il file `Order.Basic` ha profondità 20 e un conteggio di 7933; il file più profondo, a profondità 178, ha un conteggio di 0.
:::

::: solution exr:mlib-depth-proof
(a) Parti da un vertice qualsiasi e segui gli archi in uscita finché puoi. Poiché il grafo non ha cicli, nessun vertice compare due volte, quindi il cammino termina dopo meno passaggi del numero di vertici, in un vertice senza archi in uscita.

(b) Per induzione sul numero di vertici. Metti prima un vertice $v$ senza archi in uscita, dalla (a). Il grafo senza $v$ non ha cicli, quindi per induzione i suoi vertici hanno una lista di questo tipo; mettila dopo $v$. Ogni arco del grafo completo oppure è nel grafo più piccolo, dove va da un vertice successivo a uno precedente, oppure arriva a $v$, che viene prima; nessun arco parte da $v$.

(c) Elenca i vertici per profondità crescente, in qualsiasi ordine a parità di profondità. Per la @prop:mlib-depth, un arco $a \to b$ ha $\operatorname{depth}(a) > \operatorname{depth}(b)$, quindi $a$ viene dopo $b$. Compila i file in questo ordine: ogni file viene dopo tutti i file che importa.
:::

::: solution exr:mlib-one-library
Due ragioni per un'unica libreria. Primo, le parti si adattano: un teorema sui gruppi è enunciato con le stesse definizioni del teorema sugli anelli che lo usa, quindi non serve alcuna traduzione tra progetti. L'articolo del 2020 dice che gli autori «hanno integrato i loro progetti tra loro e con mathlib stessa» [@mathlib2020]. Secondo, una modifica a una definizione di base viene fatta una sola volta, in una pull request, e la CI mostra immediatamente ogni file che si rompe, quindi l'intera libreria si muove insieme.

Due costi. Primo, la compilazione: 7933 file dipendono da `Order.Basic`, e una modifica lì ricompila quasi tutta la libreria, quindi le modifiche ai file di basso livello richiedono cura e revisione. Secondo, la revisione: circa 1500 pull request sono aperte nello stesso momento, e ciascuna attende un revisore della propria area. Un progetto separato non attenderebbe nessuno. Le catene lunghe del grafo degli import, con una profondità media di 77,7, mostrano che le aree dipendono l'una dall'altra. Questo è il vantaggio e il costo di un'unica libreria.
:::

::: solution exr:mlib-port
Un file può essere portato solo dopo i file che importa, poiché il file tradotto deve compilarsi con essi. Quindi il trasferimento a Lean 4 è salito attraverso il grafo degli import, dalla profondità 0, e in ogni momento i file che potevano essere portati erano quelli i cui import erano tutti completati. La profondità limita la velocità con cui questo può avvenire. Un file a profondità $d$ attende una catena di $d$ file sotto di esso, quindi la catena più lunga stabilisce un limite inferiore al tempo, qualunque sia il numero di persone. Molte persone avrebbero potuto lavorare insieme nella parte centrale e ampia della @fig:mlib-import-depth, e i file di grande profondità attendevano le loro catene.

Lean 4 ha portato nuove convenzioni sui nomi. In mathlib3 tutti i nomi erano in `snake_case`: i numeri primi erano `nat.prime`, e il teorema era `nat.prime.two_le`. In Mathlib 4 i tipi e le proposizioni sono in `UpperCamelCase` e i namespace li seguono, quindi i nomi sono `Nat.Prime` e `Nat.Prime.two_le`.
:::
