---
title: "Spazi campionari ed eventi"
source: content/S21-counting-and-probability/07-equally-likely/01-eql-space.md
source_hash: "108f9e58"
translator: agent
reviewed_by: ""
---

Lancia due dadi, uno rosso e uno blu. In S13 hai costruito una tabella di 36 celle per questo esperimento, una cella per ogni coppia di numeri. La tabella è un insieme: l'insieme di tutte le cose che possono accadere. In questa sezione diamo un nome a questo insieme e formuliamo ogni domanda sui dadi come una domanda su una parte dell'insieme.

## Lo spazio campionario

::: definition def:eql-space (Spazio campionario ed esito) {lean="none: the school name for a finite set of outcomes of an experiment, the carrier of a probability measure on a finite type"}
Lo **spazio campionario** di un esperimento è l'insieme di tutti i suoi risultati possibili. Lo scriviamo $\Omega$, la lettera greca omega maiuscola. Ogni elemento di $\Omega$ è un esito. In questo libro uno spazio campionario è sempre un insieme finito e, a ogni esecuzione dell'esperimento, si verifica esattamente un esito.
:::

Per un dado, $\Omega = \{1, 2, 3, 4, 5, 6\}$. Per una moneta, $\Omega = \{\mathrm{T}, \mathrm{C}\}$, con T per testa e C per croce. Per il dado rosso e il dado blu, un esito è una coppia $(r, b)$: il numero $r$ sul dado rosso e il numero $b$ sul dado blu. Quindi
$$ \Omega = \{(r, b) : r, b \in \{1, 2, 3, 4, 5, 6\}\}, $$
e, per il principio di moltiplicazione (@thm:mpr-product), $|\Omega| = 6 \cdot 6 = 36$.

Lo spazio campionario deve elencare ogni risultato possibile esattamente una volta. Due elenchi non funzionano. L'elenco $\{1, 2, 3, 4, 5\}$ per un dado omette 6. L'elenco $\{\text{pari}, \text{dispari}, 6\}$ conta l'esito 6 due volte, perché 6 è pari.

## Gli eventi

Una domanda sull'esperimento, come «la somma è 8?», ha risposta sì per alcuni esiti e no per gli altri. Gli esiti con risposta sì formano un sottoinsieme di $\Omega$.

::: definition def:eql-event (Evento) {lean="none: the school name for a subset of a finite sample space"}
Un **evento** è un sottoinsieme dello spazio campionario. Un evento $A$ si verifica quando l'esito dell'esperimento è un elemento di $A$.
:::

Per i due dadi, l'evento «la somma è 8» è
$$ A = \{(2, 6), (3, 5), (4, 4), (5, 3), (6, 2)\}, $$
con $|A| = 5$. L'evento «un doppio» è $B = \{(1, 1), (2, 2), \dots, (6, 6)\}$, con $|B| = 6$. La @fig:eql-dice mostra i due eventi nella tabella dei 36 esiti.

::: figure fig:eql-dice {fig=s21-eql-dice width=0.6}
I 36 esiti di un dado rosso e un dado blu. L'evento $A$, «la somma è 8», è la diagonale di 5 celle che scende da sinistra a destra. L'evento $B$, «un doppio», è l'altra diagonale, di 6 celle. I due eventi hanno in comune la cella $(4, 4)$.
:::

Due eventi sono speciali. L'insieme vuoto $\varnothing$ è un evento che non si verifica mai, l'[[impossible-event|evento impossibile]] di S13. L'insieme $\Omega$ intero è un evento che si verifica sempre, l'[[certain-event|evento certo]].

## O, e, non

Le parole che collegano gli eventi diventano operazioni sugli insiemi. Siano $A$ e $B$ due eventi.

- L'evento «$A$ o $B$» si verifica quando si verifica $A$, o si verifica $B$, o si verificano tutti e due. È l'unione $A \cup B$.
- L'evento «$A$ e $B$» si verifica quando si verificano tutti e due. È l'intersezione $A \cap B$.
- L'evento «non $A$» si verifica quando $A$ non si verifica. È il complementare $A^c$, l'insieme degli esiti di $\Omega$ che non sono in $A$. È l'[[complementary-event|evento complementare]] di S13.

