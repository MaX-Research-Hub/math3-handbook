---
title: Esercizi
source: content/S22-statistics/06-correlation/exercises.md
source_hash: "ddd50f3f"
translator: agent
reviewed_by: ""
---

::: exercise exr:crr-direction {level=1}
Di' se ti aspetti un'associazione positiva, negativa o nessuna, e se una retta è una buona forma. (a) L'età di un albero e il diametro del suo tronco. (b) Il prezzo di un biglietto dell'autobus e il numero dei passeggeri. (c) L'età di un adulto e il numero civico della sua casa. (d) L'età di una persona da 1 a 80 anni e la distanza che la persona può percorrere correndo in 10 minuti.
:::

::: exercise exr:crr-four {level=1}
Calcola il coefficiente di correlazione delle quattro coppie $(1, 2)$, $(2, 1)$, $(3, 4)$, $(4, 3)$ con i punteggi z.
:::

::: exercise exr:crr-five {level=1}
Cinque coppie inventate sono $(2, 9)$, $(4, 7)$, $(6, 8)$, $(8, 4)$, $(10, 2)$. Calcola $r$ due volte: con gli scarti, e con la seconda formula della @prop:crr-formula.
:::

::: exercise exr:crr-match {level=1}
Quattro grafici a dispersione hanno correlazioni $-0.9$, 0, 0.3 e 0.99. Abbina ogni valore a una descrizione. (a) Una nuvola tonda senza direzione. (b) Punti quasi su una retta crescente. (c) Una striscia stretta che scende da sinistra a destra. (d) Una striscia larga che sale un po'.
:::

::: exercise exr:crr-units {level=1}
Per gli adulti di una città, l'altezza in centimetri e l'apertura delle braccia in centimetri hanno $r = 0.8$ (un numero inventato). Calcola $r$ in ogni caso. (a) Le altezze sono in metri e le aperture delle braccia in millimetri. (b) Ogni apertura delle braccia è sostituita da 200 cm meno l'apertura delle braccia. (c) L'apertura delle braccia è in orizzontale e l'altezza in verticale.
:::

::: exercise exr:crr-true {level=1}
Vero o falso? Spiega perché. (a) Se $r = 0$, non c'è nessuna relazione tra $x$ e $y$. (b) Se ogni valore di $y$ viene raddoppiato, $r$ raddoppia. (c) Una correlazione di $-0.8$ è più forte di una correlazione di 0.6. (d) Se $r = 1$, allora $y_i = x_i$ per ogni $i$.
:::

::: exercise exr:crr-two-points {level=2}
Dimostra: due coppie $(x_1, y_1)$ e $(x_2, y_2)$ con $x_1 \ne x_2$ e $y_1 \ne y_2$ hanno $r = 1$ oppure $r = -1$. Quando è 1?
:::

::: exercise exr:crr-differences {level=2}
Nell'@ex:crr-study, elenca le differenze $z_{y,i} - z_{x,i}$ dei punteggi z. Verifica che la media dei loro quadrati sia $2(1 - r)$, come dice la dimostrazione del @thm:crr-range.
:::

::: exercise exr:crr-spoil {level=2}
I quattro punti $(1, 1)$, $(2, 2)$, $(3, 3)$, $(4, 4)$ stanno su una retta, quindi $r = 1$. Aggiungi il punto $(5, 0)$. Calcola il nuovo $r$. Che cosa ci dice questo su un singolo punto?
:::

::: exercise exr:crr-deviations {level=2}
Dimostra che $\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^{n} (x_i - \bar{x}) \, y_i$. Usa questo risultato per dare una terza formula per $r$.
:::

::: exercise exr:crr-symmetric {level=2}
Supponiamo che i punti di un grafico a dispersione siano simmetrici rispetto alla retta verticale $x = \bar{x}$: per ogni punto $(\bar{x} + d, y)$ c'è un punto $(\bar{x} - d, y)$ con la stessa $y$. Dimostra che $r = 0$. Quale esempio della @sec:crr-limits ha questa proprietà?
:::

