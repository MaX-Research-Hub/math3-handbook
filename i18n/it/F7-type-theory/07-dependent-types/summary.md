---
title: Riepilogo
source: content/F7-type-theory/07-dependent-types/summary.md
source_hash: "df321d55"
translator: agent
reviewed_by: ""
---

- Un tipo Π $\Pi x{:}A.B$ è il tipo delle funzioni il cui tipo di risultato nomina l'argomento (@def:dept-pi). La freccia e $\forall$ ne sono dei casi particolari (@prop:dept-arrow, @prop:dept-forall-rules).
- Un tipo Σ $\Sigma x{:}A.B$ contiene coppie il cui secondo tipo dipende dalla prima componente (@def:dept-sigma). `Exists` si elimina solo in proposizioni, quindi non ha prima proiezione (@prop:dept-exists).
- Un sistema di tipi puro (@def:dept-pts) gode di riduzione soggettiva (@thm:dept-subject-reduction). Il λ-cubo ne possiede otto (@thm:dept-cube) e il Sistema F è $\lambda 2$ (@prop:dept-system-f).
- Il calcolo delle costruzioni $\lambda C$ ha tutte e quattro le regole (@def:dept-coc), codifica la logica del secondo ordine ed è fortemente normalizzante (@thm:dept-coc-sn).
- La conversione confronta forme normali (@thm:dept-decidable), calcolate tramite normalizzazione per valutazione (@prop:dept-nbe). La verifica bidirezionale la usa solo al passo di modalità (@thm:dept-bidirectional).
- In Lean l'elaboratore completa gli argomenti impliciti e il kernel controlla il termine completo (@fig:dept-elaboration).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Pi x{:}A.B$ | il tipo Π delle funzioni che mandano ogni $a : A$ in un termine di $B[x := a]$ | @sec:dept-pi |
| $\Sigma x{:}A.B$ | il tipo Σ delle coppie di $a : A$ e $b : B[x := a]$ | @sec:dept-sigma |
| $\mathrm{fst}$ | la prima proiezione di una coppia | @sec:dept-sigma |
| $\mathrm{snd}$ | la seconda proiezione di una coppia | @sec:dept-sigma |
| $*$ | il sort dei tipi in un sistema di tipi puro | @sec:dept-cube |
| $\square$ | il sort dei kind in un sistema di tipi puro | @sec:dept-cube |
| $(s_1, s_2, s_3)$ | una regola di un sistema di tipi puro | @sec:dept-cube |
| $\lambda C$ | il calcolo delle costruzioni, il vertice del λ-cubo con tutte e quattro le regole | @sec:dept-coc |
| $A \equiv B$ | conversione | @sec:dept-checking |
| $\Gamma \vdash t \Rightarrow A$ | $t$ inferisce il tipo $A$ | @sec:dept-checking |
| $\Gamma \vdash t \Leftarrow A$ | $t$ viene verificato rispetto al tipo $A$ | @sec:dept-checking |
| $(c : A)$ | un'annotazione | @sec:dept-checking |
