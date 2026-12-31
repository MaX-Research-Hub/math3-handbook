---
title: Come usare questo libro
source: content/G17-geometric-group-theory/00-front/01-g17-how-to-use.md
source_hash: "54f1cd86"
translator: agent
reviewed_by: ""
---

Una macchina ha alcuni pulsanti, e per ogni pulsante c'è uno che lo annulla. La macchina può trovarsi in infiniti stati. Da ogni stato la rete dei pulsanti ha lo stesso aspetto che ha da ogni altro stato. Non puoi aprire la macchina. Premi i pulsanti e conti il numero $b(n)$ di stati raggiungibili con al più $n$ pressioni.

Due esempi mostrano che cosa può accadere. Un contatore per passi verso est e verso nord ha $b(n) = 2n^2 + 2n + 1$, poiché l'ordine dei passi non conta. Prendi una macchina con due pulsanti $a$ e $b$ e i due che li annullano, e supponi che due successioni di pressioni diano lo stesso stato solo se annullandole diventano uguali. Ha $b(n) = 2 \cdot 3^n - 1$.

Ora conti e trovi $b(n) \le 1000\,n^{20}$ per ogni $n \ge 1$. Non sai altro, e non conosci nessuna regola della macchina. Che cosa puoi dire della macchina?

Puoi dire quasi tutto. Gli stati formano un gruppo $G$, e $G$ ha un sottogruppo $N$ di indice finito che è nilpotente. Quindi $N$ è costruito a partire da un numero finito di gruppi abeliani, ognuno dei quali sta nel centro di ciò che resta. Questo è il teorema di Gromov sui gruppi a crescita polinomiale, il traguardo di questo libro. Il numero degli stati è un fatto grossolano sulla dimensione delle palle. Il teorema lo trasforma in un enunciato esatto di algebra. La @fig:g17-chapter-graph mostra gli undici capitoli del libro in quattro parti e il modo in cui dipendono l'uno dall'altro.

::: figure fig:g17-chapter-graph {fig=g17-front-chapter-graph width=0.95}
Gli undici capitoli di questo libro, con titoli brevi, in riquadri per le quattro parti. I Capitoli 1-3, ombreggiati, contengono la dimostrazione del traguardo. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche i capitoli dai quali gli arriva un cammino di frecce. Spesso un capitolo usa solo alcune sezioni di un altro, e i percorsi di lettura qui sotto ne tengono conto. Sono disegnate solo le frecce che non si ricavano da un cammino di altre frecce.
:::

## Perché leggerlo

Scegli un numero finito di generatori di un gruppo. La lunghezza di un elemento è il minimo numero di generatori che lo hanno come prodotto, e così il gruppo diventa uno spazio con una distanza. Un'altra scelta di generatori cambia la distanza, ma solo di un fattore limitato. Ciò che resta è la forma del gruppo da lontano. Questo libro si chiede che cosa dice quella forma sull'algebra.

L'idea è utile in tutti e due i sensi. Un gruppo agisce su uno spazio, come il piano iperbolico, un albero o uno spazio di Hilbert, e lo spazio ti dice qualcosa sul gruppo. Il gruppo fondamentale di una varietà compatta è un gruppo di questo tipo, e conserva la forma a grande scala del rivestimento universale. Le stesse idee danno algoritmi rapidi per le parole, per i grafi sparsi nei quali nessun insieme piccolo di lati stacca una parte grande, e per la suddivisione di una palla in pezzi che formano due palle.

Alla fine del libro potrai:

- disegnare un grafo di Cayley, calcolare lunghezze e palle, leggere le relazioni come lacci;
- decidere nei casi semplici se due gruppi hanno la stessa forma da lontano;
- calcolare la crescita di un gruppo e dimostrare il teorema di Gromov;
- dimostrare che un gruppo è iperbolico, risolvere il suo problema della parola con l'algoritmo di Dehn e trovare sottogruppi liberi con il ping-pong;
- contare le estremità di un gruppo e spezzare un gruppo che ne ha più di una;
- trovare la struttura di un gruppo dalla sua azione su un albero;
- decidere se un gruppo è amenabile, per mezzo di insiemi, di misure o della norma di un operatore;
- dimostrare la proprietà (T) a partire da un grafo finito e costruire espansori da esso;
- usare spazi a curvatura non positiva per trovare punti fissi, assi e tori piatti;
- calcolare con i twist di Dehn su una superficie;
- leggere un gruppo di Artin angolare dal suo grafo.

## A chi è destinato questo libro

Il libro è per studenti del primo anno di un corso di laurea magistrale che conoscono i gruppi, il gruppo fondamentale e gli spazi di Hilbert. È anche per adulti che studiano da autodidatti. A25 Gruppi iperbolici e cubulati, G18 Topologia in bassa dimensione, G30 Reticoli e rigidità e G33 Gruppi di diffeomorfismi partono da qui.

Non ti servono varietà oltre le superfici, gruppi di Lie o probabilità. Ti servono queste parti dei libri precedenti.

