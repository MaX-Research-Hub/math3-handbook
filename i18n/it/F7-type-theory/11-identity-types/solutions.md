---
title: Soluzioni
source: content/F7-type-theory/11-identity-types/solutions.md
source_hash: "d0a57805"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:idty-why
1. L'equazione $n + 0 = n$. L'addizione fa ricorsione sul secondo argomento, quindi $n + 0$ si riduce a $n$ mediante un passo ι, e i due membri sono convertibili. Il termine $0 + n$ resta bloccato quando $n$ è una variabile.
2. Il motivo `fun x _ => P x`, che ignora la dimostrazione e dà il tipo della fibra in `x`.
:::

::: answer chk:idty-rules
1. $C\,x\,y\,p = \mathrm{Id}_A(y, x)$, con il caso base $\lambda x.\,\mathrm{refl}_x$, come nella @prop:idty-symm.
2. In `Prop` le due dimostrazioni di un'equazione sarebbero uguali per l'irrilevanza delle dimostrazioni in Lean, e l'eliminazione in `Type` richiederebbe la regola del Capitolo 10. In `Type`, due termini di `Id α x y` possono essere diversi, come richiedono i cammini di questo capitolo, e `Id.rec.{1}` elimina in `Type` senza regole speciali.
:::

::: answer chk:idty-groupoid
1. $\mathrm{trans}(p, \mathrm{refl})$ si riduce a $p$ per la regola di calcolo. Il termine $\mathrm{trans}(\mathrm{refl}, p)$ resta bloccato, poiché l'eliminatore attende $p$.
2. È $u$. Per induzione su $p$, $\mathrm{transport}^{\lambda x.\,B}(p, u) = u$, poiché in $\mathrm{refl}$ entrambi i membri sono $u$.
:::

::: answer chk:idty-uip
1. $\lambda w\,q.\,\Pi p{:}\mathrm{Id}_A(x, w).\,\mathrm{Id}(p, q)$, con il punto base $x$.
2. Sei, uno per ciascuna biiezione di un insieme con tre elementi.
:::

::: answer chk:idty-homotopy
1. Il centro è $\star$, l'unico costruttore di $\mathrm{Unit}$. Per ogni $x : \mathrm{Unit}$, l'induzione su $x$ riduce il cammino a $\mathrm{Id}(\star, \star)$, che ha $\mathrm{refl}_\star$.
2. A `true`. La sua prima componente è $\mathrm{transport}^{\lambda X.\,X}(\mathrm{refl}_{\mathrm{Bool}}, \cdot)$, che è l'identità per la regola di calcolo.
:::

::: answer chk:idty-lean
1. L'ipotesi in `Equiv.refl Bool` è `Equiv.cast rfl = Equiv.refl Bool`, che è vera con `rfl`. Non ne segue nessuna contraddizione, poiché i due membri coincidono.
2. Sì. L'univalenza dà anche due elementi di $\mathrm{Bool} \simeq \mathrm{Bool}$, e fa sì che $\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$ abbia due elementi. Il conflitto con Lean viene da `Bool = Bool` in `Prop`, non dal numero di elementi.
:::

## Soluzioni

::: solution exr:idty-j-type
Il tipo è
$$ \Pi C{:}(\Pi x\,y{:}\mathbb{N}.\,\mathrm{Id}_{\mathbb{N}}(x, y) \to \mathrm{Type}).\,(\Pi x{:}\mathbb{N}.\,C\,x\,x\,\mathrm{refl}_x) \to \Pi x\,y{:}\mathbb{N}.\,\Pi p{:}\mathrm{Id}_{\mathbb{N}}(x, y).\,C\,x\,y\,p, $$
con $A$ posto uguale a $\mathbb{N}$. Per il motivo dato, $c$ deve essere un termine di $\Pi x{:}\mathbb{N}.\,\mathrm{Id}_{\mathbb{N}}(x, x)$, e $\lambda x.\,\mathrm{refl}_x$ lo è. Il risultato ha tipo $\Pi x\,y\,p.\,\mathrm{Id}_{\mathbb{N}}(y, x)$, la simmetria su $\mathbb{N}$.
:::

