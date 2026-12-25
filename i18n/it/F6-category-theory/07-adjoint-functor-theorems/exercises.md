---
title: Esercizi
source: content/F6-category-theory/07-adjoint-functor-theorems/exercises.md
source_hash: "01461966"
translator: agent
reviewed_by: ""
---

::: exercise exr:aft-grp-weakly-initial {level=1}
Sia $U \colon \mathsf{Grp} \to \mathsf{Set}$ il funtore dimenticante e $S = \{a\}$. Dimostra che le coppie $(\mathbb{Z}/n, 1)$ per $n \ge 1$, insieme a $(\mathbb{Z}, 1)$, formano un insieme delle soluzioni in $S$. Quale di esse è un oggetto iniziale di $(S \downarrow U)$?
:::

::: exercise exr:aft-subobjects-count {level=1}
Conta i sottooggetti di $\mathbb{Z}/12$ in $\mathsf{Grp}$. Poi conta i sottooggetti in $\mathsf{Top}$ dello spazio indiscreto con $2$ punti.
:::

::: exercise exr:aft-interval-coseparator {level=1}
Siano $f, g \colon \{\ast\} \to S^1$ le applicazioni con valori $1$ e $i$. Scrivi un'applicazione continua $h \colon S^1 \to [0, 1]$ tale che $h \circ f \ne h \circ g$. Poi dimostra che lo spazio discreto $\{0, 1\}$ non è un coseparatore in $\mathsf{CHaus}$.
:::

::: exercise exr:aft-complete-lattice {level=1}
Sia $Q$ l'insieme delle parti di $\{0, 1\}$, ordinato per inclusione, e sia $P = \{0 < 1\}$. Sia $G(A) = 1$ quando $0 \in A$, e $G'(A) = 1$ quando $A \ne \varnothing$, con valore $0$ negli altri casi. Stabilisci quali tra $G$ e $G'$ conservano tutti gli estremi inferiori. Trova l'aggiunto sinistro quando esiste, e spiega il fallimento dell'@alg:aft-poset quando non esiste.
:::

::: exercise exr:aft-initial-limit {level=2}
Sia $\mathcal{C}$ una categoria. Dimostra che un oggetto $I$ è iniziale esattamente quando è il vertice di un limite del funtore identità $1_{\mathcal{C}}$. Per la direzione da un limite $(L, p)$, mostra prima che $p_L = 1_L$, usando la condizione di cono per i morfismi $p_X \colon L \to X$.
:::

::: exercise exr:aft-free-ring {level=2}
Dimostra che un anello commutativo generato da un insieme $T$ ha al massimo $\max(|T|, \aleph_0)$ elementi. Deduci dal @thm:aft-general che il funtore dimenticante $\mathsf{CRing} \to \mathsf{Set}$ ha un aggiunto sinistro, e di' qual è.
:::

::: exercise exr:aft-monoid-complete {level=2}
Sia $M$ un monoide con più di un elemento, visto come categoria con un oggetto. Dimostra che $M$ non è completa. Quando $M$ è finito, mostra direttamente che il prodotto di due copie dell'oggetto non esiste. Quando $M$ è infinito, mostra che il prodotto di $|M|$ copie non esiste.
:::

::: exercise exr:aft-ab-solution-set {level=2}
Sia $U \colon \mathsf{Ab} \to \mathsf{Set}$ il funtore dimenticante e $S = \{a\}$. Segui la forma esplicita della dimostrazione della @prop:aft-free-group per $\mathsf{Ab}$: sia $\Sigma$ l'insieme delle coppie $(H, f)$ con $H$ un gruppo abeliano su un sottoinsieme di $\mathbb{N}$, sia $P = \prod_{(H, f) \in \Sigma} H$, e sia $p(a) = (f(a))_{(H, f)}$. Dimostra che $\langle p(a) \rangle \cong \mathbb{Z}$.
:::

::: exercise exr:aft-chaus-epi {level=2}
Dimostra che un morfismo $f \colon K \to L$ di $\mathsf{CHaus}$ tale che $h \circ f = k \circ f$ solo quando $h = k$ è suriettivo. Usa il coseparatore $[0, 1]$ e il lemma di Urysohn.
:::

::: exercise exr:aft-commuting-pairs {level=2}
Sia $H \colon \mathsf{Grp} \to \mathsf{Set}$ che manda $G$ nell'insieme delle coppie $(a, b)$ di elementi con $a b = b a$. Mostra con il @thm:aft-representable che $H$ è rappresentabile. Trova il gruppo rappresentante e l'elemento universale.
:::

::: exercise exr:aft-weakly-terminal {level=3}
Enuncia e dimostra il duale del @thm:aft-initial: una categoria cocompleta con un insieme debolmente terminale ha un oggetto terminale. Scrivi il duale del @thm:aft-general per gli aggiunti destri. Usalo per dimostrare che il funtore dimenticante $\mathsf{Top} \to \mathsf{Set}$ ha un aggiunto destro, e identificalo.
:::

::: exercise exr:aft-small-cocomplete {level=3}
Dimostra che una categoria cocompleta piccola è un preordine. Poi mostra che una categoria piccola è completa esattamente quando è cocompleta, e che in tal caso è un reticolo completo, a meno di equivalenza.
:::

::: exercise exr:aft-haus-reflective {level=3}
Sia $\mathsf{Haus}$ la sottocategoria piena di $\mathsf{Top}$ formata dagli spazi di Hausdorff. Mostra con il @thm:aft-general che l'inclusione $\mathsf{Haus} \to \mathsf{Top}$ ha un aggiunto sinistro. Trova il riflesso della retta con due origini, il quoziente di $\mathbb{R} \times \{0, 1\}$ che identifica $(x, 0)$ con $(x, 1)$ per $x \ne 0$.
:::

