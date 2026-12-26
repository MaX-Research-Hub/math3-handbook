---
title: Come usare questo libro
source: content/N6-measure/00-front/01-n6-how-to-use.md
source_hash: "3ba07e35"
translator: agent
reviewed_by: ""
---

Sia $f_n$ la funzione su $[0, 1]$ che vale 1 nei primi $n$ numeri razionali di un elenco di tutti i razionali, e 0 in ogni altro punto. Ogni $f_n$ ha integrale di Riemann 0. Le funzioni crescono, e il loro limite è la funzione che vale 1 in ogni numero razionale e 0 in ogni numero irrazionale. Quel limite non ha alcun integrale di Riemann. Dunque un limite di funzioni integrabili, ciascuna con integrale 0, ha perso il suo integrale. L'analisi prende limiti continuamente, e un integrale che si rompe nei limiti è uno strumento scadente. Questo libro costruisce l'integrale di Lebesgue, che non si rompe. Prima dice quanto è grande un insieme: costruisce una misura. Poi integra rispetto alla misura. La @fig:n6-chapter-graph mostra le cinque parti del libro, i capitoli di ciascuna, e come le parti dipendono l'una dall'altra.

::: figure fig:n6-chapter-graph {fig=n6-front-chapter-graph width=0.95}
Le cinque parti di questo libro e i capitoli di ciascuna. Una freccia da una parte a un'altra dice che la seconda usa la prima. Le frecce che si ottengono concatenandone altre non sono disegnate. Le parti I e II, in ombra, sono il nucleo. Le parti IV e V usano entrambe la parte III, e non si usano a vicenda.
:::

## Perché leggerlo

La teoria della misura è il linguaggio della maggior parte dell'analisi moderna. La probabilità è teoria della misura con massa totale 1: un evento è un insieme misurabile, una variabile casuale è una funzione misurabile, e un valore atteso è un integrale. L'analisi di Fourier lavora negli spazi $L^1$ e $L^2$ che questo libro costruisce. Le equazioni alle derivate parziali, la teoria ergodica e la teoria geometrica della misura partono tutte dai teoremi di limite del Capitolo 6 e dalle derivate di misure dei Capitoli 9 e 10.

Il libro pone tre domande. Quali insiemi possono avere una grandezza, e come si costruisce la grandezza? Come si integra rispetto a una grandezza, in modo da poter scambiare limiti e integrali? Come si prende la derivata di una grandezza rispetto a un'altra? Le risposte sono la costruzione di Carathéodory della misura di Lebesgue, i teoremi di convergenza monotona e dominata, e il teorema di Radon-Nikodym. Il traguardo del libro li unisce. Il teorema di differenziazione di Lebesgue dice che le medie di una funzione integrabile su palle piccole attorno a un punto tendono al valore della funzione in quasi ogni punto.

Alla fine del libro saprai:

- spiegare perché l'integrale di Riemann si rompe nei limiti, e perché nessuna lunghezza può essere definita su tutti i sottoinsiemi della retta;
- lavorare con σ-algebre, generatori e insiemi di Borel, e dimostrare che due misure sono uguali con il teorema π-λ;
- costruire la misura di Lebesgue su $\mathbb{R}$ e $\mathbb{R}^n$, e la misura di una funzione crescente, a partire da una misura esterna;
- integrare una funzione misurabile rispetto a una misura qualsiasi, e usare i teoremi di convergenza monotona e dominata e il lemma di Fatou;
- calcolare integrali doppi con i teoremi di Fubini e Tonelli, e sapere quando l'ordine di integrazione conta;
- lavorare negli spazi $L^p$ con le disuguaglianze di Hölder e Minkowski, con la convoluzione e i modi di convergenza;
- decomporre una misura finita come differenza di due misure positive, e trovare la derivata di una misura rispetto a un'altra;
- dimostrare il teorema di differenziazione di Lebesgue con la funzione massimale di Hardy e Littlewood;
- cambiare variabili in un integrale su $\mathbb{R}^n$ per ogni funzione integrabile;
- costruire una misura da una forma lineare positiva con il teorema di rappresentazione di Riesz;
- calcolare la dimensione di Hausdorff di un insieme autosimile come l'insieme di Cantor.

## A chi è rivolto questo libro

