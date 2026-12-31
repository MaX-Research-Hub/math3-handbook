---
title: I grafi come modelli
source: content/D1-discrete-mathematics/09-graphs/01-graphs-as-models.md
source_hash: "21e81da4"
translator: agent
reviewed_by: ""
---

Un grafo conserva un solo tipo di informazione: quali coppie di oggetti sono collegate. Molti problemi dipendono da questa informazione e da nient'altro. Questa sezione ne mostra alcuni e presenta il primo passo di ciascuna soluzione: stabilire quali sono i vertici e quali gli archi.

## Oggetti e collegamenti

Ecco cinque problemi, ciascuno con il suo grafo.

1. Una carta stradale. I vertici sono le città e due città sono unite da un arco quando una strada va da una all'altra senza città intermedie. Una domanda: qual è il tragitto più breve da una città all'altra, misurato in numero di strade? Il Capitolo 10 risponde con la visita in ampiezza.
2. Una molecola. I vertici sono gli atomi e gli archi sono i legami chimici. La molecola del butano, $\mathrm{C_4H_{10}}$, ha 14 vertici e 13 archi. Una domanda: quante molecole hanno la stessa formula ma una forma diversa? Cayley se lo chiese nel 1874 e per rispondere contò gli alberi; il Capitolo 11 ne riprende una parte.
3. Una rete di amicizie. I vertici sono le persone e due persone sono unite quando sono amiche. Una domanda: in un gruppo di 6 persone, ce ne sono necessariamente 3 tutte amiche tra loro oppure 3 tutte sconosciute tra loro? L'@exr:graph-triangle-six dice di sì e il Capitolo 14 approfondisce.
4. Esami. I vertici sono gli esami di una scuola e due esami sono uniti quando uno studente sostiene entrambi. Due esami uniti non possono svolgersi nella stessa fascia oraria. Una domanda: qual è il minimo numero di fasce orarie che basta? Questo è il problema della colorazione del Capitolo 13.
5. Lavori e operai. I vertici sono gli operai e i lavori, e un operaio è unito a ogni lavoro che sa svolgere. Una domanda: ogni operaio può ottenere un lavoro diverso? Questo è il problema dell'accoppiamento del Capitolo 12.

In ogni caso teniamo gli oggetti e i collegamenti e dimentichiamo tutto il resto: la lunghezza delle strade, gli angoli dei legami, quanto è forte un'amicizia. Questo è il passo che Eulero fece per i ponti nella @fig:konigsberg. Un grafo è un modello e un buon modello conserva esattamente l'informazione di cui la domanda ha bisogno. Se la domanda chiede il tragitto più breve in chilometri, la lunghezza di ogni strada conta e assegniamo un numero a ogni arco. Il Capitolo 11 usa grafi pesati di questo tipo per trovare reti economiche.

## Due ponti tra le stesse due sponde

Il grafo di Königsberg ha una caratteristica che i grafi di questo volume di solito non hanno: due archi uniscono $A$ e $B$, e due archi uniscono $A$ e $C$. Un **multigrafo** ammette più di un arco tra gli stessi due vertici e può ammettere anche un [laccio]{.idx}, un arco da un vertice a sé stesso. Per il problema dei ponti il secondo ponte tra $A$ e $B$ conta, perché la passeggiata deve attraversarlo anch'esso.

La maggior parte delle domande di questo volume non ha bisogno di archi multipli. Due persone sono amiche oppure non lo sono, e due esami condividono uno studente oppure no. Quindi dalla sezione successiva in poi un grafo non ha lacci e ha al più un arco tra due vertici. Il Capitolo 10 torna ai multigrafi una volta sola, per dimostrare il teorema di Eulero sulle passeggiate che usano ogni arco una volta.

## La risposta per Königsberg

Il ragionamento dell'inizio del capitolo funziona per ogni multigrafo. Supponi che una passeggiata parta da un vertice $s$, finisca in un vertice $t \ne s$ e usi ogni arco esattamente una volta. Prendi un vertice $v$ che non è né $s$ né $t$. Ogni volta che la passeggiata arriva a $v$ per un arco, lascia $v$ per un altro arco. Quindi gli archi in $v$ vengono a coppie e il loro numero è pari. In $s$ il primo arco non ha un compagno, e nemmeno l'ultimo arco in $t$, quindi questi due vertici hanno un numero dispari di archi. Se la passeggiata finisce dove è iniziata, ogni vertice ha un numero pari di archi.

Quindi una passeggiata che attraversa ogni ponte di Königsberg una volta ha al più due zone di terra con un numero dispari di ponti. Tutte e quattro ne hanno un numero dispari e la passeggiata non esiste. Eulero lo dimostrò nel suo articolo [@euler1741]. Enunciò anche il viceversa: se un multigrafo connesso ha al più due vertici con un numero dispari di archi, la passeggiata esiste. Eulero non diede una dimostrazione del viceversa. Hierholzer la diede e la sua dimostrazione fu pubblicata nel 1873, dopo la sua morte. Il Capitolo 10 presenta la sua dimostrazione come algoritmo.

::: pitfall pit:graph-drawing-is-not-graph (Un disegno non è il grafo)
Un disegno rappresenta un grafo, ma il grafo è soltanto l'insieme dei vertici e l'elenco degli archi. Dove sono i punti, quanto sono lunghe le linee e se due linee si incrociano non conta. Nella @fig:konigsberg il vertice dell'isola è a sinistra nel grafo, ma andrebbe bene qualsiasi posizione. Due linee che si incrociano in un disegno non incontrano un vertice.
:::

::: check chk:graph-models
1. Nel grafo di una carta stradale, che cosa ti dice il numero di archi in una città?
2. Cinque pezzi di terra sono uniti da ponti, con 3, 4, 2, 5 e 2 ponti nei cinque pezzi. Esiste una passeggiata che attraversa ogni ponte esattamente una volta?
3. Perché il grafo degli esami di una scuola è un grafo con al più un arco tra due esami, anche quando molti studenti sostengono entrambi?
:::
