---
title: Riepilogo
source: content/F7-type-theory/11-identity-types/summary.md
source_hash: "c7b5f6dd"
translator: agent
reviewed_by: ""
---

- L'uguaglianza ha due forme: l'uguaglianza definizionale, decisa dal kernel, e il tipo identità, i cui termini sono dimostrazioni (@fig:idty-opening). In Lean `Eq` è il tipo identità in `Prop`, e una riscrittura è un'eliminazione.
- Il tipo identità ha formazione, $\mathrm{refl}$ e l'eliminatore J con la sua regola di calcolo (@def:idty-identity, @def:idty-j, @fig:idty-j). In Lean `Eq.rec` è J nella forma con base. Il kernel del Capitolo 9 accetta `Id` e J (@alg:idty-j).
- L'induzione sui cammini dà simmetria, transitività, l'azione delle funzioni e il trasporto (@prop:idty-symm, @prop:idty-trans, @prop:idty-ap, @def:idty-transport, @prop:idty-transport, @fig:idty-transport). I cammini di un tipo formano un gruppoide a meno di cammini (@thm:idty-groupoid, @fig:idty-groupoid), e il kernel verifica ciascuna legge (@alg:idty-paths).
- UIP e assioma K sono equivalenti (@def:idty-uip, @thm:idty-k-uip), e il modello dei gruppoidi mostra che nessuno dei due segue dalle regole (@thm:idty-hofmann-streicher, @fig:idty-groupoid-model). In Lean entrambi valgono per l'irrilevanza delle dimostrazioni (@prop:idty-lean-uip).
- L'estensionalità funzionale non segue dalle regole. Lean la dimostra dai quozienti, e i tipi W ne hanno bisogno.
- I tipi letti come spazi: i tipi contraibili, le proposizioni e gli insiemi sono i primi h-livelli (@def:idty-contractible, @fig:idty-hlevels). Le equivalenze sono applicazioni bi-invertibili (@def:idty-equivalence), e i tipi finiti piccoli ne hanno $n!$ (@alg:idty-equivs).
- L'assioma di univalenza rende $\mathrm{idtoeqv}$ un'equivalenza (@def:idty-univalence, @fig:idty-univalence) e implica l'estensionalità funzionale (@thm:idty-ua-funext). Ne esistono modelli negli insiemi simpliciali e in quelli cubici.
- `Bool ≃ Bool` ha due elementi (@prop:idty-bool-equivs, @fig:idty-bool), quindi l'univalenza contraddice l'irrilevanza delle dimostrazioni di Lean (@thm:idty-not-lean, @fig:idty-lean).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathrm{Id}_A(a, b)$ | il tipo identità dei termini $a$ e $b$ di $A$ | @sec:idty-rules |
| $\mathrm{refl}_a$ | il cammino di riflessività di $a$ | @sec:idty-rules |
| $\mathrm{J}$ | l'eliminatore del tipo identità, induzione sui cammini | @sec:idty-rules |
| $\mathrm{sym}(p)$ | l'inverso del cammino $p$ | @sec:idty-groupoid |
| $\mathrm{trans}(p, q)$ | il composto dei cammini $p$ e $q$ | @sec:idty-groupoid |
| $\mathrm{ap}_f$ | l'azione della funzione $f$ sui cammini | @sec:idty-groupoid |
| $\mathrm{transport}^P(p, u)$ | il trasporto di $u$ lungo il cammino $p$ nella famiglia $P$ | @sec:idty-groupoid |
| $\mathrm{isContr}(A)$ | il tipo delle dimostrazioni che $A$ è contraibile | @sec:idty-homotopy |
| $\mathrm{isProp}(A)$ | il tipo delle dimostrazioni che $A$ è una proposizione | @sec:idty-homotopy |
| $\mathrm{isSet}(A)$ | il tipo delle dimostrazioni che $A$ è un insieme | @sec:idty-homotopy |
| $\mathrm{biinv}(f)$ | il tipo degli inversi sinistro e destro di $f$ con i loro cammini | @sec:idty-homotopy |
| $A \simeq B$ | il tipo delle equivalenze da $A$ a $B$ | @sec:idty-homotopy |
| $\mathrm{idtoeqv}$ | l'applicazione dai cammini tra tipi alle equivalenze | @sec:idty-homotopy |
| $\mathrm{ua}$ | l'inverso di $\mathrm{idtoeqv}$ dato dall'univalenza | @sec:idty-homotopy |
