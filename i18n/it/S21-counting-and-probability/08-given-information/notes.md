---
title: Note
source: content/S21-counting-and-probability/08-given-information/notes.md
source_hash: "945d7f79"
translator: agent
reviewed_by: ""
---

## Storia

Abraham de Moivre enunciò la regola del prodotto nell'introduzione della sua *Doctrine of Chances* [@demoivre1738]. Chiamava dipendenti due eventi quando la probabilità di uno di essi viene modificata dal verificarsi dell'altro. Il suo esempio prende due carte da un mazzo di 13 carte dello stesso seme: prima l'asso, con probabilità $\frac{1}{13}$, e poi il due, con probabilità $\frac{1}{12}$ una volta estratto l'asso. Concluse che la probabilità di due eventi dipendenti è la probabilità del primo moltiplicata per la probabilità del secondo, «quando si sia considerato che il primo si è verificato». La regola si estende a un numero qualsiasi di eventi.

Thomas Bayes diede la stessa regola come Proposizione 3 del suo saggio, pubblicato dopo la sua morte nei *Philosophical Transactions* [@bayes1763, p. 378]. La sua Proposizione 5 è la definizione di questo capitolo in parole. Supponiamo che il secondo evento abbia probabilità $P(B)$ e che i due eventi insieme abbiano probabilità $P(A \cap B)$. Se veniamo a sapere che il secondo evento si è verificato, allora si è verificato anche il primo con probabilità $\frac{P(A \cap B)}{P(B)}$ [@bayes1763, p. 381].

Bayes dimostrò le sue proposizioni con il valore di una vincita attesa, come in un gioco. Andrej Kolmogorov prese il quoziente $\frac{P(A \cap B)}{P(B)}$ come definizione di probabilità condizionata, nel libro del 1933 che fondò la probabilità su assiomi [@kolmogorov1933]. È anche l'ordine di questo capitolo.

## Dove porta questo capitolo

Il Capitolo 9 chiede quando la notizia di $B$ non cambia la probabilità di $A$, cioè quando $P(A \mid B) = P(A)$. Questi eventi si dicono indipendenti. Il Capitolo 10 inverte le probabilità condizionate con il teorema di Bayes e lo applica ai test medici. In P1, *Probabilità*, la probabilità condizionata rispetto a un evento diventa una nuova misura di probabilità, e da lì vengono il valore atteso condizionato e le catene di Markov.

## Altri libri

Grinstead e Snell [@grinstead1997, Capitolo 4] trattano la probabilità condizionata con molti esempi e simulazioni. Blitzstein e Hwang [@blitzstein2019, Capitolo 2] pongono la condizione al centro della probabilità, e trattano con cura il problema dei due figli e la condizione invertita. Feller [@feller1968, Capitolo V] è il testo classico a un livello più elevato. Patrick [@patrick2007] contiene problemi di gara sulla probabilità con più fasi.
