---
title: Esercizi
source: content/F7-type-theory/11-identity-types/exercises.md
source_hash: "eb2ee2ea"
translator: agent
reviewed_by: ""
---

::: exercise exr:idty-j-type {level=1}
Scrivi il tipo della costante J della @def:idty-j per $A = \mathbb{N}$ e il motivo $C\,x\,y\,p = \mathrm{Id}_{\mathbb{N}}(y, x)$. Di quale tipo deve essere un termine il caso base $c$?
:::

::: exercise exr:idty-sym {level=1}
Dimostra la simmetria ancora una volta per induzione sui cammini, usando la forma con base di J e il punto base $x$. Dai il motivo e il caso base, e verifica che $\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$ vale anche per questa definizione.
:::

::: exercise exr:idty-transport-refl {level=1}
Dimostra che $\mathrm{transport}^P(\mathrm{refl}_a, u) \equiv u$ per ogni famiglia $P$ e ogni $u : P\,a$. Quale regola della Sezione 11.2 usa il passo?
:::

::: exercise exr:idty-ap-refl {level=1}
Dimostra che $\mathrm{ap}_{\mathrm{id}}(p) = p$ per ogni cammino $p : \mathrm{Id}_A(x, y)$, per induzione sui cammini. L'equazione vale per $\equiv$ quando $p$ è una variabile?
:::

::: exercise exr:idty-assoc {level=2}
Definisci $\mathrm{trans}$ per induzione sul primo cammino, in modo che $\mathrm{trans}(\mathrm{refl}_x, q) \equiv q$, e dimostra l'associatività per questa definizione.
:::

::: exercise exr:idty-ap-trans {level=2}
Dimostra $\mathrm{ap}_f(\mathrm{trans}(p, q)) = \mathrm{trans}(\mathrm{ap}_f(p), \mathrm{ap}_f(q))$ per induzione su $p$ al posto di $q$, con $\mathrm{trans}$ come nella @prop:idty-trans. Che cosa non va nel caso base, e come lo sistemi?
:::

::: exercise exr:idty-k-uip {level=2}
Dimostra che l'assioma K per $A$ implica che $\mathrm{Id}(p, \mathrm{refl}_x)$ vale per ogni cappio $p : \mathrm{Id}_A(x, x)$. Poi ricava UIP per $A$ da questo fatto, senza K.
:::

::: exercise exr:idty-contr-prop {level=2}
Dimostra che un tipo contraibile è una proposizione: da $\mathrm{isContr}(A)$, costruisci un termine di $\mathrm{isProp}(A)$.
:::

::: exercise exr:idty-groupoid-left {level=3}
Sia $\mathrm{trans}'$ la transitività dell'@exr:idty-assoc, per induzione sul primo cammino. Dimostra tutte le leggi del @thm:idty-groupoid per $\mathrm{trans}'$. Quale legge vale ora per $\equiv$? Poi dimostra che $\mathrm{trans}(p, q) = \mathrm{trans}'(p, q)$ per tutti $p$ e $q$.
:::

::: exercise exr:idty-loops {level=3}
Dimostra il @thm:idty-k-uip nella sua forma in un punto: per $x : A$, l'assioma K vale in $x$ per tutte le famiglie se e solo se ogni cappio in $x$ è uguale a $\mathrm{refl}_x$. Dimostra inoltre che, se questo vale in ogni punto, segue UIP per $A$.
:::

::: exercise exr:idty-bool-equivs-tt {level=3}
Dimostra la @prop:idty-bool-equivs nella teoria dei tipi, con $\mathrm{Bool} \simeq \mathrm{Bool}$ come nella @def:idty-equivalence e con l'estensionalità funzionale. Indica dove usi che $\mathrm{biinv}(f)$ è una proposizione.
:::

::: exercise exr:idty-not-lean-general {level=3 lean=true}
Generalizza il @thm:idty-not-lean: sia `α : Type` con un'equivalenza `e : α ≃ α` con `e ≠ Equiv.refl α`, e sia `ua` tale che `Equiv.cast (ua e) = e` per ogni `e`. Dimostra `False`, su carta e in Lean.
:::

::: lean exr:idty-not-lean-general
:::

::: exercise exr:idty-groupoid-interpretation {level=4}
Leggi [@hofmann1998]. Per un tipo chiuso interpretato come gruppoide $G$, scrivi l'interpretazione di $\mathrm{Id}$, di $\mathrm{refl}$ e di J, e verifica la regola di calcolo di J. Poi mostra che UIP non vale per l'universo.
:::

::: exercise exr:idty-hott-paths {level=4}
Siano $p : \mathrm{Id}_A(a, b)$ e $c : A$, e sia $q$ un cammino di $\mathrm{Id}_A(c, a)$, di $\mathrm{Id}_A(a, c)$ e di $\mathrm{Id}_A(a, a)$ nei tre casi. Dimostra le tre uguaglianze $\mathrm{transport}^{\lambda x.\,\mathrm{Id}(c, x)}(p, q) = \mathrm{trans}(q, p)$, $\mathrm{transport}^{\lambda x.\,\mathrm{Id}(x, c)}(p, q) = \mathrm{trans}(\mathrm{sym}(p), q)$ e $\mathrm{transport}^{\lambda x.\,\mathrm{Id}(x, x)}(p, q) = \mathrm{trans}(\mathrm{sym}(p), \mathrm{trans}(q, p))$. Confronta con la Sezione 2.11 di [@hottbook2013].
:::

::: exercise exr:idty-compute-laws {level=2 compute=true}
Esegui `idty -laws`, e spiega perché la traccia di `trans_refl` inizia con `δ trans` mentre le altre iniziano con due passi β. Poi verifica la regola di calcolo di `sym` come teorema: controlla il termine `λ(α : Type). λ(x : α). Id.refl (Id α x x) (Id.refl α x)` rispetto al tipo `Π(α : Type). Π(x : α). Id (Id α x x) (sym α x x (Id.refl α x)) (Id.refl α x)` con `idty -check` e `-type`, e leggi la traccia.
:::

::: exercise exr:idty-compute-whnf {level=2 compute=true}
Con `idty -whnf`, calcola `transport Nat (λ(n : Nat). Id Nat n n) 2 2 (Id.refl Nat 2) (Id.refl Nat 2)`, `trans Nat 1 1 1 (Id.refl Nat 1) (Id.refl Nat 1)` e `ap Nat Bool (λ(n : Nat). Bool.true) 3 3 (Id.refl Nat 3)`. Conta i passi di ciascuno, e spiega perché l'ultimo risultato contiene ancora un redex β.
:::

::: exercise exr:idty-lean-transport {level=2 lean=true}
In Lean, definisci `transport P h u` con `Eq.rec` usando il motivo `fun x _ => P x`. Dimostra `transport P rfl u = u` con `rfl`, dimostra la seconda legge della @prop:idty-transport, e mostra che `transport P h u = h ▸ u` vale con `rfl`.
:::

::: lean exr:idty-lean-transport
:::

::: exercise exr:idty-lean-bool {level=2 lean=true}
In Lean, usa `Equiv.ext` e il teorema `bool_equivs` della Sezione 11.7 per dimostrare che `e.trans e = Equiv.refl Bool` per ogni `e : Bool ≃ Bool`. Che cosa dice questo sui due cappi della @fig:idty-bool?
:::

::: lean exr:idty-lean-bool
:::
