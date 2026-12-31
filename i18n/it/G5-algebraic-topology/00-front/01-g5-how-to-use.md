---
title: Come usare questo libro
source: content/G5-algebraic-topology/00-front/01-g5-how-to-use.md
source_hash: "4e62fbf5"
translator: agent
reviewed_by: ""
---

Prendi un quadrato e incolla i suoi lati opposti, con le frecce di ogni coppia rivolte nello stesso verso. Ottieni un toro, la superficie di un ciambellone. La superficie di un cubo è una sfera fatta di celle: ha 8 vertici, 12 spigoli e 6 facce, e $8 - 12 + 6 = 2$. Il toro ricavato dal quadrato ha un vertice, poiché i quattro angoli diventano un solo punto. Ha due lati e una faccia, e $1 - 2 + 1 = 0$. Supponi che il numero $V - E + F$ non dipenda dal modo in cui dividi una superficie in celle. Allora il toro non è una sfera, per quanto lo deformi. Questo libro dimostra che il numero non dipende dalle celle, nel Capitolo 8. I lacci danno una seconda dimostrazione. Sulla sfera, ogni elastico si può restringere a un punto senza lasciare la superficie. Sul toro, un elastico attorno al foro non si può restringere. Il Capitolo 2 trasforma i lacci in un gruppo, il gruppo fondamentale, e scopre che è $\mathbb{Z}^2$ per il toro e $0$ per la sfera. Il metodo di tutto il libro è lo stesso: assegnare a ogni spazio un oggetto algebrico che non cambia quando lo spazio viene deformato, e calcolare quell'oggetto a mano. La @fig:g5-chapter-graph mostra i dodici capitoli del libro in tre parti e come dipendono l'uno dall'altro.

::: figure fig:g5-chapter-graph {fig=g5-front-chapter-graph width=0.95}
I dodici capitoli di questo libro, con titoli brevi, in riquadri per le tre parti. I Capitoli 1-4 e 6-8 in ombra sono il nucleo, insieme alle Sezioni 5.1-5.4 del Capitolo 5 in ombra leggera. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche ogni capitolo dal quale un cammino di frecce lo raggiunge, quindi il Capitolo 12 usa i Capitoli 1-10. Un capitolo spesso usa solo poche sezioni di un capitolo da cui dipende, e i percorsi di lettura qui sotto ne tengono conto. Sono disegnate solo le frecce che non sono già contenute in un altro cammino di frecce.
:::

## Perché leggerlo

G1, *Topologia*, ti dice quando due spazi sono omeomorfi, ma dà pochi modi per dimostrare che due spazi non lo sono. La connessione mostra che $\mathbb{R}$ e $\mathbb{R}^2$ sono diversi, e G1 ha lasciato il caso successivo, $\mathbb{R}^2$ e $\mathbb{R}^3$, a questo libro. La topologia algebrica assegna a ogni spazio un gruppo, o un anello, che un omeomorfismo conserva. Se i gruppi sono diversi, allora gli spazi sono diversi. I gruppi restano anche gli stessi quando uno spazio viene deformato, quindi descrivono la forma di uno spazio e non la sua grandezza. Il gruppo fondamentale conta i lacci che non si possono restringere. I rivestimenti srotolano uno spazio, come la retta che si avvolge sulla circonferenza. L'omologia conta le buche di ogni dimensione, ed è facile da calcolare a partire dalle celle. La coomologia aggiunge un prodotto, e la dualità di Poincaré, il traguardo del libro, mostra che la coomologia di una varietà chiusa orientabile è simmetrica. Con questi strumenti puoi dimostrare che $\mathbb{R}^m$ e $\mathbb{R}^n$ non sono omeomorfi per $m \neq n$. Puoi dimostrare che ogni applicazione di un disco chiuso in sé ha un punto fisso, e che due punti antipodali sulla Terra hanno la stessa temperatura e la stessa pressione.

Alla fine del libro saprai:

- stabilire se due spazi hanno lo stesso tipo omotopico, e trovare una retrazione per deformazione o dimostrare che non esiste;
- calcolare il gruppo fondamentale di un complesso di celle di dimensione 2 a partire dalle sue celle, e decidere con l'abelianizzazione se due gruppi di questo tipo sono diversi;
- costruire i rivestimenti di un grafo o di una superficie a partire dai sottogruppi del suo gruppo fondamentale, e usare il criterio di sollevamento;
- classificare le superfici chiuse con una parola di un poligono, e riconoscere una superficie dalla sua orientabilità e dalla sua caratteristica di Eulero;
- calcolare l'omologia simpliciale, singolare e cellulare, e usare la successione esatta lunga, l'escissione e la successione di Mayer-Vietoris per trovare l'omologia di uno spazio incollato a partire da spazi più semplici;
- calcolare il grado di un'applicazione tra sfere, e dimostrare i teoremi di Brouwer e di Borsuk-Ulam, e l'invarianza del dominio;
- calcolare la coomologia a coefficienti in $\mathbb{Z}$ e $\mathbb{Z}/2$ con il teorema dei coefficienti universali, e l'anello del prodotto cup delle superfici, dei tori e degli spazi proiettivi;
- dimostrare la dualità di Poincaré, e usarla per trovare l'anello di coomologia di $\mathbb{C}P^n$ e la forma di intersezione di una superficie;
- calcolare un numero di Lefschetz, e contare i punti fissi e i punti periodici di un'applicazione lineare del toro.

