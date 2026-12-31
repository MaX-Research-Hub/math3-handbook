---
title: Come usare questo libro
source: content/G7-algebraic-varieties/00-front/01-g7-how-to-use.md
source_hash: "8802a187"
translator: agent
reviewed_by: ""
---

L'equazione $x^3 + y^3 + z^3 + 1 = 0$ definisce una superficie nello spazio. La superficie è curva, ma contiene delle rette. Poni $y = -x$ e $z = -1$. Allora il primo membro è $x^3 - x^3 - 1 + 1 = 0$ per ogni $x$, quindi tutti i punti $(t, -t, -1)$ stanno sulla superficie, e formano una retta. I quattro termini si possono accoppiare in altri due modi, e questo dà altre due rette. Sui numeri reali non ce ne sono altre.

Sui numeri complessi ce ne sono di più. Siano $\omega$ e $\omega'$ radici terze dell'unità. Allora $y = -\omega x$, $z = -\omega'$ è di nuovo una retta sulla superficie. Ci sono nove scelte di $\omega$ e $\omega'$ e tre modi di accoppiare i termini, quindi la superficie ha 27 rette. Ora cambia un po' i coefficienti dell'equazione. La superficie si piega e le rette si spostano, ma nello spazio proiettivo il loro numero è di nuovo esattamente 27. Nel 1849 Cayley e Salmon dimostrarono che ogni superficie cubica liscia ha esattamente 27 rette, qualunque sia la sua equazione.

Per dimostrarlo devi sapere che cosa significa «liscia» quando non ci sono limiti, solo algebra. Devi aggiungere i punti all'infinito e trattare tutte le rette dello spazio come i punti di una nuova varietà. Devi anche conoscere la dimensione di un insieme di soluzioni prima di conoscere le soluzioni. Questo libro costruisce questi strumenti e dimostra il teorema nel Capitolo 11. La @fig:g7-chapter-graph mostra i dodici capitoli del libro in quattro parti e come dipendono l'uno dall'altro.

::: figure fig:g7-chapter-graph {fig=g7-front-chapter-graph width=0.95}
I dodici capitoli di questo libro, con titoli brevi, in riquadri per le quattro parti. I capitoli 1-5, 10 e 11, in grigio, contengono la dimostrazione del risultato principale. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche ogni capitolo dal quale arriva un cammino di frecce, quindi il Capitolo 12 usa i capitoli 1-8. Un capitolo spesso usa solo poche sezioni di un capitolo che utilizza, e i percorsi di lettura qui sotto tengono conto di questo. Sono disegnate solo le frecce che nessun altro cammino di frecce già fornisce.
:::

## Perché leggerlo

Un sistema di equazioni polinomiali ha un insieme di soluzioni, e questo insieme è un oggetto geometrico: un insieme di punti, una curva, una superficie o qualcosa di dimensione superiore. Un insieme così si chiama varietà. L'algebra lineare risponde a ogni domanda sulle equazioni lineari, ma già un'equazione di grado 3 in due incognite può essere difficile. La geometria algebrica chiede la forma dell'insieme di tutte le soluzioni. Quante componenti ha? Qual è la sua dimensione? Dove è liscia? Esiste una formula che elenca i suoi punti? Contiene una retta?

Il metodo è studiare una varietà attraverso le funzioni su di essa. Su una varietà affine queste funzioni formano un anello, e A7 Algebra commutativa ha dimostrato teoremi forti su anelli di questo tipo. Questo libro trasforma i teoremi in geometria. Un ideale primo diventa una curva o una superficie, una localizzazione diventa un pezzetto piccolo di una varietà e la dimensione di Krull diventa la dimensione che vedi. Nessun passo richiede limiti, quindi la maggior parte dei risultati vale su ogni campo algebricamente chiuso, anche sulla chiusura algebrica di un campo finito. Qualche risultato richiede una condizione sulla caratteristica, e il testo lo dice.

Il risultato principale del libro è il teorema di Cayley e Salmon: ogni superficie cubica liscia nello spazio proiettivo complesso di dimensione 3 contiene esattamente 27 rette. La dimostrazione usa lo spazio di tutte le rette, il teorema sulla dimensione delle fibre e la liscezza della superficie, e funziona su ogni campo algebricamente chiuso.

Alla fine del libro potrai:

