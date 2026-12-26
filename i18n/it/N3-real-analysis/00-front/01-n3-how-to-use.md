---
title: Come usare questo libro
source: content/N3-real-analysis/00-front/01-n3-how-to-use.md
source_hash: "a0254115"
translator: agent
reviewed_by: ""
---

Una successione di funzioni continue converge a un limite in ogni punto. Il limite è continuo? Si può integrare termine a termine? L'equazione $y' = f(t, y)$ ha una soluzione su un intervallo intero, ed è unica? N1, *Analisi*, ha risposto a queste domande una alla volta, con un ragionamento nuovo per ciascuna. Questo libro dà il linguaggio comune che sta dietro quei ragionamenti. Una funzione è un punto di uno spazio di funzioni. La distanza tra due funzioni è la massima differenza tra i loro grafici. Un limite, un insieme chiuso, uno spazio completo e un insieme compatto significano allora la stessa cosa per i numeri, per i punti del piano, per le successioni, per le stringhe di lettere e per le funzioni. La @fig:n3-chapter-graph mostra le cinque parti del libro e come dipendono l'una dall'altra.

::: figure fig:n3-chapter-graph {fig=n3-front-chapter-graph width=0.95}
I quattordici capitoli di questo libro in cinque parti. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Una freccia che segue da una catena di due frecce non viene disegnata. Così la Parte III usa anche la Parte I, e le Parti IV e V usano anche le Parti I e II. Le Parti IV e V non si usano a vicenda.
:::

## Perché leggerlo

N1 lavorava con i numeri reali e con le funzioni reali su intervalli. Questo libro lavora in qualunque spazio dotato di una distanza. Gli spazi includono la retta e il piano, gli spazi di successioni, le funzioni continue su un intervallo, le parole di un codice e i numeri $p$-adici della teoria dei numeri. Gli stessi pochi teoremi risolvono così problemi che sembrano diversi. Un unico teorema del punto fisso dà le iterazioni $x_{n+1} = g(x_n)$ di N1, le soluzioni di equazioni differenziali e di equazioni integrali e le immagini frattali delle applicazioni iterate. Un unico teorema di compattezza dice quali famiglie di funzioni hanno una sottosuccessione uniformemente convergente. Un unico teorema di densità dice quali algebre di funzioni possono approssimare ogni funzione continua.

Alla fine del libro saprai:

- lavorare in uno spazio metrico qualsiasi con insiemi aperti e chiusi, limiti, completezza, compattezza e connessione;
- dimostrare che le tre forme di compattezza coincidono negli spazi metrici e usare la compattezza per ottenere massimi, continuità uniforme e ricoprimenti finiti;
- trattare le funzioni continue su uno spazio compatto come uno spazio normato completo e decidere quali suoi sottoinsiemi sono compatti (Arzelà-Ascoli) e quali sottoalgebre sono dense (Stone-Weierstrass);
- risolvere equazioni con il principio delle contrazioni e dimostrare il teorema di Picard-Lindelöf su un intervallo intero;
- usare il teorema di Baire e dimostrare che la maggior parte delle funzioni continue non ha derivata in nessun punto;
- derivare applicazioni tra spazi normati e dimostrare i teoremi della funzione inversa e delle funzioni implicite con una contrazione;
- integrare rispetto a una funzione a variazione limitata e decidere quali funzioni limitate sono integrabili secondo Riemann (criterio di Lebesgue);
- costruire un primo integrale di Lebesgue su un intervallo a partire dalle funzioni a gradini.

## A chi è rivolto questo libro

Il libro è per studenti del secondo anno universitario che hanno finito N1, *Analisi*. È anche per adulti che studiano da soli e vogliono l'analisi che si usa nel resto della matematica. È il primo libro del secondo anno. N4, *Equazioni differenziali*, N5, *Analisi complessa*, e G1, *Topologia*, partono da qui, e N6, *Misura*, e N7, *Analisi funzionale*, lo usano continuamente.

