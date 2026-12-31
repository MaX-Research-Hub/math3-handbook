---
title: Come usare questo libro
source: content/A7-commutative-algebra/00-front/01-a7-how-to-use.md
source_hash: "c92c1416"
translator: agent
reviewed_by: ""
---

Il primo 5 è il prodotto $(2 + i)(2 - i)$ negli interi di Gauss $\mathbb{Z}[i]$, mentre 3 vi resta primo, e $2 = -i(1 + i)^2$ è un quadrato a meno di un elemento invertibile. Perché i primi di $\mathbb{Z}$ si comportano in tre modi diversi? Questo libro risponde a domande come questa trattando un anello come uno spazio. I punti di $\mathbb{Z}[i]$ sono i suoi ideali primi, e ciascuno di essi sta sopra un primo di $\mathbb{Z}$. Sopra 5 ci sono due punti, sopra 3 un punto e sopra 2 un punto che conta due volte. L'applicazione dalla parabola $y^2 = x$ all'asse $x$, su $\mathbb{R}$, si comporta negli stessi tre modi: sopra $x = 1$ ha due punti, sopra $x = 0$ un punto che conta due volte, e sopra $x = -1$ un punto con campo residuo $\mathbb{C}$. La @fig:a7-chapter-graph mostra i tredici capitoli del libro e come dipendono l'uno dall'altro.

::: figure fig:a7-chapter-graph {fig=a7-front-chapter-graph width=0.95}
I tredici capitoli di questo libro in sei parti, con titoli brevi. Ogni casella indica la propria parte, e le caselle di ogni parte condividono un colore. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche tutti i capitoli dai quali lo raggiunge un cammino di frecce. La freccia tratteggiata dice che il Capitolo 11 usa solo le Sezioni da 10.1 a 10.3 del Capitolo 10.
:::

## Perché leggerlo

Un anello commutativo è uno spazio di punti, il suo spettro. I punti sono gli ideali primi, e gli insiemi chiusi sono gli insiemi di primi che contengono un ideale. Lo spettro di $\mathbb{Z}$ ha un punto per ogni numero primo e un altro punto per l'ideale $(0)$. Lo spettro dell'anello dei polinomi $k[x, y]$ su un campo algebricamente chiuso ha un punto per ogni punto del piano, un punto per ogni curva irriducibile e il punto $(0)$. Quasi tutti i teoremi di questo libro sono enunciati sulla dimensione e sulla forma di questo spazio. Un ideale primo di altezza 1 è una curva su una superficie. Un'estensione finita di anelli è un'applicazione tra spazi con fibre finite. L'anello locale in un primo guarda lo spazio vicino a un punto, e il suo completamento lo guarda con la lente d'ingrandimento. Un anello locale regolare è un punto in cui lo spazio è liscio.

Gli stessi strumenti servono alla teoria dei numeri e alla geometria. L'anello degli interi di un campo di numeri e l'anello di una curva affine liscia sono entrambi domini di Dedekind, e i loro ideali si scompongono in primi nello stesso modo. Il gruppo delle classi di ideali misura quanto un tale anello sia lontano dalla fattorizzazione unica, ed è $\mathbb{Z}/2$ per $\mathbb{Z}[\sqrt{-5}]$. Il libro si conclude con le basi di Gröbner, che trasformano molte delle sue domande in calcoli che un programma può fare.

Quando avrai finito il libro, potrai:

- disegnare lo spettro di $\mathbb{Z}$, $\mathbb{Z}[x]$, $k[x, y]$ e $\mathbb{Z}/n$, trovare i suoi punti chiusi e i suoi punti generici, e leggere nel disegno i primi minimali e le componenti irriducibili;
- localizzare un anello e un modulo in un primo, in un elemento e in un qualunque insieme moltiplicativo, e dimostrare che una proprietà è locale;
- dimostrare che un anello è artiniano esattamente quando è noetheriano di dimensione 0, e scomporre un anello artiniano in fattori locali;
- trovare una decomposizione primaria minimale, i primi associati e i primi immersi di un ideale, e dimostrare che i radicali non dipendono dalla decomposizione;
- decidere se un elemento è intero, calcolare le chiusure integrali di piccoli domini, e usare lying over, going up e going down;
- dimostrare il Nullstellensatz nelle sue forme debole e forte, e usare la normalizzazione di Noether per mostrare che $k[x_1, \dots, x_n]$ ha dimensione $n$;
- dimostrare il teorema dell'ideale principale di Krull e il teorema dell'altezza, e calcolare l'altezza di un ideale;
- costruire il completamento $I$-adico, dimostrare il lemma di Artin-Rees e il teorema dell'intersezione di Krull, e calcolare in $\mathbb{Z}_p$ e $k[[x]]$;
- calcolare la funzione di Hilbert di un anello graduato e la funzione di Hilbert-Samuel di un anello locale, e dimostrare il teorema della dimensione;
- dimostrare che un dominio locale noetheriano di dimensione 1 è un anello di valutazione discreta esattamente quando è integralmente chiuso, scomporre gli ideali in un dominio di Dedekind, e calcolare il gruppo delle classi di $\mathbb{Z}[\sqrt{-5}]$;
- decidere se un anello locale è regolare dalla sua dimensione di immersione e dal criterio jacobiano;
- verificare la piattezza per ideali e per relazioni, e usare la piattezza fedele e il going down per le applicazioni piatte;
- dividere per più polinomi, eseguire l'algoritmo di Buchberger, e usare le basi di Gröbner per verificare l'appartenenza, eliminare variabili e calcolare funzioni di Hilbert.

