---
title: Come usare questo libro
source: content/D1-discrete-mathematics/00-front/01-d1-how-to-use.md
source_hash: "03981819"
translator: agent
reviewed_by: ""
---

Il rompicapo della Torre di Hanoi con 64 dischi richiede $2^{64} - 1 \approx 1.8 \cdot 10^{19}$ mosse, più di $5 \cdot 10^{11}$ anni a una mossa al secondo. In una stanza di 23 persone, due di loro condividono il compleanno con probabilità di circa $0.507$. Esistono $1296$ alberi su sei vertici numerati, ma solo 6 se dimentichi i numeri. L'ordinamento per fusione mette in ordine un milione di numeri in meno di mezzo secondo, mentre l'ordinamento per inserimento richiede quasi sette minuti per la stessa lista sulla stessa macchina. Ognuno di questi fatti proviene da questo libro. Il libro ti insegna a contare oggetti finiti, a risolvere le ricorrenze che i conteggi producono e a dimostrare i primi teoremi su grafi, alberi, accoppiamenti e colorazioni. Ti insegna anche a calcolare probabilità in spazi finiti e a misurare il costo di un algoritmo. Il libro termina con l'analisi di algoritmi semplici in notazione O. Dimostra il teorema master nella sua forma semplice e dimostra che l'algoritmo di Dijkstra trova i cammini minimi in un grafo. La @fig:d1-chapter-graph mostra i sedici capitoli e come dipendono l'uno dall'altro.

::: figure fig:d1-chapter-graph {fig=d1-front-chapter-graph width=0.95}
I sedici capitoli di questo libro con titoli brevi, colorati per parte. Una freccia da un capitolo a un altro dice che il secondo capitolo usa direttamente il primo. I capitoli 1, 2, 3 e 5 riempiono l'angolo in alto a sinistra, e il Capitolo 4, che solo il Capitolo 14 usa, si trova in basso a sinistra. I capitoli 9, 10, 12, 13 e 14 stanno lungo la seconda riga dal basso, con il Capitolo 11 sopra di loro, e i due capitoli della Parte IV sono a destra. Il Capitolo 16 usa tutte e quattro le parti.
:::

## Perché leggerlo

La maggior parte degli oggetti con cui lavora un computer è finita: liste, reti, orari, codici, file di dati. Le domande su di essi sono domande di matematica discreta. Quanti casi deve controllare un programma? Quanti passi richiede un algoritmo su un ingresso di grandezza $n$? Un insieme di esami può stare in cinque fasce orarie? Quanti collegamenti di una rete possono guastarsi prima che si disgreghi? Questo libro ti dà gli strumenti per rispondere a queste domande con una dimostrazione.

I metodi sono pochi e tornano in ogni libro successivo dello scaffale della matematica discreta. Un conteggio per biiezione, un conteggio in due modi, il principio dei cassetti e il principio di inclusione-esclusione risolvono la maggior parte dei problemi di conteggio della Parte I. Una ricorrenza e la sua funzione generatrice trasformano un conteggio in una formula. Un grafo trasforma una domanda su una rete in una domanda su vertici e archi. La probabilità di uno spazio finito e il valore atteso di una variabile aleatoria danno dimostrazioni brevi dell'esistenza di un oggetto. Il libro ti prepara per D2 Combinatoria, D3 Teoria dei grafi, D11 Combinatoria per le olimpiadi e P1 Probabilità, e attraverso P1 per D12 Algoritmi.

Quando hai finito il libro, puoi:

