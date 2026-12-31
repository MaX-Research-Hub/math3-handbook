---
title: Come usare questo libro
source: content/G3-curves-and-surfaces/00-front/01-g3-how-to-use.md
source_hash: "48873a81"
translator: agent
reviewed_by: ""
---

Nessuna carta piana della Terra conserva tutte le distanze. La carta di Mercatore conserva gli angoli e gonfia la Groenlandia fino alle dimensioni dell'Africa, e la carta di Archimede conserva le aree e schiaccia le forme vicino ai poli. Gauss dimostrò nel 1827 che ogni carta deve sbagliare in qualche modo. Un essere vivente che abita su una superficie può misurare in ogni punto un numero, la curvatura gaussiana. Una carta che conserva le distanze conserva questo numero, e la sfera e il piano hanno valori diversi. In N2, *Analisi in più variabili*, hai studiato curve e superfici come applicazioni da intervalli e rettangoli allo spazio, e hai imparato a misurarne lunghezze e aree. Questo libro studia la loro forma: come una curva si piega e si torce, e come una superficie si curva. Si chiede quali proprietà di una superficie possono scoprire i suoi abitanti, e come la curvatura di una superficie chiusa è legata al numero dei suoi buchi. Finisce con il teorema di Gauss-Bonnet: per una superficie compatta orientabile, l'integrale della curvatura gaussiana è $2\pi$ volte la caratteristica di Eulero. La @fig:g3-chapter-graph mostra i dodici capitoli e come dipendono uno dall'altro.

::: figure fig:g3-chapter-graph {fig=g3-front-chapter-graph width=0.95}
I dodici capitoli di questo libro con titoli brevi, colorati per parte. Una freccia da un capitolo a un altro dice che il secondo capitolo usa direttamente il primo. La riga centrale costruisce le forme di una superficie dal Capitolo 3 al Capitolo 6, e la riga inferiore va dal Theorema Egregium al teorema di Gauss-Bonnet globale e alle superfici a curvatura costante.
:::

## Perché leggerlo

La curvatura è il linguaggio della forma. Gli ingegneri usano la curvatura di una strada e di un binario per stabilire le velocità, e la curvatura di una trave per calcolare gli sforzi. I programmi di grafica rendono lisce e comprimono le superfici dei giochi e dei film usando la curvatura di una maglia di triangoli. Una geodetica è la rotta di una nave o di un aereo, e la rotazione di un pendolo di Foucault in un giorno è l'integrale di una curvatura. Le lamine di sapone sono superfici minime, e da loro vengono le forme delle cellule e di molti tetti. In matematica questo libro è il primo passo verso G8, *Geometria riemanniana*, dove le superfici di questo libro diventano varietà di qualsiasi dimensione. È anche un primo passo verso la relatività generale, dove la gravità è la curvatura dello spazio-tempo.

In N2 il teorema fondamentale delle curve era solo enunciato in un'osservazione, e il teorema dei quattro vertici era un esercizio difficile. Questo libro li dimostra tutti e due nel testo. Dimostra anche la disuguaglianza isoperimetrica (Capitolo 2), il Theorema Egregium (Capitolo 7) e il teorema di Hilbert secondo cui nessuna superficie completa a curvatura negativa costante sta nello spazio (Capitolo 12).

Alla fine del libro saprai:

- calcolare la curvatura e la torsione di una curva con un parametro qualsiasi, e ricostruire una curva dalla curvatura e dalla torsione;
- calcolare l'indice di rotazione di una curva piana chiusa, e dimostrare il teorema della rotazione delle tangenti, la disuguaglianza isoperimetrica e il teorema dei quattro vertici;
- dimostrare che un insieme di livello o un grafico è una superficie regolare, trovarne i piani tangenti e stabilire se è orientabile;
- calcolare la prima forma fondamentale di una superficie e con essa lunghezze, angoli e aree, e riconoscere isometrie e applicazioni conformi;
- calcolare l'operatore di forma, le curvature principali e le direzioni principali, la curvatura gaussiana e la curvatura media;
- dimostrare il Theorema Egregium, e calcolare la curvatura gaussiana dalla sola prima forma fondamentale;
- scrivere e risolvere le equazioni delle geodetiche, usare la relazione di Clairaut, e dimostrare che le geodetiche sono localmente le curve più brevi;
- dimostrare i teoremi di Gauss-Bonnet, locale e globale, e usarli per i triangoli geodetici, il trasporto parallelo e gli zeri dei campi vettoriali;
- riconoscere le superfici minime, e costruirle con le formule di Weierstrass-Enneper;
- dimostrare il teorema di Liebmann sulle sfere e il teorema di Hilbert sulle superfici a curvatura negativa costante.

