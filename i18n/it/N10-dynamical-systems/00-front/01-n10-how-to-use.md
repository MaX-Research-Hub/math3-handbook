---
title: Come usare questo libro
source: content/N10-dynamical-systems/00-front/01-n10-how-to-use.md
source_hash: "5d61ec7f"
translator: agent
reviewed_by: ""
---

Premi un tasto di una calcolatrice ancora e ancora. Con il tasto del coseno i numeri si stabilizzano su 0,739085. Con un tasto per $x \mapsto 4x(1 - x)$ saltano senza fine e non si ripetono mai. Due valori iniziali che coincidono su dieci cifre danno numeri senza più niente in comune dopo quaranta pressioni. Un sistema dinamico è una regola che porta uno stato in avanti nel tempo, e questo libro studia che cosa succede quando la regola viene applicata molte volte. N4, *Equazioni differenziali*, ha studiato i flussi delle equazioni differenziali e ha dimostrato il teorema di Poincaré-Bendixson, che dice che le soluzioni limitate nel piano sono docili. Questo libro prosegue con le applicazioni e con i flussi in dimensioni superiori, dove non sempre sono docili. La @fig:n10-chapter-graph mostra le cinque parti del libro, i capitoli di ciascuna e il modo in cui le parti dipendono l'una dall'altra.

::: figure fig:n10-chapter-graph {fig=n10-front-chapter-graph width=0.95}
Le cinque parti di questo libro e i capitoli di ciascuna. Una freccia da una parte a un'altra dice che la seconda usa la prima. Una freccia che si ricava da una catena di altre frecce non è disegnata, così le parti formano una catena. La Parte I, in grigio, è il nucleo.
:::

## Perché leggerlo

L'iterazione è ovunque. Il metodo di Newton itera un'applicazione per trovare uno zero, e un modello di popolazione itera un'applicazione da un anno all'altro. L'applicazione di ritorno vicino a un'orbita periodica trasforma il flusso di un'equazione differenziale in un'applicazione iterata. I pianeti, il tempo atmosferico e il cuore sono sistemi dinamici, e lo sono anche lo shift di una successione di cifre e la rotazione di una circonferenza. I sistemi dinamici collegano anche parti della matematica pura. La teoria dei numeri incontra la dinamica nella rotazione di una circonferenza, la probabilità la incontra nelle medie di un'orbita, e l'analisi complessa la incontra negli insiemi di Julia di un polinomio.

Il libro pone due tipi di domanda. Il primo tipo è locale: che cosa fanno le orbite vicino a un punto fisso o a un'orbita periodica, e il quadro sopravvive quando si cambia un po' il sistema? Le loro risposte sono il teorema di Hartman-Grobman, il teorema della varietà stabile e la teoria delle biforcazioni. Il secondo tipo è globale: quanto possono essere complicate le orbite di un'applicazione? Le loro risposte sono la dinamica simbolica, l'entropia topologica e il ferro di cavallo di Smale, il punto più alto del libro. Il ferro di cavallo è un'applicazione del piano che contiene una copia di ogni successione di due simboli. Così una piccola regione del piano contiene orbite casuali come i lanci di una moneta.

Quando avrai finito il libro, potrai:

- calcolare punti fissi, punti periodici e la loro stabilità per applicazioni della retta, della circonferenza e del piano, e disegnare ragnatele e ritratti di fase;
- enunciare e usare il teorema di Hartman-Grobman e il teorema della varietà stabile per applicazioni e flussi, e dimostrarli con il principio delle contrazioni;
- decidere se un sistema è strutturalmente stabile nei casi semplici, e trovare le biforcazioni sella-nodo, di raddoppio (flip), a forcella, di Hopf e Neimark-Sacker di una famiglia;
- calcolare il numero di rotazione di un omeomorfismo della circonferenza e decidere quando è coniugato a una rotazione;
- spiegare la via al caos attraverso il raddoppio del periodo nella famiglia logistica, e usare il teorema di Sharkovskii e la derivata di Schwarz;
- codificare le orbite di un'applicazione con successioni di simboli, contare i punti periodici di un sottoshift con le potenze di una matrice, e dimostrare che il ferro di cavallo è coniugato allo shift;
- calcolare l'entropia topologica e gli esponenti di Ljapunov, e dire che cosa significa caos;
- calcolare le medie temporali lungo le orbite, dimostrare il teorema dell'equidistribuzione di Weyl e usarlo sulle cifre di $2^n$;
- riconoscere le applicazioni che conservano l'area, disegnare il ritratto di fase dell'applicazione standard e quello di un biliardo;
- disegnare gli insiemi di Julia di $z^2 + c$ e l'insieme di Mandelbrot, e dimostrare le loro prime proprietà.

