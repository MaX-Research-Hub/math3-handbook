---
title: Come usare questo libro
source: content/A1-linear-algebra/00-front/01-a1-how-to-use.md
source_hash: "3d013f55"
translator: agent
reviewed_by: ""
---

Circa duemila anni fa, un libro cinese di problemi, i *Nove capitoli sull'arte matematica*, chiedeva quanto grano produca un fascio di ciascuna di tre colture. Forniva tre raccolti, che danno tre equazioni lineari in tre incognite, e le risolse su una tavola da calcolo. La risposta è $9\frac14$, $4\frac14$ e $2\frac34$ misure, e il metodo della tavola da calcolo è l'eliminazione che usiamo ancora oggi. Su un computer lo stesso metodo risolve un sistema con 1000 incognite in circa 670 milioni di operazioni, e un sistema con il doppio delle incognite costa circa otto volte tanto. Sette bit possono trasportare quattro bit di un messaggio in modo che il ricevente individui e corregga un eventuale bit errato. Le parole di codice sono le soluzioni di tre equazioni in sette incognite sul campo con i due elementi 0 e 1. Supponiamo che ogni anno il 10% degli abitanti di una città si trasferisca nei sobborghi e il 20% degli abitanti dei sobborghi si trasferisca in città. Allora le quote della città e dei sobborghi tendono a $\frac23$ e $\frac13$, qualunque sia la situazione di partenza. Un'immagine in scala di grigi di 128 per 128 pixel è una matrice di 16384 numeri. La sua migliore approssimazione di rango 20 conserva 5140 numeri, e il suo errore, misurato come massima dilatazione di una matrice, è $0.013$ volte quello dell'immagine. Una tabella famosa elenca quattro misure per ciascuno di 150 fiori di iris. Una direzione nello spazio delle quattro misure spiega il $92.5\%$ della dispersione della tabella. Questo libro spiega ciascuno di questi fatti. Risolve sistemi lineari e studia gli spazi e le applicazioni che ne derivano. Poi trova le direzioni che una matrice non ruota, la migliore risposta a un sistema senza soluzione e le direzioni principali di una tabella di dati. Il suo traguardo è la decomposizione ai valori singolari (@thm:svd). Ogni matrice reale $A$ di dimensione $m \times n$ è un prodotto $A = U\Sigma V^{\mathsf T}$, dove $U$ e $V$ sono matrici ortogonali. La matrice $\Sigma$ è nulla tranne per i numeri $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_r > 0$ sulla sua diagonale, dove $r$ è il rango di $A$. Quindi ogni matrice ruota lo spazio, lo dilata lungo assi perpendicolari e lo ruota di nuovo, dove una rotazione può includere una riflessione. I primi $k$ termini della decomposizione danno la matrice più vicina di rango $k$, per il teorema di Eckart e Young (@thm:eckart-young), ed è per questo che l'immagine sopra ha bisogno di soli 5140 numeri. La @fig:a1-chapter-graph mostra le cinque parti del libro e come dipendono l'una dall'altra.

::: figure fig:a1-chapter-graph {fig=a1-front-chapter-graph width=0.95}
I quattordici capitoli di questo libro in cinque parti, con titoli brevi. Ogni parte usa la Parte I, per cui la Parte I è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Ciascuna delle Parti III, IV e V usa ogni parte che la precede.
:::

## Perché leggerlo

S23, *Vettori e numeri complessi*, disegna vettori nel piano e nello spazio, e misura lunghezze e angoli con il prodotto scalare. S14, *Funzioni lineari*, risolve due equazioni lineari in due incognite, e S24, *Precalcolo*, adatta una retta a dei dati a occhio. Questo libro parte da queste competenze e le porta a un numero qualsiasi di incognite. Un sistema di 3 equazioni e un sistema di 3000 equazioni si risolvono con gli stessi passi, e le stesse poche idee dicono quando esiste una soluzione e quante ce ne sono. Poi il libro passa dai sistemi alle applicazioni. Una matrice è un'applicazione che manda rette in rette. Le domande sull'applicazione sono domande sulla matrice: quali vettori manda a zero, quali vettori raggiunge, come cambia le aree e quali direzioni non ruota.

