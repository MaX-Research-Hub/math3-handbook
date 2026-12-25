---
title: "Calcolo dei sequenti ed eliminazione del taglio"
source: content/F7-type-theory/04-cut-elimination/index.md
source_hash: "7f62e39b"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha dimostrato che ogni derivazione in deduzione naturale può essere portata a una forma normale, e ha ricavato dalle forme normali la proprietà della sottoformula, la coerenza e la proprietà della disgiunzione. Questo capitolo dimostra gli stessi fatti in un altro calcolo, il calcolo dei sequenti di Gentzen. Un sequente $\Gamma \Rightarrow C$ dice che le formule di $\Gamma$ danno $C$. Ogni regola del calcolo introduce un connettivo, a destra della freccia o a sinistra. L'unica regola le cui premesse possono contenere una formula che non compare nella conclusione è il taglio. L'Hauptsatz di Gentzen dice che il taglio non è necessario. La @fig:cutel-opening mostra una derivazione con un taglio e quella senza tagli prodotta dalla dimostrazione dell'Hauptsatz.

::: figure fig:cutel-opening {fig=f7-cutel-opening width=1.0}
Un sequente, due derivazioni. A sinistra, una derivazione di $p \wedge q \Rightarrow q$ con un taglio su $q \wedge p$, ottenuta dal termine di prova $\lambda x{:}p \wedge q.\operatorname{fst} \langle \operatorname{snd} x, \operatorname{fst} x \rangle$ del Capitolo 3; il taglio e le due regole per $q \wedge p$ sopra di esso sono contrassegnati. A destra, la derivazione senza tagli che il programma dell'@alg:cutel-eliminate ne ricava. I numeri sotto gli alberi sono le loro dimensioni, $8$ e $2$ regole.
:::

Letta dal basso verso l'alto, una regola diversa dal taglio è un passo nella ricerca di una dimostrazione, e ogni formula della ricerca è una parte della formula di partenza. Questo rende il calcolo dei sequenti il luogo naturale per le procedure decisionali, e il capitolo termina con due di esse. Il calcolo G4ip di Dyckhoff modifica la regola per un'implicazione a sinistra in modo che la ricerca non possa entrare in un ciclo. Il calcolo classico LK, con più formule a destra, decide le tautologie classiche senza mai tornare indietro. Ogni esempio del testo può essere rieseguito con il pacchetto Go `examples/F7/seq`, e accanto a esso usiamo la tattica Lean `itauto`, un'implementazione di G4ip.

## Obiettivi

Dopo questo capitolo sei in grado di:

- derivare sequenti nel calcolo LJ e controllare una derivazione regola per regola;
- dimostrare che l'indebolimento e la contrazione sono ammissibili, e usare i lemmi di inversione;
- tradurre tra deduzione naturale e calcolo dei sequenti, e vedere un taglio come una deviazione;
- dimostrare l'Hauptsatz per induzione sulla formula del taglio e sulle altezze delle premesse, e dire quanto può crescere la dimensione di una derivazione quando si rimuovono i suoi tagli;
- ricavare dalle derivazioni senza tagli la proprietà della sottoformula, la coerenza, la proprietà della disgiunzione, la decidibilità e l'interpolazione di Craig;
- usare il dimostratore di Dyckhoff per G4ip e il dimostratore classico per LK, e leggere le loro derivazioni e i loro rami falliti.

## Prerequisiti

Ti serve il Capitolo 3: i termini di prova (@def:cuho-proof-term) e la corrispondenza di Curry-Howard (@thm:cuho-curry-howard), le deviazioni e i termini in forma normale (@def:cuho-detour), e i modelli di Kripke della @sec:cuho-kripke, che confutano i sequenti senza derivazione. Dal Capitolo 2 ti serve il lemma di sostituzione (@prop:stlc-substitution). Da F2 ti servono la deduzione naturale (@def:pnd-rule, @def:pnd-intuitionistic), le [[subformula|sottoformule]] (@def:plf-subformula), le assegnazioni di verità (@def:plf-truth-assignment) e il lemma di König (@thm:psc-konig). La @sec:cutel-g4ip usa ordini senza catene decrescenti infinite e dimostra l'unico fatto su di essi che le serve.
