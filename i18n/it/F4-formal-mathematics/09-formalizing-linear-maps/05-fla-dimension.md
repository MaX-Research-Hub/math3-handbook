---
title: Dimensione
source: content/F4-formal-mathematics/09-formalizing-linear-maps/05-fla-dimension.md
source_hash: "eaf6b34e"
translator: agent
reviewed_by: ""
---

Il teorema rango-nullità conta le dimensioni. A1 costruisce la dimensione nel Capitolo 5: liste indipendenti, basi, il lemma di scambio e il teorema che tutte le basi di uno spazio hanno la stessa lunghezza. Questa sezione spiega perché il capitolo prende tutto questo da Mathlib, mostra i nomi che vi usa e definisce il rango e la nullità di un'applicazione.

## Perché la prendiamo

Una formalizzazione di A1, Capitolo 5 è un progetto a sé stante. La sua dimostrazione centrale, che due basi hanno la stessa lunghezza, richiede il lemma di scambio, liste finite di vettori con le loro combinazioni e induzione sulla lunghezza. Ognuno di questi occupa poche pagine di Lean. Una formalizzazione del Capitolo 6 attenderebbe tutto questo, e nulla di tutto ciò riguarda le applicazioni lineari. Mathlib ha l'intera teoria, per spazi vettoriali di qualsiasi dimensione, e anche su anelli che non sono campi. Quindi la usiamo e teniamo la nostra attenzione sul Capitolo 6. Questa è di nuovo la regola della Sezione 9.1: prendiamo quello che usiamo.

Il prezzo è che dobbiamo imparare i nomi. Quattro reggono il capitolo.

- `Module.Basis ι K V` è il tipo delle basi di `V` indicate dal tipo `ι`. Una base `b` è una funzione da `ι` a `V`, quindi `b i` è un vettore. Il suo campo `repr` dà le coordinate di un vettore nella base.
- `FiniteDimensional K V` è una classe, che afferma che `V` ha un insieme finito di generatori.
- `Module.finrank K V : ℕ` è la dimensione di `V` quando `V` ha dimensione finita, e `0` altrimenti. Il @pit:fla-missing-hypothesis ha mostrato il pericolo di questo valore convenzionale.
- `Submodule K V` è il tipo degli sottospazi, come nella Sezione 9.3. Un sottospazio `S` diventa un tipo `↥S`, come ha spiegato la Sezione 8.5, e `Module.finrank K S` è la sua dimensione.

Ecco due di essi all'opera. `Pi.basisFun K (Fin n)` è la base canonica di `Kⁿ`, e `Module.finrank_fin_fun` afferma che `Kⁿ` ha dimensione `n`.

```lean
open Module

example : finrank ℝ (Fin 3 → ℝ) = 3 := Module.finrank_fin_fun ℝ

example : Pi.basisFun ℝ (Fin 3) 1 = ![0, 1, 0] := by
  ext i
  fin_cases i <;> simp
```

La dimensione di uno spazio con una base è il numero dei vettori della base. In Mathlib questo è il lemma `Module.finrank_eq_card_basis`, che formalizza la @def:dimension insieme al teorema che rende la definizione corretta.

## Rango e nullità

Con `finrank`, i due numeri della @def:rank-of-map e la @def:nullity, occupano ciascuno una riga. Sono entrambi `noncomputable`, poiché Mathlib definisce `finrank` tramite numeri cardinali, che non sono calcolabili.

```lean
open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

noncomputable def rankOf (T : V →ₗ[K] W) : ℕ := finrank K (LinearMap.range T)

noncomputable def nullity (T : V →ₗ[K] W) : ℕ := finrank K (LinearMap.ker T)

end F4
```

Per l'applicazione `T3` della Sezione 9.3, la nullità è $2$ e il rango è $1$.

## L'estensione di una base

