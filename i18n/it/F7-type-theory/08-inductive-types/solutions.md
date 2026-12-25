---
title: Soluzioni
source: content/F7-type-theory/08-inductive-types/solutions.md
source_hash: "e87317f0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:indt-recursor
1. Tre premesse secondarie, una per ciascun costruttore. Il caso per `succ` ha un'ipotesi `motive o`, e il caso per `lim` ha un'ipotesi `(a : Nat) → motive (f a)`, un valore del motivo per ogni ramo.
2. `Nat.rec z s (Nat.succ n) ⟶ s n (Nat.rec z s n)`.
:::

::: answer chk:indt-w
1. Le etichette `Option α`, senza rami per `none` e con un ramo per `some a`: $B\,\mathrm{none} = \mathrm{Empty}$ e $B\,(\mathrm{some}\,a) = \mathrm{Unit}$.
2. L'albero $\mathrm{sup}\,\mathrm{zero}\,e$, una foglia con etichetta `zero`.
:::

## Esercizi

::: solution exr:indt-bool-rec
`Bool` ha i costruttori `false` e `true`, senza argomenti, quindi ogni premessa secondaria è il motivo applicato al costruttore:
```text
Bool.rec : {motive : Bool → Sort u} → motive Bool.false → motive Bool.true → (t : Bool) → motive t
  Bool.rec x y Bool.false ⟶ x
  Bool.rec x y Bool.true ⟶ y
```
Con il motivo `fun _ => A`, il tipo è `A → A → Bool → A`, e le regole ι sono le regole del condizionale: `Bool.rec x y b` è `if b then y else x`. Nota l'ordine: `false` viene prima nella dichiarazione di Lean.
:::

::: solution exr:indt-iota-tree
La regola ι di `node` dà
$$ \mathrm{Tree.rec}\,z\,s\,t \to_\iota s\,\mathrm{leaf}\,7\,\mathrm{leaf}\,(\mathrm{Tree.rec}\,z\,s\,\mathrm{leaf})\,(\mathrm{Tree.rec}\,z\,s\,\mathrm{leaf}), $$
e altri due passi con la regola di `leaf` danno $s\,\mathrm{leaf}\,7\,\mathrm{leaf}\,z\,z$. Ci sono tre passi, e $t$ ha tre costruttori di `Tree`, uno `node` e due `leaf`, come dice la @prop:indt-iota. Il numero 7 non è un costruttore di `Tree`.
:::

::: solution exr:indt-which-positive
1. Strettamente positivo: `T` è il risultato del tipo di argomento, e il tipo del legatore `Nat` non contiene `T`.
2. Non strettamente positivo: `T` sta a sinistra della freccia in `T → Nat`.
3. Non strettamente positivo: `T` è nel tipo del legatore `Nat → T`. La sua posizione è positiva, a sinistra di due frecce, ma la @def:indt-positive richiede che nessun legatore contenga `T`.
4. Strettamente positivo: `Nat` e `Fin n` non contengono `T`, e il terzo argomento è `T`.
5. Non strettamente positivo secondo la @def:indt-positive: `T` è dentro un argomento di `Prod`. Lean accetta la dichiarazione come tipo annidato, poiché `Prod` usa i suoi argomenti in modo strettamente positivo (Capitolo 9).

Il programma dà gli stessi risultati: per 2 e 3 stampa `T occurs to the left of an arrow`, cioè $T$ compare a sinistra di una freccia, mentre per 5 stampa `T occurs inside an argument of Prod, in Prod T T`.
:::

::: solution exr:indt-cases-on
Basta ignorare l'ipotesi: `casesOn n z s = Nat.rec (motive := motive) z (fun k _ => s k) n`. Allora `casesOn 0 z s` compie un passo ι fino a `z`, e `casesOn (k + 1) z s` compie un passo ι fino a `(fun k _ => s k) k (Nat.rec z (fun k _ => s k) k)` e due passi β fino a `s k`. Il predecessore è `casesOn (motive := fun _ => Nat) n 0 (fun k => k)`. Il passo ι crea comunque la chiamata del ricursore su `k`, ma nessuno la usa, quindi una strategia pigra non la calcola mai.
:::

