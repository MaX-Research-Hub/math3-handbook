---
title: "Contare gli esiti"
source: content/S21-counting-and-probability/07-equally-likely/03-eql-counting.md
source_hash: "39e7db8f"
translator: agent
reviewed_by: ""
---

Con esiti equiprobabili, ogni probabilità è una frazione $\frac{|A|}{|\Omega|}$. Quindi ogni problema si riduce a due problemi di conteggio: contare lo spazio campionario e contare l'evento. Gli strumenti dei Capitoli 1-3 servono per tutti e due. La regola principale è contare il numeratore e il denominatore della frazione nello stesso modo. Se lo spazio campionario conta elenchi ordinati, anche l'evento deve contare elenchi ordinati.

## Mani di carte

Una mano di 5 carte su 52 è una selezione: l'ordine in cui le carte arrivano non cambia la mano. Quindi lo spazio campionario è l'insieme di tutti i sottoinsiemi a 5 elementi del mazzo, e
$$ |\Omega| = \binom{52}{5} = 2\,598\,960. $$
Quando le carte sono ben mescolate, tutte le mani sono equiprobabili.

::: example ex:eql-two-aces (Esattamente due assi)
Per formare una mano con esattamente due assi, scegli 2 tra i 4 assi e poi 3 tra le 48 carte che non sono assi. Per il principio di moltiplicazione ci sono
$$ \binom{4}{2}\binom{48}{3} = 6 \cdot 17\,296 = 103\,776 $$
mani di questo tipo. Quindi $P(\text{esattamente due assi}) = \frac{103\,776}{2\,598\,960} \approx 0.040$. Circa una mano su 25 ha esattamente due assi.
:::

::: example ex:eql-flush (Colore)
Il colore è una mano di 5 carte dello stesso seme. Scegli il seme in 4 modi, poi 5 delle sue 13 carte in $\binom{13}{5} = 1287$ modi. Quindi ci sono $4 \cdot 1287 = 5148$ mani con un colore, e la probabilità è $\frac{5148}{2\,598\,960} \approx 0.002$, circa una mano su 500.
:::

::: example ex:eql-at-least-ace (Almeno un asso)
Il complementare di «almeno un asso» è «nessun asso», cioè una mano di 5 carte tra le 48 che non sono assi. Quindi
$$ P(\text{almeno un asso}) = 1 - \frac{\binom{48}{5}}{\binom{52}{5}} = 1 - \frac{1\,712\,304}{2\,598\,960} \approx 0.341. $$
:::

::: pitfall pit:eql-ace-twice (Un asso, poi quattro carte qualsiasi)
Leo conta le mani con almeno un asso come «scegli un asso in 4 modi, poi altre 4 carte tra le restanti 51 in $\binom{51}{4}$ modi». Questo dà $4 \cdot 249\,900 = 999\,600$ mani, e una probabilità di circa 0.385, troppo grande. Una mano con l'asso di picche e l'asso di cuori viene contata due volte: una volta scegliendo prima l'asso di picche, una volta scegliendo prima l'asso di cuori. Una mano con più assi viene contata ancora più volte. Il complementare nell'@ex:eql-at-least-ace evita il problema.
:::

## Comitati e lotterie

::: example ex:eql-committee (un comitato a sorte)
Una classe ha 12 ragazze e 8 ragazzi. Un comitato di 4 viene scelto a sorte, quindi tutti i gruppi di 4 alunni sono equiprobabili. Qual è la probabilità di avere 2 ragazze e 2 ragazzi?

Ci sono $\binom{20}{4} = 4845$ comitati. I comitati con 2 ragazze e 2 ragazzi sono $\binom{12}{2}\binom{8}{2} = 66 \cdot 28 = 1848$. Quindi la probabilità è $\frac{1848}{4845} \approx 0.381$.
:::

