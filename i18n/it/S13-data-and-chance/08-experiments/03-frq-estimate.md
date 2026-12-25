---
title: Stimare una probabilità dai dati
source: content/S13-data-and-chance/08-experiments/03-frq-estimate.md
source_hash: "9ba9abd7"
translator: agent
reviewed_by: ""
---

Per un dado possiamo trovare la probabilità di ottenere un 6 prima di lanciarlo. Per la puntina di Mai non possiamo: la puntina non ha simmetria e i suoi due esiti non sono equiprobabili. La legge dei grandi numeri della @sec:frq-settle ci dà un altro modo. Lancia la puntina molte volte e usa la frequenza relativa.

## Probabilità sperimentale

::: definition def:frq-experimental (Probabilità sperimentale) {lean="none: the school name for a relative frequency of many trials used as an estimate of a probability"}
La frequenza relativa di un evento in un gran numero di prove, usata come stima della sua probabilità, è la **probabilità sperimentale** dell'evento.
:::

Dalle 100 prove della puntina di Mai nella @fig:frq-opening, la probabilità sperimentale di punta in alto è $\tfrac{62}{100} = 0.62$. È una stima, e più prove danno una stima migliore. La probabilità del Capitolo 7, che ricaviamo contando esiti equiprobabili, si chiama a volte probabilità teorica, per distinguere le due.

Tutta la classe può aiutare. Cinque gruppi lanciano ciascuno 20 volte lo stesso tipo di puntina. La @fig:frq-pins mostra le loro frequenze relative di punta in alto.

::: figure fig:frq-pins {fig=s13-frq-pins width=0.85}
Cinque gruppi hanno lanciato una puntina 20 volte ciascuno. Le frequenze relative di punta in alto sono 0.7, 0.55, 0.65, 0.45 e 0.75. La barra scura, per tutte le 100 prove insieme, è a 0.62.
:::

::: example ex:frq-pool (Riunire i cinque gruppi)
I gruppi hanno ottenuto punta in alto 14, 11, 13, 9 e 15 volte. Insieme sono $14 + 11 + 13 + 9 + 15 = 62$ volte su 100 prove, quindi la frequenza relativa riunita è $\tfrac{62}{100} = 0.62$. I risultati dei gruppi vanno da 0.45 a 0.75, e il risultato riunito sta tra loro.
:::

Il risultato riunito sta sempre tra il risultato più piccolo e il risultato più grande dei gruppi.

::: proposition prop:frq-pool (La frequenza relativa riunita sta tra quelle dei gruppi)
Diversi gruppi fanno prove dello stesso esperimento. Sia $m$ la frequenza relativa più piccola e $M$ quella più grande di un evento A tra i gruppi. Allora la frequenza relativa di A in tutte le prove insieme è compresa tra $m$ e $M$.
:::

::: proof
Supponiamo che un gruppo faccia $n$ prove, e che A si verifichi in $f$ di esse. La sua frequenza relativa $\tfrac{f}{n}$ è almeno $m$, quindi $f \geq m \times n$. Sommiamo queste disuguaglianze su tutti i gruppi. A sinistra si ottiene $F$, il numero di prove con A in tutti i gruppi. A destra si ottiene $m \times N$, dove $N$ è il numero di tutte le prove. Quindi $F \geq m \times N$, cioè $\tfrac{F}{N} \geq m$. Allo stesso modo, $f \leq M \times n$ per ogni gruppo dà $\tfrac{F}{N} \leq M$.
:::

Quindi, riunendo i risultati, non si esce mai dall'intervallo dei risultati dei gruppi. E 100 prove danno una stima migliore delle 20 di un solo gruppo.

## Prevedere una frequenza

Quando conosciamo o stimiamo la probabilità $p$ di un evento, possiamo prevedere quante volte si verifica in $n$ prove. La frequenza relativa dovrebbe essere vicina a $p$, quindi la frequenza dovrebbe essere vicina a $p \times n$.

::: example ex:frq-predict (Quante volte in 500 lanci?)
Leo lancerà lo stesso tipo di puntina 500 volte. Circa quante volte cadrà con la punta in alto?

Passo 1. Prendi la stima migliore della probabilità: il risultato riunito 0.62.

Passo 2. Moltiplica per il numero di prove: $0.62 \times 500 = 310$.

Passo 3. Di' che cosa significa: circa 310 volte. Il numero non sarà probabilmente esattamente 310, e 300 o 320 non sarebbero una sorpresa.
:::

::: example ex:frq-five-throws (Un controesempio: cinque lanci)
Mai lancia un tappo di bottiglia 5 volte, e 4 volte il tappo cade con il lato aperto in alto. Dice che la probabilità di «lato aperto in alto» è 0.8. Cinque prove sono troppo poche: per la @prop:frq-jump, ogni nuova prova può ancora spostare la frequenza relativa fino a $\tfrac{1}{6}$. Anche 20 lanci possono dare un risultato lontano 0.17 da quello riunito, come il gruppo D nella @fig:frq-pins. Una probabilità sperimentale richiede molte prove.
:::

Un esperimento può anche mettere alla prova una probabilità in cui crediamo. Un dado equilibrato dovrebbe mostrare un 6 in circa un sesto dei lanci. Se un dado mostra un 6 in 160 lanci su 600, la frequenza relativa 0.27 è lontana da 0.17 e iniziamo a dubitare che il dado sia equilibrato.

::: pitfall pit:frq-groups-differ (Gruppi diversi, risposte diverse)
Il gruppo D ha trovato 0.45 e il gruppo E ha trovato 0.75. Leo pensa che uno dei gruppi debba aver sbagliato. Non è così: le frequenze relative di 20 prove variano molto da gruppo a gruppo, come nelle serie di lanci di moneta di Mai e Leo. Riunisci i risultati per avere una stima migliore.
:::

::: check chk:frq-estimate
1. Un tappo di bottiglia cade con il lato aperto in alto 132 volte su 200 lanci. Trova la probabilità sperimentale di «lato aperto in alto».
2. Usa la risposta alla domanda 1. In 50 lanci, circa quante volte il tappo cadrà con il lato aperto in alto?
3. Tre gruppi trovano le frequenze relative 0.3, 0.42 e 0.35 per lo stesso evento. La frequenza relativa riunita può essere 0.45?
4. Per quale di questi eventi serve un esperimento per trovare la probabilità: un 6 con un dado equilibrato, una testa con una moneta piegata, o un gettone rosso da un sacchetto con 3 gettoni rossi e 5 blu?
:::
