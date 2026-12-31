---
title: Invarianti
source: content/D11-olympiad-combinatorics/02-invariants/index.md
source_hash: "78bffc2f"
translator: agent
reviewed_by: ""
---

Nel gioco del 15, quindici tessere numerate e una casella vuota riempiono una scatola quattro per quattro, e una mossa fa scorrere una tessera nella casella vuota. Nel 1880 il gioco invase gli Stati Uniti e poi l'Europa. Molte scatole furono vendute con le tessere 14 e 15 scambiate, come a destra della @fig:ivt-opening, e il compito era rimetterle in ordine. Migliaia di persone ci provarono per ore. Nessuno ci riuscì, e la Sezione 5 mostra che nessuno può riuscirci.

::: figure fig:ivt-opening {fig=d11-ivt-opening}
Il gioco del 15. Primo riquadro: la posizione risolta. Secondo riquadro: la stessa posizione con le tessere 14 e 15 scambiate. Nessuna sequenza di mosse trasforma la seconda posizione nella prima.
:::

Per mostrare che una posizione è raggiungibile, si mostrano le mosse. Per mostrare che non lo è, serve altro, dato che non si possono provare tutte le sequenze di mosse. Lo strumento tipico è un invariante: una quantità che nessuna mossa modifica. Se la quantità ha un valore all'inizio e un valore diverso nella posizione da raggiungere, quella posizione non è raggiungibile.

La Sezione 1 introduce il linguaggio: gli stati di un processo, le mosse tra essi e il grafo che formano. Le Sezioni 2-4 trovano invarianti di tre tipi: una parità, un resto o una somma pesata, e un'espressione algebrica come un prodotto. La Sezione 5 trova la parità di una permutazione e risolve il gioco del 15. La Sezione 6 pone la domanda inversa: quando un invariante ha lo stesso valore in due stati, si può passare da uno all'altro?

## Obiettivi

Dopo questo capitolo potrai:

- descrivere un processo con i suoi stati e le sue mosse, e disegnare il grafo degli stati;
- dimostrare che uno stato non è raggiungibile trovando un invariante che lo separa dallo stato iniziale;
- cercare un invariante tra parità, resti, somme pesate, somme di quadrati e prodotti;
- contare le inversioni di una permutazione e usare la loro parità;
- stabilisci quali posizioni del quindici e dell'gioco dell'8 siano risolvibili;
- dimostrare che un invariante è completo, trovando le mosse tra due stati qualsiasi con lo stesso valore.

## Prerequisiti

Ti servono le [[equivalence-relation|relazioni di equivalenza]] con le loro [[equivalence-class|classi]] dal Capitolo 6 di F1, la [[proof-by-induction|dimostrazione per induzione]] dal Capitolo 7 di F1, e le [[congruence|congruenze]] e le [[residue-class|classi di resto]] dal Capitolo 9 di F1. Da D1 ti servono le [[permutation|permutazioni]] (Capitolo 2) e la [[cycle-decomposition|scomposizione in cicli]] di una permutazione (Capitolo 8). Ti serve anche il linguaggio dei grafi da D1: il [[vertex-degree|grado]] di un vertice e il lemma delle strette di mano, @thm:handshake (Capitolo 9), le [[walk|passeggiate]], le [[connected-component|componenti connesse]] e la [[breadth-first-search|visita in ampiezza]] (Capitolo 10). La Sezione 1 collega gli invarianti agli [[loop-invariant|invarianti del ciclo]] del Capitolo 16 di D1.
