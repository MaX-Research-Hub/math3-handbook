---
title: La moneta non ha memoria
source: content/S13-data-and-chance/10-fair-games/04-fair-memory.md
source_hash: "e5c2de66"
translator: agent
reviewed_by: ""
---

Leo lancia una moneta cinque volte e ottiene cinque teste. Scommette su croce al lancio successivo, perché pensa che ormai debba uscire croce. Nella @sec:frq-settle abbiamo visto dagli esperimenti che questo ragionamento è sbagliato. Ora possiamo dimostrarlo con la regola del prodotto.

## Il lancio successivo

::: proposition prop:fair-memory (Il lancio successivo)
Lancia una moneta equilibrata $n + 1$ volte e sia L una lista qualsiasi di $n$ risultati. Allora gli esiti «L, poi una testa» e «L, poi una croce» hanno ciascuno probabilità $\tfrac{1}{2^{n + 1}}$.
:::

::: proof
Per la regola del prodotto, $n + 1$ lanci hanno $2 \times 2 \times \ldots \times 2 = 2^{n + 1}$ esiti equiprobabili. Ogni lista di $n + 1$ risultati è esattamente uno di questi esiti. Quindi «L, poi una testa» e «L, poi una croce» hanno ciascuno probabilità $\tfrac{1}{2^{n + 1}}$.
:::

Per Leo, $n = 5$ e L è TTTTT. Gli esiti TTTTTT e TTTTTC hanno entrambi probabilità $\tfrac{1}{64}$. Pensa a molti gruppi di sei lanci. Alla lunga, tra quelli che iniziano con cinque teste, il sesto lancio dà testa circa tante volte quante dà croce. La moneta non ricorda le cinque teste. Ogni lancio dà una testa con probabilità $\tfrac{1}{2}$, qualunque cosa sia uscita prima. Quindi la scommessa di Leo su croce vale quanto una scommessa su testa, e non di più. Lo stesso vale per dadi e ruote.

::: example ex:fair-lists (Un esempio: due liste di sei)
Mai pensa che TCCTCT sia più probabile di TTTTTT, perché sembra mescolata. Ma ogni lista è uno dei 64 esiti equiprobabili, quindi ciascuna ha probabilità $\tfrac{1}{64}$. «Una lista mescolata qualsiasi» è più probabile di sei teste, ma solo perché le liste mescolate sono molte e quella di sei teste è una sola.
:::

::: example ex:fair-bag-memory (Un controesempio: un sacchetto ricorda)
Un sacchetto contiene 2 gettoni rossi e 2 gettoni blu. Mai prende i gettoni senza reinserimento. Dopo due gettoni rossi, il gettone successivo è blu con certezza. Qui i risultati precedenti cambiano la probabilità dell'estrazione successiva, perché cambiano quello che c'è nel sacchetto. Una moneta resta la stessa dopo ogni lancio.
:::

## Serie di risultati uguali

::: definition def:fair-streak (Serie) {lean="none: the school name for a maximal block of equal consecutive terms in a finite sequence"}
In una lista di risultati, una **serie** è un blocco di risultati uguali uno accanto all'altro, con ai due lati un risultato diverso oppure la fine della lista. La lunghezza della serie è il numero di risultati che la compongono.
:::

La lista TTCTTTC ha le serie TT, C, TTT e C, con lunghezze 2, 1, 3 e 1. Un cambiamento è un punto in cui un risultato è diverso dal risultato precedente. Questa lista ha 3 cambiamenti e $3 + 1 = 4$ serie.

::: proposition prop:fair-change (La probabilità di un cambiamento)
Nei lanci di una moneta equilibrata, due lanci vicini sono diversi con probabilità $\tfrac{1}{2}$.
:::

::: proof
I due lanci hanno 4 esiti equiprobabili: TT, TC, CT e CC. I lanci sono diversi in TC e CT, quindi la probabilità è $\tfrac{2}{4} = \tfrac{1}{2}$.
:::

Una lista di 40 lanci ha 39 coppie di lanci vicini. Per la @prop:fair-change, in una lista vera circa la metà sono cambiamenti, cioè circa 20. Le persone che inventano una lista di lanci tendono a cambiare il risultato troppo spesso e a evitare le serie lunghe. La @fig:fair-streaks mostra una lista vera e una inventata.

::: figure fig:fair-streaks {fig=s13-fair-streaks width=0.95}
Un quadrato colorato è una testa e un quadrato bianco è una croce. (a) I 40 lanci veri di Mai. (b) I 40 risultati di Leo, inventati senza una moneta. Le parentesi graffe indicano la serie più lunga di ogni lista.
:::

::: example ex:fair-fake (Quale lista è inventata?)
Entrambe le liste della @fig:fair-streaks hanno 21 teste e 19 croci. Quale lista è inventata?

Passo 1. Conta i cambiamenti. La lista di Mai ha 20 cambiamenti e la lista di Leo ne ha 30.

Passo 2. Confronta con la @prop:fair-change. Una lista vera di 40 lanci ha circa $39 \div 2 = 19.5$ cambiamenti. La lista di Mai è vicina a questo valore, mentre quella di Leo è molto più alta.

Passo 3. Trova le serie più lunghe. La lista di Mai ha una serie di 6 croci, mentre la lista di Leo non ha nessuna serie più lunga di 2. Circa 3 liste vere di 40 lanci su 4 hanno almeno una serie lunga 5 o più. Quindi la lista di Leo è quella inventata.
:::

::: pitfall pit:fair-streak-unfair (Una serie lunga non prova che la moneta è truccata)
Dopo una serie di cinque teste, Mai pensa che la moneta sia truccata. Ma cinque lanci fissati sono tutti uguali con probabilità $\tfrac{2}{32} = \tfrac{1}{16}$, e una lista di 40 lanci ha 36 punti in cui un tale blocco può iniziare. Le serie lunghe sono frequenti anche con una moneta equilibrata. Per verificare una moneta, usa la frequenza relativa di molti lanci.
:::

::: check chk:fair-memory
1. In tre lanci di un dado esce sempre 6. Calcola la probabilità che il lancio successivo sia un 6.
2. Una moneta viene lanciata quattro volte. Che cosa è più probabile, TTTT o TCTC?
3. Scrivi le serie della lista CCTCCCTT. Quanti cambiamenti ha?
4. Una moneta viene lanciata 21 volte. Quanti cambiamenti ti aspetti circa?
:::
