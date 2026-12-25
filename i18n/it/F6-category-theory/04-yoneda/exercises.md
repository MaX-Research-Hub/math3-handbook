---
title: Esercizi
source: content/F6-category-theory/04-yoneda/exercises.md
source_hash: "44cf6469"
translator: agent
reviewed_by: ""
---

::: exercise exr:yon-abelian {level=1}
Dimostra che il funtore dimenticante $\mathsf{Ab} \to \mathsf{Set}$ è rappresentato da $\mathbb{Z}$, con elemento universale $1 \in \mathbb{Z}$. $(\mathbb{Z}, -1)$ è anch'esso un elemento universale?
:::

::: exercise exr:yon-products-of-sets {level=1}
Dimostra che il funtore identità di $\mathsf{Set}$ è rappresentato da un insieme con un elemento, e che il funtore $X \mapsto X \times X$, $f \mapsto f \times f$ è rappresentato da un insieme con due elementi. Dai un elemento universale di ciascuno.
:::

::: exercise exr:yon-empty-presheaf {level=1}
Sia $E$ il prefascio su $\mathsf{Set}$ con $E(X) = \varnothing$ per ogni insieme $X$. $E$ è rappresentabile? E il prefascio su $\mathsf{Set}$ con $F(X) = \{0\}$ per ogni $X$?
:::

::: exercise exr:yon-down-set-representable {level=1}
Sia $P$ un insieme parzialmente ordinato e sia $D$ un insieme discendente di $P$, visto come prefascio con $D(x) = \{\ast\}$ per $x \in D$ e $D(x) = \varnothing$ altrimenti. Dimostra che $D$ è rappresentabile esattamente quando $D$ ha un elemento massimo, e che in tal caso è $\mathord{\downarrow} x$ per quell'elemento $x$.
:::

::: exercise exr:yon-power-units {level=2}
Sia $U \colon \mathsf{CRing} \to \mathsf{Set}$ il funtore che manda un anello nel suo gruppo delle unità. Usa la @prop:yon-ring-units e il lemma di Yoneda per trovare tutte le trasformazioni naturali $U \Rightarrow U$. Quali di esse sono omomorfismi di gruppi in ogni anello?
:::

::: exercise exr:yon-idempotents {level=2}
Un elemento $e$ di un anello è idempotente quando $e^2 = e$ (@def:rng-idempotent). Dimostra che il funtore $\mathsf{CRing} \to \mathsf{Set}$ che manda $R$ nel suo insieme degli idempotenti è rappresentato da $\mathbb{Z}[x]/(x^2 - x)$. Dimostra che quest'anello è isomorfo a $\mathbb{Z} \times \mathbb{Z}$.
:::

::: exercise exr:yon-equivalence-relations {level=2}
Per un insieme $X$, sia $Q(X)$ l'insieme delle relazioni di equivalenza su $X$. Per un'applicazione $f \colon Y \to X$ e una relazione $\sim$ su $X$, sia $Q(f)(\sim)$ la relazione su $Y$ tale che $y \approx y'$ quando $f(y) \sim f(y')$.

1. Dimostra che $Q$ è un prefascio su $\mathsf{Set}$.
2. Dimostra che $Q$ non è rappresentabile. (Confronta $Q(\{0\})$ e $Q(\{0, 1\})$ con gli insiemi Hom.)
:::

::: exercise exr:yon-down-set-meets {level=2}
Sia $P$ un insieme parzialmente ordinato e manda $x$ in $\mathord{\downarrow} x$.

1. Dimostra che se $x$ e $y$ hanno un estremo inferiore $x \wedge y$, allora $\mathord{\downarrow} (x \wedge y) = \mathord{\downarrow} x \cap \mathord{\downarrow} y$.
2. Nei divisori di $12$, confronta $\mathord{\downarrow} 4 \cup \mathord{\downarrow} 6$ con $\mathord{\downarrow} 12$. Quindi l'applicazione non manda estremi superiori in unioni.
:::

::: exercise exr:yon-closed-sets {level=2}
Sia $C$ il prefascio su $\mathsf{Top}$ che manda uno spazio nel suo insieme degli insiemi chiusi e un'applicazione continua $f$ in $Z \mapsto f^{-1}(Z)$. Dimostra che $C$ è rappresentato dallo spazio di Sierpiński $S$ e dai un elemento universale. Dimostra che $C$ è isomorfo al prefascio degli insiemi aperti e trova un isomorfismo naturale.
:::

