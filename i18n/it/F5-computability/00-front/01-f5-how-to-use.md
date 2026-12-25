---
title: Come usare questo libro
source: content/F5-computability/00-front/01-f5-how-to-use.md
source_hash: "b84e3c9e"
translator: agent
reviewed_by: ""
---

Esiste un programma che legge un qualsiasi programma e dice se si ferma? Esiste un metodo che prende una qualsiasi equazione come $x^3 + y^3 + z^3 = 33$ e dice se ammette una soluzione in interi? Esiste una macchina che legge un enunciato di aritmetica e dice se è vera? La risposta a tutte e tre le domande è no, e questo libro lo dimostra. Per dimostrare che non esiste alcun algoritmo, abbiamo bisogno prima di una definizione esatta di algoritmo. F2 Logica ha usato le parole «calcolabile», «decidibile» ed «enumerabile» nel loro significato corrente, e ha enunciato alcuni teoremi su di esse senza dimostrazione. Questo libro rende esatte quelle parole, dimostra quei teoremi e prosegue verso i limiti del calcolo. La @fig:f5-chapter-graph mostra le quattro parti del libro, i capitoli di ciascuna e il modo in cui le parti dipendono l'una dall'altra.

::: figure fig:f5-chapter-graph {fig=f5-front-chapter-graph width=0.95}
Le quattro parti di questo libro e i capitoli di ciascuna. Una freccia da una parte a un'altra dice che la seconda usa la prima. Una freccia che segue da una catena di altre frecce non viene disegnata, così le parti formano una catena. La Parte I, in grigio, contiene i modelli di calcolo che ogni parte successiva usa. Il nucleo del libro è formato dai Capitoli da 1 a 4 e da 6 a 8.
:::

## Perché leggerlo

I computer eseguono programmi, e ogni programmatore ha incontrato un programma che non si ferma mai. Questo libro mostra che si tratta di una legge della matematica e non di un limite degli strumenti: nessun programma può decidere per ogni programma se si ferma. La stessa idea, una macchina riceve in ingresso la propria descrizione, porta ai teoremi di incompletezza di Gödel, al teorema di Tarski sulla verità e al teorema di Church sul problema della decisione in logica. Mostra anche che una descrizione minima di una stringa non è calcolabile e che il decimo problema di Hilbert, il problema di decidere se un'equazione polinomiale ha una soluzione in interi, non ha alcun algoritmo. Quell'ultimo teorema, di Matijasevič, Robinson, Davis e Putnam, è la pietra miliare del libro.

Il libro ha due facce. La prima è positiva: quattro modelli diversi di calcolo, macchine a registri, macchine di Turing, funzioni ricorsive e λ-calcolo, calcolano le stesse funzioni. Questa è la principale conferma della tesi di Church-Turing, che dice che queste funzioni sono esattamente quelle che un algoritmo calcola. La seconda faccia è negativa: esistono problemi che nessun algoritmo risolve, e si possono confrontare e ordinare. Alcuni sono più difficili del problema dell'arresto. Alcuni stanno in modo stretto tra i problemi decidibili e il problema dell'arresto.

Alla fine del libro potrai:

- scrivere programmi per macchine a registri, macchine di Turing e λ-calcolo, eseguirli nei simulatori del libro e leggere e controllare le loro tracce;
- dimostrare che questi modelli e le funzioni ricorsive parziali calcolano le stesse funzioni, e usare con cura la tesi di Church-Turing;
- dimostrare che la funzione di Ackermann-Péter è calcolabile ma non ricorsiva primitiva;
- costruire una macchina universale, dimostrare il teorema s-m-n e dimostrare che il problema dell'arresto non è decidibile;
- ridurre un problema a un altro, e dimostrare l'indecidibilità del problema della corrispondenza di Post, del problema della parola per i semigruppi e della validità degli enunciati del primo ordine;
- dimostrare il teorema di Rice, il teorema di Rice-Shapiro e il teorema di ricorsione di Kleene, e scrivere un programma che stampa sé stesso;
- dimostrare che un insieme è decidibile se e solo se esso e il suo complementare sono ricorsivamente enumerabili;
- dimostrare la rappresentabilità delle funzioni calcolabili nell'aritmetica di Robinson, i teoremi di incompletezza e il teorema di Tennenbaum, che F2 ha enunciato;
- collocare un insieme nella gerarchia aritmetica e dimostrare il teorema di Post sui salti;
- dimostrare che gli insiemi creativi sono completi, costruire un insieme semplice e seguire il metodo delle priorità di Friedberg e Muchnik;
- dimostrare che la complessità di Kolmogorov non è calcolabile e dimostrare il teorema di incompletezza di Chaitin;
- seguire la dimostrazione che ogni insieme ricorsivamente enumerabile è diofanteo, e dire perché il decimo problema di Hilbert non ha alcun algoritmo;
- passare da un modello di calcolo all'altro con una perdita di tempo polinomiale, e leggere il teorema di Cook e Levin come una forma limitata del teorema di Church.

