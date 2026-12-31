---
title: Dove andare avanti
source: content/D1-discrete-mathematics/99-back/04-d1-where-next.md
source_hash: "0946d96c"
translator: agent
reviewed_by: ""
---

Ora sai contare disposizioni, selezioni e partizioni, e sai trasformare un conteggio in una ricorrenza o in una funzione generatrice e risolverla. Sai dimostrare i primi teoremi su grafi, alberi, accoppiamenti e colorazioni, e i primi teoremi della teoria di Ramsey. Sai calcolare probabilità e valori attesi in spazi finiti, e sai misurare il costo di un algoritmo in notazione O. Queste competenze aprono diverse strade. Tra i libri qui sotto, D2, D3, D11, P1 e D12 sono già scritti, D4 è in gran parte scritto, e i libri dell'ultima sezione non sono ancora scritti. Per questi ultimi, questa pagina dice cosa tratteranno.

## D2 Combinatoria

I Capitoli da 1 a 8 hanno contato con biiezioni, con inclusione-esclusione e con funzioni generatrici, un problema alla volta. D2 rende questi metodi generali. Il metodo simbolico trasforma una descrizione di una classe di oggetti in un'equazione per la sua funzione generatrice, e la formula esponenziale fa lo stesso per oggetti etichettati. L'inversione di Möbius su un insieme parzialmente ordinato contiene l'inclusione-esclusione del Capitolo 5 come caso particolare. Il lemma di Burnside e il teorema di Pólya contano a meno di simmetria, e l'inversione di Lagrange conta di nuovo gli alberi, con una seconda dimostrazione della formula di Cayley della @sec:cayley-formula. Il Capitolo 11 stima i coefficienti di una funzione generatrice a partire dai suoi poli e punti di sella, il che continua l'asintotica del Capitolo 16. D2 richiede anche A1 Algebra lineare oltre a questo libro, per i determinanti e per il metodo della matrice di trasferimento.

## D3 Teoria dei grafi

I Capitoli da 9 a 13 hanno enunciato cinque teoremi senza una dimostrazione completa. D3 li dimostra tutti. Il teorema di Tutte sugli accoppiamenti perfetti è nel suo Capitolo 2, il teorema di Brooks nel Capitolo 5 e il teorema di Vizing nel Capitolo 6. Il teorema matrice-albero è nel Capitolo 10, e il teorema di Kuratowski nel Capitolo 12. Lungo la strada dimostra il teorema di Menger sui cammini disgiunti, il teorema di Turán sui grafi senza un dato sottografo completo, e il teorema di Thomassen secondo cui ogni grafo planare può essere colorato a partire da liste di dimensione 5. Legge anche la struttura di un grafo dagli autovalori delle sue matrici. D3 richiede A1 oltre a questo libro.

## D11 Combinatoria per le olimpiadi

Il principio dei cassetti del Capitolo 4, il doppio conteggio del Capitolo 1 e i grafi del Capitolo 9 sono anche strumenti delle gare olimpiche. D11 ti allena a usarli su problemi che non dicono quale strumento serva. Aggiunge invarianti e monovarianti, il principio di estremalità, dimostrazioni con colorazioni e ricoprimenti, geometria combinatoria e giochi. D11 richiede solo questo libro, e usa i Capitoli da 1 a 15 e una sezione del Capitolo 16.

## P1 Probabilità

Il Capitolo 15 ha lavorato in spazi finiti, dove ogni probabilità è una somma. P1 parte dagli stessi assiomi e prosegue verso spazi numerabili e continui, verso le distribuzioni classiche, verso le leggi dei grandi numeri e verso il teorema del limite centrale. Il suo capitolo sulle catene di Markov usa le passeggiate del Capitolo 10 e le ricorrenze del Capitolo 6, e le sue funzioni generatrici di probabilità sono le funzioni generatrici del Capitolo 7 con le probabilità come coefficienti. P1 richiede anche N1 Analisi oltre a questo libro, per le serie e gli integrali.

## D12 Algoritmi

Il Capitolo 16 ha misurato il costo dell'ordinamento e dell'algoritmo di Dijkstra, e ha dimostrato il teorema master nella sua forma semplice. D12 ne fa il tema principale. Tratta i metodi generali di divide et impera, gli algoritmi golosi e la programmazione dinamica, le strutture dati dietro gli algoritmi veloci, e la struttura union-find che la @sec:minimum-spanning-trees ha usato per l'algoritmo di Kruskal. I suoi flussi nelle reti danno un teorema di cui il teorema di Kőnig della @sec:konig-theorem è un caso particolare, e i suoi ultimi capitoli si chiedono quali problemi non ammettono un algoritmo veloce. D12 parte da P1, per l'analisi degli algoritmi che fanno scelte casuali, quindi lo raggiungi attraverso P1.

## D4 Metodo probabilistico

La @sec:erdos-lower-bound ha dimostrato una stima dal basso per i numeri di Ramsey con una colorazione casuale, e la @sec:probabilistic-method ha fatto i primi passi di questo metodo. D4 lo rende uno strumento, con i metodi del primo e del secondo momento, le alterazioni, i grafi casuali e il lemma locale di Lovász. I suoi capitoli successivi trattano la scelta casuale dipendente, le martingale per esposizione, le disuguaglianze di correlazione, la disuguaglianza di Janson e la discrepanza. Richiede prima D3 e P3 Teoria della probabilità. Dieci dei suoi dodici capitoli sono scritti. Gli altri due tratteranno la derandomizzazione e le soglie.

## Più avanti

D7 Combinatoria estremale partirà da D4 e si chiederà quanti archi o quanti insiemi una struttura può avere prima che un dato schema debba apparire, come fa il teorema di Turán in D3. D17 Teoria di Ramsey seguirà D7 e proseguirà il Capitolo 14, dove il teorema di Schur della @sec:schur era un primo teorema di tipo Ramsey per i numeri. D19 Disegni e decomposizioni richiederà D7 e D5.

D5 Teoria dei codici richiederà D2 e A5 Teoria di Galois. Costruirà i codici di Hamming, Reed-Solomon e Reed-Muller sui campi finiti, e dimostrerà stime sulla loro dimensione per conteggio. D6 Combinatoria algebrica richiederà D2 e A8 Rappresentazioni dei gruppi finiti. Costruirà le funzioni simmetriche e la corrispondenza RSK, in cui le partizioni del Capitolo 8 indicizzano le rappresentazioni dei gruppi simmetrici.

D13 Insiemi parzialmente ordinati, reticoli e matroidi richiederà D2 e D3. Le foreste di un grafo sono il primo esempio di matroide, e l'algoritmo goloso della @sec:minimum-spanning-trees funziona su un matroide per lo stesso motivo per cui funziona su un grafo. C7 Ottimizzazione Combinatoria richiederà C4 Ottimizzazione, D3 e D12. Tratterà i teoremi di Kőnig e Hall del Capitolo 12 come casi della dualità dei programmi lineari. D14 Complessità computazionale richiederà F5 Calcolabilità, D4 e D12, e il suo traguardo sarà il teorema PCP. D15 Algoritmi Randomizzati richiederà D4, D12 e P4 Processi stocastici, e farà delle scelte casuali un metodo per la progettazione di algoritmi. Di questi altri prerequisiti, A5, A8, C4 e F5 sono scritti, e P4 non è ancora scritto.
