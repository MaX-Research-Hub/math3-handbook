---
title: Probabilità condizionata e indipendenza
source: content/P1-probability/02-conditional-probability/index.md
source_hash: "42bfc245"
translator: agent
reviewed_by: ""
---

Una città sottopone 1000 persone a uno screening per una malattia. Due persone su cento ce l'hanno. Il test individua la malattia nel 95% delle persone malate e dà un falso allarme nel 5% delle persone sane. Il tuo test risulta positivo. Qual è la probabilità che tu abbia la malattia? Molti rispondono 95%. La risposta corretta è circa il 28%.

La @fig:cp-natural-frequencies mostra il perché. Delle 1000 persone, 20 hanno la malattia e il test ne individua 19. Delle 980 persone sane, il 5%, cioè 49, riceve un falso allarme. Quindi 68 persone risultano positive e solo 19 di queste sono malate. Tra le persone con un test positivo, la quota di malate è $19/68 \approx 0.28$.

::: figure fig:cp-natural-frequencies {fig=p1-bayes-natural-frequencies width=1}
Un test di screening su 1000 persone, come conteggi. Ogni quadratino è una persona. Le 20 persone malate sono in colore, e le persone con un test positivo hanno un contorno scuro. Delle 68 persone che risultano positive, solo 19 sono malate.
:::

Il numero 95% risponde a un'altra domanda: delle persone malate, quante risultano positive? Le due domande sembrano simili, ma dividono per gruppi diversi. La prima divide per le 68 persone con un test positivo. La seconda divide per le 20 persone malate. Una probabilità che calcoliamo all'interno di un gruppo è una probabilità condizionata, e questo capitolo insegna a usarla nei calcoli e a tenere distinte le due domande.

La seconda idea del capitolo è l'indipendenza. Due eventi sono indipendenti quando sapere che uno si è verificato non cambia la probabilità dell'altro. I lanci di una moneta sono il caso modello. Con l'indipendenza possiamo costruire un modello di infiniti lanci e possiamo porre domande su tutta la sequenza infinita: prima o poi esce testa? Una serie di dieci teste esce infinite volte? I lemmi di Borel e Cantelli rispondono a queste domande. Alla fine del capitolo usiamo gli strumenti su tre celebri rompicapi, e vediamo che un rompicapo ha una risposta solo dopo che ne abbiamo scritto il modello.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare una probabilità condizionata a partire dalla sua definizione e dimostrare che condizionare a un evento dà una nuova misura di probabilità;
- usare la regola del prodotto, la formula della probabilità totale e la formula di Bayes, con un albero o con i conteggi;
- decidere se due eventi, o una famiglia di eventi, sono indipendenti, e dare esempi di eventi indipendenti a due a due ma non mutuamente indipendenti;
- descrivere con un modello infinite prove indipendenti, e usarlo nei calcoli;
- enunciare e dimostrare i due lemmi di Borel e Cantelli e usarli per decidere se infiniti eventi di una sequenza si verificano;
- scrivere un modello onesto per un rompicapo come le tre porte e trovare la risposta dal modello.

## Prerequisiti

Ti serve il Capitolo 1: uno spazio di probabilità $(\Omega, \mathcal{F}, \mathbb{P})$, gli assiomi, le regole per complementari e unioni, la disuguaglianza di Boole e la continuità della probabilità. D1, Capitolo 15 ha trattato la probabilità condizionata e l'indipendenza in uno spazio finito; questo capitolo non lo dà per acquisito, ma i suoi esempi aiutano. Da N1 ti servono le serie a termini non negativi e le loro somme (N1, Capitolo 4), e la disuguaglianza $1 - x \le e^{-x}$, che dimostriamo dove ci serve.
