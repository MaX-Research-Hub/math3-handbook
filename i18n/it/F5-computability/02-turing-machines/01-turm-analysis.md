---
title: L'analisi di Turing
source: content/F5-computability/02-turing-machines/01-turm-analysis.md
source_hash: "d12d77df"
translator: agent
reviewed_by: ""
---

Turing non partì da una macchina. Partì da una persona che calcola con carta e matita seguendo una regola fissa, e chiese quali parti di quel lavoro siano essenziali. Questa sezione segue il suo ragionamento, passo per passo. Ogni passo elimina una libertà che una regola non può usare, e ciò che resta alla fine è la macchina della @sec:turm-machine.

## Una persona che calcola

Nel 1936 la parola «computer» designava una persona che calcola. Turing considerò una simile persona che attua un metodo fisso, per esempio la divisione in colonna o la ricerca di una derivazione in un sistema formale [@turing1937, Sezione 9]. La persona scrive simboli sulla carta, li osserva e decide cosa scrivere dopo. Nulla è lasciato all'intuito: a ogni istante la regola e la carta determinano l'azione successiva. È il requisito della @sec:rgm-algorithms secondo cui ogni passo deve essere determinato dalle istruzioni e dai dati correnti.

La carta è divisa in quadrati, come in un quaderno di aritmetica, con un simbolo in ogni quadrato. Turing allora motivò cinque restrizioni, ognuna delle quali vale per qualsiasi persona che calcola.

1. *Un numero finito di simboli.* Una persona può distinguere solo un numero finito di simboli. Se ce ne fossero infiniti, alcuni sarebbero arbitrariamente simili tra loro, e la persona non potrebbe essere sicura di quale simbolo contenga un quadrato. Un numero lungo come $17\,325$ non è un solo simbolo: la persona lo legge cifra per cifra.
2. *Un numero finito di stati mentali.* Ciò che la persona fa dopo dipende da ciò che vede e dal suo stato mentale. Lo stato mentale registra a quale passo del metodo si trova e che cosa ha notato. Turing sostenne che occorra prendere in considerazione solo un numero finito di stati mentali, per la stessa ragione dei simboli. Tutto ciò che la persona deve ricordare in più può essere scritto sulla carta.
3. *Uno sguardo limitato.* A un dato momento la persona osserva solo un numero limitato di quadrati. Per leggerne altri, deve spostarsi.
4. *Una modifica alla volta.* Un'azione modifica il simbolo in un quadrato osservato, oppure sposta l'attenzione su altri quadrati. Una modifica più ampia è una sequenza di tali azioni.
5. *Spostamenti limitati.* Uno spostamento dell'attenzione porta a un quadrato entro una distanza limitata da un quadrato osservato prima. Una persona che «cerca il posto segnato dalla stella» può essere modellata mediante una ricerca della stella, quadrato per quadrato.

## Dalla persona alla macchina

Le cinque restrizioni lasciano un processo con un numero finito di simboli e un numero finito di stati, che a ogni passo legge una regione limitata e la modifica leggermente. Turing lo semplificò ulteriormente, senza perdere nulla di ciò che può calcolare.

Uno sguardo su un numero limitato di quadrati può essere sostituito da uno sguardo su un solo quadrato. Leggere $k$ quadrati equivale a leggerli uno alla volta e a ricordare ciò che è stato letto nello stato. Questi ricordi sono finiti, quindi un numero finito di stati basta ancora. Un spostamento a distanza limitata è un numero limitato di spostamenti di un quadrato. Un foglio di carta bidimensionale può essere sostituito da una fila di quadrati. Un foglio è una lista delle sue righe, e le righe possono essere scritte una dopo l'altra con un marcatore tra loro. La fila deve non avere fine, perché nessun limite sulla carta è fissato in anticipo.

Ciò che resta è una macchina con un insieme finito di stati e un nastro di quadrati in fila, con una testina su un quadrato. A ogni passo la macchina legge il simbolo sotto la testina, scrive un simbolo lì, sposta la testina di un quadrato a sinistra o a destra ed entra in un nuovo stato, tutto come determinato da una tabella finita. La @fig:turm-machine la disegna. Nello stesso anno Post descrisse un operaio che si muove lungo una fila di caselle e le segna o le cancella, un modello vicino a quello di Turing [@post1936].

::: figure fig:turm-machine {fig=f5-turm-machine width=0.9}
Una macchina di Turing. Il nastro è una fila di celle senza fine in nessuna delle due direzioni. Tutte tranne un numero finito di celle contengono il simbolo vuoto, qui lasciato vuoto. La testina è su una cella, incorniciata. Il controllo finito contiene lo stato e la tabella delle transizioni. In un passo legge il simbolo sotto la testina, scrive un simbolo, sposta la testina di una cella e cambia stato.
:::

## Che cosa mostra il ragionamento

Il ragionamento di Turing non è un teorema. La sua premessa, una persona che calcola per regola, non è un oggetto matematico, e nessuna dimostrazione può collegare una nozione informale a una formale. Ciò che il ragionamento fa è rendere visibili le restrizioni. Chi dubita che la macchina calcoli tutto ciò che è calcolabile deve indicare un passo dell'analisi che fallisce per qualche metodo di calcolo. Gödel, che aveva dubitato delle definizioni precedenti, accettò questa.

La tesi che la macchina di Turing calcoli esattamente le funzioni calcolate da qualche algoritmo è la tesi di Church-Turing. Il Capitolo 4 la enuncia e raccoglie le evidenze. L'evidenza più forte è che ogni definizione esatta di algoritmo mai proposta dà le stesse funzioni. Questo capitolo dimostra il primo caso di tale accordo: le macchine di Turing e le macchine a registri calcolano le stesse funzioni parziali (@thm:turm-equivalence).

::: check chk:turm-analysis
1. Una persona somma due numeri di $20$ cifre con il metodo scolastico. Quali stati mentali richiede il metodo, almeno? Che cosa deve essere scritto invece di essere ricordato?
2. Perché, secondo il ragionamento di Turing, una persona non può usare un numero infinito di simboli? Perché un numero di $20$ cifre non è un singolo simbolo?
3. Un metodo chiede alla persona di confrontare il primo e l'ultimo simbolo di una parola lunga. Come esegue questo passo una persona con uno sguardo limitato?
:::
