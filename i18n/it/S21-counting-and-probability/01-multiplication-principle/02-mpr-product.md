---
title: "Il principio di moltiplicazione"
source: content/S21-counting-and-probability/01-multiplication-principle/02-mpr-product.md
source_hash: "2dd1bace"
translator: agent
reviewed_by: ""
---

Nell'@ex:mpr-outfits la tabella aveva 4 righe di 3 abbinamenti, e $4 \cdot 3 = 12$. Al bar, l'albero aveva 2 rami, poi 3 rami dopo ciascuno, poi 2 dopo ciascuno, e $2 \cdot 3 \cdot 2 = 12$. Ogni volta il conteggio è un prodotto. In questa sezione dimostriamo che ciò accade sempre quando ogni scelta ha lo stesso numero di opzioni, indipendentemente dalle scelte precedenti.

## Due scelte

La @fig:mpr-grid mostra il motivo per due scelte. Disponiamo gli esiti in un rettangolo di punti. La prima scelta determina la riga, e la seconda scelta determina la posizione nella riga.

::: figure fig:mpr-grid {fig=s21-mpr-grid width=0.8}
I 12 abbinamenti dell'@ex:mpr-outfits come rettangolo di punti. Ogni riga è una camicia, e ogni riga ha un punto per ogni paio di pantaloni. Ci sono 4 righe di 3 punti.
:::

::: theorem thm:mpr-product (Il principio di moltiplicazione)
Un compito si svolge in due passi. Il primo passo può essere eseguito in $m$ modi. Per ogni modo di eseguire il primo passo, il secondo passo può essere eseguito in $n$ modi. Allora l'intero compito può essere eseguito in $m \cdot n$ modi.
:::

::: proof
Dividiamo i modi di svolgere il compito in gruppi, secondo il primo passo. Ci sono $m$ gruppi, uno per ogni modo di eseguire il primo passo. In ogni gruppo il primo passo è fisso, e il secondo passo può essere eseguito in $n$ modi, quindi ogni gruppo ha $n$ elementi. Due gruppi diversi non hanno elementi in comune, perché i loro primi passi sono diversi. Quindi il totale è $n + n + \dots + n$ con $m$ termini, cioè $m \cdot n$.
:::

Questa regola è il **principio di moltiplicazione**. La sua condizione dice «per ogni modo di eseguire il primo passo». Le opzioni del secondo passo possono cambiare al variare del primo passo, come nelle carte di Maia, ma il loro numero deve restare lo stesso.

## Più di due scelte

::: corollary cor:mpr-steps (Molti passi)
Un compito si svolge in $k$ passi. Il primo passo può essere eseguito in $n_1$ modi. Per ogni modo di eseguire i passi precedenti, il passo $j$ può essere eseguito in $n_j$ modi, per $j = 2, \dots, k$. Allora l'intero compito può essere eseguito in $n_1 \cdot n_2 \cdots n_k$ modi.
:::

::: proof
Usiamo l'induzione su $k$, come in S20. Per $k = 1$ non c'è nulla da dimostrare. Supponiamo che l'enunciato sia vero per $k$ passi e consideriamo un compito di $k + 1$ passi. Trattiamo i primi $k$ passi come un unico passo. Per l'enunciato con $k$ passi, questo passo può essere eseguito in $n_1 \cdots n_k$ modi. Per ciascuno di questi modi, l'ultimo passo può essere eseguito in $n_{k+1}$ modi. Per il @thm:mpr-product il compito può essere eseguito in $(n_1 \cdots n_k) \cdot n_{k+1}$ modi.
:::

::: example ex:mpr-codes (Codici su una porta)
La serratura di una porta si apre con un codice di 3 cifre, come 095 o 777. Ciascuna cifra può essere una qualsiasi delle 10 cifre da 0 a 9, quindi il codice può essere scelto in $10 \cdot 10 \cdot 10 = 1000$ modi. Questi sono i numeri da 000 a 999.

Se le tre cifre devono essere diverse, la prima cifra ha 10 opzioni, la seconda 9 opzioni e la terza 8 opzioni. Per ogni scelta delle cifre precedenti il numero di opzioni è lo stesso, anche se le opzioni stesse cambiano. Quindi ci sono $10 \cdot 9 \cdot 8 = 720$ codici.
:::

::: example ex:mpr-three-digit (Numeri con tre cifre diverse)
Quanti numeri interi da 100 a 999 hanno tre cifre diverse?

La prima cifra non può essere 0, quindi ha 9 opzioni. La seconda cifra può essere 0 ma deve essere diversa dalla prima: 9 opzioni. La terza cifra deve essere diversa da entrambe: 8 opzioni. Quindi ci sono $9 \cdot 9 \cdot 8 = 648$ numeri di questo tipo.
:::

Comincia dal passo con la condizione più vincolante. Nell'@ex:mpr-three-digit la prima cifra non può essere 0. Se partissi dall'ultima cifra, il numero di opzioni per la prima dipenderebbe dal fatto che l'ultima cifra sia 0 oppure no, e il principio di moltiplicazione non si applicherebbe direttamente.

::: pitfall pit:mpr-depends (Il numero di opzioni dipende da un passo precedente)
Quanti numeri compresi tra 100 e 999 con tre cifre diverse sono pari? Tom dice: «L'ultima cifra ha 5 opzioni, 0, 2, 4, 6 oppure 8. Poi la prima cifra ha 8 opzioni, non 0 e non l'ultima cifra, e la cifra centrale ha 8 opzioni. Quindi ci sono $5 \cdot 8 \cdot 8 = 320$ numeri.» Ma quando l'ultima cifra è 0, la prima cifra ha 9 opzioni, non 8. Il numero di opzioni dipende dal passo precedente, quindi il prodotto è sbagliato. La sezione successiva mostra come suddividere il conteggio in casi. Il conteggio corretto è 328.
:::

::: check chk:mpr-product
1. Un menù ha 5 antipasti, 4 piatti principali e 3 dessert. Quanti pasti di tre portate si possono comporre?
2. Quanti codici di 4 cifre ci sono? Quanti hanno quattro cifre diverse?
3. In quanti modi una classe di 25 studenti può scegliere un capitano e un vicecapitano, se devono essere due studenti diversi?
4. Spiega perché il conteggio dell'@ex:mpr-games non è un prodotto.
:::