Il libro è per studenti del terzo anno universitario che hanno finito N2, *Analisi in più variabili*, e G1, *Topologia*. È anche per adulti che studiano da soli e vogliono la teoria della misura con dimostrazioni complete e molte figure. La teoria della misura ha fama di essere arida, e questo libro cerca di smentirla: ogni idea nuova è prima mostrata con una figura o un piccolo esempio. P3, *Teoria della probabilità*, e N7, *Analisi funzionale*, partono da questo libro. Lo usano anche N8, *Analisi di Fourier*, N16, *Teoria ergodica*, e N20, *Teoria geometrica della misura*.

Ti servono l'integrale di Riemann, gli integrali impropri e la convergenza uniforme di N1, e l'integrale su una scatola, il teorema di Fubini su una scatola e il teorema di cambio di variabili di N2. Da N3 ti servono gli spazi metrici, gli insiemi compatti e l'insieme di Cantor, gli spazi normati e di Banach, le funzioni a variazione limitata, gli insiemi di misura nulla e il criterio di Lebesgue del Capitolo 13 di N3. Da G1 ti servono gli spazi compatti e localmente compatti e il lemma di Urysohn, e da F1 gli insiemi numerabili e non numerabili. Da A1 ti servono i determinanti e le matrici elementari, che il Capitolo 11 usa. Prima fai il test della @sec:n6-are-you-ready. Ci vogliono circa 45 minuti. Ogni risposta indica la sezione di F1, N1, N2, N3 o G1 che insegna quella competenza, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Gli obiettivi: che cosa saprai fare dopo il capitolo.
3. I prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione si apre con una figura o un esempio svolto su un caso piccolo, come un insieme finito, un intervallo o una funzione a gradini. Poi dà le definizioni, i teoremi con le dimostrazioni complete, e altri esempi. Una dimostrazione più lunga di mezza pagina inizia con il suo piano in pochi passi numerati. Un teorema che il libro enuncia senza dimostrazione lo dice, e indica una fonte. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Gli algoritmi. Ogni capitolo dà algoritmi con programmi nel linguaggio Go. Esempi sono la σ-algebra generata da una famiglia di sottoinsiemi di un insieme finito e l'area di un insieme piano stimata con quadrati diadici. Altri sono la funzione massimale di una successione e la dimensione di un insieme autosimile. I programmi sono nella cartella `examples/N6` del sorgente del libro, con test che confrontano i loro numeri con valori esatti. La maggior parte delle figure del libro è disegnata con i dati di un programma di questo tipo.
6. I riquadri con il titolo «In Lean». Alcuni teoremi del libro sono dimostrati anche in Lean, un programma che controlla ogni passo di una dimostrazione. La libreria di Lean ha una gran parte della teoria della misura, e per questo i riquadri sono molti. Ognuno dà il nome del teorema in Lean e il suo enunciato così come Lean lo legge. Puoi saltarli. Il Capitolo 12 di F1 insegna a leggerle.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Le note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riepilogo.
10. Gli esercizi, su quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più duri, alcuni tratti da articoli di ricerca e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.

## Come leggere

Comincia dalla figura. Prima di leggere una definizione su σ-algebre, prendi un insieme di quattro punti e scrivi la famiglia. Prima di leggere una dimostrazione su una successione di funzioni, disegna tre di quelle funzioni. La maggior parte dei controesempi di questo libro è una gobba che si sposta, una punta che cresce o un altopiano che si allarga, e una figura mostra subito che cosa esclude un teorema.

Chiediti che cosa si rompe se togli un'ipotesi. I teoremi della teoria della misura hanno enunciati brevi con condizioni precise: la misura è σ-finita, le funzioni sono non negative, la successione è dominata. Per ogni condizione il libro dà un esempio in cui il teorema cade senza di essa. Trova l'esempio prima di leggerlo.

Tieni a mente la retta. La maggior parte dei teoremi vale per ogni misura su ogni insieme, ma quasi tutti furono trovati prima per la lunghezza sulla retta. Quando un enunciato sembra astratto, leggilo prima per la misura di Lebesgue su $[0, 1]$, poi per la misura di conteggio sui numeri interi positivi, dove un integrale è la somma di una serie.

## Notazione