Ti serve tutto N1, e le dimostrazioni di F1, *Dimostrazioni*: quantificatori, insiemi e funzioni, relazioni di equivalenza e insiemi numerabili. La maggior parte dei lettori conosce anche N2, *Analisi in più variabili*, e A1, *Algebra lineare*. Aiutano, ma il libro non li richiede. Una sezione che ha nel titolo il nome di N2 o di A1 collega i due libri, e la puoi saltare. Fuori da quelle sezioni il testo dice a parole chiare che cosa usa. Per esempio, uno spazio vettoriale è un insieme con un'addizione e una moltiplicazione per scalari reali che rispettano le regole abituali. Fai prima il test della @sec:n3-are-you-ready. Ci vogliono circa 40 minuti. Ogni risposta indica la sezione di N1 o di F1 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/N3` del codice sorgente del libro, con dei test che li verificano.
6. Riquadri con il titolo «In Lean». La maggior parte dei teoremi del libro è dimostrata anche in Lean, un programma che controlla ogni passo di una dimostrazione. Il riquadro dà il nome del teorema in Lean e il suo enunciato così come Lean lo legge. Puoi saltare questi riquadri. F1, Capitolo 12, insegna a leggerle.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove conducono nella matematica successiva e altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro passi. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta del metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e da libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovarne l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Prova ogni definizione su più di uno spazio. Un enunciato vero sulla retta può non valere in uno spazio di successioni o di funzioni. Per ogni idea nuova, guarda la retta, il piano con la distanza del taxi, uno spazio con la metrica discreta e le funzioni continue su $[0, 1]$. La metrica discreta rende ogni insieme aperto e chiuso. Lo spazio delle funzioni mostra che cosa cambia quando la dimensione non è finita.

Disegna figure. Una palla nella distanza del taxi è un quadrato poggiato su un vertice. Una palla di funzioni è una striscia di larghezza $2r$ attorno a un grafico. La maggior parte delle dimostrazioni di questo libro parte da una figura simile.

Un computer con i programmi Go del libro è utile per controllare i calcoli e per vedere convergere le iterazioni di una contrazione. Prima fai i casi piccoli a mano.

## Notazione

La lettera $d$ è una metrica e $(X, d)$ è uno spazio metrico. La palla aperta di centro $x$ e raggio $r$ è $B(x, r)$ e la palla chiusa è $\overline{B}(x, r)$. Per uno spazio metrico compatto $K$, lo spazio $C(K)$ contiene le funzioni reali continue su $K$. Per un insieme $X$, lo spazio $B(X)$ contiene le funzioni reali limitate su $X$. Entrambi hanno la norma uniforme $\|f\|_\infty = \sup_x |f(x)|$. Gli spazi di successioni sono $\ell^1$, $\ell^2$ ed $\ell^\infty$. Per gli spazi normati $X$ e $Y$, lo spazio $L(X, Y)$ contiene le applicazioni lineari limitate da $X$ a $Y$, e $Df(x)$ è la derivata di un'applicazione $f$ in $x$. La variazione di una funzione $f$ su $[a, b]$ è $V(f)$, l'integrale di Riemann-Stieltjes è $\int f \, d\alpha$ e $\omega_f(x)$ è l'oscillazione di $f$ in $x$. Un riferimento come «N1, Teorema 6.4» indica un enunciato numerato di N1.

## Le cinque parti

La Parte I, capitoli da 1 a 3, dà il linguaggio delle distanze. Parte da esempi di spazi metrici e definisce insiemi aperti e chiusi e limiti. Poi costruisce il completamento di uno spazio metrico, con i numeri reali e i numeri $p$-adici come completamenti dei numeri razionali. La Parte II, capitoli da 4 a 6, dimostra i fatti principali sugli insiemi compatti, le applicazioni continue e gli insiemi connessi. La Parte III, capitoli da 7 a 10, studia gli spazi di funzioni: spazi normati e convergenza uniforme, il principio delle contrazioni, il teorema di Baire e il teorema di Arzelà-Ascoli. La Parte IV, capitoli da 11 a 13, torna alla derivata e all'integrale di N1. Deriva applicazioni tra spazi normati, integra rispetto a funzioni a variazione limitata e dimostra il criterio di Lebesgue per l'integrale di Riemann. La Parte V, capitolo 14, dimostra il teorema di Stone-Weierstrass, il punto d'arrivo del libro.

## Percorsi di lettura

Puoi leggere il libro in ordine. I capitoli da 1 a 7 sono il nucleo, e ogni percorso inizia da essi. I percorsi qui sotto aggiungono capitoli in base al libro che leggi dopo.

- Per N4, *Equazioni differenziali*: il nucleo, poi i capitoli 8, 10 e 11.
- Per N5, *Analisi complessa*: il nucleo, poi i capitoli 10 e 14.
- Per G1, *Topologia*: il nucleo, poi i capitoli 9, 10 e 14.
- Per N6, *Misura*, e N7, *Analisi funzionale*: il nucleo, poi i capitoli 8, 9, 12 e 13.
- Un corso di un semestre: capitoli da 1 a 8, 10 e 14.
