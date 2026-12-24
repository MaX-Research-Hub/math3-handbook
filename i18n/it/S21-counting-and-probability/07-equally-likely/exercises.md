---
title: Esercizi
source: content/S21-counting-and-probability/07-equally-likely/exercises.md
source_hash: "d10064fb"
translator: agent
reviewed_by: ""
---

::: exercise exr:eql-coin-die {level=1}
Si lancia una moneta e si lancia un dado. Scrivi lo spazio campionario come insieme di coppie del tipo $(\mathrm{T}, 3)$ e indica quanti elementi ha. Scrivi l'evento «una testa e un numero pari» come insieme e calcola la sua probabilità.
:::

::: exercise exr:eql-banana {level=1}
Le sei lettere di BANANA sono scritte su sei carte e se ne estrae una a sorte. Calcola la probabilità di ottenere A, di ottenere N e di ottenere B. Perché la risposta per A non è $\frac{1}{3}$?
:::

::: exercise exr:eql-card-rules {level=1}
Da un mazzo di 52 carte se ne estrae una. Le figure sono il fante, la donna e il re. Calcola la probabilità di (a) un re o una donna, (b) una carta rossa o una figura, (c) una carta che non è di cuori, (d) una carta che non è di cuori e non è un asso.
:::

::: exercise exr:eql-two-dice {level=1}
Si lanciano due dadi. Calcola la probabilità che (a) la somma sia al massimo 4, (b) esca un sei su almeno uno dei dadi, (c) il prodotto dei due numeri sia pari.
:::

::: exercise exr:eql-numbers {level=1}
Per due eventi, $P(A) = 0.45$, $P(B) = 0.3$ e $P(A \cap B) = 0.1$. Calcola (a) $P(A \cup B)$, (b) la probabilità che non si verifichi né $A$ né $B$, (c) la probabilità che si verifichi $A$ e non $B$.
:::

::: exercise exr:eql-red-hand {level=1}
Da un mazzo di 52 carte si dà una mano di 5 carte. Calcola la probabilità che (a) tutte e 5 le carte siano rosse, (b) la mano contenga tutti e quattro gli assi.
:::

::: exercise exr:eql-teachers {level=1}
Da 5 insegnanti e 7 studenti si sceglie a sorte un gruppo di 3 persone. Calcola la probabilità che il gruppo sia composto solo da studenti e la probabilità che contenga almeno un insegnante.
:::

::: exercise exr:eql-full-house {level=2}
Un full è una mano di 5 carte con tre carte dello stesso valore e due carte di un altro valore, per esempio tre re e due cinque. Conta i full e calcola la probabilità di ottenere un full.
:::

::: exercise exr:eql-two-pairs {level=2}
Una doppia coppia contiene due carte di un valore, due carte di un secondo valore e una quinta carta di un terzo valore. Calcola la probabilità di ottenere una doppia coppia. Perché la risposta non è $\binom{13}{1}\binom{4}{2}\binom{12}{1}\binom{4}{2}\binom{44}{1}$ diviso $\binom{52}{5}$?
:::

::: exercise exr:eql-letter {level=2}
Le sei lettere della parola inglese LETTER vengono disposte in fila in ordine casuale. Calcola la probabilità che le due lettere T siano vicine.
:::

::: exercise exr:eql-round-table {level=2}
Otto persone, tra cui Ana e Ben, si siedono attorno a un tavolo rotondo con 8 sedie in ordine casuale. Calcola la probabilità che Ana e Ben siano vicini. Confronta con la fila dell'@ex:eql-seats.
:::

::: exercise exr:eql-months {level=2}
Cinque persone indicano ciascuna il mese della propria nascita. Supponiamo che i 12 mesi siano equiprobabili. Calcola la probabilità che almeno due di loro indichino lo stesso mese.
:::

::: exercise exr:eql-divisible {level=2}
Si sceglie a sorte un numero da 1 a 100. Calcola la probabilità che sia divisibile per 2, per 3 o per 5.
:::

::: exercise exr:eql-lower-bound {level=2}
Dimostra che $P(A \cap B) \ge P(A) + P(B) - 1$ per tutti gli eventi $A$ e $B$. Un sondaggio dice che il 70% degli studenti di una scuola ama la musica e il 60% ama lo sport. Qual è la quota minima possibile di studenti che amano tutte e due le cose?
:::

::: exercise exr:eql-socks {level=3}
In un cassetto ci sono 6 paia di calzini, di 6 colori diversi. Si tirano fuori quattro calzini a caso. Calcola la probabilità che tra questi ci sia almeno un paio dello stesso colore.
:::

::: exercise exr:eql-your-birthday {level=3}
Quante altre persone devono trovarsi in una stanza perché la probabilità che almeno una compia gli anni nel tuo stesso giorno sia maggiore di $\frac{1}{2}$? Confronta la risposta con il 23 del problema del compleanno e spiega la differenza.
:::

::: exercise exr:eql-ranks {level=3}
Calcola la probabilità che una mano di 5 carte abbia 5 valori diversi. Usa la risposta per dimostrare che più della metà di tutte le mani ha 5 valori diversi.
:::

::: exercise exr:eql-more-heads {level=4}
Anna lancia $n + 1$ monete equilibrate e Bob lancia $n$ monete equilibrate. Dimostra che la probabilità che Anna ottenga più teste di Bob è esattamente $\frac{1}{2}$.
:::

## Parliamone

1. Una previsione meteorologica dice «70% di probabilità di pioggia domani». Che cos'è lo spazio campionario? I suoi esiti sono equiprobabili? In che cosa questa probabilità differisce dalla probabilità di ottenere un sei con un dado?
2. Il problema del compleanno suppone che tutti i 365 giorni siano giorni di nascita equiprobabili. In realtà in alcuni mesi nascono più bambini che in altri, e i gemelli hanno lo stesso compleanno. Questi fatti rendono più o meno probabile un compleanno in comune? Perché?
3. In una lotteria di 6 numeri su 49, la schedina 1, 2, 3, 4, 5, 6 ha la stessa probabilità di ogni altra schedina. Perché poche persone la scelgono? C'è un motivo per evitarla, se devi dividere il premio con gli altri vincitori?
4. Progetto. Trova diversi gruppi di 23 persone o più: classi, squadre sportive, i giocatori di una partita di calcio. Cerca o chiedi i loro compleanni e conta i gruppi con un compleanno in comune. Confronta la quota di questi gruppi con $p_{23} \approx 0.507$ e con i valori della @fig:eql-opening per le dimensioni dei tuoi gruppi.
