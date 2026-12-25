---
title: Note
source: content/F1-proofs/05-functions/notes.md
source_hash: "5dfc4dd6"
translator: agent
reviewed_by: ""
---

## Storia

La parola «funzione» viene da Gottfried Wilhelm Leibniz, che la usò a partire dal 1673 per grandezze legate a una curva, come le sue tangenti. Johann Bernoulli ed Eulero la trasformarono in un termine per le formule. Nel suo libro del 1748 sull'analisi, Eulero definì una funzione di una quantità variabile come un'espressione analitica costruita con la variabile e delle costanti. Una discussione sulla corda vibrante impose poi una visione più ampia. La forma di una corda pizzicata ha uno spigolo, e nessuna formula dell'epoca la descriveva. Joseph Fourier affermò nel 1822 che ciascuna di queste forme è una somma di seni e coseni, e così la vecchia distinzione tra «formula» e «curva» diventò poco chiara.

Nel 1837 Peter Gustav Lejeune Dirichlet espresse a parole l'idea moderna. Per lui $y$ è una funzione di $x$ quando a ogni valore di $x$ in un intervallo corrisponde un valore di $y$. Non importa se a darlo è una formula o un'altra regola. Il suo esempio di una funzione che ha un valore sui numeri razionali e un altro sui numeri irrazionali non ha un grafico che si possa disegnare. Israel Kleiner racconta questa storia in una breve rassegna [@kleiner1989]. All'inizio del Novecento, con la teoria degli insiemi, la regola divenne un insieme di coppie. L'insieme di coppie è la definizione nella maggior parte dei libri sugli insiemi di oggi [@halmos1960, Sezione 8].

I termini «iniettiva», «suriettiva» e «biiezione» sono più recenti. Vengono dal gruppo di matematici francesi che scriveva con lo pseudonimo Nicolas Bourbaki e compaiono nel volume di Bourbaki sulla teoria degli insiemi intorno al 1950. Prima di loro, i libri parlavano di funzioni «uno a uno» e di funzioni «su» un insieme, e queste parole sono ancora comuni. Anche la notazione $g \circ f$ per la composizione e $\operatorname{id}_A$ per l'identità si è imposta nel Novecento.

L'assioma della scelta, che costruisce un'inversa destra nell'@exr:fun-right-inverse-choice, fu enunciato da Ernst Zermelo nel 1904. Causò una lunga discussione, perché afferma l'esistenza di una funzione senza una regola che la descriva. Kurt Gödel nel 1938 e Paul Cohen nel 1963 dimostrarono che gli assiomi abituali degli insiemi non lo dimostrano né lo confutano.

## Dove porta questo capitolo

Le funzioni sono presenti in ogni capitolo successivo. Il Capitolo 6 tratta le relazioni, delle quali le funzioni sono un caso particolare, e costruisce funzioni su classi di insiemi, dove riemerge la domanda «la regola è ben definita?». Il Capitolo 7 definisce le successioni per ricorsione e dimostra che una regola ricorsiva determina esattamente una funzione. Il Capitolo 10 confronta insiemi infiniti mediante iniezioni e biiezioni. Dimostra che esistono biiezioni tra $\mathbb{N}$ e $\mathbb{Q}$, mentre non ne esistono tra $\mathbb{N}$ e $\mathbb{R}$. Nel volume di algebra lineare, le applicazioni lineari sono funzioni che rispettano l'addizione e la moltiplicazione per uno scalare, e le domande di questo capitolo diventano domande sul nucleo e sull'immagine. Nell'analisi, le funzioni continue e il teorema della funzione inversa estendono la @sec:inverse-functions alle funzioni di variabili reali.

## Altri libri

*How to Prove It* di Velleman tratta le funzioni nel Capitolo 5, con molti esercizi su immagini, controimmagini e inverse [@velleman2019]. Il *Book of Proof* di Hammack, gratuito, copre lo stesso materiale nel Capitolo 12, con sezioni brevi e molti disegni [@hammack2018]. *Naive Set Theory* di Halmos costruisce le funzioni a partire dagli assiomi degli insiemi in poche pagine, ed è la trattazione breve classica [@halmos1960]. Per Lean, i file Mathlib `Mathlib/Logic/Function/Basic.lean` e `Mathlib/Data/Set/Image.lean` contengono i lemmi della @sec:functions-in-lean [@mathlib2026]. I libri di problemi per le olimpiadi matematiche, come *The IMO Compendium* [@djukic2006], contengono molti problemi sulle equazioni funzionali come l'@exr:fun-imo-1987.
