---
title: "La formula risolutiva e il discriminante"
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/index.md
source_hash: "cb3c8d20"
translator: agent
reviewed_by: ""
---

Risolvi l'equazione
$$ 2x^2 + 3x - 1 = 0. $$
Il Capitolo 5 ci dice che il membro di sinistra non si scompone con numeri interi: le coppie con prodotto $ac = -2$ sono $1, -2$ e $-1, 2$, con somme $-1$ e $1$, e nessuna delle due somme è 3. Il Capitolo 7 la risolve comunque. Dividi per 2, completa il quadrato ed estrai le radici quadrate:
$$ \left(x + \frac{3}{4}\right)^2 = \frac{17}{16}, \quad\text{quindi}\quad x = \frac{-3 \pm \sqrt{17}}{4}. $$
Il grafico di $y = 2x^2 + 3x - 1$ interseca l'asse $x$ in questi due numeri, vicino a 0.28 e $-1.78$ (@fig:qf-opening).

::: figure fig:qf-opening {fig=s15-qf-opening width=0.75}
Il grafico di $y = 2x^2 + 3x - 1$. Interseca l'asse $x$ in $x = \frac{-3 + \sqrt{17}}{4} \approx 0.28$ e in $x = \frac{-3 - \sqrt{17}}{4} \approx -1.78$. Nessuna delle due radici è una frazione.
:::

Ogni nuova equazione richiede gli stessi passaggi: dividere, spostare, completare il quadrato, estrarre le radici. In questo capitolo compiamo questi passaggi una volta sola, con le lettere $a$, $b$ e $c$ al posto dei numeri. Il risultato è una formula che dà le radici di ogni equazione di secondo grado a partire dai suoi tre coefficienti. Dentro la formula compare il numero $b^2 - 4ac$. Il suo segno dice, prima di qualsiasi altro calcolo, se le radici sono due, una oppure nessuna.

::: note {for=teachers}
La Sezione 1 deriva la formula dalla @prop:cs-equivalent del Capitolo 7, con attenzione al segno di $a$ sotto la radice. La Sezione 2 introduce il nome di discriminante e dimostra il teorema sul numero delle radici. La Sezione 3 dà il discriminante ridotto quando il coefficiente centrale è pari, così i numeri restano piccoli. La Sezione 4 confronta i metodi e dimostra che le radici di un'equazione a coefficienti interi sono razionali esattamente quando il discriminante è un quadrato perfetto. Questo è il criterio di scomposizione promesso nel Capitolo 5. La Sezione 5 risolve le equazioni che diventano di secondo grado con una sostituzione e mostra come elevare al quadrato ed eliminare le frazioni possa introdurre radici spurie. Fai derivare la formula una volta agli studenti, con una scheda dei passaggi. Gli errori tipici sono il segno di $b$, il prodotto $4ac$ con $c$ negativo e la barra di frazione sotto solo una parte del numeratore.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. derivare la formula risolutiva con il completamento del quadrato e usarla per risolvere qualsiasi equazione di secondo grado;
2. calcolare il discriminante e dire dal suo segno quante radici ha un'equazione, senza risolverla;
3. usare il discriminante ridotto quando il coefficiente di $x$ è pari;
4. scegliere un metodo rapido per una data equazione e dire dal discriminante se le radici sono razionali;
5. risolvere le equazioni biquadratiche e altre equazioni che diventano di secondo grado, e controllare le radici spurie.

## Che cosa ti serve

Dal Capitolo 7 ti serve il completamento del quadrato e l'equivalenza tra $ax^2 + bx + c = 0$ e $\left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}$ (@prop:cs-equivalent). Dal Capitolo 2 ti servono le regole sulle radici quadrate e la forma semplificata. Dal Capitolo 6 ti servono la legge di annullamento del prodotto e i passaggi che perdono o aggiungono radici.