::: example ex:eql-lottery (Una lotteria 6 su 49)
Un biglietto di una lotteria è un insieme di 6 numeri da 1 a 49, e l'estrazione è anch'essa un insieme di 6 numeri. Ci sono $\binom{49}{6} = 13\,983\,816$ estrazioni possibili, quindi un biglietto vince il premio massimo con probabilità $\frac{1}{13\,983\,816}$, circa 1 su 14 milioni. Per indovinare esattamente 3 numeri, l'estrazione deve contenere 3 dei tuoi 6 numeri e 3 degli altri 43. La probabilità è
$$ \frac{\binom{6}{3}\binom{43}{3}}{\binom{49}{6}} = \frac{20 \cdot 12\,341}{13\,983\,816} \approx 0.018. $$
:::

## Esiti ordinati

In alcuni esperimenti l'ordine fa parte dell'esito. Allora lo spazio campionario conta elenchi, e usiamo permutazioni e potenze.

::: example ex:eql-seats (Due amici in fila)
Sei persone, tra cui Ana e Ben, si siedono in fila su 6 posti in ordine casuale. Qual è la probabilità che Ana e Ben siano vicini?

Lo spazio campionario è l'insieme dei $6! = 720$ ordini. Unisci Ana e Ben in un unico blocco. Il blocco e le altre 4 persone formano 5 elementi in fila, in $5! = 120$ ordini, e il blocco stesso ha 2 ordini. Quindi $|A| = 2 \cdot 120 = 240$, e $P(A) = \frac{240}{720} = \frac{1}{3}$.

Un conteggio più breve dà la stessa risposta. Contano solo i due posti di Ana e Ben. Ci sono $\binom{6}{2} = 15$ coppie di posti, equiprobabili, e 5 di queste sono coppie di posti vicini. Quindi la probabilità è $\frac{5}{15} = \frac{1}{3}$.
:::

I due conteggi nell'@ex:eql-seats usano spazi campionari diversi, uno con 720 esiti e uno con 15. Tutti e due sono corretti, perché in ciascuno gli esiti sono equiprobabili. Scegli lo spazio campionario più piccolo che risponda comunque alla domanda.

## Il problema del compleanno

Ora possiamo rispondere alla domanda iniziale. Supponiamo che ogni persona nasca in uno dei 365 giorni, tutti equiprobabili, e che i compleanni di persone diverse non dipendano l'uno dall'altro. Escludiamo il 29 febbraio.

::: theorem thm:eql-birthday (Compleanni in comune)
In un gruppo di $n$ persone, con $n \le 365$, la probabilità che almeno due abbiano lo stesso compleanno è
$$ p_n = 1 - \frac{365 \cdot 364 \cdots (365 - n + 1)}{365^n}. $$
:::

::: proof
Un esito è l'elenco degli $n$ compleanni, nell'ordine delle persone. Ogni compleanno ha 365 possibilità, quindi $|\Omega| = 365^n$. Il complementare dell'evento è «tutti gli $n$ compleanni sono diversi». In un elenco di questo tipo, la prima persona ha 365 possibilità, la seconda 364, e così via, e la persona numero $n$ ha $365 - n + 1$ possibilità. Per il principio di moltiplicazione, il complementare ha $365 \cdot 364 \cdots (365 - n + 1)$ esiti. La regola del complementare dà $p_n$.
:::

Per $n = 23$ la frazione vale circa 0.493, quindi $p_{23} \approx 0.507$. Per $n = 30$, $p_{30} \approx 0.706$. Questi sono i valori della @fig:eql-opening.

Perché la probabilità è così grande? Un gruppo di 23 persone ha $\binom{23}{2} = 253$ coppie di persone, e ogni coppia può avere lo stesso compleanno. «Qualcuno ha il mio stesso compleanno?» è una domanda diversa. Considera solo 22 coppie, quelle di cui faccio parte io, e la sua probabilità in un gruppo di 23 è $1 - \left(\frac{364}{365}\right)^{22} \approx 0.06$.

::: check chk:eql-counting
1. Trova la probabilità che una mano di 5 carte abbia 5 cuori.
2. Tre lettere vengono scelte a caso tra le 26 dell'alfabeto inglese, senza ripetizioni, e scritte in fila. Trova la probabilità che la fila sia la parola CAT.
3. Una scatola contiene 5 lampadine funzionanti e 3 difettose. Si prendono due lampadine a caso. Trova la probabilità che tutte e due siano funzionanti.
4. Trova la probabilità che 4 persone abbiano 4 compleanni diversi.
:::
