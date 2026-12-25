---
title: Quantificatori
source: content/F1-proofs/02-quantifiers/index.md
source_hash: "22ab0881"
translator: agent
reviewed_by: ""
---

Un hotel ha cento camere e ogni porta si apre con una carta. Il direttore dice questo: per ogni porta c'è una carta che la apre. L'addetto alle pulizie dice questo: c'è una carta che apre ogni porta. Le due frasi usano le stesse parole in ordine diverso, ma non dicono la stessa cosa. Il direttore parla di cento carte, una per ogni porta, che possono essere tutte diverse. L'addetto alle pulizie parla di una sola carta, la carta maestra, che apre tutte le porte. La @fig:quant-opening disegna i due hotel. Se l'addetto alle pulizie ha ragione, allora anche il direttore ha ragione. Il viceversa non vale: un hotel può avere una carta per ogni porta e nessuna carta maestra.

::: figure fig:quant-opening {fig=f1-quantifiers-opening width=0.9}
Carte e porte. Una freccia da una carta a una porta significa che la carta apre la porta. (a) Ogni porta ha la sua carta: per ogni porta c'è una carta. (b) Una carta maestra apre ogni porta: c'è una carta per tutte le porte.
:::

Le parole «per ogni» e «c'è» sono i quantificatori. Ti dicono per quanti oggetti vale una frase: per tutti, o per almeno uno. Il Capitolo 1 ha lavorato con enunciati interi, come «piove». Ha lasciato da parte le frasi con una lettera, come «$x > 3$». Questo capitolo introduce le lettere. Una frase con una lettera diventa un enunciato quando metti un valore al posto della lettera, o quando metti un quantificatore davanti.

Quasi ogni definizione in matematica ha quantificatori, spesso due o tre di fila. «Il numero $n$ è pari» significa «c'è un intero $k$ con $n = 2k$». «La successione $a_n$ tende a 0» ha tre quantificatori di fila, e N1 costruisce tutta l'analisi su frasi di questo tipo. Per leggere una definizione di questo tipo, negarla e dimostrarla, devi maneggiare i quantificatori con la stessa cura dei connettivi del Capitolo 1. Questo capitolo ti mostra come fare. Alla fine scrivi i quantificatori in Lean, dove una dimostrazione di «per ogni» è una funzione e una dimostrazione di «c'è» è una coppia.

## Obiettivi

Dopo questo capitolo saprai:

- trovare l'insieme di verità di un predicato su un dato dominio;
- leggere e scrivere enunciati con «per ogni» e «esiste», a parole e in simboli;
- negare un enunciato con quantificatori mediante la regola di scambio, e dire la negazione a parole;
- decidere la verità di un enunciato con due o tre quantificatori annidati, e capire perché il loro ordine conta;
- leggere la definizione di limite come un gioco tra due giocatori;
- dimostrare che esattamente un oggetto ha una proprietà, in due passi: esistenza e unicità;
- leggere e scrivere brevi dimostrazioni in Lean di enunciati con $\forall$ ed $\exists$.

## Prerequisiti

Ti serve il Capitolo 1: enunciati, connettivi, tavole di verità, leggi di De Morgan e contronominale. Dalla scuola ti servono i numeri naturali, gli interi, le frazioni e la retta dei numeri. In questo libro $\mathbb{N}$ è l'insieme dei numeri naturali $0, 1, 2, 3, \dots$, con 0 incluso, come in Lean. Gli interi sono $\mathbb{Z}$, i numeri razionali (le frazioni) sono $\mathbb{Q}$, e i numeri reali (i punti della retta dei numeri) sono $\mathbb{R}$.
