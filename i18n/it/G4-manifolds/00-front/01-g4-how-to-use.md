---
title: Come usare questo libro
source: content/G4-manifolds/00-front/01-g4-how-to-use.md
source_hash: "4620674a"
translator: agent
reviewed_by: ""
---

La superficie della Terra è sferica, ma ogni pagina di un atlante è una carta piatta. Dove due pagine si sovrappongono, una regola trasforma le coordinate di una pagina nelle coordinate dell'altra. Una varietà è uno spazio con un atlante di questo tipo. Intorno a ogni punto assomiglia a un insieme aperto di $\mathbb{R}^n$, e il calcolo differenziale funziona in ogni carta. N2, *Analisi in più variabili* ha fatto il calcolo differenziale sugli insiemi aperti di $\mathbb{R}^n$, e G1, *Topologia* ha studiato gli spazi senza coordinate. Questo libro mette insieme le due cose. Definisce vettori tangenti, campi vettoriali, flussi e forme differenziali su una varietà, e mostra che non dipendono dalla carta. Si conclude con il teorema di Stokes su una varietà, la coomologia di de Rham, il teorema di Frobenius e i primi fatti sui gruppi di Lie. Quattro spazi tornano in ogni capitolo: la sfera $S^2$, il toro $T^2$, il piano proiettivo reale $\mathbb{R}P^2$ e il gruppo delle rotazioni $SO(3)$. La @fig:g4-chapter-graph mostra i dodici capitoli e il modo in cui dipendono l'uno dall'altro.

::: figure fig:g4-chapter-graph {fig=g4-front-chapter-graph width=0.95}
I dodici capitoli di questo libro, con titoli brevi, colorati per parte. Una freccia da un capitolo a un altro dice che il secondo capitolo usa direttamente il primo. La riga superiore va dalle carte agli spazi tangenti e al teorema del rango, e quella centrale aggiunge il teorema di Sard, i fibrati e i tensori. La riga inferiore va dalle forme al teorema di Stokes, alla coomologia di de Rham e al teorema di Frobenius.
:::

## Perché leggerlo

La maggior parte degli spazi della matematica e della fisica moderne sono varietà. Le posizioni di un corpo rigido formano il gruppo $SO(3)$, e le posizioni di un pendolo doppio formano un toro. Gli stati di un sistema meccanico formano il fibrato cotangente del suo spazio delle posizioni. Lo spazio-tempo della relatività generale è una varietà di dimensione 4, e le teorie di gauge della fisica delle particelle si costruiscono su gruppi di Lie e fibrati. In robotica le pose di un braccio formano una varietà, e un pianificatore di cammini lavora nelle sue carte. In statistica e nell'apprendimento automatico i dati spesso stanno vicino a una varietà di dimensione piccola dentro uno spazio di dimensione grande. In matematica questo libro è la base di G8, *Geometria riemanniana*, G9, *Topologia differenziale*, G12, *Gruppi di Lie* e dei volumi su meccanica e fisica.

N2 ha dimostrato il teorema di Stokes per catene di cubi e per superfici nello spazio, e ha enunciato il lemma di Poincaré. G1 ha definito le varietà topologiche e le partizioni dell'unità. Questo libro dimostra il teorema di Stokes per ogni varietà compatta orientata con bordo (Capitolo 9), e dimostra il lemma di Poincaré con un operatore di omotopia (Capitolo 10). Dimostra anche i teoremi di Sard e Whitney (Capitolo 4) e di Frobenius (Capitolo 11). Calcola la coomologia di de Rham delle sfere e dei tori, e mostra che un diffeomorfismo non la cambia (Capitolo 10).

Alla fine del libro potrai:

- costruire una varietà liscia a partire da un atlante e dimostrare che $S^n$, $T^n$, $\mathbb{R}P^n$, le grassmanniane, $SO(3)$ e la palla chiusa sono varietà, con o senza bordo;
- calcolare spazi tangenti e differenziali in carte, e passare tra velocità di curve, derivazioni e coordinate;
- usare il teorema del rango e i valori regolari per dimostrare che un insieme di livello come $O(n)$ o $SO(3)$ è una sottovarietà, e distinguere un embedding da un'immersione iniettiva;
- incollare oggetti locali con partizioni dell'unità, dimostrare il teorema di Sard e costruire un embedding di una varietà compatta di dimensione $n$ in $\mathbb{R}^{2n+1}$;
- trovare il flusso di un campo vettoriale, calcolare parentesi di Lie e derivate di Lie, e usarle per stabilire se due flussi commutano;
- lavorare con fibrati vettoriali, il fibrato tangente e il fibrato normale, e metriche riemanniane;
- calcolare con forme differenziali su varietà: prodotto esterno, pullback, derivata esterna, prodotto interno e formula di Cartan;
- stabilire se una varietà è orientabile, integrare una forma su una varietà orientata, e dimostrare e usare il teorema di Stokes;
- calcolare la coomologia di de Rham di sfere, tori e $\mathbb{R}P^n$, e usare il grado di un'applicazione;
- stabilire con il teorema di Frobenius se un campo di piani ha varietà integrali;
- calcolare l'algebra di Lie e l'applicazione esponenziale di un gruppo di matrici, e dimostrare che $SU(2)$ è un rivestimento doppio di $SO(3)$.