- Da A3 Gruppi: i Capitoli 2-4, 7, 8, 10 e 11. I gruppi liberi e le presentazioni nel Capitolo 11 sono usati in ogni capitolo, e i gruppi nilpotenti nel Capitolo 10 servono per il traguardo.
- Da G5 Topologia algebrica: i Capitoli 1-5 per il gruppo fondamentale, i rivestimenti, i prodotti liberi e l'elenco delle superfici compatte. I Capitoli 6 e 11 danno l'omologia e la forma di intersezione, che solo il Capitolo 10 di questo libro usa molto.
- Da G3 Curve e superfici: la Sezione 12.3 sul piano iperbolico, e le Sezioni 9.4 e 10.3 sull'area di triangoli e poligoni.
- Da N7 Analisi funzionale: il Capitolo 2 sugli spazi di Hilbert e il Capitolo 8 sullo spettro. Ti servono anche le Sezioni 3.2, 3.4 e 4.6 sulle norme, gli spazi duali e la separazione di insiemi convessi. Le Sezioni 11.3, 11.5 e 11.6 danno le algebre di operatori e le funzioni di un operatore. I Capitoli 3, 7 e 8 di questo libro le usano, e gli altri capitoli hanno bisogno di poco di N7.
- Da N6 Misura: la Sezione 1.6 sugli insiemi paradossali, e le Sezioni 12.4 e 12.5 sulle misure da funzionali.
- Da F3 Teoria degli insiemi: gli ultrafiltri nella Sezione 9.2, per una sezione del Capitolo 2.

Le premesse di questo libro comprendono anche A1, A2, A4, F1, G1, N1, N2 e N3, e i volumi scolastici. Fai prima il test @sec:g17-are-you-ready. Richiede circa 60 minuti. Ogni risposta indica la sezione che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Un'idea si vede prima sulla griglia $\mathbb{Z}^2$, nel gruppo libero $F_2$ e nel gruppo di Heisenberg intero. Poi vengono le definizioni, i teoremi con le loro dimostrazioni e altri esempi. Una dimostrazione lunga comincia con il suo piano in parole. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Ogni capitolo dà algoritmi con programmi nel linguaggio Go. Uno di essi è l'algoritmo di Dehn. Altri contano le sfere di un gruppo, riducono una parola in un prodotto amalgamato, o trovano il gap dello spettro di un grafo finito. I programmi sono nella cartella `examples/G17` del codice sorgente del libro, con test che confrontano i loro numeri con valori esatti.
6. Lean. Lean è un programma al calcolatore che controlla ogni passo di una dimostrazione. La sua libreria Mathlib contiene la metrica delle parole, i gruppi liberi, i prodotti amalgamato, gli estensioni HNN, le estremità di un grafo e le successioni di Følner. Non contiene quasi-isometrie, gruppi iperbolici né la proprietà (T), quindi la maggior parte dei teoremi di questo libro attende ancora una dimostrazione formale. Ogni capitolo ha un esercizio in Lean. F1, Capitolo 12 insegna a leggere Lean.
7. «Controlla se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove esse conducono nella matematica successiva e gli altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro gradini. Una stella (★) segna un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) segnano problemi più difficili, molti dei quali tratti dagli articoli originali. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.

Il traguardo ha una dimostrazione completa. Alcuni altri teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni richiederebbero un libro a parte. Esempi sono il teorema di Nielsen e Thurston sulle superfici nel Capitolo 10 e il teorema di Agol nel Capitolo 11. Il testo li contrassegna tutti e dice dove trovare la loro dimostrazione. Quando un risultato successivo si appoggia a un teorema enunciato senza dimostrazione, il testo lo dice pure.

## Come leggere

Leggi con una matita in mano e disegna. La maggior parte delle idee di questo libro sono figure di un grafo con lunghezze, e una dimostrazione è spesso un cammino in una di queste figure.

Per ogni proprietà di un gruppo, poni tre domande.

Prima: dipende dai generatori? La lunghezza di un elemento sì. Il grado della crescita no.

Seconda: la vedi da lontano? Due gruppi quasi-isometrici hanno lo stesso aspetto da lontano. Ogni capitolo dice quali delle sue proprietà sono comuni a due gruppi di questo tipo.

Terza: che cosa dice di un sottogruppo di indice finito? Un sottogruppo di questo tipo ha la stessa forma di tutto il gruppo. Per questo molti teoremi di questo libro trovano un buon sottogruppo di indice finito, non un buon gruppo.

Alcuni gruppi tornano in molti capitoli. Prova ogni nuovo teorema su di essi.

- La griglia $\mathbb{Z}^2$, che è piatta.
- Il gruppo libero $F_2$, il cui grafo di Cayley è un albero.
- Il gruppo di Heisenberg intero $H(\mathbb{Z})$, il gruppo delle matrici intere di ordine 3 con $1$ sulla diagonale e $0$ sotto. Le sue palle crescono come $n^4$, benché abbia solo tre coordinate.
- Il gruppo del lampionaio $L_2 = \mathbb{Z}/2 \wr \mathbb{Z}$. Pensa a un uomo che cammina lungo una strada e accende e spegne le lampade.
- Il gruppo $BS(1, 2) = \langle a, t \mid tat^{-1} = a^2 \rangle$, in cui l'elemento $a^{2^n}$ ha lunghezza circa $2n$.
- Il gruppo fondamentale della superficie orientabile chiusa di genere 2, che da lontano ha l'aspetto del piano iperbolico.

