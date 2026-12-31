---
title: Come usare questo libro
source: content/D3-graph-theory/00-front/01-d3-how-to-use.md
source_hash: "68759917"
translator: agent
reviewed_by: ""
---

Il grafo di Petersen ha 10 vertici e 15 archi, e ogni vertice ha tre vicini. Non ha un ciclo che passa per tutti i suoi vertici, i suoi archi richiedono quattro colori e non si può disegnare sul piano senza intersezioni. Ognuno di questi tre fatti ha una dimostrazione breve, e ciascuno è il primo caso di un teorema di questo libro. D1 Matematica discreta ti ha insegnato grafi, alberi, accoppiamenti, colorazioni e grafi piani. Ha enunciato senza dimostrazione alcuni dei teoremi principali della materia. Questo libro li dimostra e poi prosegue con connettività, colorazioni con liste, grafi estremali, grafi orientati e autovalori dei grafi. Si conclude con il teorema di Kuratowski: un grafo è planare se e solo se non contiene una suddivisione di $K_5$ o $K_{3,3}$. La @fig:d3-chapter-graph mostra i dodici capitoli e come dipendono l'uno dall'altro.

::: figure fig:d3-chapter-graph {fig=d3-front-chapter-graph width=0.95}
I dodici capitoli di questo libro con titoli brevi, colorati secondo la parte. Una freccia da un capitolo a un altro dice che il secondo capitolo usa direttamente il primo. La riga centrale contiene i capitoli sulla connettività, gli accoppiamenti e le colorazioni, che portano al teorema di Kuratowski nel Capitolo 12. La riga superiore porta dai cicli hamiltoniani e dai grafi orientati alle matrici di un grafo.
:::

## Perché leggerlo

I grafi modellano reti di strade, computer, molecole, persone e compiti. Una domanda su una rete è spesso una domanda su un grafo. Quanti collegamenti possono guastarsi prima che la rete si spezzi? Come accoppiamo i nodi, mettiamo in orario compiti in conflitto o disegniamo la rete senza intersezioni? I teoremi di questo libro rispondono in modo esatto a queste domande, e molte delle loro dimostrazioni sono anche algoritmi. Il libro ti prepara a D4 Metodo probabilistico, D7 Combinatoria estremale, D10 Teoria strutturale dei grafi e D12 Algoritmi. Ti prepara anche a D13 Insiemi parzialmente ordinati, reticoli e matroidi, D22 Teoria spettrale dei grafi ed espansori, e C7 Ottimizzazione combinatoria.

D1 enuncia cinque teoremi senza dimostrazione, e questo libro li dimostra tutti. Sono il teorema di Tutte sugli accoppiamenti perfetti (Capitolo 2), il teorema di Brooks (Capitolo 5), il teorema di Vizing (Capitolo 6), il teorema matrice-albero (Capitolo 10) e il teorema di Kuratowski (Capitolo 12).

Quando avrai finito il libro, potrai:

- trovare i blocchi e i vertici di taglio di un grafo, costruire una decomposizione in orecchie di un grafo 2-connesso e dimostrare il teorema di Menger nelle sue forme per vertici e per archi;
- dimostrare il teorema di Tutte e la formula di Tutte-Berge, trovare la decomposizione di Gallai-Edmonds di un grafo ed eseguire a mano l'algoritmo dei fiori di Edmonds;
- dimostrare i teoremi di Petersen sugli 1-fattori e sui 2-fattori, e decidere se un grafo ha un $f$-fattore con la riduzione di Tutte;
- dimostrare che un grafo ha un ciclo hamiltoniano con le condizioni di Ore, di Bondy e Chvátal, e di Chvátal ed Erdős, e dimostrare con la tenacità o con la formula di Grinberg che un grafo non ne ha;
- dimostrare il teorema di Brooks, costruire grafi senza triangoli e con numero cromatico grande, e usare la struttura dei grafi critici;
- dimostrare i teoremi di Kőnig e di Vizing sulle colorazioni degli archi, e colorare gli archi di un grafo con $\Delta + 1$ colori con l'algoritmo di Misra e Gries;
- dimostrare che ogni grafo planare si può colorare con liste qualsiasi di cinque colori, e che gli archi di un grafo bipartito si possono colorare con liste qualsiasi di $\Delta$ colori;
- dimostrare i teoremi di Mantel e di Turán in quattro modi, e stimare dall'alto il numero di archi di un grafo senza 4-cicli;
- lavorare con grafi orientati, componenti forti e tornei, e dimostrare i teoremi di Rédei, di Camion, di Landau e di Gallai e Roy;
- contare gli alberi ricoprenti con un determinante, verificare l'esistenza di un accoppiamento perfetto con un determinante casuale, e stimare il numero cromatico e il numero di indipendenza con gli autovalori;
- calcolare gli autovalori di un grafo fortemente regolare dai suoi parametri, e dimostrare il teorema di Hoffman-Singleton e il teorema dell'amicizia;
- dimostrare il teorema di Kuratowski, decidere se un grafo è planare, disegnare un grafo planare 3-connesso con facce convesse e dimostrare la stima di Heawood per grafi su altre superfici.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno finito D1 Matematica discreta e A1 Algebra lineare. È anche per adulti che studiano da soli e vogliono la teoria dei grafi che usano l'informatica, la ricerca operativa e la combinatoria. Chi si prepara alle olimpiadi e ha finito D11 Combinatoria per le olimpiadi trova qui la teoria che sta dietro ai suoi problemi sui grafi.