::: solution exr:idty-sym
Fissiamo $x$. La forma con punto base richiede un motivo $C\,w\,q$ per $w : A$ e $q : \mathrm{Id}_A(x, w)$. Prendiamo $C\,w\,q = \mathrm{Id}_A(w, x)$. Il caso base $C\,x\,\mathrm{refl}_x = \mathrm{Id}_A(x, x)$ ha il termine $\mathrm{refl}_x$. Quindi $\mathrm{sym}(q)$ è l'eliminatore applicato a $\mathrm{refl}_x$ e $q$, e la regola di calcolo della forma con punto base dà $\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$. È il termine `sym` di `examples/F7/idty`, la cui definizione è un unico `Id.rec.{1}`.
:::

::: solution exr:idty-transport-refl
Per la @def:idty-transport, $\mathrm{transport}^P(p, u)$ è l'induzione sui cammini con punto base su $p$ con motivo $\lambda y\,p.\,P\,y$ e caso base $u$. In $p = \mathrm{refl}_a$ la regola di calcolo della forma con punto base (Sezione 11.2) dà subito $u$. Nel kernel questa è la traccia `δ transport, β, β, β, β, β, β, ι Id.rec` della Sezione 11.2: il passo δ e i sei passi β espandono la definizione, e il passo ι è la regola di calcolo.
:::

::: solution exr:idty-ap-refl
Usiamo l'induzione sui cammini con motivo $C\,x\,y\,p = \mathrm{Id}(\mathrm{ap}_{\mathrm{id}}(p), p)$. In $\mathrm{refl}_x$ la regola di calcolo dà $\mathrm{ap}_{\mathrm{id}}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$, quindi il caso base è $\mathrm{refl}_{\mathrm{refl}_x}$. Per una variabile $p$ il termine $\mathrm{ap}_{\mathrm{id}}(p)$ resta bloccato, poiché J attende la premessa principale, quindi l'equazione non vale per $\equiv$. Serve il cammino.
:::

::: solution exr:idty-assoc
Usiamo l'induzione su $p$ con motivo $C\,x\,y\,p = \Pi z{:}A.\,\mathrm{Id}_A(y, z) \to \mathrm{Id}_A(x, z)$ e caso base $\lambda z\,q.\,q$. Quindi $\mathrm{trans}'(\mathrm{refl}_y, q) \equiv q$. Per l'associatività, usiamo di nuovo l'induzione su $p$, con $q : \mathrm{Id}_A(y, w)$ e $r : \mathrm{Id}_A(w, z)$ legati nel motivo, che enuncia $\mathrm{trans}'(\mathrm{trans}'(p, q), r) = \mathrm{trans}'(p, \mathrm{trans}'(q, r))$ per ogni $w$, $z$, $q$ e $r$. In $p = \mathrm{refl}_y$ entrambi i membri si riducono a $\mathrm{trans}'(q, r)$, quindi $\lambda w\,z\,q\,r.\,\mathrm{refl}_{\mathrm{trans}'(q, r)}$ lo dimostra. La dimostrazione è lo specchio della legge 4 del @thm:idty-groupoid.
:::

::: solution exr:idty-ap-trans
Nel caso base $p = \mathrm{refl}_x$, l'obiettivo è $\mathrm{ap}_f(\mathrm{trans}(\mathrm{refl}_x, q)) = \mathrm{trans}(\mathrm{refl}_{f\,x}, \mathrm{ap}_f(q))$. Nessuno dei due membri si riduce, poiché $\mathrm{trans}$ calcola solo sul secondo cammino, quindi $\mathrm{refl}$ non è una dimostrazione. Per rimediare, sia $\lambda_q : \mathrm{trans}(\mathrm{refl}, q) = q$ la legge di unità sinistra del @thm:idty-groupoid. Allora $\mathrm{ap}$ della funzione $\mathrm{ap}_f$ su $\lambda_q$ dà un cammino dal membro di sinistra a $\mathrm{ap}_f(q)$, e $\mathrm{sym}(\lambda_{\mathrm{ap}_f(q)})$ prosegue verso il membro di destra. La loro composizione dimostra il caso base. L'induzione su $q$, come nella @prop:idty-ap, evita questo lavoro.
:::