## A chi è rivolto questo libro

Il libro è per studenti del terzo anno universitario che hanno finito N4, *Equazioni differenziali*, e G1, *Topologia*. È anche per adulti che studiano da soli e vogliono la teoria dei sistemi dinamici con dimostrazioni complete e molte figure. Scienziati e ingegneri che incontrano il caos nei modelli possono seguire un percorso più breve attraverso il libro (vedi «Percorsi di lettura» più sotto). N16, *Teoria ergodica*, e N41, *Dinamica olomorfa*, partono da questo libro. A23, *Gruppi ordinabili*, C20, *Matematica della Terra e del cielo*, C23, *Biologia matematica*, e C24, *Teoria del controllo*, lo usano.

Ti servono i punti fissi e le iterazioni di N1, la derivata e il teorema della funzione inversa di N2, gli spazi metrici, la compattezza, l'insieme di Cantor e il principio delle contrazioni di N3. Ti servono i sistemi lineari, i flussi, la linearizzazione in un equilibrio, le funzioni di Ljapunov e l'applicazione di Poincaré di N4. Da G1 ti servono le topologie prodotto e il cubo di Cantor, e da A2 la forma di Jordan, il raggio spettrale e il teorema di Perron-Frobenius. Prima fai il test «Sei pronto?» (@sec:n10-are-you-ready). Ci vogliono circa 45 minuti. Ogni risposta indica la sezione di N1, N2, N3, N4, G1 o A2 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi. Un teorema che il libro enuncia senza dimostrazione lo dice, e indica una fonte. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Ogni capitolo dà algoritmi con programmi nel linguaggio Go. Esempi: le orbite e le ragnatele di un'applicazione, la continuazione di un punto fisso al variare di un parametro e il numero di rotazione di un'applicazione della circonferenza. Altri disegnano il diagramma di biforcazione della famiglia logistica, contano i punti periodici di un sottoshift e trovano il tempo di fuga di un insieme di Julia. I programmi sono nella cartella `examples/N10` dei sorgenti del libro, con test che confrontano i loro numeri con valori esatti. La maggior parte delle figure del libro è disegnata a partire dai risultati di un programma di questo tipo.
6. Riquadri con il titolo «In Lean». Alcuni teoremi del libro sono dimostrati anche in Lean, un programma che controlla ogni passo di una dimostrazione. Il riquadro dà il nome del teorema in Lean e il suo enunciato così come Lean lo legge. Puoi saltare questi riquadri. F1, Capitolo 12 insegna a leggerle.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro gradini. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta del metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e da libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

## Come leggere

Disegna prima la figura. Prima di leggere una dimostrazione su un'applicazione della retta, disegna il suo grafico e la diagonale e segui un'orbita con una ragnatela. Prima di leggere una dimostrazione su un'applicazione del piano, disegna un quadrato e la sua immagine. La maggior parte delle dimostrazioni di questo libro trasforma una figura di questo tipo in stime.

Esegui i programmi. Un sistema dinamico nasconde il suo comportamento finché non si itera molte volte, e un computer lo fa più in fretta di te con una matita. Cambia il parametro di una famiglia e guarda come cambia la figura. Poi chiediti perché è cambiata e trova il teorema che lo dice.

Non fidarti troppo di un'orbita calcolata. Un computer arrotonda ogni numero, e in un sistema caotico un piccolo errore cresce in fretta. Il Capitolo 10 mostra perché le figure sono comunque giuste: un'orbita calcolata resta vicina a una vera orbita, anche quando è lontana dalla vera orbita con la stessa condizione iniziale.

## Notazione