## Per chi è questo libro

Il libro è per studenti del secondo anno di università che hanno finito N2, *Analisi in più variabili*, e A2, *Algebra lineare avanzata*. È anche per adulti che studiano da soli e vogliono la geometria che si usa in fisica, in ingegneria e nella grafica al computer. Puoi leggerlo con un gruppo di amici: le figure e i calcoli di ogni sezione si prestano a essere discussi e controllati insieme.

Da N2 ti servono il Capitolo 3 sulle curve, e i Capitoli da 4 a 8 sulle derivate, la matrice hessiana e i teoremi della funzione inversa e della funzione implicita. Ti servono anche i Capitoli 12 e 13 di N2 sugli integrali curvilinei, i numeri di avvolgimento e il teorema di Green, e il Capitolo 14 sulle superfici parametrizzate. Da A1, *Algebra lineare*, ti servono il prodotto scalare e il prodotto vettoriale (Capitolo 1), i determinanti (Capitolo 7), le matrici ortogonali (Capitolo 10) e il teorema spettrale per le matrici simmetriche (Capitolo 12). Da A2 ti servono gli operatori autoaggiunti (Sezione 8.6) e le forme bilineari e quadratiche (Capitolo 10). Questo libro non insegna di nuovo questi argomenti. Ogni capitolo inizia con un breve paragrafo che richiama i risultati che usa, con un riferimento, e poi prosegue.