::: solution exr:indt-add-mul
Prendi
$$ \begin{gathered} \mathit{add} = \lambda m{:}\mathbb{N}.\lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,m\,(\lambda k{:}\mathbb{N}.\lambda r{:}\mathbb{N}.S\,r)\,n, \\ \mathit{mul} = \lambda m{:}\mathbb{N}.\lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,0\,(\lambda k{:}\mathbb{N}.\lambda r{:}\mathbb{N}.\mathit{add}\,r\,m)\,n. \end{gathered} $$
Per $\mathit{add}\,\underline{m}\,\underline{n}$ il valutatore compie due passi β fino a $R\,\underline{m}\,g\,\underline{n}$. Ogni $S$ di $\underline{n}$ dà un passo ι e due passi β per $g\,k\,r$, e l'ultimo $0$ dà un passo ι: $2n + 2$ passi β e $n + 1$ passi ι.

Per $\mathit{mul}\,\underline{m}\,\underline{n}$, dopo i primi due passi β, ogni $S$ di $\underline{n}$ dà un passo ι, due passi β per il caso, e poi $\mathit{add}\,r\,\underline{m}$ dove $r$ è un termine con il ricursore. Quella addizione richiede due passi β, $m$ passi ι con due passi β ciascuno, e un passo ι in $0$ che restituisce $r$. L'ultimo $0$ di $\underline{n}$ dà un passo ι. Quindi ci sono $2 + n(2m + 4)$ passi β e $n(m + 2) + 1$ passi ι. `ExampleNormalize_counts` stampa

```text
add 2 3  : N = 5     8 β   4 ι
add 3 2  : N = 5     6 β   3 ι
mul 2 3  : N = 6    26 β  13 ι
mul 3 2  : N = 6    22 β  11 ι
```

come dicono le formule. I passi di $\mathit{mul}$ crescono con $m n$, poiché ogni passo della ricorsione esterna esegue $\mathit{add}$ su $\underline{m}$.
:::

::: solution exr:indt-tree-rec
Il motivo di `size` e `mirror` non dipende dall'albero. La dimostrazione usa il motivo `fun t => size (mirror t) = size t`, e il suo caso per `node` riceve le due ipotesi di induzione:

```lean
noncomputable def Tree.size {α : Type} (t : Tree α) : Nat :=
  Tree.rec (motive := fun _ => Nat) 0 (fun _ _ _ sl sr => sl + sr + 1) t
noncomputable def Tree.mirror {α : Type} (t : Tree α) : Tree α :=
  Tree.rec (motive := fun _ => Tree α) Tree.leaf (fun _ a _ ml mr => Tree.node mr a ml) t
theorem size_mirror {α : Type} (t : Tree α) : Tree.size (Tree.mirror t) = Tree.size t :=
  Tree.rec (motive := fun t => Tree.size (Tree.mirror t) = Tree.size t) rfl
    (fun l _ r hl hr => by
      show Tree.size (Tree.mirror r) + Tree.size (Tree.mirror l) + 1 = Tree.size l + Tree.size r + 1
      rw [hl, hr]; omega) t
```

Per `leaf` entrambi i membri si riducono a `0` con passi ι, quindi `rfl` dimostra il caso. Per `node l a r`, i passi ι trasformano l'obiettivo in quello dopo `show`, e le ipotesi `hl` e `hr` insieme alla commutatività dell'addizione lo chiudono.
:::

