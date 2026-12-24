---
title: Esercizi
source: content/S21-counting-and-probability/09-independent-events/exercises.md
source_hash: "f418dcfb"
translator: agent
reviewed_by: ""
---

::: exercise exr:idp-test-die {level=1}
Si lancia un dado. Verifica se ogni coppia di eventi è indipendente: (a) «pari» e «primo»; (b) «dispari» e «almeno 3»; (c) «multiplo di 3» e «al massimo 4».
:::

::: exercise exr:idp-cards {level=1}
Si pesca una carta da un mazzo di 52. Verifica se ogni coppia è indipendente: (a) «donna» e «cuori»; (b) «figura» e «cuori»; (c) «picche» e «colore nero».
:::

::: exercise exr:idp-numbers {level=1}
Gli eventi $A$ e $B$ sono indipendenti, con $P(A) = 0.4$ e $P(B) = 0.5$. Calcola $P(A \cap B)$, $P(A \cup B)$, $P(A^{c} \cap B)$ e $P(A \mid B)$.
:::

::: exercise exr:idp-check-table {level=1}
In una scuola di 100 alunni, 40 suonano uno strumento, 30 praticano uno sport e 12 fanno tutte e due le cose. Costruisci una tabella con i quattro gruppi. «Suonare uno strumento» e «praticare uno sport» sono indipendenti per un alunno scelto a caso? Calcola $P(\text{sport} \mid \text{strumento})$ e $P(\text{sport} \mid \text{nessuno strumento})$.
:::

::: exercise exr:idp-three-coins {level=1}
Si lanciano tre monete equilibrate. Calcola la probabilità di (a) tre teste, (b) almeno una testa, (c) esattamente due teste.
:::

::: exercise exr:idp-exclusive-or {level=1}
$P(A) = 0.4$ e $P(B) = 0.3$. Calcola $P(A \cup B)$ in due casi: (a) $A$ e $B$ sono incompatibili; (b) $A$ e $B$ sono indipendenti. Quale risposta è maggiore e perché?
:::

::: exercise exr:idp-series {level=1}
Una fila di 20 lampadine funziona solo se funzionano tutte. Ogni lampadina funziona con probabilità 0.98, in modo indipendente dalle altre. Calcola la probabilità che la fila funzioni. Ripeti il calcolo per lampadine che funzionano con probabilità 0.999.
:::

::: exercise exr:idp-de-mere {level=2}
(a) Trova il numero minimo di lanci di un dado che dà almeno un sei con probabilità maggiore di $\frac{1}{2}$. (b) Trova il numero minimo di lanci di due dadi che dà almeno un doppio sei con probabilità maggiore di $\frac{1}{2}$.
:::

::: exercise exr:idp-complement-proof {level=2}
Siano $A$ e $B$ indipendenti. Usa $A^{c} \cap B^{c} = (A \cup B)^{c}$ e la regola dell'unione per dimostrare che $P(A^{c} \cap B^{c}) = P(A^{c}) \cdot P(B^{c})$.
:::

::: exercise exr:idp-pairwise {level=2}
Si pesca una carta a caso da quattro carte con i numeri 1, 2, 3 e 4. Siano $A = \{1, 2\}$, $B = \{1, 3\}$ e $C = \{1, 4\}$. Dimostra che ogni coppia di questi eventi è indipendente, ma i tre eventi non sono mutuamente indipendenti.
:::

::: exercise exr:idp-trivial {level=2}
Dimostra che un evento $A$ è indipendente da sé stesso esattamente quando $P(A) = 0$ oppure $P(A) = 1$.
:::

::: exercise exr:idp-exam {level=2}
Un test ha 10 domande, ciascuna con 4 risposte di cui una sola è corretta. Un alunno risponde a caso a ogni domanda. Calcola la probabilità che (a) tutte le risposte siano sbagliate, (b) tutte le risposte siano corrette, (c) almeno una risposta sia corretta.
:::

::: exercise exr:idp-parallel {level=2}
Un sensore rileva un incendio con probabilità 0.8, in modo indipendente dagli altri sensori. Quanti sensori in parallelo servono per rilevare un incendio con probabilità almeno 0.999?
:::

::: exercise exr:idp-dice-sum {level=2}
Si lanciano due dadi, uno rosso e uno blu. Per quali somme $s$ l'evento «la somma è $s$» è indipendente dall'evento «il dado rosso segna 6»? Dimostra che il tuo elenco è completo.
:::

::: exercise exr:idp-system {level=3}
Quattro componenti funzionano ciascuno con probabilità 0.9, in modo indipendente. Confronta due sistemi. Nel sistema 1, i componenti 1 e 2 sono in serie, i componenti 3 e 4 sono in serie, e le due catene sono in parallelo. Nel sistema 2, i componenti 1 e 2 sono in parallelo, i componenti 3 e 4 sono in parallelo, e i due blocchi sono in serie. Quale sistema è più affidabile?
:::

::: exercise exr:idp-first-six {level=3}
Ana e Ben lanciano un dado a turno, e Ana comincia. Vince chi fa sei per primo. Calcola la probabilità che vinca Ana.
:::

::: exercise exr:idp-best-of-five {level=3}
Due squadre giocano una serie di al massimo cinque partite, e vince la serie la prima squadra che vince tre partite. La squadra A vince ogni partita con probabilità 0.6, in modo indipendente dalle altre partite. Calcola la probabilità che la squadra A vinca la serie.
:::

::: exercise exr:idp-mutual-n {level=4}
Siano $A_1, A_2, \ldots, A_n$ mutuamente indipendenti. (a) Dimostra che $A_1^{c}, A_2, \ldots, A_n$ sono mutuamente indipendenti. (b) Deduci che $A_1^{c}, A_2^{c}, \ldots, A_n^{c}$ sono mutuamente indipendenti. (c) Deduci che la probabilità che almeno uno degli eventi si verifichi è $1 - (1 - P(A_1)) (1 - P(A_2)) \cdots (1 - P(A_n))$.
:::

## Parliamone

1. Una lotteria mostra quali numeri non sono usciti da molto tempo. Alcuni giocatori scelgono questi numeri perché sono «in ritardo». Altri scelgono i numeri che escono spesso. Spiega in che cosa crede ciascun gruppo e che cosa dice l'indipendenza.
2. Il sesso dei figli in una famiglia è indipendente? La pioggia di un giorno è indipendente dalla pioggia del giorno successivo? Come potresti scoprirlo dai dati?
3. Un aereo ha due motori e ciascuno si guasta durante un volo con una piccola probabilità. Perché la vera probabilità che si guastino tutti e due può essere molto maggiore del prodotto? Fai esempi di una causa comune.
4. Progetto. Lancia una moneta 100 volte e annota i risultati. Conta le teste che seguono immediatamente una testa e le teste che seguono immediatamente una croce. Confronta le due proporzioni. Fai lo stesso con un elenco di 100 risultati che un compagno scrive senza usare una moneta. Riesci a capire quale elenco proviene dalla moneta?
