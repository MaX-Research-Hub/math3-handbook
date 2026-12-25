---
title: Note
source: content/A1-linear-algebra/01-vectors/notes.md
source_hash: "c82c6ccc"
translator: agent
reviewed_by: ""
---

## Storia

I vettori arrivarono tardi, dopo il calcolo. Nel 1843 William Rowan Hamilton trovò i quaternioni, numeri della forma $a + bi + cj + dk$, e chiamò vettore la parte $bi + cj + dk$. Nel 1844 Hermann Grassmann pubblicò un calcolo delle quantità estese in un numero qualsiasi di dimensioni. Aveva somme, multipli e un prodotto vicino al nostro prodotto vettoriale, ma per decenni pochi lettori lo capirono. Negli anni Ottanta dell'Ottocento Josiah Willard Gibbs a Yale e Oliver Heaviside in Inghilterra presero dai quaternioni le parti che servivano alla fisica. Fecero del prodotto scalare e del prodotto vettoriale un'algebra a sé dei vettori di $\mathbb{R}^3$. La notazione di questo capitolo, con lettere in grassetto, un punto e una croce, è vicina alla loro. [@crowe1967] racconta la storia completa, inclusa la lunga disputa tra i seguaci di Hamilton e quelli di Gibbs.

La disuguaglianza di Cauchy-Schwarz ha tre nomi perché fu trovata tre volte. Augustin-Louis Cauchy la dimostrò per le somme nel suo corso di analisi del 1821. Viktor Bunyakovsky dimostrò la forma per gli integrali nel 1859, e Hermann Amandus Schwarz la dimostrò di nuovo, con un altro metodo, nel 1888. La dimostrazione con un polinomio di secondo grado in $t$, chiesta dall'@exr:cs-discriminant, risale a Schwarz. [@steele2004, Capitolo 1] racconta questa storia e molte altre dimostrazioni. Lo stesso libro dimostra l'identità di Lagrange della @prop:cross-orthogonal per $n$ componenti [@steele2004, Capitolo 3]; Joseph-Louis Lagrange la usò nel 1773 in un articolo sulle piramidi triangolari.

Erone di Alessandria, nel primo secolo, diede la formula per l'area di un triangolo a partire dai suoi tre lati che l'@exr:heron deriva dal prodotto vettoriale. [@heath1921] riporta la sua dimostrazione, che usa circonferenze e triangoli simili e nessun vettore.

## Dove porta questo capitolo

Il resto di questo volume poggia su due idee di questo capitolo. Le combinazioni lineari portano ai sistemi di equazioni nel Capitolo 2 e alle matrici nel Capitolo 3. Lì il prodotto di una matrice per un vettore è una combinazione lineare delle colonne. Il sottospazio generato e il criterio «questo vettore è una combinazione di quelli?» portano ai sottospazi, alle basi e alla dimensione nei Capitoli 4 e 5. Il prodotto scalare, le lunghezze e gli angoli tornano nel Capitolo 10, dove diventano prodotti interni, e la proiezione ortogonale diventa lo strumento dei minimi quadrati nel Capitolo 11. Il prodotto misto è il primo determinante, e il Capitolo 7 lo rende un volume in $\mathbb{R}^n$.

Fuori da questo volume, i vettori in $\mathbb{R}^3$ trasportano forze, velocità e campi in fisica, e il prodotto vettoriale dà la coppia e la forza su una carica in movimento. I vettori con molte componenti sono il tipo di dati principale della statistica e dell'apprendimento automatico, dove la similarità del coseno della @sec:r-n confronta testi e immagini.

## Altri libri

[@strang2023, Capitolo 1] inizia nello stesso modo, con combinazioni lineari e prodotto scalare, e mette più enfasi sulle matrici fin dalla prima pagina. [@hefferon2020, One.II] tratta i vettori in $\mathbb{R}^n$ dopo i sistemi lineari, e i suoi approfondimenti danno applicazioni con molti esercizi. [@axler2024, Capitolo 1] definisce $\mathbb{R}^n$ e $\mathbb{C}^n$ e passa subito agli spazi vettoriali astratti, senza la geometria di questo capitolo. Leggi Axler dopo il Capitolo 4 di questo volume.
