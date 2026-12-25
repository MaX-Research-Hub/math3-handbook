---
title: Deduzione naturale per la logica del primo ordine
source: content/F2-logic/06-first-order-deduction/index.md
source_hash: "8fb338af"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha dato le regole di dimostrazione per i connettivi, e il Capitolo 5 ha dato le formule del primo ordine e il loro significato. Questo capitolo unisce le due cose. Aggiunge a quelle del Capitolo 3 le regole per $\forall$, $\exists$ e $=$, e dimostra che il nuovo sistema deriva solo conseguenze. Le regole riprendono le mosse delle dimostrazioni in F1. Per dimostrare «per ogni $x$, $P(x)$», prendiamo un $x$ arbitrario e dimostriamo $P(x)$. Per usare «esiste un $x$ tale che $P(x)$», diciamo «sia $c$ un elemento con questa proprietà» e continuiamo con $c$.

::: figure fig:fnd-opening {fig=f2-fnd-opening width=0.95}
Una derivazione di $\forall x \, (P(x) \wedge Q(x)) \to \forall x \, P(x)$ (a sinistra) e la stessa dimostrazione come paragrafo (a destra). Il passo ${\forall}\mathrm{I}$, in colore, conclude $\forall x \, P(x)$ da $P(x)$: è consentito perché la variabile $x$ non è libera nell'ipotesi aperta $\forall x \, (P(x) \wedge Q(x))$. Questo è il significato di «$x$ è arbitrario».
:::

La @fig:fnd-opening mostra la novità principale. La parola «arbitrario» diventa una condizione sulle variabili, la condizione sulla variabile propria, e un verificatore può controllarla. Senza questa condizione le regole derivano enunciati falsi, come mostra la @sec:fnd-forall.

Il capitolo ha tre parti. Le sezioni dalla @sec:fnd-forall alla @sec:fnd-equality danno le regole per i quantificatori e per l'uguaglianza, e la @sec:fnd-practice le usa sulle leggi di F1, sulla formula del bevitore e sugli assiomi dei gruppi. La @sec:fnd-soundness dimostra che ogni formula derivabile è una conseguenza, e la @sec:fnd-theories applica questo risultato alle teorie e alla loro coerenza. La @sec:fnd-checking estende al nuovo sistema il verificatore del Capitolo 3, e la @sec:fnd-lean presenta le stesse regole come tattiche di Lean.

## Obiettivi

Dopo questo capitolo saprai:

- usare le regole ${\forall}\mathrm{I}$, ${\forall}\mathrm{E}$, ${\exists}\mathrm{I}$, ${\exists}\mathrm{E}$ e le regole per l'uguaglianza, e verificare le loro condizioni;
- trovare derivazioni di formule del primo ordine, come le leggi di negazione dei quantificatori e la formula del bevitore;
- dimostrare il teorema di correttezza per induzione sulle derivazioni, e usare un contromodello per mostrare che una formula non ha derivazione;
- mostrare che una teoria con un modello è coerente, ed enunciare il teorema di deduzione per gli enunciati;
- controllare con un programma le derivazioni del primo ordine, con il test sulla variabile propria nella stessa visita degli altri test.

## Prerequisiti

Ti serve il Capitolo 3: regole di inferenza, derivazioni, ipotesi aperte e scaricate, e induzione sulle derivazioni (@def:pnd-rule, @def:pnd-derivation, @def:pnd-open-assumption, @def:pnd-derivable, @lem:pnd-induction-derivations, @alg:pnd-check). Dal Capitolo 4 ti servono il teorema di correttezza e gli insiemi coerenti (@thm:psc-soundness, @def:psc-consistent). Dal Capitolo 5 ti servono le formule, le variabili libere, la soddisfazione, la conseguenza e la sostituzione (@def:fol-formula, @def:fol-free-occurrence, @def:fol-satisfaction, @def:fol-consequence, @def:fol-substitutable, @thm:fol-coincidence, @thm:fol-substitution). Da F1 ti servono il quantificatore [[universal-quantifier|universale]] e il quantificatore [[existential-quantifier|esistenziale]], e le dimostrazioni dei Capitoli 2 e 3 di F1.
