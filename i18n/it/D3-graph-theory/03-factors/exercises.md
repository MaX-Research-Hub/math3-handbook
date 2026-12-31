---
title: Esercizi
source: content/D3-graph-theory/03-factors/exercises.md
source_hash: "a830cf10"
translator: agent
reviewed_by: ""
---

::: exercise exr:fctr-small {level=1}
1. Trova una 1-fattorizzazione di $K_4$ e di $K_{3,3}$.
2. Dimostra che ogni 2-fattore di $K_5$ è un ciclo hamiltoniano, e trova una decomposizione hamiltoniana di $K_5$.
3. Dimostra che nessun accoppiamento perfetto di $K_4$ evita i tre archi di un triangolo. Quindi il due nel @thm:fctr-schonberger non si può alzare a tre.
:::

::: exercise exr:fctr-figures {level=1 compute=true}
Usa `examples/D3/factors` per controllare le figure di questo capitolo.

1. Stampa `Walecki(3)` e confronta i cicli con la @fig:fctr-walecki.
2. Costruisci l'ottaedro della @fig:fctr-euler-split e dividilo con `TwoFactorization`. Il risultato è la fattorizzazione della @fig:fctr-two-factor?
3. Esegui `FFactor` sul grafo di Petersen con $f(v) = 1$ e con $f(v) = 2$ per ogni $v$, e controlla i gradi dei fattori.
:::

::: exercise exr:fctr-claw-check {level=1}
Quali di questi grafi sono privi di artigli: il ciclo $C_n$, il grafo completo $K_n$, il grafo bipartito completo $K_{2,2}$, il cubo $Q_3$ e il grafo delle linee di $K_4$?
:::

::: exercise exr:fctr-count-k6 {level=2}
Dimostra che $K_6$ ha esattamente sei 1-fattorizzazioni. Conta prima gli accoppiamenti perfetti che contengono l'arco $01$, e poi le 1-fattorizzazioni di $K_6$ privato di uno di essi.
:::

::: exercise exr:fctr-hamiltonian-cubic {level=2}
Dimostra che ogni grafo cubico con un ciclo hamiltoniano è 1-fattorizzabile.
:::

::: exercise exr:fctr-gadget-count {level=2}
Sia $f(v) \le \deg_G(v)$ per ogni $v$. Dimostra che ogni $f$-fattore di $G$ deriva da esattamente $\prod_v (\deg_G(v) - f(v))!$ accoppiamenti perfetti di $G_f$ nella dimostrazione del @thm:fctr-gadget. Quanti accoppiamenti perfetti di $G_f$ corrispondono a un accoppiamento perfetto di un grafo cubico con $n$ vertici?
:::

::: exercise exr:fctr-claw-critical {level=2}
Dimostra che ogni grafo 2-connesso, privo di artigli e con un numero dispari di vertici è fattor-critico (@def:gmat-factor-critical).
:::

::: exercise exr:fctr-paths-two {level=2}
Sia $H$ un grafo connesso con un numero pari di archi. Dimostra che gli archi di $H$ si decompongono in cammini di lunghezza 2. Usa il @thm:fctr-sumner per il grafo delle linee di $H$.
:::

::: exercise exr:fctr-erdos-gallai-small {level=2 compute=true}
Stabilisci con il @thm:fctr-erdos-gallai quali di queste successioni sono i gradi di un grafo semplice: $3, 3, 2, 2, 2$; $\ 5, 5, 4, 3, 2, 1$; $\ 3, 3, 3, 3, 3, 3$. Disegna un grafo quando esiste. Poi controlla le tue risposte con `FFactor` su $K_n$.
:::

::: exercise exr:fctr-plesnik-sharp {level=3}
Sia $r \ge 3$ dispari. Costruisci un grafo $r$-regolare, $(r - 2)$-connesso per archi, con un numero pari di vertici e senza accoppiamento perfetto. Quindi la connettività per archi nel @thm:fctr-regular-edge-connected non si può abbassare. Parti dalla @fig:tutte-odd, che è il caso $r = 3$.
:::

::: exercise exr:fctr-bipartite-coloring {level=3}
1. Dimostra che un multigrafo bipartito di grado massimo $\Delta$ è un sottografo di un multigrafo bipartito $\Delta$-regolare.
2. Deduci il teorema di Kőnig sulla colorazione degli archi: ogni multigrafo bipartito ha una colorazione degli archi con $\Delta$ colori.
:::

::: exercise exr:fctr-petersen-paper {level=4}
Leggi la prima parte di [@petersen1891]. Petersen studiò i grafi per rispondere a una questione sui polinomi. Spiega il legame e perché un sottografo ricoprente è chiamato fattore.
:::

::: exercise exr:fctr-tutte-paper {level=4}
Dimostra la necessità nel @thm:fctr-f-factor: sia $H$ un $f$-fattore, e mostra che ogni componente dispari $C$ di $G - S - T$ ha un arco di $H$ verso $S$ oppure un arco di $G - H$ verso $T$. Poi leggi come [@tutte1954] dimostra la sufficienza a partire dal gadget.
:::

::: exercise exr:fctr-sumner-square {level=4}
Il *quadrato* $G^2$ di un grafo $G$ ha i vertici di $G$, e due vertici sono adiacenti quando la loro distanza in $G$ è 1 oppure 2. Sumner dimostrò in [@sumner1974] che il quadrato di un grafo connesso con un numero pari di vertici ha un accoppiamento perfetto.

1. Dimostra che il quadrato di un grafo connesso può non essere privo di artigli, quindi questo non segue dal @thm:fctr-sumner.
2. Dimostra il teorema. Prendi un albero ricoprente, e accoppia una foglia di profondità massima con un'altra foglia dello stesso genitore o con il genitore.
:::
