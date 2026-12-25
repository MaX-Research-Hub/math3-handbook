---
title: Riepilogo
source: content/F2-logic/01-propositional-formulas/summary.md
source_hash: "1e60156c"
translator: agent
reviewed_by: ""
---

- I simboli sono le variabili proposizionali $p_0, p_1, \dots$, la costante $\bot$, i connettivi $\neg, \wedge, \vee, \to, \leftrightarrow$ e due parentesi (@def:plf-propositional-variable). Una formula è l'ultima stringa di una sequenza di costruzione (@def:plf-formula). Ogni formula è atomica, oppure è $\neg \psi$, oppure è $(\psi \circ \chi)$ con formule più corte $\psi$ e $\chi$ (@lem:plf-forms).
- Le formule sono stringhe del linguaggio oggetto. Gli enunciati su di esse, con $\Rightarrow$, $\Leftrightarrow$ e $\models$, appartengono al metalinguaggio.
- In ogni formula il numero di parentesi aperte meno quello di parentesi chiuse è 0, ed è positivo su ogni segmento iniziale proprio non vuoto che non sia formato solo da $\neg$ (@lem:plf-parenthesis-count). Quindi nessun segmento iniziale proprio di una formula è una formula (@cor:plf-no-prefix).
- Leggibilità unica: una formula ha esattamente una forma e le sue parti sono univoche (@thm:plf-unique-readability), quindi ogni formula ha esattamente un albero di formazione. La dimostrazione è l'algoritmo a discesa ricorsiva dell'@alg:plf-parse. La notazione polacca è leggibile in modo unico senza parentesi.
- L'induzione sulle formule dimostra una proprietà per tutte le formule a partire dal caso atomico e da un passo per ogni connettivo (@thm:plf-induction-formulas). La ricorsione sulle formule definisce una funzione tramite il suo valore sulle formule atomiche e una regola per ogni connettivo (@thm:plf-recursion-formulas); la leggibilità unica garantisce che sia ben definita. Le sottoformule, la profondità e le variabili sono definite così (@def:plf-subformula).
- Un'assegnazione di verità $v$ si estende a un'unica funzione $\overline{v}$ su tutte le formule che segue le tavole di verità (@thm:plf-valuation-extension). Il valore di $\varphi$ dipende solo da $v$ su $\operatorname{var}(\varphi)$ (@prop:plf-coincidence). L'@alg:plf-eval e l'@alg:plf-truth-table calcolano valori e tavole.
- $\Gamma$ è soddisfacibile quando esiste qualche $v$ che soddisfa ciascuna delle sue formule (@def:plf-satisfiable). $\Gamma \models \varphi$ quando ogni $v$ che soddisfa $\Gamma$ soddisfa $\varphi$ (@def:plf-consequence); $\models \varphi$ dice che $\varphi$ è una tautologia. $\Gamma \models \varphi$ se e solo se $\Gamma \cup \{\neg \varphi\}$ è insoddisfacibile (@prop:plf-consequence-unsat), e $\Gamma \cup \{\varphi\} \models \psi$ se e solo se $\Gamma \models \varphi \to \psi$ (@prop:plf-semantic-deduction). Un ragionamento valido di F1 è una conseguenza con un numero finito di premesse.
- La sostituzione preserva conseguenze e tautologie (@prop:plf-substitution), quindi una legge con lettere vale per tutte le formule. Sostituire una sottoformula con una equivalente dà una formula equivalente (@prop:plf-replacement).
- Esistono $2^{2^n}$ funzioni di verità di $n$ variabili (@prop:plf-truth-function-count). Le formule in $p$ e $\wedge$ con $n$ connettivi sono contate dai numeri di Catalan (@prop:plf-catalan). Una tavola di verità richiede un tempo dell'ordine di $2^n \ell$, troppo per formule con molte variabili.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\bot$ | il falso, la formula costante di valore 0 | @sec:plf-formulas |
| $\varphi \to \psi$ | il connettivo di implicazione dentro una formula | @sec:plf-formulas |
| $\varphi \leftrightarrow \psi$ | il connettivo del bicondizionale dentro una formula | @sec:plf-formulas |
| $\operatorname{Sub}(\varphi)$ | l'insieme delle sottoformule di una formula | @sec:plf-induction |
| $\operatorname{var}(\varphi)$ | l'insieme delle variabili che occorrono in una formula | @sec:plf-induction |
| $\overline{v}$ | l'estensione di un'assegnazione di verità $v$ a tutte le formule | @sec:plf-valuations |
| $\Gamma \models \varphi$ | $\varphi$ è una conseguenza semantica di $\Gamma$ | @sec:plf-consequence |
| $\models \varphi$ | $\varphi$ è una tautologia | @sec:plf-consequence |
| $\theta[\psi/p]$ | la formula $\theta$ con ogni occorrenza di $p$ sostituita da $\psi$ | @sec:plf-substitution |
