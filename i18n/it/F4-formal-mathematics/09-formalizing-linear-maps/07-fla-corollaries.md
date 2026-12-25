---
title: Corollari e l'intero file
source: content/F4-formal-mathematics/09-formalizing-linear-maps/07-fla-corollaries.md
source_hash: "775caf79"
translator: agent
reviewed_by: ""
---

Con il teorema rango-nullità, i corollari di A1 sono brevi. Questa sezione ne dimostra due, insieme al teorema che gli spazi di dimensione uguale sono isomorfi. Poi esamina l'intero file: quanto è lungo, dove va a finire questa lunghezza e che cosa servirebbe per legarlo al libro.

La sezione si compila da sola, quindi ripete la dimostrazione in cinque righe del teorema rango-nullità della Sezione 9.6. Nel file del capitolo questo teorema è già presente.

```lean
open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  have h1 := Submodule.finrank_quotient_add_finrank (LinearMap.ker T)
  have h2 := LinearEquiv.finrank_eq (LinearMap.quotKerEquivRange T)
  omega
```

## Iniettiva vuol dire suriettiva

::: corollary cor:fla-injective-iff-surjective (Iniettiva vuol dire suriettiva, formale) {lean="none: the theorem injective_iff_surjective of this chapter, below"}
Se `V` e `W` hanno dimensione finita e `finrank K V = finrank K W`, allora ogni `T : V →ₗ[K] W` è iniettiva esattamente quando è suriettiva. Formalizza il @cor:injective-iff-surjective.
:::

```lean
theorem injective_iff_surjective [FiniteDimensional K V] [FiniteDimensional K W]
    (T : V →ₗ[K] W) (hd : finrank K V = finrank K W) :
    Function.Injective T ↔ Function.Surjective T := by
  have h := rank_nullity T
  rw [← LinearMap.ker_eq_bot, ← LinearMap.range_eq_top]
  constructor
  · intro hk
    rw [hk, finrank_bot] at h
    exact Submodule.eq_top_of_finrank_eq (by omega)
  · intro hr
    rw [hr, finrank_top] at h
    exact Submodule.finrank_eq_zero.mp (by omega)
```

Il primo `rw` trasforma l'obiettivo in `LinearMap.ker T = ⊥ ↔ LinearMap.range T = ⊤`, usando il lemma della Sezione 9.3 e il suo corrispondente per le applicazioni suriettive. Poi la dimostrazione di A1 segue. Se il nucleo è nullo, l'equazione `h` dice che l'immagine ha la dimensione di `V`, cioè la dimensione di `W`. Un sottospazio con la dimensione piena è tutto lo spazio, per `Submodule.eq_top_of_finrank_eq`. Se l'immagine è tutto lo spazio, `h` dice che il nucleo ha dimensione zero, quindi è il sottospazio nullo, per `Submodule.finrank_eq_zero`. In entrambi i casi `omega` dimostra l'equazione tra le dimensioni che il lemma richiede.

## Spazi isomorfi

A1 chiama isomorfismo un'applicazione lineare biiettiva. Mathlib raccoglie un'applicazione di questo tipo insieme alla sua inversa come equivalenza lineare `V ≃ₗ[K] W`, così come `Equiv` raccoglie una biiezione nella Sezione 8.3. L'enunciato che due spazi sono isomorfi è `Nonempty (V ≃ₗ[K] W)`: esiste almeno un'equivalenza lineare.

::: theorem thm:fla-isomorphic-iff-dimension (Spazi isomorfi, formale) {lean="none: the theorem isomorphic_iff_dimension of this chapter, below"}
Se `V` e `W` hanno dimensione finita, allora `Nonempty (V ≃ₗ[K] W) ↔ finrank K V = finrank K W`. Formalizza il @thm:isomorphic-iff-dimension.
:::

```lean
theorem isomorphic_iff_dimension [FiniteDimensional K V] [FiniteDimensional K W] :
    Nonempty (V ≃ₗ[K] W) ↔ finrank K V = finrank K W := by
  constructor
  · rintro ⟨e⟩
    exact e.finrank_eq
  · intro hd
    let b := Module.finBasis K V
    let c := Module.finBasisOfFinrankEq K W hd.symm
    let T : V →ₗ[K] W := b.constr K c
    have hs : Function.Surjective T := by
      rw [← LinearMap.range_eq_top, eq_top_iff, ← c.span_eq, Submodule.span_le]
      rintro _ ⟨i, rfl⟩
      exact ⟨b i, b.constr_basis K c i⟩
    have hi : Function.Injective T := (injective_iff_surjective T hd).mpr hs
    exact ⟨LinearEquiv.ofBijective T ⟨hi, hs⟩⟩

end F4
```

