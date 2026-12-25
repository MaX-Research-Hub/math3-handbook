---
title: "Le distribuzioni campionarie"
source: content/S22-statistics/08-sampling-distributions/index.md
source_hash: "3ad8d670"
translator: agent
reviewed_by: ""
---

In una scuola grande, il 40% degli studenti va a scuola a piedi. Trenta studenti di una classe non conoscono questo numero. Ognuno di loro chiede un campione casuale di 25 studenti della scuola e trova la proporzione di pendolari nel campione. La @fig:sdi-opening mostra i 30 risultati di una simulazione fatta da questa classe.

::: figure fig:sdi-opening {fig=s22-sdi-opening width=1}
Trenta proporzioni campionarie, ciascuna da un campione casuale di 25 studenti. La retta tratteggiata è la proporzione 0.4 dell'intera scuola.
:::

Solo sei dei trenta campioni danno esattamente 0.40. Gli altri danno numeri da 0.20 a 0.56. Nessuno studente ha sbagliato qualcosa: un campione casuale è il risultato del caso, quindi anche il numero che ne ricaviamo è il risultato del caso. Ma i risultati non sono qualunque. La maggior parte è compresa tra 0.28 e 0.48 e si addensa vicino al valore vero. Quanto può essere lontano dal valore vero il numero dato da un campione? In questo capitolo rispondiamo a questa domanda con la probabilità di S21. La risposta è la base dei Capitoli 9 e 10.

::: note {for=teachers}
La Sezione 1 distingue il parametro di una popolazione dalla statistica di un campione. La Sezione 2 fa vedere agli studenti la variazione campionaria in una simulazione con monete o un foglio di calcolo e definisce la distribuzione campionaria. La Sezione 3 dimostra che la varianza di una somma di variabili casuali indipendenti è la somma delle varianze e ottiene l'errore standard $\sqrt{p(1 - p)/n}$ di una proporzione campionaria. La Sezione 4 fa lo stesso per una media campionaria. La Sezione 5 enuncia il teorema del limite centrale senza dimostrazione e lo verifica con calcoli esatti. L'errore più comune è confondere la deviazione standard dei dati con l'errore standard di una statistica. Chiedi ogni volta: «la dispersione di che cosa?»
:::

## Obiettivi

Dopo questo capitolo saprai:

1. distinguere un parametro da una statistica e dire quali numeri di uno studio sono parametri e quali statistiche;
2. simulare la distribuzione campionaria di una proporzione campionaria, con monete o un foglio di calcolo, e descriverne il centro, la dispersione e la forma;
3. dimostrare che una proporzione campionaria ha valore atteso $p$ ed errore standard $\sqrt{p(1 - p)/n}$, e che una media campionaria ha valore atteso $\mu$ ed errore standard $\frac{\sigma}{\sqrt{n}}$;
4. usare la legge della radice quadrata per dire come cambia l'errore con la dimensione del campione;
5. usare la curva normale per trovare la probabilità che una proporzione campionaria o una media campionaria cada in un intervallo dato.

## Che cosa ti serve

Da S13 ti servono la [[population|popolazione]] e il [[sample-of-population|campione]], il [[random-sample|campione casuale]], la [[sampling-variation|variabilità campionaria]] e l'[[histogram|istogramma]]. Da S21 ti servono le variabili casuali, il [[expected-value|valore atteso]], la linearità del valore atteso, la varianza e la deviazione standard di una variabile casuale, gli eventi indipendenti e la distribuzione binomiale. Dal Capitolo 3 ti servono la media $\mu$ e la deviazione standard $\sigma$ di una lista, con il divisore $n$. Dal Capitolo 4 ti servono la curva normale e l'area $\Phi(z)$ a sinistra di $z$. In particolare, l'area tra $-1.96$ e 1.96 è 0.95.