La dimostrazione del teorema rango-nullità in A1 parte da una base $\mathbf{k}_1, \dots, \mathbf{k}_q$ del nucleo e la estende tramite il @thm:basis-exists a una base $\mathbf{k}_1, \dots, \mathbf{k}_q, \mathbf{v}_1, \dots, \mathbf{v}_r$ di $V$. Mathlib ha questa estensione come `Module.Basis.extend`, e come `Module.Basis.sumExtend` per una lista data come funzione. La @fig:fla-basis-extension la mostra per `T3`: il nucleo è un piano con la base $\mathbf{k}_1 = (1, -1, 0)$ e $\mathbf{k}_2 = (0, 0, 1)$, e un nuovo vettore $\mathbf{v}_1 = (1, 0, 0)$ completa una base di $\mathbb{R}^3$.

::: figure fig:fla-basis-extension {fig=f4-fla-basis-extension width=0.8}
L'estensione di una base per l'applicazione `T3` della Sezione 9.3. Il nucleo è il piano $x + y = 0$, con la base $\mathbf{k}_1 = (1, -1, 0)$ e $\mathbf{k}_2 = (0, 0, 1)$. Il nuovo vettore $\mathbf{v}_1 = (1, 0, 0)$ non appartiene al piano, e i tre vettori formano una base di $\mathbb{R}^3$. La retta $C$ generata da $\mathbf{v}_1$ incontra il piano solo in $\mathbf{0}$, e il piano e la retta insieme generano $\mathbb{R}^3$.
:::

I nuovi vettori generano un sottospazio $C$, la retta nella figura. Ha due proprietà: $C$ incontra il nucleo solo in $\mathbf{0}$, e il nucleo e $C$ insieme generano $V$. Un sottospazio così è un complementare del nucleo. In Lean è spesso più facile lavorare con il sottospazio $C$ che con i vettori $\mathbf{v}_j$, poiché un sottospazio non porta indici. Mathlib enuncia l'esistenza di un complementare nel modo seguente.

```lean
#check @Submodule.exists_isCompl
```

```text
@Submodule.exists_isCompl : ∀ {K : Type u_4} {V : Type u_5} [inst : DivisionRing K] [inst_1 : AddCommGroup V]
  [inst_2 : Module K V] (p : Submodule K V), ∃ q, IsCompl p q
```

La proposizione `IsCompl p q` proviene dalla teoria dei reticoli. Afferma che `p ⊓ q = ⊥` e `p ⊔ q = ⊤`: l'estremo inferiore dei due sottospazi, la loro intersezione, è il sottospazio nullo, e l'estremo superiore, la loro somma, è l'intero spazio. Queste sono le due proprietà di $C$. Mathlib dimostra `Submodule.exists_isCompl` con un inverso sinistro dell'inclusione di `p` in `V`, e costruisce questo inverso sinistro tramite l'estensione di una base. Quindi la dimostrazione di A1 e la dimostrazione della sezione successiva si basano sullo stesso fatto. Le dimensioni di un sottospazio e del suo complementare si sommano:

```lean
#check @Submodule.finrank_add_eq_of_isCompl
```

```text
@Submodule.finrank_add_eq_of_isCompl : ∀ {K : Type u_4} {V : Type u_5} [inst : DivisionRing K] [inst_1 : AddCommGroup V]
  [inst_2 : Module K V] [FiniteDimensional K V] {U W : Submodule K V},
  IsCompl U W → finrank K ↥U + finrank K ↥W = finrank K V
```

Questa è la conta $\dim V = q + r$ della dimostrazione di A1: la base di $V$ ha i $q$ vettori del nucleo e gli $r$ vettori di $C$.

Entrambi i lemmi richiedono un `DivisionRing`, non un `Field`. Un anello a divisione è un campo senza la legge $ab = ba$. Mathlib enuncia ogni lemma con le ipotesi più deboli di cui la sua dimostrazione ha bisogno, e un campo è un anello a divisione, quindi i lemmi si applicano al nostro `K`. Il Capitolo 4 ha spiegato come la ricerca di istanze trova l'anello a divisione dal campo.

::: check chk:fla-dimension
1. Quanto vale `Module.finrank ℝ (ℕ → ℝ)`, e perché?
2. Da' un complementare del nucleo di `T3` diverso dalla retta per $(1, 0, 0)$.
3. Perché un lemma su un `DivisionRing` si può usare per un `Field`?
:::
