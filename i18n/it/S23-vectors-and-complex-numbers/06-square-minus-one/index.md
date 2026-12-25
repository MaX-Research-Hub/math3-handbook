---
title: Un numero il cui quadrato è −1
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/index.md
source_hash: "d678947b"
translator: agent
reviewed_by: ""
---

Nel 1572 Rafael Bombelli pubblicò un libro di algebra che conteneva un calcolo strano. Prese l'equazione $x^3 = 15x + 4$. Ha la soluzione $x = 4$, perché $64 = 60 + 4$, e il suo grafico interseca l'asse $x$ tre volte (@fig:cx-opening). Ma la formula per le equazioni di terzo grado, nota dal 1545, dà questa soluzione come somma di due radici cubiche di numeri che contengono $\sqrt{-121}$. Nessun numero reale ha un quadrato negativo, quindi $\sqrt{-121}$ sembrava non significare nulla. Bombelli lo usò lo stesso nei calcoli, secondo regole inventate da lui, e ottenne la risposta 4.

::: figure fig:cx-opening {fig=s23-cx-opening width=0.6}
Il grafico di $y = x^3 - 15x - 4$. Interseca l'asse $x$ in $4$ e in $-2 \pm \sqrt{3}$, quindi l'equazione $x^3 = 15x + 4$ ha tre soluzioni reali. La formula per le cubiche le raggiunge solo attraverso $\sqrt{-121}$.
:::

Questo capitolo rende esatte le sue regole. Aggiungiamo ai numeri reali un nuovo numero $i$ con $i^2 = -1$, e calcoliamo con le espressioni $a + bi$ secondo le usuali regole dell'algebra. Il risultato è un insieme di numeri in cui ogni numero negativo ha una radice quadrata e ogni equazione di secondo grado ha una soluzione.

## Obiettivi

Dopo questo capitolo saprai:

1. spiegare come la formula per le equazioni di terzo grado portò alle radici quadrate di numeri negativi;
2. scrivere un numero complesso nella forma $a + bi$, indicarne la parte reale e la parte immaginaria, e stabilire se due numeri complessi sono uguali;
3. sommare, sottrarre e moltiplicare numeri complessi, e calcolare le potenze di $i$;
4. usare il coniugato per dividere un numero complesso per un altro;
5. risolvere ogni equazione di secondo grado a coefficienti reali, e trovare le radici quadrate di un numero complesso.

## Che cosa ti serve

Ti serve l'algebra con le parentesi, come $(a + b)^2 = a^2 + 2ab + b^2$ e $(a + b)(a - b) = a^2 - b^2$, e lo sviluppo $(a + b)^3 = a^3 + 3a^2 b + 3ab^2 + b^3$. Ti servono la formula risolutiva di secondo grado e il discriminante dei volumi precedenti, e la regola $\sqrt{a}\sqrt{b} = \sqrt{ab}$ per $a, b \ge 0$. I vettori dei Capitoli 1-5 non sono usati qui. Tornano nel Capitolo 7.

::: note {for=teachers}
Il capitolo parte dalla cubica e non da $x^2 = -1$. Gli studenti che partono da $x^2 = -1$ chiedono spesso perché non si debba dire «nessuna soluzione» e fermarsi, e quella risposta è corretta per le equazioni di secondo grado. La cubica di Bombelli mostra una risposta reale che la formula raggiunge solo attraverso radici quadrate di numeri negativi. La Sezione 1 è il motivo e si può raccontare come una storia; solo la verifica di $(2 + i)^3$ nella Sezione 3 ne dipende. Gli errori tipici sono $\operatorname{Im}(3 + 4i) = 4i$ (@pit:cx-imaginary-part), la divisione parte per parte (@pit:cx-divide-parts), e la regola falsa $\sqrt{-4}\sqrt{-9} = \sqrt{36}$ (@pit:cx-root-product). L'immagine dei numeri complessi come punti arriva nel Capitolo 7, così che prima l'algebra si regga da sola.
:::
