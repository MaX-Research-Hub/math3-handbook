---
title: "UIP e assioma K"
source: content/F7-type-theory/11-identity-types/04-idty-uip.md
source_hash: "74a1dd12"
translator: agent
reviewed_by: ""
---

La Sezione 11.1 chiedeva se due dimostrazioni della stessa equazione sono uguali. Per il tipo identità di Martin-Löf la domanda ha due forme standard.

::: definition def:idty-uip (UIP e assioma K)
L'**unicità delle dimostrazioni di identità** per un tipo $A$ è l'enunciato
$$ \Pi x\,y{:}A.\,\Pi p\,q{:}\mathrm{Id}_A(x, y).\,\mathrm{Id}_{\mathrm{Id}_A(x, y)}(p, q). $$
L'**assioma K** per $A$ è l'enunciato che per ogni $x : A$ e ogni famiglia $C : \mathrm{Id}_A(x, x) \to \mathrm{Type}$,
$$ C\,\mathrm{refl}_x \to \Pi p{:}\mathrm{Id}_A(x, x).\,C\,p. $$
:::

::: lean def:idty-uip
:::

L'assioma K, dovuto a Streicher, è un principio di induzione per i cappi: per dimostrare una proprietà di ogni cappio in $x$, basta dimostrarla per $\mathrm{refl}_x$. È la regola che J non dà, come diceva la @fig:idty-j, poiché il motivo di K fissa entrambi gli estremi. UIP afferma che il tipo identità di $A$ ha al massimo un elemento a meno di un cammino.

::: theorem thm:idty-k-uip (K e UIP sono equivalenti)
Per ogni tipo $A$, l'assioma K per $A$ vale se e solo se vale UIP per $A$.
:::

::: proof
Supponiamo K. Fissiamo $x$ e dimostriamo $\Pi p{:}\mathrm{Id}_A(x, y).\,\mathrm{Id}(p, q)$ per ogni $y$ e $q : \mathrm{Id}_A(x, y)$, per induzione sui cammini con base applicata a $q$ con punto base $x$. Il caso base è $\Pi p{:}\mathrm{Id}_A(x, x).\,\mathrm{Id}(p, \mathrm{refl}_x)$. È K per la famiglia $C\,p = \mathrm{Id}(p, \mathrm{refl}_x)$, il cui caso $C\,\mathrm{refl}_x$ ha il termine $\mathrm{refl}_{\mathrm{refl}_x}$.

Supponiamo UIP, e siano dati $C$, $c : C\,\mathrm{refl}_x$ e $p : \mathrm{Id}_A(x, x)$. UIP dà un cammino $u : \mathrm{Id}(\mathrm{refl}_x, p)$, e $\mathrm{transport}^C(u, c)$ è un termine di $C\,p$. ∎
:::

::: lean thm:idty-k-uip
:::

La dimostrazione della prima metà usa l'induzione sui cammini per $q$ e tiene fisso il cappio $p$, e K fa il lavoro che J non può fare. Hedberg dimostrò che un tipo con uguaglianza decidibile soddisfa UIP, con le regole del tipo identità senza nessun assioma aggiunto [@hedberg1998]. Quindi `Nat` e `Bool` soddisfano UIP senza nessun assioma. La questione riguarda gli altri tipi, e in particolare un universo di tipi.

Il kernel mostra l'ostacolo. Proviamo a dimostrare UIP per i cappi per induzione sui cammini con base, con motivo $\lambda z\,q.\,\mathrm{Id}(q, \mathrm{refl}_x)$. In questo motivo $q : \mathrm{Id}_A(x, z)$ e $\mathrm{refl}_x : \mathrm{Id}_A(x, x)$ hanno tipi diversi quando $z$ è una variabile, quindi il motivo non è ben tipato. Il comando `idty -laws` termina con la risposta del kernel:

```text
UIP by based path induction refused: in Id.rec.{1} α x (λ(z : α). λ(q : Id α x z). Id (Id α x z) q (Id.refl α x)): in Id (Id α x z) q (Id.refl α x): Id α x x ≢ Id α x z
```

Una dimostrazione fallita non è una dimostrazione del fallimento. Hofmann e Streicher diedero la dimostrazione con un modello [@hofmann1998]. Un modello di una teoria dei tipi interpreta ogni tipo come un oggetto matematico e ogni termine come un suo elemento, in modo che ogni regola valga. Un enunciato che non vale in un modello non si dimostra con le regole. Il loro **modello dei gruppoidi** interpreta un tipo come un gruppoide, un termine come un suo oggetto e $\mathrm{Id}_A(a, b)$ come l'insieme delle frecce da $a$ a $b$.

