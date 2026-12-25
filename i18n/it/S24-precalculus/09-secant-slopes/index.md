---
title: "Quanto è ripida una curva? Pendenze delle rette secanti"
source: content/S24-precalculus/09-secant-slopes/index.md
source_hash: "0f4c8836"
translator: agent
reviewed_by: ""
---

Quanto è ripido il grafico di $y = 2^x$ nel punto $(0, 1)$? Una retta ha la stessa pendenza dappertutto, ma questa curva diventa più ripida andando verso destra. La retta da $(0, 1)$ a $(1, 2)$ ha pendenza 1, e la retta da $(-1, \frac12)$ a $(0, 1)$ ha pendenza $\frac12$. In $(0, 1)$ la curva dovrebbe essere più ripida della seconda retta e meno ripida della prima. Avvicina il secondo punto: la retta da $(0, 1)$ a $(0.1, 2^{0.1})$ ha pendenza $0.7177$, e la retta da $(-0.1, 2^{-0.1})$ a $(0, 1)$ ha pendenza $0.6697$. Con $h = \pm 0.001$ le due pendenze sono $0.6934$ e $0.6929$. C'è un numero in mezzo a tutti questi, e possiamo trovarlo senza calcolatrice?

::: figure fig:sec-opening {fig=s24-sec-opening width=0.85}
Il grafico di $y = 2^x$ vicino a $(0, 1)$, con le rette da $(0, 1)$ ai punti del grafico in $x = 1$ e in $x = -1$, di pendenze 1 e $\frac12$. La retta tratteggiata per $(0, 1)$ ha pendenza $0.693$. Si trova tra le altre due e tocca la curva in $(0, 1)$.
:::

La @fig:sec-opening mostra le due rette e una terza retta tra loro che tocca la curva. Una retta per due punti di una curva è una retta secante, e la sua pendenza è la variazione di altezza divisa per la variazione di $x$. La pendenza della curva in un punto è il numero a cui tendono le pendenze delle secanti quando il secondo punto si avvicina al primo. Il Capitolo 8 ha dato un significato esatto a questo «avvicinarsi» per le successioni, e qui lo usiamo con i passi $h = \frac1n$. La stessa idea dà la velocità di un'auto in un istante, la crescita di una popolazione in un dato momento e quanto è ripido ogni grafico della @sec:twelve-functions. Alla fine del capitolo ogni funzione avrà accanto una seconda funzione, la funzione pendenza, che indica quanto è ripida la prima in ogni punto.

::: note {for=teachers}
La @sec:sec-average-rate definisce il tasso medio di variazione di una funzione su un intervallo e lo interpreta come la pendenza di una retta secante. Il tasso ha unità di misura: metri al secondo per un'auto in movimento, abitanti all'anno per una città. La @sec:sec-shrinking fa diminuire il passo $h$, costruisce tabelle di pendenze delle secanti da entrambe le parti e definisce la pendenza di una curva in un punto con i limiti delle successioni della @sec:sequence-limits. Mostra anche che il grafico di $|x|$ non ha pendenza nel suo punto angoloso. La @sec:sec-powers trova le pendenze di $x^n$ con il teorema del binomio di S21, e quelle di $\frac1x$ e $\sqrt x$ con un coniugato. La @sec:sec-exp-sin trova la pendenza di $e^x$ in 0 dalle corde di S18 e la pendenza di $\sin x$ in 0 dal @thm:nfo-sinc. Le estende a ogni punto con le proprietà delle potenze e le formule di addizione. La @sec:sec-slope-function raccoglie le pendenze in funzioni pendenza, disegna una funzione pendenza a partire da un grafico e mostra che la pendenza è 0 in un massimo e in un minimo. Due errori comuni sono sostituire $h = 0$ in una pendenza della secante e ottenere $\frac00$, e fidarsi di una tabella calcolata da un solo lato. Altri due sono fare la media di due tassi invece di dividere la variazione totale per il tempo totale, e lavorare in gradi. Usiamo sempre la parola semplice «pendenza»: il nome formale arriva in N1, con i limiti delle funzioni. Un foglio di calcolo rende rapide le tabelle.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare il tasso medio di variazione di una funzione su un intervallo, indicarne le unità di misura e disegnare la retta secante la cui pendenza è quel tasso;
2. costruire una tabella di pendenze delle secanti da entrambe le parti di un punto e decidere dalla tabella e dall'algebra se lì la curva ha una pendenza;
3. dimostrare che la pendenza di $y = x^n$ in $x = a$ è $n a^{n-1}$, e trovare le pendenze di $\frac1x$, $\sqrt x$ e di somme di queste funzioni;
4. trovare le pendenze di $e^x$, $2^x$, $\sin x$ e $\cos x$ in ogni punto;
5. scrivere e disegnare la funzione pendenza di una funzione, e usare gli zeri della funzione pendenza per trovare massimi e minimi.

## Che cosa ti serve

Da S9 serve la [[average-speed|velocità media]]. Da S14 serve la [[slope-of-line|pendenza]] di una retta e l'[[point-slope-form|equazione della retta per un punto]]. Da S15 servono le [[laws-of-exponents|proprietà delle potenze]], la [[difference-of-squares|differenza di due quadrati]] con i [[conjugate-surd|radicali coniugati]], e la tangente a una parabola con la @prop:sys-tangent-slope. Da S16 serve la [[secant-line|secante]] di una circonferenza. Da S17 serve la [[absolute-value-function|funzione valore assoluto]]. Da S18 serve la [[natural-exponential|funzione esponenziale naturale]], le sue corde (@prop:enum-chord), la regola sull'ordine (@prop:rexp-order-real) e il [[natural-log|logaritmo naturale]]. Da S19 servono i [[radian|radianti]] e le [[addition-formulas|formule di addizione]]. Da S21 serve il [[binomial-theorem-school|teorema del binomio]]. Da questo libro servono la stima di $\frac{\sin x}{x}$ del @thm:nfo-sinc, le velocità della @sec:pmc-speed, e dalla @sec:sequence-limits il limite (@def:sql-limit), le regole (@thm:sql-rules), il teorema del confronto (@thm:sql-squeeze) e i limiti dentro le funzioni (@prop:sql-inside).
