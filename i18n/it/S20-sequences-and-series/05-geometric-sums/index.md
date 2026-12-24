---
title: "Somme di progressioni geometriche: risparmi e prestiti"
source: content/S20-sequences-and-series/05-geometric-sums/index.md
source_hash: "f5c7e869"
translator: agent
reviewed_by: ""
---

Sara versa 100 in un piano di risparmio alla fine di ogni mese per 10 anni. Il piano rende lo 0.4% al mese e accredita gli interessi alla fine di ogni mese. In tutto versa $120 \cdot 100 = 12\,000$. Quanto contiene il piano dopo l'ultimo versamento? È 12 000 e un po' di interessi, o di più?

::: figure fig:gsm-opening {fig=s20-gsm-opening width=0.9}
La retta rappresenta il denaro versato, 100 al mese. La curva rappresenta l'importo nel piano. La distanza tra le due è l'interesse, che cresce sempre più velocemente ogni anno.
:::

La @fig:gsm-opening mostra la risposta: dopo 10 anni il piano contiene circa 15 363, di cui 3363 sono interessi. Il primo versamento è cresciuto per 119 mesi, il secondo per 118 mesi e l'ultimo non è cresciuto affatto. Quindi l'importo è una somma di 120 termini di una progressione geometrica. In questo capitolo sommiamo progressioni geometriche di qualsiasi lunghezza e con qualsiasi ragione. Poi usiamo le somme per risparmiare per un obiettivo, per calcolare il costo di un prestito, per scrivere un piano di ammortamento e per confrontare offerte.

::: note {for=teachers}
S18, Capitolo 5, ha dimostrato la somma $1 + m + \dots + m^{n-1}$ e l'ha usata per un piano di risparmio annuale e un prestito annuale (@prop:cmpd-sum, @prop:cmpd-savings, @prop:cmpd-loan). Questo capitolo si basa su quei risultati e non li ripete. La @sec:gsm-formula somma una progressione geometrica con qualsiasi primo termine e qualsiasi ragione, partendo da un antico esempio del papiro di Rhind. La @sec:gsm-factor trasforma la somma nella regola di scomposizione $x^n - 1 = (x - 1)(x^{n-1} + \dots + 1)$ e usa ragioni negative. La @sec:gsm-savings definisce una rendita e ne calcola il valore, anche con versamenti crescenti. La @sec:gsm-loans definisce il valore attuale, calcola la rata di un prestito e costruisce un piano di ammortamento. La @sec:gsm-how-long calcola il numero di versamenti con i logaritmi e confronta le offerte. Due errori sono comuni: contare male i termini e usare per un mese il tasso annuo. Chiedi agli studenti di scrivere il primo termine, l'ultimo termine e il tasso per un periodo prima di usare una formula.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare la somma dei primi $n$ termini di una progressione geometrica, per qualsiasi ragione;
2. scomporre $x^n - 1$ e $x^n - y^n$ e usare i fattori per dimostrare che alcuni numeri non sono primi;
3. calcolare il valore di una rendita, con versamenti alla fine o all'inizio di ogni periodo e con versamenti crescenti;
4. calcolare il valore attuale di un versamento e di una rendita, la rata di un prestito e le righe di un piano di ammortamento;
5. calcolare il numero di versamenti necessari per raggiungere un obiettivo o estinguere un debito e confrontare offerte in base al loro valore attuale.

## Che cosa ti serve

Dal Capitolo 3 ti servono la [[sum-of-first-terms|somma dei primi n termini]] $S_n$ di una [[number-sequence|successione]] e la [[arithmetic-series|serie aritmetica]]. Dal Capitolo 4 ti servono le [[geometric-sequence|progressioni geometriche]], con il primo termine $a$ e la loro [[common-ratio|ragione]] $r$, e la formula $a_n = ar^{n-1}$ per i termini. Da S18 ti serve l'[[compound-interest|interesse composto]] con un [[compounding-period|periodo di capitalizzazione]] e un [[growth-factor|fattore di crescita]] (Capitolo 5), e il [[logarithm|logaritmo]] per risolvere un'[[exponential-equation|equazione esponenziale]] (Capitoli 7 e 9).