## Notazione

$G$ è un gruppo e $S$ un insieme finito di generatori. $|g|$ è la lunghezza di parola di $g$, e $d(g, h) = |g^{-1}h|$ è la metrica delle parole. $\mathrm{Cay}(G, S)$ è il grafo di Cayley, con un lato da $x$ a $xs$ per ogni $s$ in $S$. $B(n)$ è la palla di raggio $n$ attorno a 1, e $b(n)$ è il numero dei suoi elementi. $F_n$ è il gruppo libero di rango $n$, e $a$ e $b$ sono i generatori di $F_2$.

Tre convenzioni valgono in tutto il libro. I gruppi agiscono a sinistra. Un cammino nel grafo di Cayley che comincia in $g$ e legge la parola $w$ finisce in $gw$. Il commutatore è $[x, y] = xyx^{-1}y^{-1}$, come in A3. I libri divergono su tutti e tre i punti.

Una quasi-isometria ha due costanti $L \ge 1$ e $C \ge 0$. $\delta$ è la costante di uno spazio iperbolico, e $\partial X$ è il suo bordo. Per un insieme $A$ di vertici, $\partial A$ è l'insieme dei lati che escono da $A$. $A *_C B$ è un prodotto amalgamato. L'operatore di media, scritto anche $A$, manda una funzione $f$ su $G$ nella funzione il cui valore in $x$ è la media dei numeri $f(xs)$ per $s$ in $S$. $S_g$ è la superficie orientabile chiusa di genere $g$, e $T_a$ è il twist di Dehn lungo una curva $a$. Un riferimento come «G5, Sezione 4.6» indica una sezione di G5.

## Le quattro parti

La Parte I, Capitoli 1-3, trasforma un gruppo in uno spazio. Il Capitolo 1 definisce la metrica delle parole e studia le relazioni come lacci. Il Capitolo 2 dice quando due spazi hanno la stessa forma da lontano, e dimostra che un gruppo ha la forma di ognuno dei buoni spazi su cui agisce. Il Capitolo 3 conta gli elementi delle palle e dimostra il traguardo.

La Parte II, Capitoli 4-6, riguarda i gruppi che sembrano alberi. Nel Capitolo 4 i triangoli di un gruppo sono sottili, come nel piano iperbolico. Il Capitolo 5 conta i modi di andare all'infinito, e trova un albero su cui agisce un gruppo con molte estremità. Il Capitolo 6 legge la struttura di un gruppo dalla sua azione su un albero.

La Parte III, Capitoli 7 e 8, usa l'analisi sui gruppi. Il Capitolo 7 studia i gruppi amenabili, nei quali alcuni insiemi finiti hanno un bordo piccolo rispetto alla loro dimensione. Il Capitolo 8 studia la proprietà (T), che sta all'altro estremo: un gruppo infinito con questa proprietà non è mai amenabile. I suoi quozienti finiti sono espansori.

La Parte IV, Capitoli 9-11, riguarda la curvatura non positiva e le superfici. Il Capitolo 9 definisce la curvatura non positiva con i triangoli, senza nessuna derivata. Il Capitolo 10 studia le applicazioni di una superficie in sé a meno di isotopia. Il Capitolo 11 incolla cubi, e trova gruppi i cui sottogruppi si possono leggere da un grafo finito.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi. Ognuno contiene le sezioni che servono alle sue definizioni e alle sue dimostrazioni, e il programma della @fig:g17-chapter-graph lo controlla sezione per sezione. Alcuni esempi e osservazioni citano altre sezioni, e puoi saltarli.

- Il traguardo: le Sezioni 1.1-1.4, 1.6, 1.7, 2.1, 2.2 e 3.1-3.8.
- Il percorso verso A25 Gruppi iperbolici e cubulati: i Capitoli 1, 2, 4, 5, 6, 9 e 11.
- Il percorso verso G18 Topologia in bassa dimensione: i Capitoli 1, 2, 4, 5, 6 e 10.
- Il percorso verso G30 Reticoli e rigidità: i Capitoli 1-3, le Sezioni 5.1-5.7 e 6.1-6.8, e i Capitoli 7-9.
- Il percorso verso G33 Gruppi di diffeomorfismi: i Capitoli 1 e 2, le Sezioni 4.1-4.6 e 6.1-6.6, e il Capitolo 10.
- Gruppi su alberi: i Capitoli 1, 2, 5 e 6.
- Analisi sui gruppi: le Sezioni 1.1-1.4, 1.6-1.8, 2.1, 2.2, 3.1-3.5 e 3.9, e il Capitolo 7. Poi le Sezioni 6.1-6.6 e 6.8, e il Capitolo 8.
- Un corso di un semestre: il Capitolo 1, e le Sezioni 2.1-2.6, 3.1-3.4 e 3.9. Poi le Sezioni 4.1-4.6, 5.1-5.4, 6.1-6.6 e 7.1-7.5.
