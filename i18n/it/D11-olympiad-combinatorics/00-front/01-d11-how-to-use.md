---
title: Come usare questo libro
source: content/D11-olympiad-combinatorics/00-front/01-d11-how-to-use.md
source_hash: "1e470d4b"
translator: agent
reviewed_by: ""
---

Cinque numeri si trovano ai vertici di un pentagono e la loro somma è positiva. Finché un numero $y$ è negativo, puoi sostituirlo con $-y$ e sommare $y$ a ciascuno dei suoi due vicini. Il processo si ferma per forza? È il Problema 3 delle Olimpiadi Internazionali di Matematica del 1986. Nessuna formula di D1 dà la risposta, e nessun teorema di D1 lo ha come caso particolare. Serve un'idea: una quantità che diminuisce a ogni mossa e che non può diminuire all'infinito. Questo libro insegna le idee che risolvono la maggior parte dei problemi di questo tipo, e ti propone diverse centinaia di problemi su cui esercitarti. La @fig:d11-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:d11-chapter-graph {fig=d11-front-chapter-graph width=0.95}
I dodici capitoli di questo libro in quattro parti. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Tutte le parti partono dalla Parte I. La Parte III usa anche il principio dei cassetti e i doppi conteggi della Parte II. Per la Parte IV basta la Parte I.
:::

## Perché leggerlo

D1 insegna gli strumenti della matematica discreta: calcolo combinatorio, principio dei cassetti, ricorrenze, grafi e colorazioni. In D1 un capitolo insegna uno strumento e gli esercizi usano quello strumento. In una gara, o nella ricerca, un problema non dice quale strumento serve. Devi trovare lo strumento, e spesso devi prima trovare una domanda a cui lo strumento possa rispondere. Questo libro riguarda proprio quel passaggio. Ogni capitolo insegna un metodo, come un invariante, un oggetto estremale o una colorazione di una scacchiera, e lo mostra all'opera su problemi delle Olimpiadi di tutto il mondo.

Alla fine del libro saprai:

- affrontare un problema nuovo: provare i casi piccoli, costruire una tabella, congetturare una risposta e dimostrarla;
- trovare un invariante che mostra che una posizione non è raggiungibile, e un monovariante che mostra che un processo si ferma;
- scegliere un oggetto estremale e ragionare a partire da quello, e usare la discesa infinita;
- scegliere i cassetti giusti per il principio dei cassetti e i due modi di contare in un doppio conteggio;
- dimostrare un'identità per biiezione o per involuzione;
- colorare una scacchiera in modo da dimostrare che una tassellazione o una successione di mosse è impossibile;
- tradurre un problema in un grafo e usare gradi, cammini, accoppiamenti e ragionamenti di Ramsey;
- ragionare con inviluppi convessi, rette che ruotano, punti a coordinate intere e triangolazioni;
- dimostrare che una risposta è la migliore, con una stima e un esempio che la raggiunge;
- risolvere giochi imparziali con il teorema di Sprague-Grundy, e usare le strategie di accoppiamento e il furto della strategia.

## A chi è destinato questo libro

Il libro è per due tipi di lettore. Il primo è uno studente del primo anno universitario che ha finito D1 Matematica discreta e vuole risolvere problemi, non solo seguire dimostrazioni. Il secondo è uno studente delle superiori molto motivato, che si prepara alle Olimpiadi nazionali o alle Olimpiadi Internazionali di Matematica. Il secondo lettore non ha bisogno di matematica universitaria: F1 Dimostrazioni e D1 usano solo l'algebra della scuola, e la sezione «Percorsi di lettura» qui sotto indica i capitoli di F1 e D1 che questo libro utilizza.

Il libro è scritto per chi studia da autodidatta ma anche per chi lavora con amici, in un club, in un gruppo di studio o in uno stage. I problemi si imparano meglio in gruppo. Una persona trova una prima idea, un'altra trova l'errore, e una terza lo corregge. Ogni capitolo finisce con problemi da discutere, e le soluzioni sono scritte in modo che tu possa spiegarle a un'altra persona.

Ti servono F1 e le parti di D1 indicate nei percorsi di lettura. Fai prima il test della @sec:d11-are-you-ready. Servono circa 45 minuti. Ogni risposta indica la sezione di F1 o D1 che insegna l'abilità, così una risposta sbagliata ti dice cosa leggere prima di iniziare.

