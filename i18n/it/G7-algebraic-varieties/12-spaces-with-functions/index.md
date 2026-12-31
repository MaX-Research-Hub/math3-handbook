---
title: Varietà come spazi con funzioni, un ponte verso gli schemi
source: content/G7-algebraic-varieties/12-spaces-with-functions/index.md
source_hash: "b060fb16"
translator: agent
reviewed_by: ""
---

Ogni pagina di un atlante è piatta, e nessuna pagina mostra il globo intero. L'atlante è comunque completo, perché indica quali punti di due pagine corrispondono allo stesso luogo. Possiamo fare lo stesso con le varietà. Prendi due copie della retta affine, una con coordinata $t$ e una con coordinata $s$, e dichiara che $t$ e $s = 1/t$ sono lo stesso punto. Il risultato è la retta proiettiva. Non abbiamo scritto un'equazione né scelto uno spazio intorno (@fig:vspc-opening).

::: figure fig:vspc-opening {fig=g7-vspc-opening width=0.95}
Due copie della retta affine, incollate fuori dalle loro origini in due modi. Con $s = 1/t$ il risultato è $\mathbb{P}^1$. Con $s = t$ il risultato è una retta con due origini $o_1$ e $o_2$.
:::

Nessuno spazio proiettivo contiene la retta con due origini. Ci serve quindi anche una regola per gli incollamenti buoni.

Perché dovremmo abbandonare lo spazio intorno? Se togliamo i punti singolari di una curva per via algebrica, o dividiamo una superficie per un gruppo di simmetrie, la risposta è un anello per ogni pezzo affine. Poi i pezzi vanno rimessi insieme. Nel 1946 André Weil definì in questo modo le «varietà astratte».

Noi usiamo questa libertà tre volte: per normalizzare una varietà, per dividere per un gruppo finito e per costruire fibrati in rette. L'ultima sezione dice che cosa aggiungono gli schemi.

## Obiettivi

Dopo questo capitolo potrai:

- descrivere una varietà con le sue funzioni regolari e ritrovare una varietà affine dal suo anello;
- incollare varietà affini e decidere se il risultato è separato;
- dimostrare che una curva liscia completa è proiettiva;
- calcolare la normalizzazione di una varietà e usare la normalità;
- trovare gli invarianti di un gruppo finito e il quoziente di una varietà per il gruppo;
- descrivere i fibrati in rette con funzioni di transizione e calcolare le loro sezioni su $\mathbb{P}^n$ e su curve.

## Prerequisiti

Da questo libro ti servono i Capitoli da 1 a 5 e la prima metà del Capitolo 8.

- Capitoli 1 e 3: il dizionario di una varietà affine, funzioni regolari, morfismi, completezza, applicazioni razionali.
- Capitoli 4 e 5: dimensione, morfismi finiti, basi di trascendenza separanti, punti lisci.
- Capitolo 8: applicazioni razionali da curve lisce, il modello proiettivo liscio di un campo, divisori e gruppo delle classi, e per una risposta il fatto che una curva privata di un punto è affine (@cor:cdiv-affine).

Da A7 ti servono la [[integral-closure|chiusura integrale]], la [[noether-normalization|normalizzazione di Noether]] e gli [[discrete-valuation-ring|anelli di valutazione discreta]]. Da A3 ti servono le [[group-action|azioni di gruppo]] e le [[orbit|orbite]], e da G1 la [[quotient-topology|topologia quoziente]]. Da A4 ti serve il [[ring-chinese-remainder|teorema cinese dei resti]], da A5 il [[primitive-element-theorem|teorema dell'elemento primitivo]] e da A6 il [[nakayama-lemma|lemma di Nakayama]].
