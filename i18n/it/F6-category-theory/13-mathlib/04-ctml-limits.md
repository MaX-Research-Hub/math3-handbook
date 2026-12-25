---
title: Limiti in Mathlib
source: content/F6-category-theory/13-mathlib/04-ctml-limits.md
source_hash: "fb0882ee"
translator: agent
reviewed_by: ""
---

Questa sezione legge i limiti del Capitolo 5 in Mathlib. Mathlib separa un limite, che è un dato, dal fatto che un limite esista, che è una proposizione. La sezione mostra entrambi, i limiti di tipi e i quadrati di pullback.

## Coni e coni limite

I nomi di questa sezione vivono nel namespace `CategoryTheory.Limits`. Un diagramma di forma `J` in `C` è un funtore `F : J ⥤ C`, e un [[cone-over-diagram|cono]] (@def:lim-cone) è una struttura con un vertice e una trasformazione naturale.

```lean
structure Cone (F : J ⥤ C) where
  pt : C
  π : (Functor.const J).obj pt ⟶ F
```

Il vertice è `t.pt`, e la gamba verso `F.obj j` è `t.π.app j`. Un cono limite (@def:lim-limit) è un cono con la proprietà universale, e Mathlib memorizza la proprietà universale come dato.

```lean
structure IsLimit (t : Cone F) where
  lift : ∀ s : Cone F, s.pt ⟶ t.pt
  fac : ∀ (s : Cone F) (j : J), lift s ≫ t.π.app j = s.π.app j := by cat_disch
  uniq : ∀ (s : Cone F) (m : s.pt ⟶ t.pt) (_ : ∀ j : J, m ≫ t.π.app j = s.π.app j), m = lift s := by
    cat_disch
```

Un termine `h : IsLimit t` contiene un morfismo `h.lift s` per ogni cono `s`, la dimostrazione `fac` che questo commuta con le gambe e la dimostrazione `uniq` che è l'unico. Poiché `uniq` determina `lift`, due termini di `IsLimit t` sono uguali, e Mathlib ha l'istanza `Subsingleton (IsLimit t)`. Lo stesso vale per gli oggetti terminali: `IsTerminal T` è un limite del diagramma vuoto, e `IsTerminal.uniqueUpToIso` dà l'isomorfismo tra due oggetti terminali della @prop:lim-terminal-unique.

## La proposizione `HasLimit`

L'esistenza di un limite è una proposizione.

::: definition def:ctml-has-limit (HasLimit)
Per un funtore `F : J ⥤ C`, la proposizione `HasLimit F` afferma che esiste un cono limite di `F`. Il suo campo è `exists_limit : Nonempty (LimitCone F)`, dove un `LimitCone F` è un cono con un termine di `IsLimit`.
:::

::: lean def:ctml-has-limit
:::

Una dimostrazione di una proposizione non contiene dati, quindi una dimostrazione di `HasLimit F` non indica quale limite. Mathlib ne sceglie uno per l'assioma della scelta: `getLimitCone F` è `Classical.choice HasLimit.exists_limit`. Il vertice del cono scelto è `limit F`, e le sue gambe sono `limit.π F j`. Il morfismo verso di esso da un cono `c` è `limit.lift F c : c.pt ⟶ limit F`. Il lemma `limit.hom_ext` afferma che due morfismi `f f' : X ⟶ limit F` sono uguali quando `f ≫ limit.π F j = f' ≫ limit.π F j` per ogni `j`. È la parte di unicità della proprietà universale della @def:lim-limit, nella forma in cui la usa una dimostrazione. La @fig:ctml-limits mette le due forme a confronto.

::: figure fig:ctml-limits {fig=f6-ctml-limits width=0.95}
Il dato `IsLimit` rispetto alla proposizione `HasLimit`, per il prodotto di $X = \{0, 1\}$ e $Y = \{0, 1, 2\}$ nella categoria dei tipi. A sinistra: un termine di `IsLimit t` per il cono $t$ con vertice $X \times Y$. Contiene il sollevamento di ogni cono $s$, mostrato per il cono con vertice $\{0, 1, 2, 3\}$ e gambe $n \mapsto n \bmod 2$ e $n \mapsto n \bmod 3$. Il sollevamento manda $0, 1, 2, 3$ in $(0, 0), (1, 1), (0, 2), (1, 0)$, l'unica applicazione che commuta con le gambe. A destra: una dimostrazione di `HasLimit F` non contiene dati, e `limit F` è il vertice di un cono scelto tramite `Classical.choice`.
:::