::: exercise exr:crr-classes {level=2}
Tre classi hanno ore di lettura medie 2, 4 e 6 e punteggi medi 55, 60 e 68 (numeri inventati). Calcola la correlazione delle tre coppie di medie. Da questa puoi dire quanto è forte la correlazione per gli alunni?
:::

::: exercise exr:crr-range {level=2}
Usa una calcolatrice. Prendi solo i sei giorni della @fig:crr-opening con 29 gradi o più: $(29, 135)$, $(30, 160)$, $(31, 150)$, $(32, 172)$, $(33, 165)$, $(35, 190)$. Calcola $r$ e confrontalo con $r = 0.966$ per tutti i 12 giorni. Perché è più piccolo?
:::

::: exercise exr:crr-confound {level=2}
Per ogni correlazione inventata, indica una variabile confondente e spiega come potrebbe causare la correlazione. (a) Tra le città di un paese, il numero di chiese e il numero di reati. (b) Tra i bambini, la dimensione delle mani e il punteggio in un dettato. (c) Tra i giorni di un anno, le vendite di ombrelli e il numero di incidenti stradali.
:::

::: exercise exr:crr-mean-point {level=3}
Aggiungi una nuova coppia nel punto delle medie $(\bar{x}, \bar{y})$ a una lista di $n$ coppie. Dimostra che $r$ non cambia. Verificalo con l'@ex:crr-study.
:::

::: exercise exr:crr-sum-list {level=3}
Due liste $x$ e $y$ hanno la stessa deviazione standard $\sigma > 0$ e correlazione $r > -1$. Sia $s_i = x_i + y_i$. Dimostra che la correlazione delle coppie $(x_i, s_i)$ è $\sqrt{\frac{1 + r}{2}}$.
:::

::: exercise exr:crr-cauchy {level=3}
Siano $a_1, \dots, a_n$ e $b_1, \dots, b_n$ liste con media 0, non tutte uguali a 0. Usa il @thm:crr-range per dimostrare che
$$ \left( \sum_{i=1}^{n} a_i b_i \right)^2 \le \sum_{i=1}^{n} a_i^2 \cdot \sum_{i=1}^{n} b_i^2 . $$
:::

::: exercise exr:crr-zero-cases {level=3}
Trova cinque coppie con $r = 0$ i cui punti stanno tutti su una curva diversa da una retta orizzontale, e che non sono simmetriche rispetto a una retta verticale.
:::

::: exercise exr:crr-robinson {level=4 source=robinson1950}
Nei dati del censimento dell'@ex:crr-robinson, Robinson trovò anche la correlazione tra essere nero e non saper leggere. Era 0.203 per le persone, 0.773 per i 48 stati e 0.946 per le 9 divisioni del censimento [@robinson1950]. Spiega perché la correlazione cresce quando i gruppi diventano più grandi. Usa l'idea che una media nasconde la dispersione interna al suo gruppo.
:::

::: exercise exr:crr-quartet {level=4 source=anscombe1973}
Nello spirito di Anscombe [@anscombe1973], costruisci due liste di cinque coppie con le stesse medie, le stesse deviazioni standard e lo stesso $r$. I loro grafici devono essere diversi: uno è una nuvola attorno a una retta, l'altro segue una curva oppure ha un punto lontano. Verifica tutti i numeri.
:::

## Parliamone

1. Spiega a un amico perché la correlazione tra giorni caldi e bibite fredde non cambia quando il negozio conta le bibite a centinaia. Usa i punteggi z, non le formule.
2. Un giornale scrive: «I bambini che fanno colazione vanno meglio a scuola, quindi le scuole dovrebbero servire la colazione.» Quali spiegazioni della @sec:crr-cause potrebbero spiegare i dati? Quale studio chiarirebbe la questione?
3. Perché Anscombe ha intitolato il suo articolo «Graphs in statistical analysis» e non «Correlation»? Discuti che cosa può mostrare un grafico che un solo numero non può mostrare.
4. Progetto. Trova dati reali a coppie, per esempio le altezze e le aperture delle braccia della tua classe, oppure due variabili di un insieme di dati del libro gratuito OpenIntro [@diez2019]. Disegna il grafico a dispersione, calcola $r$ e cerca punti influenti. Scrivi che cosa ci dice $r$ e che cosa non ci dice.
