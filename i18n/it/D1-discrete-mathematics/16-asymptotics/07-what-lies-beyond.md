---
title: Che cosa c'è oltre
source: content/D1-discrete-mathematics/16-asymptotics/07-what-lies-beyond.md
source_hash: "a484c8a1"
translator: agent
reviewed_by: ""
---

L'ordinamento per fusione effettua $O(n \log n)$ confronti. Un metodo più astuto può fare meglio? Per rispondere a una domanda così, dobbiamo parlare di tutti gli algoritmi insieme, compresi quelli che nessuno ha ancora trovato. Per l'ordinamento per confronti questo è possibile, e la risposta è no. Per molti altri problemi la domanda resta aperta.

## Alberi decisionali

Un algoritmo che ordina per confronti conosce l'input solo attraverso le risposte alle domande «è $a_i \le a_j$?». La domanda successiva può dipendere dalle risposte precedenti. Così l'algoritmo, su input di lunghezza fissa $n$, è descritto da un albero di domande.

::: definition def:asy-decision-tree (Albero decisionale)
Un **albero decisionale** per ordinare $n$ elementi è un albero binario in cui ogni vertice con figli porta una domanda «$a_i \le a_j$?», con il figlio sinistro per la risposta sì e il figlio destro per la risposta no. Ogni foglia porta una permutazione delle posizioni $0, \dots, n - 1$, cioè l'ordine che l'algoritmo restituisce.
:::

::: lean def:asy-decision-tree
:::

L'esecuzione dell'algoritmo su un input è il cammino dalla radice a una foglia scelto dalle risposte. Il numero di confronti su questo input è la lunghezza del cammino. Così il numero di confronti nel caso peggiore è l'altezza dell'albero. La @fig:decision-tree mostra l'albero dell'ordinamento per inserimento per $n = 3$.

::: figure fig:decision-tree {fig=d1-decision-tree width=1.0}
L'albero decisionale dell'ordinamento per inserimento su tre elementi $a, b, c$. Ogni vertice interno confronta due elementi; il ramo sinistro è la risposta sì. Ognuna delle 6 foglie dà un ordine dell'input. L'altezza è 3, e $\lceil \log_2 6 \rceil = 3$, quindi nessun metodo ordina tre elementi con meno confronti nel caso peggiore.
:::

