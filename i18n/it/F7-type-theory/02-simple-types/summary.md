---
title: Riepilogo
source: content/F7-type-theory/02-simple-types/summary.md
source_hash: "dd2ccce7"
translator: agent
reviewed_by: ""
---

- L'autoapplicazione rende il calcolo non tipato inadatto a una logica (@sec:stlc-why); i tipi semplici la escludono.
- I tipi semplici si costruiscono dagli atomi mediante $\to$ (@def:stlc-type). Le regole var, ${\to}\mathrm{I}$ e ${\to}\mathrm{E}$ derivano giudizi $\Gamma \vdash M : A$ (@def:stlc-context, @def:stlc-typing, @fig:stlc-rules), nello stile di Church o di Curry (@fig:stlc-church-curry), e `Check` costruisce le derivazioni (@alg:stlc-check).
- La tipizzazione ammette l'indebolimento e la generazione e, nello stile di Church, dà tipi unici (@prop:stlc-weakening, @prop:stlc-generation, @prop:stlc-unique-type). Nessun termine tipato contiene $x x$ (@prop:stlc-no-omega). I passi β conservano i tipi (@prop:stlc-substitution, @thm:stlc-subject-reduction); le espansioni β non necessariamente.
- I tipi di un termine puro sono le soluzioni delle sue equazioni di tipo (@prop:stlc-equations). L'unificazione di Robinson le risolve oppure fallisce al controllo dell'occorrenza (@alg:stlc-infer, @prop:stlc-unification, @fig:stlc-unification), quindi ogni termine tipato ha un tipo principale (@def:stlc-unifier, @thm:stlc-principal).
- Un passo crea solo redex di grado minore (@def:stlc-degree, @lem:stlc-created), quindi ogni termine tipato ha una forma normale (@thm:stlc-weak-normalization, @alg:stlc-normalize, @fig:stlc-degrees), eventualmente dopo una torre di esponenziali di passi (@eq:stlc-tower-lower, @fig:stlc-tower).
- I termini riducibili di Tait soddisfano CR1, CR2 e CR3 (@def:stlc-reducible, @fig:stlc-reducibility, @prop:stlc-reducible-sn) e con il @lem:stlc-abstraction ogni termine tipato è riducibile (@thm:stlc-tait), quindi fortemente normalizzante (@thm:stlc-strong-normalization).
- In $N$ i termini chiusi in forma normale sono i numerali e $\lambda f.f$ (@lem:stlc-closed-normal). Le funzioni definibili sono i polinomi estesi (@fig:stlc-numerals, @thm:stlc-schwichtenberg), quindi il predecessore non lo è (@prop:stlc-no-predecessor), e il calcolo non può interpretare sé stesso in $N$ (@prop:stlc-no-interpreter).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $o$, $o'$ | tipi base | @sec:stlc-rules |
| $A \to B$ | il tipo delle funzioni da $A$ a $B$ | @sec:stlc-rules |
| $\Gamma \vdash M : A$ | il termine $M$ ha tipo $A$ nel contesto $\Gamma$ | @sec:stlc-rules |
| $\operatorname{dom}(\Gamma)$ | le variabili del contesto $\Gamma$ | @sec:stlc-rules |
| $\lvert M \rvert$ | la cancellazione di un termine nello stile di Church, cioè il suo termine puro | @sec:stlc-rules |
| $A \times B$, $A + B$ | il prodotto e la somma di due tipi | @sec:stlc-rules |
| $\tau(M)$, $E(M)$ | il tipo con variabili e le equazioni di un termine puro | @sec:stlc-inference |
| $\delta(A)$ | il grado di un tipo, la sua altezza | @sec:stlc-weak |
| $N_A$ | il tipo $(A \to A) \to A \to A$ dei numerali in $A$; $N$ è $N_o$ | @sec:stlc-weak |
| $2 \uparrow\uparrow k$ | la torre di $k$ cifre $2$ | @sec:stlc-weak |
| $\mathrm{Red}_A$ | i termini riducibili di tipo $A$ | @sec:stlc-tait |
| $M[\vec{x} := \vec{N}]$ | sostituzione simultanea | @sec:stlc-tait |
| $\overline{n}_A$ | il numerale di Church di $n$ sul tipo $A$ | @sec:stlc-expressive |