- passare da un sistema di equazioni al suo ideale, al suo insieme di punti e al suo anello di funzioni;
- chiudere una varietà affine nello spazio proiettivo e trovare i suoi punti all'infinito;
- decidere dove un'applicazione razionale è definita e dimostrare che due varietà sono birazionali oppure non sono isomorfe;
- trovare la dimensione di una varietà dal suo campo di funzioni, dalle sue fibre e dalle sue equazioni;
- trovare i punti singolari di una varietà e le rette tangenti a una curva piana in ognuno di essi;
- calcolare il numero di intersezione di due curve piane in un punto e usare il teorema di Bézout;
- calcolare il genere di una curva piana e trovare le funzioni con poli assegnati con il teorema di Riemann-Roch;
- risolvere le singolarità di una curva piana con lo scoppiamento di punti;
- usare la grassmanniana per contare le rette che incontrano rette assegnate e per trovare rette su una superficie;
- trovare le 27 rette di una superficie cubica liscia e descrivere quali di esse si incontrano;
- costruire una varietà per incollamento e dire che cosa aggiunge il linguaggio degli schemi.

## A chi è rivolto questo libro

Il libro è per studenti del quarto anno universitario che hanno finito A7 Algebra commutativa e G1 Topologia. È anche per adulti che studiano da soli, con amici o in un gruppo di studio. Sette libri successivi partono da questo: G13 Teoria degli schemi, A11 Gruppi algebrici, G29 Singolarità, A28 Rango tensoriale, A30 Algebre ammasso, C32 Programmazione semidefinita e somme di quadrati e F18 O-minimalità e geometria diofantea.

Non ti servono varietà, fasci, categorie, analisi complessa o geometria proiettiva. Ti servono queste parti dei libri precedenti.

- Da A7: il suo percorso verso questo libro. Sono i capitoli 1-9, le sezioni 10.1-10.3 e il capitolo 11. Leggi anche le sezioni 10.4 e 10.5 sui domini di Dedekind, per il Capitolo 8. Questi capitoli danno lo spettro primo, la localizzazione, le estensioni intere, il Nullstellensatz, la normalizzazione di Noether, il teorema dell'ideale principale di Krull, le funzioni di Hilbert, gli anelli di valutazione discreta e gli anelli locali regolari.
- Da G1: i capitoli 1-4 e le sezioni 5.1 e 5.2. Danno le topologie, le applicazioni continue, i sottospazi e i prodotti, gli spazi connessi, gli spazi compatti e gli spazi di Hausdorff.
- Da A5: il capitolo 1 per il grado di un'estensione, il capitolo 2 per il risultante, il capitolo 4 per le estensioni separabili e il teorema dell'elemento primitivo. Leggi anche la sezione 5.1 sui campi finiti, la sezione 10.1 sul discriminante e il capitolo 11 sul grado di trascendenza e il teorema di Lüroth.
- Da A4: i capitoli 1-7 e 9-11. Danno gli ideali e i quozienti, la fattorizzazione unica negli anelli polinomiali, il teorema cinese dei resti, le forme normali di Smith e di Jordan e il teorema di base di Hilbert con le prime varietà.
- Da A6: il capitolo 5 sui prodotti tensoriali di algebre, le sezioni 9.3 e 9.4 sulla lunghezza di un modulo e la sezione 12.3 sul lemma di Nakayama.
- Da A2: la sezione 2.2 sugli spazi quoziente, le sezioni 3.1-3.4 sugli spazi duali e il capitolo 10 sulle forme quadratiche. Leggi anche il capitolo 11 sui prodotti tensoriali e le sezioni 12.1-12.5 sulle potenze esteriori e le coordinate di Plücker.
- Da A3: le azioni di gruppi del capitolo 4, per i capitoli 11 e 12.

La chiusura di questo libro comprende anche A1, F1, F3, N1 e N3, e i volumi scolastici tranne S22. Fai prima il test della @sec:g7-are-you-ready. Servono circa 45 minuti. Ogni risposta indica la sezione che insegna quell'abilità, quindi una risposta sbagliata ti dice che cosa leggere prima di iniziare. La @sec:g7-recall elenca ciò che il libro richiama dai volumi precedenti.

## Come si sviluppa un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e una domanda su una curva o una superficie, a cui il capitolo risponde.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Una nuova idea si vede prima su una curva o una superficie che puoi disegnare. Poi vengono le definizioni, i teoremi con dimostrazioni complete e altri esempi. Una dimostrazione lunga inizia con il suo piano in passi numerati, e la dimostrazione segue il piano. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Ogni capitolo dà algoritmi con programmi nel linguaggio Go. Esempi: la conica per cinque punti, il numero di intersezione di due curve, l'albero degli scoppiamenti di un punto singolare e le rette di una superficie cubica su un campo finito. I programmi sono nella cartella `examples/G7` del codice sorgente del libro, con test che controllano i loro numeri.
6. Lean. Lean è un programma al calcolatore che controlla ogni passo di una dimostrazione. La sua libreria Mathlib contiene il Nullstellensatz, la dimensione di Krull, gli anelli locali regolari e gli schemi. Non ha il teorema di Bézout per le curve piane, non ha il teorema di Riemann-Roch e non ha superfici cubiche, quindi molti teoremi di questo libro aspettano ancora una dimostrazione formale. Ogni capitolo ha un esercizio in Lean. Il capitolo 12 di F1 insegna a leggere Lean.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva e altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro passi. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.

