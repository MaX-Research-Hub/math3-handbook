---
title: La gerarchia algebrica
source: content/F4-formal-mathematics/04-structures-and-classes/05-cls-hierarchy.md
source_hash: "304fb188"
translator: agent
reviewed_by: ""
---

A1 ha definito uno spazio vettoriale e un campo, ciascuno come un insieme con operazioni e assiomi. Anche i gruppi e gli anelli hanno definizioni analoghe. Mathlib definisce ciascuna di queste strutture come una classe, e costruisce le classi più grandi a partire da quelle più piccole con `extends`. Questa sezione esamina alcune di queste classi e mostra come costruire un'istanza di una di esse.

## Leggere una classe

Il comando `#print` mostra una classe: le sue classi genitrici, i suoi campi e il suo costruttore. Un semigruppo è un tipo con una moltiplicazione associativa:

```lean
#print Semigroup
```

```text
class Semigroup.{u_2} (G : Type u_2) : Type u_2
number of parameters: 1
parents:
  Semigroup.toMul : Mul G
fields:
  Mul.mul : G → G → G
  Semigroup.mul_assoc : ∀ (a b c : G), a * b * c = a * (b * c)
constructor:
  Semigroup.mk.{u_2} {G : Type u_2} [toMul : Mul G] (mul_assoc : ∀ (a b c : G), a * b * c = a * (b * c)) : Semigroup G
field notation resolution order:
  Semigroup, Mul
```

La classe genitrice `Mul G` contiene l'operazione, e `Semigroup` aggiunge un assioma. La proiezione `Semigroup.toMul` è un'istanza, quindi ogni semigruppo dà una moltiplicazione tramite ricerca di istanze. Un monoide ha come classi genitrici `One`, `Mul`, `Semigroup`, `MulOneClass` e `NPow`, e otto campi. Un gruppo estende un monoide con un inverso:

```lean
#check @Group.mk
```

```text
@Group.mk : {G : Type u_1} → [toDivInvMonoid : DivInvMonoid G] → (∀ (a : G), a⁻¹ * a = 1) → Group G
```

Per costruire un gruppo, si dà un `DivInvMonoid`, cioè un monoide con un inverso e una divisione, e un assioma: l'inverso è un inverso sinistro. La classe `Field` ha 54 campi, da `Zero.zero` agli assiomi dell'immersione dei numeri razionali. Nessuno dà 54 campi a mano. Le classi più grandi si costruiscono a partire da istanze più piccole, e la maggior parte dei campi ha un valore predefinito.

::: definition def:cls-algebraic-hierarchy (Gerarchia algebrica) {lean="none: a family of classes of Mathlib, not one declaration"}
La **gerarchia algebrica** di Mathlib è la famiglia di classi di algebra, come `Monoid`, `Group`, `Ring`, `Field` e `Module`. Ogni classe estende altre classi, e ogni proiezione a una classe genitrice è un'istanza. Così un'istanza di una classe dà le istanze di tutte le classi che si trovano al di sotto di essa.
:::

La gerarchia è un grafo, non un albero. Un anello estende un semianello e un gruppo additivo, e un campo estende un anello commutativo e un anello a divisioni. La @fig:cls-opening ne ha mostrato una parte, e i rombi della Sezione 4.4 derivano dai punti in cui due cammini si incontrano.

## Costruire un gruppo

Il costruttore di `Group` richiede più degli assiomi di A1, poiché richiede una divisione e le potenze. Mathlib ha funzioni che costruiscono un'istanza a partire da un breve elenco di assiomi. `Group.ofLeftAxioms` prende una moltiplicazione, un inverso e un uno, con tre assiomi:

```lean
#check @Group.ofLeftAxioms
```

```text
@Group.ofLeftAxioms : {G : Type u_1} →
  [inst : Mul G] →
    [inst_1 : Inv G] →
      [inst_2 : One G] →
        (∀ (a b c : G), a * b * c = a * (b * c)) → (∀ (a : G), 1 * a = a) → (∀ (a : G), a⁻¹ * a = 1) → Group G
```

Questi assiomi parlano dell'uno e dell'inverso solo a sinistra. Le leggi $a \cdot 1 = a$ e $a \cdot a^{-1} = 1$ ne seguono, e `Group.ofLeftAxioms` contiene quella dimostrazione. Con essa, un monoide diventa un gruppo quando ogni elemento ha un inverso sinistro.

::: proposition prop:cls-group-from-monoid (Un monoide con inversi sinistri è un gruppo) {lean="none: a definition of the text, F4.groupOfMonoid"}
Sia $G$ un monoide, e sia $i : G \to G$ una funzione con $i(a) \cdot a = 1$ per ogni $a$. Allora $G$ con l'inverso $i$ è un gruppo.
:::

::: proof
```lean
namespace F4
@[instance_reducible]
def groupOfMonoid {G : Type} [Monoid G] (inv : G → G) (h : ∀ a : G, inv a * a = 1) : Group G :=
  letI : Inv G := ⟨inv⟩
  Group.ofLeftAxioms mul_assoc one_mul h
end F4
```

