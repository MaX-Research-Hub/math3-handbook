---
title: Soluzioni
source: content/F6-category-theory/13-mathlib/solutions.md
source_hash: "e1011e95"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ctml-categories
1. Il primo livello è quello dei morfismi, quindi `X ⟶ Y : Type 2` e `C : Type 3`.
2. `g ≫ h ≫ k`. Significa `g ≫ (h ≫ k)`, che è $(k \circ h) \circ g$, uguale a $k \circ (h \circ g)$ per associatività.
3. Dimostra `3 ≤ 5`.
:::

::: answer chk:ctml-bundled
1. `GrpCat.{2} : Type 3`, e i suoi morfismi vivono in `Type 2`.
2. `f.hom : R →+* S`, un omomorfismo di anelli.
3. Il tipo `R` stesso. L'equazione `(forget RingCat).obj (RingCat.of R) = R` vale per `rfl`.
:::

::: answer chk:ctml-automation
1. `G ⋙ F`, il $F \circ G$ del libro.
2. `foo_assoc : ∀ {Z'} (l : Z ⟶ Z'), f ≫ g ≫ l = h ≫ l`.
3. Entrambi i funtori costanti mandano ogni morfismo di `J` in un'identità, quindi il quadrato diventa `𝟙 X ≫ f = f ≫ 𝟙 Y`. Entrambi i membri sono uguali a `f` per `Category.id_comp` e `Category.comp_id`.
:::

::: answer chk:ctml-limits
1. `HasLimit F` e `IsPullback fst snd f g` sono proposizioni. `IsLimit t` è un tipo di dati, con al massimo un elemento.
2. Una sezione è un elemento `x j` di `F.obj j`, e l'unica condizione è `F.map (𝟙 j) (x j) = x j`, che vale sempre. Quindi il vertice è una copia di `F.obj j`.
3. Una dimostrazione di `HasLimit F` dice solo che esiste un cono limite. Per nominarne uno, Lean deve estrarre un elemento da `Nonempty (LimitCone F)`, e questo richiede `Classical.choice`.
:::

::: answer chk:ctml-adjunctions
1. `(𝟭 (Type u)).obj α ⟶ (GrpCat.free ⋙ forget GrpCat).obj α`. Svolte le definizioni, è un morfismo di tipi da `α` a `FreeGroup α`, che manda `a` nel generatore `FreeGroup.of a`.
2. `(yoneda.obj X').obj (op X)` è `unop (op X) ⟶ X'`, cioè `X ⟶ X'`.
3. L'ipotesi `LocallySmall.{w} D`. Le categorie del libro sono localmente piccole per definizione. In Mathlib i morfismi di `D` possono vivere in un universo più grande di `Type w`, quindi l'ipotesi deve essere dichiarata.
:::

::: answer chk:ctml-library
1. Nella cartella `Monad`, con $12$ file.
2. Stampa l'equazione `F.map (f ≫ g) = F.map f ≫ F.map g`. Qui `F : C ⥤ D` è un funtore, e `f : X ⟶ Y` e `g : Y ⟶ Z` sono morfismi di `C`.
3. Come il tipo `X ⟶ Y` con `X Y : GrpCat`. I suoi termini sono strutture di tipo `GrpCat.Hom X Y` che incapsulano un omomorfismo `X →* Y`.
:::

::: answer chk:ctml-project
1. Per $j = 5$, il morfismo $4 \to 5$, poiché $2 \lfloor 5/2 \rfloor = 4$. Per $j = 6$, l'identità di $6$.
2. Sì. Sia $o(i) = 2i + 1$. Allora $\lfloor j/2 \rfloor \le i$ esattamente quando $j < 2i + 2$, cioè quando $j \le 2i + 1$. Quindi `half` ha l'aggiunto superiore $o$, ed è sia un aggiunto superiore sia uno inferiore.
3. Ogni identità triangolare uguaglia due morfismi di un preordine con la stessa sorgente e la stessa destinazione, e il tipo di questi morfismi ha al massimo un elemento, per l'istanza `Preorder.subsingleton_hom`.
:::

## Esercizi

::: solution exr:ctml-assoc-check
Gli argomenti impliciti sono il tipo `obj` degli oggetti e gli oggetti `W`, `X`, `Y` e `Z`. L'argomento di istanza è `self : Category.{u_1, u_2} obj`, e gli argomenti espliciti sono `f`, `g` e `h`. Il livello `u_2` appartiene agli oggetti, poiché `obj : Type u_2`, e `u_1` ai morfismi. Nella notazione del libro l'equazione è $h \circ (g \circ f) = (h \circ g) \circ f$.
:::