Qualche teorema è enunciato senza dimostrazione, perché la sua dimostrazione richiede gli strumenti dei libri successivi. Il teorema di Hironaka sulla risoluzione delle singolarità e il teorema di Lang e Weil sul numero di punti su un campo finito sono due esempi. Il testo contrassegna ognuno di essi e dice dove trovare la sua dimostrazione. Tre capitoli finiscono con una sezione il cui titolo inizia con «Collegamento». Mostra dove il capitolo incontra un libro fuori dalla chiusura. Questi libri sono G4 Varietà, G6 Superfici di Riemann e G13 Teoria degli schemi. Nessuna sezione successiva di questo libro usa una sezione di questo tipo.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovarne l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Disegna i punti reali di ogni curva e superficie, poi chiedi che cosa nasconde il disegno. La circonferenza $x^2 + y^2 = 1$ e la curva $x^2 + y^2 = -1$ sembrano diverse su $\mathbb{R}$, dove la seconda non ha punti. Su $\mathbb{C}$ un cambio di coordinate trasforma una nell'altra. Un disegno nasconde anche i punti all'infinito e, in caratteristica 2 o 3, può suggerire qualcosa di falso. Il testo dice ogni volta che cosa manca.

Alcune varietà tornano in molti capitoli. Prova ogni nuova definizione e ogni teorema su di esse.

- La cubica nodale $y^2 = x^3 + x^2$, che si incontra da sé nell'origine, e la cubica cuspidale $y^2 = x^3$, che ha lì un punto acuminato. Tutte e due sono date da polinomi in un parametro.
- La cubica $y^2 = x^3 - x$. In caratteristica diversa da 2 è liscia, e il Capitolo 3 dimostra che nessuna funzione razionale di un parametro elenca i suoi punti.
- La cubica sghemba, la curva dei punti $(t, t^2, t^3)$ nello spazio con un punto all'infinito.
- Il cono $xz = y^2$, una superficie con un punto singolare.
- La quadrica $xw = yz$ nello spazio proiettivo di dimensione 3, che contiene due famiglie di rette.
- La superficie cubica di Fermat $x^3 + y^3 + z^3 + w^3 = 0$, la superficie della prima pagina con i suoi punti all'infinito. È liscia quando la caratteristica non è 3.

Calcola in due modi. Molte affermazioni di questo libro sono conti, e un programma può controllarle su un campo finito. Il piano proiettivo sul campo con $q$ elementi ha $q^2 + q + 1$ punti, e una conica di rango 3 ne ha $q + 1$. La superficie cubica di Fermat sul campo con 7 elementi ha tutte le sue 27 rette e 99 punti. Fai un caso piccolo a mano prima di eseguire il programma del capitolo.

## Notazione

$k$ è il campo di base. È algebricamente chiuso, di caratteristica qualsiasi, e un'affermazione che richiede una condizione sulla caratteristica lo dice. $\mathbb{F}_q$ è un campo finito con $q$ elementi. $\mathbb{A}^n$ e $\mathbb{P}^n$ sono lo spazio affine e quello proiettivo di dimensione $n$ su $k$, e $[x_0 : \dots : x_n]$ è un punto di $\mathbb{P}^n$. P1 Probabilità usa $\mathbb{P}$ per una probabilità, che qui non compare. $S$ è l'anello polinomiale $k[x_0, \dots, x_n]$, e $S_d$ è lo spazio delle sue forme di grado $d$, i polinomi in cui ogni termine ha grado $d$. A7 usa $S$ per un insieme moltiplicativo.

$V(J)$ è l'insieme degli zeri di un ideale $J$, e $I(X)$ è l'ideale di un insieme $X$ di punti. Come in A4, una varietà è un insieme di zeri e può avere diverse componenti. Quindi «irriducibile» è scritto ogni volta che serve. $k[X]$ è l'anello delle funzioni polinomiali su una varietà affine $X$, e $k(X)$ è il campo delle funzioni razionali su una varietà irriducibile. $\mathcal{O}_X(U)$ è l'anello delle funzioni regolari su un insieme aperto $U$, $\mathcal{O}_{X, p}$ è l'anello locale nel punto $p$ e $\mathfrak{m}_p$ è il suo ideale massimale. $\varphi^*$ è il pullback delle funzioni lungo un morfismo $\varphi$. $T_pX$ è lo spazio tangente in $p$, con lo stesso simbolo di G4.

