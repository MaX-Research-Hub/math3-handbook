---
title: Come usare questo libro
source: content/C8-classical-mechanics/00-front/01-c8-how-to-use.md
source_hash: "059c4fc7"
translator: agent
reviewed_by: ""
---

Lancia un sasso con velocità 1.2 perpendicolarmente alla retta che porta a una stella di massa $M$, dalla distanza 1, in unità con $GM = 1$. Il sasso non sfugge. La sua energia è $1.2^2/2 - 1 = -0.28$, quindi si muove su un'ellisse con la stella in un fuoco. L'ellisse ha semiasse maggiore 1.785714 ed eccentricità 0.44, e il sasso ritorna dopo il tempo 14.9933. Perché un'ellisse, e perché l'orbita si chiude? N4 sa integrare le equazioni del moto, e i numeri coincidono con l'ellisse fino a molte cifre. Non sa però dire perché. Questo libro risponde con la geometria delle equazioni. Le leggi del moto sono equazioni su varietà, una simmetria dà una quantità conservata, e un numero sufficiente di quantità conservate costringe il moto su un toro, dove è regolare. La @fig:c8-chapter-graph mostra gli undici capitoli del libro e il modo in cui dipendono l'uno dall'altro.

::: figure fig:c8-chapter-graph {fig=c8-front-chapter-graph width=0.95}
Gli undici capitoli di questo libro in quattro parti, con titoli brevi. Le caselle di ogni parte condividono un colore. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche tutti i capitoli dai quali lo raggiunge un cammino di frecce piene. Dopo una freccia tratteggiata serve solo ciò che usano le sezioni indicate. Una freccia tratteggiata dice che si usano solo alcune sezioni. Il Capitolo 9 usa le Sezioni 8.1-8.3, e il Capitolo 10 usa le Sezioni 9.1-9.4. Il Capitolo 9 usa anche i Capitoli 1 e 3.
:::

## Perché leggerlo

La meccanica classica è la parte più antica della fisica matematica ed è ancora una fonte di nuova matematica. Le leggi di Newton danno il moto di punti come equazioni differenziali. Lagrange scrisse queste equazioni in qualsiasi coordinate adatte ai vincoli, e Hamilton le scrisse con i momenti coniugati al posto delle velocità. Nel linguaggio di G4, le equazioni di Lagrange vivono sul fibrato tangente $TQ$ della varietà delle posizioni. Le equazioni di Hamilton sono il flusso di un campo vettoriale hamiltoniano sul fibrato cotangente $T^*Q$. Ogni passaggio rende più visibile la struttura. Una simmetria del sistema dà una quantità conservata, per il teorema di Noether. Le quantità conservate con parentesi di Poisson nulle spezzano lo spazio delle fasi in tori, per il teorema di Liouville-Arnold, la pietra miliare di questo libro. Su ogni toro il moto è quasiperiodico. Una piccola modifica del sistema distrugge alcuni tori e ne conserva la maggior parte, come dice il teorema KAM. Così la stessa forma canonica spiega perché alcuni moti sono regolari e altri no.

Alla fine del libro potrai:

- scrivere le equazioni di Newton per un sistema di punti, dimostrare le leggi di conservazione della quantità di moto, del momento angolare e dell'energia, e risolvere il problema di Keplero con il vettore di Runge-Lenz;
- costruire lo spazio delle configurazioni di un sistema vincolato come varietà $Q$, scrivere la sua lagrangiana su $TQ$ e ricavare le equazioni di Lagrange dal principio di d'Alembert;
- ricavare l'equazione di Eulero-Lagrange, usare il principio di Hamilton e il principio di Maupertuis, e leggere il moto libero come moto lungo i cammini più corti di una metrica;
- trovare i modi normali e le pulsazioni proprie di un sistema vicino a un equilibrio stabile, e verificare la risonanza parametrica con la traccia di Floquet;
- trovare l'integrale che una simmetria a un parametro dà per il teorema di Noether, e calcolare l'applicazione momento di un'azione di un gruppo di Lie;
- scrivere le equazioni di Eulero di un corpo rigido, disegnare le sue polodie e dimostrare quali rotazioni stazionarie sono stabili;
- passare da una lagrangiana a una funzione hamiltoniana con l'applicazione di Legendre, scrivere le equazioni di Hamilton come campo vettoriale hamiltoniano, e dimostrare il teorema di Liouville e il teorema di ricorrenza di Poincaré;
- calcolare parentesi di Poisson, verificare se un cambio di variabili è canonico, e spiegare perché gli integratori simplettici tengono limitato l'errore di energia;
- risolvere l'equazione di Hamilton-Jacobi per separazione delle variabili, e risolvere una seconda volta il problema di Keplero;
- dimostrare il teorema di Liouville-Arnold e calcolare le variabili azione-angolo dell'oscillatore, del pendolo e del problema di Keplero;
- usare il metodo della media, spiegare i piccoli divisori, enunciare il teorema KAM e leggere i ritratti di fase del rotore a colpi.

