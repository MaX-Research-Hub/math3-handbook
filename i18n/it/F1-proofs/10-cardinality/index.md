---
title: Cardinalità
source: content/F1-proofs/10-cardinality/index.md
source_hash: "b7aab12e"
translator: agent
reviewed_by: ""
---

Un albergo ha una stanza per ogni numero naturale $1, 2, 3, \dots$ e ogni stanza ha un ospite. Arriva un nuovo ospite. L'albergo non ha stanze libere, ma il direttore chiede all'ospite della stanza $n$ di spostarsi nella stanza $n + 1$, per ogni $n$ contemporaneamente. Dopo lo spostamento, la stanza 1 è libera, ogni vecchio ospite ha una stanza e due ospiti non hanno mai la stessa. Poi arriva un pullman con un nuovo ospite per ogni numero naturale. Il direttore sposta l'ospite della stanza $n$ nella stanza $2n$ e assegna le stanze dispari ai passeggeri del pullman. La @fig:hilbert-hotel mostra entrambi gli spostamenti. In un albergo con un numero finito di stanze, entrambi gli spostamenti sono impossibili.

::: figure fig:hilbert-hotel {fig=f1-hilbert-hotel width=1.0}
L'albergo di Hilbert. (a) Un nuovo ospite: l'ospite della stanza $n$ si sposta nella stanza $n + 1$ e la stanza 1 diventa libera. (b) Infiniti nuovi ospiti: l'ospite della stanza $n$ si sposta nella stanza $2n$ e le stanze dispari diventano libere per i passeggeri del pullman.
:::

La storia è di David Hilbert e mostra che gli insiemi infiniti non si comportano come quelli finiti. Una parte di un insieme infinito può essere grande quanto l'insieme stesso. Per rendere preciso «grande quanto», questo capitolo usa le biiezioni del Capitolo 5: due insiemi hanno la stessa grandezza quando esiste una biiezione fra essi. Con questa definizione si possono confrontare gli insiemi infiniti. L'insieme dei numeri razionali ha la stessa grandezza dell'insieme dei numeri naturali, anche se i razionali sono densi sulla retta. L'insieme delle successioni di 0 e 1 è più grande, e lo sono i numeri reali. Inoltre per ogni insieme esiste un insieme più grande, il suo insieme delle parti, quindi non esiste un infinito massimo. Le dimostrazioni sono brevi e due di esse, il ragionamento diagonale e la dimostrazione del teorema di Cantor, sono fra le dimostrazioni più celebri della matematica. L'ultima sezione mostra come Lean enuncia questi risultati e dimostra il teorema di Cantor.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che due insiemi hanno la stessa grandezza trovando una biiezione, e dimostrare che la relazione «stessa grandezza» è una relazione di equivalenza;
- spiegare perché il numero di elementi di un insieme finito è ben definito, e usare il principio dei cassetti;
- dimostrare che un insieme è numerabile elencandone gli elementi, con un'iniezione in $\mathbb{N}$ o con una suriezione da $\mathbb{N}$;
- dimostrare che $\mathbb{N} \times \mathbb{N}$, $\mathbb{Z}$ e $\mathbb{Q}$ sono numerabili, e calcolare l'accoppiamento di Cantor e il suo inverso;
- dimostrare che unioni e prodotti di insiemi numerabili sono numerabili, e indicare dove interviene l'assioma della scelta;
- dimostrare con il ragionamento diagonale che un insieme è più che numerabile;
- dimostrare il teorema di Cantor sull'insieme delle parti e il teorema di Schröder-Bernstein, e usarli per confrontare insiemi;
- enunciare l'ipotesi del continuo e dire che cosa si sa di essa;
- leggere brevi dimostrazioni in Lean su biiezioni, insiemi numerabili e teorema di Cantor.

## Prerequisiti

Ti servono le funzioni del Capitolo 5: funzioni iniettive, suriettive e biiettive (@def:injective, @def:surjective, @def:bijective), composte (@prop:comp-injective, @prop:comp-surjective) e funzioni inverse (@thm:bijective-iff-inverse). Dal Capitolo 4 ti servono sottoinsiemi, prodotti cartesiani, insiemi delle parti e unioni indicizzate, e il paradosso di Russell (@thm:russell). Dal Capitolo 6 ti servono le relazioni di equivalenza (@def:equivalence-relation). Dal Capitolo 7 ti servono le dimostrazioni per induzione (@thm:induction), le definizioni per ricorsione e il principio del buon ordinamento (@thm:well-ordering), e la @sec:unions-products usa la scomposizione in primi del Capitolo 9 (@thm:fundamental-theorem-arithmetic). Gli esempi con numeri reali e intervalli usano solo l'algebra scolastica.