La riga `letI` fa di `inv` l'istanza di `Inv G` per il resto del termine, così che `a⁻¹` nel tipo del terzo assioma significhi `inv a`. Gli assiomi sono `mul_assoc` e `one_mul` del monoide, e l'ipotesi `h`.
:::

L'attributo `@[instance_reducible]` dice a Lean che può sviluppare la definizione durante la ricerca di istanze, come fa con un'istanza. Senza di esso, Lean avverte che una definizione il cui tipo è una classe è semiriducibile. Una definizione come `groupOfMonoid` non è di per sé un'istanza, quindi la si usa con `letI` oppure in una dichiarazione `instance`. L'@exr:cls-zmod5 costruisce così un gruppo di cinque elementi, con ogni assioma dimostrato con `decide`.

## Spazi vettoriali

A1 ha definito uno spazio vettoriale come un insieme $V$ con un'addizione, una moltiplicazione scalare e otto assiomi (la @def:vector-space), e poi ha lasciato che gli scalari venissero da un campo qualsiasi (la @def:field). Mathlib non ha una classe `VectorSpace`. Ha `Module R M`, per un semianello `R` e un monoide additivo commutativo `M`:

```lean
#print Module
```

```text
class Module.{u, v} (R : Type u) (M : Type v) [Semiring R] [AddCommMonoid M] : Type (max u v)
number of parameters: 4
parents:
  Module.toDistribMulAction : DistribMulAction R M
fields:
  SMul.smul : R → M → M
  SemigroupAction.mul_smul : ∀ (x y : R) (b : M), (x * y) • b = x • y • b
  MulAction.one_smul : ∀ (b : M), 1 • b = b
  DistribMulAction.smul_zero : ∀ (a : R), a • 0 = 0
  DistribMulAction.smul_add : ∀ (a : R) (x y : M), a • (x + y) = a • x + a • y
  Module.add_smul : ∀ (r s : R) (x : M), (r + s) • x = r • x + s • x
  Module.zero_smul : ∀ (x : M), 0 • x = 0
constructor:
  Module.mk.{u, v} {R : Type u} {M : Type v} [Semiring R] [AddCommMonoid M] [toDistribMulAction : DistribMulAction R M]
    (add_smul : ∀ (r s : R) (x : M), (r + s) • x = r • x + s • x) (zero_smul : ∀ (x : M), 0 • x = 0) : Module R M
field notation resolution order:
  Module, DistribMulAction, MulAction, SemigroupAction, SMul
```

La classe non richiede un campo né un gruppo. La stessa classe dà i moduli su un anello, come i gruppi abeliani visti come moduli su `ℤ`, e gli spazi vettoriali. Uno spazio vettoriale su un campo `K` si scrive `[Field K] [AddCommGroup V] [Module K V]`: tre argomenti di istanza al posto di una definizione.

::: proposition prop:cls-module-is-vector-space (Un modulo su un campo è uno spazio vettoriale) {lean="none: eight lemmas of Mathlib, not one declaration"}
Sia $K$ un campo, $V$ un gruppo additivo commutativo, e `Module K V` un'istanza. Allora $V$ con la moltiplicazione scalare `•` soddisfa gli otto assiomi della @def:vector-space, con scalari in $K$ come nella @sec:other-fields.
:::

::: proof
Ogni assioma è un lemma di Mathlib, che la ricerca di istanze applica a `V`:

```lean
section
variable {K V : Type} [Field K] [AddCommGroup V] [Module K V]
example (u v : V) : u + v = v + u := add_comm u v
example (u v w : V) : u + v + w = u + (v + w) := add_assoc u v w
example (v : V) : v + 0 = v := add_zero v
example (v : V) : v + -v = 0 := add_neg_cancel v
example (v : V) : (1 : K) • v = v := one_smul K v
example (a b : K) (v : V) : (a * b) • v = a • b • v := mul_smul a b v
example (a : K) (u v : V) : a • (u + v) = a • u + a • v := smul_add a u v
example (a b : K) (v : V) : (a + b) • v = a • v + b • v := add_smul a b v
end
```

I primi quattro derivano da `AddCommGroup V`, e gli ultimi quattro da `Module K V`.
:::

Il lemma `add_comm` è enunciato per ogni magma additivo commutativo, e `smul_add` per ogni tipo con un'azione scalare distributiva. La ricerca di istanze trova il percorso da `AddCommGroup V` fino a queste piccole classi. Un lemma dimostrato una volta per la classe più piccola di cui ha bisogno si applica a ogni classe che vi si trova al di sopra. Questo è il motivo delle molte piccole classi della gerarchia.

::: check chk:cls-hierarchy
1. Quali campi devi dare a `Group.mk`?
2. Perché Mathlib ha `Module` e nessuna classe per gli spazi vettoriali?
3. Il lemma `add_comm` richiede un `AddCommMagma`. Come fa Lean a trovarne uno per uno spazio vettoriale `V`?
:::
