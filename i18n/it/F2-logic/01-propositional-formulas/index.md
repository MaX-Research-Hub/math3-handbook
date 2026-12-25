---
title: Formule proposizionali e tavole di verità
source: content/F2-logic/01-propositional-formulas/index.md
source_hash: "97ba6f7b"
translator: agent
reviewed_by: ""
---

In F1 hai scritto $(p \wedge q) \Rightarrow \neg r$ e hai compilato la sua tavola di verità, riga per riga. Trattavi la formula come il nome di un enunciato, e ti interessava il suo valore di verità. In questo capitolo la formula stessa è l'oggetto. È una stringa di dieci simboli, e ci poniamo domande sulle stringhe. Quali stringhe sono formule? Una stringa si può leggere in due modi? Come fa un programma a calcolare il valore di una formula che riceve come testo? La @fig:plf-opening mostra le tre facce di una formula che il capitolo mette in relazione: la stringa, il suo albero di formazione e la sua tavola di verità.

::: figure fig:plf-opening {fig=f2-plf-opening width=0.95}
La formula $((p \wedge q) \to \neg r)$ disegnata in tre modi. A sinistra: la stringa dei suoi dieci simboli. Al centro: il suo albero di formazione, con il connettivo principale $\to$ alla radice. A destra: la sua tavola di verità, con il valore 0 solo nella riga in cui $p$, $q$ e $r$ valgono tutti 1.
:::

Le risposte richiedono attenzione, perché su di esse si fonda tutto il resto del libro. Una dimostrazione nel Capitolo 3 è un albero di formule e un programma la verifica simbolo per simbolo. I teoremi dei Capitoli 4 e 7 dicono che ogni formula ha una proprietà, e le loro dimostrazioni procedono per induzione sulle formule. La definizione di verità nel Capitolo 5 è una ricorsione sulle formule. Quindi questo capitolo presenta i tre strumenti che il libro usa più spesso: il teorema di leggibilità unica, che dice che una formula ha esattamente un albero di formazione; la dimostrazione per induzione sulle formule e la definizione per ricorsione sulle formule. Poi definisce le assegnazioni di verità, gli insiemi soddisfacibili e la conseguenza semantica, il lato semantico della logica proposizionale, e si conclude con il costo delle tavole di verità, che porta ai Capitoli 2 e 3.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se una stringa di simboli è una formula e disegnare l'albero di formazione di una formula;
- dimostrare il teorema di leggibilità unica e usarlo per leggere una formula con un programma;
- dimostrare un fatto su tutte le formule per induzione sulle formule e definire una funzione sulle formule per ricorsione;
- calcolare il valore di una formula rispetto a un'assegnazione di verità e dimostrare che dipende solo dalle variabili che occorrono nella formula;
- stabilire se un insieme di formule è soddisfacibile e se $\Gamma \models \varphi$, e passare da conseguenza a insoddisfacibilità;
- sostituire formule alle variabili e sostituire una sottoformula con una equivalente, e dire che cosa conserva ciascuna operazione;
- contare le funzioni di verità di $n$ variabili e spiegare perché le tavole di verità diventano presto troppo grandi.

## Prerequisiti

Ti serve il Capitolo 1 di F1: i connettivi (@def:connective), le tavole di verità e l'@alg:truth-table, le tautologie (@def:tautology), l'equivalenza logica (@def:logical-equivalence) e i ragionamenti validi (@def:stmt-valid-argument). Dal Capitolo 7 di F1 ti servono l'induzione, l'induzione forte (@thm:strong-induction) e le definizioni ricorsive, e dal Capitolo 11 il teorema di ricorsione (@thm:recursion-theorem). Dal Capitolo 5 di F1 ti servono le funzioni e le successioni finite. Le domande della @sec:f2-are-you-ready verificano queste conoscenze.
