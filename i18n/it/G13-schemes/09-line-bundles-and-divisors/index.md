---
title: Fibrati in linea e divisori
source: content/G13-schemes/09-line-bundles-and-divisors/index.md
source_hash: "560b030b"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}[\sqrt{-5}]$ l'ideale $P = (2, 1 + \sqrt{-5})$ ha due generatori, e nessun singolo elemento lo genera. Ma $6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$. Quindi se $3$ è invertibile, allora $2$ è un multiplo di $1 + \sqrt{-5}$, e un generatore basta. Se $2$ è invertibile, allora $2$ genera l'ideale. Ogni primo dell'anello soddisfa una delle due condizioni. Quindi $P$ ha un generatore vicino a ogni punto dello spettro, ma non ne ha nessuno su tutto lo spettro (@fig:lbd-opening).

::: figure fig:lbd-opening {fig=g13-lbd-opening width=0.95}
L'anello $\mathbb{Z}[\sqrt{-5}]$ è rappresentato come reticolo, con $1$ a destra e $\sqrt{-5}$ verso l'alto. Tutti i contrassegni tranne quelli piccoli sono elementi di $P = (2, 1 + \sqrt{-5})$. I contrassegni pieni sono i multipli di $2$ nella figura a sinistra, metà di $P$. Nella figura a destra sono i multipli di $1 + \sqrt{-5}$, un terzo di $P$. Quindi il primo generatore basta dove $2$ è invertibile, e il secondo dove $3$ è invertibile.
:::

Un oggetto che assomiglia all'anello vicino a ogni punto, ma non su tutto lo spazio, è un fibrato in rette. Questo capitolo studia i fibrati in rette sugli schemi in tre modi. Il primo modo è algebrico: formano un gruppo rispetto al prodotto tensoriale, e per l'anello dei numeri interi di un campo numerico questo gruppo è il gruppo delle classi. Il secondo modo è geometrico: un fibrato in rette con una sezione ha un insieme di zeri, una somma di sottoinsiemi chiusi di codimensione uno con coefficienti interi. Questi somme sono divisori. Il terzo modo è un uso: un fibrato in rette con $n + 1$ sezioni senza zeri comuni è la stessa cosa di un'applicazione in $\mathbb{P}^n$.

Quanto i divisori sanno sui fibrati in rette? Su una curva liscia sanno tutto. Su un cono quadrico la retta per il vertice è un divisore che non proviene da nessun fibrato in rette. Il capitolo spiega la differenza con la fattorizzazione unica negli anelli locali.

## Obiettivi

Dopo questo capitolo potrai:

- descrivere un fibrato in rette con unità sulle intersezioni di un ricoprimento, e calcolare i gruppi di Picard in questo modo;
- trovare il divisore di una funzione razionale, e dimostrare che è una somma finita;
- calcolare i gruppi delle classi di divisori mediante la rimozione di un sottoinsieme chiuso;
- passare tra divisori di Cartier, fibrati in rette e divisori di Weil, e dire quando coincidono;
- costruire ogni morfismo da uno schema allo spazio proiettivo a partire da un fibrato in rette e sezioni;
- decidere se un fibrato in rette è ampio, e usare ciò per incorporare uno schema;
- usare la proprietà universale dello scoppiamento.

## Prerequisiti

Occorrono i fasci localmente liberi, i fasci $\mathcal{O}(d)$ e l'estensione delle sezioni dal Capitolo 8, e Proj, l'embedding di Segre e lo scoppiamento dal Capitolo 7. Dal Capitolo 5 occorrono gli schemi normali e la codimensione. Dall'A7 il testo usa i primi associati (Capitolo 4), il teorema degli ideali principali (Capitolo 7), gli anelli di valutazione discreta e i domini di Dedekind (Capitolo 10). I divisori su curve erano l'oggetto di G7 (Capitolo 8), e i fibrati in rette sulle varietà di G7 (Sezione 12.8). Sono utili come modelli, ma le dimostrazioni qui non dipendono da essi.