::: solution exr:indt-nat-w-bool
1. Sia $e : \mathrm{Empty} \to N$ la funzione dal tipo vuoto, $\mathrm{zero} = \mathrm{sup}\,\mathrm{false}\,e$ e $\mathrm{succ}\,w = \mathrm{sup}\,\mathrm{true}\,(\lambda \_.\,w)$. Il caso $s : (a : \mathrm{Bool}) \to (B\,a \to N) \to (B\,a \to N) \to N$ di $\mathit{dbl} = \mathrm{W.rec}\,s$ è un'analisi per casi sull'etichetta, $s\,\mathrm{false}\,f\,h = \mathrm{zero}$ e $s\,\mathrm{true}\,f\,h = \mathrm{succ}\,(\mathrm{succ}\,(h\,()))$, cioè `Bool.rec` con motivo $\lambda a.\,(B\,a \to N) \to (B\,a \to N) \to N$. Allora $\mathit{dbl}\,(\mathrm{succ}\,w) \to_\iota s\,\mathrm{true}\,(\lambda \_.\,w)\,(\lambda b.\,\mathit{dbl}\,w)$, che si riduce a $\mathrm{succ}\,(\mathrm{succ}\,(\mathit{dbl}\,w))$, e $\mathit{dbl}\,\mathrm{zero}$ si riduce a $\mathrm{zero}$.
2. $\mathit{dbl}\,(\mathrm{succ}\,\mathrm{zero})$ si riduce a $\mathrm{succ}\,(\mathrm{succ}\,(\mathit{dbl}\,\mathrm{zero}))$ con un passo ι di $\mathrm{W}$, uno di `Bool` e passi β, e poi a $\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero})$ con un altro passo di ciascun tipo.
3. $\mathit{dbl}\,(\mathrm{sup}\,\mathrm{false}\,f) \to_\iota s\,\mathrm{false}\,f\,(\dots) \to \mathrm{zero}$ per ogni $f$, poiché il caso di `false` non guarda $f$. Ma $\mathrm{sup}\,\mathrm{false}\,f = \mathrm{sup}\,\mathrm{false}\,e$ richiede $f = e$, e due funzioni da `Empty` sono uguali solo per l'estensionalità funzionale, come nella dimostrazione della @prop:indt-nat-w. Per una variabile $f$, i termini $\mathrm{sup}\,\mathrm{false}\,f$ e $\mathrm{sup}\,\mathrm{false}\,e$ sono forme normali distinte, quindi non sono uguali per definizione. Quindi $\mathit{dbl}$ non riesce a distinguere gli alberi, ma la loro uguaglianza richiede una dimostrazione, e a darla è l'estensionalità funzionale.
:::

::: solution exr:indt-ev
1. Il motivo prende l'indice:
```text
Ev.rec : {motive : (a : Nat) → Ev a → Prop} → motive 0 Ev.zero → ((n : Nat) → (h : Ev n) → motive n h → motive (n + 2) (Ev.add_two n h)) → {a : Nat} → (t : Ev a) → motive a t
```
2 e 3. Per il primo, il caso per `add_two` trasforma $n = k + k$ in $n + 2 = (k + 1) + (k + 1)$. Per il secondo, il motivo `fun n _ => n ≠ 1 ∧ n ≠ 3` vale per 0, e da $n \ne 1$ segue $n + 2 \ne 3$:

```lean
theorem Ev.half {n : Nat} (h : Ev n) : ∃ k, n = k + k :=
  Ev.rec (motive := fun n _ => ∃ k, n = k + k) ⟨0, rfl⟩
    (fun n _ ⟨k, hk⟩ => ⟨k + 1, by omega⟩) h
theorem not_ev_three : ¬ Ev 3 := fun h =>
  (Ev.rec (motive := fun n _ => n ≠ 1 ∧ n ≠ 3) ⟨by decide, by decide⟩
    (fun n _ ⟨h1, _⟩ => ⟨by omega, by omega⟩) h).2 rfl
```

Il motivo `fun n _ => n ≠ 3` da solo non funziona: il caso per `add_two 1 h` richiederebbe $1 \ne 3 \to 3 \ne 3$.
:::

::: solution exr:indt-sigma
Con il motivo $\lambda \_.\,\alpha$, sia $\mathrm{fst} = \lambda s.\,\mathrm{Sigma.rec}\,(\lambda a\,b.\,a)\,s$. Con il motivo $\lambda s.\,\beta\,(\mathrm{fst}\,s)$, sia $\mathrm{snd} = \lambda s.\,\mathrm{Sigma.rec}\,(\lambda a\,b.\,b)\,s$. Il ricursore richiede un caso di tipo $(a : \alpha) \to (b : \beta\,a) \to \beta\,(\mathrm{fst}\,(\mathrm{mk}\,a\,b))$. Il caso $\lambda a\,b.\,b$ ha tipo $(a : \alpha) \to \beta\,a \to \beta\,a$, e i due coincidono solo perché $\mathrm{fst}\,(\mathrm{mk}\,a\,b) \to_\iota a$, come nella dimostrazione della @prop:indt-projection con $m = 2$. In Lean:

```lean
noncomputable def fst' {α : Type} {β : α → Type} (s : Sigma β) : α :=
  Sigma.rec (motive := fun _ => α) (fun a _ => a) s
noncomputable def snd' {α : Type} {β : α → Type} (s : Sigma β) : β (fst' s) :=
  Sigma.rec (motive := fun s => β (fst' s)) (fun _ b => b) s
```
:::

::: solution exr:indt-acc-nat
Per 0 non esiste $m < 0$. Per $n + 1$, sia $m < n + 1$. Per mostrare `Acc (· < ·) m`, applica `Acc.intro` e prendi $k < m$; allora $k < n$, e l'ipotesi in $n$ dà `Acc (· < ·) k`. Il motivo in $n + 1$ dà l'affermazione in $n$:

```lean
theorem acc_lt (n : Nat) : Acc (· < ·) n :=
  Nat.rec (motive := fun n => ∀ m, m < n → Acc (· < ·) m)
    (fun m h => absurd h (Nat.not_lt_zero m))
    (fun n ih m h => Acc.intro m fun k hk => ih k (by omega)) (n + 1) n (Nat.lt_succ_self n)
```

Il motivo `fun n => Acc (· < ·) n` da solo non funziona: il caso in $n + 1$ richiede `Acc` per ogni $k < n + 1$, e l'ipotesi lo dà solo in $n$.
:::

::: solution exr:indt-compute
`indt -all` accetta dodici dichiarazioni e rifiuta `D`, `Bad`, `P` e `Rose`, con i messaggi della @sec:indt-positivity. Dichiara `Tree`, `Ord`, `Vec`, `Fin` e `Point` in un namespace proprio, poiché Lean e Mathlib usano già i nomi `Tree`, `Ord` e `Fin` per altro. Poi, per questi e per `Nat`, `Bool` e `List`, con `set_option pp.fieldNotation false`, Lean stampa gli stessi tipi salvo questi dettagli di notazione:

1. Con Mathlib aperto, Lean scrive `ℕ` per `Nat`. Chiama i livelli di universo `u_1` e `u_2`. Il suo `List` prende `α : Type u_2`, poiché il `List` di base è definito in ogni universo.
2. Lean stampa i costruttori nella loro notazione: `false`, `true`, `[]`, `head :: tail` e `{ x := x, y := y }` per `Point.mk x y`. Raggruppa i legatori dello stesso tipo, come `(x y : ℕ)`.
3. Il motivo di `Empty.rec` è esplicito, poiché nessun caso lo fissa.
4. Per `Ev` e `Acc`, i cui tipi stanno in `Prop`, Lean scrive i tipi Π con `∀` e nasconde le dimostrazioni nel risultato come `⋯`.
5. Il motivo di `Acc.rec` di Lean ha valori in `Sort u_1`, non in `Prop`: `Acc` si può eliminare in ogni sort, una regola che il Capitolo 10 spiega. L'`Acc` di Lean prende anche `α : Sort u_2`, e scrive `Acc r y` dove il programma scrive `Acc α r y`.
6. Il `WType.rec` di Lean ha la stessa forma di `W.rec`, con `WType.mk` al posto di `W.mk`.

Nessuna di queste differenze è una differenza nelle regole.
:::

::: solution exr:indt-lean-wtype
Il caso di `WType.elim` riceve un'etichetta e i valori dei rami, come una coppia dipendente:

```lean
def TreeB (α : Type) : Option α → Type
  | none => Empty
  | some _ => Bool
abbrev WTree (α : Type) := WType (TreeB α)
def WTree.leaf {α : Type} : WTree α := ⟨none, Empty.elim⟩
def WTree.node {α : Type} (l : WTree α) (a : α) (r : WTree α) : WTree α :=
  ⟨some a, fun b : Bool => cond b r l⟩

def WTree.size {α : Type} : WTree α → Nat :=
  WType.elim Nat fun
    | ⟨none, _⟩ => 0
    | ⟨some _, f⟩ => f false + f true + 1
theorem WTree.size_node {α : Type} (l : WTree α) (a : α) (r : WTree α) :
    WTree.size (WTree.node l a r) = WTree.size l + WTree.size r + 1 := rfl
example : WTree.size (WTree.node WTree.leaf 5 (WTree.node WTree.leaf 6 WTree.leaf)) = 2 := rfl

#check @WType.equivSigma  -- {α : Type u_1} → (β : α → Type u_2) → WType β ≃ (a : α) × (β a → WType β)
example {α : Type} {β : α → Type} (a : α) (f : β a → WType β) :
    (WType.equivSigma β).symm ⟨a, f⟩ = WType.mk a f := rfl
```

L'equazione per `node` vale con `rfl`, poiché `WType.elim` è definito per ricorsione strutturale e i passi ι riducono entrambi i lati. L'equivalenza va da un albero alla sua etichetta e ai suoi rami, e torna indietro con `WType.mk`; entrambe le direzioni sono passi ι, quindi `rfl` dimostra che l'inversa è `WType.mk`.
:::

::: solution exr:indt-family-rec-type
Per una famiglia, un costruttore ha tipo $c : (\vec{a} : \vec{A}) \to T\,\vec{p}\,\vec{e}$, e un argomento ricorsivo ha tipo $A_l = (\vec{y} : \vec{B}) \to T\,\vec{p}\,\vec{\imath}_l$. La sua premessa secondaria è
$$ M_c = (\vec{a} : \vec{A}) \to H_{l_1} \to \cdots \to H_{l_q} \to \mathrm{motive}\,\vec{e}\,(c\,\vec{a}), \qquad H_l = (\vec{y} : \vec{B}) \to \mathrm{motive}\,\vec{\imath}_l\,(a_l\,\vec{y}), $$
e il ricursore termina con $\{\vec{\imath}\} \to (t : T\,\vec{p}\,\vec{\imath}) \to \mathrm{motive}\,\vec{\imath}\,t$. La regola ι è $T.\mathrm{rec}\,\vec{f}\,\{\vec{e}\}\,(c_j\,\vec{a}) \to f_j\,\vec{a}\,\vec{h}$, con $h_l = \lambda \vec{y}.\,T.\mathrm{rec}\,\vec{f}\,\{\vec{\imath}_l\}\,(a_l\,\vec{y})$.

Se il lato sinistro ha un tipo, allora $c_j\,\vec{a} : T\,\vec{p}\,\vec{e}$, quindi gli indici impliciti sono $\vec{e}$, e il lato sinistro ha tipo $\mathrm{motive}\,\vec{e}\,(c_j\,\vec{a})$. A destra, $f_j\,\vec{a}$ ha tipo $H_{l_1} \to \cdots \to \mathrm{motive}\,\vec{e}\,(c_j\,\vec{a})$. Sotto $\vec{y} : \vec{B}$, il termine $a_l\,\vec{y}$ ha tipo $T\,\vec{p}\,\vec{\imath}_l$, quindi il ricursore si applica con gli indici $\vec{\imath}_l$, e $h_l : H_l$. La dimostrazione è quella del @thm:indt-recursor-type con gli indici in più.

Per `Vec`, il passo è `Vec.rec nil cons {n + 1} (Vec.cons a v) ⟶ cons a v (Vec.rec nil cons {n} v)`, con `v : Vec α n`. Il lato sinistro ha tipo `motive (n + 1) (Vec.cons a v)`. A destra, `cons : (a : α) → {n : Nat} → (v : Vec α n) → motive n v → motive (n + 1) (Vec.cons a v)` riceve `a`, `v` e l'ipotesi `Vec.rec nil cons v : motive n v`, quindi il lato destro ha lo stesso tipo.
:::