L'algebra lineare si usa in molti campi fuori dalla matematica. Un motore di ricerca ordina le pagine web con un autovettore. Un programma per la grafica sposta un modello con un prodotto di matrici. Un statistico adatta una retta con i minimi quadrati, e un ingegnere risolve per eliminazione le equazioni di una rete di resistori. Un'immagine, una registrazione o una tabella di dati è una matrice, e la decomposizione ai valori singolari ne trova le parti principali. I libri successivi di matematica usano l'algebra lineare in continuazione, dal calcolo di più variabili ai gruppi, ai grafi e alle equazioni differenziali. Questo libro dà la teoria con dimostrazioni complete, così che tu sappia perché ogni metodo funziona, e i metodi come programmi, così che tu possa usarli su problemi di grandi dimensioni.

Alla fine del libro saprai:

- risolvere un sistema lineare per riduzione per righe, a mano o con un programma, e dire dalla forma a scala ridotta se non ha soluzioni, ne ha una oppure ne ha infinite;
- calcolare con le matrici come applicazioni, con il prodotto come composizione, l'inversa, la fattorizzazione LU e il cambio di base;
- dimostrare che un insieme è un sottospazio, trovare una base e la dimensione dei quattro sottospazi fondamentali di una matrice, e usare il teorema del rango;
- calcolare un determinante per eliminazione e per cofattori, e interpretarlo come un volume con segno e come il fattore per cui un'applicazione cambia i volumi;
- trovare autovalori e autovettori, decidere se una matrice è diagonalizzabile, e usare la risposta per potenze di matrici, ricorrenze, catene di Markov e sistemi di equazioni differenziali;
- proiettare su un sottospazio, costruire una base ortonormale con il processo di Gram-Schmidt e con le riflessioni di Householder, e risolvere un problema di minimi quadrati con le equazioni normali e con la fattorizzazione QR;
- enunciare e usare il teorema spettrale per le matrici simmetriche reali, e verificare se una matrice è definita positiva;
- calcolare e interpretare la decomposizione ai valori singolari, con la pseudoinversa, il numero di condizione e la migliore approssimazione di rango inferiore;
- trovare le componenti principali di una tabella di dati, e dire quanta della sua dispersione ciascuna spiega;
- leggere l'enunciato in Lean di un teorema del libro, e verificare che dica quello che dice il testo.

## A chi è destinato questo libro

Il libro è per studenti del primo anno universitario che hanno finito la matematica della scuola superiore. È anche per studenti di scienze, ingegneria, economia e informatica, e per programmatori che usano l'algebra lineare nel loro lavoro e vogliono sapere che cosa calcolano i loro programmi. Uno studente di scienze o ingegneria può seguire ogni capitolo, saltare le dimostrazioni più lunghe a una prima lettura, e usare i programmi in Go e gli esercizi contrassegnati con (Calcolo). Molti libri successivi partono da questo. A2, *Algebra lineare avanzata*, lo usa tutto. N2, *Analisi in più variabili*, parte da questo e da N1, *Analisi*, e A3, *Gruppi*, e F4, *Matematica formale*, partono da questo e da F1, *Dimostrazioni*. D2, *Combinatoria*, e D3, *Teoria dei grafi*, partono da questo e da D1, *Matematica discreta*. Tutti e sei questi libri sono già scritti.

Ti serve S24, *Precalcolo*, e quindi i libri della scuola superiore che lo precedono. Il libro usa molto alcuni di essi. Da S23 usa i vettori del piano e dello spazio, con le loro somme, lunghezze, angoli e prodotti scalari, e i numeri complessi con il loro modulo. Da S14 e S15 usa le equazioni lineari e quadratiche, e da S16 e S19 il teorema di Pitagora, il teorema del coseno e i valori di seno e coseno. Da S17 usa le funzioni, la loro composizione e le loro inverse, e da S20 le somme con $\sum$ e l'induzione. Il Capitolo 14 usa la media e la deviazione standard di S22. Fai prima il test della @sec:a1-are-you-ready. Richiede circa 40 minuti. Ogni risposta indica la sezione che insegna la competenza, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

Il libro scrive dimostrazioni complete dal primo capitolo. Il suo compagno è F1, *Dimostrazioni*, che insegna il linguaggio degli insiemi e delle funzioni e le forme comuni di dimostrazione. Puoi leggere F1 prima, oppure leggere i suoi capitoli accanto a questo libro quando un capitolo di questo ne ha bisogno. La tabella mostra dove questo libro usa F1.

