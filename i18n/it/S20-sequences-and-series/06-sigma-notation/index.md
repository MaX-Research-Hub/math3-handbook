---
title: "Notazione di sommatoria"
source: content/S20-sequences-and-series/06-sigma-notation/index.md
source_hash: "529217f3"
translator: agent
reviewed_by: ""
---

Tom vuole scrivere la somma dei primi 20 numeri quadrati, $1 + 4 + 9 + 16 + \dots + 400$. Se scrive tutti i termini, la somma riempie due righe. Se ne scrive solo qualcuno e mette i puntini, il lettore deve indovinare la regola. I matematici scrivono questa somma in una sola riga breve, come $\sum_{k=1}^{20} k^2$. La riga stabilisce ogni termine, ed è esatta. Che cosa significano le sue parti e come si calcola con essa?

::: figure fig:sig-opening {fig=s20-sig-opening width=0.9}
I quadrati $1, 4, 9, \dots, 400$ come 20 barre. La barra in posizione $k$ ha altezza $k^2$. Il simbolo $\sum_{k=1}^{20} k^2$ dice in una riga: somma le altezze di tutte le 20 barre.
:::

Nella @fig:sig-opening ogni barra è un termine, e il simbolo $\sum$ li somma tutti. In questo capitolo impariamo a leggere e scrivere somme con questo simbolo. Contiamo i termini di una somma, cambiamo la lettera che conta e dimostriamo regole che permettono di calcolare una somma lunga a partire da poche somme brevi. Alla fine incontriamo somme in cui quasi tutti i termini si semplificano.

::: note {for=teachers}
La @sec:sig-symbol introduce il simbolo $\sum$ e l'indice di sommatoria, e fa esercitare nel passaggio da una somma con i puntini a una somma con il simbolo. La @sec:sig-counting conta i termini, definisce la somma vuota e mostra come spostare e invertire l'indice. La @sec:sig-rules dimostra le regole per una costante, un fattore, la somma di due somme e un intervallo spezzato, e avverte che una somma di prodotti non è un prodotto di somme. La @sec:sig-known raccoglie le somme dei Capitoli 3-5 nella nuova notazione e le combina con le regole. La @sec:sig-telescoping dimostra che una somma di differenze è telescopica e mostra che somma e differenza sono operazioni inverse. Gli errori tipici sono contare male i termini dopo uno spostamento e lasciare la lettera dell'indice fuori dalla somma. Chiedi agli studenti di scrivere i primi due termini e l'ultimo termine di ogni somma prima di calcolare.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. leggere una somma scritta con il simbolo $\sum$ e riscrivere così una somma con i puntini;
2. contare i termini di una somma e cambiarne l'indice di sommatoria con uno spostamento o un'inversione;
3. usare le regole per costanti, fattori, somme e intervalli spezzati per calcolare somme a partire da somme note;
4. riconoscere una somma telescopica e calcolarla semplificando i termini.

## Che cosa ti serve

Dal Capitolo 1 ti serve una [[number-sequence|successione]], i suoi [[sequence-term|termini]], la formula del [[nth-term|$n$-esimo termine]] e la [[difference-sequence|successione delle differenze]]. Dal Capitolo 2 ti serve una [[arithmetic-sequence|progressione aritmetica]] e il conteggio dei suoi termini nella @prop:ari-count. Dal Capitolo 3 ti serve la [[sum-of-first-terms|somma dei primi n termini]], la [[arithmetic-series|serie aritmetica]] e le formule della @prop:gau-first-n e della @prop:gau-odd. Da S18 ti serve la somma di potenze nella @prop:cmpd-sum.
