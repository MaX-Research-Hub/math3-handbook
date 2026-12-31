---
title: Esercizi
source: content/D3-graph-theory/09-directed-graphs/exercises.md
source_hash: "6b237fa1"
translator: agent
reviewed_by: ""
---

::: exercise exr:dig-topological-count {level=1}
Sia $D$ un grafo orientato aciclico. Dimostra che $D$ ha esattamente un ordine topologico se e solo se $D$ ha un cammino hamiltoniano.
:::

::: exercise exr:dig-strong-components {level=1 compute=true}
Gli archi sono $12$, $21$, $23$, $34$, $45$, $53$, $46$, $67$, $78$ e $86$. Trova le componenti forti e la condensazione. Verifica la risposta con `Strong` e `Condensation` in `examples/D3/digraph`.
:::

::: exercise exr:dig-scores {level=1 compute=true}
Elenca le successioni di punteggi dei tornei con cinque vertici usando il @thm:dig-landau-scores, e verifica l'elenco con `Landau`. Quali di esse appartengono a tornei fortemente connessi?
:::

::: exercise exr:dig-transitive-triangle {level=2}
Dimostra che un torneo è transitivo se e solo se non ha alcun ciclo orientato di lunghezza 3.
:::

::: exercise exr:dig-count-n4 {level=2 compute=true}
Esistono $2^6 = 64$ tornei sull'insieme dei vertici $\{1, 2, 3, 4\}$. Conta quanti di essi hanno ciascuna delle quattro successioni di punteggi della @fig:dig-landau. Verifica i conti con `Scores` e un ciclo sui 64 tornei.
:::

::: exercise exr:dig-unique-path {level=2}
Dimostra che un torneo transitivo ha esattamente un cammino hamiltoniano.
:::

::: exercise exr:dig-de-bruijn-3-2 {level=2}
Disegna $B(3, 2)$, trova un circuito euleriano e scrivi una successione di de Bruijn per $k = 3$ e $n = 2$. Confrontala con `DeBruijn(3, 2)`.
:::

::: exercise exr:dig-three-kings {level=2}
Sia $T$ un torneo in cui nessun vertice batte tutti gli altri. Dimostra che $T$ ha almeno tre re. Suggerimento: se $u$ è battuto da qualche vertice, un re del sottotorneo sui vertici che battono $u$ è un re di $T$.
:::

::: exercise exr:dig-robbins-dfs {level=3}
Sia $G$ un grafo connesso senza ponti. Esegui una visita in profondità da una radice $r$, orienta ogni arco dell'albero nel verso che si allontana da $r$ e ogni altro arco verso $r$. Dimostra che il risultato è fortemente connesso. Questo è `Orient` in `examples/D3/digraph`.
:::

::: exercise exr:dig-camion-direct {level=3}
Dimostra direttamente che un torneo fortemente connesso $T$ con $n \ge 3$ vertici ha un ciclo hamiltoniano. Mostra prima che $T$ ha un ciclo orientato, prendine uno di lunghezza massima e dimostra che la sua lunghezza è $n$.
:::

::: exercise exr:dig-strong-scores {level=3}
Sia $s_1 \le \dots \le s_n$ la successione di punteggi di un torneo $T$. Dimostra che $T$ è fortemente connesso se e solo se $s_1 + \dots + s_k > \binom{k}{2}$ per $1 \le k < n$.
:::

::: exercise exr:dig-richardson-strong {level=3}
Sia $D$ un grafo orientato fortemente connesso senza cicli orientati di lunghezza dispari. Fissa un vertice $r$. Dimostra che tutte le passeggiate orientate da $r$ a un vertice $v$ hanno lunghezze della stessa parità. Poi mostra che l'insieme dei vertici a distanza pari da $r$ è un nucleo.
:::

::: exercise exr:dig-insertion-count {level=3}
Un algoritmo trova un cammino hamiltoniano di un torneo con $n$ vertici. Impara il torneo solo chiedendo chi ha vinto la partita tra due vertici. Dimostra che nel caso peggiore fa almeno $\log_2 n!$ domande. Suggerimento: rispondi come farebbe un torneo transitivo.
:::

::: exercise exr:dig-robbins-paper {level=4}
Leggi l'articolo di H. E. Robbins [@robbins1939]. Esponi il problema del traffico che risolve e confronta la sua dimostrazione con quella del @thm:dig-robbins.
:::

::: exercise exr:dig-landau-paper {level=4}
Leggi l'articolo di H. G. Landau sui punteggi [@landau1953]. Quale questione sulle società animali lo portò alle successioni di punteggi? Confronta la sua dimostrazione del @thm:dig-landau-scores con la dimostrazione con il teorema di Hall.
:::

::: exercise exr:dig-semi-kernel-paper {level=4}
Leggi la nota di V. Chvátal e L. Lovász [@chvatal1974]. Traduci il loro teorema nella forma della @def:dig-semi-kernel e confronta la loro dimostrazione con quella del @thm:dig-semi-kernel.
:::