::: solution exr:ctml-preorder-instance
C'è un morfismo `i ⟶ j` per ogni coppia $i \le j$ in $\{0, 1, 2\}$, quindi $3$ identità e altre $3$, in tutto $6$. Il morfismo è `homOfLE (by decide) : (0 : Fin 3) ⟶ 2`. Un morfismo `f : (2 : Fin 3) ⟶ 0` darebbe `leOfHom f : 2 ≤ 0`, che è falso. Per i sottoinsiemi $A \subseteq B$ di $\{a, b\}$, ogni elemento non appartiene a nessuno dei due insiemi, appartiene solo a $B$ o appartiene a entrambi, quindi ci sono $3^2 = 9$ morfismi.
:::

::: solution exr:ctml-op-op
Il termine `op (op X)` ha tipo `Cᵒᵖᵒᵖ` e `X` ha tipo `C`. Un'equazione in Lean confronta due termini dello stesso tipo, quindi l'enunciato viene rifiutato prima di qualsiasi dimostrazione. Il funtore `opOp C : C ⥤ Cᵒᵖᵒᵖ` manda `X` in `op (op X)` e `f` in `f.op.op`, e `opOpEquivalence C : Cᵒᵖᵒᵖ ≌ C` afferma che le due categorie sono equivalenti. In `αᵒᵖ` un morfismo `op a ⟶ op b` è un morfismo `b ⟶ a` di `α`, quindi esiste esattamente quando `b ≤ a`: la categoria dell'ordine inverso.
:::

::: solution exr:ctml-forget-grp
L'oggetto è il sostegno di `G`, un tipo con $4$ elementi, e il morfismo è la funzione che manda i residui $0, 1, 2, 3$ in $0, 1, 0, 1$. Se due morfismi `f f' : G ⟶ H` hanno la stessa funzione, allora `f.hom = f'.hom` per estensionalità degli omomorfismi, e `f = f'` poiché `GrpCat.ofHom` annulla `hom`. Quindi il funtore è fedele. La funzione costante con valore $1$ di `ZMod 2` non è un omomorfismo, poiché un omomorfismo manda l'identità $0$ nell'identità $0$.
:::

::: solution exr:ctml-double-direct
```lean
def double2 : ℕ ⥤ ℕ where
  obj n := 2 * n
  map {m n} f := homOfLE (show 2 * m ≤ 2 * n by have := leOfHom f; omega)
```
Per `f : m ⟶ n`, `leOfHom f` dimostra `m ≤ n`, la tattica `omega` dimostra `2 * m ≤ 2 * n`, e `homOfLE` lo trasforma in un morfismo. I campi `map_id` e `map_comp` sono equazioni tra morfismi del preordine ℕ con la stessa sorgente e la stessa destinazione. Questi sono uguali per la @prop:ctml-preorder-thin, e `cat_disch` lo dimostra.
:::

::: solution exr:ctml-iso-epi
```lean
example {C : Type*} [Category C] {X Y : C} (f : X ⟶ Y) [IsIso f] : Epi f :=
  ⟨fun g h w => by simpa using congrArg (inv f ≫ ·) w⟩
```
Da `w : f ≫ g = f ≫ h`, componendo con `inv f` a sinistra si ottiene `inv f ≫ f ≫ g = inv f ≫ f ≫ h`. Il lemma `simp` `IsIso.inv_hom_id_assoc` cancella `inv f ≫ f`, lasciando `g = h`. Mathlib lo ha anche come istanza, quindi `inferInstance` lo dimostra ugualmente.
:::

::: solution exr:ctml-const-nat
Due trasformazioni naturali sono uguali quando le loro componenti sono uguali. Le componenti di `constNat (𝟙 X) J` e di `𝟙 _` sono tutte `𝟙 X`. Le componenti di `constNat (f ≫ g) J` e di `constNat f J ≫ constNat g J` sono tutte `f ≫ g`. Quindi `ext` dimostra entrambe le equazioni. Sono i due assiomi di un funtore `C ⥤ (J ⥤ C)` che manda `X` nel funtore costante in `X` e `f` in `constNat f J`. È il funtore `Functor.const J` di Mathlib, la cui definizione usa già `constNat`.
:::

::: solution exr:ctml-map-comp
```lean
example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    {X Y Z : C} (f : X ⟶ Y) (g : Y ⟶ Z) :
    (F ⋙ G).map (f ≫ g) = (F ⋙ G).map f ≫ (F ⋙ G).map g := by
  simp only [Functor.comp_map, Functor.map_comp]
