---
title: Come usare questo libro
source: content/N5-complex-analysis/00-front/01-n5-how-to-use.md
source_hash: "c4fa50ca"
translator: agent
reviewed_by: ""
---

La funzione reale $1/(1 + x^2)$ è liscia su tutta la retta reale, eppure la sua serie di Taylor intorno a 0 converge solo per $|x| < 1$. Nulla sulla retta reale spiega questo fatto. Nel piano complesso la ragione è evidente: la funzione ha poli in $i$ e $-i$, alla distanza 1 da 0. Questo libro studia le funzioni di una variabile complessa che hanno una derivata. Quella sola condizione dà molto più di quanto dà per le funzioni reali. Una funzione con una derivata complessa ha derivate di ogni ordine ed è la somma della sua serie di Taylor. I suoi valori all'interno di una circonferenza si ricavano dai valori sulla circonferenza. Gli integrali lungo curve chiuse si calcolano a partire da pochi numeri in punti isolati, e danno integrali reali e somme di serie che l'Analisi 1 non poteva raggiungere. La @fig:n5-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:n5-chapter-graph {fig=n5-front-chapter-graph width=0.85}
I tredici capitoli del libro, in quattro parti. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Le frecce che si ottengono percorrendone due di seguito non sono disegnate, perciò ogni parte usa anche tutte le parti che la precedono.
:::

## Perché leggerlo

L'analisi complessa è uno strumento per il resto della matematica e per la fisica. Il teorema dei residui calcola integrali come $\int_0^\infty \frac{\sin x}{x} \, dx$ e somme come $\sum_{n \ge 1} 1/n^2$. Il principio dell'argomento conta gli zeri di una funzione all'interno di una curva, e gli ingegneri lo usano per decidere se un sistema è stabile. Le funzioni armoniche sono le parti reali delle funzioni olomorfe, quindi le temperature stazionarie e i potenziali del piano derivano dalle funzioni complesse. Le applicazioni conformi trasportano questi problemi da una regione a un'altra. La funzione gamma e la funzione zeta della teoria dei numeri vivono nel piano complesso, come le funzioni ellittiche che parametrizzano le curve cubiche.

Quando avrai finito il libro, potrai:

- calcolare con numeri complessi, serie di potenze, esponenziale, logaritmo e potenze complesse,e scegliere un ramo del logaritmo su una regione;
- integrare lungo curve, e dimostrare il teorema di Cauchy e la formula integrale di Cauchy con le loro conseguenze: il teorema di Liouville, il teorema d'identità e il principio del modulo massimo;
- sviluppare una funzione in serie di Laurent, classificare le sue singolarità isolate e calcolare i residui;
- valutare integrali reali e somme di serie con il teorema dei residui, e contare zeri con il principio dell'argomento e il teorema di Rouché;
- risolvere il problema di Dirichlet nel disco con l'integrale di Poisson, e trasportarlo ad altre regioni con applicazioni conformi;
- lavorare con le trasformazioni di Möbius e il lemma di Schwarz, e dimostrare il teorema di rappresentazione conforme di Riemann, il traguardo del libro;
- costruire funzioni intere con zeri prefissati e funzioni meromorfe con poli prefissati, e prolungare funzioni lungo cammini;
- dimostrare i fatti principali sulla funzione gamma, sulla funzione zeta e sulla funzione ellittica di Weierstrass.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno finito N3 «Analisi reale» e N2 «Analisi in più variabili». È anche per adulti che studiano da soli e vogliono l'analisi complessa che serve nel resto della matematica. N8 «Analisi di Fourier», G6 «Superfici di Riemann», T3 «Teoria analitica dei numeri» e T4 «Curve ellittiche» partono da qui.