## A chi è destinato questo libro

Il libro è destinato a studenti del quarto anno universitario che hanno completato A5 Teoria di Galois e A6 Moduli, e anche agli adulti che studiano da soli. Puoi studiarlo con amici o in un gruppo: calcolate insieme gli ideali a mano e confrontateli con i programmi. G7 Varietà algebriche, T2 Teoria algebrica dei numeri, A16 Anelli Cohen-Macaulay, G25 Geometria di incidenza ed edifici e A13 K-teoria algebrica iniziano da questo libro. G13 Teoria degli schemi vi arriva attraverso G7.

Da A4 Anelli ti servono i Capitoli da 1 a 5, 7, 8 e 11. Danno gli ideali primi e massimali, gli anelli di frazioni di un dominio, la scomposizione e il suo fallimento in $\mathbb{Z}[\sqrt{-5}]$, e gli anelli di polinomi con il lemma di Gauss. Danno anche il teorema cinese dei resti, i moduli, il teorema della base di Hilbert, il lemma di Dickson, le varietà e il teorema di Lasker-Noether. La Sezione 3.7 di A4 affermava che l'anello $R_P$ è locale e rimandava a questo libro la dimostrazione completa, e il Capitolo 2 la dà. La Sezione 11.5 di A4 nominava il Nullstellensatz, e il Capitolo 6 lo dimostra.

Da A5 ti serve la parte centrale, i Capitoli 1, 2, 4 e 6, con i Capitoli 5 e 11 e le Sezioni 12.1 e 12.2. Danno le estensioni finite e algebriche con i loro gradi, la separabilità, i campi finiti, le basi di trascendenza e il grado di trascendenza. Il Capitolo 6 di questo libro dimostra che la dimensione di un dominio affine è il suo grado di trascendenza. La Sezione 12.1 di A5 colloca tutti i campi finiti di caratteristica $p$ in un'unica chiusura algebrica, e il Capitolo 8 di questo libro usa i limiti inversi della Sezione 12.2.

Da A6 ti servono i Capitoli da 1 a 9 e le Sezioni da 12.1 a 12.5. Danno i moduli, le successioni esatte, i moduli proiettivi, iniettivi e piatti, il prodotto tensoriale e il modulo localizzato, la lunghezza, gli anelli locali e il lemma di Nakayama. Il percorso di lettura da A6 a questo libro comprende i Capitoli da 1 a 7 e 9 e le Sezioni da 12.1 a 12.3. Leggi anche le Sezioni da 8.3 a 8.5 e le Sezioni 12.4 e 12.5 di A6, che quel percorso lascia fuori. Il Capitolo 2 di questo libro usa gli ideali di Fitting di A6, Sezione 8.5, e il Capitolo 5 il teorema di Cayley-Hamilton per i moduli di A6, Sezione 8.4. Il Capitolo 9 usa la serie di Hilbert di A6, Sezione 8.3, e il Capitolo 3 il nilradicale e il teorema di Hopkins-Levitzki di A6, Sezioni 12.4 e 12.5. La Sezione 3.4 di A6 enunciava il teorema di Steinitz sui moduli $I \oplus J$ su un dominio di Dedekind, e la Sezione 10.7 di questo libro lo dimostra.

