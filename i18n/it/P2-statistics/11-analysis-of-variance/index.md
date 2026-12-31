---
title: "L'analisi della varianza"
source: content/P2-statistics/11-analysis-of-variance/index.md
source_hash: "8d48d55d"
translator: agent
reviewed_by: ""
---

Lan prova quattro fertilizzanti su un campo di 20 appezzamenti. Ogni fertilizzante viene applicato a 5 appezzamenti scelti a caso, e Lan pesa il raccolto di ogni appezzamento in chilogrammi. La @fig:anova-opening mostra i suoi dati. Le quattro medie di gruppo sono diverse: 21, 25, 22 e 26 kg. Ma anche gli appezzamenti dentro un gruppo sono diversi, di qualche chilogrammo. Le differenze tra le medie sono più grandi di quelle che la variabilità interna ai gruppi produrrebbe per caso?

::: figure fig:anova-opening {fig=p2-anova-opening width=1}
I raccolti di Lan, in kg, per i fertilizzanti da A a D, con 5 appezzamenti ognuno. Le barre corte sono le medie di gruppo, e la linea tratteggiata è la media generale 23.5. Per l'appezzamento segnato del gruppo D, la deviazione $29 - 23.5 = 5.5$ si scompone nella parte $26 - 23.5 = 2.5$ tra i gruppi e nella parte $29 - 26 = 3$ interna al gruppo.
:::

Il Capitolo 6 ha confrontato due medie con un test $t$. Con quattro gruppi ci sono sei coppie, e sei test al livello 0.05 rifiutano un'ipotesi vera molto più spesso del 5% delle volte. L'analisi della varianza risponde alla domanda con un solo test. Scompone la variazione dei dati in una parte tra i gruppi e una parte interna ai gruppi, e confronta le due con la legge $F$ del Capitolo 2. La stessa decomposizione, con più parti, tratta anche due fattori insieme e disegni a blocchi.

Il capitolo costruisce dapprima il modello a una via, la decomposizione delle somme dei quadrati e il test $F$, con una dimostrazione che usa le proiezioni ortogonali. Calcola poi la media di ogni quadrato medio, e questo spiega la potenza del test. I contrasti e tre metodi di confronto multiplo indicano quali medie differiscono. Seguono i modelli a due vie e i blocchi, poi la verifica delle ipotesi, e infine l'analisi della varianza come regressione su colonne indicatrici.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere il modello a una via, scomporre la somma totale di quadrati nelle parti tra i gruppi ed entro i gruppi, e compilare una tabella ANOVA;
- dimostrare che la statistica $F$ ha legge $F(k - 1, N - k)$ sotto l'ipotesi nulla, e calcolare i quadrati medi sotto l'alternativa;
- stimare contrasti, e dare intervalli simultanei con i metodi di Bonferroni, Tukey e Scheffé;
- analizzare un modello a due vie bilanciato con interazione e un disegno a blocchi randomizzati;
- verificare le ipotesi con i residui, e vedere l'analisi della varianza come confronto di due modelli lineari annidati.

## Prerequisiti

Dal Capitolo 2 servono le leggi $F$ e $t$ (@def:sdist-f, @def:sdist-t) e le leggi delle proiezioni di vettori normali (@thm:sdist-projection-chi-squared, @cor:sdist-independent-projections). Dal Capitolo 5 servono gli intervalli di Bonferroni (@prop:cint-bonferroni) e l'intervallo per dati accoppiati (@prop:cint-paired). Dal Capitolo 6 servono i test, la potenza e il test $t$ per due campioni (@def:hyt-power-function, @prop:hyt-two-sample, @def:hyt-fwer). Dal Capitolo 10 serve il modello lineare e la sua teoria normale (@def:ols-linear-model, @def:ols-hat-matrix, @thm:ols-normal-inference). Da A1 serve la disuguaglianza di Cauchy-Schwarz (@thm:cauchy-schwarz). I valori $t_{k,\alpha}$ e $F_{m,n,\alpha}$ si trovano nelle tavole in fondo al volume (@sec:p2-tables).
