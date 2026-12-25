---
title: Riepilogo
source: content/F2-logic/03-propositional-deduction/summary.md
source_hash: "1a1fded4"
translator: agent
reviewed_by: ""
---

- Un sistema di dimostrazioni ha dimostrazioni finite che un algoritmo può verificare, e deve essere corretto e completo (@sec:pnd-why). Una tavola ha $2^n$ righe e non esiste per i quantificatori, e una dimostrazione può essere breve.
- Una derivazione è un albero di formule costruito con regole d'inferenza (@def:pnd-rule, @def:pnd-derivation). Le etichette registrano quali ipotesi una regola scarica, e le ipotesi aperte sono le altre (@def:pnd-open-assumption). $\Gamma \vdash \varphi$ significa che una derivazione di $\varphi$ ha tutte le sue ipotesi aperte in $\Gamma$ (@def:pnd-derivable).
- Ogni connettivo ha regole di introduzione ed eliminazione (@fig:pnd-rule-chart). ${\to}\mathrm{I}$ scarica un'ipotesi, ${\to}\mathrm{E}$ è il modus ponens, ${\vee}\mathrm{E}$ è la dimostrazione per casi, e ${\bot}\mathrm{E}$ conclude qualsiasi formula da $\bot$. $\neg \varphi$ sta per $\varphi \to \bot$, e $\varphi \leftrightarrow \psi$ per una congiunzione di due implicazioni.
- La regola RAA deriva $\varphi$ da una derivazione di $\bot$ da $\neg \varphi$. Con essa deriviamo $\varphi \vee \neg \varphi$, $\neg \neg \varphi \to \varphi$ e la legge di Peirce (@prop:pnd-excluded-middle, @prop:pnd-double-negation, @prop:pnd-peirce). Senza di essa si ottiene la logica intuizionistica (@def:pnd-intuitionistic), che deriva $\neg \neg (p \vee \neg p)$ ma non $p \vee \neg p$.
- I teoremi sulle derivazioni si dimostrano per induzione sulle derivazioni (@lem:pnd-induction-derivations): indebolimento, la finitezza delle ipotesi usate, taglio e $\Gamma \cup \{\varphi\} \vdash \psi \iff \Gamma \vdash \varphi \to \psi$ (@prop:pnd-weakening, @prop:pnd-finite-assumptions, @prop:pnd-cut, @prop:pnd-move-assumption). Le regole derivate, come il modus tollens e le leggi di De Morgan (@prop:pnd-de-morgan), sono abbreviazioni per derivazioni.
- Un sistema di Hilbert ha tre schemi di assiomi e il modus ponens (@def:pnd-hilbert-system). Il suo teorema di deduzione (@thm:pnd-deduction) richiede esattamente H1 e H2, e deriva le stesse formule in $\to$ e $\bot$ della deduzione naturale (@thm:pnd-hilbert-equivalent, @alg:pnd-hilbert-to-nd).
- L'@alg:pnd-check verifica una derivazione dalla radice verso l'alto con un ambito di etichette, in tempo lineare (@prop:pnd-check). La disposizione in righe numerate con riquadri trasporta la stessa informazione dell'albero.
- In Lean le regole sono termini: ${\to}\mathrm{I}$ è `fun`, ${\to}\mathrm{E}$ è l'applicazione, e RAA è `Classical.byContradiction` (@sec:pnd-lean).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Gamma \vdash \varphi$ | $\varphi$ è derivabile da $\Gamma$ nella deduzione naturale | @sec:pnd-trees |
| $\vdash \varphi$ | $\varphi$ è derivabile senza ipotesi | @sec:pnd-trees |
| $\Gamma \vdash_{\mathrm{i}} \varphi$ | $\varphi$ è derivabile da $\Gamma$ senza RAA | @sec:pnd-classical |
| $\Gamma \vdash_{\mathrm{H}} \varphi$ | $\varphi$ è derivabile da $\Gamma$ nel sistema di Hilbert | @sec:pnd-hilbert |
