---
title: Catene di Markov
source: content/P1-probability/12-markov/index.md
source_hash: "20f71d70"
translator: agent
reviewed_by: ""
---

In un gioco da tavolo muovi la pedina con il lancio di un dado. La casella di arrivo dipende dalla casella attuale e dal lancio, ma non dalla strada che ha portato la pedina fin lì. In un modello semplice, il meteo, la lunghezza di una coda, la prossima pagina web che apri e la posizione di una particella in un gas hanno tutti questa proprietà. Una catena di Markov è una successione casuale in cui il futuro dipende dal passato solo attraverso lo stato presente. La @fig:weather-chain mostra una catena per il meteo con tre stati, per 60 giorni.

::: figure fig:weather-chain {fig=p1-weather-chain width=1}
(a) La catena del meteo dell'@ex:markov-weather. (b) I 61 giorni $0, 1, \dots, 60$ di un cammino che parte da un giorno di sole. Il cammino ha 28 giorni di sole, 21 nuvolosi e 12 piovosi. La @sec:markov-ergodic mostra che a lungo termine le frazioni di giorni sono $\frac{21}{46}$, $\frac{13}{46}$ e $\frac{12}{46}$, cioè 27.8, 17.2 e 15.9 giorni su 61.
:::

Il Capitolo 10 e il Capitolo 11 hanno studiato somme di variabili indipendenti. Una catena di Markov è il passo più semplice oltre l'indipendenza. I suoi passi sono dipendenti, ma la dipendenza ha una memoria breve, e per questo le leggi dei grandi numeri valgono ancora in una nuova forma. La catena può anche evolvere su un insieme numerabile, come gli interi, e allora nascono nuove domande: una passeggiata aleatoria torna al punto di partenza?

Il capitolo risponde a quattro domande su una catena. Dove si trova dopo $n$ passi? Quali stati raggiunge, e quanto è probabile un dato obiettivo? Torna al punto di partenza, e quanto tempo ci vuole? E dove si trova dopo un lungo tempo? L'ultima domanda ha una risposta completa per una catena finita, irriducibile e aperiodica. La legge di $X_n$ converge a un'unica legge stazionaria con velocità geometrica, e la frazione di tempo in ogni stato converge alla sua probabilità stazionaria. La dimostrazione della convergenza usa l'accoppiamento, un'idea di Wolfgang Doeblin del 1938 [@doeblin1938]. Il capitolo si conclude con PageRank, la legge stazionaria di una passeggiata aleatoria sul web.

## Obiettivi

Dopo questo capitolo potrai:

- riconoscere una catena di Markov, scrivere la sua matrice di transizione e disegnare il suo grafo di transizione, e simularla in Go;
- calcolare la legge dopo $n$ passi con le equazioni di Chapman-Kolmogorov, con somme o con potenze di matrice;
- trovare le classi di comunicazione, le classi chiuse e il periodo di ogni stato;
- calcolare le probabilità di raggiungimento e i tempi medi di raggiungimento con l'analisi del primo passo, e risolvere il problema della rovina del giocatore;
- decidere se uno stato è ricorrente o transitorio, e dimostrare il teorema di Pólya sulle passeggiate aleatorie in una, due e tre dimensioni;
- dimostrare che una catena finita irriducibile ha un'unica legge stazionaria, e trovarla dalle equazioni di bilancio, dal bilancio dettagliato o con l'iterazione delle potenze;
- dimostrare il teorema di convergenza con l'accoppiamento, misurare la distanza in variazione totale, e usare il teorema ergodico per leggere il comportamento di una catena a lungo termine.

## Prerequisiti

Dal Capitolo 1 serve la continuità della probabilità (@thm:continuity-of-probability). Dal Capitolo 2 serve la probabilità condizionata e la formula della probabilità totale (@def:conditional-probability, @thm:total-probability). Dal Capitolo 3 serve la trasformazione quantile (@thm:quantile-transform). Dal Capitolo 4 serve il valore atteso, la sua linearità e la formula della coda (@def:expectation-general, @thm:linearity-expectation, @prop:tail-formula). Dal Capitolo 5 servono le leggi geometrica e binomiale (@def:geometric, @def:binomial). La @sec:markov-ergodic usa la legge forte dei grandi numeri del Capitolo 10 (@thm:strong-law).

Da D1 servono le passeggiate e i grafi connessi (@def:walk, @def:connected), i gradi e il lemma della stretta di mano (@def:degree, @thm:handshake), i grafi bipartiti (@def:bipartite-graph) e le ricorrenze lineari a coefficienti costanti (@def:linear-recurrence). Da F1 servono le relazioni di equivalenza (@def:equivalence-relation) e il teorema di Bézout (@thm:bezout). Da N1 serve la serie geometrica (@prop:ser-geometric) e la formula di Stirling (@thm:stirling). Le matrici di A1 aiutano in una sezione di collegamento, ma il capitolo non le richiede.
