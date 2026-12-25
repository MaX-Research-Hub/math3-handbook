---
title: "Entrata, regola, uscita: le tabelle"
source: content/S8-patterns-rules-and-data/04-input-rule-output/index.md
source_hash: "988599f8"
translator: agent
reviewed_by: ""
---

Ben costruisce una macchina con una scatola di cartone. Lan scrive un numero su un cartoncino e lo infila a sinistra. Ben, lì dentro, fa qualcosa al numero, e a destra esce un cartoncino nuovo. Lan mette 3 ed esce 7. Mette 10 ed esce 21. La @fig:iro-opening mostra la macchina. «Che cosa fa la tua macchina?» chiede Lan. «Scopritelo», dice Ben.

::: figure fig:iro-opening {fig=s8-iro-opening width=1}
La macchina di cartone di Ben. Entra 3 ed esce 7; entra 10 ed esce 21. Qual è la regola nascosta dentro?
:::

Nel Capitolo 3 hai usato una regola con una lettera per trovare il passo 100. In questo capitolo guardi una regola come una macchina: un numero entra, la regola ci lavora sopra e un numero esce. Scrivi ciò che entra e ciò che esce in una tabella. Poi, da una tabella, scopri la regola nascosta, e fai funzionare una macchina al contrario.

## Obiettivi

In questo capitolo impari a:

- usare una macchina dei numeri con uno o due passi;
- compilare una tabella dei numeri che entrano ed escono;
- trovare la regola di una macchina dalla sua tabella, e verificarla;
- far funzionare una macchina al contrario, per trovare che cosa è entrato;
- usare le regole nel mondo reale, come prezzi e tariffe.

## Prima di cominciare

Sai calcolare una regola con una lettera, come $3n + 1$ (@sec:ltr-hundredth). Sai che la divisione annulla la moltiplicazione (@sec:divide-with-the-tables) e che l'addizione annulla la sottrazione (@sec:undo-to-check). Sai trovare il salto di un elenco (@sec:nxt-find-jump).

::: note {for=parents}
Una macchina dei numeri è un modo semplice di vedere una funzione: ogni numero che entra dà esattamente un numero che esce. La tabella delle entrate e delle uscite è lo strumento principale del capitolo, perché porta ai grafici del Capitolo 6 e alle funzioni dei libri successivi. Gli errori più comuni sono provare una regola su una sola coppia e annullare una macchina a due passi nell'ordine sbagliato. Come aiutare: giocate a «Indovina la mia regola» a tavola o in macchina, e chiedi al bambino di provare ogni ipotesi su tutte le coppie prima di dirla ad alta voce.
:::