## A chi è destinato questo libro

Il libro è per studenti del terzo anno universitario che hanno finito F2 Logic. È anche per adulti che studiano da soli e vogliono la teoria del calcolo con dimostrazioni complete, molte figure e programmi da eseguire. I programmatori che vogliono sapere che cosa un computer non può fare possono seguire un percorso più breve attraverso il libro (vedi «Percorsi di lettura» più avanti). D14 Complessità computazionale, F13 Teoria della dimostrazione e F21 Casualità algoritmica partono da questo libro, e F15 Storia della matematica moderna lo usa.

Ti servono l'induzione, le definizioni ricorsive, gli insiemi numerabili e il ragionamento diagonale di F1 Dimostrazioni. Da F2 ti servono la logica proposizionale e quella del primo ordine, il teorema di completezza, l'aritmetica di Peano e l'aritmetica di Robinson, le formule limitate, i numeri di Gödel, la funzione $\beta$ e gli enunciati dei teoremi di incompletezza. Fai prima il test della @sec:f5-are-you-ready. Ci vogliono circa 45 minuti. Ogni risposta indica la sezione di F1 o di F2 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi. Un teorema che il libro enuncia senza dimostrazione viene segnalato come tale, con l'indicazione della fonte.
5. Algoritmi. Ogni capitolo dà algoritmi con programmi nel linguaggio Go. Molti sono simulatori: una macchina a registri, una macchina di Turing, un valutatore di funzioni ricorsive, un riduttore di λ-termini. Ogni simulatore stampa la propria esecuzione come una traccia, una configurazione per riga, nella stessa forma delle tabelle del testo. Altri sono trasformatori di programmi, come il programma universale, il teorema s-m-n e la riduzione da una macchina a un insieme di domino. I programmi si trovano nella cartella `examples/F5` del codice sorgente del libro, con dei test che controllano ogni traccia che il testo stampa. La maggior parte delle figure del libro è disegnata a partire dall'uscita di un programma di questo tipo.
6. Lean. Alcuni teoremi del libro sono dimostrati anche in Lean, un programma che controlla ogni passo di una dimostrazione. La sua libreria Mathlib contiene funzioni ricorsive parziali, macchine di Turing, il problema dell'arresto e il teorema di Rice. Le note di ogni capitolo indicano i teoremi di Mathlib sul proprio argomento, e un esercizio chiede una dimostrazione in Lean. Puoi saltarli. F1, Capitolo 12 insegna a leggere Lean.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove conducono nella matematica successiva e altri libri.
9. Un riassunto.
10. Esercizi su una scala di quattro passi. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e da libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del proprio capitolo.

## Come leggere

Fai girare la macchina prima di leggere la dimostrazione. La definizione di una macchina è breve, ed è facile leggerla senza vedere che cosa fa. Digita nel simulatore una macchina del testo, eseguila con un ingresso piccolo e confronta la sua traccia con la tabella a pagina. Poi cambia un'istruzione e guarda che cosa si rompe.

Disegna la riduzione prima di scriverla. La maggior parte delle dimostrazioni di indecidibilità in questo libro ha la stessa forma: supponi una macchina che decide un problema, costruiscine un'altra che decide un altro problema e arriva a una contraddizione. Disegna la macchina che supponi come una scatola, disegna la nuova macchina intorno ad essa e segna sulle frecce le funzioni calcolabili. La figura di apertura di ogni dimostrazione di questo tipo mostra il disegno.

Leggi «per la tesi di Church-Turing» come una promessa. Quando il testo dice che una funzione è calcolabile per la tesi, significa che se ne può scrivere un programma, e che puoi scriverlo tu. I primi capitoli scrivono questi programmi per intero. Nei capitoli successivi li scrivono a parole, e tu puoi controllarne qualcuno con i simulatori.

Tieni separate le due specie di enunciato. «Ogni insieme di questa classe è decidibile» si dimostra dando un algoritmo. «Questo insieme non è decidibile» si dimostra mostrando che nessun algoritmo funziona, il che richiede la definizione esatta. La maggior parte degli errori in questa materia nasce dal confondere le due cose.

## Notazione

