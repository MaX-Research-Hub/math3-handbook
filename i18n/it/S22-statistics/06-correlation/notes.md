---
title: Note
source: content/S22-statistics/06-correlation/notes.md
source_hash: "1b266607"
translator: agent
reviewed_by: ""
---

## Storia

L'idea di correlazione nacque dallo studio dell'ereditarietà. Intorno al 1875 Francis Galton coltivò piselli odorosi a partire da semi di sette dimensioni. Scoprì che i semi nati da semi grandi erano grandi, ma in media meno dei genitori: le dimensioni tornavano verso la media [@oconnor2003ga]. Più tardi tracciò le altezze dei figli adulti rispetto alle altezze dei loro genitori e trovò lo stesso ritorno verso la media [@galton1886]. Il Capitolo 7 torna a questo effetto.

Nel 1888 Galton si chiese come siano legate tra loro le lunghezze di due parti dello stesso corpo, come l'avambraccio e l'altezza [@galton1888]. Misurò ogni lunghezza dalla sua mediana, in unità della sua dispersione, proprio come facciamo con i nostri punteggi z. Trovò poi la pendenza della retta di tendenza in queste unità e la chiamò indice di correlazione. Questa è la prima misura dell'intensità di un'associazione tra due grandezze [@stigler1986; @oconnor2003ga].

Karl Pearson lesse il libro di Galton Natural Inheritance del 1889 e portò avanti il lavoro [@oconnor2003pe]. In un articolo del 1896 trovò il valore migliore della correlazione per due grandezze che seguono una legge normale [@pearson1896; @stigler1986]. È la media dei prodotti degli scarti, divisa per il prodotto delle deviazioni standard. Questa è la formula della @prop:crr-formula, e $r$ viene ancora spesso chiamato coefficiente di correlazione di Pearson. Nel 1901 Pearson, Galton e lo zoologo Walter Weldon fondarono la rivista Biometrika per la statistica degli organismi viventi [@oconnor2003pe].

Gli avvertimenti di questo capitolo sono più recenti. Nel 1950 William Robinson dimostrò con i dati di un censimento che le correlazioni tra gruppi possono ingannare sulle persone [@robinson1950]. Nel 1973 Frank Anscombe pubblicò i suoi quattro insiemi di dati per mostrare che un calcolo richiede un grafico [@anscombe1973].

## Dove porta questo capitolo

Il Capitolo 7 trova la retta migliore per un grafico a dispersione. La sua pendenza è $r \frac{\sigma_y}{\sigma_x}$, e $r^2$ misura quanto della dispersione di $y$ la retta spiega. In P1 la correlazione di due variabili casuali è definita nello stesso modo, con valori attesi al posto delle medie, e la dimostrazione del @thm:crr-range diventa la disuguaglianza di Cauchy e Schwarz. Nell'algebra lineare, $r$ è il coseno dell'angolo tra le due liste di scarti, viste come vettori.

## Altri libri

Freedman, Pisani e Purves [@freedman2007] dedicano due capitoli alla correlazione, con molti grafici a dispersione di dati reali, come le altezze di padri e figli, e un'attenta discussione delle correlazioni ecologiche. Diez, Çetinkaya-Rundel e Barr [@diez2019] trattano la correlazione nel loro Capitolo 8, con dati reali ed esercizi con software. Stigler [@stigler1986] racconta in dettaglio la storia di Galton e Pearson.
