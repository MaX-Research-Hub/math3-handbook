---
title: Come usare questo libro
source: content/G9-differential-topology/00-front/01-g9-how-to-use.md
source_hash: "32c7be6d"
translator: agent
reviewed_by: ""
---

Disegna due curve chiuse nel piano che si incontrano solo in punti dove si incrociano davvero (senza toccarsi soltanto), e conta gli incroci. Il numero è sempre pari. Su un toro non deve essere pari: una circonferenza che gira attorno al tubo e una che gira attorno al buco si incontrano esattamente una volta. Puoi spingere tutte e due le circonferenze, tenderle e piegarle: nuovi incroci compaiono e spariscono a coppie. Un incrocio resta sempre. Questo numero sta nel toro e non al disegno.

Ora immagina il toro appoggiato su un tavolo come una ruota, e fai salire l'acqua intorno. La parte sott'acqua è prima un disco, poi un anello, poi un toro con un buco, e infine il toro intero. La sua forma cambia solo quattro volte, quando l'acqua passa per i quattro punti in cui il piano tangente è orizzontale. Così una funzione su una varietà ti dice come costruire la varietà a partire da pezzi semplici, uno per ogni punto critico.

Questo libro unisce le due idee. Taglia una varietà con una funzione, e conta quante volte i pezzi si incontrano. Quando i conti lo permettono, due pezzi si cancellano a vicenda e possono sparire tutti e due. Il traguardo è un teorema di Smale del 1960 circa. Una varietà liscia chiusa di dimensione 6 o più che ha il tipo di omotopia di una sfera è omeomorfa alla sfera. La @fig:g9-chapter-graph mostra gli undici capitoli del libro e cinque modi di leggerli.

::: figure fig:g9-chapter-graph {fig=g9-front-chapter-graph width=0.95}
Gli undici capitoli di questo libro, con titoli brevi, in quattro strisce, una per parte. In ogni colonna una riga ha un quadrato per ogni sezione del capitolo, in ordine da sinistra a destra. Un quadrato pieno è una sezione del percorso di lettura che la colonna indica, e un quadrato vuoto è una sezione che il percorso omette. Nessuna sezione usa una sezione successiva, quindi ogni percorso si legge dall'alto in basso.
:::

## Perché leggerlo

G4, *Varietà*, ti ha dato gli oggetti di questa materia, e G5, *Topologia algebrica*, ti ha dato gruppi che distinguono gli spazi. Questo libro si chiede quanto sanno i gruppi. Se due varietà hanno la stessa omologia e lo stesso gruppo fondamentale, sono diffeomorfe? In dimensione 2 la risposta è sì per le superfici chiuse. In dimensione alta una versione accurata della domanda ha una buona risposta, e la dimostrazione è lunga ma richiede solo strumenti che puoi vedere all'opera sulle superfici.

Il primo strumento è la posizione generale. Due curve nello spazio non si incontrano quasi mai, e due curve nel piano non si toccano quasi mai senza incrociarsi. Il teorema di Sard trasforma le parole «quasi mai» in una dimostrazione. Il secondo strumento è il conteggio delle intersezioni, modulo 2 o con segni. Il terzo è una funzione con punti critici semplici, che Marston Morse studiò a partire dal 1925.

La risposta contiene anche una sorpresa. Nel 1956 John Milnor trovò varietà omeomorfe alla sfera di dimensione 7 ma non diffeomorfe ad essa. Quindi la parola «omeomorfa» nel traguardo non può diventare «diffeomorfa». L'ultimo capitolo ha un'altra sorpresa: una sfera nello spazio può essere rovesciata senza pieghe, se può attraversare se stessa.

Quando avrai finito il libro, potrai:

- decidere quanto deve essere liscia un'applicazione perché valga il teorema di Sard, e trovare un embedding di ogni varietà in uno spazio euclideo;
- perturbare leggermente un'applicazione perché sia trasversale a una sottovarietà;
- calcolare numeri di intersezione, numeri di allacciamento e gradi, modulo 2 e con segni;
- dimostrare il teorema di Poincaré-Hopf sugli zeri dei campi vettoriali in ogni dimensione;
- prolungare un'isotopia alla varietà circostante, e incollare varietà con un risultato che non dipende dalle scelte;
- leggere il tipo di omotopia di una varietà da una funzione di Morse;
- tagliare una varietà in manici, far scorrere e cancellare i manici, e calcolare da loro l'omologia;
- decidere se due varietà sono cobordanti in dimensioni basse, e trasformare una classe di applicazioni in una sottovarietà con framing;
- seguire ogni passo della dimostrazione del teorema dell'h-cobordismo, e dire dove entra la dimensione 6;
- costruire sfere di dimensione 7 con altre strutture lisce, e dimostrare che sono diverse;
- dimostrare che una sfera nello spazio può essere rovesciata.