## A chi è destinato questo libro

Il libro è pensato per studenti del terzo anno universitario che hanno completato G1, *Topologia*, e A4, *Anelli*. È pensato anche per adulti che studiano fuori dall'università, con amici o in un gruppo di studio. È il libro di topologia del terzo anno. Dodici libri successivi partono da qui, in geometria, teoria dell'omotopia, analisi dei dati, grafi, logica e analisi. La @sec:g5-where-next in fondo al libro li elenca e dice che cosa ognuno prende da questo libro.

Da G1 ti servono i Capitoli 1-7, le Sezioni 10.1, 10.2 e 10.4, e la Sezione 12.4, come G1 indica nel suo percorso verso questo libro. Lì trovi gli spazi quoziente, con la circonferenza, il toro, la bottiglia di Klein e il piano proiettivo incollati da un quadrato, e la somma wedge e lo spazio delle orbite. Trovi anche gli spazi connessi per archi, gli spazi compatti e di Hausdorff, le varietà e le omotopie come cammini in uno spazio di applicazioni. Da A4 ti servono i Capitoli 1, 2 e 4 per gli anelli e i domini a ideali principali, e i Capitoli 8 e 9 per i moduli, le successioni esatte e la forma normale di Smith.

I libri che servono per questo, direttamente o no, comprendono anche A3, A2, A1, N3, N1, F3 e F1, e i volumi scolastici. Da A3 ti servono i Capitoli 1-4, il Capitolo 8 e il Capitolo 11. Lì trovi l'abelianizzazione di un gruppo, le azioni di gruppi, i gruppi abeliani liberi con la forma di Smith su $\mathbb{Z}$, e i gruppi liberi con presentazioni e il teorema di Nielsen-Schreier. Da A2 ti servono le successioni esatte della Sezione 2.6, lo spazio duale del Capitolo 3, il prodotto tensoriale del Capitolo 11 e l'algebra esterna del Capitolo 12. Da A1 ti servono la traccia e il determinante, e da N1 i punti fissi di un'applicazione. Da N3 ti servono il lemma del numero di Lebesgue della Sezione 4.4 e i cammini della Sezione 6.5. Il lemma di Zorn, di F3, Sezione 7.3, e di A2, Sezione 1.4, appare nei Capitoli 3 e 9.

Fai prima il test della @sec:g5-are-you-ready. Richiede circa 45 minuti. Ogni risposta indica la sezione di G1, A3, A4 o A2 che insegna l'abilità corrispondente, quindi una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è strutturato un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e una domanda a cui il capitolo risponde.
2. Obiettivi: che cosa sai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con uno spazio su cui puoi calcolare a mano. Poi dà le definizioni, i teoremi con dimostrazioni complete, e altri esempi. Una dimostrazione lunga inizia con il suo piano in passi numerati, e la dimostrazione segue il piano. Le dimostrazioni lunghe sono il teorema di Seifert-van Kampen, la classificazione dei rivestimenti e delle superfici, l'escissione, l'uguaglianza tra omologia cellulare e singolare, il teorema dei coefficienti universali, la dualità di Poincaré e il teorema di approssimazione simpliciale. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Ogni capitolo dà algoritmi con programmi in linguaggio Go. Esempi sono la rimozione dei punti di battuta da uno spazio finito e il conteggio dei sottogruppi di indice $n$ di un gruppo libero. Un altro è l'omologia di un complesso simpliciale con la forma normale di Smith delle sue matrici di bordo. I programmi si trovano nella cartella `examples/G5` del sorgente del libro, con test che confrontano i loro risultati con valori che puoi calcolare a mano.
6. Lean. Lean è un programma al computer che verifica ogni passo di una dimostrazione. La sua biblioteca Mathlib contiene omotopie, il gruppo fondamentale e il gruppoide, rivestimenti, complessi di catene e omologia. Molte definizioni e teoremi di questo libro sono associati ai loro nomi in Mathlib, e ogni capitolo ha un esercizio in Lean. F1, Capitolo 12, insegna a leggere Lean.
7. «Verifica» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Alcuni teoremi restano senza dimostrazione, perché le loro dimostrazioni sono lunghe o richiedono gli strumenti dei libri successivi. Esempi sono il teorema di Rado secondo cui ogni superficie ha una triangolazione, e il teorema di Adams sull'invariante di Hopf. Il testo segnala ognuno di questi teoremi, dice dove trovare la dimostrazione, e lo verifica su esempi. La maggior parte dei capitoli termina con una sezione il cui titolo inizia con «Link». Mostra dove il capitolo incontra un libro che non serve per questo, come N2, *Analisi in più variabili*, G3, *Curve e superfici*, G4, *Varietà*, o N10, *Sistemi dinamici*. Nessuna sezione successiva di questo libro usa una sezione Link.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovare l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Calcola prima di leggere un teorema. Sei spazi tornano in ogni capitolo, e ognuno è un poligono o un complesso con poche celle.