## A chi è destinato questo libro

Il libro è per gli studenti del terzo anno universitario che hanno già finito G1, *Topologia*, A2, *Algebra lineare avanzata* e N2, *Analisi in più variabili*. È anche per gli adulti che studiano da soli e vogliono il linguaggio della geometria e della fisica moderne. Puoi leggerlo con un gruppo di amici: le figure e i calcoli di ogni sezione si condividono e si verificano bene insieme.

Da G1 ti servono i Capitoli 1-7 su spazi, applicazioni, quozienti, connessione, compattezza, numerabilità e partizioni dell'unità. Ti servono anche le Sezioni 10.1, 10.2 e 10.4 sulla metrizzazione e sugli spazi paracompatti, e la Sezione 12.4 sulla legge esponenziale. Da A2 ti servono i quozienti e la dualità (Capitoli 2 e 3), le forme bilineari (Capitolo 10), i prodotti tensoriali (Capitolo 11) e l'algebra esterna (Capitolo 12). Da N2 ti servono la derivata totale (Capitolo 4), i teoremi della funzione inversa e delle funzioni implicite (Capitolo 8), e il cambio di variabili (Capitolo 11). Ti servono anche gli integrali di linea e il teorema di Green (Capitoli 12 e 13), i teoremi di Stokes e di Gauss (Capitolo 15) e la prima occhiata alle forme (Capitolo 16). Questo libro non insegna di nuovo questi argomenti. Ogni capitolo inizia con un breve paragrafo che richiama i risultati che usa, con un rimando, e poi prosegue.

G3, *Curve e superfici* non è necessario. Se lo hai letto, le sezioni «Collegamento» alla fine di alcuni capitoli sono per te. Mostrano come le superfici di G3, la sua prima forma fondamentale e il suo teorema di Gauss-Bonnet si inseriscono in questo libro. Puoi saltare queste sezioni.

Fai prima il test @sec:g4-are-you-ready. Servono circa 60 minuti. Ogni risposta indica la sezione di G1, A2 o N2 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come si svolge un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni idea nuova inizia con un esempio su uno dei quattro spazi di prova, con una figura, e solo poi arriva la definizione. Vengono poi i teoremi con le dimostrazioni complete, e altri esempi. Una dimostrazione lunga inizia con un piano in passi numerati. Un riquadro intitolato «Attenzione» segnala un errore facile da commettere.
5. Esempi che falliscono. Ogni teorema è accompagnato da un esempio che mostra perché ogni ipotesi è necessaria. Tra questi ci sono la retta con due origini, la figura a otto, la retta densa sul toro, il nastro di Möbius e la forma dell'angolo sul piano forato.
6. Algoritmi. Ogni capitolo ha una sezione con un programma in linguaggio Go. I programmi sono nella cartella `examples/G4` del codice sorgente del libro, con i test che li controllano. I programmi verificano le applicazioni di transizione di un atlante, trovano il rango di un'applicazione, seguono il flusso di un campo vettoriale e calcolano le parentesi di Lie. Calcolano anche prodotti esterni e derivate esterne, integrano forme su $S^2$ e $T^2$, trovano i numeri di Betti e calcolano l'esponenziale di una matrice.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note, un riassunto ed esercizi. Le note danno la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.

Questo libro non ha riquadri con codice Lean. La libreria Lean Mathlib contiene varietà lisce, spazi tangenti, gruppi di Lie e la derivata esterna su insiemi aperti di uno spazio vettoriale, quindi molte definizioni di questo libro hanno una versione formale. Ogni capitolo ha un esercizio in Lean, un programma che verifica ogni passo di una dimostrazione. F1, Capitolo 12 insegna a leggere il Lean.

## Come leggere

Disegna la figura. Una varietà non ha una figura sua, ma ognuno dei quattro spazi di prova ce l'ha. $S^2$ è la sfera nello spazio, $T^2$ è un quadrato con i lati opposti incollati, e $\mathbb{R}P^2$ è un disco con incollati a coppie i punti opposti del bordo. $SO(3)$ è una palla di raggio $\pi$ con incollati a coppie i punti opposti del bordo. Quando una definizione è astratta, provala prima su questi quattro spazi. Poi calcola la quantità del teorema in due carte, e verifica che le due risposte coincidano.