Per le curve piane, $F$ e $G$ sono forme, e $f$ e $g$ sono i polinomi che danno su un pezzo affine del piano. $m_p(F)$ è la molteplicità di una curva in $p$, e $i_p(F, G)$ è il numero di intersezione di due curve in $p$. Nei capitoli 8 e 9, $g$ è il genere di una curva. $D$ è un divisore su una curva, $\deg D$ è il suo grado, $L(D)$ è il suo spazio di funzioni e $l(D)$ è la dimensione di questo spazio. In questi due capitoli $K$ è un divisore canonico, come in G6. In alcuni capitoli precedenti $K$ è un campo. $E$ è una curva eccezionale di uno scoppiamento. $\mathrm{Gr}(r, n)$ è la grassmanniana dei sottospazi di dimensione $r$ di $k^n$, quindi le rette di $\mathbb{P}^3$ formano $\mathrm{Gr}(2, 4)$. Nel Capitolo 11, $a_i$, $b_i$ e $c_{ij}$ sono le 27 rette. Un rimando come «A7, Sezione 1.5» indica una sezione di A7.

## Le quattro parti

La Parte I, capitoli 1-3, riguarda le varietà e le applicazioni. Il Capitolo 1 legge il Nullstellensatz come un dizionario tra ideali e insiemi di punti, e mostra che le applicazioni polinomiali sono la stessa cosa degli omomorfismi di anelli di funzioni. Il Capitolo 2 aggiunge i punti all'infinito e costruisce le varietà proiettive. Il Capitolo 3 definisce i morfismi e le applicazioni razionali e dimostra che l'immagine di una varietà proiettiva è chiusa.

La Parte II, capitoli 4 e 5, riguarda la dimensione e la liscezza. Il Capitolo 4 calcola le dimensioni in diversi modi e dimostra il teorema sulla dimensione delle fibre. Il Capitolo 5 definisce lo spazio tangente per via algebrica e dimostra che la maggior parte dei punti di una varietà è liscia e che un iperpiano generale taglia una varietà proiettiva liscia in una varietà liscia.

La Parte III, capitoli 6-9, riguarda le curve. Il Capitolo 6 classifica i punti di una curva piana e trova i flessi, i punti in cui la retta tangente incontra la curva più di due volte. Il Capitolo 7 conta i punti comuni di due curve piane e dimostra il teorema di Bézout. Il Capitolo 8 chiede quali zeri e poli una funzione su una curva può avere e dimostra il teorema di Riemann-Roch. Il Capitolo 9 sostituisce un punto con l'insieme delle direzioni per esso, e usa questo per eliminare i punti singolari di una curva.

La Parte IV, capitoli 10-12, riguarda le rette, le superfici e l'incollamento. Il Capitolo 10 costruisce una varietà di tutte le rette dello spazio e dimostra che esattamente due rette incontrano quattro rette generali. Il Capitolo 11 dimostra il risultato principale. Poi mostra che una superficie cubica liscia è il piano con sei punti scoppiati, e trova il gruppo di simmetrie delle 27 rette, il cui ordine è 51840. Il Capitolo 12 definisce le varietà senza uno spazio attorno a esse, per incollamento, e finisce dove comincia la teoria degli schemi.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi. Ogni percorso contiene ogni sezione che le sue sezioni usano, e il programma della @fig:g7-chapter-graph lo controlla sezione per sezione.

- Il risultato principale: i capitoli 1 e 2, le sezioni 3.1-3.7, 4.1-4.7 e 5.1-5.6. Dopo queste, leggi le sezioni 10.1-10.5 e 11.1-11.4.
- Il percorso verso G13 Teoria degli schemi: i capitoli 1-8, le sezioni 9.1-9.4 e il capitolo 12.
- Il percorso verso A11 Gruppi algebrici: i capitoli 1-5 e le sezioni 8.1, 8.2, 10.1-10.4, 10.6 e 12.1-12.7. Nella sezione 8.2 lascia stare gli esempi sulle curve piane lisce. Usano le sezioni 6.4 e 7.5, e niente in questo percorso le richiede.
- Il percorso verso G29 Singolarità: i capitoli 1-9.
- Il percorso verso A28, A30 e C32: i capitoli 1-5 e 10, con le sezioni 6.1-6.4, 7.1-7.4 e 7.7.
- Un corso di un semestre: i capitoli 1-7, poi le sezioni 10.1-10.5 e 11.1-11.4.