::: solution exr:idty-k-uip
Prendiamo la famiglia $C\,p = \mathrm{Id}(p, \mathrm{refl}_x)$ sui cappi in $x$. Il suo caso $C\,\mathrm{refl}_x$ ha $\mathrm{refl}_{\mathrm{refl}_x}$, quindi K dà $\Pi p.\,\mathrm{Id}(p, \mathrm{refl}_x)$. Per UIP, siano $p, q : \mathrm{Id}_A(x, y)$. Per induzione con punto base su $q$ con punto base $x$ e motivo $\lambda w\,q.\,\Pi p{:}\mathrm{Id}_A(x, w).\,\mathrm{Id}(p, q)$, basta dimostrare $\Pi p{:}\mathrm{Id}_A(x, x).\,\mathrm{Id}(p, \mathrm{refl}_x)$, che è il fatto dimostrato prima. K serve solo per quel fatto.
:::

::: solution exr:idty-contr-prop
Sia $(c, h)$ un termine di $\mathrm{isContr}(A)$, quindi $h\,x : \mathrm{Id}(c, x)$ per ogni $x$. Per $x, y : A$, il cammino $\mathrm{trans}(\mathrm{sym}(h\,x), h\,y)$ va da $x$ a $c$ e poi a $y$. Quindi $\lambda x\,y.\,\mathrm{trans}(\mathrm{sym}(h\,x), h\,y)$ è un termine di $\mathrm{isProp}(A)$.
:::

::: solution exr:idty-groupoid-left
Con $\mathrm{trans}'(\mathrm{refl}, q) \equiv q$, la legge di unità sinistra vale per $\equiv$, e $\mathrm{refl}_q$ la dimostra. La legge di unità destra $\mathrm{trans}'(p, \mathrm{refl}) = p$ richiede l'induzione su $p$: in $\mathrm{refl}$ entrambi i membri sono $\mathrm{refl}$. Le leggi di inverso e $\mathrm{sym}(\mathrm{sym}(p)) = p$ si dimostrano per induzione su $p$, come nel @thm:idty-groupoid, poiché $\mathrm{sym}$ e $\mathrm{trans}'$ calcolano entrambi in $\mathrm{refl}$. L'associatività è l'@exr:idty-assoc. Per $\mathrm{trans}(p, q) = \mathrm{trans}'(p, q)$, usiamo l'induzione su $q$ e poi su $p$: il membro di sinistra diventa $p$, e il membro di destra diventa $\mathrm{trans}'(p, \mathrm{refl})$, che è $\mathrm{refl}$ quando $p$ è $\mathrm{refl}$. Quindi entrambi i membri sono $\mathrm{refl}$ nell'ultimo caso base.
:::

::: solution exr:idty-loops
Supponiamo che K valga in $x$ per tutte le famiglie. Per la famiglia $C\,p = \mathrm{Id}(p, \mathrm{refl}_x)$ dà un cammino da ogni cappio a $\mathrm{refl}_x$, come nell'@exr:idty-k-uip. Viceversa, sia $u_p : \mathrm{Id}(\mathrm{refl}_x, p)$ per ogni cappio $p$, la forma simmetrica dell'ipotesi. Per $C$ e $c : C\,\mathrm{refl}_x$, il termine $\mathrm{transport}^C(u_p, c)$ ha tipo $C\,p$, quindi K vale in $x$. Se l'ipotesi vale in ogni punto, la seconda metà dell'@exr:idty-k-uip dà UIP per $A$, poiché il suo punto base $x$ è arbitrario.
:::

