---
title: Funzioni continue su intervalli
source: content/N1-calculus/06-intervals/index.md
source_hash: "ff30096d"
translator: agent
reviewed_by: ""
---

A scuola si trova una radice di un'equazione cercando un cambio di segno. Il polinomio $x^3 - x - 1$ vale $-1$ in $x = 1$ e $5$ in $x = 2$, quindi «il grafico deve attraversare l'asse» da qualche parte tra 1 e 2. Allo stesso modo una funzione continua su un intervallo chiuso «ha un valore massimo», e il metodo imparato a scuola lo trova ponendo uguale a zero una derivata. La @fig:int-ivt mostra la prima immagine: un grafico che parte sotto una retta orizzontale e finisce sopra, e che lungo il percorso attraversa la retta.

::: figure fig:int-ivt {fig=n1-ivt width=0.8}
Una funzione continua su $[a, b]$ con $f(a) < y < f(b)$. Il grafico attraversa la retta orizzontale di quota $y$ nei tre punti $c_1$, $c_2$ e $c_3$. Il teorema dei valori intermedi garantisce che ce n'è almeno uno; non dice quanti sono né dove si trovano.
:::

Il Capitolo 5 ha reso preciso il concetto di «continuo» un punto alla volta. Questo capitolo dimostra le conseguenze della continuità su un intervallo intero, e ogni dimostrazione usa la completezza di $\mathbb{R}$ del Capitolo 1. Il teorema dei valori intermedi viene per primo, con una dimostrazione per bisezione che è anche un algoritmo. Da qui si ottengono le radici dei polinomi di grado dispari e i punti fissi. Segue il teorema di Weierstrass, con una dimostrazione basata sul teorema di Bolzano-Weierstrass del Capitolo 3. Poi viene la continuità uniforme, che richiede un unico $\delta$ valido per tutti i punti insieme. Il capitolo si conclude con l'inversa di una funzione continua strettamente crescente, che è a sua volta continua; ciò dà la continuità delle radici $n$-esime e, nel Capitolo 16, la continuità del logaritmo.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che un'equazione ha una radice in un dato intervallo, e trovare la radice con una data precisione per bisezione, con una stima dimostrata dell'errore e del numero di passi;
- dimostrare che ogni polinomio di grado dispari ha una radice reale, e che ogni applicazione continua di $[a, b]$ in sé ha un punto fisso;
- enunciare il teorema di Weierstrass, e mostrare con esempi che ciascuna delle sue ipotesi è necessaria;
- decidere se una funzione è uniformemente continua, con un $\delta$ che funzioni per tutti i punti oppure con due successioni che mostrano che un tale $\delta$ non esiste;
- dimostrare che una funzione continua iniettiva su un intervallo è strettamente monotona, e che la sua inversa è continua.

## Prerequisiti

Ti servono la continuità in un punto (la @def:continuous-at), la sua forma con le successioni (il @cor:cont-sequential) e il fatto che una funzione continua conserva il segno vicino a un punto (la @prop:cont-sign), tutti del Capitolo 5. Dal Capitolo 1 ti servono gli intervalli (la @def:reals-interval), la proprietà degli intervalli incapsulati (la @prop:reals-nested-intervals), l'estremo superiore (la @def:reals-supremum) e la sua proprietà di approssimazione (la @prop:reals-sup-approx). Dai Capitoli 2 e 3 ti servono i limiti di successione (la @def:sequence-limit), il fatto che i limiti conservano le disuguaglianze deboli (la @prop:limit-preserves-le) e il teorema di Bolzano-Weierstrass (il @thm:bolzano-weierstrass). Le funzioni iniettive e le funzioni inverse sono quelle del Capitolo 5 di F1. Le funzioni $\exp$, $\ln$ e $\sin$ compaiono solo negli esempi e negli esercizi; il Capitolo 16 le definisce.
