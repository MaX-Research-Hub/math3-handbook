---
title: Frequenza relativa
source: content/S13-data-and-chance/08-experiments/01-frq-relative.md
source_hash: "7421555e"
translator: agent
reviewed_by: ""
---

Leo lancia un dado 60 volte. Ogni lancio è una ripetizione dello stesso esperimento, e Leo segna i risultati con un conteggio a trattini. Vuole confrontare il suo conteggio con le probabilità del Capitolo 7.

## Prove e frequenza relativa

::: definition def:frq-relative (Prova e frequenza relativa) {lean="none: the school name for a repeat of an experiment, and the share of the repeats in which an event happens"}
Ogni ripetizione di un esperimento è una **prova**. Supponiamo che un evento A si verifichi $f$ volte in $n$ prove. Allora la **frequenza relativa** di A è
$$\frac{f}{n} = \frac{\text{il numero di prove in cui A si verifica}}{\text{il numero di tutte le prove}}.$$
:::

Il numero $f$ è la frequenza di A, come nel Capitolo 1. La frequenza relativa la confronta con il numero di prove. Come una probabilità, la possiamo scrivere come frazione, decimale o percentuale.

La @fig:frq-die60 mostra le frequenze dei 60 lanci di Leo.

::: figure fig:frq-die60 {fig=s13-frq-die60 width=0.85}
I 60 lanci di un dado di Leo. Le facce da 1 a 6 sono uscite 8, 11, 9, 12, 7 e 13 volte. La linea tratteggiata a 10 è un sesto di 60.
:::

::: example ex:frq-die (I 60 lanci di Leo)
La faccia 6 è uscita 13 volte su 60 prove, quindi la sua frequenza relativa è $\tfrac{13}{60} \approx 0.22$. La sua probabilità è $\tfrac{1}{6} \approx 0.17$. Un numero pari è uscito $11 + 12 + 13 = 36$ volte, quindi la sua frequenza relativa è $\tfrac{36}{60} = 0.6$, mentre la sua probabilità è 0.5. Le frequenze relative sono vicine alle probabilità, ma non sono uguali.
:::

Una probabilità è un numero che troviamo prima dell'esperimento, dagli esiti. Una frequenza relativa è un numero che troviamo dopo le prove, dai dati. Altri 60 lanci danno altre frequenze relative, ma le probabilità restano le stesse.

## Le frequenze relative si comportano come le probabilità

::: proposition prop:frq-rf (Regole delle frequenze relative)
Considera $n$ prove di un esperimento.

1. La frequenza relativa di ogni evento è compresa tra 0 e 1.
2. La frequenza relativa di «non A» è 1 meno la frequenza relativa di A.
3. Quando ogni prova dà esattamente uno degli esiti, le frequenze relative di tutti gli esiti hanno somma 1.
:::

::: proof
1. Supponiamo che A si sia verificato in $f$ prove su $n$. Allora $f$ è un numero intero con $0 \leq f \leq n$. Dividiamo per il numero positivo $n$: $0 \leq \tfrac{f}{n} \leq 1$.

2. In ogni prova, A si verifica oppure si verifica «non A», e mai entrambi. Quindi «non A» si verifica in $n - f$ prove, e la sua frequenza relativa è $\tfrac{n - f}{n} = 1 - \tfrac{f}{n}$.

3. Supponiamo che gli esiti si siano verificati $f_1, f_2, \ldots, f_k$ volte. Ogni prova è contata una volta sola, nella frequenza del suo esito, quindi $f_1 + f_2 + \ldots + f_k = n$. Dividiamo per $n$: le frequenze relative hanno somma $\tfrac{n}{n} = 1$.
:::

La dimostrazione è come quelle della @sec:prb-scale e della @sec:prb-not del Capitolo 7, con le prove al posto degli esiti. Quindi possiamo controllare una tabella di frequenze relative con le stesse regole che valgono per una tabella di probabilità.

::: example ex:frq-one-toss (Un controesempio: un lancio)
Mai lancia una moneta una volta e ottiene testa. La frequenza relativa di testa è $\tfrac{1}{1} = 1$. Questo non rende testa un evento certo. Una sola prova dà una frequenza relativa di 0 o di 1, e non dice quasi nulla sulla probabilità. Una frequenza relativa dice di più quando il numero di prove è grande.
:::

::: example ex:frq-spinner (Una ruota con quattro colori)
Mai fa girare una ruota 40 volte. Ottiene rosso 15 volte, blu 11 volte, bianco 9 volte e nero 5 volte. Trova la frequenza relativa di ogni colore e di «non rosso».

Passo 1. Trova il numero di prove: $15 + 11 + 9 + 5 = 40$.

Passo 2. Dividi ogni frequenza per 40: rosso $\tfrac{15}{40} = 0.375$, blu $\tfrac{11}{40} = 0.275$, bianco $\tfrac{9}{40} = 0.225$ e nero $\tfrac{5}{40} = 0.125$.

Passo 3. Controlla con la @prop:frq-rf: $0.375 + 0.275 + 0.225 + 0.125 = 1$.

Passo 4. La frequenza relativa di «non rosso» è $1 - 0.375 = 0.625$. Controllo: $11 + 9 + 5 = 25$ e $\tfrac{25}{40} = 0.625$.
:::

::: pitfall pit:frq-wrong-total (Dividi per le prove, non per gli esiti)
Leo ha ottenuto la faccia 6 tredici volte. Scrive la frequenza relativa come $\tfrac{13}{6}$, perché un dado ha 6 facce. Questo è più grande di 1, quindi per la @prop:frq-rf non può essere una frequenza relativa. Il denominatore è il numero di prove, 60, non il numero di esiti.
:::

::: check chk:frq-relative
1. Una moneta viene lanciata 50 volte e dà 28 teste. Trova la frequenza relativa di testa e di croce.
2. In 80 giri, una ruota ha dato rosso 34 volte. Trova la frequenza relativa di rosso come decimale e come percentuale.
3. Usa la @fig:frq-die60. Trova la frequenza relativa di «un numero minore di 3».
4. Mai scrive le frequenze relative 0.4, 0.35 e 0.3 per i tre colori di una ruota. Spiega perché ha commesso un errore.
:::
