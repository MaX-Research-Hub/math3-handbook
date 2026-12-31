---
title: Quando un cobordismo è un cilindro?
source: content/G9-differential-topology/09-h-cobordism-theorem/01-hcob-opening.md
source_hash: "89d7584e"
translator: agent
reviewed_by: ""
---

Il cilindro $V \times [0, 1]$ è il cobordismo più banale da $V$ a $V$. Inserisci alcune coppie standard di manici, falli scorrere l'uno sull'altro e sposta le sfere di attaccamento. Si ha ancora il cilindro, ma nessuno riesce a vederlo, come nella @fig:hcob-opening. Ora qualcuno ti dà un elenco di manici. Come fai a scoprire se si tratta di un cilindro?

## Un test facile da calcolare

Un cilindro si ritrae sulla sua estremità inferiore, quindi $H_*(V \times [0, 1], V \times 0) = 0$. Questo è un test. Dall'elenco dei manici si ottengono le matrici $D_\lambda$, e queste danno $H_*(W, V)$ con un calcolo finito. Consideriamo alcuni cobordismi $W$ da $V$ a $V'$, con il numero $c_\lambda$ di manici di indice $\lambda$.

| $W$ | $V$ e $V'$ | $c_0, c_1, c_2, \dots$ | $H_*(W, V)$ |
| --- | --- | --- | --- |
| anello, costruito come cilindro | circonferenze | $0, 0, 0$ | $0$ |
| anello, con una striscia e un coperchio | circonferenze | $0, 1, 1$ | $0$ |
| toro con due buchi | circonferenze | $0, 2, 0$ | $H_1 = \mathbb{Z}^2$ |
| $S^2 \times D^4$ senza una piccola palla nel suo interno | $S^5$ e $S^2 \times S^3$ | $0, 0, 1, 0, 0, 0, 0$ | $H_2 = \mathbb{Z}$ |

Nella terza e nella quarta riga il gruppo non è $0$, quindi questi cobordismi non sono cilindri. Nelle prime due righe è $0$. Basta? In dimensione $2$ sì, per la classificazione delle superfici. In generale la risposta è no: la @sec:hcob-spheres contiene un cobordismo di dimensione $6$ tra due sfere che supera il test ma non è un cilindro. Il suo gruppo fondamentale non è banale. La sorpresa è che questo è l'unico ostacolo. Se tutti i gruppi fondamentali sono banali e la dimensione è almeno $6$, il test decide.

## Che cosa guadagniamo

Un teorema del genere trasforma l'algebra in geometria. I gruppi di omologia non dicono nulla sulle applicazioni lisce, eppure ci danno un diffeomorfismo. Una conseguenza riguarda le sfere. Prendi una varietà chiusa semplicemente connessa che ha l'omologia di $S^n$ e rimuovi due dischi piccoli. Ciò che resta è un cobordismo tra due sfere che supera il test. Se è un cilindro, allora la varietà è fatta di due dischi ed è omeomorfa alla sfera.

## Il piano

Rimuoviamo i manici a coppie finché non ne resta nessuno. La @fig:hcob-plan mostra l'ordine.

::: figure fig:hcob-plan {fig=g9-hcob-plan width=1.0}
I quattro passi della dimostrazione per $n = 8$. Ogni riga mostra gli indici che restano prima di un passo, e le frecce indicano il passo. Prima vanno via i manici degli indici $0$ e $n$, poi quelli degli indici $1$ e $n - 1$. Poi le matrici rimuovono gli indici dal basso, $2$ con $3$ e così via. Gli ultimi due indici $n - 3$ e $n - 2$ vanno via dopo aver capovolto il cobordismo.
:::

1. Quando due manici si possono togliere insieme? Se la sfera di attaccamento di quello sopra incontra la sfera di cintura di quello sotto in esattamente un punto. Se ne occupa la @sec:hcob-first.
2. La matrice conosce il numero di questi punti con i segni, e solo questo. Quando possiamo rimuovere due punti con segni opposti? C'è un disco tra loro, e la dimensione deve essere abbastanza grande perché ciò sia possibile. Se ne occupa la @sec:hcob-whitney.
3. Che dire dei manici di indice $0$ e $1$? Un laccio può scorrere lungo un 1-manico, e abbiamo bisogno del gruppo fondamentale (@sec:hcob-second).
4. I numeri nella matrice non sono per forza $\pm 1$. Gli scorrimenti cambiano la base, e allora la matrice diventa la matrice identità (@sec:hcob-matrix).

Dopo la dimostrazione seguono le conseguenze per dischi e sfere (@sec:hcob-spheres), i limiti del teorema (@sec:hcob-limits) e un programma per le matrici (@sec:hcob-computing).

::: check chk:hcob-opening
1. Per l'anello con una striscia e un coperchio, scrivi la matrice $D_2$.
2. Perché nell'ultima riga della tabella si ha $H_2(W, V) = \mathbb{Z}$?
3. $H_*(W, V) = 0$ implica che $V$ e $V'$ hanno la stessa caratteristica di Eulero?
:::
