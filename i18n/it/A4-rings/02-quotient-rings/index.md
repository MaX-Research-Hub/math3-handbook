---
title: Anelli quoziente e teoremi di isomorfismo
source: content/A4-rings/02-quotient-rings/index.md
source_hash: "8f0f9a94"
translator: agent
reviewed_by: ""
---

Colora ogni intero gaussiano $a + bi$ secondo il resto di $a - 2b$ nella divisione per 5. Il piano si divide in cinque colori (@fig:rquo-opening). I punti di un colore, i multipli di $2 + i$, formano un reticolo quadrato inclinato, e ogni altro colore è un traslato di esso. Se sommi o moltiplichi due punti, il colore del risultato dipende solo dai colori dei due punti. Quindi i cinque colori formano un anello tutto loro, e questo è l'anello $\mathbb{Z}/5$. Questo anello è il quoziente di $\mathbb{Z}[i]$ per l'ideale $(2 + i)$.

::: figure fig:rquo-opening {fig=a4-rquo-opening width=0.9}
Gli interi gaussiani $a + bi$ con $\lvert a \rvert, \lvert b \rvert \le 3$, ciascuno contrassegnato dalla sua classe modulo $2 + i$. I punti grandi sono i multipli di $2 + i$. Il quadrato tratteggiato con vertici $0$, $2 + i$, $1 + 3i$ e $-1 + 2i$ contiene un punto per ogni classe. A destra: i nomi delle cinque classi.
:::

A3 ha diviso un gruppo per un sottogruppo normale, e A2 uno spazio vettoriale per un sottospazio. Questo capitolo divide un anello per un ideale. Gli ideali del Capitolo 1 sono esattamente i sottoinsiemi che rendono ben definito il prodotto di due classi, e sono esattamente i nuclei degli omomorfismi di anelli.

Due tipi di ideali sono più importanti degli altri. Un ideale primo dà un quoziente senza divisori dello zero, e un ideale massimale dà un campo. Gli ideali massimali esistono in ogni anello con $1$, per il lemma di Zorn. L'ultima sezione principale li usa per costruire nuovi campi: per un polinomio irriducibile $f$ su un campo $F$, il quoziente $F[x]/(f)$ è un campo più grande in cui $f$ ha una radice. È così che nascono i campi con 4, 8, 9 e 25 elementi, ed è il primo passo della teoria di Galois in A5. Un breve pacchetto Go esegue calcoli in questi campi, e i capitoli successivi lo usano.

## Obiettivi

Dopo questo capitolo saprai:

- costruire l'anello quoziente $R/I$, calcolare in esso con un insieme di rappresentanti, e spiegare perché $I$ deve essere un ideale;
- identificare un quoziente con un anello noto tramite il primo teorema di isomorfismo;
- trovare gli ideali di un quoziente tramite il teorema di corrispondenza, e usare il secondo e il terzo teorema di isomorfismo;
- decidere se un ideale è primo o massimale in base al quoziente che esso determina;
- dimostrare che gli ideali massimali esistono con il lemma di Zorn;
- costruire il campo $F[x]/(f)$ per un $f$ irriducibile, scrivere le sue tabelle e trovare gli inversi con l'algoritmo di Euclide esteso.

## Prerequisiti

Dal Capitolo 1 servono gli [[ring|anelli]], gli [[ring-homomorphism|omomorfismi di anelli]] e i loro [[ring-kernel|nuclei]], gli [[ideal|ideali]] e gli [[generated-ideal|ideali generati da elementi]], i [[zero-divisor|divisori dello zero]] e gli [[ring-unit|elementi invertibili]]. Da A3, Capitolo 3 servono i [[quotient-group|gruppi quoziente]], il primo teorema di isomorfismo per i gruppi e il teorema di corrispondenza. Da A2 servono gli [[quotient-space|spazi quoziente]] (Capitolo 2), il [[zorns-lemma|lemma di Zorn]] (Capitolo 1), e la divisione con resto, il massimo comune divisore e i [[irreducible-polynomial|polinomi irriducibili]] su un campo (Capitolo 5). Da F1 servono le [[equivalence-class|classi di equivalenza]] e le [[residue-class|classi di resto]].