```
Nella notazione del libro: $(G \circ F)(g \circ f) = G(F(g \circ f)) = G(F(g) \circ F(f)) = G(F(g)) \circ G(F(f)) = (G \circ F)(g) \circ (G \circ F)(f)$.
:::

::: solution exr:ctml-reassoc-read
Componi entrambi i membri di `F.map f ≫ α.app Y = α.app X ≫ G.map f` con `h` a destra, e sposta le parentesi a destra con `Category.assoc`. Un termine in forma normale `simp` contiene `F.map f ≫ (α.app Y ≫ h)`, in cui `F.map f ≫ α.app Y` non è un sottotermine. Quindi il quadrato semplice non si riconosce, mentre si riconosce la forma `_assoc`. Su $W$: il cammino $f, g, l$ manda $0, 1, 2, 3$ attraverso $0, 1, 0, 1$ e $0, 2, 0, 2$ in $0, 1, 0, 1$. Il cammino $h, k, l$ li manda attraverso $0, 3, 6, 9$ e $0, 2, 0, 2$ in $0, 1, 0, 1$.
:::

::: solution exr:ctml-floor
La parte intera $\lfloor x \rfloor$ è il più grande intero minore o uguale a $x$. Se $n \le \lfloor x \rfloor$, allora $n \le \lfloor x \rfloor \le x$. Se $n \le x$, allora $n$ è un intero minore o uguale a $x$, quindi $n \le \lfloor x \rfloor$. In Mathlib questo è `Int.gc_coe_floor`, e l'aggiunzione è `(Int.gc_coe_floor (α := ℚ)).adjunction`. L'unità in $n$ è $n \le \lfloor n \rfloor = n$, un'identità, quindi è un isomorfismo. La counità in $x$ è $\lfloor x \rfloor \le x$, un isomorfismo esattamente quando $x$ è un intero. La parte intera non è un aggiunto sinistro dell'inclusione: $\lfloor 1/2 \rfloor \le 0$ mentre $1/2 \not\le 0$. La parte intera superiore lo è.
:::

::: solution exr:ctml-product-types
La forma di `pair X Y` è la categoria discreta su due oggetti, `left` e `right`, con sole identità. Una sezione è una famiglia con un elemento di `X` in `left` e un elemento di `Y` in `right`, e la condizione di compatibilità vale per le identità. La biiezione manda una sezione `x` nella coppia delle sue due componenti, e una coppia nella famiglia. Rispetto a questa biiezione, le gambe del cono sono le due proiezioni, e il sollevamento del cono con gambe `a` e `b` manda `w` nella coppia $(a(w), b(w))$.
:::

::: solution exr:ctml-right-triangle
Sia $U$ l'abbreviazione di `forget GrpCat`. L'identità è $U(\varepsilon_G) \circ \eta_{UG} = 1_{UG}$, e in Lean:
```lean
example (G : GrpCat.{u}) :
    GrpCat.adj.unit.app ((forget GrpCat).obj G) ≫ (forget GrpCat).map (GrpCat.adj.counit.app G)
      = 𝟙 _ :=
  GrpCat.adj.right_triangle_components G
```
Su un elemento: $\eta_{UG}$ manda $g$ nella parola $g$ di lunghezza $1$ nel gruppo libero sull'insieme $G$, e $\varepsilon_G$ moltiplica le lettere di una parola in $G$. Quindi rimanda quella parola a $g$. Il composto è l'identità del sostegno.
:::

::: solution exr:ctml-terminal-iso
L'isomorfismo è `IsTerminal.uniqueUpToIso h h' : T ≅ T'`. Se `e e' : T ≅ T'` sono due isomorfismi, allora `e.hom = e'.hom` per `h'.hom_ext`, poiché entrambi sono morfismi in `T'`, e due isomorfismi con lo stesso `hom` sono uguali. In `Type 0`, i tipi `Unit` e `Fin 1` hanno ciascuno un elemento, quindi da ogni tipo c'è esattamente un'applicazione verso ciascuno dei due, e l'isomorfismo manda l'unico elemento nell'altro.
:::