::: solution exr:idty-bool-equivs-tt
Un'equivalenza è una coppia $(f, b)$ con $b : \mathrm{biinv}(f)$. Prima di tutto, $f\,\mathrm{true}$ e $f\,\mathrm{false}$ sono diversi. Un cammino $\mathrm{Id}(f\,\mathrm{true}, f\,\mathrm{false})$ dà, con $\mathrm{ap}_g$ per l'inverso sinistro $g$ e con i cammini di $b$, un cammino $\mathrm{Id}(\mathrm{true}, \mathrm{false})$. Il trasporto nella famiglia che manda `true` in $\mathrm{Unit}$ e `false` in $\mathrm{Empty}$ trasforma questo cammino in un termine di $\mathrm{Empty}$. In secondo luogo, per casi su $f\,\mathrm{true}$ e $f\,\mathrm{false}$, restano due casi, e in ciascuno $f$ coincide con $\mathrm{id}$ o con $\mathrm{not}$ in entrambi i punti. Per induzione su $\mathrm{Bool}$ coincide in ogni punto, e l'estensionalità funzionale dà un cammino $\mathrm{Id}(f, \mathrm{id})$ o $\mathrm{Id}(f, \mathrm{not})$. Per ottenere un cammino tra le coppie, trasportiamo $b$ lungo quel cammino e confrontiamolo con la seconda componente dell'equivalenza identità o della negazione. Qui il fatto che $\mathrm{biinv}(\mathrm{id})$ e $\mathrm{biinv}(\mathrm{not})$ sono proposizioni dà il cammino. Infine, le due equivalenze sono diverse, poiché un cammino tra loro darebbe, con $\mathrm{ap}$, un cammino $\mathrm{Id}(\mathrm{true}, \mathrm{false})$, che si confuta come prima.
:::

::: solution exr:idty-not-lean-general
Per l'irrilevanza delle dimostrazioni `ua e` e `rfl` sono la stessa dimostrazione di `α = α`, quindi l'ipotesi in `e` dice `Equiv.cast rfl = e`, cioè `Equiv.refl α = e`, contro `e ≠ Equiv.refl α`. Lean 4.36.0 con Mathlib verifica:

```lean
theorem not_univalence {α : Type} (e : α ≃ α) (he : e ≠ Equiv.refl α)
    (ua : (α ≃ α) → α = α) (h : ∀ e, Equiv.cast (ua e) = e) : False :=
  he (proof_irrel (ua e) rfl ▸ h e : Equiv.cast rfl = e).symm
```

Il @thm:idty-not-lean è il caso `α = Bool` e `e = notEquiv`, con `refl_ne_not` per `he`.
:::

::: solution exr:idty-groupoid-interpretation
Un tipo chiuso è un gruppoide $G$, un termine chiuso è un oggetto, e $\mathrm{Id}_G(a, b)$ è il gruppoide discreto delle frecce da $a$ a $b$, con $\mathrm{refl}_a = 1_a$. Un motivo $C$ su $x, y : G$ e $p : \mathrm{Id}(x, y)$ è un funtore sul gruppoide delle terne $(x, y, p)$, e $c$ dà un oggetto $c\,x$ di $C(x, x, 1_x)$ per ogni $x$. Per una freccia $p : a \to b$, la coppia $(1_a, p)$ è una freccia da $(a, a, 1_a)$ a $(a, b, p)$, e $\mathrm{J}_C(c, a, b, p)$ è l'immagine di $c\,a$ attraverso $C(1_a, p)$. In $p = 1_a$ questa freccia è l'identità, e il funtore la manda nell'identità, quindi $\mathrm{J}_C(c, a, a, 1_a) = c\,a$: la regola di calcolo vale. Per l'universo degli insiemi e delle biiezioni, le due biiezioni di un insieme con due elementi sono due frecce da $\mathrm{Bool}$ a sé stesso. Sono due elementi di $\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$, e il gruppoide discreto non ha frecce tra loro, quindi UIP non vale.
:::

::: solution exr:idty-hott-paths
Ogni cammino si dimostra per induzione su $p$, e in $p = \mathrm{refl}_a$ il membro di sinistra si riduce a $q$ per la @prop:idty-transport. Per il primo, il membro di destra $\mathrm{trans}(q, \mathrm{refl}_a)$ si riduce a $q$, e $\mathrm{refl}_q$ lo dimostra. Per il secondo, il membro di destra $\mathrm{trans}(\mathrm{sym}(\mathrm{refl}_a), q)$ si riduce a $\mathrm{trans}(\mathrm{refl}_a, q)$, poiché $\mathrm{sym}(\mathrm{refl}_a) \equiv \mathrm{refl}_a$; questo termine resta bloccato, e la legge di unità sinistra del @thm:idty-groupoid dà il cammino. Per il terzo, il membro di destra si riduce a $\mathrm{trans}(\mathrm{refl}_a, q)$, e di nuovo la legge di unità sinistra conclude. Il libro HoTT dimostra gli stessi tre cammini nel Lemma 2.11.2, con la composizione scritta nell'ordine dei diagrammi.
:::

