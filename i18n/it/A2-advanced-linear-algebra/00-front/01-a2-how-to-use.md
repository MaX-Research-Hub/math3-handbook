---
title: Come usare questo libro
source: content/A2-advanced-linear-algebra/00-front/01-a2-how-to-use.md
source_hash: "4f46c3d0"
translator: agent
reviewed_by: ""
---

Sono date due matrici quadrate di dimensione 10. Esiste un cambio di base che trasforma l'una nell'altra? A1 ha risposto a questa domanda per le matrici dotate di una base di autovettori. Una matrice con elementi scelti a caso possiede una base di questo tipo, ma molte matrici che provengono da equazioni differenziali, da ricorrenze e da grafi non la possiedono. Questo libro dà la risposta completa. Sui numeri complessi, due matrici sono simili esattamente quando hanno la stessa forma di Jordan. Su un campo qualsiasi, sono simili esattamente quando hanno la stessa forma canonica razionale. Lungo il percorso fornisce il linguaggio con cui la maggior parte della matematica successiva parla di applicazioni lineari: quozienti, duali, sottospazi invarianti, forme e tensori. La @fig:a2-chapter-graph mostra le cinque parti del libro e come dipendono l'una dall'altra.

::: figure fig:a2-chapter-graph {fig=a2-front-chapter-graph width=0.95}
I quattordici capitoli di questo libro in cinque parti. Una freccia da una parte a un'altra indica che un capitolo della seconda parte usa un capitolo della prima. Tutte le parti partono dalla Parte I. La Parte III usa i polinomi degli operatori della Parte II, e la Parte V usa la forma di Jordan della Parte II, il teorema spettrale e le forme della Parte III. La Parte IV ha bisogno solo della Parte I.
:::

## Perché leggerlo

A1 lavorava con liste di numeri reali e con matrici. I suoi spazi erano interni a $\mathbb{R}^n$, e le sue dimostrazioni usavano spesso una base. Questo libro lavora con spazi vettoriali su un campo qualsiasi, e con le applicazioni tra di essi, e usa una base solo quando una base è utile. I campi includono i campi finiti della teoria della codifica e della crittografia, i numeri razionali del calcolo esatto e i numeri complessi della meccanica quantistica e dell'elaborazione dei segnali.

Quando avrai finito il libro, saprai:

- lavorare con spazi quoziente e spazi duali senza una scelta di base;
- decomporre uno spazio rispetto a un operatore in sottospazi invarianti, e trovare il polinomio minimo, la forma di Jordan e la forma canonica razionale di una matrice;
- decidere se due matrici sono simili, su un campo qualsiasi;
- usare spazi con prodotto scalare complesso, aggiunti, operatori unitari e normali, e il teorema spettrale nella sua forma completa;
- classificare le forme bilineari e quadratiche sui numeri reali con il teorema d'inerzia di Sylvester;
- calcolare con prodotti tensoriali e potenze esteriori, e leggere il determinante come l'azione di un'applicazione sulla potenza esteriore più alta;
- limitare autovalori ed errori con norme, dischi di Gershgorin e min-max, e dimostrare il teorema di Perron-Frobenius;
- nominare i principali algoritmi dell'algebra lineare numerica, con il loro costo e la loro stabilità.

## A chi è destinato questo libro

Il libro è per studenti nella seconda metà del primo anno universitario che hanno finito A1 Algebra lineare. È anche per adulti che studiano da autodidatti e vogliono l'algebra lineare che usa il resto della matematica. È l'ultimo libro del primo anno. A4 Anelli, A6 Moduli, C1 Analisi numerica, N4 Equazioni differenziali ordinarie e N7 Analisi funzionale partono da esso, e la @sec:a2-where-next dice che cosa usa ciascuno dei libri successivi.

Ti serve tutto A1, e le dimostrazioni di F1 Dimostrazioni: induzione, insiemi e funzioni, relazioni di equivalenza e insiemi numerabili. Il Capitolo 13 usa anche le successioni e le serie di N1 Analisi. Fai prima la verifica della @sec:a2-are-you-ready. Ci vogliono circa 40 minuti. Ogni risposta indica la sezione di A1 o F1 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come si sviluppa un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione fornisce definizioni, teoremi con dimostrazioni complete ed esempi. Un riquadro con il titolo «Attenzione» indica un errore facile da commettere.
5. Algoritmi. Alcune sezioni forniscono un algoritmo, con un programma nel linguaggio Go. I programmi si trovano nella cartella `examples/A2` del codice sorgente del libro, con test che li verificano.
6. Riquadri con il titolo «In Lean». La maggior parte dei teoremi del libro è dimostrata anche in Lean, un programma al computer che verifica ogni passo di una dimostrazione. Il riquadro dà il nome del teorema in Lean e il suo enunciato così come lo legge Lean. Puoi saltare questi riquadri. F1, Capitolo 12 insegna a leggerle.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove esse portano nella matematica successiva, e altri libri.
9. Un riassunto.
10. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta del metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovare l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Metti alla prova ogni definizione su esempi piccoli. Il campo più piccolo ha due elementi, e il piano sul campo con tre elementi ha solo nove punti, così puoi disegnarlo tutto. Una matrice di dimensione 2 o 3 mostra la maggior parte delle idee di una matrice di dimensione 100.

Un computer con un programma di algebra computerizzata, o con i programmi Go del libro, è utile per controllare i calcoli. Fai prima a mano quelli piccoli.

## Notazione

In A1 i vettori erano in grassetto: $\mathbf{v}$. In questo libro sono tondi: $v$. La lettera $F$ è un campo, $V$ e $W$ sono spazi vettoriali su $F$, e $T$ è un'applicazione lineare, chiamata operatore quando manda $V$ in $V$. Un riferimento come «A1, Teorema 6.2» punta a un enunciato numerato in A1. Dal Capitolo 8 in poi, un prodotto scalare complesso $\langle u, v \rangle$ è lineare in $v$ e semilineare in $u$. La fisica e Lean usano questo ordine. Alcuni libri usano l'ordine opposto, e il Capitolo 8 mostra come tradurlo.

## Le cinque parti

La Parte I, Capitoli da 1 a 4, fornisce il linguaggio: spazi vettoriali su un campo qualsiasi, spazi quoziente, spazi duali e i sottospazi che un operatore manda in sé stesso. La Parte II, Capitoli da 5 a 7, studia un operatore. Introduce il polinomio minimo, dimostra il teorema di Cayley-Hamilton e trova la forma di Jordan e la forma canonica razionale. La Parte III, Capitoli da 8 a 10, aggiunge lunghezze e angoli: prodotti scalari complessi, il teorema spettrale per operatori normali e la classificazione delle forme bilineari e quadratiche. La Parte IV, Capitoli 11 e 12, costruisce prodotti tensoriali e potenze esteriori. La Parte V, Capitoli 13 e 14, si rivolge all'analisi e al calcolo.

## Percorsi di lettura

Puoi leggere il libro in ordine. I tre percorsi seguenti sono più brevi, e ciascuno porta a un gruppo di libri successivi.

- Il percorso di algebra: Capitoli da 1 a 7, poi Capitoli da 10 a 12. Porta ad A3 Gruppi, A4 Anelli e A6 Moduli.
- Il percorso di analisi: Capitoli da 1 a 6, 8, 9 e 13. Porta a N4 Equazioni differenziali ordinarie e N7 Analisi funzionale.
- Il percorso di calcolo: Capitoli da 1 a 6, 8, 9, 13 e 14. Porta a C1 Analisi numerica, C3 Algebra lineare numerica e C4 Ottimizzazione.
