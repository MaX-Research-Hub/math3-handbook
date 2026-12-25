---
title: Quando la frequenza si stabilizza?
source: content/S13-data-and-chance/08-experiments/02-frq-settle.md
source_hash: "400b246c"
translator: agent
reviewed_by: ""
---

Mai e Leo lanciano ciascuno una moneta 200 volte. Dopo ogni lancio calcolano la frequenza relativa di testa fino a quel momento. Le due liste di frequenze relative si assomigliano? E che cosa succede quando il numero di lanci aumenta?

## Il grafico della frequenza relativa

::: definition def:frq-graph (Grafico della frequenza relativa) {lean="none: the school name for the plot of the running share of an event against the number of trials"}
Ripeti un esperimento e dopo ogni prova calcola la frequenza relativa di un evento A su tutte le prove fatte fino a quel momento. I punti (numero di prove, frequenza relativa) formano il **grafico della frequenza relativa** di A.
:::

La @fig:frq-settle mostra i grafici della frequenza relativa di testa per Mai e per Leo.

::: figure fig:frq-settle {fig=s13-frq-settle width=0.95}
La frequenza relativa di testa dopo ogni lancio, per i 200 lanci di Mai (linea continua) e per i 200 lanci di Leo (linea tratteggiata). La linea tratteggiata orizzontale è a $\tfrac{1}{2}$.
:::

::: example ex:frq-table (Due serie di 200 lanci)
Ecco il numero di teste e le frequenze relative in cinque momenti delle due serie.

| Lanci | Mai, teste | Mai, frequenza relativa | Leo, teste | Leo, frequenza relativa |
|---:|---:|---:|---:|---:|
| 10 | 7 | 0.7 | 3 | 0.3 |
| 20 | 12 | 0.6 | 8 | 0.4 |
| 50 | 24 | 0.48 | 21 | 0.42 |
| 100 | 54 | 0.54 | 41 | 0.41 |
| 200 | 102 | 0.51 | 98 | 0.49 |

Dopo 10 lanci le due frequenze relative sono molto distanti, 0.7 e 0.3. Dopo 200 lanci entrambe sono vicine a $\tfrac{1}{2}$, la probabilità di una testa.
:::

All'inizio i grafici saltano su e giù, e poi diventano molto più calmi. La prossima proposizione spiega perché.

::: proposition prop:frq-jump (Ogni nuova prova sposta meno la frequenza relativa)
Supponiamo che A sia accaduto $f$ volte nelle prime $n$ prove. Allora la prova $n + 1$ cambia la frequenza relativa di A al massimo di $\tfrac{1}{n + 1}$.
:::

::: proof
Prima della prova, la frequenza relativa è $\tfrac{f}{n}$. Supponiamo che A accada nella prova $n + 1$. Allora la nuova frequenza relativa è $\tfrac{f + 1}{n + 1}$, e con denominatore comune $n \times (n + 1)$ la variazione è
$$\frac{f + 1}{n + 1} - \frac{f}{n} = \frac{n \times (f + 1) - (n + 1) \times f}{n \times (n + 1)} = \frac{n - f}{n \times (n + 1)}.$$
Poiché $0 \leq n - f \leq n$, questa variazione va da 0 a $\tfrac{n}{n \times (n + 1)} = \tfrac{1}{n + 1}$.

Supponiamo che A non accada nella prova $n + 1$. Allora la nuova frequenza relativa è $\tfrac{f}{n + 1}$, e la variazione è $\tfrac{f}{n + 1} - \tfrac{f}{n} = \tfrac{n \times f - (n + 1) \times f}{n \times (n + 1)} = -\tfrac{f}{n \times (n + 1)}$. Poiché $0 \leq f \leq n$, questa variazione va da $-\tfrac{1}{n + 1}$ a 0. In entrambi i casi la variazione è al massimo $\tfrac{1}{n + 1}$ in valore assoluto.
:::

Quindi l'11° lancio sposta la frequenza relativa al massimo di $\tfrac{1}{11}$, circa 0.09, ma il 101° lancio la sposta al massimo di $\tfrac{1}{101}$, circa 0.01. La proposizione non dice dove finisce il grafico. L'esperienza con monete, dadi e puntine mostra un secondo fatto: al crescere del numero di prove, la frequenza relativa tende ad avvicinarsi alla probabilità. Questo fatto si chiama legge dei grandi numeri. Jakob Bernoulli ne dimostrò una forma, e un volume successivo la dimostra.

::: example ex:frq-swamp (La moneta non deve recuperare)
Dopo 100 lanci Leo aveva 41 teste, 9 in meno della metà. Supponiamo che i 100 lanci successivi diano esattamente 50 teste. Calcola la frequenza relativa dopo 200 lanci, e dopo altri 1000 lanci con 500 teste.

Passo 1. Dopo 200 lanci: $41 + 50 = 91$ teste, quindi $\tfrac{91}{200} = 0.455$.

Passo 2. Dopo 1200 lanci: $91 + 500 = 591$ teste, quindi $\tfrac{591}{1200} \approx 0.49$.

Passo 3. Confronta con 0.41. I nuovi lanci non hanno recuperato le 9 teste mancanti. Ma le 9 teste mancanti pesano su un numero sempre maggiore di lanci, quindi la frequenza relativa si avvicina a $\tfrac{1}{2}$.
:::

::: example ex:frq-not-exact (Un controesempio: stabilizzarsi non significa raggiungere la probabilità)
La frequenza relativa di Mai dopo 200 lanci è 0.51, non 0.5. Ha avuto 102 teste e 98 croci. La frequenza relativa si avvicina alla probabilità, ma di solito non la tocca esattamente, e il numero di teste di solito differisce dalla metà dei lanci. Nelle Note trovi una serie di 10 000 lanci con 134 teste in più delle croci.
:::

::: pitfall pit:frq-owed (La moneta ci deve delle teste)
Leo ha ottenuto cinque croci di fila. «Ora una testa è più probabile», dice, «perché la frequenza relativa deve tornare a $\tfrac{1}{2}$.» È sbagliato. La moneta non ricorda i lanci precedenti, e il lancio successivo ha probabilità $\tfrac{1}{2}$ di dare testa, come sempre. La frequenza relativa torna come nell'@ex:frq-swamp: i lanci nuovi fanno pesare meno quelli vecchi. Il Capitolo 10 torna su questo errore.
:::

::: check chk:frq-settle
1. Usa la tabella dell'@ex:frq-table. Quale delle due serie era più vicina a $\tfrac{1}{2}$ dopo 50 lanci?
2. Dopo 24 prove, A è accaduto 9 volte. Quali sono le due frequenze relative possibili dopo la prova 25? Di quanto differiscono da $\tfrac{9}{24}$?
3. Dopo 1000 prove, un'altra prova può cambiare la frequenza relativa da 0.3 a 0.35? Usa la @prop:frq-jump.
4. Negli ultimi 12 lanci di un dado non è mai uscito il 6. Al prossimo lancio la probabilità di un 6 è maggiore di $\tfrac{1}{6}$?
:::