::: solution exr:indt-negative-bool
Sia $d = \lambda e.\,\mathrm{not}\,(\mathrm{unmk}\,e\,e) : E \to \mathrm{Bool}$ e $b = d\,(\mathrm{mk}\,d)$. Allora
$$ b \to_\beta \mathrm{not}\,(\mathrm{unmk}\,(\mathrm{mk}\,d)\,(\mathrm{mk}\,d)) \to \mathrm{not}\,(d\,(\mathrm{mk}\,d)) = \mathrm{not}\,b, $$
quindi $b = \mathrm{not}\,b$ vale per riflessività. Per analisi per casi su un booleano $x$, $x \ne \mathrm{not}\,x$: i casi sono $\mathrm{true} \ne \mathrm{false}$ e $\mathrm{false} \ne \mathrm{true}$, che valgono perché i costruttori sono distinti. Con $x = b$ questo dà `False`. L'argomento è quello di Cantor: $\mathrm{mk}$ sarebbe un'applicazione da $E \to \mathrm{Bool}$ in $E$ con una inversa sinistra. Richiede solo un tipo con due valori distinti, non un sort impredicativo, e il termine $b$ non ha forma normale, come nella parte 1 del @thm:indt-negative. Il programma rifiuta la dichiarazione con `E occurs to the left of an arrow, in E`.
:::

::: solution exr:indt-w-initial-list
Un'algebra per $X \mapsto 1 + \alpha \times X$ su $C$ è un valore $c_0 : C$ e una funzione $c_1 : \alpha \to C \to C$. Sia $h = \mathrm{List.rec}\,c_0\,(\lambda x\,t\,r.\,c_1\,x\,r)$, il *fold* da destra. Le regole ι danno $h\,[\,] \equiv c_0$ e $h\,(x :: t) \equiv c_1\,x\,(h\,t)$ per definizione. Supponiamo che $k$ soddisfi le stesse due equazioni, e dimostriamo $k\,l = h\,l$ con `List.rec` in `Prop`. Per $[\,]$ entrambi i membri valgono $c_0$. Per $x :: t$ l'ipotesi è $k\,t = h\,t$, e
$$ k\,(x :: t) = c_1\,x\,(k\,t) = c_1\,x\,(h\,t) = h\,(x :: t). $$
Il passo intermedio riscrive un valore, non una funzione. Nel tipo W delle liste i rami di `some x` formano una funzione $\mathrm{Unit} \to \mathrm{W}$, e lì il passo è $k \circ f = h \circ f$, che richiede l'estensionalità funzionale. `List` ha la coda come argomento del tipo `List α` stesso, con $r = 0$.
:::

::: solution exr:indt-compile-alt
Prendi il motivo `fun _ => Int`, così che $b_{x :: t} = \langle g\,t, b_t \rangle$ in `List.below`. Sia $F$ l'analisi per casi
$$ F\,[\,]\,b = 0, \qquad F\,[a]\,b = a, \qquad F\,(a :: c :: l)\,b = a - c + b.2.1. $$
Il tipo di $b$ dipende dalla lista. Nell'ultimo caso $b : \mathrm{List.below}\,(a :: c :: l)$ si espande con passi ι nel tipo delle coppie $\langle v, \langle w, b' \rangle \rangle$ con $v$ il valore in $c :: l$ e $w$ il valore in $l$. Per la @prop:indt-compile, $g\,l \equiv F\,l\,b_l$, quindi $g\,[\,] \equiv 0$, $g\,[a] \equiv a$, e $g\,(a :: c :: l) \equiv a - c + (b_{a :: c :: l}).2.1 = a - c + g\,l$, le equazioni di `alt`. Per $l = [5, 3, 2]$, $b_l = \langle g\,[3, 2], \langle g\,[2], \langle g\,[\,], () \rangle \rangle \rangle$, e $g\,[5, 3, 2] \equiv 5 - 3 + g\,[2] \equiv 2 + 2 = 4$.
:::

