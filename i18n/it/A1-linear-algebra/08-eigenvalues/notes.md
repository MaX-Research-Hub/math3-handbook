---
title: Note
source: content/A1-linear-algebra/08-eigenvalues/notes.md
source_hash: "9c8be7b2"
translator: agent
reviewed_by: ""
---

## Storia

Gli autovalori derivano dalla meccanica ben prima delle matrici. Nel XVIII secolo Leonhard Euler (Eulero) studiò gli assi attorno ai quali un corpo solido ruota senza oscillare. Joseph-Louis Lagrange e Pierre-Simon Laplace studiarono le piccole oscillazioni dei sistemi e i lenti cambiamenti delle orbite dei pianeti. Ogni problema portava a un'equazione che oggi scriviamo come $\det(\lambda I - A) = 0$ per una matrice simmetrica $A$. Gli astronomi la chiamavano equazione secolare, perché descriveva i cambiamenti delle orbite nel corso dei secoli. Lagrange e Laplace avevano bisogno che le sue radici fossero reali, poiché radici complesse avrebbero reso le orbite instabili, ma le loro dimostrazioni avevano lacune [@hawkins1975].

Augustin-Louis Cauchy colmò le lacune nel 1829. Dimostrò che le radici dell'equazione di una matrice simmetrica sono reali, per ogni dimensione $n$. Il nome «equazione caratteristica» proviene dai suoi articoli successivi. Mostrò inoltre che un cambio di variabili trasforma la forma quadratica di una matrice simmetrica in una somma di quadrati, che è la diagonalizzazione di una matrice simmetrica del Capitolo 12. Thomas Hawkins ricostruì come questo lavoro, scritto nel linguaggio dei determinanti e delle forme, diventò la teoria spettrale delle matrici [@hawkins1975].

Arthur Cayley scrisse delle matrici come oggetti a sé stanti nel 1858 [@cayley1858]. In quella memoria egli affermò che ogni matrice quadrata è radice del proprio polinomio caratteristico, $p_A(A) = 0$. Lo verificò per matrici $2 \times 2$, come nell'@exr:eig-cayley-hamilton, e per matrici $3 \times 3$, e scrisse che non riteneva necessario dimostrarlo in generale. William Rowan Hamilton ne aveva trovato un caso per i quaternioni, e per questo l'enunciato si chiama teorema di Cayley-Hamilton. Le parole con «eigen», tedesco per «proprio», arrivarono con il lavoro di David Hilbert sulle equazioni integrali intorno al 1904, e l'inglese adottò la parola mista «eigenvalue» accanto alle più antiche «radice caratteristica» e «radice latente».

I numeri di Fibonacci risalgono al libro Liber Abaci del 1202. L'@eq:eig-binet prende il nome da Jacques Binet, che la pubblicò nel 1843, ma Abraham de Moivre la conosceva più di un secolo prima. Il metodo delle potenze è antico e naturale. Richard von Mises e Hilda Pollaczek-Geiringer lo descrissero nel 1929 tra altri metodi pratici per le equazioni [@misespollaczek1929], ed è spesso chiamato il metodo di von Mises. L'iterazione inversa seguì negli anni Quaranta. Semyon Gershgorin pubblicò il suo teorema dei dischi dell'@exr:eig-gershgorin nel 1931 [@gershgorin1931].

## Dove porta questo capitolo

Il Capitolo 9 applica questo capitolo a tre tipi di sistemi. Una matrice di Markov ha autovalore 1, e il suo autovettore è la distribuzione a lungo termine di un processo casuale, che il metodo delle potenze trova per la matrice del web. Gli autovalori della matrice laplaciana di un grafo ne contano le componenti e misurano quanto bene è connesso. Il sistema di equazioni differenziali $\mathbf{u}' = A\mathbf{u}$ ha soluzioni $e^{\lambda t}\mathbf{v}$, e i segni delle parti reali degli autovalori decidono se le soluzioni crescono o si spengono.

Il Capitolo 12 dimostra che una matrice simmetrica reale ha autovalori reali e una base di autovettori perpendicolari, che è il teorema di Cauchy. Il Capitolo 13 lo usa per la decomposizione ai valori singolari, gli autovalori di $A^{\mathsf T}A$. Il secondo volume di algebra lineare tratta la forma di Jordan dell'@rem:eig-jordan, il teorema di Cayley-Hamilton per ogni matrice, e l'algoritmo QR, con cui i programmi trovano tutti gli autovalori di una matrice [@trefethenbau1997, Lectures 25-28]. In meccanica quantistica gli autovalori di un operatore sono i valori che una misurazione può dare, e nello studio delle vibrazioni sono i quadrati delle frequenze naturali.

## Altri libri

[@axler2024, Capitolo 5] dimostra che ogni operatore su uno spazio complesso ha un autovalore senza determinanti, con un breve ragionamento sui polinomi, e dà le condizioni per la diagonalizzazione nel linguaggio degli operatori. [@strang2023, Capitolo 6] contiene molti esempi di autovalori, di potenze di matrici e di equazioni differenziali, simili a questo capitolo e al successivo. [@hornjohnson2013, Capitolo 1] raccoglie i fatti sugli autovalori, il polinomio caratteristico e la similitudine a un livello più elevato, con molti esercizi. [@trefethenbau1997, Lectures 24-28] spiegano come i calcolatori trovano gli autovalori, dal metodo delle potenze all'algoritmo QR.