## A chi è rivolto questo libro

Il libro è per studenti del quarto anno universitario che hanno finito N4 Equazioni differenziali ordinarie e G4 Varietà. Non serve aver studiato fisica. Il Capitolo 1 parte dalle equazioni di Newton, scritte come un sistema di N4. È adatto anche agli adulti che studiano da autodidatti. Puoi studiare con amici o in un gruppo, eseguire i programmi insieme e confrontare i numeri. C14 Meccanica quantistica e C18 Meccanica dei continui e campi partono da questo libro, e chi legge G16 Geometria simplettica spesso lo legge prima.

Da N4 ti servono i Capitoli 1-5 e 9-12. Contengono il flusso di un sistema autonomo, le sue orbite e i suoi primi integrali, la dipendenza liscia dal dato iniziale e la formula di Liouville. Contengono anche i sistemi lineari nel piano, la teoria di Floquet e l'equazione di Hill. I capitoli successivi contengono la linearizzazione in un equilibrio, la stabilità di Ljapunov, i sistemi hamiltoniani in $\mathbb{R}^{2m}$, i sistemi conservativi nel piano, le orbite periodiche e l'applicazione di Poincaré.

Da G4 ti servono i Capitoli 1-3, 5 e 7-12. Contengono le varietà e gli insiemi di livello regolari, con $SO(3)$ come esempio, e i fibrati tangente e cotangente. Contengono anche campi vettoriali, flussi e parentesi di Lie, metriche riemanniane e derivata di Lie. Vengono infine le forme differenziali con la formula di Cartan, la forma simplettica canonica di un fibrato cotangente, il teorema di Stokes, la coomologia de Rham, il teorema di Frobenius e i gruppi di Lie.

La chiusura di questo libro contiene anche A1, A2, F1, F3, G1, N1, N2, N3 e i volumi scolastici. Da N2 ti servono i moltiplicatori di Lagrange, i campi conservativi, il criterio della derivata seconda, il centro di massa e il momento d'inerzia. Da A1 ti servono il prodotto vettoriale, il teorema spettrale e il quoziente di Rayleigh. Da A2 ti servono le basi simplettiche di una forma alternata. N10 Sistemi dinamici, G3 Curve e superfici e C1 Analisi numerica non sono nella chiusura. Molti lettori li hanno già incontrati, e i Capitoli 3, 7, 8 e 11 si concludono con una sezione di collegamento a essi. Puoi saltare queste sezioni di collegamento. Prima fai il test della @sec:c8-are-you-ready. Ci vogliono circa 45 minuti. Ogni risposta indica la sezione di N4, G4, N2, A1 o A2 che insegna quell'argomento. La @sec:c8-recall elenca ciò che il libro riprende dai volumi precedenti.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e una domanda iniziale su uno dei sistemi che ricorrono, per esempio perché un libro lanciato in aria attorno al suo asse intermedio si capovolge. Il capitolo calcola una risposta su quel sistema prima di enunciare un teorema.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di quelli precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi svolti. Una dimostrazione lunga comincia con il suo piano in passi numerati, e la dimostrazione segue il piano.
5. Programmi. Ogni capitolo ha un pacchetto nel linguaggio Go, nella cartella `examples/C8` del sorgente del libro, con test che lo verificano. Ogni capitolo ha anche 9 o 10 figure, ognuna disegnata da un programma.
6. «Mettiti alla prova» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
8. Un riepilogo.
9. Diciotto esercizi su una scala di quattro livelli, e venti nel Capitolo 10. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta del metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli classici. Un esercizio ti chiede di calcolare con il programma del capitolo, e uno ti chiede di scrivere una dimostrazione in Lean. Ogni esercizio ha una soluzione o un suggerimento.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni richiedono più di quanto questo libro può contenere. Il teorema di Darboux nel Capitolo 8 e il teorema KAM nel Capitolo 11 sono tra questi. Il Capitolo 8 dimostra i casi lineare e piano del teorema di Darboux. Il testo contrassegna ognuno di questi teoremi, dice dove trovarne la dimostrazione e lo verifica su un sistema ricorrente.

