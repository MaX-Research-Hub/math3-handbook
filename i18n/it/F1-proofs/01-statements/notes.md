---
title: Note
source: content/F1-proofs/01-statements/notes.md
source_hash: "5f4bd6d3"
translator: agent
reviewed_by: ""
---

## Storia

La logica come calcolo con simboli nasce nel XIX secolo. Nel 1847 Augustus De Morgan pubblicò un libro sulla logica formale, in cui espone le regole per la negazione di termini composti che ora portano il suo nome [@demorgan1847]. Nel 1854 George Boole scrisse la logica come un'algebra [@boole1854]. I suoi simboli rappresentavano classi di oggetti, con $xy$ per gli oggetti sia in $x$ sia in $y$, 1 per tutto e 0 per il nulla. Le leggi della @prop:stmt-laws sono le leggi della sua algebra, e il nome «booleano» per i valori vero e falso in programmazione deriva da lui.

Gottlob Frege diede nel 1879 il primo linguaggio formale in cui si possono scrivere tutti gli enunciati della matematica [@frege1879]. Ha simboli per «non», «se ... allora» e «per ogni», insieme a regole che indicano quali passi una dimostrazione può compiere. La sua notazione era bidimensionale e difficile da stampare, e nessuno la usa più oggi, ma la sua idea di una dimostrazione come lista di formule, ciascuna verificata da una regola, è l'idea alla base di Lean.

La tavola di verità come metodo arrivò dopo. Emil Post usò tavole di valori di verità nel 1921 [@post1921], e dimostrò che le formule vere in ogni riga sono esattamente le formule che un certo sistema di assiomi dimostra. Ludwig Wittgenstein usò le stesse tavole nel 1922, e diede i nomi di tautologia e contraddizione ai due casi estremi [@wittgenstein1922, 4.46]. Henry Sheffer mostrò nel 1913 che un unico connettivo basta per costruire tutti gli altri [@sheffer1913]. L'@exr:stmt-nand ti chiede di dimostrarlo.

Nel 1938 Claude Shannon mostrò, in un articolo tratto dalla sua tesi di laurea, che circuiti di interruttori calcolano formule logiche: gli interruttori in serie danno «e», quelli in parallelo danno «o» [@shannon1938]. Questa è l'idea della @fig:stmt-switches, ed è il motivo per cui ogni chip di un computer è una grande formula logica in silicio.

Il rompicapo delle carte della pagina iniziale viene da Peter Wason [@wason1968]. Nel 1982 Richard Griggs e James Cox scoprirono che la maggior parte delle persone risolve il rompicapo quando la regola riguarda l'età per bere, come nella quarta domanda della @chk:stmt-tautologies [@griggs1982]. La logica è la stessa.

## Dove porta questo capitolo

Il Capitolo 2 aggiunge le parole «per ogni» e «esiste», che le formule di questo capitolo non possono esprimere. Il Capitolo 3 usa le equivalenze della @sec:equivalence come metodi di dimostrazione. Il contronominale diventa la dimostrazione per contronominale, la @prop:stmt-iff-two-implications diventa la dimostrazione di un «se e solo se» nelle due direzioni, e il terzo escluso diventa la dimostrazione per casi. Il Capitolo 4 sugli insiemi usa di nuovo le leggi della logica nella forma di leggi per unioni e intersezioni, e i diagrammi di Venn della @fig:stmt-venn-connectives sono i disegni di entrambi. Un corso di logica dimostra che ogni tautologia si può derivare da una breve lista di assiomi per modus ponens. Questo è il teorema di completezza per gli enunciati, dimostrato per primo da Post.

## Altri libri

[@velleman2019, Capitolo 1] tratta gli stessi connettivi con molti esercizi sulla traduzione di frasi dall'inglese. [@hammack2018, Capitolo 2] è un testo gratuito con un capitolo breve e chiaro sulla logica. [@macbeth2023] insegna le dimostrazioni con Lean fin dalla prima pagina, e presenta le dimostrazioni di questo capitolo nello stile della @sec:lean. I libri di rompicapi di Smullyan, a partire da [@smullyan1978], allenano l'uso delle tavole di verità con cavalieri che dicono sempre il vero e furfanti che mentono sempre.