Molti calcoli di questo libro sono in coordinate, ed è facile commettere un errore di segno o di indice. Verifica ogni risultato sulla sfera, dove le due carte stereografiche danno ogni formula due volte. I programmi in Go del libro possono controllare l'algebra, ma fai i primi esempi a mano.

## Notazione

Una varietà è $M$ o $N$, di dimensione $n$, e una carta è $(U, \varphi)$ con le coordinate $(x^1, \dots, x^n)$. Gli indici delle coordinate sono in alto e quelli dei covettori sono in basso. I primi cinque capitoli non usano la convenzione di somma. Il semispazio superiore chiuso è $\mathbb{H}^n$.

I simboli nuovi sono questi. Il Capitolo 2 scrive $C^\infty(M)$ per le funzioni lisce su $M$, $T_pM$ per lo spazio tangente in $p$, $dF_p$ per il differenziale di un'applicazione $F$ in $p$, e $\partial/\partial x^i|_p$ per i vettori tangenti coordinati. Scrive anche $TM$ per il fibrato tangente, $T^*_pM$ e $T^*M$ per lo spazio cotangente e il fibrato cotangente, e $dx^i|_p$ per i covettori coordinati. Il Capitolo 5 scrive $\mathfrak{X}(M)$ per i campi vettoriali, $\theta_t$ per un flusso e $[X, Y]$ per la parentesi di Lie. Il Capitolo 7 scrive $g$ per una metrica riemanniana e $\mathcal{L}_X$ per la derivata di Lie. Il Capitolo 8 scrive $\Omega^k(M)$ per le $k$-forme, $F^*$ per il pullback e $\iota_X$ per il prodotto interno. Il Capitolo 9 scrive $dV_g$ per la forma di volume di una metrica, e $dA$ su una superficie. Il Capitolo 10 scrive $H^k_{\mathrm{dR}}(M)$ per la coomologia di de Rham, $b_k(M)$ per i numeri di Betti e $\deg F$ per il grado di un'applicazione. Il Capitolo 12 scrive $G$ per un gruppo di Lie con l'elemento neutro $e$, $\mathfrak{g}$ per la sua algebra di Lie e $\exp$ per la sua applicazione esponenziale. G3 usa $\exp_p$ e $N$ con altri significati, e il contesto tiene le cose separate. Un rimando come «N2, Sezione 8.3» punta a una sezione di N2.

## Le quattro parti

La Parte I, i Capitoli 1-4, costruisce gli oggetti. Il Capitolo 1 definisce le varietà lisce con i loro atlanti, e il Capitolo 2 definisce le applicazioni lisce, i vettori tangenti e i differenziali. Il Capitolo 3 dimostra il teorema del rango e studia submersioni, immersioni, embedding e sottovarietà. Il Capitolo 4 costruisce le funzioni a gobba e le partizioni dell'unità, e dimostra i teoremi di Sard e Whitney. La Parte II, i Capitoli 5-7, mette i campi sulla varietà. Il Capitolo 5 studia i campi vettoriali, i loro flussi e la parentesi di Lie. Il Capitolo 6 studia i fibrati vettoriali, e il Capitolo 7 studia i campi tensoriali, le metriche riemanniane e la derivata di Lie. La Parte III, i Capitoli 8-10, integra. Il Capitolo 8 definisce le forme differenziali su una varietà e la derivata esterna. Il Capitolo 9 definisce l'orientamento, integra le forme e dimostra il teorema di Stokes. Il Capitolo 10 costruisce la coomologia di de Rham e la calcola per le sfere, i tori e gli spazi proiettivi. La Parte IV, i Capitoli 11 e 12, studia due tipi di struttura. Il Capitolo 11 dimostra il teorema di Frobenius sui campi di piani, e il Capitolo 12 è una prima occhiata ai gruppi di Lie.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ognuno porta a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: i Capitoli 1-5 e 7-9, e le Sezioni 10.1-10.4.
- Il percorso breve verso il traguardo: i Capitoli 1 e 2, le Sezioni 3.1-3.5, 4.1-4.3, 7.1 e 7.2, e i Capitoli 8-10.
- Il percorso sui gruppi di Lie, verso G12, *Gruppi di Lie* e i volumi di fisica: i Capitoli 1-3, 5 e 12, e la Sezione 7.3.
- Il percorso verso G8, *Geometria riemanniana*: i Capitoli 1-10, le Sezioni 11.1-11.4, e il Capitolo 12.
- Il percorso di calcolo: le sezioni di ogni capitolo che contengono programmi in Go, nell'ordine in cui seguono le sezioni precedenti del capitolo, con gli esercizi di calcolo.