::: solution exr:ctml-yoneda
Per `F = yoneda.obj X'`, il teorema dà `(yoneda.obj X ⟶ yoneda.obj X') ≃ (X ⟶ X')`. L'applicazione è `η ↦ η.app (op X) (𝟙 X)`, con `𝟙 X : unop (op X) ⟶ X`. Per `Fin 3` con `X = 1` e `X' = 2`, il membro di destra `1 ⟶ 2` ha un elemento. A sinistra, una trasformazione naturale ha una componente in ogni `op W`, un'applicazione da `W ⟶ 1` a `W ⟶ 2`. Per `W ≤ 1` entrambi i tipi hanno un elemento, e per `W = 2` il primo è vuoto, quindi esiste esattamente una trasformazione. Entrambi i membri hanno un elemento.
:::

::: solution exr:ctml-design
L'istanza `[Group G]` è semi-incapsulata: il sostegno `G` è un parametro, e l'operazione vive nell'istanza. L'oggetto `G : GrpCat` è incapsulato: un termine contiene il sostegno e l'istanza. Il tipo `G →* H` è un morfismo incapsulato: una struttura contiene la funzione e la dimostrazione che rispetta l'operazione. Un composto di applicazioni incapsulate è una nuova struttura, `g.comp f`, costruita con la sua dimostrazione, quindi nessuna ricerca di istanze deve dimostrare che $g \circ f$ è un omomorfismo. Le applicazioni lineari `M →ₗ[R] N` formano un gruppo abeliano rispetto all'addizione, quindi i tipi Hom di `ModuleCat R` portano la struttura di cui le categorie preadditive del Capitolo 9 hanno bisogno. Gli oggetti di una categoria sono i termini di un tipo, e un gruppo semi-incapsulato è fatto di due cose, un tipo e un'istanza, quindi una categoria di gruppi richiede la forma incapsulata.
:::

::: solution exr:ctml-gaft
Nella dimostrazione del libro, la categoria comma $(X \downarrow G)$ è `StructuredArrow X G` in Mathlib, e la sua completezza deriva dai limiti di `D` che `G` conserva. Il Passo 2, un oggetto debolmente iniziale da un insieme delle soluzioni e un prodotto, è `has_weakly_initial_of_weakly_initial_set_and_hasProducts`. I Passi 3 e 4, un oggetto iniziale dall'equalizzatore congiunto di tutti gli endomorfismi, sono `hasInitial_of_weakly_initial_and_hasWideEqualizers`. Un oggetto iniziale di ogni categoria comma è una freccia universale, e `isRightAdjointOfStructuredArrowInitials` le trasforma nell'aggiunto sinistro. L'equalizzatore ampio è indicizzato dagli endomorfismi dell'oggetto debolmente iniziale, e `HasLimitsOfSize.{w, w} D` fornisce solo i limiti di diagrammi la cui forma vive in `Type w`. Quindi la dimostrazione richiede che questi endomorfismi corrispondano a un tipo di `Type w`, e `LocallySmall.{w} D` lo fornisce. Il libro usa la stessa ipotesi nel Passo 1, dove la sua categoria comma è completa e localmente piccola, poiché le sue categorie sono localmente piccole per definizione.
:::

::: solution exr:ctml-compute
Al pin del libro, lo script stampa $42$ file in cima a `Limits` e $12$ sottocartelle. Le più grandi sono `Shapes` con $75$ file, `Preserves` con $32$ e `Types` con $18$, e tutti i conteggi danno $214$. La cartella `Mathlib/Algebra/Category` ha $154$ file, e le sue sottocartelle più grandi sono `ModuleCat` con $76$, `Grp` con $27$ e `Ring` con $17$.
:::

::: solution exr:ctml-lean
La dimostrazione della monotonia prende $m \le n$ e ottiene $2m \le 2n$. Il `show` enuncia l'obiettivo con la funzione `fun n => 2 * n` applicata ai suoi argomenti, e `omega` dimostra la disuguaglianza.

```lean
def double : ℕ ⥤ ℕ :=
  Monotone.functor (f := fun n : ℕ => 2 * n) (fun a b h => show 2 * a ≤ 2 * b by omega)

example : double.obj 3 = 6 := rfl
```
:::