::: theorem thm:comparison-lower-bound (Stima dal basso per l'ordinamento)
Ogni algoritmo che ordina $n$ numeri distinti per confronti effettua almeno $\lceil \log_2 n! \rceil$ confronti su qualche input. Gli servono quindi $\Omega(n \log n)$ confronti nel caso peggiore.
:::

::: proof
Fissa l'algoritmo e $n$, e guarda il suo albero decisionale. Prendi gli $n!$ input che sono gli ordinamenti di $1, 2, \dots, n$. Due ordinamenti diversi richiedono output diversi, poiché la permutazione che ordina uno di essi non ordina l'altro. Così terminano in foglie diverse, e l'albero ha almeno $n!$ foglie.

Un albero binario di altezza $h$ ha al massimo $2^h$ foglie. Questo vale per $h = 0$, dove l'albero è una singola foglia. Un albero di altezza $h \ge 1$ ha una radice con al massimo due sottoalberi di altezza al massimo $h - 1$, e per induzione ciascuno di essi ha al massimo $2^{h-1}$ foglie. Così $2^h \ge n!$, da cui $h \ge \log_2 n!$, e $h \ge \lceil \log_2 n! \rceil$ poiché $h$ è un intero. Per l'@eq:asy-log-factorial, $\log_2 n! \ge \frac{n}{2} \log_2 \frac{n}{2}$, che è $\Omega(n \log n)$.
:::

::: lean thm:comparison-lower-bound
:::

Così l'ordinamento per fusione è ottimo a meno di un fattore costante. Per $n$ piccolo la stima è quasi esatta. Per $n = 4$ dà $\lceil \log_2 24 \rceil = 5$, e l'ordinamento per fusione effettua al massimo 5 confronti. Per $n = 5$ dà $\lceil \log_2 120 \rceil = 7$, e l'ordinamento per fusione può effettuarne 8; un metodo più astuto di L. R. Ford e S. M. Johnson ordina cinque elementi con 7 confronti.

La stima vale anche in media, su un input in ordine scelto uniformemente a caso: la profondità media delle foglie di un albero binario con $N$ foglie è almeno $\log_2 N$ (@exr:asy-sorting-average). Così il quicksort, con i suoi $2 n \ln n \approx 1.39 \, n \log_2 n$ confronti in media, è entro un fattore di circa 1,4 dalla media migliore possibile.

::: pitfall pit:asy-lower-bound-model (Una stima dal basso vale nel suo modello)
Il teorema riguarda gli algoritmi che usano solo confronti. Un algoritmo che guarda le cifre dei numeri non è vincolato da questa stima. Per esempio, per ordinare $n$ interi nell'intervallo $0, \dots, k - 1$, conta quante volte appare ogni valore e scrivi ogni valore tante volte quante compare. Questo richiede $O(n + k)$ passi, meno di $n \log_2 n$ quando $k$ è piccolo.
:::

## Problemi facili e difficili

La maggior parte degli algoritmi di questo libro ha un tempo di esecuzione che è una potenza della dimensione dell'input: $O(n + m)$ per la visita in ampiezza, $O(n \log n)$ per l'ordinamento, $O((n + m) \log n)$ per l'algoritmo di Dijkstra. Lo stesso vale per il test che verifica se un grafo è bipartito (@thm:bipartite-odd-cycle), per il test che verifica se un grafo ha un percorso euleriano (@thm:euler-trail) e per un accoppiamento massimo di un grafo bipartito (@alg:bipartite-matching). Altri problemi sembrano resistere ad algoritmi di questo tipo. Esiste una colorazione di un grafo dato con 3 colori? Un grafo ha un ciclo hamiltoniano (@def:hamiltonian-cycle)? Per entrambi i problemi, tutti i metodi noti richiedono un tempo che cresce esponenzialmente con il numero di vertici nel caso peggiore.

La teoria della complessità rende precisa questa differenza. Un problema di decisione pone una domanda con risposta sì o no su un input di dimensione $n$.

- La classe [P]{.idx} è formata dai problemi di decisione che qualche algoritmo risolve in $O(n^k)$ passi, per un $k$ fissato.
- La classe [NP]{.idx} è formata dai problemi di decisione per cui ogni sì ha un certificato, cioè un pezzo di informazione aggiuntiva di dimensione $O(n^k)$ che permette a un algoritmo di verificare il sì in $O(n^k)$ passi.

Una colorazione con 3 colori è un certificato per «questo grafo è 3-colorabile»: per verificarla, guardi ogni arco una volta. Un ciclo hamiltoniano è un certificato per «questo grafo ha un ciclo hamiltoniano». Così entrambi i problemi stanno in NP. Ogni problema in P sta anche in NP, poiché l'algoritmo può verificare un sì senza alcun certificato.

Nel 1971 S. Cook dimostrò che alcuni problemi in NP sono i più difficili [@cook1971]: se uno di essi sta in P, allora ogni problema in NP ci sta. Questi problemi si dicono [NP-completi]{.idx}. Un anno dopo R. Karp mostrò che 21 problemi ben noti sono NP-completi [@karp1972], tra cui la colorazione con 3 colori dei grafi e il ciclo hamiltoniano.

Se P coincide con NP è una domanda aperta. La maggior parte dei ricercatori crede che P non sia NP, quindi che nessun problema NP-completo abbia un algoritmo con tempo di esecuzione polinomiale. C2 tratta queste classi con modelli di calcolo precisi e dimostra che certi problemi sono NP-completi.

::: check chk:asy-beyond
1. Quanto vale $\lceil \log_2 n! \rceil$ per $n = 6$? l'ordinamento per fusione lo raggiunge?
2. Disegna l'albero decisionale dell'ordinamento per fusione per $n = 3$. Quanto è alto?
3. Il problema «questo grafo ha un ciclo?» sta in P? Sta in NP? Da' un certificato.
:::
