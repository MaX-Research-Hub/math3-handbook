---
title: Il teorema rango-nullità
source: content/F4-formal-mathematics/09-formalizing-linear-maps/06-fla-rank-nullity.md
source_hash: "0e954b0e"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra due volte il teorema centrale di A1, Capitolo 6. La prima dimostrazione segue passo per passo quella di A1. La seconda dimostrazione usa lo spazio quoziente di A2, Capitolo 2, e ha cinque righe. Alla fine confrontiamo entrambe con il teorema di Mathlib.

::: theorem thm:fla-rank-nullity (Rango-nullità, formale) {lean="none: the theorem rank_nullity of this chapter, below"}
Per uno spazio vettoriale `V` di dimensione finita e per ogni `T : V →ₗ[K] W`, `finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T)`. Formalizza il @thm:rank-nullity-maps.
:::

## La dimostrazione di A1, passo per passo

La dimostrazione di A1 ha tre parti. Estende una base $\mathbf{k}_1, \dots, \mathbf{k}_q$ del nucleo a una base di $V$ con nuovi vettori $\mathbf{v}_1, \dots, \mathbf{v}_r$. Mostra che $T\mathbf{v}_1, \dots, T\mathbf{v}_r$ generano l'immagine. Mostra che sono indipendenti. Allora sono una base dell'immagine, quindi $\dim \operatorname{im} T = r$ e $\dim V = q + r$.

La Sezione 9.5 ha sostituito i nuovi vettori con il sottospazio $C$ che generano. Le tre parti di A1 diventano allora enunciati su $C$, senza indici.

- L'estensione: $C$ è un complementare del nucleo, e $\dim \ker T + \dim C = \dim V$.
- Le immagini generano l'immagine: $T$ manda $C$ sull'immagine di $T$.
- Le immagini sono indipendenti: $T$ è iniettiva su $C$.

Le ultime due parti dicono che $T$, ristretta a $C$, è una biiezione di $C$ sull'immagine. Quindi $C$ e l'immagine hanno la stessa dimensione, e il teorema segue. La @fig:fla-images-basis lo mostra per l'applicazione `T3` della Sezione 9.3. Ecco la dimostrazione in Lean, con un `have` per ogni passo.

::: figure fig:fla-images-basis {fig=f4-fla-images-basis width=1.0}
L'applicazione `T3` ristretta al complementare $C$. A sinistra: $\mathbb{R}^3$ con il nucleo, un piano, e la retta $C$ per $\mathbf{v}_1 = (1, 0, 0)$. A destra: $\mathbb{R}^2$ con l'immagine, la retta per $T\mathbf{v}_1 = (1, 2)$. Il piano va in $\mathbf{0}$. La retta $C$ va sull'immagine, e due punti diversi di $C$ non vanno mai nello stesso punto. Quindi $\dim C = \dim \operatorname{im} T = 1$, e $3 = 2 + 1$.
:::

```lean
open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  -- extend a basis of the kernel: the new vectors span a complement `C`
  obtain ⟨C, hC⟩ := Submodule.exists_isCompl (LinearMap.ker T)
  have hdim : finrank K (LinearMap.ker T) + finrank K C = finrank K V :=
    Submodule.finrank_add_eq_of_isCompl hC
  -- the images of the new vectors span the image
  have hspan : C.map T = LinearMap.range T := by
    apply le_antisymm
    · exact LinearMap.map_le_range
    · rintro w ⟨v, rfl⟩
      have hv : v ∈ LinearMap.ker T ⊔ C := by
        rw [hC.sup_eq_top]
        exact Submodule.mem_top
      obtain ⟨k, hk, c, hc, rfl⟩ := Submodule.mem_sup.mp hv
      refine ⟨c, hc, ?_⟩
      rw [map_add, LinearMap.mem_ker.mp hk, zero_add]
  -- the images of the new vectors are independent
  have hinj : Function.Injective (T.domRestrict C) := by
    rw [← LinearMap.ker_eq_bot, LinearMap.ker_eq_bot']
    intro c hc
    have h2 : (c : V) ∈ LinearMap.ker T ⊓ C := ⟨hc, c.2⟩
    rw [hC.inf_eq_bot] at h2
    exact Subtype.ext ((Submodule.mem_bot K).mp h2)
  -- so `C` and the image have the same dimension
  have hCdim : finrank K C = finrank K (LinearMap.range T) := by
    rw [← hspan, ← LinearMap.range_domRestrict]
    exact (LinearMap.finrank_range_of_inj hinj).symm
  omega
```

