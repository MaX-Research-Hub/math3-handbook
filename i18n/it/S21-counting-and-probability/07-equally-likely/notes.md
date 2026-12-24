---
title: Note
source: content/S21-counting-and-probability/07-equally-likely/notes.md
source_hash: "18e1974b"
translator: agent
reviewed_by: ""
---

## Storia

Girolamo Cardano (1501-1576) guadagnava denaro con carte, dadi e scacchi, e scrisse un libro sui giochi d'azzardo, il *Liber de ludo aleae*. Probabilmente lo completò entro il 1563, ma fu pubblicato solo nel 1663, molto dopo la sua morte. È il primo studio noto del lancio dei dadi fondato su principi matematici [@oconnor1998].

L'inizio della teoria della probabilità come parte della matematica si fa risalire di solito al 1654. Quell'estate Blaise Pascal e Pierre de Fermat si scambiarono cinque lettere su due problemi di gioco d'azzardo [@oconnor1996p; @oconnor2002f]. Il primo era una scommessa su un doppio sei con i dadi, e il secondo era la divisione equa della posta di un gioco non terminato. Il Capitolo 9 torna alla scommessa sul doppio sei.

Pierre-Simon Laplace scrisse a parole la regola $P(A) = \frac{|A|}{|\Omega|}$: la probabilità di un evento è il numero di casi favorevoli diviso per il numero di tutti i casi possibili, se i casi sono ugualmente possibili. La enunciò nella sua *Théorie analytique des probabilités* del 1812, e per un lettore generale nel suo *Essai philosophique sur les probabilités* del 1814 [@laplace1812; @laplace1814]. Le parole «ugualmente possibili» mostrano il punto debole della regola, il problema della @sec:eql-model: come facciamo a sapere che i casi sono ugualmente possibili?

Nel 1933 Andrej Kolmogorov prese come punto di partenza le regole del @thm:eql-model-rules [@kolmogorov1933]. Una probabilità è un modo qualsiasi di assegnare numeri agli eventi che rispetta queste regole, e gli esiti equiprobabili sono solo un esempio. Questa è la base della teoria di oggi.

Il problema del compleanno è un esempio standard nei primi corsi. Feller calcola la probabilità che due persone abbiano lo stesso compleanno usando il complementare, come nel @thm:eql-birthday [@feller1968]. Mosteller dà il problema del compleanno e anche il problema dell'@exr:eql-your-birthday, con la risposta 253 [@mosteller1965].

## Dove porta questo capitolo

Il Capitolo 8 chiede come cambia una probabilità quando veniamo a sapere che un evento è accaduto. Il Capitolo 9 definisce gli eventi indipendenti, e così rende precisa l'idea che i due dadi di questo capitolo «non si influenzano a vicenda». Il Capitolo 10 inverte le probabilità condizionate con il teorema di Bayes, il Capitolo 11 assegna numeri agli esiti come variabili aleatorie, e il Capitolo 12 conta i successi in prove ripetute. P1, *Probabilità*, ammette spazi campionari con un numero infinito di esiti, dove la regola di conteggio $\frac{|A|}{|\Omega|}$ non funziona più, e mantiene le regole del @thm:eql-model-rules come assiomi.

## Altri libri

Patrick [@patrick2007] contiene molti problemi di gara sulla probabilità risolti per conteggio, di livello adatto a questo capitolo. Grinstead e Snell [@grinstead1997] è un corso introduttivo gratuito con simulazioni e storia. Blitzstein e Hwang [@blitzstein2019] iniziano con la regola di conteggio di questo capitolo e il problema del compleanno, e spiegano perché la scelta dello spazio campionario è importante.
