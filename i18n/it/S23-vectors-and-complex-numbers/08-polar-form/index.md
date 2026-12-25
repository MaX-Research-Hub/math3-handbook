---
title: "Ruotare e dilatare: la forma trigonometrica"
source: content/S23-vectors-and-complex-numbers/08-polar-form/index.md
source_hash: "dda70158"
translator: agent
reviewed_by: ""
---

Prendi il triangolo con i vertici $1$, $2$ e $2 + i$, e moltiplica ogni vertice per $1 + i$. I nuovi vertici sono $1 + i$, $2 + 2i$ e $1 + 3i$ (@fig:polar-opening). Il nuovo triangolo ha la stessa forma di quello di partenza. È il triangolo di partenza ruotato attorno a $0$ di $\pi/4$, cioè $45^\circ$, e dilatato del fattore $\sqrt{2}$.

::: figure fig:polar-opening {fig=s23-polar-opening width=0.5}
Il triangolo $T$ e la sua immagine $(1 + i)T$. La moltiplicazione per $1 + i$ ruota ogni punto attorno a $0$ di $\pi/4$ e ne dilata la distanza da $0$ del fattore $\sqrt{2}$.
:::

Nel Capitolo 7 la somma di due numeri complessi era la somma di due vettori, come nel Capitolo 1. Il prodotto non aveva ancora un'immagine. Questo capitolo gliela dà. Descriviamo ogni numero complesso con la sua distanza da $0$ e la sua direzione. In questa descrizione, la moltiplicazione ruota e dilata, come mostra il triangolo.

## Obiettivi

Dopo questo capitolo saprai:

1. trovare l'argomento e l'argomento principale di un numero complesso diverso da $0$;
2. scrivere un numero complesso in forma trigonometrica, e trasformare una forma trigonometrica nella forma $a + bi$;
3. moltiplicare e dividere numeri complessi in forma trigonometrica, e spiegare il prodotto come rotazione e dilatazione;
4. ruotare un punto attorno a un centro qualsiasi di un dato angolo, e trovare i vertici di quadrati e triangoli equilateri;
5. evitare tre errori con l'argomento principale: il suo intervallo, l'arcotangente e l'argomento di un prodotto.

## Che cosa ti serve

Ti servono i Capitoli 6 e 7: [[complex-number|numeri complessi]], il [[complex-plane|piano complesso]], il [[complex-conjugate|coniugato]] e il [[modulus|modulo]]. Dai volumi precedenti ti servono il seno e il coseno di un angolo qualsiasi, gli angoli in radianti, e le formule di addizione
$$ \cos(\alpha + \beta) = \cos\alpha\cos\beta - \sin\alpha\sin\beta, \qquad \sin(\alpha + \beta) = \sin\alpha\cos\beta + \cos\alpha\sin\beta. $$ {#eq:polar-addition}
In questo capitolo gli angoli sono in radianti, quindi $\pi$ vale $180^\circ$. A volte diamo anche i gradi.

::: note {for=teachers}
La Sezione 1 definisce un argomento come qualsiasi angolo della direzione, e poi sceglie un valore in $(-\pi, \pi]$. È la convenzione di Mathlib e della maggior parte delle calcolatrici, ma alcuni libri di testo usano $[0, 2\pi)$. A chi ha imparato l'altro intervallo servono il @pit:polar-arg-range e l'@exr:polar-arg-traps. L'arcotangente di $b/a$ nel quadrante sbagliato è l'errore più frequente nelle verifiche. La Sezione 3 è il cuore del capitolo: le formule di addizione dimostrano che la moltiplicazione ruota e dilata. La Sezione 4 usa questo risultato per le rotazioni, e prepara i poligoni regolari del Capitolo 10.
:::