I libri da cui questo dipende comprendono anche A1, A2, A3, F1, N1 e i volumi scolastici tranne S22. G1 Topologia, N3 Analisi reale, T1 Teoria elementare dei numeri e A8 Rappresentazioni dei gruppi finiti non sono tra questi. Molti lettori li conoscono già, e quattro sezioni li collegano a questo libro. La Sezione 1.8 porta agli spazi topologici di G1, e la Sezione 5.8 agli interi algebrici di A8. La Sezione 8.9 porta ai completamenti degli spazi metrici di N3, e la Sezione 10.8 alla valutazione $p$-adica di T1. Puoi saltare queste sezioni di collegamento. Fai prima il test della @sec:a7-are-you-ready. Richiede circa 45 minuti. Ogni risposta indica la sezione di A4, A5 o A6 che insegna quell'abilità, così una risposta sbagliata ti dice cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e una domanda iniziale su uno degli anelli della @sec:a7-rings, per esempio come invertire 2 in $\mathbb{Z}/6$, dove $2 \cdot 3 = 0$. Il capitolo risponde alla domanda a mano su quell'anello prima di enunciare un teorema per tutti gli anelli.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi svolti. Una dimostrazione lunga comincia con il suo piano in passi numerati, e la dimostrazione segue il piano.
5. Programmi. Ogni capitolo ha un pacchetto nel linguaggio Go, nella cartella `examples/A7` delle sorgenti del libro, con test che lo verificano. Ogni capitolo ha anche da 9 a 11 figure, ciascuna disegnata da un programma.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono nella matematica successiva, e altri libri.
8. Un riepilogo.
9. Diciotto esercizi su una scala di quattro gradini. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli classici. Un esercizio chiede di calcolare con il programma del capitolo, e uno di scrivere una dimostrazione in Lean. Ogni esercizio ha una soluzione o un suggerimento.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni richiedono più di quanto questo libro può contenere. Tra questi ci sono, nel Capitolo 1, il teorema di Hochster sugli spazi che sono spettri e, nel Capitolo 8, il teorema di struttura di Cohen sugli anelli locali completi. Ci sono anche, nel Capitolo 11, il teorema di Serre secondo cui una localizzazione di un anello locale regolare è regolare e, nel Capitolo 12, il teorema secondo cui una famiglia piatta di varietà proiettive conserva il polinomio di Hilbert. Il testo segnala ciascuno di essi, dice dove trovarne la dimostrazione e lo verifica sugli anelli del libro.

Lean è un programma che controlla ogni passo di una dimostrazione, e F1, Capitolo 12 insegna a leggerlo. La libreria Lean Mathlib ha lo spettro primo con la sua topologia, la localizzazione, gli anelli noetheriani e artiniani, e il teorema di Lasker-Noether. Ha la chiusura integrale con going up e going down, il Nullstellensatz, la normalizzazione di Noether, e il teorema dell'ideale principale e il teorema dell'altezza di Krull. Ha il lemma di Artin-Rees, il teorema dell'intersezione di Krull, il completamento adico, gli anelli di valutazione, i domini di Dedekind con il gruppo delle classi, gli anelli locali regolari, la piattezza e l'algoritmo di divisione per ordini monomiali. Non ha il teorema della dimensione per un anello locale noetheriano, le funzioni di Hilbert-Samuel, il criterio jacobiano e l'algoritmo di Buchberger, quindi questi risultati non hanno ancora una dimostrazione in Lean.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere la dimostrazione di un teorema su tutti gli anelli, calcola a mano l'ideale su uno degli anelli ricorrenti, e verifica il teorema su di esso. Dopo aver letto la dimostrazione, chiudi il libro e riscrivila con parole tue.

Il libro segue quattro regole.

- Gli stessi anelli attraversano tutto il libro, e la @sec:a7-rings li elenca. Ogni capitolo li incontra prima di incontrare un teorema.
- Una figura o un ideale calcolato viene prima di ogni passo astratto. Ogni definizione si vede prima su uno di questi anelli, e ogni teorema è seguito da una verifica su uno di essi.
- Ogni ideale, decomposizione e funzione di Hilbert che il testo riporta è ricalcolato da un programma Go, in aritmetica esatta, razionale o modulare, così puoi ricalcolarlo.
- Ogni capitolo ha da 9 a 11 figure, ciascuna disegnata da un programma nella cartella `figs/A7`. Le figure mostrano gli spettri come li disegnava Mumford, i punti reali di curve e superfici, reticoli di ideali, scale di ideali monomiali e i gruppi dei valori delle valutazioni.