Ti servono i Capitoli 9-13 di D1, che insegnano grafi e gradi, passeggiate e connettività, cicli euleriani e hamiltoniani, alberi, accoppiamenti, colorazioni e grafi piani. Ti servono la Sezione 15.4 e la Sezione 15.7 di D1 per il valore atteso e il metodo probabilistico, che il Capitolo 5 e il Capitolo 10 usano ciascuno una volta. Ti servono i Capitoli 3, 7, 8 e 12 e la Sezione 9.3 di A1: matrici e passeggiate, determinanti, autovalori, il teorema spettrale per matrici simmetriche e il laplaciano di un grafo. I Capitoli 10 e 11 li usano, e il resto del libro ha bisogno solo della Sezione 3.8. Ti serve F1 Dimostrazioni per le dimostrazioni per induzione e per assurdo, e per le congruenze. Questo libro non insegna di nuovo questi argomenti. Ogni capitolo inizia con un breve capoverso che richiama i risultati di D1 e A1 che usa, con un rimando, e poi prosegue.

Fai prima il test @sec:d3-are-you-ready. Richiede circa 45 minuti. Ogni risposta indica la sezione di D1 o A1 che insegna l'abilità, così una risposta sbagliata ti dice cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con la figura di un piccolo grafo, e poi dà definizioni, teoremi con dimostrazioni complete e altri esempi. Un riquadro con il nome «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Molte sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/D3` del sorgente del libro, con test che li verificano. Trovano blocchi, cammini disgiunti, accoppiamenti massimi, fattori, cicli hamiltoniani, colorazioni dei vertici e di archi, componenti forti, il numero di alberi ricoprenti, autovalori e disegni piani. Usano il tipo per i grafi di `examples/D1/graphs`.
6. «Mettiti alla prova» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono nella matematica successiva, e altri libri.
8. Un riepilogo.
9. Esercizi, su quattro livelli di difficoltà. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.

Questo libro non ha riquadri con codice Lean. Molti dei suoi teoremi sono dimostrati anche in Lean, un programma che controlla ogni passo di una dimostrazione, nella libreria Lean della collana. F1, Capitolo 12 insegna a leggere Lean. Il Capitolo 12 di questo libro si conclude con il teorema dei quattro colori, la cui dimostrazione è stata controllata da un programma di questo tipo.

## Come leggere

Disegna il grafo. Prima di leggere una dimostrazione, disegna un piccolo esempio del teorema, con cinque o dieci vertici, e verifica l'enunciato su di esso. Poi disegna un grafo che soddisfa una sola delle ipotesi del teorema, e guarda dove l'enunciato cade. La maggior parte delle figure del libro sono esempi di questo tipo, e il grafo di Petersen, $K_5$, $K_{3,3}$ e il cubo tornano molte volte.

Prima di leggere una dimostrazione, prova a trovare l'idea per conto tuo per qualche minuto. Molte dimostrazioni di questo libro prendono un oggetto estremo (un cammino più lungo, un accoppiamento più grande, un grafo con più archi) e mostrano che ha la proprietà. Dopo aver letto una dimostrazione, chiudi il libro e riscrivila con parole tue.

Un computer è utile per verificare una congettura su tutti i grafi piccoli. I programmi in Go del libro lo fanno per quasi tutti i suoi teoremi. Fai prima i casi piccoli a mano.

## Notazione