Leggiamo i passi rispetto ad A1.

*L'estensione.* `Submodule.exists_isCompl` dà `C` e la dimostrazione `hC : IsCompl (LinearMap.ker T) C`. Il lemma della Sezione 9.5 trasforma `hC` nella conta `hdim`.

*Le immagini generano.* L'obiettivo `C.map T = LinearMap.range T` dice che l'immagine di `C` tramite `T` è l'immagine di `T`. Un'inclusione è il lemma `LinearMap.map_le_range`. Per l'altra, prendiamo un valore `T v`. Poiché il nucleo e `C` insieme generano `V`, il lemma `Submodule.mem_sup` scrive `v` come `k + c` con `k` nel nucleo e `c` in `C`. Allora `T v = T k + T c = T c`. Questo è il calcolo di A1, dove $T\mathbf{v} = \sum a_i T\mathbf{k}_i + \sum b_j T\mathbf{v}_j = \sum b_j T\mathbf{v}_j$.

*Le immagini sono indipendenti.* L'applicazione `T.domRestrict C` è `T` con dominio ristretto a `C`. La Sezione 9.3 ha mostrato che un'applicazione è iniettiva quando il suo nucleo è nullo, e `LinearMap.ker_eq_bot'` esprime la condizione sul nucleo con gli elementi. Quindi prendi `c` in `C` con `T c = 0`. Allora `c` sta nel nucleo e in `C`, e la loro intersezione è `⊥` per `hC`, quindi `c = 0`. Questo è l'argomento di A1: una combinazione $\sum b_j \mathbf{v}_j$ nel nucleo è anche una combinazione dei $\mathbf{k}_i$, e l'indipendenza forza tutte le $b_j = 0$.

*Il conto.* Un'applicazione iniettiva mantiene la dimensione del suo dominio, per `LinearMap.finrank_range_of_inj`. L'immagine di `T.domRestrict C` è `C.map T` per `LinearMap.range_domRestrict`, e quella è l'immagine di `T` per `hspan`. Infine, `omega` combina le due equazioni `hdim` e `hCdim` di numeri naturali.

La @fig:fla-proof-outline mostra la struttura della dimostrazione come un albero. La dimostrazione ha circa venti righe, più o meno la lunghezza della dimostrazione in A1. Ogni riga di A1 è diventata uno o due passi in Lean, con un cambio di punto di vista: un sottospazio al posto di una lista di vettori.

::: figure fig:fla-proof-outline {fig=f4-fla-proof-outline width=1.0}
La dimostrazione di `rank_nullity` come albero. La radice è l'obiettivo. Il suo ultimo passo `omega` usa i due conti `hdim` e `hCdim`. Il conto `hCdim` si appoggia a `hspan` (le immagini generano) e `hinj` (le immagini sono indipendenti). Ogni nodo nomina i lemmi di Mathlib che il suo passo usa. I colori corrispondono alle tre parti della dimostrazione di A1.
:::

La dimostrazione usa tre assiomi del kernel, come la Sezione 3.7 ha spiegato. L'assioma `Classical.choice` arriva dal complementare: Mathlib sceglie una base per costruirlo.

```lean
#print axioms rank_nullity
```

```text
'F4.rank_nullity' depends on axioms: [propext, Classical.choice, Quot.sound]
```

## Una dimostrazione con un quoziente

