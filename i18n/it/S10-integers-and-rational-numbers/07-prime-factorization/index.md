---
title: Ogni numero è un prodotto di primi
source: content/S10-integers-and-rational-numbers/07-prime-factorization/index.md
source_hash: "635353f9"
translator: agent
reviewed_by: ""
---

Ana e Ben scompongono ciascuno il numero 360 in fattori più piccoli. Ana parte da $360 = 36 \times 10$. Ben parte da $360 = 8 \times 45$. Continuano a scomporre ogni fattore in due fattori più piccoli, finché non si può più andare avanti. I loro due disegni sono diversi, come nella @fig:prm-opening. Ma alla fine di entrambi i disegni ci sono gli stessi numeri: tre 2, due 3 e un 5. È fortuna? Una terza persona, con un terzo modo di scomporre, otterrebbe ancora gli stessi numeri?

::: figure fig:prm-opening {fig=s10-prm-opening width=0.9}
(Due modi di scomporre 360. L'albero di Ana parte da $36 \times 10$ e quello di Ben parte da $8 \times 45$. Entrambi finiscono con i primi 2, 2, 2, 3, 3 e 5.)
:::

La risposta è sì, ed è uno dei fatti più importanti sui numeri naturali. Ogni numero naturale maggiore di 1 è un prodotto di primi in un solo modo. I numeri primi sono i mattoni dei numeri naturali, come gli atomi sono i mattoni della materia. Questo capitolo ripassa i numeri primi, mostra come scomporre un numero in primi, spiega perché il risultato è sempre lo stesso e usa il risultato per trovare tutti i divisori di un numero.

::: note {for=teachers}
Questo capitolo riguarda i numeri naturali, non i numeri negativi. Prepara il Capitolo 8, dove il massimo comune divisore e il minimo comune multiplo si ottengono dalle scomposizioni in fattori primi, e il Capitolo 9, dove si riducono le frazioni ai minimi termini. Il criterio per i primi, «prova i primi $p$ con $p \times p \le n$», ha una spiegazione breve, e i lettori dovrebbero conoscerla. L'unicità della scomposizione in fattori primi viene enunciata e usata. Il capitolo la dimostra a partire da un fatto sui numeri primi che enuncia senza dimostrazione, e mostra un piccolo mondo di numeri in cui l'unicità non vale. Questo rende chiaro che l'unicità è un fatto da dimostrare, non una verità ovvia. Gli errori più comuni sono considerare primo il numero 1, considerare primo ogni numero dispari e fermare un albero dei fattori a un numero come 9 o 15.
:::

## Obiettivi

Dopo questo capitolo saprai:

- decidere se un numero è primo provando i primi $p$ con $p \times p$ non maggiore del numero;
- trovare la scomposizione in fattori primi di un numero con un albero dei fattori o dividendo più volte per il più piccolo divisore primo;
- scrivere i fattori primi ripetuti come potenze, come in $360 = 2^3 \times 3^2 \times 5$;
- spiegare perché la scomposizione in fattori primi di un numero è la stessa per ogni albero dei fattori, e dare un esempio di mondo di numeri in cui questo non vale;
- trovare tutti i divisori di un numero, contarli e decidere se un numero è un quadrato, partendo dalla sua scomposizione in fattori primi.

## Prima di cominciare

Ti servono la moltiplicazione e la divisione tra numeri naturali, e le parole fattore, divisore, multiplo, numero primo e numero composto, dei libri precedenti. In questo capitolo, «numero» significa un numero naturale, salvo indicazioni diverse nel testo.
