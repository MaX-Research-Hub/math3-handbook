---
title: Una quantità che cambia in un solo verso
source: content/D11-olympiad-combinatorics/03-monovariants/01-mono-one-way.md
source_hash: "046a7637"
translator: agent
reviewed_by: ""
---

Scrivi interi in una tabella con alcune righe e colonne. Una mossa sceglie una riga la cui somma è negativa, oppure una colonna la cui somma è negativa, e cambia il segno di ogni elemento in essa. Se nessuna riga e nessuna colonna ha una somma negativa, nessuna mossa è possibile e il processo si ferma. Si ferma sempre?

La @fig:mono-signs mostra una tabella di 3 righe e 4 colonne. La sua prima riga ha somma $-2$. Cambiarne i segni dà una riga con somma $2$, e allora la prima colonna ha una somma negativa. Una mossa può creare una nuova somma negativa altrove, quindi non è affatto ovvio che le mosse finiscano mai. In questa tabella finiscono dopo quattro mosse.

::: figure fig:mono-signs (Il processo dei segni) {fig=d11-mono-signs}
Il processo dei segni su una tabella con le somme di riga a destra e le somme di colonna in basso. Primo riquadro: l'inizio, con totale $-2$. Secondo riquadro: la fine, dopo aver cambiato i segni delle righe 1 e 3 e delle colonne 1 e 3. Il totale è salito a 16, e nessuna riga né nessuna colonna ha una somma negativa.
:::

## Osservare il totale

Guarda il totale $T$ di tutti gli elementi. Una mossa cambia i segni di una riga con somma $r < 0$. Gli elementi di quella riga aggiungono $r$ a $T$ prima della mossa e $-r$ dopo, e gli altri elementi non cambiano. Quindi $T$ cresce di $-2r = 2 \lvert r \rvert$. Lo stesso vale per una colonna. Ogni mossa aumenta $T$.

Il totale non può crescere all'infinito. Una mossa cambia solo i segni, quindi il valore assoluto di ogni elemento non cambia mai. Sia $A$ la somma dei valori assoluti di tutti gli elementi. Allora $A$ è un invariante, e $T \le A$ in ogni momento. Nella tabella della @fig:mono-signs, $A = 22$.

::: proposition prop:mono-signs (Cambiare i segni in una tabella)
Parti da una tabella di interi, e sia una mossa che cambia i segni di una riga o di una colonna con una somma negativa. Allora ogni sequenza di mosse si ferma, dopo al massimo $(A - T_0)/2$ mosse, dove $T_0$ è il totale iniziale e $A$ è la somma dei valori assoluti degli elementi. Quando si ferma, ogni riga e ogni colonna ha una somma almeno pari a 0.
:::

::: proof
Gli elementi sono interi, quindi una somma di riga o di colonna negativa è al più $-1$, e ogni mossa aumenta $T$ di almeno 2. Dopo $m$ mosse, $T \ge T_0 + 2m$. Poiché $T \le A$, si ha $T_0 + 2m \le A$, quindi $m \le (A - T_0)/2$. Il processo si ferma quando nessuna mossa è possibile, cioè quando nessuna riga né nessuna colonna ha una somma negativa.
:::

::: lean prop:mono-signs
:::

Per la tabella della @fig:mono-signs la stima è $(22 + 2)/2 = 12$ mosse, e il processo ne richiede 4. Una stima ricavata da un monovariante è spesso lontana dalla verità, ma è pur sempre una stima.

La proposizione dice più di «il processo si ferma». Dimostra un fatto sulle tabelle: i segni di qualsiasi tabella di interi possono essere cambiati, per righe e colonne, in modo che tutte le somme di riga e tutte le somme di colonna siano almeno 0. Abbiamo dimostrato che questo stato esiste mostrando che un processo lo raggiunge. L'@exr:mono-signs-real fa lo stesso per una tabella di numeri reali.

## La definizione

Il totale $T$ non era un invariante, dato che ogni mossa lo cambiava. Ma cambiava in una sola direzione. Diamo un nome a queste quantità.

::: definition def:mono-monovariant (Monovariante)
Sia $f$ una funzione dagli stati di un processo ai numeri reali. Allora $f$ è un **monovariante** se ogni mossa cambia $f$ nella stessa direzione: oppure $f(t) \le f(s)$ per ogni mossa da uno stato $s$ a uno stato $t$, oppure $f(t) \ge f(s)$ per ogni mossa. È stretto se la disuguaglianza è stretta per ogni mossa.
:::

Nel linguaggio della @def:ivt-state-graph, un monovariante stretto cala, o sale, lungo ogni arco del [[state-graph|grafo degli stati]]. Se cala, sostituisci $f$ con $-f$ per farlo salire, quindi il verso scelto non importa. Diciamo che $f$ cala quando $f(t) \le f(s)$ per ogni mossa, e cala strettamente quando $f(t) < f(s)$.

Un [[process-invariant|invariante]] è un monovariante di entrambi i tipi insieme. Nella tabella, $A$ era un invariante e $T$ un monovariante stretto, e la dimostrazione aveva bisogno di entrambi: $T$ cresce a ogni mossa, e $A$ gli impedisce di crescere all'infinito. Questo schema ritorna di continuo. Un monovariante si muove in una direzione, e qualcos'altro gli dà una stima dal basso o dall'alto.

## Che che cosa può fare un monovariante

Un monovariante stretto ha un primo uso che non richiede una stima dal basso: un processo con un monovariante stretto non torna mai a uno stato che ha lasciato. Se gli stati $s_0, s_1, \dots, s_m$ si susseguono e $f$ cala strettamente, allora $f(s_0) > f(s_1) > \dots > f(s_m)$, quindi gli stati sono tutti diversi. Il grafo degli stati non ha cicli orientati.

Quando il processo ha un numero finito di stati, questo basta per farlo fermare: una successione di stati diversi in un insieme finito è finita. La tabella della @fig:mono-signs ha un numero finito di stati, dato che ciascuno dei suoi 12 elementi mantiene il proprio valore assoluto e può solo cambiare segno. Quindi il processo si ferma dopo meno di $2^{12}$ mosse, anche se non sapessimo altro su $T$. La stima della @prop:mono-signs è molto migliore, ma questo ragionamento vale anche per una tabella di numeri reali.

Il Capitolo 2 ha già usato un monovariante. Nel problema dei sassi dell'USAMO 2015, l'@ex:ivt-stones, la somma di $\lvert D \rvert$ calava di almeno 2 a ogni mossa, e questo dimostrava che le mosse raggiungono la disposizione voluta.

Il resto del capitolo usa i monovarianti in quattro modi. La Sezione 2 fa fermare un processo quando ha un numero infinito di stati. La Sezione 3 mostra che uno stato non può essere raggiunto, perché il monovariante ha lì il valore sbagliato. La Sezione 5 limita e conta i passi, e la Sezione 6 determina dove finisce il processo.

::: check chk:mono-one-way
1. Esegui il processo dei segni sulla tabella con le righe $-1, 2$ e $3, -5$. Prendi una riga con somma negativa quando ce n'è una, altrimenti una colonna. Scrivi il totale dopo ogni mossa.
2. Su una lavagna di numeri positivi, una mossa cancella due numeri $a$ e $b$ e scrive $a + b$. Indica un invariante e un monovariante stretto.
3. Spiega perché un monovariante stretto non può mai essere un invariante di un processo che ha almeno una mossa.
:::
