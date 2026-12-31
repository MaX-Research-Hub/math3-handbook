---
title: Note
source: content/P1-probability/02-conditional-probability/notes.md
source_hash: "ffe0d6ea"
translator: agent
reviewed_by: ""
---

## Storia

La formula di Bayes appare in un saggio di Thomas Bayes, pubblicato nel 1763 dopo la sua morte dall'amico Richard Price [@bayes1763]. Bayes si chiese come ricavare la probabilità sconosciuta di un evento dal numero di volte in cui si è verificato, una questione sulla probabilità di una causa dati i suoi effetti. Pierre-Simon Laplace riscoprì la formula in una memoria del 1774 e la usò ampiamente [@laplace1986]; la forma moderna con una partizione è a un passo dal suo lavoro.

La definizione di probabilità condizionata come quoziente, e di indipendenza come regola del prodotto, fanno parte dello schema che Kolmogorov scrisse nel 1933 [@kolmogorov1933]. Prima di lui, l'indipendenza era una proprietà degli esperimenti: due lanci erano indipendenti perché la moneta non ha memoria. Kolmogorov ne fece una proprietà della misura di probabilità, un'equazione che possiamo verificare.

Émile Borel studiò successioni infinite di prove indipendenti nel 1909 [@borel1909]. Voleva sapere con quale frequenza ogni cifra appare nello sviluppo decimale di un numero casuale, e dimostrò una forma del primo lemma come passaggio intermedio. Francesco Paolo Cantelli dimostrò nel 1917 che il primo lemma non richiede indipendenza [@cantelli1917]. Il secondo lemma, che richiede indipendenza, risale all'articolo di Borel.

Il problema delle tre porte fu posto da Steve Selvin in una lettera del 1975 [@selvin1975]. Il problema dei due figli è più antico e apparve in colonne divulgative sulla matematica negli anni cinquanta. William Thompson ed Edward Schumann diedero il nome all'errore del pubblico ministero nel 1987, dopo esperimenti che mostrarono quanto è frequente [@thompson1987]. Dennis Lindley risolse il problema della segretaria dell'@exr:cp-secretary nel 1961 [@lindley1961]; Thomas Ferguson ne raccontò la storia intricata nel 1989 [@ferguson1989].

## Dove porta

Il Capitolo 3 definisce l'indipendenza tra variabili aleatorie con gli eventi che le variabili definiscono, e il Capitolo 7 la usa per le distribuzioni congiunte. Il Capitolo 8 condiziona su una variabile aleatoria invece che su un evento, inclusi eventi di probabilità $0$ come nell'@ex:cp-zero-condition. Il Capitolo 10 dimostra la legge forte dei grandi numeri per il lancio di monete con il primo lemma. Il Capitolo 12 costruisce catene di Markov, dove il passo successivo dipende dallo stato presente ma non dal passato. Il secondo lemma è il primo caso delle leggi zero-uno di P3: per eventi indipendenti, alcuni eventi relativi al futuro lontano hanno probabilità $0$ o $1$.

## Altri libri

[@grimmett2020, Capitolo 1] tratta questo capitolo allo stesso livello, con la teoria della misura fin dall'inizio. [@feller1968, Capitolo V] contiene molti esempi di probabilità condizionata e un trattamento classico della formula di Bayes. [@blitzstein2019, Capitolo 2] è un'esposizione chiara e cordiale, con molti problemi, incluse le tre porte con tutte le loro varianti, e [@grinstead1997, Capitolo 4] aggiunge simulazioni e storia.
