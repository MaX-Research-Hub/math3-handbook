---
title: "Regioni del piano: le disequazioni di primo grado"
source: content/S14-linear-functions/11-half-planes/index.md
source_hash: "bd50efc1"
translator: agent
reviewed_by: ""
---

Un club scolastico può spendere al massimo 20. Una penna costa 2 e un quaderno costa 5. Il club compra $x$ penne e $y$ quaderni, quindi spende $2x + 5y$, e deve valere $2x + 5y \leq 20$. Cinque penne e due quaderni costano esattamente 20, quindi vanno bene. Tre penne e tre quaderni costano 21, quindi non vanno bene. Nel Capitolo 10 ogni tariffa era una retta. Qui una disequazione determina un'intera regione, come mostra la @fig:hpl-opening.

::: figure fig:hpl-opening {fig=s14-hpl-opening width=0.6}
Le coppie di penne $x$ e quaderni $y$ che costano al massimo 20. La retta $2x + 5y = 20$ passa per $(10, 0)$ e $(0, 4)$. Le 29 coppie di numeri interi che il club può comprare sono i punti nel triangolo ombreggiato sotto la retta, inclusi i punti sulla retta e sugli assi.
:::

Tutte le coppie che vanno bene stanno da una parte della retta $2x + 5y = 20$. In questo capitolo dimostriamo che le soluzioni di una disequazione di primo grado in due incognite sono sempre i punti che stanno da una parte di una retta. Poi combiniamo più disequazioni e usiamo le regioni per trovare la scelta migliore in una situazione concreta.

::: note {for=teachers}
Il capitolo definisce il semipiano e la sua retta di confine, e dimostra che le soluzioni di $y > mx + b$ sono i punti sopra la retta $y = mx + b$. La seconda sezione porta ogni disequazione $px + qy < r$ a questa forma, usando la regola di S11 secondo cui dividere per un numero negativo inverte la disequazione, e giustifica il punto di prova. La terza sezione prende in esame più disequazioni contemporaneamente: la regione è la parte comune dei semipiani, i suoi vertici soddisfano sistemi di due equazioni, e contiene il punto medio tra due suoi punti qualsiasi. L'ultima sezione trova la scelta migliore in una situazione concreta, in un vertice della regione. Gli errori tipici sono: una retta di confine continua per una disequazione stretta, un punto di prova sulla retta di confine, un verso che non viene invertito, e un vertice che non è un punto a coordinate intere.
:::

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un punto è soluzione di una disequazione di primo grado in due incognite;
- disegnare il semipiano di una disequazione di primo grado, con la retta di confine continua o tratteggiata;
- usare un punto di prova per scegliere il lato della retta di confine;
- disegnare la regione di due o più disequazioni e determinarne i vertici;
- scrivere disequazioni a partire da una situazione concreta e trovare la scelta migliore in un vertice della regione.

## Prima di cominciare

Da S11 sai che cos'è una [[inequality|disequazione]] con il suo [[solution-set|insieme delle soluzioni]], e sai risolvere una [[linear-inequality|disequazione di primo grado]], con la regola che moltiplicare o dividere per un numero negativo inverte la disequazione. Da S10 conosci il [[coordinate-plane|piano cartesiano]]. Dal Capitolo 3 ti servono la [[slope-intercept-form|forma esplicita]] e il grafico di un'[[linear-equation-in-two-variables|equazione lineare in due incognite]]. Dai Capitoli da 6 a 8 sai risolvere un [[system-of-equations|sistema di due equazioni]].