## A chi è destinato questo libro

Il libro è destinato a studenti di laurea magistrale che hanno finito G4, *Varietà*, e G5, *Topologia algebrica*. È adatto anche ad adulti che studiano da soli, con amici o in un gruppo di studio. Quattro libri successivi partono direttamente da esso: G18, *Topologia in dimensione bassa*, G28, *Teoria della chirurgia*, G29, *Singolarità*, e G36, *Teoria di Floer*.

Non servono le classi caratteristiche, i gruppi di omotopia oltre al primo, né la curvatura di una varietà riemanniana. Ti servono queste parti dei due libri.

- Da G4: capitoli da 1 a 6 su varietà, applicazioni, embedding, partizioni dell'unità, flussi e fibrati vettoriali. Leggi anche le sezioni da 7.1 a 7.4 su metriche e gradienti, e la sezione 12.7 sui gruppi SU(2) e SO(3). I capitoli da 8 a 10 riguardano forme differenziali, orientazione, teorema di Stokes, coomologia di de Rham e grado.
- Da G5: capitoli da 1 a 11 sul gruppo fondamentale, rivestimenti, complessi CW, omologia, coomologia, prodotto cup e dualità di Poincaré. Leggi anche le sezioni da 12.1 a 12.4 sul numero di Lefschetz, per il Capitolo 4.

Puoi saltare le sezioni di collegamento dei due libri, il Capitolo 11 di G4 sulle foliazioni, e le sezioni 8.7 e 8.8 di G4. Dalla sezione di collegamento 4.8 di G4 leggi solo l'enunciato sulle triangolazioni. I prerequisiti di questo libro comprendono anche A1-A4, F1, F3, G1, N1-N3, e i volumi scolastici tranne S22. Fai prima il test della @sec:g9-are-you-ready. Richiede circa un'ora. Ogni risposta indica la sezione che insegna l'abilità, così una risposta sbagliata ti dice cosa leggere prima di iniziare.

## Come è strutturato un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e una domanda. Spesso riguarda curve nel piano o su una superficie.
2. Obiettivi: cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo utilizza.
4. Le sezioni. Un'idea nuova compare prima in dimensione 1 o 2, dove un disegno è una dimostrazione. Poi seguono le definizioni, i teoremi e un caso in una dimensione che non si può disegnare. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Una sezione verso la fine di ogni capitolo dà algoritmi con programmi nel linguaggio Go. Esempi: numeri di allacciamento da un disegno, l'omologia di una decomposizione in manici e i punti critici di una funzione su un toro. I programmi si trovano nella cartella `examples/G9` del sorgente del libro, con test che verificano i loro risultati.
6. Lean. Lean è un programma che verifica ogni passo di una dimostrazione. La sua libreria Mathlib contiene ancora poca topologia differenziale. Ogni capitolo collega i suoi teoremi a Mathlib dove esistono, e indica quali non ci sono. Ogni capitolo ha un esercizio in Lean. F1, Capitolo 12 insegna a leggere Lean.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riassunto.
10. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni richiedono un intero libro di altri strumenti. Il teorema della segnatura, che i capitoli 8 e 10 utilizzano, è uno di essi. La classificazione di Kervaire e Milnor nel Capitolo 10 è un altro. Il testo segna ognuno di essi e indica dove trovare la dimostrazione. I titoli dei teoremi indicano in quali dimensioni il teorema vale.

Cinque capitoli (2, 6, 7, 9 e 10) terminano con una breve sezione che mostra dove il capitolo si collega a un libro successivo. Nessuna altra sezione la utilizza, e la @fig:g9-chapter-graph la omette.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano, e disegna accanto il caso di una curva su una superficie. Molte dimostrazioni qui mettono in moto qualcosa. Per ognuna di esse, scrivi tre cose: che cosa si muove, quale famiglia di movimenti si usa, e che cosa resta fisso. Una dimostrazione per posizione generale sbaglia più spesso al terzo punto.

Non fidarti troppo di un disegno in dimensione 2. Su una superficie, due curve che si incontrano due volte con segni opposti spesso possono essere separate. Lo stesso passo in dimensione 4 può fallire. Su una varietà semplicemente connessa di dimensione 6 o maggiore funziona di nuovo quando le due sottovarietà hanno codimensione almeno 3. Il motivo è un disco: un disco in posizione generale non si incontra da solo quando la dimensione è almeno 5. Chiediti a ogni passo quale dimensione serve.

