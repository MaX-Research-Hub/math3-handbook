---
title: Le funzioni elementari
source: content/N1-calculus/16-elementary-functions/index.md
source_hash: "84d4cc9d"
translator: agent
reviewed_by: ""
---

A scuola $2^x$ si definisce prima per $x$ intero, poi per le frazioni, con le radici. Poi si estende «per continuità» a tutti gli $x$ reali, e nessuno spiega che cosa vuol dire. Il seno è il rapporto tra due lati di un triangolo rettangolo, e la sua derivata è il coseno «perché lo dice il disegno». Il numero $\pi$ è il rapporto tra la lunghezza di una circonferenza e la sua larghezza: una lunghezza che nessuno ha definito. I capitoli precedenti hanno usato $\pi = 3.14159\ldots$ con questo significato scolastico, solo negli esempi. Questo capitolo dà a $\pi$ la sua definizione nella @def:pi della @sec:elem-pi. Questo capitolo ricostruisce tutte queste funzioni da serie di potenze, e dimostra ciascuna delle proprietà che la scuola dà per scontate. La @fig:elem-exp-log mostra la prima coppia: la funzione esponenziale e la sua inversa, il logaritmo.

::: figure fig:elem-exp-log {fig=n1-exp-log width=0.8}
La funzione esponenziale e il logaritmo naturale. Ciascun grafico è l'immagine simmetrica dell'altro rispetto alla retta $y = x$ (tratteggiata). I punti $(0, 1)$ e $(1, e)$ sul grafico di $\exp$ corrispondono ai punti $(1, 0)$ e $(e, 1)$ sul grafico di $\ln$.
:::

La funzione esponenziale è la somma della serie $\sum x^n/n!$. Il prodotto di Cauchy del Capitolo 4 dà la regola $\exp(x + y) = \exp x \exp y$, e la derivazione termine a termine del Capitolo 15 dà $\exp' = \exp$. Il logaritmo è l'inversa di $\exp$, e coincide con l'integrale di $1/t$. Seguono le potenze reali $a^x = \exp(x \ln a)$, con tutte le proprietà delle potenze. Il seno e il coseno sono altre due serie di potenze. Dalle loro serie ricaviamo le derivate, l'identità $\sin^2 + \cos^2 = 1$, le formule di addizione, e il numero $\pi$, definito come il doppio del primo zero positivo del coseno (@def:pi). Seguono la tangente, l'arcotangente e le funzioni iperboliche, e il capitolo termina con le dimostrazioni che $e$ e $\pi$ sono irrazionali. Un programma Go calcola $\exp$, $\ln$ e $\sin$ con un errore di 2 unità nell'ultima cifra.

## Obiettivi

Dopo questo capitolo saprai:

- definire $\exp$, $\ln$, $a^x$, $\sin$, $\cos$, $\tan$, $\arctan$, $\sinh$ e $\cosh$, e dimostrare le loro derivate e le loro identità principali a partire dalle definizioni;
- dimostrare che $\pi$, come doppio del primo zero positivo del coseno, è un periodo di $\sin$ e $\cos$, e darne delle stime;
- confrontare la crescita di esponenziali, potenze e logaritmi, e calcolare limiti come $(1 + x/n)^n \to e^x$;
- calcolare $\exp$, $\ln$ e $\sin$ in virgola mobile con la riduzione dell'intervallo e una serie breve, con una stima dell'errore;
- dimostrare che $e$ e $\pi$ sono irrazionali.

## Prerequisiti

Ti servono le serie e la convergenza assoluta (@def:series-converges, @def:absolute-convergence) e il prodotto di Cauchy (@thm:cauchy-product) del Capitolo 4, e il teorema dei valori intermedi (@thm:intermediate-value) e la continuità delle funzioni inverse (@thm:continuous-inverse) del Capitolo 6. Dai Capitoli da 7 a 11 ti servono la derivata e le sue regole, con la regola della catena (@thm:chain-rule) e la derivata di una funzione inversa (@thm:inverse-derivative). Ti servono anche il legame tra segno della derivata e monotonia (@prop:derivative-sign-monotone), e il teorema fondamentale del calcolo (@thm:ftc-first, @thm:ftc-second). Dal Capitolo 15 ti serve la derivazione termine a termine delle serie di potenze (@thm:power-series-differentiable). Il numero $e$ è il limite di $(1 + 1/n)^n$ dal Capitolo 3 (@def:euler-number).