- contare disposizioni, selezioni e partizioni, e dimostrare un conteggio per biiezione o per doppio conteggio;
- dimostrare identità per coefficienti binomiali con il conteggio e con l'algebra, e contare cammini reticolari con il principio di riflessione;
- usare il principio dei cassetti nelle sue forme generale e infinita, e dimostrare il teorema di Erdős-Szekeres sulle sottosuccessioni monotone;
- contare con inclusione-esclusione: dismutazioni, suriezioni e la funzione $\varphi$ di Eulero;
- risolvere ricorrenze lineari a coefficienti costanti, e dimostrare la formula di Binet per i numeri di Fibonacci;
- calcolare con serie formali di potenze, risolvere una ricorrenza con una funzione generatrice usarne una per contare alberi binari, cammini di Dyck e partizioni di interi;
- calcolare i numeri di Stirling di entrambi i tipi e i numeri di Bell dalle loro ricorrenze;
- dimostrare i primi teoremi sui grafi: il lemma delle strette di mano, il teorema di Eulero sui circuiti euleriani, il criterio dei cicli dispari per i grafi bipartiti e le caratterizzazioni degli alberi;
- eseguire la visita in ampiezza, la visita in profondità e l'algoritmo di Kruskal, e dimostrare ciò che trovano;
- dimostrare la formula di Cayley $n^{n-2}$ per alberi etichettati con il codice di Prüfer;
- dimostrare i teoremi di Hall e Kőnig sugli accoppiamenti, trovare un accoppiamento massimo con cammini aumentanti, e trovare un accoppiamento stabile con l'algoritmo di Gale e Shapley;
- colorare grafi, usare la formula di Eulero per grafi planari, e dimostrare il teorema dei cinque colori;
- dimostrare i piccoli fatti di Ramsey, come $R(3, 3) = 6$, e la stima dal basso di Erdős per conteggio;
- calcolare probabilità, valori attesi e varianze in spazi finiti, e usare la linearità del valore atteso e la disuguaglianza di Chebyshev;
- enunciare e dimostrare il tempo di esecuzione di un algoritmo semplice in notazione O.

## A chi è destinato questo libro

Il libro è per studenti del primo anno universitario, in matematica o in informatica, che hanno finito F1 Dimostrazioni. È anche per programmatori che vogliono le dimostrazioni dietro i metodi che usano. È anche per adulti che studiano al proprio ritmo, con un amico o un gruppo di studio. Anche gli studenti di liceo più bravi, che si preparano per le olimpiadi di matematica, possono leggerlo. Oltre alle sezioni di collegamento indicate sotto, il libro non usa algebra lineare, e dall'analisi usa solo tre disuguaglianze per $e^x$ e $\ln x$, indicate sotto. Tutto il resto viene da F1 e dall'algebra del liceo.

Hai bisogno di F1 per il linguaggio delle dimostrazioni e per questi capitoli di quel libro:

- F1, Capitolo 4: insiemi, unioni, intersezioni e complementari, il prodotto cartesiano e l'insieme delle parti. Il Capitolo 1 li conta.
- F1, Capitolo 5: funzioni, soprattutto biiezioni e loro inverse, successioni come funzioni su $[n]$, e la parte intera $\lfloor x \rfloor$.
- F1, Capitolo 6: relazioni, relazioni di equivalenza e partizioni di un insieme. I capitoli 1, 8, 9 e 10 le usano.
- F1, Capitolo 7: dimostrazioni per induzione e per induzione forte, definizioni ricorsive, i numeri di Fibonacci, il fattoriale, e i coefficienti binomiali con la regola di Tartaglia e il teorema binomiale. Quasi ogni capitolo li usa.
- F1, Capitolo 8: divisione con resto e massimo comun divisore, per i capitoli 4 e 5.
- F1, Capitolo 9: numeri primi, congruenze e la funzione di Eulero, per le sezioni 3.6 e 5.5.
- F1, Capitolo 10: insiemi finiti e infiniti e il principio dei cassetti, per i capitoli 4 e 9.

Dall'algebra del liceo ti servono i polinomi, le loro radici e la formula risolutiva per il Capitolo 6, e la divisione tra polinomi per il Capitolo 7. La Sezione 7.3 richiama i fratti parziali. La Sezione 15.6 usa la disuguaglianza $1 - x \le e^{-x}$. La Sezione 16.3 usa il logaritmo naturale e due disuguaglianze per esso, e il testo dice dove.

Fai prima il test della @sec:d1-are-you-ready. Richiede circa 40 minuti. Ogni risposta indica la sezione di F1 che insegna l'argomento, così una risposta sbagliata ti dice cosa leggere prima di iniziare.

D2 Combinatoria, D3 Teoria dei grafi, D11 Combinatoria per le olimpiadi e P1 Probabilità partono da questo libro. D2 usa i capitoli da 1 a 9, 11 e 16. D3 usa i capitoli da 9 a 13 e la probabilità del Capitolo 15. D11 usa i capitoli da 1 a 15, e una sezione usa il Capitolo 16. P1 parte dagli spazi di probabilità finiti del Capitolo 15, e il suo capitolo sulle catene di Markov usa le passeggiate dei capitoli 9 e 10 e le ricorrenze del Capitolo 6. D12 Algoritmi continua dal Capitolo 16.