Tre parole suonano simili nel linguaggio quotidiano, e questo libro non le confonde mai. Due applicazioni sono omotope quando una si può deformare nell'altra attraverso applicazioni continue. Due embedding sono isotopi quando una famiglia liscia di embedding li collega. Due varietà sono diffeomorfe quando un'applicazione liscia con inversa liscia le collega. Una circonferenza nello spazio con un nodo è omotopa a una circonferenza piana, ma non è isotopa ad essa, benché tutte e due siano diffeomorfe a $S^1$.

Alcuni esempi tornano in molti capitoli. Metti alla prova su di loro ogni nuova definizione e ogni teorema.

- Il toro appoggiato su un tavolo, con l'altezza come funzione. Ha quattro punti critici.
- Il piano proiettivo, dove una retta incontra se stessa in un numero dispari di punti, se le due sono trasversali.
- Il piano proiettivo complesso $\mathbb{C}P^2$, dove due rette si incontrano una volta e sempre con segno $+1$.
- Il link di Hopf, due circonferenze in $S^3$ con numero di allacciamento $1$ o $-1$, e l'applicazione di Hopf $S^3 \to S^2$, le cui fibre sono queste circonferenze.
- Gli spazi lenticolari, due tori pieni incollati lungo i loro bordi.
- I fibrati in sfere $S^3$ su $S^4$. Alcuni di essi sono sfere di dimensione 7 con una nuova struttura liscia.
- La matrice $E_8$, una forma di rango 8 con determinante 1, dalla quale il Capitolo 10 costruisce un'altra sfera di questo tipo.

Calcola in due modi. Un numero di intersezione è un conteggio di punti, ed è spesso anche un determinante o un integrale. Una caratteristica di Eulero è una somma su celle, su punti critici o su zeri di un campo vettoriale. Fai un caso piccolo a mano prima di eseguire il programma del capitolo.

## Notazione

$M$, $N$ e $P$ sono varietà lisce senza bordo, di dimensioni $m$, $n$ e $p$. $X$ è una varietà che può avere un bordo $\partial X$, e $\partial f$ è la restrizione di un'applicazione $f$ a $\partial X$. $Z$ è una sottovarietà del codominio di un'applicazione. È una sottovarietà regolare, chiusa come sottoinsieme, se il testo non dice altro. Una varietà chiusa è una varietà compatta senza bordo, come in G5.

Il simbolo $f \pitchfork Z$ dice che $f$ è trasversale a $Z$, come in G4. $I_2(f, Z)$ è il numero di intersezione modulo 2, e $I(f, Z)$ è quello con segni. Per due sottovarietà il testo scrive anche $S \cdot T$. $\deg_2$ e $\deg$ sono i due gradi, $\operatorname{ind}_p(v)$ è l'indice dello zero $p$ del campo vettoriale $v$, e $\operatorname{lk}(K, L)$ è un numero di allacciamento. $\nu(Z)$ è il fibrato normale di $Z$ nella varietà circostante.

Dal Capitolo 6 in poi, $f$ è più spesso una funzione di Morse. $\lambda$ è sempre un indice, di un punto critico o di un manico, e $c_\lambda$ è il numero dei punti critici di indice $\lambda$. $\xi$ è un campo di tipo gradiente, e $M_a$ è l'insieme dei punti con $f \leq a$. $D^k$ è il disco unitario chiuso di $\mathbb{R}^k$, con bordo $S^{k-1}$. Un manico di indice $\lambda$ è il prodotto $D^\lambda \times D^{n-\lambda}$. un cobordismo si scrive $(W; V, V')$, e lì $n$ è la dimensione di $W$.