::: theorem thm:idty-hofmann-streicher (Il modello dei gruppoidi, di Hofmann e Streicher) {lean="none: the groupoid model of type theory is not defined in Lean"}
La teoria dei tipi intensionale di Martin-Löf, con tipi Π, tipi Σ, tipi identità e un universo, ha un modello in cui ogni tipo chiuso è un gruppoide e ogni termine chiuso $a : A$ è un suo oggetto. Gli elementi di $\mathrm{Id}_A(a, b)$ sono le frecce da $a$ a $b$, con $\mathrm{refl}_a$ la freccia identità e J definito dalla struttura del gruppoide. In questo modello si può prendere come universo il gruppoide degli insiemi e delle biiezioni, così che $\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$ ha due elementi distinti. Quindi UIP e l'assioma K non si dimostrano con le regole [@hofmann1998].
:::

L'interpretazione di J è il punto in cui il gruppoide conta. Un tipo che dipende da un contesto $\Gamma$ è un funtore dal gruppoide di $\Gamma$ ai gruppoidi, quindi ogni freccia del contesto sposta le fibre. Il tipo identità $\mathrm{Id}_A(x, y)$ è la famiglia degli insiemi delle frecce da $x$ a $y$ sulle coppie $(x, y)$. Questa famiglia è contravariante in $x$, e gli inversi del gruppoide la rendono un funtore. Per una freccia $p : a \to b$, la coppia di $1_a$ e $p$ è una freccia da $(a, a, 1_a)$ a $(a, b, p)$ nel gruppoide delle triple, e $\mathrm{J}_C(c, a, b, p)$ è l'immagine di $c\,a$ attraverso questa freccia. La @fig:idty-groupoid-model disegna l'universo del modello con il tipo `Bool` e i suoi due cappi.

::: figure fig:idty-groupoid-model {fig=f7-idty-groupoid-model width=1.0}
L'universo nel modello dei gruppoidi, vicino all'oggetto $\mathrm{Bool}$. Il gruppoide ha gli insiemi come oggetti e le biiezioni come frecce. In $\mathrm{Bool}$ ci sono due cappi, l'identità e lo scambio dei due elementi, quindi $\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$ ha due elementi. Lo scambio composto con sé stesso è l'identità, come mostra la tabella del gruppoide.
:::

Il modello confuta anche la regola estensionale di Martin-Löf, che trasforma ogni dimostrazione di $\mathrm{Id}_A(a, b)$ in un giudizio $a \equiv b$. Quella regola implica UIP e rende indecidibile la verifica dei tipi. La teoria dei tipi intensionale lascia aperta la questione UIP, e le due possibili risposte danno due teorie. Una aggiunge UIP o K, come fa Agda di norma nel suo pattern matching, se non si dà l'opzione `--without-K`. L'altra prende i cammini sul serio e lascia che portino informazione, come fanno le ultime sezioni di questo capitolo.

Lean prende la prima strada con la sua regola sull'irrilevanza delle dimostrazioni.

::: proposition prop:idty-lean-uip (UIP in Lean)
In Lean, due dimostrazioni qualsiasi `p q : a = b` sono uguali, con `proof_irrel p q` e persino con `rfl`. L'assioma K vale per definizione: per `C : a = a → Sort v`, `c : C rfl` e `p : a = a`, il termine `c` stesso ha tipo `C p`.
:::

::: proof
`Eq` vive in `Prop`, e `proof_irrel : ∀ {a : Prop} (h₁ h₂ : a), h₁ = h₂` è un teorema di Lean che segue dalla regola dell'irrilevanza definizionale delle dimostrazioni: due termini di una stessa proposizione sono uguali per definizione. Quindi `p ≡ q`, e `rfl : p = p` ha tipo `p = q`. Per K, `p ≡ rfl`, quindi `C p ≡ C rfl`, e `c : C rfl` ha tipo `C p` per conversione. ∎
:::

::: lean prop:idty-lean-uip
:::

Lean 4.36.0 accetta entrambi i termini. Accetta anche `@Eq.rec α a (fun x _ => P x) c a h = c` con `rfl` per ogni `c : P a` e `h : a = a`, una riduzione del kernel che tratta ogni `h` come `Eq.refl a`. La @fig:idty-lean nella Sezione 11.7 mostra dove finisce così `Eq`.

::: check chk:idty-uip
1. Scrivi il motivo dell'induzione sui cammini con base nella dimostrazione che K implica UIP.
2. Nel modello dei gruppoidi, quanti elementi ha $\mathrm{Id}(\mathrm{Fin}\,3, \mathrm{Fin}\,3)$, con l'universo degli insiemi e delle biiezioni?
:::
