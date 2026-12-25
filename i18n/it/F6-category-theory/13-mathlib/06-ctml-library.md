---
title: Leggere la biblioteca
source: content/F6-category-theory/13-mathlib/06-ctml-library.md
source_hash: "6da9cf52"
translator: agent
reviewed_by: ""
---

Questa sezione descrive la cartella `Mathlib/CategoryTheory`, dà i nomi dei Capitoli da 8 a 12 in essa e mostra come trovare un nome. Si conclude con i punti in cui le scelte di Mathlib divergono da quelle del libro.

## Le cartelle

Al pin del libro, la cartella `Mathlib/CategoryTheory` contiene $1140$ file Lean. $57$ di essi stanno in cima, tra cui `Iso.lean`, `NatTrans.lean`, `Equivalence.lean` e `Yoneda.lean`, e gli altri riempiono $60$ cartelle. La @fig:ctml-folders mostra le cartelle più grandi. Un breve script conta i file di ogni cartella.

```python
import os
from collections import Counter

root = "Mathlib/CategoryTheory"
count = Counter()
for folder, _, files in os.walk(root):
    top = os.path.relpath(folder, root).split(os.sep)[0]
    count[top] += sum(f.endswith(".lean") for f in files)
for name, n in count.most_common(15):
    print(n, name)
```

La voce `"."` raccoglie i $57$ file in cima, e ogni altra voce è una cartella con i file delle sue sottocartelle. Lo script stampa la cartella in cima e le $14$ cartelle più grandi.

::: figure fig:ctml-folders {fig=f6-ctml-folders width=0.95}
Le $14$ cartelle più grandi di Mathlib/CategoryTheory al pin del libro, per numero di file Lean, sottocartelle incluse. Limits ha $214$ file, Sites $119$ e Monoidal $100$. Le barre colorate indicano le cartelle che contengono le definizioni dei Capitoli 1, 2, 5, 6, 7, 9, 10, 11 e 12. Nel complesso le $14$ cartelle contengono $827$ dei $1140$ file.
:::

I nomi dei Capitoli da 8 a 12 si trovano in queste cartelle.

- Le *monadi* (Capitolo 8) sono in `Monad`: la struttura `Monad` con la sua unità `Monad.η` e moltiplicazione `Monad.μ`, le algebre `Monad.Algebra`, la categoria `Kleisli` e la monade `Adjunction.toMonad` di un'aggiunzione.
- Le *categorie abeliane* (Capitolo 9) sono in `Preadditive` e `Abelian`: le classi `Preadditive` e `Abelian`, con `Limits.kernel` e `Limits.cokernel` in `Limits`.
- Le *categorie monoidali e chiuse* (Capitolo 10) sono in `Monoidal`: la classe `MonoidalCategory`, la classe `BraidedCategory` e, nella sottocartella `Monoidal/Closed`, con $14$ file, la classe `MonoidalClosed` e l'Hom interno `ihom`. Non esiste una cartella `Closed` in cima. Una categoria cartesiana chiusa è una `CartesianMonoidalCategory` con `MonoidalClosed`.
- Le *estensioni di Kan* (Capitolo 11) sono in `Functor/KanExtension`, con $13$ file: `Functor.LeftExtension`, `Functor.IsLeftKanExtension` e l'aggiunzione `Functor.lanAdjunction`.
- I *fasci* (Capitolo 12) sono in `Sites`, per i fasci su una categoria con una `GrothendieckTopology`, e in `Mathlib/Topology/Sheaves`, con $30$ file, per i fasci su uno spazio: `TopCat.Sheaf` e `TopCat.Presheaf.stalk`.

## Trovare un nome

Il comando `#check` stampa il tipo di un nome, con i suoi argomenti impliciti. Con `@` davanti al nome, stampa l'enunciato come una sola formula ∀, con nomi di universo freschi `u_1` e `u_2`.

```lean
#check @Category.assoc
```

Lean risponde con l'enunciato dell'assioma: per oggetti `W X Y Z` e morfismi `f`, `g` e `h`, l'equazione `(f ≫ g) ≫ h = f ≫ g ≫ h`. La tattica `exact?` cerca nella biblioteca un termine che chiuda l'obiettivo e lo stampa. Prendi l'obiettivo `m ≤ n` con un morfismo `f : m ⟶ n` del preordine ℕ nel contesto. Allora trova una dimostrazione come `leOfHom f` della @prop:ctml-preorder-thin, e potrebbe stampare l'alias `f.le`.

I nomi seguono delle regole, quindi spesso si possono intuire. Un teorema prende il nome dal suo enunciato, in minuscolo, con i trattini bassi: `Functor.map_comp` dice che `map` conserva `comp`, e `limit.hom_ext` è l'estensionalità dei morfismi in `limit F`. Una struttura o una classe ha un nome in maiuscolo, come `IsLimit` o `HasLimit`. Un nome che termina con `_assoc` deriva da `@[reassoc]`. Un nome con `Iso` riguarda un isomorfismo `X ≅ Y`, la struttura di Mathlib per la @def:cat-isomorphism.

## Dove Mathlib diverge dal libro

1. *Gli insiemi Hom vivono in un universo.* Il libro richiede categorie localmente piccole, in cui ogni $\operatorname{Hom}(X, Y)$ è un insieme. Mathlib richiede che ogni `X ⟶ Y` viva in un universo `Type v`, fissato con la categoria. L'insieme del libro diventa un tipo di `Type v`, e la classe `LocallySmall.{w}` confronta una categoria con un altro universo.
2. *I morfismi tra tipi sono incapsulati.* I morfismi di `Type u` sono termini di una struttura `TypeCat.Hom` attorno alle funzioni, costruita con `↾f`, e non le funzioni stesse (@sec:ctml-categories).
3. *Gli oggetti sono incapsulati.* Il $\mathsf{Grp}$ del libro ha i gruppi come oggetti. In Mathlib i suoi oggetti sono strutture di tipo `GrpCat`, i suoi morfismi incapsulano gli omomorfismi, e il passaggio alla biblioteca non incapsulata si fa con `GrpCat.of`, `f.hom` e `GrpCat.ofHom` (@sec:ctml-bundled).
4. *I composti seguono l'ordine delle frecce.* Il $g \circ f$ del libro è `f ≫ g`, e il $G \circ F$ del libro per i funtori è `F ⋙ G`.
5. *L'esistenza è separata dai dati.* Il libro dice «un limite» e poi parla «del limite», unico a meno di un unico isomorfismo. Mathlib separa la proposizione `HasLimit F` dai dati `IsLimit`, e `limit F` è una scelta (@sec:ctml-limits).

Nessuna di queste differenze cambia un teorema del libro. Cambiano solo il modo in cui si scrive un enunciato, e le dimostrazioni in Lean devono gestire universi, incapsulamenti e scelte che il libro lascia impliciti.

::: check chk:ctml-library
1. In quale cartella si trovano le definizioni del Capitolo 8 al pin del libro, e quanti file contiene, sottocartelle incluse?
2. Che cosa stampa `#check @Functor.map_comp`, a parole?
3. Come appare l'$\operatorname{Hom}(X, Y)$ del libro per i gruppi $X$ e $Y$ in Mathlib?
:::
