---
title: "I tipi come spazi"
source: content/F7-type-theory/11-identity-types/06-idty-homotopy.md
source_hash: "ad1ffdf3"
translator: agent
reviewed_by: ""
---

Le leggi del gruppoide della Sezione 11.3 valgono a meno di cammini, e questi cammini tra cammini hanno le loro leggi, un livello più in alto. Leggiamo un tipo come uno spazio, un termine come un punto e un cammino come un cammino nello spazio. Allora un cammino tra cammini è un'omotopia, come nella @fig:idty-opening, e i livelli continuano senza fine. In questa lettura un tipo è un ∞-gruppoide, e il modello dei gruppoidi della Sezione 11.4 conserva solo il primo livello. La lettura classifica i tipi secondo il livello a cui i loro cammini smettono di portare informazione.

::: definition def:idty-contractible (Tipi contraibili, proposizioni e insiemi)
Un tipo $A$ è un **tipo contraibile** se ha un termine di
$$ \mathrm{isContr}(A) = \Sigma c{:}A.\,\Pi x{:}A.\,\mathrm{Id}_A(c, x). $$
È una proposizione se ha un termine di $\mathrm{isProp}(A) = \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y)$, e un insieme se ha un termine di $\mathrm{isSet}(A) = \Pi x\,y{:}A.\,\mathrm{isProp}(\mathrm{Id}_A(x, y))$.
:::

::: lean def:idty-contractible
:::

Un tipo contraibile ha un punto a meno di cammino, con il centro $c$ e un cammino verso ogni punto. Una proposizione ha al massimo un punto a meno di cammino, quindi una proposizione che ha un punto è contraibile. Un insieme è un tipo i cui tipi identità sono proposizioni. Quindi $\mathrm{isSet}(A)$ è UIP per $A$, nella forma della @def:idty-uip. Sono i primi tre h-livelli: $A$ ha livello $n + 1$ quando ogni tipo identità $\mathrm{Id}_A(x, y)$ ha livello $n$, e i tipi contraibili hanno livello 0. La @fig:idty-hlevels disegna i tre livelli. Per il teorema di Hedberg, `Nat` e `Bool` sono insiemi, mentre l'universo del modello dei gruppoidi non lo è.

::: figure fig:idty-hlevels {fig=f7-idty-hlevels width=1.0}
I primi tre h-livelli. Un tipo contraibile è un punto con un cammino verso ogni punto. Una proposizione, come il tipo vuoto o un singolo punto, è contraibile appena ha un punto. Un insieme può avere molti punti, e tra due punti c'è al massimo un cammino a meno di un'omotopia. Un tipo che sta fuori dai tre livelli, come l'universo del modello dei gruppoidi, ha due cappi diversi in un punto.
:::

Una funzione tra spazi che ha un inverso a meno di omotopia è un'equivalenza. In teoria dei tipi l'inverso deve venire con i suoi cammini, e la forma di questi dati conta.

::: definition def:idty-equivalence (Applicazioni bi-invertibili ed equivalenze)
Una funzione $f : A \to B$ è un'**applicazione bi-invertibile** se ha un termine di
$$ \mathrm{biinv}(f) = (\Sigma g{:}B \to A.\,\Pi x{:}A.\,\mathrm{Id}(g\,(f\,x), x)) \times (\Sigma h{:}B \to A.\,\Pi y{:}B.\,\mathrm{Id}(f\,(h\,y), y)). $$
Il tipo delle equivalenze è $A \simeq B = \Sigma f{:}A \to B.\,\mathrm{biinv}(f)$.
:::

::: lean def:idty-equivalence
:::

La definizione chiede un inverso sinistro $g$ e un inverso destro $h$, che possono essere diversi. Allora, a meno di cammini, $g\,y = g\,(f\,(h\,y)) = h\,y$ per ogni $y$, quindi ciascuno dei due è un inverso da entrambi i lati a meno di cammini. Un inverso con entrambi i cammini dà le stesse equivalenze, ma il suo tipo in generale non è una proposizione. Con l'estensionalità funzionale, il tipo $\mathrm{biinv}(f)$ è una proposizione, quindi un'equivalenza è $f$ con una proprietà e senza struttura aggiuntiva [@hottbook2013, Capitolo 4]. L'identità di $A$ è un'equivalenza, con $g = h = \mathrm{id}$ e i cammini $\mathrm{refl}$.

In Lean questa nozione è la struttura `Equiv` di Mathlib, scritta `α ≃ β`, con i campi `toFun`, `invFun`, `left_inv` e `right_inv`: un inverso con entrambe le equazioni. Poiché lì le equazioni stanno in `Prop`, la scelta della forma non fa differenza.

## L'assioma di univalenza

Un cammino tra due tipi dà un'equivalenza. Sia $\mathrm{Type}$ un universo. Per $A, B : \mathrm{Type}$, definiamo
$$ \mathrm{idtoeqv} : \mathrm{Id}_{\mathrm{Type}}(A, B) \to A \simeq B $$
per induzione sui cammini: in $\mathrm{refl}_A$ dà l'equivalenza identità di $A$. A meno di cammini, la sua prima componente in $p$ è $\mathrm{transport}^{\lambda X.\,X}(p, \cdot)$, la funzione che in Lean è `cast`.

