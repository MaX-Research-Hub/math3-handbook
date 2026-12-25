---
title: La probabilità come rapporto
source: content/S13-data-and-chance/07-how-likely/02-prb-ratio.md
source_hash: "b99ad2e0"
translator: agent
reviewed_by: ""
---

Il sacchetto di Mai contiene 6 gettoni, e 3 sono rossi. In S8 hai detto che la probabilità di pescare un rosso è «3 su 6». I gettoni rossi sono la metà di tutti i gettoni, quindi su molte estrazioni il rosso dovrebbe uscire circa la metà delle volte. Ora diamo un nome e un simbolo a questo numero.

## La probabilità di un evento

Un evento è qualcosa che può accadere in un esperimento, come «rosso» per il sacchetto di Mai o «un numero pari» per un dado. Ogni evento si verifica in alcuni esiti e non negli altri. L'evento «un numero pari» si verifica negli esiti 2, 4 e 6. Diciamo che questi esiti appartengono all'evento.

::: definition def:prb-probability (Probabilità) {lean="none: the school definition of the probability of an event as a ratio of counts of equally likely outcomes, the uniform measure on a finite set"}
Prendi un esperimento con esiti equiprobabili e un evento A. La **probabilità** di A è il numero di esiti in A diviso per il numero di tutti gli esiti. La indichiamo con $P(A)$:
$$P(A) = \frac{\text{numero di esiti in } A}{\text{numero di tutti gli esiti}}.$$
:::

La lettera $P$ sta per «probabilità». Leggiamo $P(A)$ come «la probabilità di A». Al posto di una lettera possiamo scrivere l'evento a parole, come in $P(\text{rosso})$ o $P(\text{un numero pari})$.

La probabilità è un [[part-to-whole-ratio|rapporto tra parte e intero]] di S9: la parte sono gli esiti dell'evento, e il totale sono tutti gli esiti. Come ogni rapporto, si può scrivere come frazione, decimale o [[percent|percentuale]].

::: example ex:prb-bag (Il sacchetto di Mai)
Il sacchetto ha 6 gettoni equiprobabili: 3 rossi, 2 blu e 1 verde. Quindi
$$P(\text{rosso}) = \frac{3}{6} = \frac{1}{2} = 0.5 = 50\%,$$
e $P(\text{blu}) = \tfrac{2}{6} = \tfrac{1}{3}$ e $P(\text{verde}) = \tfrac{1}{6}$. Questi sono i tre punti della @fig:prb-opening.
:::

Per una ruota usiamo le parti uguali della @sec:prb-outcomes. La ruota della @fig:prb-spinners ha quattro parti uguali e il rosso ne occupa due. Quindi $P(\text{rosso}) = \tfrac{2}{4} = \tfrac{1}{2}$, che è la frazione di cerchio occupata dal rosso.

## Esiti più fini danno la stessa probabilità

Potremmo anche dividere la ruota in 8 parti uguali. Allora il rosso occupa 4 di queste parti e $P(\text{rosso}) = \tfrac{4}{8}$, che è di nuovo $\tfrac{1}{2}$. Non è un caso. La prossima proposizione mostra che la probabilità non dipende da quanto sono piccoli gli esiti, purché siano equiprobabili.

::: proposition prop:prb-finer (Dividere gli esiti in parti uguali)
Prendi un esperimento con $n$ esiti equiprobabili, e un evento A che ne contiene $a$. Dividi ogni esito in $k$ esiti più piccoli, in modo che tutti i $k \times n$ esiti più piccoli siano equiprobabili. Allora A contiene $k \times a$ degli esiti più piccoli, e la sua probabilità è la stessa:
$$\frac{k \times a}{k \times n} = \frac{a}{n}.$$
:::

::: proof
Ognuno degli $a$ esiti in A diventa $k$ esiti più piccoli, quindi A contiene $k \times a$ esiti più piccoli. Ci sono in tutto $k \times n$ esiti più piccoli. La frazione $\dfrac{k \times a}{k \times n}$ ha il fattore comune $k$ sia al numeratore sia al denominatore, quindi è uguale a $\dfrac{a}{n}$. Questi sono [[equivalent-ratios|rapporti equivalenti]] della Sezione 9.
:::

La stessa proposizione vale per il sacchetto di Mai. Se Mai aggiunge una copia di ogni gettone, il sacchetto ha 6 gettoni rossi, 4 blu e 2 verdi. La probabilità di ogni colore resta la stessa.

::: example ex:prb-letters (Una lettera di STATISTICA)
Le dieci lettere della parola STATISTICS sono scritte su dieci carte uguali e Leo pesca una carta senza guardare. Trova $P(\text{T})$ e $P(\text{una vocale})$.

Passo 1. Gli esiti sono le 10 carte, e sono equiprobabili.

Passo 2. Conta le carte in ogni evento. Le lettere sono S, T, A, T, I, S, T, I, C, S. La lettera T è su 3 carte. Le vocali sono A, I e I, su 3 carte.

Passo 3. Dividi per il numero totale di carte: $P(\text{T}) = \tfrac{3}{10} = 0.3 = 30\%$ e $P(\text{una vocale}) = \tfrac{3}{10} = 30\%$.

Passo 4. Controlla: S è su 3 carte, T su 3, A su 1, I su 2 e C su 1, e $3 + 3 + 1 + 2 + 1 = 10$.
:::

::: example ex:prb-rain (Un controesempio: piove o non piove)
Leo dice: «Domani piove o non piove. Quindi ci sono due esiti, e $P(\text{pioggia}) = \tfrac{1}{2}$.» La definizione qui non si applica. «Piove» e «non piove» non sono equiprobabili: in un mese secco la pioggia è rara, in un mese piovoso è frequente. La probabilità di pioggia si ricava dai dati di molti giorni, come nel Capitolo 8, non dal conteggio di due esiti.
:::

::: pitfall pit:prb-part-part (Parte su parte invece di parte su totale)
In un sacchetto ci sono 2 gettoni rossi e 3 gettoni blu. Leo scrive $P(\text{rosso}) = \tfrac{2}{3}$. Ha diviso i gettoni rossi per quelli blu, un rapporto tra due parti. La probabilità confronta la parte con il totale: $P(\text{rosso}) = \tfrac{2}{2 + 3} = \tfrac{2}{5}$. Dividi sempre per il numero di tutti gli esiti.
:::

::: check chk:prb-ratio
1. Si lancia un dado. Calcola $P(\text{un numero maggiore di 4})$ come frazione e come percentuale.
2. In un sacchetto ci sono 4 gettoni rossi, 5 bianchi e 1 nero. Calcola $P(\text{bianco})$ e $P(\text{nero})$.
3. Una ruota ha 8 parti uguali: 3 gialle, 4 blu e 1 rossa. Calcola $P(\text{blu})$ come decimale.
4. In una classe ci sono 12 ragazze e 18 ragazzi. Si sceglie un alunno a caso. Leo dice che $P(\text{ragazza}) = \tfrac{12}{18}$. Trova il suo errore e la probabilità corretta.
:::
