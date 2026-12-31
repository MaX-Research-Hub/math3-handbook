---
title: Morfismi e applicazioni razionali
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/index.md
source_hash: "380e1630"
translator: agent
reviewed_by: ""
---

Fissa una piccola lampada all'estremità sinistra di una circonferenza, e prendi come parete la retta verticale per il centro (@fig:mrat-opening). Ogni altro punto della circonferenza ha un'ombra sulla parete, e ogni punto della parete è l'ombra di un punto. Quindi la circonferenza e la retta hanno quasi gli stessi punti. Le formule in tutte e due le direzioni usano solo addizione, moltiplicazione e divisione. La circonferenza è una retta travestita? E qual è l'ombra della lampada?

::: figure fig:mrat-opening {fig=g7-mrat-opening width=0.62}
La circonferenza $x^2 + y^2 = 1$ e cinque rette per $P = (-1, 0)$. La retta di pendenza $t$ incontra la parete $x = 0$ all'altezza $t$, e incontra la circonferenza in un altro punto. Per $t = \tfrac12$ questo è $(\tfrac35, \tfrac45)$. La retta verticale per $P$ incontra la circonferenza solo in $P$.
:::

Per rispondere a queste domande servono applicazioni tra varietà. Il Capitolo 1 contiene applicazioni polinomiali tra varietà affini. Qui non bastano, perché l'ombra è data da un quoziente. Un quoziente ha zeri al denominatore, e su una varietà proiettiva un polinomio non costante non è nemmeno una funzione.

Questo capitolo definisce due tipi di applicazioni. Un morfismo ha un valore in ogni punto, ma la sua formula può cambiare da punto a punto. Un'applicazione razionale è data da una formula su un aperto denso, e può non avere valore in alcuni punti. Le varietà proiettive si distinguono in tutti e due i casi. L'immagine di una varietà proiettiva con un morfismo è sempre chiusa, e una funzione senza poli su una varietà proiettiva irriducibile è costante. Le applicazioni razionali riportano all'algebra: a meno di applicazioni razionali con inversa razionale, una varietà è la stessa cosa del suo campo delle funzioni razionali. Quindi «questa curva è una retta travestita?» diventa una domanda sui campi, e per alcune curve cubiche la risposta è no.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire dove un quoziente di polinomi è regolare, e trovare altre formule per la stessa funzione;
- dimostrare che un'applicazione tra varietà quasi-proiettive è un morfismo, e calcolare la sua inversa;
- usare l'embedding di Segre per prodotti di varietà proiettive, e l'embedding di Veronese per trasformare ipersuperfici in sezioni iperpiane;
- dimostrare che l'immagine di una varietà proiettiva è chiusa, e usare questo risultato per funzioni e per sistemi di equazioni;
- determinare il dominio di definizione di un'applicazione razionale, e tradurre le applicazioni razionali dominanti in estensioni di campi delle funzioni;
- dimostrare che una quadrica è razionale, e che $y^2 = x^3 - x$ non lo è.

## Prerequisiti

Da questo volume servono il Capitolo 1 (anelli delle coordinate, applicazioni polinomiali e i loro pullback, prodotti, aperti principali) e il Capitolo 2 (coordinate omogenee, i pezzi affini standard, il Nullstellensatz proiettivo, quadriche). Da A4 serve la fattorizzazione unica in un [[multivariate-polynomial-ring|anello di polinomi]] (Capitolo 5) e il [[field-of-fractions|campo delle frazioni]] di un dominio (Capitolo 3). Da A5 servono il [[transcendence-degree|grado di trascendenza]] e le [[purely-transcendental-extension|estensioni puramente trascendenti]] con il teorema di Lüroth (Capitolo 11), e il [[resultant|risultante]] (Capitolo 2). Da A7 serve la localizzazione di un anello (Capitolo 2). Da A1 serve il rango di una matrice.