Una funzione parziale da $\mathbb{N}$ a $\mathbb{N}$ si scrive $f \colon \mathbb{N} \rightharpoonup \mathbb{N}$. Scriviamo $f(x)\!\downarrow$ quando $f$ è definita in $x$ e $f(x)\!\uparrow$ quando non lo è, e $f(x) \simeq g(x)$ quando entrambi i membri non sono definiti oppure entrambi lo sono e sono uguali. Il programma di indice $e$ calcola la funzione parziale $\varphi_e$, e $W_e$ è il suo dominio. $K$ è l'insieme dell'arresto $\{e : \varphi_e(e)\!\downarrow\}$. L'accoppiamento di F1 si scrive $\pi(x, y)$, e $\mu y$ è l'operatore del minimo. $T(e, x, s)$ è il predicato di Kleene e $U$ la funzione che legge l'uscita di un calcolo. Le riduzioni sono $A \le_m B$, $A \le_1 B$ e $A \le_T B$, e $A'$ è il salto di $A$. I gradi degli insiemi decidibili e di $K$ sono $\mathbf{0}$ e $\mathbf{0}'$. Le classi della gerarchia aritmetica sono $\Sigma_n$, $\Pi_n$ e $\Delta_n$. Nel λ-calcolo, $\lambda x.M$ è un'astrazione, $M \to_\beta N$ un passo di riduzione e $M \twoheadrightarrow_\beta N$ una sequenza di passi, e $c_n$ è il numerale di Church di $n$. Nel Capitolo 12, $C(x)$ è la complessità di Kolmogorov semplice di una stringa $x$ e $K(x)$ la sua complessità prefissa: l'argomento $x$ la distingue dall'insieme dell'arresto $K$. Nel Capitolo 14, $t_M(n)$ è il tempo di una macchina $M$ e $A \le_p B$ una riduzione in tempo polinomiale. Un riferimento come «F2, Teorema 11.6» rimanda a un enunciato numerato di F2.

## Le quattro parti

La Parte I, Capitoli da 1 a 5, riguarda i modelli di calcolo. Il Capitolo 1 definisce la macchina a registri, le funzioni calcolabili e gli insiemi decidibili, e mostra come i numeri codificano stringhe e liste. Il Capitolo 2 definisce la macchina di Turing e dimostra che calcola le stesse funzioni della macchina a registri. Il Capitolo 3 studia le funzioni ricorsive primitive, che terminano sempre, e la funzione di Ackermann-Péter, che è calcolabile ma non ricorsiva primitiva. Il Capitolo 4 aggiunge la ricerca illimitata, dimostra che le funzioni ricorsive parziali sono le funzioni calcolabili e discute la tesi di Church-Turing. Il Capitolo 5 è il λ-calcolo, un modello di calcolo del tutto privo di macchine.

La Parte II, Capitoli da 6 a 8, riguarda l'indecidibilità. Il Capitolo 6 costruisce un programma universale e dimostra che il problema dell'arresto non è decidibile. Il Capitolo 7 confronta i problemi per mezzo delle riduzioni, dimostra il teorema di Rice e trova problemi indecidibili su domino, parole, tassellazioni e logica del primo ordine. Il Capitolo 8 studia gli insiemi ricorsivamente enumerabili e dimostra il teorema di ricorsione di Kleene.

La Parte III, Capitoli da 9 a 11, riguarda la logica e la gerarchia dei problemi irrisolvibili. Il Capitolo 9 dimostra i teoremi di incompletezza di Gödel a partire dal problema dell'arresto, e con essi i teoremi che F2 ha enunciato senza dimostrazione. Il Capitolo 10 ordina gli insiemi secondo i quantificatori che li definiscono e secondo gli oracoli che li decidono. Il Capitolo 11 studia i gradi di insolubilità e risolve il problema di Post con il metodo delle priorità.

La Parte IV, Capitoli da 12 a 14, applica la teoria. Il Capitolo 12 misura l'informazione in una stringa con la sua descrizione più breve. Il Capitolo 13 dimostra che il decimo problema di Hilbert non ha alcun algoritmo, la pietra miliare del libro. Il Capitolo 14 conta i passi di un calcolo e costruisce il ponte verso le classi P e NP e verso il teorema di Cook e Levin.

## Percorsi di lettura

Puoi leggere il libro in ordine. I Capitoli da 1 a 4 e da 6 a 8 sono il nucleo, e la maggior parte dei percorsi inizia da essi. I percorsi qui sotto aggiungono capitoli in base all'obiettivo che hai. Un percorso può prendere come enunciati i risultati che cita da un capitolo che salta, e i Prerequisiti di ogni capitolo li indicano.

- Verso l'incompletezza: il nucleo, poi il Capitolo 9.
- Verso la pietra miliare: il nucleo, poi i Capitoli 9 e 13.
- Verso i gradi e la gerarchia: il nucleo, poi i Capitoli 9, 10 e 11.
- Per programmatori: Capitoli 1, 2, 5, 6, 7, 12 e 14.
- Verso D14 Complessità computazionale: Capitoli 1, 2, 4, 6, 7, 10 e 14.
- Verso F21 Casualità algoritmica: il nucleo, poi i Capitoli 9, 10 e 12.
- Un corso di un semestre: Capitoli da 1 a 4 e da 6 a 9.

Alcune sezioni concludono un capitolo con la parola «Link» nel titolo. Esse collegano il capitolo a un libro che non è un prerequisito di questo. I libri sono D2 Combinatoria per gli automi finiti, F4 Matematica formale per i termini tipizzati e F3 Teoria degli insiemi per gli ordinali. Gli altri sono T1 Elementi di teoria dei numeri per l'equazione di Pell e D12 Algoritmi per le classi P e NP. Puoi saltarli, e nessun capitolo successivo ne ha bisogno.
