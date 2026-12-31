---
title: "Dati e statistica descrittiva"
source: content/P2-statistics/01-descriptive-statistics/index.md
source_hash: "880ebd7f"
translator: agent
reviewed_by: ""
---

Dieci pazienti hanno dormito con ognuno di due farmaci in notti diverse, e una tabella riporta le ore di sonno in più che ogni farmaco ha portato. Le differenze tra i due farmaci, in ore, sono 1.2, 2.4, 1.3, 1.3, 0.0, 1.0, 1.8, 0.8, 4.6 e 1.4. La @fig:desc-opening le mostra. Nove differenze stanno tra 0 e 2.4 ore, e una è ben lontana a 4.6 ore. La media è 1.58 ore e la mediana è 1.3 ore. Quale numero descrive meglio i dati, e che cosa dicono i dieci numeri sul prossimo paziente?

::: figure fig:desc-opening {fig=p2-desc-opening width=1}
Le dieci differenze dei dati sul sonno come punti su una retta, con la media 1.58 e la mediana 1.3 segnate. Sotto i punti c'è il diagramma a scatola: la scatola va dal quartile inferiore 1.0 al quartile superiore 1.8, e il valore 4.6 sta oltre la barriera superiore 3.0.
:::

Il corso scolastico S22 ha risposto alla prima domanda con delle sintesi: la media, la mediana, la deviazione standard e i quartili. Questo capitolo mantiene queste sintesi e aggiunge un modello. Consideriamo i dati come i valori di variabili aleatorie indipendenti con una funzione di ripartizione incognita $F$. Allora ogni sintesi è una variabile aleatoria, e possiamo chiederci come si comporta quando il campione cresce. La risposta è buona. La funzione di ripartizione empirica dei dati converge uniformemente a $F$ con probabilità 1, e una banda di ampiezza nota contiene $F$ con una probabilità scelta.

## Obiettivi

Dopo questo capitolo potrai:

- descrivere i dati come un campione i.i.d. da una funzione di ripartizione incognita, e dire che cosa il modello suppone;
- calcolare la media, la mediana, la media troncata, la varianza campionaria, la deviazione assoluta mediana e lo scarto interquartile, e dire quali di queste sintesi resistono a un valore anomalo;
- dimostrare che la media minimizza la somma degli scarti quadratici e che una mediana minimizza la somma degli scarti assoluti;
- calcolare la varianza in un solo passaggio con il metodo di Welford, e spiegare perché la formula dei manuali perde cifre;
- trovare la distribuzione di una statistica d'ordine, e calcolare quantili campionari con due convenzioni;
- dimostrare che la funzione di ripartizione empirica è non distorta e converge quasi certamente in ogni punto, e dimostrare il teorema di Glivenko-Cantelli;
- tracciare una banda di confidenza per $F$ dalla disuguaglianza di Dvoretzky, Kiefer e Wolfowitz;
- costruire un istogramma e una stima a nucleo, e spiegare come l'ampiezza delle classi o l'ampiezza di banda scambia distorsione con varianza;
- leggere un grafico quantile-quantile normale, e calcolare la covarianza campionaria e la correlazione di dati con due variabili.

## Prerequisiti

Da P1 ti servono le funzioni di ripartizione e le funzioni quantile (@def:quantile-function, @thm:quantile-transform), e le variabili aleatorie indipendenti (@def:independent-random-variables). Ti servono anche il valore atteso e la varianza (@thm:linearity-expectation, @thm:variance-of-sum), la covarianza e la correlazione (@def:covariance, @def:correlation), la legge binomiale (@def:binomial), e la legge forte dei grandi numeri (@thm:strong-law, @cor:lln-frequency). Da S13 e S22 ti servono le sintesi scolastiche: i quartili, il diagramma a scatola, l'istogramma e il grafico dei percentili normali. Da N1 ti servono gli integrali e lo sviluppo di Taylor di una funzione liscia.