Le due forme servono a due scopi. Una costruzione che nomina il proprio limite, come il limite di tipi qui sotto, dà `IsLimit`, ed è calcolabile. Un teorema che ha bisogno solo di un qualche limite assume `HasLimit`, e poi lavora con `limit F`, `limit.lift` e `limit.hom_ext`. Che una categoria abbia tutti i limiti di una data grandezza lo dice la classe `HasLimitsOfSize.{v₁, u₁} C`. Richiede `HasLimit F` per ogni `F : J ⥤ C` con `J : Type u₁` e morfismi in `Type v₁`. La classe `HasLimits C` è il caso in cui `J` e i suoi morfismi vivono nell'universo dei morfismi di `C`.

## Limiti di tipi

Per la @prop:lim-set, il limite di un diagramma di insiemi è l'insieme delle sue famiglie compatibili. Mathlib costruisce questo limite per i tipi.

::: proposition prop:ctml-types-limits (Limiti di tipi)
Sia `J : Type v` una categoria, e sia `F : J ⥤ Type (max v u)` un funtore. Il vertice del cono `Types.limitCone F` è il tipo `F.sections` delle famiglie `x` con `x j : F.obj j`. Una famiglia di questo tipo soddisfa `F.map f (x j) = x j'` per ogni `f : j ⟶ j'`. Le sue gambe sono le applicazioni `x ↦ x j`. È un cono limite, per `Types.limitConeIsLimit F`.
:::

::: proof
Per un cono `s` e un elemento `v` del suo vertice, il sollevamento manda `v` nella famiglia `j ↦ s.π.app j v`. La famiglia è compatibile per la naturalità di `s.π`, e il sollevamento commuta con le gambe per definizione. Un morfismo `m` che commuta con le gambe ha `(m v) j = s.π.app j v` per ogni `j`, quindi `m` è il sollevamento. Questa è la dimostrazione della @prop:lim-set, e la definizione di `Types.limitConeIsLimit` la segue.
:::

::: lean prop:ctml-types-limits
:::

L'universo `max v u` permette alla forma `J` di vivere in un universo più basso dei tipi del diagramma. Con un'istanza nello stesso file, la categoria `Type u` ha tutti i limiti, e la riga `example : HasLimits (Type u) := inferInstance` lo verifica. Ecco tre limiti di tipi.

1. *Prodotti.* Per `X Y : Type u`, il funtore `pair X Y` ha la categoria discreta su due oggetti come forma. Una sezione è un elemento di `X` e un elemento di `Y`, quindi `(Types.limitCone (pair X Y)).pt` è un prodotto di `X` e `Y`.
2. *Un tipo terminale.* Il diagramma vuoto ha una sezione, la famiglia vuota, quindi il suo limite è un tipo con un elemento, un oggetto terminale di `Type u`.
3. *Pullback.* Per applicazioni `f : X ⟶ Z` e `g : Y ⟶ Z`, le sezioni del cospan sono le terne $(x, y, z)$ con $f(x) = z = g(y)$, il pullback dell'@ex:lim-pullbacks.

## Quadrati di pullback

Per i pullback, Mathlib ha anche una proposizione su un quadrato già disegnato.

```lean
structure IsPullback {P X Y Z : C} (fst : P ⟶ X) (snd : P ⟶ Y) (f : X ⟶ Z) (g : Y ⟶ Z) : Prop
    extends CommSq fst snd f g where
  isLimit' : Nonempty (IsLimit (PullbackCone.mk _ _ w))
```

L'enunciato `IsPullback fst snd f g` afferma che il quadrato commuta, per `CommSq`, e che il suo cono è un limite. Il campo `isLimit'` racchiude il dato `IsLimit` in `Nonempty`, così che `IsPullback` sia una proposizione. Un enunciato di questo tipo si può passare da un lemma all'altro e combinare, come nel lemma di incollamento (@prop:lim-pasting), senza le scelte che il dato porta con sé.

::: check chk:ctml-limits
1. Quali tra `IsLimit t`, `HasLimit F` e `IsPullback fst snd f g` sono proposizioni?
2. Nella categoria dei tipi, qual è il vertice di `Types.limitCone F` quando `J` ha un oggetto e solo la sua identità?
3. Perché `limit F` richiede l'assioma della scelta?
:::