Puoi verificare alcuni numeri del libro fin d'ora. Con l'ordine lessicografico e $x > y > z$, la base di Gröbner ridotta dell'ideale $(y - x^2, z - x^3)$ è $x^2 - y$, $xy - z$, $xz - y^2$ e $y^3 - z^2$. L'unico suo elemento senza $x$ è $y^3 - z^2$, l'equazione della cuspide. Il cono $xz = y^2$ ha funzione di Hilbert $2n + 1$, e la cubica gobba ha $3n + 1$. Per il nodo e per la cuspide, la lunghezza di $A/\mathfrak{m}^n$ è $2n - 1$, quindi la molteplicità è 2 e la dimensione è 1. L'anello $k[x, y]/(x^2, xy)$ ha funzione di Hilbert $1, 2, 1, 1, 1, \dots$. I Capitoli 9 e 13 spiegano questi numeri.

Esegui il programma di un capitolo dopo aver svolto a mano un caso piccolo. Poi confronta il tuo ideale con l'ideale del programma. Se differiscono, controlla prima di tutto di aver usato lo stesso ordine monomiale.

## Notazione

Tutti gli anelli sono commutativi con 1, e $A$, $B$ e $R$ sono anelli. $k$ è un campo, e $K$ è il campo delle frazioni di un dominio. $\mathfrak{p}$ e $\mathfrak{q}$ sono ideali primi, $\mathfrak{m}$ è un ideale massimale, e $I$ e $J$ sono ideali. $\operatorname{Spec} A$ è lo spettro primo. $V(I)$ è l'insieme chiuso dei primi che contengono $I$, e $D(f)$ è l'insieme aperto dei primi che non contengono $f$. $I(Y)$ è l'ideale di un insieme $Y$ di primi. $\operatorname{rad}(I)$ è il radicale di $I$, e $\operatorname{nil}(A)$ è il nilradicale.

$S^{-1}A$ è la localizzazione rispetto a un insieme moltiplicativo $S$, $A_\mathfrak{p}$ è la localizzazione in $\mathfrak{p}$, e $A_f$ è la localizzazione rispetto alle potenze di $f$. $k(\mathfrak{p}) = A_\mathfrak{p}/\mathfrak{p}A_\mathfrak{p}$ è il campo residuo di $\mathfrak{p}$. Per un modulo $M$, $\operatorname{Supp} M$ è il suo supporto, $\operatorname{Ann} M$ il suo annullatore e $\operatorname{Ass} M$ l'insieme dei suoi primi associati. $\dim A$ è la dimensione di Krull, e $\operatorname{ht} \mathfrak{p}$ è l'altezza di $\mathfrak{p}$. $(A, \mathfrak{m}, k)$ è un anello locale con ideale massimale $\mathfrak{m}$ e campo residuo $k$.

$\hat{A}$ è il completamento $I$-adico e $\operatorname{gr}_I(A)$ è l'anello graduato associato. $H_M(n)$ è la funzione di Hilbert di un modulo graduato. La funzione di Hilbert-Samuel di un ideale $\mathfrak{m}$-primario $\mathfrak{q}$ è $n \mapsto \operatorname{length}(A/\mathfrak{q}^n)$. $d(A)$ è il grado del polinomio di Hilbert-Samuel e $\delta(A)$ è il minimo numero di generatori di un ideale di definizione. $v$ è una valutazione e $\operatorname{Cl}(A)$ è il gruppo delle classi di ideali. $\operatorname{edim} A = \dim_k \mathfrak{m}/\mathfrak{m}^2$ è la dimensione di immersione. Nel Capitolo 13 il simbolo $<$ è un ordine monomiale, $\operatorname{LT}(f)$ è il termine direttore e $\operatorname{LM}(f)$ il monomio direttore di $f$, $\operatorname{in}(I)$ è l'ideale iniziale e $S(f, g)$ è il S-polinomio.

La lettera $V$ denota un insieme di primi, o nel Capitolo 6 un insieme di punti, non uno spazio vettoriale. La lettera $v$ è una valutazione, non un vettore. Un riferimento come «A4, Teorema 11.4» indica un risultato di A4.

## Le sei parti

La Parte I, Capitoli 1 e 2, riguarda lo spettro e la localizzazione. Il Capitolo 1 costruisce lo spettro con la sua topologia di Zariski, il nilradicale e il radicale, le componenti irriducibili e i punti generici, e la dimensione di Krull. Mostra che $\mathbb{Z}[x]$ ha dimensione 2. Il Capitolo 2 costruisce le frazioni in un anello con divisori dello zero, gli ideali e i moduli di una localizzazione, le proprietà locali, il supporto di un modulo e le fibre di un omomorfismo di anelli.

