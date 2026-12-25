---
title: Correttezza e completezza per la logica proposizionale
source: content/F2-logic/04-propositional-completeness/index.md
source_hash: "9829f9ee"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha definito $\Gamma \models \varphi$ per mezzo della verità: ogni assegnazione di verità che rende vere tutte le formule di $\Gamma$ rende vera $\varphi$. Il Capitolo 3 ha definito $\Gamma \vdash \varphi$ per mezzo delle dimostrazioni: qualche derivazione in deduzione naturale termina con $\varphi$ e ha le sue ipotesi aperte in $\Gamma$. A prima vista le due definizioni non hanno nulla in comune. Una riguarda funzioni dalle variabili a $\{0, 1\}$, l'altra riguarda alberi finiti di formule. Questo capitolo dimostra che coincidono. La @fig:pnd-opening del Capitolo 3 mostra una derivazione, e la @fig:psc-opening mostra le due direzioni della coincidenza.

::: figure fig:psc-opening {fig=f2-psc-opening width=0.95}
Le due relazioni del capitolo. A sinistra, $\Gamma \vdash \varphi$: un albero finito di formule costruito con le regole del Capitolo 3. A destra, $\Gamma \models \varphi$: una condizione su tutte le assegnazioni di verità. La correttezza va da sinistra a destra (@sec:psc-soundness), e la completezza da destra a sinistra (@sec:psc-completeness). La compattezza (@sec:psc-compactness) segue dalle due, poiché una derivazione usa solo un numero finito di ipotesi.
:::

La direzione da $\vdash$ a $\models$ è la correttezza: ogni regola preserva la verità, quindi ogni formula derivabile è vera dove lo sono le ipotesi. La dimostrazione è una sola induzione sulle derivazioni. La direzione da $\models$ a $\vdash$ è la completezza, ed è più difficile. Per un insieme $\Gamma$ dal quale $\varphi$ non è derivabile, dobbiamo costruire un'assegnazione di verità che renda vero $\Gamma$ e falso $\varphi$. La costruiamo a partire dalle formule stesse. Ingrandiamo $\Gamma \cup \{\neg \varphi\}$ in un insieme che decide ogni formula, e leggiamo l'assegnazione da quell'insieme.

Ne seguono due risultati. La derivabilità da un insieme finito è decidibile, mediante una tavola di verità. E un insieme di formule è soddisfacibile quando ogni suo sottoinsieme finito è soddisfacibile: questo è il teorema di compattezza. Dimostriamo la compattezza una seconda volta per mezzo di un lemma sugli alberi infiniti, il lemma di König, e lo usiamo per colorare carte geografiche infinite e per tassellare il piano. Il Capitolo 7 dimostra gli stessi teoremi per la logica del primo ordine, e la sua dimostrazione segue passo per passo il piano di questo capitolo.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare il teorema di correttezza per induzione sulle derivazioni, e usare un'assegnazione di verità per mostrare che una formula non è derivabile;
- mostrare con una tavola di tre valori che una formula non è derivabile nella logica intuizionistica;
- lavorare con insiemi coerenti e coerenti massimali, e dimostrare il lemma di Lindenbaum;
- dimostrare il teorema di completezza con il lemma di verità, e decidere la derivabilità mediante una tavola di verità;
- dimostrare il teorema di compattezza in due modi, con la completezza e con il lemma di König;
- applicare la compattezza a insiemi infiniti di condizioni, come colorazioni di carte infinite e tassellazioni del piano.

## Prerequisiti

Ti servono i Capitoli 1 e 3 di questo libro. Dal Capitolo 1: le assegnazioni di verità e la loro estensione alle formule (@def:plf-truth-assignment, @thm:plf-valuation-extension), gli insiemi soddisfacibili (@def:plf-satisfiable), la conseguenza semantica (@def:plf-consequence, @prop:plf-consequence-unsat) e l'induzione sulle formule (@thm:plf-induction-formulas). Dal Capitolo 3: le derivazioni (@def:pnd-derivation, @def:pnd-derivable), la regola RAA, l'induzione sulle derivazioni (@lem:pnd-induction-derivations), e i fatti sulle derivazioni della @sec:pnd-derived-rules. Da F1 ti servono gli [[countable-set|insiemi numerabili]] (@def:countable) e il fatto che le liste finite di numeri formano un insieme numerabile, da F1, Capitolo 10 (@prop:card-finite-sequences). Il Capitolo 2 serve solo per il programma della @sec:psc-soundness.