L'applicazione è $f$, e $f^n$ è la sua $n$-esima iterata, $f \circ \cdots \circ f$ con $n$ fattori; non è mai una potenza. L'orbita di $x$ è $x, f(x), f^2(x), \ldots$. L'insieme dei punti fissi è $\operatorname{Fix}(f)$ e l'insieme dei punti di periodo $n$ è $\operatorname{Per}_n(f)$. Il flusso di un sistema autonomo è $\varphi_t$, come in N4. Gli sottospazi stabile e instabile di un'applicazione lineare sono $E^s$ ed $E^u$, e le varietà stabile e instabile di un punto fisso $p$ sono $W^s(p)$ e $W^u(p)$. Il numero di rotazione di un omeomorfismo della circonferenza è $\rho(f)$; in A2 la stessa lettera è il raggio spettrale, e questo libro dice quale dei due significa quando compaiono entrambi. La derivata di Schwarz è $Sf$. Lo shift è $\sigma$, lo spazio delle successioni di due simboli è $\Sigma_2$ e un sottoshift di tipo finito con matrice $A$ è $\Sigma_A$. L'entropia topologica è $h_{\mathrm{top}}(f)$ e l'esponente di Ljapunov in $x$ è $\lambda(x)$. Il toro è $\mathbb{T}^2$. L'insieme di Julia pieno e l'insieme di Julia di $z^2 + c$ sono $K_c$ e $J_c$, e l'insieme di Mandelbrot è $M$. Un riferimento come «N4, Teorema 9.4» indica un enunciato numerato in N4.

## Le cinque parti

La Parte I, Capitoli da 1 a 3, è il nucleo. Il Capitolo 1 introduce applicazioni e flussi, orbite, punti fissi, punti periodici e coniugazione, con l'applicazione di raddoppio, l'applicazione a tenda e l'applicazione logistica come esempi. Il Capitolo 2 dimostra il teorema di Hartman-Grobman per applicazioni e flussi in qualsiasi dimensione. Il Capitolo 3 dimostra il teorema della varietà stabile e incontra i punti omoclinici. La Parte II, Capitoli 4 e 5, chiede quali sistemi conservano il loro quadro dopo piccole modifiche e che cosa succede quando il quadro cambia: stabilità strutturale e biforcazioni dei punti fissi e delle orbite periodiche. La Parte III, Capitoli 6 e 7, riguarda le applicazioni di una dimensione: il numero di rotazione di un omeomorfismo della circonferenza, e la famiglia logistica con la sua cascata di raddoppi del periodo. La Parte IV, Capitoli da 8 a 10, riguarda il caos: dinamica simbolica, il ferro di cavallo di Smale, il punto più alto del libro, ed entropia topologica ed esponenti di Ljapunov. La Parte V, Capitoli da 11 a 13, guarda l'argomento da altri tre lati: le medie di un'orbita, le applicazioni che conservano l'area e gli insiemi di Julia dei polinomi complessi.

## Percorsi di lettura

Puoi leggere il libro in ordine. I Capitoli da 1 a 3 sono il nucleo, e la maggior parte dei percorsi inizia da qui. I percorsi qui sotto aggiungono capitoli secondo il libro che leggerai dopo.

- Dinamica unidimensionale: Capitoli 1, 6, 7, 8 e 10.
- Verso il ferro di cavallo: il nucleo, poi i Capitoli 4, 7, 8 e 9.
- Verso N16, *Teoria ergodica*: Capitoli 1, 6, 8, 10 e 11, con le loro sezioni «Collegamento».
- Verso N41, *Dinamica olomorfa*: Capitoli 1, 7, 8 e 13.
- Per scienziati e ingegneri: Capitoli 1, 2, 3, 5, 7, 10 e 12.
- Un corso di un semestre: Capitoli da 1 a 3, 5 e da 7 a 9.

Alcuni capitoli finiscono con una sezione che ha la parola «Collegamento» nel titolo. Queste sezioni collegano il capitolo a un libro che non è un prerequisito di questo: N5, *Analisi complessa*, N6, *Misura*, o T1, *Teoria elementare dei numeri*. Puoi saltarle, e nessun capitolo successivo le richiede.