::: solution exr:indt-dybjer1994
La regola di formazione è $T : I \to \mathrm{Type}$. Un costruttore ha tipo
$$ c : (\vec{a} : \vec{A}) \to \big((\vec{y} : \vec{B}_1) \to T\,(e_1(\vec{a}, \vec{y}))\big) \to \cdots \to \big((\vec{y} : \vec{B}_q) \to T\,(e_q(\vec{a}, \vec{y}))\big) \to T\,(e_0(\vec{a})), $$
dove $T$ non compare in nessun $\vec{A}$, $\vec{B}_l$ o $e_l$. Scrivi $u_1, \dots, u_q$ per gli argomenti ricorsivi. La regola di eliminazione prende un motivo $C : (i : I) \to T\,i \to \mathrm{Type}$ e per ogni costruttore un caso
$$ (\vec{a} : \vec{A}) \to (\vec{u}) \to \big((\vec{y} : \vec{B}_1) \to C\,(e_1(\vec{a}, \vec{y}))\,(u_1\,\vec{y})\big) \to \cdots \to C\,(e_0(\vec{a}))\,(c\,\vec{a}\,\vec{u}), $$
e dà $\mathrm{rec} : (i : I) \to (t : T\,i) \to C\,i\,t$. La regola di uguaglianza è $\mathrm{rec}\,(e_0(\vec{a}))\,(c\,\vec{a}\,\vec{u}) = f_c\,\vec{a}\,\vec{u}\,(\lambda \vec{y}.\,\mathrm{rec}\,(e_l(\vec{a}, \vec{y}))\,(u_l\,\vec{y}))_l$, e mantiene il tipo con l'argomento dell'@exr:indt-family-rec-type. Qui gli argomenti non ricorsivi vengono prima, come nello schema di Dybjer.

Per `Vec α`, $I = \mathbb{N}$: `nil` non ha argomenti e $e_0 = 0$, e `cons` ha $\vec{a} = (a, n)$, un $u : T\,n$ e $e_0 = n + 1$. Per `Fin`, `zero` ha $\vec{a} = (n)$ e $e_0 = n + 1$, e `succ` ha $\vec{a} = (n)$, $u : T\,n$ e $e_0 = n + 1$. Per `Ev`, `zero` ha $e_0 = 0$, e `add_two` ha $\vec{a} = (n)$, $u : T\,n$ e $e_0 = n + 2$.

L'indice $e_l$ può usare solo $\vec{a}$ e $\vec{y}$. Un costruttore come $c : (u : T\,0) \to T\,(\mathit{size}\,u) \to T\,1$, il cui secondo indice usa l'argomento ricorsivo $u$, richiede una funzione $\mathit{size}$ su $T$ definita insieme a $T$, e questo esce dallo schema.
:::

::: solution exr:indt-paulinmohring1993
Sia $a : A$. Definisci $f = \mathrm{Or.rec}\,(\lambda \_.\,\mathrm{true})\,(\lambda \_.\,\mathrm{false}) : A \vee A \to \mathrm{Bool}$, con motivo $\lambda \_.\,\mathrm{Bool}$ in `Type`. Le regole ι danno $f\,(\mathrm{Or.inl}\,a) \equiv \mathrm{true}$ e $f\,(\mathrm{Or.inr}\,a) \equiv \mathrm{false}$. I termini $\mathrm{Or.inl}\,a$ e $\mathrm{Or.inr}\,a$ sono dimostrazioni della stessa proposizione $A \vee A$, quindi sono uguali per l'irrilevanza delle dimostrazioni, e la congruenza dà $\mathrm{true} = f\,(\mathrm{Or.inl}\,a) = f\,(\mathrm{Or.inr}\,a) = \mathrm{false}$, che dimostra `False`. Lean, dove l'irrilevanza delle dimostrazioni è una regola dell'uguaglianza definizionale, e Coq, dove può essere aggiunta come assioma, rifiutano entrambi `Or.rec` con un motivo in `Type`.

Il problema è che il valore di $f$ distingue due dimostrazioni. Una proposizione induttiva si può eliminare in `Type` quando nessuna funzione può farlo: quando non ha costruttori, oppure ha un solo costruttore i cui argomenti sono tutti dimostrazioni o compaiono tra gli indici del tipo del risultato. `False`, `True`, `And`, `Eq` e `Acc` sono di questo tipo. Il Capitolo 10 enuncia la regola.
:::
