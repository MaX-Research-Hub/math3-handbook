---
title: Note
source: content/N2-multivariable-calculus/08-inverse-implicit/notes.md
source_hash: "068703b2"
translator: agent
reviewed_by: ""
---

## Storia

Le funzioni implicite sono vecchie quanto l'analisi. Newton e Leibniz calcolavano la pendenza di una curva $F(x, y) = 0$ derivando l'equazione, come nell'@eq:inv-implicit-derivative, e non si chiedevano se esistesse una funzione $y = \varphi(x)$. Il libro di Krantz e Parks racconta la storia del teorema [@krantz2013, Capitolo 2]. Cauchy diede la prima dimostrazione di esistenza, per funzioni date da serie di potenze. Dini diede la versione per funzioni reali di classe $C^1$ nelle sue lezioni a Pisa negli anni 1870, con l'ipotesi $F_y \ne 0$ del @thm:implicit-function-two-variables. Jacobi studiò il determinante delle derivate parziali di $n$ funzioni di $n$ variabili nel 1841 [@jacobi1841]. Dimostrò che è nullo esattamente quando le funzioni sono dipendenti, cioè quando una di esse è funzione delle altre. Questo determinante è la condizione del teorema della funzione inversa.

La dimostrazione della @sec:inv-inverse risolve un'equazione per approssimazioni successive. Goursat usò questo metodo nel 1903 per dimostrare il teorema delle funzioni implicite senza serie di potenze [@goursat1903]. Banach enunciò il teorema delle contrazioni in uno spazio normato completo nella sua tesi del 1922 [@banach1922], e il @thm:contraction-rn porta oggi il suo nome.

Il metodo di Newton per i sistemi risale ai metodi di Newton e Raphson per un'equazione. Kantorovich dimostrò nel 1948 che alcune condizioni nel punto iniziale, senza una soluzione nota in anticipo, garantiscono l'esistenza di una soluzione e la convergenza del metodo [@kantorovich1948], il teorema dell'@exr:inv-kantorovich. Cayley si chiese nel 1879 quali punti iniziali nel piano complesso portassero il metodo di Newton all'una o all'altra radice [@cayley1879]. Risolse il caso quadratico e trovò difficile quello cubico. Le immagini dei bacini, come nella @fig:inv-newton-basins, arrivarono un secolo dopo, con il computer.

## Dove porta

Il Capitolo 9 usa il teorema delle funzioni implicite per giustificare i moltiplicatori di Lagrange: su un insieme di livello di un valore regolare, lo spazio tangente della @prop:tangent-space-kernel è l'insieme delle direzioni lungo le quali ci si può muovere. In un estremo il gradiente della funzione è normale a esso. Il Capitolo 11 cambia variabili in un integrale multiplo con un diffeomorfismo, e il teorema della funzione inversa dice quando un'applicazione è invertibile. Gli insiemi di livello di valori regolari sono i primi esempi di varietà, i principali oggetti della geometria differenziale, e i teoremi della funzione inversa e delle funzioni implicite sono gli strumenti che fanno funzionare la teoria delle varietà. Il metodo di Newton per i sistemi è lo strumento standard per le equazioni non lineari nell'analisi numerica, e ritorna nei volumi su ottimizzazione e su equazioni differenziali.

## Altri libri

[@rudin1976, Capitolo 9] dimostra entrambi i teoremi con il teorema delle contrazioni in poche pagine. [@spivak1965, Capitolo 2] è ancora più breve. [@munkres1991, Capitolo 2] e [@apostol1974, Capitolo 13] danno dimostrazioni complete al livello di questo capitolo. [@hubbard2015, Capitolo 2] dimostra il teorema della funzione inversa a partire dal teorema di Kantorovich sul metodo di Newton, un approccio che fornisce stime esplicite per gli insiemi $V$ e $W$. [@krantz2013] è un libro intero sul teorema delle funzioni implicite, con la sua storia e le sue versioni in dimensione infinita. [@ortega2000] è il testo di riferimento sul metodo di Newton e su altri metodi iterativi per sistemi di equazioni.