- La circonferenza $S^1$: un vertice e un lato. Il suo gruppo fondamentale è $\mathbb{Z}$, e la sua omologia è $\mathbb{Z}$ nei gradi 0 e 1.
- La figura a otto $S^1 \vee S^1$: un vertice e due lati. Il suo gruppo fondamentale è il gruppo libero su due lettere $a$ e $b$, in cui $ab \neq ba$.
- Il toro $T^2$: il quadrato con la parola $aba^{-1}b^{-1}$. Il suo gruppo fondamentale è $\mathbb{Z}^2$, e la sua omologia è $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$.
- Il piano proiettivo reale $\mathbb{R}P^2$: il disco con la parola $aa$. Il suo gruppo fondamentale ha ordine 2, e $H_1(\mathbb{R}P^2) = \mathbb{Z}/2$. Il quadrato con la parola $abab$ dà ancora $\mathbb{R}P^2$, ma i suoi angoli cadono in due punti, e il testo ti avverte dove questo conta.
- La bottiglia di Klein $K$: il quadrato con la parola $abab^{-1}$. Il suo gruppo fondamentale è $\langle a, b \mid abab^{-1} \rangle$, la cui abelianizzazione è $\mathbb{Z} \oplus \mathbb{Z}/2$.
- Le sfere $S^n$: un punto e una cella di dimensione $n$. Per $n \geq 2$ il gruppo fondamentale è $0$, e l'omologia è $\mathbb{Z}$ nei gradi $0$ e $n$.

Prima di leggere un teorema generale, verificalo su uno di questi esempi. Poi chiediti che cosa la dimostrazione generale deve fare che l'esempio non mostra. Il testo fa lo stesso.

Disegna ogni spazio. Quasi tutti gli spazi di questo libro sono fatti di poligoni con i lati incollati a coppie, o costruiti con poche celle. Disegna il poligono, segna le frecce sui suoi lati, e segui gli angoli per vedere quali diventano un solo punto. Un disegno delle celle è spesso tutto il calcolo.

Esegui il programma del capitolo dopo aver risolto un caso piccolo a mano. Il toro con 7 vertici, 21 lati e 14 triangoli dà l'omologia $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$. Il gruppo libero di rango 2 ha 1, 3, 13, 71 e 461 sottogruppi di indice da 1 a 5. Puoi verificare i casi piccoli a mano e lasciare che i programmi facciano quelli più grandi.

## Notazione

$X$ e $Y$ sono spazi topologici, e le applicazioni sono continue. $I$ è l'intervallo $[0, 1]$. $X \simeq Y$ dice che $X$ e $Y$ hanno lo stesso tipo omotopico, e $f \simeq g$ dice che le applicazioni $f$ e $g$ sono omotope. $[X, Y]$ è l'insieme delle classi di omotopia di applicazioni da $X$ a $Y$. $\pi_1(X, x_0)$ è il gruppo fondamentale di $X$ nel punto $x_0$, e $f_*$ è l'omomorfismo indotto da un'applicazione $f$. $G * H$ è il prodotto libero di due gruppi, e $X \vee Y$ è la somma wedge di due spazi. $S^n$ è la sfera unitaria in $\mathbb{R}^{n+1}$ e $D^n$ è il disco unitario chiuso in $\mathbb{R}^n$. $\mathbb{R}P^n$ e $\mathbb{C}P^n$ sono gli spazi proiettivi reale e complesso, e $L(m, r)$ è uno spazio lenticolare. $T^n$ è il toro di dimensione $n$, $K$ è la bottiglia di Klein, e $M \# N$ è la somma connessa di due superfici o varietà.

