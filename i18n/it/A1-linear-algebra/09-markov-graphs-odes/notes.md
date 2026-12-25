---
title: Note
source: content/A1-linear-algebra/09-markov-graphs-odes/notes.md
source_hash: "cd6adbc2"
translator: agent
reviewed_by: ""
---

## Storia

Andrej Markov introdusse nel 1906 le catene che portano il suo nome [@markov1906]. Voleva mostrare che la legge dei grandi numeri vale anche per grandezze che dipendono l'una dall'altra, e non solo per quelle indipendenti. Dimostrò che le medie di una catena a due stati si stabilizzano, come le quote nell'@ex:mk-city. In un articolo successivo del 1913 contò le vocali e le consonanti nelle prime 20 000 lettere della poesia Evgenij Onegin di Puškin e trattò il testo come una catena a due stati. Quel conteggio fu uno dei primi studi statistici di un testo.

Nel 1907 Oskar Perron dimostrò che una matrice a elementi positivi ha un autovalore positivo di modulo maggiore di tutti gli altri, con un autovettore a elementi positivi [@perron1907]. Per una matrice stocastica questo autovalore è 1 e l'autovettore è lo stato stazionario del @thm:perron-positive. Georg Frobenius estese il teorema tra il 1908 e il 1912 alle matrici con elementi maggiori o uguali a 0, come la matrice dei link di un sito web. Il volume A2 dimostra il teorema di Perron e Frobenius.

Gustav Kirchhoff studiò nel 1847 le correnti in una rete di conduttori, ancora studente [@kirchhoff1847]. Scrisse le leggi delle correnti e delle tensioni con quello che oggi chiamiamo matrice di incidenza, e risolse le equazioni contando gli alberi ricoprenti della rete, il risultato dell'@exr:lap-matrix-tree. La matrice laplaciana di un grafo è la matrice delle sue equazioni. Molto più tardi, nel 1973, Miroslav Fiedler chiamò connettività algebrica del grafo il secondo autovalore più piccolo del laplaciano, e dimostrò che è positivo esattamente quando il grafo è connesso [@fiedler1973]. Il suo autovettore, oggi chiamato vettore di Fiedler, è diventato uno strumento standard per dividere i grafi in pezzi.

Nel 1998 Sergey Brin e Lawrence Page, allora studenti a Stanford, descrissero il loro motore di ricerca Google [@brin1998]. Il loro rango delle pagine è lo stato stazionario di una catena di Markov con smorzamento, la matrice $G$ dell'@eq:mk-google, calcolata con il metodo delle potenze su un web di milioni di pagine. L'idea che l'importanza di un nodo dipenda dall'importanza dei suoi vicini è più antica ed era già apparsa nello studio delle citazioni e delle reti sociali.

I sistemi di equazioni differenziali lineari a coefficienti costanti risalgono al Settecento, a Leonhard Euler (Eulero) e Joseph-Louis Lagrange e ai loro studi sulle vibrazioni e sulle orbite dei pianeti. Aleksandr Ljapunov scrisse la sua tesi sulla stabilità del moto nel 1892, e il suo criterio per un sistema vicino a un equilibrio usa le parti reali degli autovalori della @prop:stability. Il manuale di Morris Hirsch e Stephen Smale, ora con Robert Devaney [@hirsch2013], rese standard nell'insegnamento il linguaggio dei ritratti di fase e del piano determinante-trace. Cleve Moler e Charles Van Loan confrontarono nel 1978 i metodi per calcolare $e^A$, e di nuovo venticinque anni dopo [@molervanloan2003]. La riduzione con elevamento al quadrato, il metodo dell'@alg:expm, si è rivelato uno dei migliori.

## Dove porta questo capitolo

Il Capitolo 12 dimostra il teorema spettrale per le matrici simmetriche, che dà al laplaciano una base di autovettori ortogonali e i suoi autovalori reali. Il Capitolo 13 usa le stesse idee per la decomposizione ai valori singolari. Il volume A2 dimostra integralmente il teorema di Perron e Frobenius, e dà la forma di Jordan, che calcola $e^{tA}$ per ogni matrice, anche quando $A$ non è diagonalizzabile.

Le catene di Markov sono una parte importante della teoria delle probabilità. Sono alla base del metodo Monte Carlo con catena di Markov, che campiona da una distribuzione facendo evolvere una catena il cui stato stazionario è quella distribuzione, e dei modelli di Markov nascosti per il riconoscimento vocale. Il laplaciano è il punto di partenza della teoria spettrale dei grafi e del clustering spettrale, che raggruppa punti dati mediante gli autovettori di un grafo che unisce i punti simili. L'equazione $\mathbf{x}' = A\mathbf{x}$ è la parte lineare di ogni sistema di equazioni differenziali vicino a un equilibrio, e la stabilità di un sistema non lineare vicino all'equilibrio spesso segue dagli autovalori di quella parte lineare. Lo studio dei sistemi rigidi porta ai metodi impliciti dell'analisi numerica, che restano stabili con passi grandi.

## Altri libri

[@strang2023, Chapter 6] tratta le equazioni differenziali e l'esponenziale di una matrice allo stesso livello di questo capitolo, insieme agli autovalori da cui derivano, con molti esempi. [@hirsch2013, Chapters 2 to 6] sviluppa i sistemi lineari di equazioni differenziali con i loro ritratti di fase, e l'esponenziale di una matrice, con molte figure. Per le catene di Markov, qualsiasi introduzione alle probabilità contiene un capitolo su di esse. Per PageRank, l'articolo [@brin1998] è breve e leggibile.