La dimostrazione di A1 procede nello stesso modo. Una direzione è il lemma `LinearEquiv.finrank_eq`: un isomorfismo conserva la dimensione. Per l'altra, A1 prende basi $\mathbf{v}_1, \dots, \mathbf{v}_n$ di $V$ e $\mathbf{w}_1, \dots, \mathbf{w}_n$ di $W$. In Lean, `Module.finBasis K V` è una base di `V` indicizzata da `Fin (finrank K V)`, e `Module.finBasisOfFinrankEq` dà una base di `W` con lo stesso tipo di indice, poiché le dimensioni sono uguali. A1 prende poi l'applicazione lineare definita da $T\mathbf{v}_i = \mathbf{w}_i$, per la @prop:map-from-basis. In Mathlib questa applicazione è `b.constr K c`, e `b.constr_basis` dice che essa manda `b i` in `c i`. La sua immagine contiene ogni `c i`, e i `c i` generano `W`, quindi `T` è suriettiva. Il corollario della parte precedente la rende iniettiva, e `LinearEquiv.ofBijective` la incapsula come isomorfismo.

## L'intero file

Le parti delle Sezioni 9.2-9.7 formano un unico file. La @fig:fla-file-size confronta la lunghezza di ciascuna parte con la lunghezza della sezione di A1 che essa formalizza. I listati contengono 244 righe di Lean, senza righe vuote, e le cinque sezioni di A1, Capitolo 6, che formalizzano hanno circa 8500 parole. La parte più lunga rispetto al proprio testo è la Sezione 9.3, con 67 righe per circa 1300 parole. Essa definisce il nucleo e l'immagine, dimostra che sono sottospazi e li ricostruisce come sottospazi di Mathlib. La Sezione 9.2 è lunga per lo stesso motivo. Le matrici della Sezione 9.4 e i corollari di questa sezione sono brevi rispetto al proprio testo, poiché Mathlib svolge gran parte del lavoro. La Sezione 9.5 non ha una sezione di A1 corrispondente, poiché prende la teoria della dimensione di A1, Capitolo 5 da Mathlib.

::: figure fig:fla-file-size {fig=f4-fla-file-size width=1.0}
Barre scure: la lunghezza di ciascuna parte del file di questo capitolo, in righe di Lean. Barre chiare: la lunghezza della sezione di A1, Capitolo 6 che la parte formalizza, in centinaia di parole. La Sezione 9.5 non formalizza alcuna sezione del Capitolo 6. Le parti con definizioni proprie sono lunghe rispetto al testo corrispondente in A1. Le parti che si appoggiano a Mathlib sono brevi.
:::

Mathlib svolge lo stesso lavoro in meno righe, per anelli più generali e distribuito su molti file: `LinearMap.ker` e `LinearMap.range` si trovano in `Mathlib/Algebra/Module/Submodule/Ker.lean` e `Range.lean`, le matrici in `Mathlib/LinearAlgebra/Matrix/ToLin.lean` e il teorema rango-nullità in `Mathlib/LinearAlgebra/FiniteDimensional/Lemmas.lean`. Il nostro file è uno sviluppo a uso del lettore. Ripete Mathlib di proposito, per mostrare i passaggi che la libreria nasconde. Nel lavoro quotidiano una formalizzazione usa direttamente le forme della libreria, come fa il file math3-lean di A1, Capitolo 6.

## Legare il file al libro

Un enunciato formale è utile a chi legge il libro solo se il lettore può ritrovarlo a partire dall'enunciato su carta. Il file di questo capitolo riporta l'etichetta di A1 in ogni blocco di enunciato. La libreria math3-lean va un passo oltre. Ogni definizione e teorema che enuncia un risultato del libro porta l'attributo `@[book "label"]`, per esempio `@[book "thm:rank-nullity-maps"]`. Il programma `lake exe bookexport` raccoglie questi attributi nel file `book.json`, con l'enunciato, gli assiomi della dimostrazione e l'informazione se la dimostrazione è completa. La compilazione del libro legge questo file e aggiunge un segno Lean dopo ogni enunciato che ha un legame. Il controllo `checkaxioms` della libreria fallisce quando una dimostrazione usa `sorry` o un assioma diverso dai tre della Sezione 3.7. Il Capitolo 11 mostra come funziona.

Per legare il nostro file al libro, aggiungeremmo l'attributo a ogni teorema, inseriremmo il file in math3-lean e lasceremmo che la compilazione lo verifichi. Poiché il file ripete Mathlib di proposito, i legami di A1 restano sulle forme più brevi del file math3-lean, che usano i nomi di Mathlib. Il file di questo capitolo serve per imparare. Il file di math3-lean serve per il libro.

::: check chk:fla-corollaries
1. Perché l'enunciato «`V` e `W` sono isomorfi» è scritto `Nonempty (V ≃ₗ[K] W)` e non `V ≃ₗ[K] W`?
2. In `isomorphic_iff_dimension`, perché la dimostrazione ha bisogno di `Module.finBasisOfFinrankEq` e non di `Module.finBasis K W`?
3. Quale parte del file era la più lunga rispetto al testo corrispondente in A1, e perché?
:::