| F1 Dimostrazioni | Che cosa usa questo libro | Capitoli di questo libro |
| --- | --- | --- |
| Capitolo 4 | insiemi, e la notazione $\{\, x \mid \dots \,\}$ | 1 e 4 |
| Capitolo 5 | funzioni, la loro composizione e le loro inverse, applicazioni iniettive e suriettive | 1, 3, 4 e 6 |
| Sezione 2.5 | dimostrazioni che un oggetto è unico | 4 |
| Sezione 3.4 | dimostrazione per assurdo | 5 |
| Capitolo 7 | dimostrazione per induzione | 3, 5, 7, 8, 10 e 12 |

Il libro non ha bisogno dell'analisi, tranne nelle Sezioni 9.4 e 9.5. Esse usano le derivate di $e^{at}$, $\cos t$ e $\sin t$, la regola del prodotto, e il fatto che una funzione con derivata nulla su un intervallo è costante. Alcuni esempi ed esercizi nel Capitolo 6 e nelle Sezioni da 10.1 a 10.3, 10.5 e 11.5 richiedono derivate e integrali di polinomi, e di $\sin$ e $\cos$. N1, *Analisi*, insegna questi fatti, e le sezioni dicono quali usa.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa sai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con un esempio concreto, spesso in due o tre dimensioni, che puoi calcolare a mano. Poi dà definizioni, teoremi con dimostrazioni complete ed esempi svolti. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Ogni metodo è scritto come passi numerati, e la maggior parte anche come programma nel linguaggio Go. I programmi sono nella cartella `examples/A1` del sorgente del libro, nel modulo `github.com/tamnd/math3-handbook/examples`. I pacchetti sono `mat`, `rref`, `lu`, `codes`, `graphics`, `det`, `eigen`, `markov`, `graph`, `ode`, `qr`, `lsq`, `chol`, `jacobi`, `svd` e `pca`, nell'ordine in cui i capitoli li usano per la prima volta. Ogni pacchetto ha test che verificano i programmi rispetto a risposte che puoi trovare a mano. I programmi usano solo la libreria standard di Go e gli altri pacchetti dello stesso modulo, così non ti serve nient'altro per eseguirli.
6. Riquadri con il titolo «In Lean». La maggior parte dei teoremi del libro è dimostrata anche in Lean, un programma al computer che controlla ogni passo di una dimostrazione, nella libreria Lean della serie. La casella dà il nome del teorema in Lean e il suo enunciato così come Lean lo legge. Puoi saltare queste caselle. F1, Capitolo 12 insegna a leggerle.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva e nel software, e altri libri.
9. Un riepilogo, con una tabella dei simboli del capitolo.
10. Esercizi su una scala di quattro gradini. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e molte hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Gli esercizi contrassegnati con (Calcolo) ti chiedono di eseguire un programma del capitolo, modificarlo e spiegare che cosa vedi. Gli esercizi contrassegnati con (Lean) ti chiedono di completare una dimostrazione in Lean. La libreria Lean della serie li enuncia, con la dimostrazione omessa, e contiene le loro soluzioni. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.
11. «Parliamone»: domande da discutere con un amico o con un gruppo, un'idea da spiegare a qualcuno che non ha letto il capitolo, e un piccolo progetto da mostrare ad altri.

## Come leggere

Calcola prima di leggere l'enunciato generale. La maggior parte delle idee del libro si può vedere nel piano: due rette che si incontrano, due frecce e il parallelogramma della loro somma, la circonferenza goniometrica e l'ellisse che una matrice ne fa. Disegna la figura, fai l'esempio della sezione con una matita, e solo allora leggi il teorema. Una matrice di dimensione 2 o 3 mostra la maggior parte di ciò che fa una matrice di dimensione 1000, e puoi verificarla a mano.

Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovarne l'idea per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue. Molte dimostrazioni in questo libro sono brevi una volta che hai visto quale teorema precedente usare. Alcune sono lunghe, come la dimostrazione che la forma a scala ridotta è unica e la dimostrazione del teorema spettrale. A una prima lettura puoi annotare che cosa dice un simile teorema, usarlo, e tornare alla sua dimostrazione più tardi.

Poi esegui il programma Go della sezione sull'esempio del libro, e su un esempio tuo. Un computer fa in un secondo ciò che a mano ti richiederebbe un giorno, ma lavora con un numero fisso di cifre. Le Sezioni 2.7, 11.6 e 13.4 mostrano quanto un calcolo può perdere e perché. Quando un programma e il tuo calcolo a mano non concordano, scopri perché: il motivo è spesso la cosa più utile che impari quella giornata.