::: exercise exr:yon-covariant-power-set {level=2}
Sia $\mathcal{P}_\ast \colon \mathsf{Set} \to \mathsf{Set}$ il funtore che manda $X$ nel suo insieme delle parti e $f$ in $S \mapsto f(S)$. Dimostra che $\mathcal{P}_\ast$ è un funtore e che non è rappresentabile. (Guarda prima $\mathcal{P}_\ast(\varnothing)$.)
:::

::: exercise exr:yon-covariant-direct {level=3}
Dimostra direttamente la forma covariante del lemma di Yoneda (@cor:yon-covariant), senza usare la categoria opposta. Per un funtore $G \colon \mathcal{C} \to \mathsf{Set}$ e un oggetto $X$, dimostra che $\alpha \mapsto \alpha_X(1_X)$ è una biiezione dalle trasformazioni naturali $\operatorname{Hom}(X, -) \Rightarrow G$ a $G(X)$, e dai l'inversa.
:::

::: exercise exr:yon-truth-values {level=3}
Sia $P$ un insieme parzialmente ordinato.

1. Dimostra che un prefascio su $P$ con al massimo un elemento in ogni insieme $F(x)$ è un insieme discendente, a meno di isomorfismo naturale.
2. Dimostra che tra due prefasci di questo tipo esiste al massimo una trasformazione naturale, e che esiste esattamente quando l'insieme discendente del primo è contenuto in quello del secondo.
3. Deduci la @prop:yon-down-sets dal @thm:yon-embedding.
:::

::: exercise exr:yon-frac-direct {level=3}
Sia $R$ un dominio d'integrità. Supponiamo che un campo $K$ e un omomorfismo iniettivo $\iota \colon R \to K$ abbiano la proprietà del @thm:idom-universal: ogni omomorfismo iniettivo $\varphi \colon R \to L$ in un campo è $\Phi \circ \iota$ per esattamente un $\Phi \colon K \to L$. Senza il lemma di Yoneda, dimostra che $K \cong \operatorname{Frac} R$ per esattamente un isomorfismo che manda $\iota(a)$ in $a/1$. Confronta la tua dimostrazione con quella del @thm:yon-unique.
:::

::: exercise exr:yon-abelian-elements {level=3}
Sia $U \colon \mathsf{Ab} \to \mathsf{Set}$ il funtore dimenticante.

1. Descrivi la categoria $\operatorname{el}(U)$: i suoi oggetti, i suoi morfismi e la sua composizione.
2. Trova tutti gli oggetti iniziali di $\operatorname{el}(U)$ e gli isomorfismi tra loro.
3. Trova tutti gli oggetti terminali di $\operatorname{el}(U)$.
:::

::: exercise exr:yon-ext {level=4 source=yoneda1954}
Sia $p$ un primo. Un'estensione di $\mathbb{Z}/p$ per $\mathbb{Z}/p$ è un gruppo abeliano $E$ con un omomorfismo iniettivo $i \colon \mathbb{Z}/p \to E$ e un omomorfismo suriettivo $q \colon E \to \mathbb{Z}/p$ tale che $\operatorname{im} i = \ker q$. Due estensioni sono equivalenti quando un isomorfismo $E \to E'$ rispetta $i$ e $q$.

1. Dimostra che $E$ ha $p^2$ elementi, quindi è $\mathbb{Z}/p^2$ oppure $\mathbb{Z}/p \times \mathbb{Z}/p$.
2. Dimostra che esistono esattamente $p$ classi di estensioni: una con $E = \mathbb{Z}/p \times \mathbb{Z}/p$ e $p - 1$ con $E = \mathbb{Z}/p^2$.

Yoneda trasformò tali classi in un gruppo, con l'estensione scissa come zero. Questa è una descrizione di $\operatorname{Ext}^1(\mathbb{Z}/p, \mathbb{Z}/p) \cong \mathbb{Z}/p$ senza moduli proiettivi.
:::

