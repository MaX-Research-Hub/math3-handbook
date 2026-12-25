---
title: Gli strumenti
source: content/S12-geometry-and-transformations/03-ruler-and-compass/01-ruc-tools.md
source_hash: "e348dff5"
translator: agent
reviewed_by: ""
---

In S7 hai disegnato con una riga, una squadretta e un goniometro, e hai letto lunghezze e angoli dalle loro tacche. Ogni lettura ha un piccolo errore. In questo capitolo usiamo due strumenti in modo più rigoroso.

## Due strumenti e due mosse

Il primo strumento è una riga non graduata: una riga di cui non usiamo le tacche. Il secondo strumento è un compasso. Ha due braccia, una con una punta di metallo e una con la matita.

Ogni strumento permette una sola mossa, come nella @fig:ruc-tools.

::: figure fig:ruc-tools {fig=s12-ruc-tools width=0.8}
(a) La riga traccia la retta passante per due punti che hai già. (b) Il compasso traccia la circonferenza di centro O passante per il punto A. Ogni punto di questa circonferenza, come B e C, dista da O quanto A.
:::

- Con la riga non graduata, traccia la retta per due punti che hai già. Puoi anche tracciare solo una sua parte, come il segmento tra i due punti.
- Con il compasso, metti la punta su un punto che hai, apri le braccia di una lunghezza che hai, e traccia una circonferenza o una parte di circonferenza.

Una parte di circonferenza è un arco. Su carta spesso disegni solo un arco breve vicino al punto dove ti aspetti un incrocio.

Ottieni nuovi punti in un solo modo: dove si incrociano rette e circonferenze che hai disegnato. Non puoi segnare un punto «a occhio», né leggere una lunghezza o un angolo da una scala.

::: definition def:ruc-construction (Costruzione con riga e compasso)
Una **costruzione con riga e compasso** è un elenco di passi. Ogni passo traccia una retta per due punti che abbiamo, oppure una circonferenza con un centro che abbiamo e un raggio che abbiamo. I nuovi punti sono gli incroci di queste rette e circonferenze.
:::

Un disegno reale ha errori, perché la matita ha uno spessore e la mano si muove un po'. Una costruzione è esatta in un altro senso. Se ogni passo fosse disegnato perfettamente, il risultato sarebbe esatto. Quindi quando chiediamo perché una costruzione funziona, ragioniamo sul disegno perfetto, non sul tuo foglio.

## La circonferenza e i suoi punti

Ogni costruzione in questo capitolo dipende da un fatto di S7. Una circonferenza è l'insieme di tutti i punti che distano un [[radius|raggio]] dal suo [[centre-of-circle|centro]]. Quindi il compasso trasporta una lunghezza. Qualunque punto la matita disegni, la sua distanza dal centro è l'apertura del compasso.

::: proposition prop:ruc-circle-test (Sulla circonferenza, dentro o fuori)
Prendiamo una circonferenza di centro $O$ e raggio $r$ e un punto $P$. Allora $P$ sta sulla circonferenza se $OP = r$, dentro la circonferenza se $OP < r$, e fuori dalla circonferenza se $OP > r$.
:::

In ogni costruzione usiamo la prima parte in entrambi i sensi. Se un punto sta sulla circonferenza, la sua distanza dal centro è $r$. Se la sua distanza dal centro è $r$, allora sta sulla circonferenza.

## Copiare un segmento

Il primo compito è copiare una lunghezza. Hai un segmento $AB$ e vuoi un segmento della stessa lunghezza su un'altra retta, a partire da un punto $P$. La @fig:ruc-copy-segment mostra i due passi.

::: figure fig:ruc-copy-segment {fig=s12-ruc-copy-segment width=0.8}
(a) Metti la punta del compasso in A e aprilo finché la matita è in B. (b) Senza cambiare l'apertura, metti la punta in P e traccia un arco che taglia la retta in Q.
:::

::: example ex:ruc-copy-segment (Copia un segmento)
Copia il segmento $AB$ su una retta, a partire dal punto $P$ della retta.

Passo 1. Metti la punta del compasso su $A$ e aprilo finché la matita tocca $B$.

Passo 2. Mantieni l'apertura. Metti la punta su $P$ e traccia un arco che taglia la retta. Chiama l'incrocio $Q$.

Perché funziona: l'arco è parte della circonferenza di centro $P$ e raggio $AB$. Il punto $Q$ sta su questa circonferenza, quindi $PQ = AB$.
:::

Con le copie puoi sommare e sottrarre lunghezze. Per sommare, copia $AB$ da $P$ a $Q$, poi copia $CD$ da $Q$ lungo la stessa retta, allontanandoti da $P$. Per il nuovo estremo $R$ vale $PR = AB + CD$. Per sottrarre, copia $CD$ da $Q$ verso $P$. Allora la distanza da $P$ al nuovo estremo è $AB - CD$, se $CD$ è la lunghezza minore.

 Allo stesso modo puoi raddoppiare una lunghezza. Ma non puoi ancora dividere una lunghezza a metà. Per questo serve la costruzione del punto medio, nella @sec:ruc-bisectors.

::: pitfall pit:ruc-opening (Non cambiare l'apertura)
Il compasso copia una lunghezza solo se la sua apertura resta la stessa dal primo punto al secondo. Tienilo in cima e non premere sulle braccia. Un compasso con lo snodo lento può chiudersi un po' quando lo sollevi, e allora ogni passo successivo porta con sé l'errore.
:::

Molti problemi in questo capitolo danno lunghezze come «5 cm». Allora puoi prendere la lunghezza dalla riga una volta sola, all'inizio. Dopo, ogni passo usa solo le due mosse.

::: check chk:ruc-tools
1. Una circonferenza ha centro $O$ e raggio 4 cm. I punti $P$, $Q$ e $R$ hanno $OP = 4$ cm, $OQ = 3.5$ cm e $OR = 5$ cm. Quale punto sta sulla circonferenza, quale dentro e quale fuori?
2. Hai un segmento di 3 cm e un segmento di 5 cm. Come costruisci un segmento di 8 cm e uno di 2 cm?
3. Perché non devi mettere un nuovo punto dove pensi che una retta «dovrebbe» finire?
:::