::: exercise exr:aft-ab-coseparator {level=3}
Dimostra che $\mathbb{Q}/\mathbb{Z}$ è un coseparatore in $\mathsf{Ab}$. Per $a \ne 0$ in $A$, definisci prima un omomorfismo $\langle a \rangle \to \mathbb{Q}/\mathbb{Z}$ che non è nullo in $a$. Poi estendilo ad $A$ per il lemma di Zorn, usando che ogni elemento di $\mathbb{Q}/\mathbb{Z}$ si può dividere per $n$ per ogni $n \ge 1$. Deduci dal @thm:aft-special che il funtore dimenticante $\mathsf{Ab} \to \mathsf{Set}$ ha un aggiunto sinistro.
:::

::: exercise exr:aft-cocomplete {level=4 source=freyd1964}
Sia $\mathcal{A}$ una categoria completa e ben potenziata, con un insieme coseparatore, e sia $J$ una categoria piccola. Dimostra che la categoria di funtori $\mathcal{A}^J$ è completa, e che il funtore diagonale $\Delta \colon \mathcal{A} \to \mathcal{A}^J$ conserva i limiti. Deduci dal @thm:aft-special che $\mathcal{A}$ è cocompleta. Applica il risultato a $\mathsf{CHaus}$, e descrivi il coprodotto di una famiglia infinita di punti.
:::

::: exercise exr:aft-regular-open {level=4 source=hales1964}
Sia $C = \{0, 1\}^{\mathbb{N}}$ lo spazio di Cantor. Un aperto $V$ è regolare quando è l'interno della sua chiusura. Gli aperti regolari formano un'algebra di Boole completa $\operatorname{RO}(C)$, con l'estremo superiore di una famiglia dato dall'interno della chiusura della sua unione. Dimostra che $\operatorname{RO}(C)$ è generato, come algebra di Boole completa, dall'insieme numerabile degli insiemi $\{x : x_n = 1\}$. Dimostra che ha esattamente $2^{\aleph_0}$ elementi. Spiega perché ciò non dimostra ancora che non esiste un'algebra di Boole completa libera su $\mathbb{N}$, e cosa aggiunge il @thm:aft-gaifman-hales.
:::

::: exercise exr:aft-compute {level=2 compute=true}
Sia $Q$ l'insieme dei divisori di $12$ e $P$ quello dei divisori di $6$, entrambi ordinati per divisibilità, e sia $G(y) = \gcd(y, 6)$.

1. Costruisci i due insiemi parzialmente ordinati con `galois.New`, come fa il test `TestMeets`, con i divisori elencati in ordine crescente. Verifica a mano che $G$ conserva gli estremi inferiori, e confronta con `PreservesMeets`.
2. Calcola l'aggiunto sinistro a mano con l'@alg:aft-poset, e confronta con `LeftAdjoint` e con `galois.LeftAdjoint`.
3. Esegui `SolutionSet(Sym(4), 1)` e `SolutionSet(Sym(4), 2)`. Quanti sottogruppi di $S_4$ contiene ciascuna lista, e quante delle $576$ applicazioni della seconda lista generano tutto $S_4$?
:::

::: exercise exr:aft-lean {level=2 lean=true}
In Mathlib, `SolutionSetCondition G` enuncia la condizione dell'insieme delle soluzioni della @def:aft-solution-set per un funtore `G : D ⥤ C`, con l'indice dell'universo `w` come parametro. Di seguito, `SolutionSetCondition.{v} G` pone `w` uguale all'universo `v` dei morfismi. Il teorema `isRightAdjoint_of_preservesLimits_of_solutionSetCondition` è il @thm:aft-general, e `solutionSetCondition_of_isRightAdjoint` è il suo viceversa. Dimostra le due affermazioni:

```lean
import Mathlib.CategoryTheory.Adjunction.AdjointFunctorTheorems
open CategoryTheory Limits

universe v u u'

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    [HasLimits D] (G : D ⥤ C) [PreservesLimits G]
    (hG : SolutionSetCondition.{v} G) : G.IsRightAdjoint :=
  sorry

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    (G : D ⥤ C) [G.IsRightAdjoint] : SolutionSetCondition.{v} G :=
  sorry
```

Nota che Mathlib scrive `G.IsRightAdjoint` per l'enunciato che $G$ ha un aggiunto sinistro.
:::

::: lean exr:aft-lean
:::

## Parliamone

- Il gruppo libero si può costruire dalle parole ridotte oppure con il @thm:aft-general. Spiega a un amico che cosa ciascuna costruzione ti dice che l'altra non ti dice.
- Gli ordinali e le algebre di Boole complete non soddisfano la condizione dell'insieme delle soluzioni per motivi diversi. Descrivi i due motivi con parole tue.
- Il @thm:aft-freyd-preorder afferma che completezza e piccolezza non vanno insieme. Discuti perché i teoremi del funtore aggiunto richiedono un insieme di oggetti in una categoria i cui oggetti formano una classe propria.
- Il teorema generale limita la grandezza degli oggetti generati, mentre il teorema speciale limita i sottooggetti e richiede un insieme coseparatore. Per i gruppi, per gli spazi vettoriali e per gli spazi compatti di Hausdorff, quale teorema è più facile da applicare?
- Un piccolo progetto: con il pacchetto `aft`, elenca i sottogruppi del gruppo diedrale di ordine $8$ generati da due elementi, e conta le applicazioni $\{a, b\} \to D_4$ che generano ciascuno di essi.
