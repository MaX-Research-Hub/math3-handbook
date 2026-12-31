---
title: Il teorema di Bézout
source: content/G7-algebraic-varieties/07-bezout-theorem/index.md
source_hash: "449a2523"
translator: agent
reviewed_by: ""
---

Una parabola e una circonferenza sono disegnate cinque volte nella @fig:bzt-opening. Hanno quattro punti comuni, oppure tre, oppure due, oppure soltanto uno. Ma un unico conteggio dà $4$ in ogni figura. Come dobbiamo contare i punti comuni, perché curve di gradi $d$ ed $e$ ne abbiano sempre $de$?

::: figure fig:bzt-opening {fig=g7-bzt-opening width=0.98}
La parabola $y = x^2$ e cinque circonferenze. Il numero in un punto comune è l'ordine dello zero $t$ dopo la sostituzione di $(t, t^2)$ nell'equazione della circonferenza. In ogni figura i numeri sommano a $4$.
:::

I punti della parabola sono $(t, t^2)$. Se li sostituiamo nell'equazione di una circonferenza, otteniamo un polinomio di grado $4$ in $t$. Ha quattro radici, se contiamo le radici multiple e ammettiamo quelle complesse. Nell'ultima figura il polinomio è $t^4$.

Quasi tutte le curve non hanno una parametrizzazione così. Quindi prima definiamo un numero per ogni punto comune: è la dimensione di un piccolo anello. Sette regole lo calcolano. Dimostriamo poi che i numeri sommano a $de$, per ogni coppia di curve senza componenti comuni.

Il teorema limita il numero di punti singolari di una curva e ne conta i flessi. Una forma più precisa ci dice quali curve passano per tutti i punti comuni di altre due, e il teorema di Pascal sugli esagoni è un caso particolare. Alla fine definiamo il grado di una varietà proiettiva di qualsiasi dimensione e le estendiamo il conteggio.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare il numero di intersezione di due curve in un punto, con regole o con una base di monomi;
- enunciare e dimostrare il teorema di Bézout, e trovare tutti i punti comuni con un risultante;
- limitare i punti singolari e contare i flessi di una curva;
- decidere con il teorema di Noether quando una forma è $AF + BG$;
- trovare la dimensione e il grado di una varietà proiettiva dal suo polinomio di Hilbert;
- contare l'intersezione di una varietà con un'ipersuperficie con le molteplicità.

## Prerequisiti

Da questo libro ti servono il Nullstellensatz proiettivo (Capitolo 2), gli anelli locali dei punti e gli embedding di Segre e Veronese (Capitolo 3), la dimensione delle sezioni di ipersuperficie (Capitolo 4) e gli spazi tangenti (Capitolo 5). Ti servono anche le molteplicità, gli ordini e l'hessiana (Capitolo 6).

Dall'algebra ti servono il [[resultant|risultante]] e la forma normale di Smith, e da A7 gli [[local-ring|anelli locali]], gli [[artinian-ring|anelli artiniani]] e il [[hilbert-polynomial|polinomio di Hilbert]] di un modulo graduato (Capitolo 9).