$M \mathbin{\#} N$ è la somma connessa, e $-M$ è $M$ con l'altro orientazione. $\mathfrak{N}_n$ e $\Omega_n$ sono i gruppi di cobordismo senza e con orientazione. $\sigma(M)$ è la segnatura di una varietà chiusa orientata la cui dimensione è un multiplo di 4. $\Theta_n$ è il gruppo delle sfere di omotopia di dimensione $n$. Nel Capitolo 11, $J^r(M, N)$ è lo spazio dei getti di ordine $r$, e $\mathcal{R}$ è una relazione differenziale.

Due regole fissano tutti i segni. Il bordo di una varietà orientata ha per primo il verso uscente, come in G4. Una controimmagine $f^{-1}(Z)$ ha per primo lo spazio normale. Il Capitolo 4 riporta tutte e due le regole con una tabella dei segni che ne vengono. Altri libri adottano altre regole, così confronta le regole prima di confrontare un segno. Un riferimento come «G4, Sezione 4.6» indica una sezione di G4.

## Le quattro parti

Parte I, capitoli 1 e 2, riguarda la posizione generale. Il Capitolo 1 dimostra il teorema di Sard per applicazioni con un numero finito di derivate, mostra che il numero di derivate non si può abbassare, e trova per ogni varietà un embedding in uno spazio euclideo. Il Capitolo 2 perturba applicazioni perché siano trasversali, anche al bordo e mentre una parte resta fissa.

Parte II, capitoli 3 e 4, conta intersezioni. Il Capitolo 3 conta modulo 2. Mostra che un'ipersuperficie chiusa e connessa taglia lo spazio in due parti, e che una retta può dividere a metà nello stesso momento due insiemi limitati del piano. Il Capitolo 4 conta con segni. Dimostra che il grado classifica le applicazioni verso una sfera della stessa dimensione, e che la somma degli indici di un campo vettoriale è la caratteristica di Eulero.

Parte III, capitoli da 5 a 8, smonta varietà. Il Capitolo 5 studia l'intorno di una sottovarietà, e rende precisi l'incollamento e la somma connessa. Il Capitolo 6 legge il tipo di omotopia di una varietà da una funzione. Il Capitolo 7 ingrossa le celle del Capitolo 6, e trova una seconda classificazione delle superfici chiuse. Il Capitolo 8 chiama due varietà equivalenti quando insieme sono il bordo di una terza, e trasforma questa relazione in gruppi.

Parte IV, capitoli da 9 a 11, riguarda le sfere. Il Capitolo 9 dimostra il teorema di h-cobordismo e il traguardo. Il Capitolo 10 costruisce le sfere di Milnor e raccoglie i fatti noti sulle strutture lisce. Il Capitolo 11 segue un'altra strada: mostra che le immersioni sono flessibili, e una domanda sulle loro derivate decide quali di esse si possono deformare l'una nell'altra.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi seguenti sono più brevi. Ogni percorso contiene ogni sezione che le definizioni, i teoremi e le dimostrazioni delle sue sezioni richiedono. Il programma della @fig:g9-chapter-graph verifica questo sezione per sezione. Un esempio o un'osservazione può puntare a una sezione fuori dal percorso. Saltala, o leggila più tardi.

- Il traguardo: sezioni 1.1, 1.2, 1.6, 1.7, da 2.1 a 2.6, 3.1, 3.2, da 4.1 a 4.4 e 4.8. Poi sezioni da 5.1 a 5.7, da 6.1 a 6.5, da 7.1 a 7.6 e da 9.1 a 9.7.
- Il percorso verso le sfere esotiche: le sezioni del traguardo con le sezioni da 4.5 a 4.7, 7.7, 7.8, 8.1, 8.2 e 8.6 al loro posto, e il Capitolo 10.
- Il percorso verso G18, *Topologia in dimensione bassa*: sezioni 1.1, 1.2, 1.6 e 1.7, Capitolo 2, e sezioni 3.1, 3.2, da 4.1 a 4.4, 4.6 e 4.8. Poi capitoli da 5 a 7.
- Il percorso verso G28, *Teoria della chirurgia*: capitoli 1 e 2, sezioni 3.1 e 3.2, e capitoli da 4 a 10.
- Il percorso verso G29, *Singolarità*: capitoli 1 e 2, sezioni da 5.1 a 5.5 e 5.8, e Capitolo 6.
- Il percorso verso G36, *Teoria di Floer*: capitoli 1 e 2, sezioni 3.1, 3.2, da 4.1 a 4.8 e da 5.1 a 5.7, Capitolo 6, e sezioni da 7.1 a 7.6.
- L'h-principio: sezioni 1.1, 1.6, 1.7, da 2.1 a 2.4, 2.6 e 2.7, e Capitolo 11.
- Un corso di un semestre: sezioni da 1.1 a 1.4, 1.6, 1.7, da 2.1 a 2.6, da 3.1 a 3.6 e da 4.1 a 4.8. Poi sezioni da 5.1 a 5.7, da 6.1 a 6.7 e da 7.1 a 7.7.

Un percorso senza la Sezione 1.4 usa il teorema di Sard per applicazioni lisce, che G4, Sezione 4.4 dimostra. Le sezioni da 1.3 a 1.5 riguardano applicazioni con meno derivate.
