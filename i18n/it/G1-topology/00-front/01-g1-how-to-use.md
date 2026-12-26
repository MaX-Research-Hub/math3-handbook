---
title: Come usare questo libro
source: content/G1-topology/00-front/01-g1-how-to-use.md
source_hash: "3190dcc3"
translator: agent
reviewed_by: ""
---

In N3 hai studiato gli spazi metrici. Una distanza dava le palle aperte, le palle aperte davano gli insiemi aperti, e gli insiemi aperti davano convergenza, continuità, compattezza e connessione. Molte dimostrazioni di N3 usano solo tre fatti sugli insiemi aperti. L'insieme vuoto e l'intero spazio sono aperti, un'unione di insiemi aperti è aperta e l'intersezione di due insiemi aperti è aperta. Questo libro prende questi tre fatti come assiomi. Un insieme con una famiglia di sottoinsiemi che li soddisfa è uno spazio topologico, e il libro chiede quali teoremi di N3 restano validi in uno spazio topologico e quali richiedono qualcosa in più. La risposta dà una scala di condizioni su uno spazio, dalla più debole alla metrizzabilità. Il traguardo del libro è nel Capitolo 9, il teorema di Tychonoff: ogni prodotto di spazi compatti è compatto. La dimostrazione usa gli ultrafiltri, e il teorema è equivalente all'assioma di scelta di F3. La @fig:g1-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:g1-chapter-graph {fig=g1-front-chapter-graph width=0.95}
I dodici capitoli di questo libro in quattro parti, con titoli brevi. Ogni parte usa la Parte I, quindi la Parte I è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Ogni parte usa tutte le parti che la precedono.
:::

## Perché leggerlo

La topologia è il linguaggio della continuità. L'analisi la usa per gli spazi di funzioni, dove nessuna singola distanza dà la convergenza giusta. La geometria la usa per superfici e varietà, che si costruiscono incollando pezzi del piano. L'algebra la usa per gruppi come la circonferenza e i gruppi di matrici, e la logica la usa per gli spazi di ultrafiltri. Il lavoro lo fanno sempre le stesse poche idee: insiemi aperti, applicazioni continue, prodotti e quozienti, compattezza e connessione. Una libreria di matematica formale come Mathlib enuncia tutti i suoi limiti con queste idee, usando i filtri come strumento principale, e l'esercizio in Lean di ogni capitolo mostra come.

Quando avrai finito il libro, potrai:

- definire una topologia tramite insiemi aperti, insiemi chiusi, un operatore di chiusura, intorni, una base o una sottobase, e passare da una all'altra;
- costruire sottospazi, prodotti, quozienti e spazi incollati da pezzi, e dimostrare con le proprietà universali che un'applicazione è continua;
- dimostrare che uno spazio è connesso, connesso per archi, compatto o localmente compatto, e usare queste proprietà per distinguere gli spazi;
- collocare uno spazio sulla scala degli assiomi di numerabilità e di separazione, e dare un controesempio per ogni passo che non vale;
- dimostrare il lemma di Urysohn e il teorema di estensione di Tietze, e usare le partizioni dell'unità;
- lavorare con reti e filtri dove le successioni non bastano, e caratterizzare la compattezza con gli ultrafiltri;
- dimostrare il teorema di Tychonoff con gli ultrafiltri, e dire quanta scelta richiede;
- dimostrare il teorema di metrizzazione di Urysohn, e enunciare il teorema di Nagata e Smirnov e il teorema di Stone;
- dire quali spazi sono completamente metrizzabili o polacchi, e usare il teorema di Baire negli spazi localmente compatti;
- dare a uno spazio di applicazioni continue la topologia giusta, e usare la legge esponenziale e il teorema di Ascoli generale.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno finito N3, *Analisi reale*, e F3, *Teoria degli insiemi*. È anche per adulti che studiano da autodidatti e vogliono il quadro generale degli spazi che hanno incontrato nell'analisi. G5, *Topologia algebrica*, G4, *Varietà*, N6, *Misura*, e F6, *Teoria delle categorie*, partono da qui.

Da N3 ti servono soprattutto i Capitoli da 2 a 6: insiemi aperti e chiusi, completezza, compattezza, continuità e connessione negli spazi metrici. Il Capitolo 11 di questo libro usa N3, Capitoli 3 e 9, sulla completezza e il teorema di Baire. Il Capitolo 12 usa N3, Capitoli 7 e 10, sulla convergenza uniforme e il teorema di Arzelà-Ascoli. Da F3 ti servono gli ordinali e il primo ordinale non numerabile $\omega_1$ (Capitoli 3 e 6) e i cardinali di $\mathbb{R}$ e del suo insieme delle parti (Capitolo 6). Ti serve anche l'assioma di scelta con il lemma di Zorn (Capitolo 7). I Capitoli 8 e 9 usano anche i filtri e gli ultrafiltri su un insieme di F3, Capitolo 9. Molti lettori conoscono anche N2, *Analisi in più variabili*, e F2, *Logica*. Questo libro non li richiede, ma le sue sezioni «Collegamento» dicono dove si incontrano. Fai prima il test della @sec:g1-are-you-ready. Servono circa 50 minuti. Ogni risposta indica la sezione di N3 o F3 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come si svolge un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro, di N3 e di F3 che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con un piccolo esempio che puoi verificare a mano: una topologia su tre punti, un sottoinsieme del piano, un quadrato con i lati incollati. Poi dà definizioni, teoremi con dimostrazioni complete e altri esempi. Una casella con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/G1` del sorgente del libro, con test che li verificano. Elencano tutte le topologie su un insieme finito, trovano l'orbita di un insieme tramite chiusura e complementazione, classificano gli spazi finiti secondo gli assiomi di separazione e calcolano una funzione di Urysohn su una griglia.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove portano nella matematica successiva e altri libri.
8. Un riepilogo.
9. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.
10. Un esercizio in Lean. Ti chiede di enunciare un risultato del capitolo in Mathlib e di dimostrarlo, e la sua soluzione è una breve dimostrazione verificata con Lean 4 e Mathlib. Puoi saltare questi esercizi senza perdere nulla per il resto del libro.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Quasi tutte sono brevi e seguono dalle definizioni con una sola idea. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovare l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Prova ogni definizione su spazi piccoli. Una topologia su due o tre punti, la retta reale con la sua topologia usuale, la topologia cofinita su $\mathbb{N}$ e lo spazio degli ordinali $[0, \omega_1)$ mostrano la maggior parte delle idee del libro. Disegna figure: uno spazio come regione del piano, un insieme aperto come regione con un bordo tratteggiato, un quoziente come figura con i lati incollati. Poi confronta ogni figura con la definizione, perché una figura può nascondere un caso.