Nella @fig:eql-dice, $A \cap B = \{(4, 4)\}$, il doppia quattro. L'unione $A \cup B$ ha $5 + 6 - 1 = 10$ esiti per il principio di inclusione-esclusione del Capitolo 6. Il complementare $B^c$ è l'evento «i due numeri sono diversi», con $36 - 6 = 30$ esiti.

In matematica, «o» include sempre «tutti e due». «Testa o un sei» comprende anche il caso in cui escono insieme testa e sei. Quando intendiamo «uno dei due ma non tutti e due», lo diciamo esplicitamente.

## La probabilità come rapporto tra conteggi

S13 ha definito la probabilità di un evento quando tutti gli esiti sono [[equally-likely-outcomes|equiprobabili]]: il numero di esiti nell'evento diviso per il numero di tutti gli esiti. Con il linguaggio di questa sezione, è un rapporto tra i numeri di elementi di due insiemi.

::: definition def:eql-probability (Probabilità con esiti equiprobabili) {lean="none: the uniform probability on a finite sample space, the counting measure divided by the size of the space"}
Sia $\Omega$ uno spazio campionario i cui esiti sono equiprobabili. La probabilità di un evento $A$ è
$$ P(A) = \frac{|A|}{|\Omega|}. $$
:::

Per i dadi, $P(A) = \frac{5}{36}$, $P(B) = \frac{6}{36} = \frac{1}{6}$ e $P(A \cap B) = \frac{1}{36}$.

::: theorem thm:eql-range (L'intervallo di una probabilità)
Sia $\Omega$ uno spazio campionario con esiti equiprobabili e sia $A$ un evento. Allora $0 \le P(A) \le 1$. Inoltre $P(\varnothing) = 0$ e $P(\Omega) = 1$.
:::

::: proof
L'evento $A$ è un sottoinsieme di $\Omega$, quindi $0 \le |A| \le |\Omega|$. Dividiamo per $|\Omega|$, che è positivo: $0 \le P(A) \le 1$. Inoltre $|\varnothing| = 0$ dà $P(\varnothing) = 0$, e $P(\Omega) = \frac{|\Omega|}{|\Omega|} = 1$.
:::

::: example ex:eql-letters (Una carta da una parola)
Le 11 lettere della parola inglese PROBABILITY sono scritte su 11 carte e si estrae una carta a caso. Sia $V$ l'evento «una vocale» e $B$ l'evento «la lettera B».

Lo spazio campionario è l'insieme delle 11 carte, non l'insieme delle 9 lettere diverse, perché le carte sono equiprobabili mentre le lettere no. Le vocali sono O, A, I, I, quindi $|V| = 4$ e $P(V) = \frac{4}{11}$. La lettera B è su 2 carte, quindi $P(B) = \frac{2}{11}$. I due eventi non hanno alcuna carta in comune, quindi $V \cap B = \varnothing$ e $P(V \cap B) = 0$.
:::

::: pitfall pit:eql-letters (Le lettere diverse non sono gli esiti)
Leo scrive: «PROBABILITY ha 9 lettere diverse, P, R, O, B, A, I, L, T e Y, e una di esse è B. Quindi $P(B) = \frac{1}{9}$.» Le 9 lettere non sono equiprobabili, perché B e I sono su due carte ciascuna. Prima rendi equiprobabili gli esiti: dai alle due carte con B i nomi $\mathrm{B}_1$ e $\mathrm{B}_2$, come con le gettoni di S13.
:::

::: check chk:eql-space
1. Si lancia una moneta tre volte. Scrivi lo spazio campionario come insieme di stringhe del tipo TCC. Quanti esiti ha?
2. Nell'esperimento della domanda 1, scrivi l'evento «esattamente due teste» come insieme e calcolane la probabilità.
3. Si lanciano due dadi. Sia $A$ l'evento «la somma è 7» e $B$ l'evento «il dado rosso mostra 1». Elenca $A \cap B$ e calcola $|A \cup B|$.
4. Per due dadi, scrivi a parole l'evento «non un doppio» usando «e» e calcolane la probabilità.
:::
