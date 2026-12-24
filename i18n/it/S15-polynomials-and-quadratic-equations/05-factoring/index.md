---
title: "Scomporre: la moltiplicazione al contrario"
source: content/S15-polynomials-and-quadratic-equations/05-factoring/index.md
source_hash: "c3971d63"
translator: agent
reviewed_by: ""
---

Prendi una tessera quadrata di lato $x$, cinque strisce di $x$ per 1 e sei quadratini. La loro area totale è $x^2 + 5x + 6$. Riesci a disporre tutte e dodici le tessere in un unico rettangolo, senza spazi vuoti e senza sovrapposizioni? Quali sono i lati del rettangolo?

::: figure fig:fac-opening {fig=s15-fac-opening width=0.9}
(a) Le tessere di $x^2 + 5x + 6$: un quadrato $x^2$, cinque strisce $x$ e sei quadratini. (b) Le stesse tessere in un unico rettangolo. I suoi lati sono $x + 2$ e $x + 3$, quindi $x^2 + 5x + 6 = (x + 2)(x + 3)$.
:::

Dopo qualche tentativo, le tessere si incastrano (@fig:fac-opening). Il quadrato va in un angolo, tre strisce lungo un lato e due strisce lungo l'altro, e i sei quadratini riempiono lo spazio che resta. Il rettangolo ha lati $x + 2$ e $x + 3$. Quindi
$$ x^2 + 5x + 6 = (x + 2)(x + 3). $$
Nel Capitolo 3 siamo andati dal membro di destra a quello di sinistra: abbiamo moltiplicato. Ora torniamo indietro, da un polinomio a un prodotto. Questa è la *scomposizione*. È più difficile della moltiplicazione, così come trovare $391 = 17 \cdot 23$ è più difficile che verificarlo.

Perché ci interessano i prodotti? Un prodotto dice più di una somma. Da $(x + 2)(x + 3)$ vediamo subito che il valore è 0 per $x = -2$ e per $x = -3$, e il Capitolo 6 usa questo fatto per risolvere le equazioni. Un prodotto è anche più facile da semplificare in una frazione, e mostra i lati di un rettangolo di cui conosciamo l'area.

::: note {for=teachers}
Il capitolo legge al contrario le identità dei Capitoli 3 e 4. La Sezione 1 tratta il raccoglimento a fattor comune e quello parziale. La Sezione 2 scompone $x^2 + bx + c$ con la regola «prodotto $c$, somma $b$» e la dimostra. La Sezione 3 estende la regola a $ax^2 + bx + c$ mediante la scissione del termine centrale, con una dimostrazione che il metodo trova una scomposizione in interi ogni volta che esiste. La Sezione 4 legge i prodotti notevoli al contrario, e la Sezione 5 mette tutti i metodi in un unico piano. Le tessere meritano una lezione: uno studente che ha costruito $x^2 + 5x + 6$ come rettangolo sa perché la somma e il prodotto contano. La scomposizione è una ricerca, quindi lascia tempo per provare e sbagliare, e insisti perché ogni risposta sia verificata con lo sviluppo. Sui numeri interi $x^2 + x + 1$ non si scompone; il Capitolo 8 dà un criterio per tutti i trinomi.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. raccogliere il massimo comun divisore dei termini di un polinomio e fare il raccoglimento parziale;
2. scomporre $x^2 + bx + c$ trovando due numeri con somma $b$ e prodotto $c$, e dimostrare perché funziona;
3. scomporre $ax^2 + bx + c$ con la scissione del termine centrale;
4. riconoscere una differenza di quadrati, un trinomio quadrato perfetto e una somma o differenza di due cubi, e scomporle;
5. seguire un piano per scomporre completamente un polinomio, e dimostrare che alcuni trinomi non si scompongono con i numeri interi.

## Che cosa ti serve

Ti servono il prodotto tra polinomi del Capitolo 3 e i prodotti notevoli del Capitolo 4: $(a \pm b)^2 = a^2 \pm 2ab + b^2$, $(a + b)(a - b) = a^2 - b^2$ e $a^3 \pm b^3 = (a \pm b)\left(a^2 \mp ab + b^2\right)$. Dagli anni precedenti ti servono la proprietà distributiva, i divisori di un numero intero e il massimo comun divisore di due numeri interi.