## Come procede un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: cosa sai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di F1 che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con un piccolo caso che puoi contare o disegnare a mano, e poi dà definizioni, teoremi con dimostrazioni complete, e altri esempi. Un riquadro con il nome «Attenzione» indica un errore facile da commettere.
5. Algoritmi. Molte sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi si trovano nella cartella `examples/D1` dei sorgenti del libro, con test che li verificano. Elencano permutazioni e sottoinsiemi, calcolano coefficienti binomiali, numeri di Stirling e il numero di partizioni, e verificano una lista di gradi. Eseguono anche le visite del Capitolo 10, costruiscono alberi ricoprenti di peso minimo e codici di Prüfer, trovano accoppiamenti e accoppiamenti stabili, e colorano grafi. Altri simulano compleanni e raccolte di figurine, ordinano liste, ed eseguono l'algoritmo di Dijkstra.
6. Riquadri con il nome «In Lean». La maggior parte dei teoremi del libro è dimostrata anche in Lean, un programma che verifica ogni passo di una dimostrazione. Il riquadro dà il nome del teorema in Lean e il suo enunciato così come Lean lo legge. Puoi saltare questi riquadri. F1, Capitolo 12 insegna a leggerle.
7. «Mettiti alla prova» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Gli esercizi contrassegnati (Calcola) ti chiedono di eseguire un programma del capitolo, modificarlo, o scriverne uno. Gli esercizi contrassegnati (Lean) ti chiedono di enunciare o dimostrare un piccolo fatto in Lean. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo. Molti capitoli concludono gli esercizi con «Parliamone»: domande da discutere con un amico o un gruppo.

Alcune sezioni hanno il contrassegno di un altro libro, come «Collegamento: N1». Queste sezioni di collegamento usano l'analisi da N1 Analisi o le matrici da A1 Algebra lineare, che questo libro non richiede. Sono quattro. La fine della Sezione 5.3 mostra che la proporzione di dismutazioni tende a $1/e$. La Sezione 7.7 legge una serie formale di potenze come una funzione con un raggio di convergenza. La fine della Sezione 9.7 conta le passeggiate con le potenze della matrice di adiacenza, e la Sezione 11.7 conta gli alberi ricoprenti con un determinante. Puoi saltare una sezione di collegamento, e nessuna sezione senza contrassegno dipende da essa.

Il libro enuncia alcuni teoremi senza una dimostrazione completa, perché le loro dimostrazioni sono lunghe: il teorema di Tutte sugli accoppiamenti perfetti, il teorema di Brooks, il teorema di Vizing, il teorema matrice-albero e il teorema di Kuratowski. Ogni enunciato è accompagnato da esempi e dalla parte della dimostrazione che è breve. D3 Teoria dei grafi dimostra tutti e cinque. Il teorema dei quattro colori è enunciato con la sua storia, e il Capitolo 13 dimostra il teorema dei cinque colori.

## Come studiare

Conta i piccoli casi a mano. Prima di leggere la dimostrazione di una formula, elenca gli oggetti per $n = 3$ o $n = 4$ e confronta l'elenco con la formula. Gli elenchi sono brevi, e spesso mostrano perché la dimostrazione funziona. Prima di leggere un teorema sui grafi, disegna due o tre grafi e verifica l'enunciato su di essi. La maggior parte delle figure del libro sono questi elenchi e disegni.

Prima di leggere una dimostrazione, prova a trovare l'idea senza aiuto per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue. Molte dimostrazioni in questo libro sono biiezioni o conteggi in due modi, e sono più facili da ricordare una volta che le hai spiegate a qualcuno. Se studi con altri, fate a turno: una persona spiega una dimostrazione alla lavagna, e gli altri chiedono perché ogni passo vale.

Un computer aiuta a verificare una formula su molti valori di $n$ e a eseguire un algoritmo su un ingresso grande. I programmi Go del libro calcolano i primi termini della maggior parte delle successioni che vi compaiono. Fai prima i casi piccoli a mano, e poi usa un programma per verificare la tua risposta.

## Notazione

Il libro usa la notazione di F1. Per un intero $n \ge 0$, $[n] = \{1, 2, \dots, n\}$, e $\lvert A \rvert$ è la cardinalità di un insieme finito $A$. L'insieme dei sottoinsiemi di cardinalità $k$ di $A$ è $\binom{A}{k}$, e il fattoriale decrescente è $n^{\underline{k}} = n (n - 1) \cdots (n - k + 1)$. I numeri di Stirling di seconda e prima specie sono $S(n, k)$ e $c(n, k)$, e il libro usa solo i numeri senza segno $c(n, k)$. I numeri di Fibonacci sono $F_n$, i numeri di dismutazioni sono $D_n$, i numeri di Bell sono $B_n$, e $p(n)$ è il numero di partizioni dell'intero $n$. Il coefficiente di $x^n$ in una serie formale di potenze $A(x)$ è $[x^n] A(x)$.