La Parte II, Capitoli 3 e 4, riguarda le condizioni di finitezza. Il Capitolo 3 dimostra il teorema di Cohen, e che un anello è artiniano esattamente quando è noetheriano di dimensione 0. Scompone un anello artiniano in un prodotto di anelli locali. Il Capitolo 4 dimostra che i radicali di una decomposizione primaria minimale non dipendono dalla decomposizione, costruisce i primi associati di un modulo, e calcola la decomposizione $(x^2, xy) = (x) \cap (x^2, y)$.

La Parte III, Capitoli 5 e 6, riguarda l'integralità e il Nullstellensatz. Il Capitolo 5 costruisce le estensioni intere e le chiusure integrali, e dimostra lying over, going up e going down. Legge le fibre di $\mathbb{Z} \subset \mathbb{Z}[i]$ sopra 2, 3 e 5 come modello del lying over. Il Capitolo 6 dimostra il lemma di Zariski, il Nullstellensatz debole e forte e la normalizzazione di Noether. Mostra che la dimensione di un dominio affine è il suo grado di trascendenza.

La Parte IV, Capitoli da 7 a 9, riguarda la teoria della dimensione. Il Capitolo 7 dimostra il teorema dell'ideale principale di Krull e il teorema dell'altezza, e mostra che l'ideale della cubica gobba ha altezza 2 ma richiede tre generatori. Il Capitolo 8 costruisce il completamento $I$-adico, dimostra il lemma di Artin-Rees e il teorema dell'intersezione di Krull, e solleva le radici con il metodo di Hensel. Il Capitolo 9 costruisce le funzioni di Hilbert e le funzioni di Hilbert-Samuel. Dimostra il teorema della dimensione, il traguardo del libro. Per un anello locale noetheriano, la dimensione, il grado del polinomio di Hilbert-Samuel e il numero minimo di generatori di un ideale di definizione sono uguali.

La Parte V, Capitoli 10 e 11, riguarda la dimensione uno e la regolarità. Il Capitolo 10 costruisce gli anelli di valutazione, gli anelli di valutazione discreta e i domini di Dedekind. Scompone gli ideali in primi, calcola il gruppo delle classi di $\mathbb{Z}[\sqrt{-5}]$, e dimostra il teorema di Steinitz sui moduli su un dominio di Dedekind. Il Capitolo 11 costruisce gli anelli locali regolari, dimostra che sono domini, e decide quali punti di una varietà sono lisci mediante il criterio jacobiano.

La Parte VI, Capitoli 12 e 13, riguarda la piattezza e il calcolo. Il Capitolo 12 verifica la piattezza per ideali e per relazioni, costruisce le applicazioni fedelmente piatte, e dimostra il going down per le applicazioni piatte. Mostra che un completamento è piatto. Il Capitolo 13 costruisce gli ordini monomiali, l'algoritmo di divisione in più variabili, le basi di Gröbner e l'algoritmo di Buchberger. Li usa per verificare l'appartenenza, eliminare variabili e calcolare funzioni di Hilbert.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno porta a un gruppo di libri successivi. Il programma della @fig:a7-chapter-graph verifica che ogni percorso contenga tutti i capitoli che i teoremi principali dei suoi capitoli usano. Alcuni esempi ne usano di più, e i percorsi qui sotto li indicano.

- La parte comune, per ogni lettore: i Capitoli da 1 a 4.
- Il percorso verso il traguardo: la parte comune, poi i Capitoli 7, 8 e 9. Alcuni esempi nel Capitolo 7 usano la dimensione di un'algebra affine dalla Sezione 6.6 e il Nullstellensatz forte della Sezione 6.4. Puoi prendere questi due risultati senza dimostrazione.
- Il percorso verso G7 Varietà algebriche: la parte comune, poi i Capitoli da 5 a 9, le Sezioni da 10.1 a 10.3, e il Capitolo 11.
- Il percorso verso T2 Teoria algebrica dei numeri: la parte comune, poi i Capitoli 5 e 10.
- Il percorso verso G13 Teoria degli schemi: la parte comune, poi i Capitoli 5, 7 e 8, le Sezioni da 10.1 a 10.4, e il Capitolo 12. Per gli esempi nel Capitolo 7, vedi il percorso verso il traguardo. La fine della Sezione 12.8 usa il polinomio di Hilbert, quindi leggi le Sezioni 9.2 e 9.3 prima di essa.
- Il percorso verso A16 Anelli Cohen-Macaulay: i Capitoli da 1 a 9, le Sezioni da 10.1 a 10.3, e i Capitoli 11 e 12. Una proposizione della Sezione 12.2 usa i domini di Dedekind della Sezione 10.4, e puoi saltarla.
- Un corso di un semestre: i Capitoli da 1 a 7.