## Come è strutturato un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di F1 e D1 che il capitolo utilizza.
4. Le sezioni. Una sezione inizia con un problema svolto. Poi presenta il metodo, lo enuncia come teorema dove possibile, e propone altri problemi in ordine crescente di difficoltà. La soluzione di un problema svolto mostra prima la ricerca: che cosa abbiamo provato, perché non ha funzionato e da dove è venuta l'idea. Poi dà la dimostrazione, completa e scritta come la scriveresti in gara.
5. Algoritmi. Alcune sezioni danno un programma nel linguaggio Go, che calcola casi piccoli, verifica un'ipotesi o gioca una partita. I programmi si trovano nella cartella `examples/D11` del sorgente del libro, con test che li verificano.
6. Riquadri con il titolo «In Lean». Alcuni teoremi del libro sono dimostrati anche in Lean, un programma che verifica ogni passaggio di una dimostrazione. Puoi saltare questi riquadri. Il Capitolo 12 di F1 insegna come leggerli.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee e dei problemi, e dove portano i metodi nella matematica successiva.
9. Un riassunto.
10. Esercizi su una scala di quattro livelli. Una stella (★): si applica direttamente un metodo. Due stelle (★★) richiedono una scelta di metodo. Tre stelle (★★★) richiedono un'idea, e molti sono problemi olimpici nazionali. Quattro stelle (★★★★) sono problemi difficili, per la maggior parte presi dalle Olimpiadi Internazionali di Matematica o dagli articoli in cui un metodo è nato, e ognuno indica la sua fonte. Ogni esercizio ha un suggerimento o una soluzione alla fine del capitolo.

## Come lavorare su un problema

Non leggere una soluzione prima di aver lavorato sul problema. Un buon piano per un problema di due o tre stelle è questo.

1. Lavoraci per almeno 20 minuti. Prova casi piccoli, disegna una figura, scrivi quello che trovi, anche quando non porta da nessuna parte.
2. Se studi con amici, confrontate quello che ciascuno ha provato prima di leggere qualsiasi cosa. Due tentativi falliti, messi insieme, ne contengono spesso uno che funziona.
3. Leggi il suggerimento, se c'è, e lavora per altri 20 minuti.
4. Leggi la soluzione. Poi chiudi il libro e scrivi la soluzione con parole tue.
5. Chiediti qual è stata l'idea e dove potrebbe funzionare anche altrove. Le note di ogni capitolo aiutano con questa domanda.

Un problema che risolvi dopo un'ora ti insegna più di dieci problemi le cui soluzioni leggi.

## Problemi e loro fonti

La maggior parte dei problemi di questo libro viene da gare. Un problema di gara indica la gara, l'anno e il numero del problema, ad esempio «IMO 1986, Problema 3», e la bibliografia dà un riferimento dove l'enunciato originale è pubblicato. A volte cambiamo la formulazione di un enunciato, ma mai la sua matematica. Tutte le soluzioni in questo libro sono nostre. Un problema senza fonte è un problema di questo libro, oppure un esercizio standard senza una fonte nota.

## Notazione

Il libro usa la notazione di F1 e D1. L'insieme $\{1, 2, \dots, n\}$ è $[n]$, e $\binom{n}{k}$ è un coefficiente binomiale. Un grafo ha l'insieme dei vertici $V$ e l'insieme degli archi $E$, e $\deg(v)$ è il grado del vertice $v$. Un riferimento come «D1, Sezione 4.2» indica una sezione di D1. Il Capitolo 12 introduce la notazione dei giochi: la nim-somma $a \oplus b$, il minimo escluso $\operatorname{mex}$, e il valore di Grundy $\mathcal{G}(x)$ di una posizione $x$.

## Le quattro parti

La Parte I, Capitoli 1-4, insegna i modi di pensare: come affrontare un problema, invarianti, monovarianti e il principio dell'estremo. La Parte II, Capitoli 5-7, riguarda i ragionamenti di conteggio: il principio dei cassetti in tutta la sua forza, il doppio conteggio con matrici di incidenza, e le biiezioni. La Parte III, Capitoli 8-10, applica queste idee a tre tipi di struttura: scacchiere e loro colorazioni, grafi, e insiemi finiti di punti nel piano. La Parte IV, Capitoli 11 e 12, riguarda la costruzione e il gioco: costruzioni che mostrano che una stima è ottimale, e giochi, con il teorema di Sprague-Grundy come risultato principale del libro.

## Percorsi di lettura

- Uno studente delle superiori molto motivato. Leggi i Capitoli 1-3 di F1 (logica e dimostrazione), 7 (induzione), 8 e 9 (interi e congruenze) e 10 (insiemi finiti e numerabili, con il principio dei cassetti). Poi leggi i Capitoli 1-6 di D1 (calcolo combinatorio, coefficienti binomiali, principio dei cassetti, inclusione-esclusione, ricorrenze) e 9-15 (grafi, alberi, accoppiamenti, colorazioni, teoria di Ramsey e probabilità finita). Poi leggi questo libro in ordine. Nessuno di questi capitoli richiede analisi o algebra lineare.
- Uno studente che ha finito D1. Leggi questo libro in ordine. Puoi leggere il Capitolo 1 in fretta, ma fai i suoi esercizi.
- Uno stage di una settimana. Leggi i Capitoli 2, 3, 4, 8 e 12, uno per ogni giorno, e usa gli esercizi con due e tre stelle come serie di problemi.
- Dopo questo libro. T1 Teoria elementare dei numeri tratta la teoria dei numeri delle Olimpiadi, e G24 Geometria per le olimpiadi la geometria. D2 Combinatoria e D3 Teoria dei grafi proseguono le Parti II e III al livello del secondo anno, e D4 Metodo probabilistico continua i ragionamenti di conteggio del Capitolo 6.
