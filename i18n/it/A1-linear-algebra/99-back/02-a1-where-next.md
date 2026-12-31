---
title: Come andare avanti
source: content/A1-linear-algebra/99-back/02-a1-where-next.md
source_hash: "ec1d7a09"
translator: agent
reviewed_by: ""
---

Ora sai risolvere un sistema lineare con l'eliminazione e dire quando ha una soluzione, nessuna soluzione o infinite soluzioni. Sai trovare una base e la dimensione di un sottospazio, scrivere la matrice di un'applicazione lineare e calcolare un determinante con l'eliminazione. Sai trovare gli autovalori e gli autovettori di una matrice, diagonalizzarla quando è possibile, e usare le sue potenze e la sua esponenziale. Sai proiettare su un sottospazio, adattare una retta ai dati con i minimi quadrati e scomporre una matrice: $QR$, $LU$, con il teorema spettrale e con la decomposizione ai valori singolari. Queste competenze aprono diverse strade. Tutti i libri elencati qui sotto esistono già.

## A2 Algebra lineare avanzata

A1 ha chiesto quando una matrice è diagonalizzabile e ha scoperto che alcune non lo sono. A2 dà la risposta completa. Sugli numeri complessi, due matrici sono simili esattamente quando hanno la stessa forma di Jordan, e su un campo qualsiasi esattamente quando hanno la stessa forma canonica razionale. A2 lavora con spazi vettoriali su un campo qualsiasi, come il campo a due elementi del codice di Hamming nella Sezione 4.7, e usa una base solo quando una base è utile. Aggiunge quozienti e spazi duali, prodotti interni complessi con il teorema spettrale nella sua forma completa, forme bilineari, prodotti tensoriali e potenze esteriori. Il suo Capitolo 13 ritorna alle matrici, con norme, dischi di Gershgorin e il teorema di Perron-Frobenius, che il Capitolo 9 ha usato per le catene di Markov senza dimostrazione. Il suo Capitolo 14 è una prima occhiata al calcolo: arrotondamento, stabilità, l'algoritmo QR e i metodi di Krylov. A2 ha bisogno di tutto questo libro e di F1 Dimostrazioni, e il suo Capitolo 13 usa le successioni e le serie di N1, *Analisi*. Molti dei libri successivi che usano l'algebra lineare partono da A2.

## N2 Analisi in più variabili

La derivata di una funzione da $\mathbb{R}^n$ a $\mathbb{R}^m$ è un'applicazione lineare, quindi N2 usa questo libro in quasi ogni pagina. Il suo primo capitolo lavora nello spazio $\mathbb{R}^n$ del Capitolo 1, con la norma spettrale della Sezione 13.4. La regola della catena di N2 dice che la matrice di una composizione è il prodotto delle matrici, come nella Sezione 6.4. Il criterio della derivata seconda per un minimo usa le forme quadratiche e le matrici definite positive delle Sezioni 12.3 e 12.4. Il teorema della funzione inversa richiede una matrice invertibile, e i moltiplicatori di Lagrange usano il complemento ortogonale della Sezione 10.3. Il cambio di variabili in un integrale multiplo usa il determinante come volume, come nella Sezione 7.8. N2 ha bisogno di N1, *Analisi*, oltre che di questo libro.

## A3 Gruppi

Le matrici invertibili di ordine $n$ formano un gruppo rispetto al prodotto, e così pure le matrici ortogonali e le permutazioni. A3 parte dalle otto simmetrie di un quadrato e prosegue con sottogruppi, quozienti, azioni di gruppi e i teoremi di Sylow. Il suo ultimo capitolo elenca tutti i gruppi con al massimo 15 elementi e dimostra che l'elenco è completo. Ti servono i Capitoli 2-4, 6, 7 e 10 di questo libro: matrici e loro prodotti, sottospazi, nuclei e immagini, determinanti, il segno di una permutazione e matrici ortogonali. A3 ha bisogno anche di F1 Dimostrazioni.

## D2 Combinatoria e D3 Teoria dei grafi

