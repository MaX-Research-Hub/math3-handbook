---
title: Ogni polinomio ha una radice
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/index.md
source_hash: "54c7ce46"
translator: agent
reviewed_by: ""
---

Il grafico reale di $y = x^3 - x + 1$ interseca l'asse $x$ una volta, quindi l'equazione $x^3 - x + 1 = 0$ ha una soluzione reale. Nei numeri complessi ne ha tre (@fig:fta-opening). Questo capitolo mostra che non è un caso: un polinomio di grado $n$ ha $n$ radici complesse, se si contano con attenzione.

::: figure fig:fta-opening {fig=s23-fta-opening width=0.95}
(a) Il grafico di $y = x^3 - x + 1$ incontra l'asse $x$ in un punto, vicino a $-1.32$. (b) Nel piano complesso il polinomio ha tre radici: quella reale e due radici coniugate vicino a $0.66 \pm 0.56\,i$.
:::

Il Capitolo 10 ha risolto $z^n = w$ trovando $n$ soluzioni. Il teorema fondamentale dell'algebra dice che ogni equazione polinomiale a coefficienti complessi ha una soluzione in $\mathbb{C}$. Quindi i numeri complessi sono gli ultimi numeri che servono per le equazioni polinomiali. Con il teorema del fattore, il polinomio si scompone allora in $n$ fattori di grado $1$, e i coefficienti diventano somme e prodotti delle radici.

## Obiettivi

Dopo questo capitolo saprai:

1. usare il teorema del fattore per trovare i fattori di un polinomio dalle sue radici, e le radici dai suoi fattori;
2. enunciare il teorema fondamentale dell'algebra e scrivere un polinomio come prodotto di fattori di grado $1$;
3. usare le radici coniugate per scomporre un polinomio a coefficienti reali in fattori reali di grado $1$ e $2$;
4. spiegare con i numeri di avvolgimento perché ogni polinomio ha una radice, e indicare quali passi della dimostrazione richiedono volumi successivi;
5. usare le formule di Viète per calcolare somme e prodotti delle radici senza trovare le radici.

## Che cosa ti serve

Ti servono i Capitoli 6-10: l'aritmetica dei numeri complessi, il [[complex-conjugate|coniugato]], il [[modulus|modulo]] e la disuguaglianza triangolare $|u + v| \le |u| + |v|$, l'[[argument|argomento]], la [[polar-form|forma trigonometrica]], la [[de-moivre-formula|formula di De Moivre]] e le radici $n$-esime del Capitolo 10. Dai volumi precedenti ti servono i polinomi a coefficienti reali, la formula risolutiva delle equazioni di secondo grado e la somma e il prodotto delle radici di un'equazione di secondo grado.

::: note {for=teachers}
La Sezione 1 dimostra il teorema del fattore in $\mathbb{C}$ con una sola identità, così non serve alcuna divisione tra polinomi. La Sezione 2 enuncia il teorema fondamentale e ne trae le conseguenze. La Sezione 3 dà il ragionamento con gli avvolgimenti, con due lacune dichiarate, elencate nell'@rem:fta-gaps. Non saltatela: sono le figure della @fig:fta-winding che convincono del teorema. La Sezione 4 estende la somma e il prodotto delle radici a tutti i gradi. Un errore comune è il segno di un fattore (@pit:fta-factor-sign). Un altro è usare le radici coniugate per un polinomio i cui coefficienti non sono reali (@pit:fta-real-coefficients).
:::