Ti serve tutto N3: spazi metrici, insiemi compatti e connessi, convergenza uniforme e teorema di Arzelà-Ascoli. Da N2 ti servono la matrice jacobiana (Capitolo 4), il laplaciano e le funzioni armoniche (Capitolo 6), gli integrali di linea e il numero di avvolgimento (Capitolo 12), e il teorema di Green (Capitolo 13). Da N1 ti servono serie e serie di potenze (Capitoli 4 e 15), integrali impropri e funzione gamma (Capitolo 12), e le funzioni elementari (Capitolo 16). Non serve già conoscere i numeri complessi: il Capitolo 1 li costruisce a partire da coppie di numeri reali. Fai prima la verifica della @sec:n5-are-you-ready. Ci vogliono circa 45 minuti. Ogni risposta indica la sezione di N1, N2 o N3 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che servono.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi. Un riquadro con il nome «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/N5` del codice sorgente del libro, con test che li verificano.
6. «Mettiti alla prova» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono nella matematica più avanzata, e altri libri.
8. Un riassunto.
9. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Alcuni esercizi chiedono un calcolo con un programma, e alcuni chiedono una dimostrazione in Lean, un programma che verifica ogni passo di una dimostrazione. F1, Capitolo 12 insegna a leggere Lean. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovare l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Disegna figure. Una funzione complessa manda una regione di un piano in una regione di un altro, quindi non puoi disegnarne il grafico. Disegna invece l'immagine di una griglia di rette, oppure le curve su cui la parte reale o la parte immaginaria è costante. La maggior parte dei capitoli si apre con una figura di questo tipo. Un quadratino vicino a un punto dove la derivata non è zero va in un quadratino ruotato e dilatato. Tieni a mente questa immagine: è il significato della derivata complessa.

Calcola residui e integrali a mano finché i passaggi diventano di routine. Poi controlla le risposte con i programmi Go del libro, che calcolano integrali lungo curve con il metodo dei trapezi e contano zeri lungo una curva.

## Notazione

Un numero complesso è $z = x + iy$ con $x$ e $y$ reali, e $\bar z = x - iy$ è il suo coniugato. Il modulo è $|z|$, l'insieme dei suoi argomenti è $\arg z$, e $\operatorname{Arg} z$ in $(-\pi, \pi]$ è l'argomento principale. Il disco aperto di centro $a$ e raggio $r$ è $D(a, r)$, e $\mathbb{D} = D(0, 1)$ è il disco unitario. Il piano esteso è $\hat{\mathbb{C}} = \mathbb{C} \cup \{\infty\}$. Per una curva $\gamma$, l'integrale di $f$ lungo $\gamma$ è $\int_\gamma f(z) \, dz$, e $n(\gamma, a)$ è l'indice di $\gamma$ rispetto al punto $a$. Il residuo di $f$ in $a$ è $\operatorname{Res}(f, a)$. Per un insieme aperto $U$, l'insieme $H(U)$ contiene le funzioni olomorfe su $U$. La funzione ellittica di Weierstrass di un reticolo $\Lambda$ è $\wp$. Un riferimento come «N3, Teorema 10.3» rimanda a un enunciato numerato in N3.

## Le quattro parti

La Parte I, Capitoli da 1 a 4, dà le fondamenta. Costruisce i numeri complessi, definisce la derivata complessa e mostra che le serie di potenze sono olomorfe. Poi integra lungo curve e dimostra il teorema di Cauchy e la formula integrale di Cauchy. Ogni capitolo successivo usa la Parte I. La Parte II, Capitoli da 5 a 7, studia le singolarità isolate. Sviluppa le funzioni in serie di Laurent, dimostra il teorema dei residui e lo usa per valutare integrali reali, sommare serie e contare zeri. La Parte III, Capitoli da 8 a 10, studia la geometria delle applicazioni olomorfe. Risolve il problema di Dirichlet nel disco, studia le trasformazioni di Möbius e altre applicazioni conformi, e dimostra il teorema di rappresentazione conforme di Riemann con le famiglie normali. La Parte IV, Capitoli da 11 a 13, studia funzioni su tutto il piano: funzioni intere come prodotti infiniti, prolungamento analitico, le funzioni gamma e zeta, e le funzioni ellittiche.

## Percorsi di lettura

Puoi leggere il libro in ordine. I Capitoli da 1 a 6 sono il nucleo, e ogni percorso inizia con essi. I percorsi qui sotto aggiungono capitoli per il libro che leggerai dopo.

- Per il teorema di rappresentazione conforme di Riemann: il nucleo, poi i Capitoli 7, 9 e 10. La Sezione 9.9 usa anche il Capitolo 8, che puoi saltare.
- Per fisica e ingegneria: il nucleo, poi i Capitoli 8 e 9.
- Per T3 «Teoria analitica dei numeri» e T4 «Curve ellittiche»: il nucleo, poi i Capitoli 11, 12 e 13. Il Capitolo 12 usa anche la Sezione 8.6, e il Capitolo 13 usa le Sezioni 9.1 e 9.2.
- Per G6 «Superfici di Riemann»: il nucleo, poi i Capitoli da 7 a 13.
- Un corso di un semestre: Capitoli da 1 a 7, 9 e 10.