L'algebra lineare si studia bene in compagnia. Spiega una dimostrazione a un amico, e troverai il passo che non avevi capito. Confronta le tue risposte a un esercizio, e scoprirai che due basi diverse di un sottospazio sono entrambe giuste. Le domande di «Parliamone» alla fine di ogni capitolo sono scritte per questo.

## Notazione

I vettori si scrivono in grassetto, $\mathbf{v}$, e i numeri in carattere normale, $c$. Un vettore di $\mathbb{R}^n$ è una colonna di $n$ numeri reali. Nel testo è spesso scritto come una riga, come $(1, 2, 3)$, per risparmiare spazio. Una matrice è una lettera maiuscola, e $a_{ij}$ è il suo elemento nella riga $i$ e colonna $j$. Dal Capitolo 10 in poi, $\langle \mathbf{u}, \mathbf{v} \rangle$ è un prodotto interno, che può essere il prodotto scalare o un altro. Alcuni simboli cambiano da libro a libro. Qui si usano questi. $C(A)$, $N(A)$, $C(A^{\mathsf T})$ e $N(A^{\mathsf T})$ sono lo spazio delle colonne, lo spazio nullo, lo spazio delle righe e lo spazio nullo sinistro di $A$. Il polinomio caratteristico è $p_A(\lambda) = \det(\lambda I - A)$, con coefficiente direttore 1. $\lVert A \rVert$ è la norma spettrale di una matrice, il suo valore singolare massimo. Il riepilogo di ogni capitolo elenca i suoi simboli, con la sezione in cui ciascuno compare per la prima volta.

Un riferimento come «Sezione 5.6» indica una sezione di questo libro, e «S23, Sezione 3.3» una sezione di S23. Lo pseudocodice conta le righe e le colonne di una matrice a partire da 1, come fa il testo. I programmi Go le contano a partire da 0, come fa Go, e la libreria Lean conta gli elementi di un vettore anch'essa a partire da 0. A2, *Algebra lineare avanzata*, scrive i vettori in carattere normale, come fanno la maggior parte dei libri successivi, e lo dice all'inizio.

## Le cinque parti

La Parte I, Capitoli da 1 a 3, dà gli oggetti del libro: vettori, sistemi lineari e matrici. La Parte II, Capitoli da 4 a 6, dà la struttura dietro i calcoli: spazi vettoriali, basi e dimensione, e applicazioni lineari. La Parte III, Capitoli da 7 a 9, dà il determinante e gli autovalori, e li usa sulle catene di Markov, sui grafi e sulle equazioni differenziali. La Parte IV, Capitoli 10 e 11, aggiunge lunghezze e angoli, con proiezioni e minimi quadrati. La Parte V, Capitoli da 12 a 14, dà il teorema spettrale per le matrici simmetriche, la decomposizione ai valori singolari, che è il traguardo, e le componenti principali dei dati.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno porta a un gruppo di libri successivi. Tutti i libri nominati qui sono già scritti.

- La parte centrale, per ogni lettore: Capitoli da 1 a 8 e 10.
- Un corso di un semestre: Capitoli da 1 a 8, 10 e 11.
- Il percorso verso A2, *Algebra lineare avanzata*, e da lì verso gli altri libri di algebra: tutti e quattordici i capitoli. A3, *Gruppi*, parte anch'esso da questo libro, e ha bisogno dei Capitoli da 2 a 4, 6, 7 e 10.
- Il percorso verso N2, *Analisi in più variabili*: Capitoli da 1 a 8 e da 10 a 12, poi le Sezioni da 13.1 a 13.4 per la norma di una matrice.
- Il percorso verso D2, *Combinatoria*, e D3, *Teoria dei grafi*: Capitoli da 1 a 5, 7, 8, 10 e 12, con la Sezione 9.3 sul laplaciano di un grafo.
- Il percorso verso F4, *Matematica formale*: Capitoli da 1 a 6. Il Capitolo 9 di F4 prende gli spazi vettoriali e le basi da Mathlib, e costruisce in Lean le applicazioni lineari del Capitolo 6, fino al teorema del rango.
- Il percorso per i dati e il calcolo: Capitoli da 1 a 5, 7, 8 e da 10 a 14. Restano fuori i Capitoli 6 e 9, che puoi leggere più tardi. Attraverso A2 e N2, porta a C1, *Analisi numerica*, C3, *Algebra lineare numerica*, e P2, *Introduzione alla statistica*.