::: solution exr:idty-compute-laws
La dimostrazione di `trans_refl` è `Id.refl` del cammino, non un'induzione, quindi il suo controllo confronta $\mathrm{trans}(p, \mathrm{refl})$ con $p$ subito, e il primo passo espande `trans`. Le altre dimostrazioni sono `Id.rec.{1}` con un motivo, e il caso base deve coincidere con il motivo applicato al punto base e a `Id.refl α x`, e per questo servono due passi β. Il controllo della regola di calcolo di `sym` stampa

```text
Π(α : Type). Π(x : α). Id (Id α x x) (Id.refl α x) (Id.refl α x) ≡ Π(α : Type). Π(x : α). Id (Id α x x) (sym α x x (Id.refl α x)) (Id.refl α x) by δ sym, β, β, β, β, ι Id.rec
```

seguito dalla riga `⊢` con il termine e il suo tipo. Il kernel espande `sym`, gli dà i suoi quattro argomenti, e un passo ι di `Id.rec` lo riduce a `Id.refl α x`.
:::

::: solution exr:idty-compute-whnf
I tre comandi stampano

```text
Id.refl Nat 2
δ transport, β, β, β, β, β, β, ι Id.rec
Id.refl Nat 1
δ trans, β, β, β, β, β, β, ι Id.rec
Id.refl Bool ((λ(n : Nat). Bool.true) 3)
δ ap, β, β, β, β, β, β, ι Id.rec
```

Ciascuno richiede un passo δ, sei passi β per i sei argomenti, e un passo ι, otto passi in tutto. L'ultimo risultato è in forma normale debole, poiché in testa ha il costruttore `Id.refl`. La riduzione si ferma alla testa e non riduce l'argomento `(λ(n : Nat). Bool.true) 3`, che è $\mathrm{Bool.true}$ con un ulteriore passo β.
:::

::: solution exr:idty-lean-transport
Lean 4.36.0 con Mathlib verifica:

```lean
universe u v

def transport {α : Sort u} (P : α → Sort v) {a b : α} (h : a = b) (u : P a) : P b :=
  Eq.rec (motive := fun x _ => P x) u h

example {α : Sort u} (P : α → Sort v) (a : α) (u : P a) : transport P rfl u = u := rfl

theorem transport_trans {α : Sort u} (P : α → Sort v) {a b c : α} (h : a = b) (k : b = c)
    (u : P a) : transport P (h.trans k) u = transport P k (transport P h u) := by
  cases h; cases k; rfl

example {α : Sort u} (P : α → Sort v) {a b : α} (h : a = b) (u : P a) :
    transport P h u = h ▸ u := rfl
```

Il primo `rfl` è la regola ι di `Eq.rec`. Per la seconda legge, `cases` fa l'induzione sui cammini su `h` e poi su `k`, e dopo entrambi i passi i due membri sono `u`.
:::

::: solution exr:idty-lean-bool
Lean 4.36.0 con Mathlib verifica, con `notEquiv` e `bool_equivs` come nella Sezione 11.7:

```lean
theorem trans_self (e : Bool ≃ Bool) : e.trans e = Equiv.refl Bool := by
  rcases bool_equivs e with rfl | rfl <;> exact Equiv.ext fun b => by cases b <;> rfl
```

Quindi ciascuna delle due equivalenze è la propria inversa, e il gruppo delle equivalenze di `Bool` è il gruppo con due elementi. Nella teoria omotopica dei tipi, per l'univalenza, lo stesso vale per i cappi: $\mathrm{trans}(\mathrm{ua}(\mathrm{not}), \mathrm{ua}(\mathrm{not})) = \mathrm{refl}$, quindi due giri del cappio $\mathrm{ua}(\mathrm{not})$ della @fig:idty-bool danno il cappio banale.
:::