Il libro usa la notazione di D1. Un grafo $G$ ha l'insieme dei vertici $V(G)$ e l'insieme degli archi $E(G)$, con $n$ vertici e $m$ archi. L'arco con estremi $u$ e $v$ è $uv$. Il grado di un vertice $v$ è $\deg(v)$, e $\delta(G)$ e $\Delta(G)$ sono il grado minimo e il grado massimo. I numeri $\omega(G)$, $\alpha(G)$, $\chi(G)$ e $\chi'(G)$ sono la dimensione massima di una clique, il numero di indipendenza, il numero cromatico e l'indice cromatico, e $\nu(G)$ è la dimensione di un accoppiamento massimo. Per un insieme $S$ di vertici, $G - S$ è il grafo senza di essi e $G[S]$ è il sottografo indotto da essi. Il numero delle componenti dispari di un grafo $H$ è $\operatorname{odd}(H)$.

I simboli nuovi sono questi. Il Capitolo 1 scrive $\kappa(G)$ e $\kappa'(G)$ per la connettività e la connettività per archi, $G/e$ per una contrazione, e $\deg^+(v)$ e $\deg^-(v)$ per il grado uscente e il grado entrante di un vertice di un grafo orientato. Il Capitolo 4 scrive $t(G)$ per la tenacità. Il Capitolo 5 scrive $P(G, k)$ per il polinomio cromatico, e il Capitolo 7 scrive $\operatorname{ch}(G)$ e $\operatorname{ch}'(G)$ per il numero di scelta e l'indice cromatico di lista. Il Capitolo 8 scrive $\operatorname{ex}(n, H)$ per il numero estremale e $T_r(n)$ per il grafo di Turán con $t_r(n)$ archi. Il Capitolo 10 usa le matrici di A1: $A$ per la matrice di adiacenza, $D$ per la matrice diagonale dei gradi, $L = D - A$ per il laplaciano e $B$ per la matrice di incidenza di un'orientazione. Scrive $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$ per gli autovalori di $A$, $0 = \mu_1 \le \mu_2 \le \dots \le \mu_n$ per quelli di $L$, e $\tau(G)$ per il numero degli alberi ricoprenti. Il Capitolo 11 scrive $(n, k, a, c)$ per i parametri di un grafo fortemente regolare. Un rimando come «D1, Sezione 12.2» indica una sezione di D1.

## Le cinque parti

La Parte I, Capitoli 1-3, studia connettività e accoppiamenti: blocchi e decomposizioni in orecchie, il teorema di Menger, il teorema di Tutte con la decomposizione di Gallai-Edmonds e l'algoritmo dei fiori, e i fattori di un grafo. La Parte II, Capitoli 4-7, studia cicli e colorazioni: cicli hamiltoniani, colorazioni dei vertici e di archi, e colorazioni con liste. La Parte III, Capitoli 8 e 9, studia i grafi più grandi senza un dato sottografo, e i grafi orientati e i tornei. La Parte IV, Capitoli 10 e 11, ricava fatti su un grafo dalle sue matrici e dai loro autovalori, e studia i grafi fortemente regolari. La Parte V, Capitolo 12, dimostra il teorema di Kuratowski, verifica la planarità, studia grafi su altre superfici, e si conclude con il teorema dei quattro colori e la sua dimostrazione formale.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno conduce a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: Capitoli 1, 2, 4, 5, 6 e 12, con le Sezioni 8.1 e 8.2 e le Sezioni 10.1 e 10.2.
- Il percorso strutturale, verso D10 Teoria strutturale dei grafi: Capitoli 1-5 e 12.
- Il percorso sulle colorazioni: Sezioni 1.1-1.4, poi Capitoli 5, 6, 7 e 12.
- Il percorso estremale, verso D4 Metodo probabilistico e D7 Combinatoria estremale: Sezione 1.7, poi Capitoli 5, 8 e 10.
- Il percorso algebrico, verso D22 Teoria spettrale dei grafi ed espansori e D6 Combinatoria algebrica: Sezione 1.1, Sezioni 2.1-2.3 e Sezioni 9.1 e 9.2, poi Capitoli 10 e 11.
- Il percorso sugli algoritmi, verso D12 Algoritmi e C7 Ottimizzazione combinatoria: Capitoli 1, 2, 6 e 9, con le Sezioni 4.6, 10.2, 10.4 e 12.5 e i programmi in Go.
- Il percorso per le olimpiadi, dopo D11 Combinatoria per le olimpiadi: Sezioni 1.1-1.3 e Sezioni 3.1-3.3, poi Capitoli 4, 8 e 9.