A2, Capitolo 2 costruisce lo spazio quoziente $V/U$ di uno spazio per un sottospazio, e dimostra due fatti su di esso. Il primo è il @thm:quo-dimension, la formula di dimensione $\dim V/U + \dim U = \dim V$. Il secondo è il @thm:quo-first-isomorphism, il teorema di isomorfismo: $V/\ker T$ è isomorfo all'immagine di $T$. Con questi due fatti il teorema rango-nullità è un calcolo breve, e la @fig:fla-quotient-proof ne mostra l'idea.

::: figure fig:fla-quotient-proof {fig=f4-fla-quotient-proof width=1.0}
La dimostrazione con un quoziente. A sinistra: $V$, tagliato nelle classi laterali $\mathbf{v} + \ker T$, i piani paralleli al nucleo. Al centro: il quoziente $V \mathbin{/} \ker T$, con un punto per ogni classe laterale. A destra: l'immagine di $T$. L'applicazione quoziente manda ogni piano in un punto, e `LinearMap.quotKerEquivRange T` manda i punti del quoziente in modo biunivoco sull'immagine.
:::

```lean
theorem rank_nullity' [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  have h1 := Submodule.finrank_quotient_add_finrank (LinearMap.ker T)
  have h2 := LinearEquiv.finrank_eq (LinearMap.quotKerEquivRange T)
  omega

end F4
```

L'ipotesi `h1` è la formula di dimensione per il sottospazio `LinearMap.ker T`, e `h2` dice che spazi isomorfi hanno la stessa dimensione. Mathlib scrive il quoziente come `V ⧸ LinearMap.ker T`, con i tipi quoziente della Sezione 8.6. La tattica `omega` vede le due equazioni e l'obiettivo come equazioni lineari in tre incognite naturali, e le risolve.

La dimostrazione breve non è gratuita. Sposta il lavoro nei due teoremi di A2, e A2 dimostra la formula di dimensione tramite l'estensione di una base, come fa A1. La lunghezza di una dimostrazione dipende dalla libreria sotto di essa. Una formalizzazione sceglie le sue dimostrazioni tenendo presente la libreria, e la dimostrazione di A1 è quella giusta quando la libreria ha basi ma non quozienti.

## Il teorema di Mathlib

Mathlib ha il teorema col nome `LinearMap.finrank_range_add_finrank_ker`.

```lean
#check @LinearMap.finrank_range_add_finrank_ker
```

```text
@LinearMap.finrank_range_add_finrank_ker : ∀ {K : Type u_4} {V : Type u_5} [inst : Ring K] [HasRankNullity.{u_5, u_4} K]
  [StrongRankCondition K] [inst_3 : AddCommGroup V] [inst_4 : Module K V] {V₂ : Type u_6} [inst_5 : AddCommGroup V₂]
  [inst_6 : Module K V₂] [Module.Finite K V] (f : V →ₗ[K] V₂), finrank K ↥f.range + finrank K ↥f.ker = finrank K V
```

Tre differenze spiccano. La somma è in ordine inverso, prima il rango, e l'equazione ha l'altro verso. L'ipotesi sugli scalari è più debole: un anello con le classi `HasRankNullity` e `StrongRankCondition`, che valgono per ogni campo e per alcuni altri anelli. E la dimensione finita è la classe `Module.Finite`, che coincide con `FiniteDimensional` per un campo. Quindi `omega` o `add_comm` trasforma il teorema di Mathlib nel nostro, e il teorema di Mathlib copre più casi. Quando un enunciato di un libro ha una forma generale in Mathlib, un legame con Mathlib nello stile del Capitolo 11 punta a quella forma.

::: check chk:fla-rank-nullity
1. Nella prima dimostrazione, quale `have` corrisponde all'affermazione di A1 che i vettori $T\mathbf{v}_j$ generano l'immagine?
2. Perché `rintro w ⟨v, rfl⟩` funziona sull'obiettivo `LinearMap.range T ≤ C.map T`?
3. Che cosa sa `omega` su `finrank K C` nella prima dimostrazione? Perché è sufficiente?
:::