::: exercise exr:yon-enriched {level=4 source=kelly1982}
Sia $A$ un'algebra su un campo $K$ e sia $\mathsf{B}A$ la categoria con un solo oggetto $\ast$ e con gli elementi di $A$ come morfismi. Un prefascio $K$-lineare su $\mathsf{B}A$ è un prefascio $F$ con $F(\ast)$ uno spazio vettoriale, ogni $F(a)$ un'applicazione lineare e $a \mapsto F(a)$ lineare.

1. Dimostra che un prefascio $K$-lineare su $\mathsf{B}A$ è un $A$-modulo destro $M$, e che $\operatorname{Hom}(-, \ast)$ è $A$ che agisce su sé stesso per moltiplicazione a destra.
2. Dimostra che gli omomorfismi di moduli $A \to M$ formano uno spazio vettoriale e che $\varphi \mapsto \varphi(1)$ è un isomorfismo lineare su $M$. Questo è il lemma di Yoneda per categorie $K$-lineari.
3. Deduci che gli omomorfismi $A \to A$ di $A$-moduli destri formano un'algebra isomorfa ad $A$.
:::

::: exercise exr:yon-graph-compute {level=2 compute=true}
Sia $F$ il grafo con vertici $0$ e $1$ e i tre archi $0 \to 1$, $1 \to 0$ e $1 \to 1$, visto come prefascio sulla coppia parallela. Questo è il prefascio del test `TestGraph`.

1. Per il lemma di Yoneda, quante trasformazioni naturali $\operatorname{Hom}(-, 0) \Rightarrow F$ e $\operatorname{Hom}(-, 1) \Rightarrow F$ esistono? Esegui `Nats` e confronta.
2. Trova a mano tutte le trasformazioni naturali $F \Rightarrow F$, cioè gli endomorfismi del grafo. Verifica che `Nats(F, F)` trovi $2$.
3. Conta a mano gli oggetti e i morfismi di $\operatorname{el}(F)$ e confronta con `Elements`. Modifica $F$ in modo che `Terminal` trovi un oggetto terminale.
:::

::: exercise exr:yon-lean-iso {level=2 lean=true}
In Mathlib l'immersione di Yoneda è `yoneda : C ⥤ Cᵒᵖ ⥤ Type v` e `Yoneda.fullyFaithful` afferma che è pienamente fedele. Una prova `hF : F.FullyFaithful` che `F` è pienamente fedele ha `hF.preimageIso`, che trasforma un isomorfismo `F.obj X ≅ F.obj Y` in un isomorfismo `X ≅ Y`. Dimostra il @cor:yon-iso:

```lean
import Mathlib.CategoryTheory.Yoneda
open CategoryTheory

example {C : Type*} [Category C] (X Y : C) (e : yoneda.obj X ≅ yoneda.obj Y) : X ≅ Y :=
  sorry
```

La biiezione del @thm:yon-lemma è `yonedaEquiv` e una rappresentazione di un prefascio `F` da parte di `X` è la struttura `F.RepresentableBy X`.
:::

::: lean exr:yon-lean-iso
:::

## Parliamone

- Spiega a un amico che conosce i gruppi perché «un gruppo è determinato dalla sua azione su sé stesso» e «un oggetto è determinato dai morfismi verso di esso» sono lo stesso enunciato.
- I volumi precedenti hanno dimostrato che il gruppo libero, l'anello dei polinomi e il prodotto tensoriale sono unici a meno di isomorfismo, ciascuno nel proprio modo. Discuti che cosa aggiunge il @thm:yon-unique a queste dimostrazioni e che cosa non dimostra: non dimostra che gli oggetti esistano.
- Il lemma di Yoneda sostituisce un oggetto con un funtore, che è una cosa molto più grande. Perché questo è un guadagno e non una perdita? Usa l'esempio dell'insieme parzialmente ordinato dei divisori di $12$ e dei suoi insiemi discendenti.
- Discuti l'affermazione «una proprietà universale è un oggetto terminale». Quali esempi dell'@ex:yon-universal sono oggetti terminali e quali iniziali, e di quali categorie?
- Un piccolo progetto: con il pacchetto `yoneda`, trova tutti i prefasci sulla coppia parallela con al massimo due vertici e due archi, a meno di isomorfismo, ed elenca quali di essi sono rappresentabili.
