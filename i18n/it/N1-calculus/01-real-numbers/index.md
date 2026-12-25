---
title: I numeri reali
source: content/N1-calculus/01-real-numbers/index.md
source_hash: "cff8e455"
translator: agent
reviewed_by: ""
---

A scuola la retta dei numeri è una linea continua. Ciascun suo punto è un numero, e ciascun numero è un punto. I numeri razionali, le frazioni $p/q$, sembrano riempire la retta: fra due qualsiasi ce n'è sempre un terzo, e la @fig:reals-number-line mostra come si affollino in ogni suo tratto. Però lasciano dei buchi. La diagonale del quadrato unitario ha lunghezza $\sqrt{2}$, e nessuna frazione ha quadrato 2. Ingrandendo intorno a 1.414 si trovano frazioni da entrambe le parti di $\sqrt{2}$, vicine quanto si vuole, ma nessuna coincide con $\sqrt{2}$ stesso.

::: figure fig:reals-number-line {fig=n1-number-line width=1}
I numeri naturali, gli interi e i razionali su una retta. I razionali con denominatore fino a 8 sembrano già una linea continua. L'ingrandimento di $[1.40, 1.43]$ mostra i razionali con denominatore fino a 60: si avvicinano a $\sqrt{2}$ da entrambe le parti, e nessuno di essi è $\sqrt{2}$.
:::

L'analisi ha bisogno di una retta senza buchi. Un limite, una radice di un'equazione, l'area sotto una curva: ognuno è un numero a cui un processo si avvicina. Se quel numero manca, il processo non serve a niente. In questo capitolo fissiamo una volta per tutte i numeri reali per tutto il libro. Elenchiamo le loro regole come assiomi: le regole dell'aritmetica, le regole d'ordine e l'assioma di completezza. Quest'ultimo dice che la retta non ha buchi. Ogni fatto sulla retta reale che hai usato a scuola segue da queste regole. Dimostriamo i fatti che l'analisi usa più spesso: la disuguaglianza triangolare, la proprietà archimedea, la densità dei razionali e l'esistenza di $\sqrt{2}$ e di ogni radice $n$-esima. Poi mostriamo che i numeri reali non si possono elencare in una successione e abbozziamo come si possono costruire a partire dai razionali.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare gli assiomi di un campo ordinato completo e dimostrare le regole sulle disuguaglianze e sui valori assoluti;
- trovare l'estremo superiore e l'estremo inferiore di un insieme di numeri, e dimostrare la risposta con la proprietà di approssimazione;
- usare la proprietà archimedea per trovare un intero $n$ con $1/n < \varepsilon$, e un numero razionale fra due numeri reali;
- dimostrare che $\sqrt{2}$ e ogni radice $n$-esima di un numero positivo esistono, e calcolarle con il metodo di bisezione;
- usare intervalli incapsulati per individuare un numero e per dimostrare che i numeri reali non sono numerabili;
- spiegare in sintesi come si costruiscono i numeri reali a partire dai razionali.

## Prerequisiti

Questo capitolo usa il linguaggio di F1, il volume sulle dimostrazioni. Ti servono gli [[set>|insiemi]] e le [[function>|funzioni]], i quantificatori e la loro negazione (F1, Capitolo 2), e la dimostrazione per assurdo (F1, Capitolo 3). Ti servono inoltre i maggioranti e gli estremi superiori in un ordine (F1, Capitolo 6), l'induzione e il principio del buon ordinamento dei numeri naturali (F1, Capitolo 7), e gli insiemi numerabili (F1, Capitolo 10). Il Capitolo 11 di F1 costruisce i razionali dagli interi e trova in essi il buco che la @sec:rationals-not-enough richiama. Dalla scuola ti servono le frazioni, le potenze e l'abitudine di rappresentare i numeri su una retta. Come in tutto il libro, i numeri naturali $\mathbb{N} = \{0, 1, 2, \dots\}$ partono da 0.
