---
title: Popolazioni e campioni
source: content/S13-data-and-chance/06-samples/01-smp-population.md
source_hash: "b9e695d6"
translator: agent
reviewed_by: ""
---

Ogni domanda statistica riguarda un gruppo. La domanda della preside riguarda tutti i 600 alunni, ma Mai ne intervista solo 40. Ci serve un nome per ciascuno dei due gruppi.

## Il gruppo intero e una sua parte

::: definition def:smp-population (Popolazione e campione) {lean="none: the school words for the whole group that a statistical question is about and for the part of it whose data are collected"}
La **popolazione** di una domanda statistica è il gruppo intero di persone o cose a cui la domanda si riferisce. Un **campione** è una parte della popolazione di cui raccogliamo i dati. Un'indagine su tutti i membri della popolazione è un censimento.
:::

Per la domanda della preside, la popolazione è formata dai 600 alunni della scuola, e il campione è formato dai 40 alunni intervistati da Mai. I dati sono i minuti di lettura dei 40 alunni.

Perché non chiedere a tutti? Un censimento di una popolazione numerosa richiede molto tempo e molto denaro. A volte un censimento non è nemmeno possibile. Per scoprire quanto dura una batteria, una fabbrica deve scaricarla. Se provasse tutte le batterie, non ne avrebbe più nessuna da vendere. Quindi la fabbrica prova un campione di batterie.

::: example ex:smp-name (Riconoscere la popolazione e il campione)
1. Una città vuole sapere quante famiglie possiedono un cane. Lo chiede a 200 delle sue 8000 famiglie. La popolazione è formata dalle 8000 famiglie, e il campione è formato dalle 200 famiglie intervistate.
2. Kim vuole sapere la massa media delle mele dell'albero di suo nonno. Pesa 15 mele. La popolazione è formata da tutte le mele dell'albero, e il campione è formato dalle 15 mele.
3. Una fabbrica produce 3000 penne al giorno e ne prova 30. La popolazione è formata dalle 3000 penne del giorno, e il campione è formato dalle 30 penne provate.
:::

::: example ex:smp-not-sample (Un controesempio: un gruppo fuori dalla popolazione)
Il cugino di Mai va in un'altra scuola, e Mai chiede a 40 alunni di quella scuola quanto leggono. Questi 40 alunni non sono un campione per la domanda della preside. Non fanno parte della popolazione, cioè gli alunni della scuola di Mai. Le loro risposte possono essere interessanti, ma descrivono un gruppo diverso.
:::

## Dal campione alla popolazione

Mai chiede ai suoi 40 alunni anche come vengono a scuola, e 6 di loro vengono in bicicletta. Questa è la frazione $\tfrac{6}{40}$ del campione. Se il campione è simile alla popolazione, circa la stessa frazione dei 600 alunni viene in bicicletta. Chiamiamo questo numero una stima.

::: example ex:smp-estimate (Stimare un numero)
Nel campione di Mai di 40 alunni, 6 vengono in bicicletta. Stima il numero di alunni della scuola che vengono in bicicletta.

Passo 1. La frazione del campione è $\dfrac{6}{40} = \dfrac{3}{20}$.

Passo 2. Prendi la stessa frazione della popolazione: $\dfrac{3}{20} \times 600 = 90$.

Passo 3. Scrivi la risposta come una stima: circa 90 dei 600 alunni vengono in bicicletta.
:::

Quanto può essere sicura Mai del numero 90? Senza sapere come sono stati scelti i 40 alunni, può essere sicura di ben poco.

::: proposition prop:smp-sure (Che cosa ci dice con certezza un campione)
Una popolazione ha $N$ membri, e un campione di $n$ di essi ha $a$ membri con una data proprietà. Allora il numero di membri della popolazione con quella proprietà è almeno $a$ e al massimo $N - n + a$.
:::

::: proof
Gli $a$ membri del campione con la proprietà sono membri della popolazione, quindi la popolazione ne ha almeno $a$. Gli $n - a$ membri del campione senza la proprietà sono anch'essi membri della popolazione. Quindi almeno $n - a$ membri della popolazione non hanno la proprietà. Gli altri, al massimo $N - (n - a) = N - n + a$ membri, possono averla.
:::

Per il campione di Mai, il numero di ciclisti nella scuola è almeno 6 e al massimo $600 - 40 + 6 = 566$. Questi limiti sono sicuri, ma non dicono quasi nulla. La stima 90 è molto più utile, ma non è sicura. Dipende solo dal modo in cui è stato scelto il campione. Le due sezioni successive riguardano proprio questa scelta.

::: pitfall pit:smp-exact (Una stima non è un conteggio esatto)
Ben dichiara: «Esattamente 90 alunni della nostra scuola vengono in bicicletta.» Il numero 90 viene da un campione, quindi è una stima. Un altro campione di 40 potrebbe dare 5 o 8 ciclisti, con una stima di 75 o 120. Scrivi «circa 90» e ricorda che il numero esatto può essere diverso.
:::

::: check chk:smp-population
1. Una fabbrica produce 5000 lampadine al giorno e ne prova 50. Indica la popolazione e il campione.
2. Perché la fabbrica non prova tutte le lampadine finché si bruciano?
3. In un campione di 50 alunni di una scuola di 800, 12 portano gli occhiali. Stima il numero di alunni della scuola che portano gli occhiali.
4. Per la domanda 3, che cosa dice la @prop:smp-sure?
:::