$C_n(X)$ è il gruppo delle $n$-catene singolari di $X$ e $\partial$ è l'applicazione di bordo. $H_n(X)$ è l'omologia singolare di $X$, $\tilde{H}_n(X)$ è l'omologia ridotta, $H_n(X, A)$ è l'omologia di una coppia, e $H_n(X; G)$ è l'omologia a coefficienti in un gruppo abeliano $G$. $H^n(X; G)$ è la coomologia, e $\delta$ è l'applicazione di cobordo. In questo libro $\delta$ è sempre un cobordo, e il testo scrive il delta di Kronecker a parole. $\operatorname{Ext}$ e $\operatorname{Tor}$ sono i gruppi del Capitolo 9, e $\otimes$ è il prodotto tensoriale di gruppi abeliani. $\alpha \smile \beta$ è il prodotto cup e $\alpha \frown \mu$ è il prodotto cap. $[M]$ è la classe fondamentale di una varietà chiusa orientabile $M$. $\chi(X)$ è la caratteristica di Eulero, $\deg f$ è il grado di un'applicazione tra sfere, e $L(f)$ è il numero di Lefschetz di un'applicazione $f$. La lettera $L$ indica quindi sia uno spazio lenticolare sia un numero di Lefschetz, e quello che c'è tra parentesi li distingue: uno spazio lenticolare ha due numeri, un numero di Lefschetz ha un'applicazione. Nella Sezione 12.7, $\ell_k$ con un indice è il numero di Lucas. Un riferimento come «G1, Sezione 12.4» indica una sezione di G1. Un teorema numerato di un libro precedente è citato allo stesso modo, con il nome del libro per primo, come «A3, Teorema» seguito dal numero.

## Le tre parti

Parte I, Capitoli 1-4, riguarda l'omotopia e il gruppo fondamentale. Il Capitolo 1 definisce l'equivalenza omotopica, le retrazioni per deformazione, i coni e le sospensioni, e termina con gli spazi finiti, dove il tipo omotopico è una questione su ordini finiti. Il Capitolo 2 costruisce il gruppo fondamentale, lo calcola per la circonferenza, e dimostra il teorema del punto fisso di Brouwer in dimensione 2 e il teorema fondamentale dell'algebra. Il Capitolo 3 dimostra il teorema di Seifert-van Kampen, che calcola il gruppo fondamentale di uno spazio incollato a partire da pezzi, e trova i gruppi di tutti e sei gli spazi ricorrenti e del nodo trifoglio. Il Capitolo 4 classifica i rivestimenti di uno spazio con i sottogruppi del suo gruppo fondamentale, e dà dimostrazioni topologiche di teoremi di A3 sui gruppi liberi.

Parte II, Capitoli 5-8, riguarda i complessi di celle e l'omologia. Il Capitolo 5 costruisce i complessi CW e classifica le superfici chiuse con parole di poligoni. Il Capitolo 6 definisce l'omologia simpliciale e singolare e dimostra che applicazioni omotope inducono la stessa applicazione in omologia. Il Capitolo 7 dimostra l'escissione, con la successione esatta lunga e la successione di Mayer-Vietoris, e calcola l'omologia delle sfere. Le sue conseguenze sono l'invarianza della dimensione e l'invarianza del dominio. Il Capitolo 8 calcola l'omologia a partire dalle celle, con il grado di un'applicazione, e dimostra che la caratteristica di Eulero non dipende dalle celle.

Parte III, Capitoli 9-12, riguarda la coomologia e la dualità. Il Capitolo 9 definisce la coomologia e dimostra il teorema dei coefficienti universali con i gruppi Ext e Tor. Il Capitolo 10 introduce un prodotto sulla coomologia, il prodotto cup, e dimostra la formula di Künneth e il teorema di Borsuk-Ulam in tutte le dimensioni. Il Capitolo 11 definisce gli orientamenti e la classe fondamentale di una varietà, e dimostra la dualità di Poincaré. Il Capitolo 12 dimostra il teorema del punto fisso di Lefschetz, con l'approssimazione simpliciale, e conta i punti fissi delle applicazioni lineari del toro.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e la maggior parte dei percorsi dopo il nucleo porta a un gruppo di libri successivi. Ogni percorso comprende ogni sezione che serve alle sue sezioni.

- Il nucleo, per ogni lettore: Capitoli 1-4, Sezioni 5.1-5.4, e Capitoli 6-8.
- Il percorso verso il traguardo: il nucleo, poi Sezioni 5.5-5.7 e Capitoli 9-11.
- Il percorso verso G17, *Teoria geometrica dei gruppi*: Capitoli 1-5.
- Il percorso verso G6, *Superfici di Riemann*: Capitoli 1-8, Sezioni 9.1-9.5, Sezioni 10.1-10.3, e Capitolo 11.
- Il percorso verso G9, *Topologia differenziale*, G10, *Teoria dell'omotopia*, e G11, *Classi caratteristiche*: tutti i capitoli.
- Il percorso verso C30, *Analisi topologica dei dati*: il nucleo, poi il Capitolo 9.
- Un corso di un semestre: il nucleo, con le Sezioni 5.5 e 5.6 come progetto.
