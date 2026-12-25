---
title: Simmetria di rotazione
source: content/S7-shapes-area-and-volume/04-folding-and-turning/04-symm-turn.md
source_hash: "4776523f"
translator: agent
reviewed_by: ""
---

Ben fa una girandola di carta. La fissa a un bastoncino con uno spillo nel centro e ci soffia sopra. La girandola gira. «Quando si ferma, sembra uguale a prima», dice. «Ma è davvero uguale?» In questa sezione scopri la simmetria di rotazione.

## Una figura che torna su sé stessa

Guarda la @fig:symm-pinwheel. Ben mette un punto su una pala. Dopo un quarto di giro attorno allo spillo, il punto è su una pala nuova. Ma la girandola intera occupa lo stesso posto di prima. Senza il punto, non puoi accorgerti che ha girato.

::: figure fig:symm-pinwheel {fig=s7-symm-pinwheel width=0.85}
(a) Una girandola con una pala segnata. (b) Dopo un quarto di giro il punto è su un'altra pala, ma la girandola sembra uguale.
:::

Una figura ha **simmetria di rotazione** quando una rotazione attorno a un punto, minore di un [[full-turn|giro completo]], porta la figura esattamente su sé stessa. Il punto è il centro della rotazione. La girandola ha simmetria di rotazione, con un quarto di giro. Prova a piegarla: nessuna piega fa combaciare le due metà. Quindi una figura può avere simmetria di rotazione e nessun asse di simmetria.

## La prova con la carta velina

Metti un foglio di carta velina sulla figura e ricalcala. Tieni ferma la carta velina nel centro con la punta di una matita, come uno spillo. Gira lentamente la carta velina. Ogni volta che la copia torna a coincidere con la figura, fermati e segna di quanto hai ruotato. La @fig:symm-turn-test mostra questa prova per un parallelogramma.

::: figure fig:symm-turn-test {fig=s7-symm-turn-test width=0.95}
La prova con la carta velina. (a) La copia è sopra il parallelogramma. (b) Dopo un quarto di giro non coincide. (c) Dopo mezzo giro coincide di nuovo.
:::

Il parallelogramma coincide con sé stesso dopo mezzo giro, quindi ha simmetria di rotazione. Coincide di nuovo dopo un altro mezzo giro. A quel punto il giro è completo, e la copia è tornata dov'era all'inizio. In un giro intero, il parallelogramma coincide con sé stesso 2 volte.

## L'ordine della simmetria di rotazione

In un giro intero, conta quante volte una figura coincide con sé stessa. Conta anche la fine del giro intero. Chiamiamo questo numero l'ordine della simmetria di rotazione. Le rotazioni che fanno coincidere il parallelogramma sono $180^\circ$ e $360^\circ$, quindi il suo ordine è 2. Una figura con ordine 1 coincide con sé stessa solo alla fine di un giro intero. Non ha simmetria di rotazione.

Guarda la @fig:symm-turn-orders. Scrivi per ogni figura la rotazione più piccola che la fa coincidere con sé stessa e il suo ordine.

::: figure fig:symm-turn-orders {fig=s7-symm-turn-orders width=1.0}
Quattro figure, con l'ordine della loro simmetria di rotazione e la loro rotazione più piccola. Il braccio colorato della ruota a tre bracci mostra dove va un braccio.
:::

| figura | rotazione più piccola | ordine | rotazione più piccola $\times$ ordine |
|---|---|---|---|
| lettera S | $180^\circ$ | 2 | $360^\circ$ |
| ruota a tre bracci | $120^\circ$ | 3 | $360^\circ$ |
| quadrato | $90^\circ$ | 4 | $360^\circ$ |
| esagono regolare | $60^\circ$ | 6 | $360^\circ$ |

L'ultima colonna è sempre $360^\circ$, un giro intero. Non è un caso.

::: proposition prop:symm-order (Rotazione minima e ordine)
Per una figura con simmetria di rotazione, la rotazione più piccola che la fa coincidere con sé stessa, moltiplicata per l'ordine, è $360^\circ$. Quindi la rotazione più piccola è $360^\circ$ diviso l'ordine.
:::

::: proof (Perché funziona)
Chiama $s$ la rotazione più piccola che fa coincidere la figura con sé stessa. Se una rotazione fa coincidere la figura, allora anche quella rotazione fatta due volte la fa coincidere. Quindi anche le rotazioni $s$, $2 \times s$, $3 \times s$ e così via fanno coincidere la figura. C'è una rotazione $t$ che fa coincidere la figura e non è in questo elenco? Allora $t$ è compresa tra due di queste, per esempio tra $2 \times s$ e $3 \times s$. Ruota di $t$, e poi ruota indietro di $2 \times s$. Entrambi i movimenti portano la figura su sé stessa, quindi anche il risultato la fa coincidere. Ma il risultato è una rotazione di $t - 2 \times s$, che è minore di $s$. Questo è impossibile, perché $s$ è la rotazione più piccola che fa coincidere la figura. Quindi le rotazioni che fanno coincidere la figura sono esattamente $s$, $2 \times s$, $3 \times s$, e così via. Il giro intero di $360^\circ$ fa coincidere la figura, quindi è uno di questi. Se è $n \times s$, allora la figura coincide con sé stessa $n$ volte in un giro intero, e l'ordine è $n$.
:::

::: example ex:symm-star (L'ordine di una stella)
Una stella ha 5 punte tutte uguali. Qual è la sua rotazione più piccola? Il suo ordine è 5, perché ciascuna delle 5 punte può andare in alto. Per la @prop:symm-order, la rotazione più piccola è $360^\circ \div 5 = 72^\circ$. Controlla con la carta velina.
:::

::: pitfall pit:symm-two-kinds (Due tipi di simmetria)
Kim dice: «Il triangolo isoscele è simmetrico, quindi ha anche simmetria di rotazione.» Ricalcalo e gira la copia. Non coincide con sé stesso fino al giro intero, quindi il suo ordine è 1. La simmetria rispetto a un asse e la simmetria di rotazione sono due cose diverse. La girandola ha simmetria di rotazione e nessun asse di simmetria. Il triangolo isoscele ha un asse di simmetria e nessuna simmetria di rotazione. Un quadrato ha entrambe.
:::

::: check chk:symm-turn
1. Qual è l'ordine della simmetria di rotazione di un rettangolo che non è un quadrato? Qual è la sua rotazione più piccola?
2. Una figura ha ordine 8. Qual è la sua rotazione più piccola?
3. Quali lettere maiuscole tra H, N, S, T e Z coincidono con se stesse dopo mezzo giro?
:::