Fai prima il test della @sec:g3-are-you-ready. Richiede circa 60 minuti. Ogni risposta indica la sezione di N2, A1 o A2 che insegna l'argomento, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Com'è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema, che il capitolo risolve.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Che cosa ti serve: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con la figura di una curva o di una superficie, calcolata da una formula, e poi dà definizioni, teoremi con dimostrazioni complete, e altri esempi. Un riquadro con il nome «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/G3` del sorgente del libro, con test che li verificano. Calcolano il triedro di Frenet di una curva, ricostruiscono una curva dalla sua curvatura e trovano l'indice di rotazione di una curva chiusa. Costruiscono anche maglie di superfici, calcolano le curvature principali e la curvatura gaussiana, risolvono le equazioni delle geodetiche, e sommano i difetti angolari di una maglia chiusa.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
8. Un riepilogo.
9. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti dagli articoli originali. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Questo libro non ha riquadri con codice Lean. Parte della sua algebra è dimostrata anche in Lean, un programma che verifica ogni passo di una dimostrazione, nella libreria Lean della serie, e ogni capitolo ha un esercizio in Lean. Il Capitolo 12 di F1 insegna a leggere Lean. La libreria Lean Mathlib non contiene ancora la curvatura di una superficie, quindi quasi tutti i teoremi di questo libro non ha ancora una dimostrazione formale.

## Come leggere

Disegna la figura. Prima di leggere una dimostrazione, disegna la curva o la superficie dell'enunciato, oppure falla disegnare a un computer da una formula. Poi segna i vettori che la dimostrazione usa: la tangente, la normale, le direzioni principali. Poi calcola la quantità del teorema su due esempi, una sfera e una sella, e guarda che cosa dice l'enunciato in questi casi. Quasi tutte le figure del libro sono disegni di questo tipo, e l'elica, la sfera, il cilindro, il toro, la sella e il catenoide tornano molte volte.

Molti calcoli di questo libro sono lunghi, ed è facile sbagliare un segno. Verifica ogni risultato sulla sfera di raggio $r$, dove ogni curvatura è nota. Un programma di calcolo simbolico o i programmi Go del libro possono controllare l'algebra, ma fai i primi esempi a mano.

## Notazione

Il libro usa la notazione di N2 per le curve. Una curva è $\boldsymbol{\alpha}$ o $\boldsymbol{\beta}$, $s$ è la lunghezza d'arco, $\mathbf{T}$, $\mathbf{N}$ e $\mathbf{B}$ sono la tangente, la normale principale e la binormale, e $\kappa$ e $\tau$ sono la curvatura e la torsione. Il Capitolo 2 scrive $\kappa_s$ per la curvatura orientata di una curva piana. Una superficie è $S$, e una parametrizzazione è $\mathbf{x}\colon U \to S$ con le coordinate $(u, v)$, con le derivate parziali $\mathbf{x}_u$ e $\mathbf{x}_v$. Il piano tangente in $p$ è $T_pS$, e la normale unitaria è $N$. Dal contesto si capisce se si tratta della normale di una superficie o della normale principale $\mathbf{N}$ di una curva.

I simboli nuovi sono questi. Il Capitolo 4 scrive $I$ per la prima forma fondamentale, con i coefficienti $E$, $F$ e $G$. Il Capitolo 5 scrive $dN_p$ per il differenziale dell'applicazione di Gauss, $II$ per la seconda forma fondamentale con i coefficienti $e$, $f$ e $g$, $k_n$ per la curvatura normale, e $k_1 \ge k_2$ per le curvature principali. Il Capitolo 6 scrive $K$ per la curvatura gaussiana e $H$ per la curvatura media. Il Capitolo 7 scrive $\Gamma^k_{ij}$ per i simboli di Christoffel. Il Capitolo 8 scrive $Dw/dt$ per la derivata covariante di un campo vettoriale $w$ lungo una curva, $\kappa_g$ per la curvatura geodetica e $\exp_p$ per l'applicazione esponenziale. Il Capitolo 10 scrive $\chi(S)$ per la caratteristica di Eulero e $g$ per il genere, che dal contesto non si confonde con il coefficiente $g$ della seconda forma. Un riferimento come «N2, Sezione 3.5» indica una sezione di N2.

## Le quattro parti

La Parte I, Capitoli 1 e 2, studia le curve. Il Capitolo 1 dimostra che la curvatura e la torsione determinano una curva nello spazio a meno di un moto rigido. Il Capitolo 2 studia le curve piane chiuse nel loro insieme: il loro indice di rotazione, la disuguaglianza isoperimetrica e il teorema dei quattro vertici. La Parte II, Capitoli da 3 a 6, definisce le superfici regolari e i loro piani tangenti, e ne misura lunghezze e aree con la prima forma fondamentale. Poi misura come si piegano con l'applicazione di Gauss, la seconda forma fondamentale e le curvature gaussiana e media. La Parte III, Capitoli da 7 a 10, studia la geometria che gli abitanti di una superficie possono vedere: il Theorema Egregium, le geodetiche, il trasporto parallelo e il teorema di Gauss-Bonnet. Dimostra quest'ultimo prima per una regione piccola e poi per una superficie compatta qualsiasi. La Parte IV, Capitoli 11 e 12, studia due famiglie di superfici: le superfici minime, cioè le forme delle lamine di sapone, e le superfici a curvatura costante, con la pseudosfera, il piano iperbolico e il teorema di Hilbert.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi seguenti sono più brevi, e ognuno porta a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: Capitoli 1 e da 3 a 10.
- Il percorso breve verso il traguardo: Capitoli da 3 a 7, Sezioni da 8.1 a 8.3, Sezione 2.3, e Capitoli 9 e 10.
- Il percorso piano, verso G26, *Geometria convessa*, e la geometria delle olimpiadi: Capitoli 1 e 2.
- Il percorso verso G8, *Geometria riemanniana*: Capitoli da 3 a 10 e 12.
- Il percorso computazionale, verso le maglie e la grafica al computer: Sezioni 1.7, 2.7, 3.7, 6.7, 8.8, 10.7 e 11.6, ognuna dopo le sezioni precedenti del suo capitolo.