Lean è un programma al computer che controlla ogni passo di una dimostrazione, e F1, Capitolo 12 insegna a leggerlo. La libreria Lean Mathlib ha il gruppo simplettico delle matrici, i flussi delle equazioni differenziali, le curve integrali e le parentesi di Lie sulle varietà, i gruppi di Lie e la ricorrenza di Poincaré per le applicazioni che conservano una misura. Non ha la meccanica lagrangiana o hamiltoniana, le parentesi di Poisson di funzioni su una varietà simplettica, il teorema di Noether e il teorema di Liouville-Arnold. Quindi gli esercizi in Lean di questo libro lavorano con matrici, derivate e integrali.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere la dimostrazione di un teorema, calcola ciò che afferma su uno dei sistemi ricorrenti, a mano o con il programma del capitolo. Dopo aver letto la dimostrazione, chiudi il libro e riscrivila con parole tue.

Il libro segue quattro regole.

- Gli stessi sistemi attraversano tutto il libro, e ogni capitolo li incontra prima di incontrare un teorema. Sono il pendolo $H = p^2/2 - \cos q$, l'oscillatore armonico, l'orbita di Keplero qui sopra, il pendolo doppio, il corpo rigido libero e il pendolo sferico. La @sec:c8-recall descrive ognuno di loro. Il Capitolo 4 aggiunge una catena di masse e un modello lineare dell'anidride carbonica, e il Capitolo 11 aggiunge il rotore a colpi.
- Un moto calcolato o un'immagine viene prima di ogni passo astratto. Ogni definizione è prima osservata su uno dei sistemi ricorrenti, e ogni teorema è seguito da una verifica su uno di essi.
- Ogni numero che il testo stampa è ricalcolato da un programma Go, così puoi ricalcolarlo anche tu.
- Ogni capitolo ha 9 o 10 figure, ognuna disegnata da un programma nella cartella `figs/C8`. Ogni programma delle figure verifica un fatto che la figura mostra, come una quantità conservata, un periodo, un'area o una pulsazione.

Puoi verificare subito alcuni numeri del libro. L'orbita di Keplero qui sopra si avvicina alla stella fino alla distanza 1 e se ne allontana fino a 2.571429. Il pendolo con ampiezza $\pi/2$ ha periodo 7.416299, contro $2\pi = 6.283185$ dell'oscillatore lineare. Il pendolo doppio con masse e lunghezze uguali e $g/l = 1$ ha pulsazioni proprie 0.765367 e 1.847759, le radici di $\nu^2 = 2 \mp \sqrt{2}$. Il pendolo sulla sua separatrice ha azione $8/\pi = 2.546479$.

Esegui il programma di un capitolo dopo aver svolto a mano un caso piccolo. Poi confronta i tuoi numeri con quelli del programma. Se un'energia che dovrebbe essere costante deriva, il passo è troppo grande oppure le equazioni sono sbagliate.

## Notazione

$Q$ è la varietà delle configurazioni, di dimensione $n$, con coordinate locali $q = (q^1, \dots, q^n)$. $TQ$ è il suo fibrato tangente, con velocità $v = q'$, e $T^*Q$ è il suo fibrato cotangente, con momenti $p = (p_1, \dots, p_n)$. $L(q, v, t)$ è una lagrangiana e $H(q, p, t)$ una funzione hamiltoniana. $E$ è l'energia, $T$ l'energia cinetica e $U$ l'energia potenziale, che N4 scrive $V$. $M$ è il vettore quantità di moto, $A$ il vettore di Runge-Lenz e $m$ una massa. L'applicazione di Legendre è $FL \colon TQ \to T^*Q$.

La forma tautologica è $\lambda = \sum p_i \, dq^i$, e la forma simplettica è $\omega = -d\lambda = \sum dq^i \wedge dp_i$, come in G4, Sezione 8.8. Il campo vettoriale hamiltoniano $X_H$ è determinato da $i_{X_H} \omega = dH$. Questo dà $q' = \partial H/\partial p$ e $p' = -\partial H/\partial q$, con il segno di N4. La matrice $J$ ha blocchi $0, I$ nella prima riga e $-I, 0$ nella seconda, come $J_m$ in A2. La parentesi di Poisson è
$$\{f, g\} = \sum_{i=1}^n \left( \frac{\partial f}{\partial q^i} \frac{\partial g}{\partial p_i} - \frac{\partial f}{\partial p_i} \frac{\partial g}{\partial q^i} \right).$$
Quindi $df/dt = \{f, H\}$ lungo un moto, e $[X_f, X_g] = -X_{\{f, g\}}$ per i campi.

Il flusso di un campo è $\varphi_t$, come in N4; G4 scrive $\theta_t$. $R(t)$ è una rotazione, $\mathbb{I}$ è il tensore d'inerzia con i momenti principali $I_1$, $I_2$, $I_3$, e $\Omega$ è la velocità angolare nel corpo. Nei Capitoli 10 e 11, $I = (I_1, \dots, I_n)$ sono variabili azione, $\varphi$ sono variabili angolo e $\nu(I)$ è il vettore delle pulsazioni. Il simbolo nudo $\omega$ significa sempre la forma simplettica, per cui le pulsazioni si scrivono $\nu$; sono sempre pulsazioni angolari, cioè le pulsazioni dei libri di fisica. $S$ è una funzione generatrice o la funzione di Hamilton-Jacobi. Un riferimento come «G4, Teorema 8.8» indica un risultato di G4.

