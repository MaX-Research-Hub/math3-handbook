---
title: Radici quadrate e radicali
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/index.md
source_hash: "b8e598ec"
translator: agent
reviewed_by: ""
---

Una famiglia vuole un giardino quadrato con area 50 m². Quanto misura ogni lato? Il lato $s$ deve soddisfare $s^2 = 50$. Poiché $7^2 = 49$, il lato è un po' più di 7 m. Una calcolatrice dice 7.0710678, ma nemmeno questo valore è esatto: $7.0710678^2 = 49.99999986\ldots$. Il lato esatto è la radice quadrata di 50, che si scrive $\sqrt{50}$.

C'è un secondo modo di vedere questo lato. Disegna il quadrato con i vertici in quattro punti di una griglia di quadratini di lato 1 m, come nella @fig:surd-opening. Il quadrato inclinato nella parte (b) è formato da 25 quadratini inclinati, in 5 file di 5. Ogni quadratino è formato da quattro metà di quadratino della griglia, quindi la sua area è 2 m². Il suo lato è la diagonale di un quadratino della griglia, che è lunga $\sqrt{1^2 + 1^2} = \sqrt{2}$ m. Quindi il lato del giardino è formato da 5 lati piccoli: $\sqrt{50} = 5\sqrt{2}$.

::: figure fig:surd-opening {fig=s15-surd-opening width=1}
Un giardino quadrato di area 50 m² su una griglia di quadratini di 1 m. (a) I suoi vertici sono punti della griglia: un lato va di 7 m verso destra e di 1 m verso l'alto, e $7^2 + 1^2 = 50$. (b) La stessa area come quadrato inclinato formato da 25 quadratini di area 2 m², in 5 file di 5. Ogni lato è formato da 5 diagonali di un quadratino della griglia, quindi misura $5\sqrt{2}$ m.
:::

Le due risposte $\sqrt{50}$ e $5\sqrt{2}$ indicano lo stesso numero. Questo capitolo dà le regole che trasformano una forma nell'altra. Le usiamo per semplificare radicali, per sommarli e moltiplicarli e per eliminarli dal denominatore di una frazione. Alla fine risolviamo l'equazione $x^2 = c$. È la prima equazione di secondo grado del libro, ed è la base dei Capitoli da 6 a 8.

::: note {for=teachers}
Gli studenti hanno incontrato $\sqrt{a}$ in S12, Capitolo 7, e la dimostrazione che $\sqrt{2}$ non è una frazione in S12, Capitolo 8. Qui li ricordiamo e poi dimostriamo le regole per prodotti e quozienti di radicali a partire da un solo fatto: due numeri che sono 0 o positivi e hanno lo stesso quadrato sono uguali (@lem:surd-unique). Il capitolo insiste sulla condizione $a \ge 0$ in ogni regola, perché gli errori tipici nascono dall'uso delle regole fuori dal loro campo di validità: $\sqrt{a^2} = a$ per $a$ negativo (@pit:surd-sqrt-square), $\sqrt{a} + \sqrt{b} = \sqrt{a + b}$ (@pit:surd-sum) e $\sqrt{9} = \pm 3$ (@pit:surd-plus-minus). L'ultima sezione prepara i Capitoli da 6 a 8: l'equazione $x^2 = c$ ha due, una o nessuna soluzione (@prop:surd-square-equation).
:::

## Obiettivi

Dopo questo capitolo saprai:

1. dire che cosa significa $\sqrt{a}$ e usare $\sqrt{a^2} = |a|$ e l'ordine delle radici quadrate;
2. dimostrare e usare le regole $\sqrt{a}\sqrt{b} = \sqrt{ab}$ e $\frac{\sqrt{a}}{\sqrt{b}} = \sqrt{\frac{a}{b}}$ per $a, b \ge 0$;
3. scrivere un radicale in forma semplificata e sommare e sottrarre radicali simili;
4. razionalizzare il denominatore di una frazione con $\sqrt{b}$ o $p + q\sqrt{r}$ al denominatore;
5. risolvere le equazioni $x^2 = c$ e $(x - h)^2 = c$ e dire quando hanno due, una o nessuna soluzione.

## Che cosa ti serve

Ti servono le proprietà delle potenze con esponenti interi del Capitolo 1, in particolare $(ab)^2 = a^2 b^2$ e $\left(\frac{a}{b}\right)^2 = \frac{a^2}{b^2}$. Ti servono le radici quadrate e il valore assoluto $|a|$ (S12, Capitolo 7) e il fatto che $\sqrt{2}$ non è una frazione (S12, Capitolo 8). Il teorema di Pitagora (S12, Capitolo 9) compare in alcuni esempi. Usiamo anche la proprietà distributiva per sviluppare il prodotto di due somme.