::: definition def:idty-univalence (L'assioma di univalenza)
L'**assioma di univalenza** per un universo $\mathrm{Type}$ afferma che $\mathrm{idtoeqv}$ è un'equivalenza per tutti gli $A, B : \mathrm{Type}$. Il suo inverso si scrive $\mathrm{ua} : A \simeq B \to \mathrm{Id}_{\mathrm{Type}}(A, B)$.
:::

::: lean def:idty-univalence
:::

Quindi l'univalenza afferma $\mathrm{Id}_{\mathrm{Type}}(A, B) \simeq (A \simeq B)$: i cammini tra tipi sono la stessa cosa delle equivalenze. La @fig:idty-univalence disegna le due applicazioni. Voevodsky propose l'assioma, e con esso una teoria dei tipi in cui le strutture equivalenti sono uguali e tutte le costruzioni rispettano l'equivalenza.

::: figure fig:idty-univalence {fig=f7-idty-univalence width=1.0}
L'assioma di univalenza. A sinistra il tipo dei cammini da $A$ a $B$ nell'universo, a destra il tipo delle equivalenze. L'applicazione $\mathrm{idtoeqv}$ va verso destra e manda $\mathrm{refl}_A$ nell'identità. L'applicazione $\mathrm{ua}$ va verso sinistra. Le due composizioni sono l'identità a meno di cammini. I punti mostrano il caso $A = B = \mathrm{Bool}$, dove ogni lato ha due termini.
:::

L'univalenza risolve la questione dell'estensionalità funzionale della Sezione 11.5.

::: theorem thm:idty-ua-funext (L'univalenza implica l'estensionalità funzionale) {lean="none: univalence is false in Lean, so the statement in Lean is empty"}
Nella teoria dei tipi di Martin-Löf con tipi Π, tipi Σ, tipi identità e un universo $\mathrm{Type}$ che soddisfa l'assioma di univalenza, l'estensionalità funzionale vale per tutte le funzioni $f, g : \Pi x{:}A.\,B\,x$ con $A : \mathrm{Type}$ e $B : A \to \mathrm{Type}$. La dimostrazione è dovuta a Voevodsky [@hottbook2013, Sezione 4.9].
:::

Awodey e Warren diedero la lettura omotopica delle regole: interpretarono i tipi identità in una categoria modello, dove il tipo identità è un oggetto dei cammini nel senso della teoria dell'omotopia [@awodey2009]. L'assioma di univalenza è compatibile con le regole. Voevodsky costruì un modello negli insiemi simpliciali di Kan con universi univalenti, poi messo per iscritto da Kapulkin e Lumsdaine [@kapulkin2021]. La sua dimostrazione usa la teoria degli insiemi classica con cardinali inaccessibili. Cohen, Coquand, Huber e Mörtberg diedero una teoria dei tipi cubica, con un modello negli insiemi cubici in una metateoria costruttiva [@cohen2018]. In questa teoria l'estensionalità funzionale e l'univalenza sono teoremi, e un cammino è una funzione da un intervallo. La **teoria dei tipi omotopica** è lo studio della teoria dei tipi di Martin-Löf con l'univalenza, e più tardi con i tipi induttivi superiori, letta in modo omotopico come in questa sezione [@hottbook2013].

## Equivalenze tra tipi finiti

Per i tipi finiti le equivalenze si possono elencare. Il pacchetto `examples/F7/idty` le conta.

::: algorithm alg:idty-equivs (Le equivalenze tra piccoli tipi finiti)
Ingressi: le dimensioni $n$ e $m$. Uscita: le applicazioni bi-invertibili $\mathrm{Fin}\,n \to \mathrm{Fin}\,m$, con il loro numero e il numero di tutte le applicazioni.

1. Elenca le $m^n$ applicazioni $\mathrm{Fin}\,n \to \mathrm{Fin}\,m$ come liste di valori.
2. Per ogni applicazione $f$, cerca tra le $n^m$ applicazioni $g : \mathrm{Fin}\,m \to \mathrm{Fin}\,n$ un inverso sinistro, con $g\,(f\,i) = i$ per ogni $i$, e un inverso destro, con $f\,(g\,j) = j$ per ogni $j$.
3. Tieni $f$ quando ha entrambi.
:::

::: lean alg:idty-equivs
:::

L'esempio `Example_equivs` stampa le quattro applicazioni $\mathrm{Bool} \to \mathrm{Bool}$, con `false` come 0 e `true` come 1, e poi i conteggi $k/M$ per $n, m \le 3$:

```text
const false [0 0] left inverse false right inverse false
id          [0 1] left inverse true right inverse true
not         [1 0] left inverse true right inverse true
const true  [1 1] left inverse false right inverse false
n = 0: 1/1 0/1 0/1 0/1
n = 1: 0/0 1/1 0/2 0/3
n = 2: 0/0 0/1 2/4 0/9
n = 3: 0/0 0/1 0/8 6/27
```

I conteggi sono $n!$ sulla diagonale e 0 altrove, come verifica il test `TestEquivCounts` fino a 4. Quindi $\mathrm{Bool} \simeq \mathrm{Bool}$ ha due elementi, e per l'univalenza $\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$ ha due elementi a meno di cammini, come nel modello dei gruppoidi. La Sezione 11.7 ne ricava una dimostrazione che Lean confuta l'univalenza.

::: check chk:idty-homotopy
1. Indica il centro e i cammini che rendono $\mathrm{Unit}$ contraibile.
2. Dove manda $\mathrm{idtoeqv}(\mathrm{refl}_{\mathrm{Bool}})$ il valore `true`?
:::