## Le quattro parti

La Parte I, Capitoli 1-3, è la meccanica newtoniana e lagrangiana. Il Capitolo 1 scrive le equazioni di Newton come un sistema di N4, dimostra le leggi di conservazione, e risolve il problema dei due corpi e il problema di Keplero, con il vettore di Runge-Lenz e l'equazione di Keplero. Il Capitolo 2 fa delle posizioni di un sistema vincolato una varietà $Q$, ricava le equazioni di Lagrange su $TQ$ dal principio di d'Alembert, e tratta i sistemi di riferimento in rotazione e le forze magnetiche. Il Capitolo 3 ricava l'equazione di Eulero-Lagrange dalla prima variazione, dimostra il principio di Hamilton, e mostra che il moto libero rende stazionaria la lunghezza, come dice il principio di Maupertuis.

La Parte II, Capitoli 4-6, riguarda le oscillazioni, le simmetrie e i corpi rigidi. Il Capitolo 4 trova i modi normali vicino a un equilibrio stabile e tratta le oscillazioni forzate e la risonanza parametrica. Il Capitolo 5 dimostra il teorema di Noether per le azioni di gruppi di Lie su $Q$, costruisce le applicazioni momento, e riduce un sistema per una coordinata ciclica. Il Capitolo 6 colloca un corpo rigido su $SO(3)$, dimostra le equazioni di Eulero, risolve il moto di Eulero-Poinsot, e tratta la trottola simmetrica pesante.

La Parte III, Capitoli 7-9, è la meccanica hamiltoniana. Il Capitolo 7 passa a $T^*Q$ con l'applicazione di Legendre, scrive le equazioni di Hamilton nella forma canonica, e dimostra il teorema di Liouville e il teorema di ricorrenza di Poincaré. Il Capitolo 8 studia le trasformazioni canoniche e le parentesi di Poisson, enuncia il teorema di Darboux, e costruisce integratori simplettici. Il Capitolo 9 costruisce le funzioni generatrici, risolve l'equazione di Hamilton-Jacobi per separazione delle variabili, e tratta il problema di Keplero e il problema dei due centri fissi.

La Parte IV, Capitoli 10 e 11, riguarda i sistemi integrabili e le perturbazioni. Il Capitolo 10 dimostra il teorema di Liouville-Arnold, la pietra miliare del libro, e costruisce le variabili azione-angolo per l'oscillatore, il pendolo e il problema di Keplero. Il Capitolo 11 tratta il metodo della media e gli invarianti adiabatici, spiega i piccoli divisori, enuncia il teorema KAM, e studia il rotore a colpi.

## Cammini di lettura

Puoi leggere il libro in ordine. I cammini qui sotto sono più brevi, e ognuno porta a un gruppo di libri successivi. Il programma della @fig:c8-chapter-graph verifica che ogni cammino contenga tutti i capitoli che i suoi capitoli usano.

- Il nucleo, per ogni lettore: i Capitoli 1-3.
- Il cammino lagrangiano: il nucleo, poi i Capitoli 4, 5 e 6.
- Il cammino hamiltoniano: i Capitoli 1 e 2, le Sezioni 3.1-3.3, il Capitolo 7, le Sezioni 8.1-8.3 e 9.1-9.4, e il Capitolo 10. Prima della Sezione 9.3 leggi la definizione di azione nella Sezione 3.4 e quella di azione ridotta nella Sezione 3.7.
- Il cammino verso la pietra miliare: i Capitoli 1, 2, 3, 5, 7 e 8, le Sezioni 9.1-9.4, e il Capitolo 10. La Sezione 8.4 usa l'applicazione momento del Capitolo 5.
- Il cammino verso C14 Meccanica quantistica: lo stesso che porta alla pietra miliare. C14 usa la funzione hamiltoniana, le parentesi di Poisson, l'applicazione momento di $SO(3)$ e le variabili azione.
- Il cammino verso C18 Meccanica dei continui e campi: i Capitoli 1-5 e 7.
- Il cammino verso G16 Geometria simplettica: il cammino verso la pietra miliare, poi il Capitolo 6. Il corpo rigido libero del Capitolo 6 è un primo esempio di riduzione per una simmetria, argomento di G16.
- Un corso di un semestre: i Capitoli 1-5 e 7, con le Sezioni 8.1-8.3.