Un grafo è $G = (V, E)$, e $uv$ è l'arco con estremi $u$ e $v$. Il grado di un vertice è $\deg(v)$, il suo insieme di vicini è $N(v)$, e $\delta(G)$ e $\Delta(G)$ sono il grado minimo e il grado massimo. Il numero cromatico è $\chi(G)$ e l'indice cromatico è $\chi'(G)$. Il grafo completo, il cammino e il ciclo sono $K_n$, $P_n$ e $C_n$. Nei capitoli 7 e 11, $C_n$ è anche il numero di Catalan; il testo dice sempre quale dei due intende.

Una probabilità è $\mathbb{P}(A)$, un valore atteso è $\mathbb{E}[X]$, e una varianza è $\operatorname{Var}(X)$. Il Capitolo 16 scrive $f(n) = O(g(n))$, $\Omega(g(n))$ e $\Theta(g(n))$ per la crescita di un costo. Il logaritmo in base 2 è $\log_2$, e $\ln$ è il logaritmo naturale. Dentro $O$ e $\Theta$ il libro scrive $\log n$ senza base, poiché due basi danno la stessa crescita a meno di un fattore costante. Un riferimento come «F1, Sezione 7.6» punta a una sezione di F1.

## Le quattro parti

La Parte I, capitoli da 1 a 5, riguarda il conteggio. Parte dalla regola della somma e dalla regola del prodotto, conta disposizioni e selezioni, e dimostra identità per coefficienti binomiali. Poi usa il principio dei cassetti per dimostrare l'esistenza di un oggetto, e inclusione-esclusione per contare gli oggetti che evitano una lista di proprietà. La Parte II, capitoli da 6 a 8, trasforma i conteggi in formule. Risolve ricorrenze lineari, poi usa le funzioni generatrici per risolvere ricorrenze e contare alberi e partizioni, e termina con i numeri di Stirling e di Bell. La Parte III, capitoli da 9 a 14, riguarda i grafi. Definisce grafi, passeggiate e grafi connessi, e studia alberi, accoppiamenti, colorazioni e grafi planari. Termina con i primi risultati della teoria di Ramsey. La Parte IV, capitoli 15 e 16, aggiunge probabilità e costo. Il Capitolo 15 costruisce la probabilità sugli insiemi finiti e la usa per dimostrare che grafi con una data proprietà esistono. Il Capitolo 16 misura il costo degli algoritmi, dimostra il teorema master nella sua forma semplice, e dimostra che l'algoritmo di Dijkstra è corretto.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e la maggior parte porta a un libro successivo.

- Un primo corso di un semestre: capitoli da 1 a 6, 9, 10 e 12, il Capitolo 11 senza la Sezione 11.5, e le sezioni da 13.1 a 13.3. La Sezione 11.5 usa i numeri di Catalan del Capitolo 7.
- Il percorso del conteggio, verso D2 Combinatoria: capitoli da 1 a 8, poi capitoli da 9 a 11 per alberi e formula di Cayley, e sezioni da 16.1 a 16.3 per la notazione O.
- Il percorso dei grafi, verso D3 Teoria dei grafi: capitoli 1, 2 e da 9 a 13, senza la Sezione 11.5. Poi aggiungi i capitoli 3, 4 e 14 per la teoria di Ramsey, e il Capitolo 15 per il metodo probabilistico della sua ultima sezione.
- Il percorso di informatica, verso D12 Algoritmi: capitoli da 1 a 3, 5 e 6, sezioni 7.1 e 7.4, capitoli da 9 a 12, sezioni da 15.1 a 15.6 e Capitolo 16. Esegui anche i programmi Go.
- Il percorso della probabilità, verso P1 Probabilità: capitoli da 1 a 3, 5 e 6, e sezioni da 15.1 a 15.6. Aggiungi i capitoli 9 e 10 per le passeggiate sui grafi che P1 usa nel suo capitolo sulle catene di Markov.
- Il percorso per le olimpiadi, verso D11 Combinatoria per le olimpiadi: capitoli da 1 a 15, con molti esercizi di tre e quattro stelle.