Uno spazio di misura è $(X, \mathcal{A}, \mu)$: un insieme $X$, una σ-algebra $\mathcal{A}$ di sottoinsiemi di $X$, e una misura $\mu$ su $\mathcal{A}$. Le lettere $\mu$ e $\nu$ indicano misure; nei volumi di statistica $\mu$ è una media, e in questo libro non lo è mai. La σ-algebra generata da una famiglia $\mathcal{C}$ è $\sigma(\mathcal{C})$, e gli insiemi di Borel di uno spazio $X$ sono $\mathcal{B}(X)$. La misura di Lebesgue su $\mathbb{R}^n$ è $m$, o $m_n$ quando la dimensione conta, e $m^*$ è la misura esterna di Lebesgue. L'integrale di $f$ rispetto a $\mu$ è $\int f \, d\mu$, e rispetto alla misura di Lebesgue si scrive anche $\int f(x) \, dx$. Le parti positiva e negativa di $f$ sono $f^+$ e $f^-$. La norma di $L^p(\mu)$ è $\|f\|_p$, e l'esponente coniugato a $p$ è $p'$, con $1/p + 1/p' = 1$. Per le misure, $\nu \ll \mu$ dice che $\nu$ è assolutamente continua rispetto a $\mu$, $\mu \perp \nu$ dice che sono mutuamente singolari, e $d\nu/d\mu$ è la derivata di Radon-Nikodym. Il prodotto di due misure è $\mu \times \nu$, e la convoluzione di due funzioni è $f * g$. La funzione massimale di $f$ è $Mf$. La misura di Hausdorff $s$-dimensionale è $\mathcal{H}^s$ e la dimensione di Hausdorff di un insieme $E$ è $\dim_H E$. L'espressione «quasi ovunque», scritta q.o., significa «tranne su un insieme di misura nulla». Un riferimento come «N3, Teorema 13.4» indica un enunciato numerato in N3.

## Le cinque parti

La parte I, Capitoli da 1 a 3, costruisce le misure. Il Capitolo 1 mostra dove l'integrale di Riemann si rompe e perché nessuna lunghezza funziona su tutti i sottoinsiemi della retta: l'insieme di Vitali. Il Capitolo 2 introduce le σ-algebre, le misure e il teorema π-λ, che dimostra che due misure sono uguali. Il Capitolo 3 costruisce la misura di Lebesgue con ricoprimenti di intervalli e il criterio di Carathéodory, e le misure di funzioni crescenti nello stesso modo. La parte II, Capitoli da 4 a 6, costruisce l'integrale: funzioni misurabili, l'integrale di Lebesgue rispetto a una misura qualsiasi, e i teoremi di limite di Beppo Levi, Fatou e Lebesgue. La parte III, Capitoli da 7 a 9, dà tre modi di costruire oggetti nuovi a partire dalle misure. Sono i prodotti di misure con i teoremi di Fubini e Tonelli, gli spazi $L^p$, e la derivata di una misura rispetto a un'altra. La parte IV, Capitoli 10 e 11, riguarda la misura in $\mathbb{R}^n$. Il Capitolo 10 dimostra il teorema di differenziazione di Lebesgue, il traguardo del libro, e il Capitolo 11 dimostra la formula di cambio di variabili per ogni funzione integrabile. La parte V, Capitoli 12 e 13, mette le misure su altri spazi: le misure di Radon su uno spazio localmente compatto, costruite dalle forme lineari, e la misura di Hausdorff su uno spazio metrico, che misura insiemi di qualsiasi dimensione.

## Percorsi di lettura

Puoi leggere il libro in ordine. I Capitoli da 1 a 6 sono il nucleo, e ogni percorso comincia da qui. I percorsi qui sotto aggiungono capitoli per il libro che leggerai dopo.

- Per P3, *Teoria della probabilità*: il nucleo, poi i Capitoli 7, 8 e 9, con le loro sezioni di collegamento.
- Per N7, *Analisi funzionale*: il nucleo, poi i Capitoli 7, 8, 9 e 12.
- Per l'analisi armonica e le equazioni alle derivate parziali: il nucleo, poi i Capitoli 7, 8, 10 e 11.
- Per la teoria geometrica della misura e i frattali: il nucleo, poi i Capitoli 7, 8, 10, 11 e 13.
- Un corso di un semestre: i Capitoli da 1 a 8, senza le Sezioni 1.6, 3.6, 6.6 e 8.8.

Alcuni capitoli si chiudono con una sezione che ha «Collegamento» nel titolo. Queste sezioni collegano il capitolo a P1 Probabilità, un libro che non è un prerequisito di questo. Lì dimostriamo i risultati che P1 enuncia e rimanda a questo libro, come l'esistenza della probabilità uniforme su $[0, 1]$ e la legge forte dei grandi numeri. Puoi saltarle, e nessun capitolo successivo le richiede.