Tieni un elenco di controesempi. In gran parte la topologia consiste nel sapere quali condizioni ne implicano altre, e per ogni implicazione falsa c'è uno spazio che lo mostra. Il Capitolo 6 raccoglie questi spazi in una tabella.

## Notazione

Gli spazi sono $X$, $Y$ e $Z$, e i loro punti sono $x$, $y$ e $z$. Una topologia è $\mathcal{T}$, e $(X, \mathcal{T})$ è uno spazio topologico; il testo scrive $X$ quando la topologia è chiara. Le famiglie di insiemi si scrivono con lettere calligrafiche, come $\mathcal{B}$ per una base e $\mathcal{U}$ per un ricoprimento aperto. $\overline{A}$ oppure $\operatorname{cl} A$ è la chiusura di $A$, $\operatorname{int} A$ è il suo interno e $\partial A$ è il suo bordo. $\mathcal{N}(x)$ è la famiglia degli intorni di $x$, ed è anche il filtro degli intorni di $x$ a partire dal Capitolo 8.

$\prod_{i \in I} X_i$ è il prodotto di una famiglia di spazi, con proiezioni $\pi_i$, e $X^I$ è il prodotto di copie di $X$. $X / {\sim}$ è il quoziente di $X$ rispetto a una relazione di equivalenza, e $X / A$ è il quoziente che contrae il sottoinsieme $A$ a un punto. $S^n$ è la sfera unitaria in $\mathbb{R}^{n+1}$, $D^n$ è la palla unitaria chiusa in $\mathbb{R}^n$ e $\mathbb{R}P^n$ è lo spazio proiettivo reale. $C(X, Y)$ è l'insieme delle applicazioni continue da $X$ a $Y$, e il testo dice quale topologia ha. $\omega_1$ è il primo ordinale non numerabile di F3, e $\beta X$ è la compattificazione di Stone-Čech del Capitolo 9.

Mathlib scrive `TopologicalSpace X` per una topologia su un tipo `X`, `IsOpen s` per un insieme aperto, `closure s` per la chiusura, `𝓝 x` per il filtro degli intorni e `Continuous f` per un'applicazione continua. Gli esercizi in Lean dicono che cosa significa ogni nome. Un riferimento come «N3, Sezione 2.3» punta a una sezione di N3.

## Le quattro parti

La Parte I, Capitoli da 1 a 3, dà gli spazi e le applicazioni. Enuncia gli assiomi di una topologia in cinque forme equivalenti e definisce le applicazioni continue e gli omeomorfismi. Poi costruisce spazi nuovi a partire da spazi vecchi come sottospazi, prodotti e quozienti, con il toro, il nastro di Möbius e il piano proiettivo come esempi. La Parte II, Capitoli da 4 a 7, studia le proprietà degli spazi: connessione, compattezza, assiomi di numerabilità e assiomi di separazione. Si conclude con i due teoremi che rendono continue le funzioni su uno spazio normale: il lemma di Urysohn e il teorema di estensione di Tietze. La Parte III, Capitoli 8 e 9, sostituisce le successioni con reti e filtri, caratterizza la compattezza con gli ultrafiltri e dimostra il teorema di Tychonoff, con la compattificazione di Stone-Čech come applicazione principale. La Parte IV, Capitoli da 10 a 12, torna agli spazi metrici. Chiede quali spazi sono metrizzabili, quali sono completamente metrizzabili e quale topologia deve avere uno spazio di applicazioni continue.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ognuno porta a un gruppo di libri successivi.

- Il percorso verso il traguardo, il teorema di Tychonoff: Capitoli da 1 a 3 e 5, poi Capitoli 8 e 9.
- Il percorso verso le varietà e la topologia algebrica (G4 e G5): Capitoli da 1 a 7, poi Sezioni 10.1, 10.2 e 10.4, e Sezione 12.4.
- Il percorso verso la misura e l'analisi funzionale (N6 e N7): Capitoli da 1 a 3, Capitoli da 5 a 7, Capitolo 9, e Capitoli 11 e 12.
- Il percorso per chi conosce bene gli spazi metrici: Capitoli da 1 a 3 in fretta, poi Capitoli da 6 a 12.