Entrambi i libri hanno bisogno di D1 Matematica discreta oltre che di questo libro. D2 conta famiglie di oggetti con una struttura. Il lemma di Lindström-Gessel-Viennot del suo Capitolo 2 conta i cammini che non si incrociano con un determinante. Il metodo della matrice di trasferimento del suo Capitolo 6 conta passeggiate e tassellazioni con le potenze di una matrice, come la Sezione 3.8 conta le passeggiate in un grafo. Da questo libro usa i Capitoli 3, 4, 7 e 8: matrici e loro potenze, spazi vettoriali, determinanti con il segno di una permutazione, e autovalori.

D3 dimostra i teoremi principali sui grafi. Il suo Capitolo 10 conta gli alberi ricoprenti di un grafo con un determinante del laplaciano della Sezione 9.3, e stima il numero cromatico di un grafo con i suoi autovalori. Il suo Capitolo 11 usa gli autovalori di una matrice simmetrica per dimostrare il teorema dell'amicizia. Da questo libro usa i Capitoli 3, 7, 8 e 12 e la Sezione 9.3: matrici e passeggiate, determinanti, autovalori, il teorema spettrale per matrici simmetriche e il laplaciano di un grafo.

## F4 Matematica formale

I riquadri «In Lean» di questo libro mostrano come appare un enunciato nell'assistente di dimostrazione Lean. F4 ti insegna a scrivere queste dimostrazioni da solo, in Lean 4 con la sua libreria Mathlib. La sua Parte III è un solo capitolo, il Capitolo 9, che formalizza il Capitolo 6 di questo libro in Lean, dalle definizioni fino al teorema del rango della Sezione 6.3 e ai suoi corollari. Prende spazi vettoriali, basi e dimensione da Mathlib, quindi usa i Capitoli 4-6 di questo libro. F4 ha bisogno anche di F1 Dimostrazioni.

## Libri dopo A2 e N2

Le Sezioni 2.7, 11.6 e 13.4 hanno mostrato che un computer può perdere cifre quando risolve un sistema lineare. C1 Analisi numerica studia gli errori dei metodi di calcolo. Il suo traguardo è una coppia di teoremi di Dahlquist sui metodi che risolvono equazioni differenziali passo dopo passo. C1 ha bisogno di N2 e A2. C3 Algebra lineare numerica continua i Capitoli 2, 3 e 10-13 di questo libro. Dimostra quando le fattorizzazioni $LU$ e $QR$ e la decomposizione ai valori singolari sono stabili, trova autovalori di matrici di grandi dimensioni e risolve sistemi grandi con il metodo del gradiente coniugato. C3 parte da C1.

P2 Introduzione alla statistica usa i Capitoli 10-12 di questo libro: proiezioni, minimi quadrati, il teorema spettrale e matrici definite positive. I suoi capitoli sulla regressione e sul modello lineare normale dicono quanto sono incerte le rette del Capitolo 11. N4 Equazioni differenziali ordinarie parte dall'esponenziale di matrice del Capitolo 9 e dalla forma di Jordan di A2. C4 Ottimizzazione risolve problemi di minimi quadrati e usa matrici definite positive e la decomposizione ai valori singolari. P2 ha bisogno di P1 Probabilità, N2 e A2. N4 ha bisogno di N2 e N3 Analisi reale oltre che di A2, e così pure C4.

## Altri libri

Tre manuali di livello simile a questo libro sono Introduction to Linear Algebra di Strang, Linear Algebra Done Right di Axler e Linear Algebra di Hefferon, che è gratuito. Strang parte da vettori e matrici e lavora con i numeri, come fa questo libro. Axler parte dalle applicazioni lineari e rimanda a lungo i determinanti. Finite-Dimensional Vector Spaces di Halmos è un libro più antico nello stile di A2. Per il calcolo, i libri di Trefethen e Bau, di Golub e Van Loan e di Higham vanno oltre i Capitoli 11 e 13. Matrix Analysis di Horn e Johnson raccoglie le disuguaglianze sugli autovalori e sulle norme. L'articolo di Grcar racconta come l'eliminazione prese il nome di Gauss, e Hawkins racconta il ruolo di Cauchy nella storia del teorema spettrale. Le note di ogni capitolo indicano questi e altri libri e articoli.
