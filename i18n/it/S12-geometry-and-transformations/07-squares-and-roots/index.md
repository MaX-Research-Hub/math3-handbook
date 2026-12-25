---
title: Quadrati e radici quadrate
source: content/S12-geometry-and-transformations/07-squares-and-roots/index.md
source_hash: "c9693fcd"
translator: agent
reviewed_by: ""
---

Una famiglia ha un giardino quadrato con un'area di 49 metri quadrati. Quanto misura un lato? Il giardino ha 7 file di 7 quadrati di un metro, quindi il lato è 7 m. I vicini hanno un giardino quadrato di 40 metri quadrati. La @fig:sqr-opening mostra entrambi i giardini alla stessa scala. Il secondo lato è un po' più corto di 7 m, ma non è 6 m, perché $6 \cdot 6 = 36$. Quanto misura?

::: figure fig:sqr-opening {fig=s12-sqr-opening width=0.7}
(a) Un quadrato di 49 metri quadrati ha 7 file di 7 quadrati di un metro, quindi il suo lato è 7 m. (b) Un quadrato di 40 metri quadrati ha un lato che non è un numero intero di metri.
:::

Per trovare il lato, dobbiamo tornare dall'area al lato. Questo passo indietro ha un nome: la radice quadrata. In questo capitolo impari che cosa è la radice quadrata di un numero e perché ogni numero che è 0 o positivo ne ha esattamente una. Impari anche a calcolarla con tutte le cifre che ti servono. Poi impari le regole che le radici quadrate rispettano, e una regola che non rispettano. Alla fine, parti dal volume di un cubo e torni al suo spigolo.

::: note {for=teachers}
Questo capitolo dà il significato di $\sqrt{a}$ che il resto della serie usa. La radice di $a \ge 0$ è il numero che è 0 o positivo e il cui quadrato è $a$. Il capitolo dimostra che esiste al massimo una tale radice, perché un numero più grande che è 0 o positivo ha un quadrato più grande. Che ce n'è almeno una lo prende dalla geometria: il lato di un quadrato di area $a$. I due errori più comuni sono $\sqrt{9} = \pm 3$ e $\sqrt{a + b} = \sqrt{a} + \sqrt{b}$. Un terzo errore è $\sqrt{x^2} = x$ per un $x$ negativo. Kodaira [@kodaira1992b] insegna le radici quadrate nel volume per la terza media del corso giapponese, con le stesse regole.
:::

## Obiettivi

Dopo questo capitolo saprai:

- calcolare il quadrato di un numero negativo, di una frazione e di un decimale, e spiegare perché nessun quadrato è negativo;
- spiegare che cosa significa $\sqrt{a}$ e perché ogni numero $a \ge 0$ ha esattamente una radice quadrata;
- usare $\sqrt{x^2} = |x|$, e spiegare perché $\sqrt{9}$ è $3$ e non $-3$;
- trovare i due numeri interi tra cui sta una radice, e stringere l'intervallo per avere più cifre decimali;
- usare le regole della radice di un prodotto e di un quoziente, e dimostrare che la radice di una somma non è la somma delle radici;
- dire quante soluzioni ha l'equazione $x^2 = c$, e trovarle;
- trovare lo spigolo di un cubo dal suo volume con la radice cubica.

## Prima di cominciare

Ti servono le [[power-of-number|potenze]], e in particolare il quadrato $x^2 = x \cdot x$ di un numero. Ti servono i [[square-number|quadrati perfetti]] $1, 4, 9, 16, 25$ e così via, e l'[[area|area]] di un quadrato. Ti serve il [[absolute-value-as-distance|valore assoluto]] $|a|$ di un numero, cioè la sua distanza da 0 sulla retta dei numeri. Per l'ultima sezione ti serve il [[volume|volume]] di un [[cube|cubo]], cioè il numero di [[unit-cube|cubetti unitari]] che lo riempiono.
