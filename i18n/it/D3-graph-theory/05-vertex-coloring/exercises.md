---
title: Esercizi
source: content/D3-graph-theory/05-vertex-coloring/exercises.md
source_hash: "ad17b13f"
translator: agent
reviewed_by: ""
---

::: exercise exr:vcol-degeneracy-small {level=1}
Trova la degenerazione, il numero di colorazione e il numero cromatico dell'ottaedro $K_{2,2,2}$, della griglia $3 \times 3$ e di $K_{3,5}$.
:::

::: exercise exr:vcol-mycielski-path {level=1}
Sia $P_3$ il cammino $v_1 v_2 v_3$. Disegna $M(P_3)$, conta i suoi vertici e archi, e trova $\chi(M(P_3))$ e $\omega(M(P_3))$. Trova un ciclo di lunghezza 5 in $M(P_3)$.
:::

::: exercise exr:vcol-poly-small {level=1 compute=true}
Calcola per eliminazione e contrazione il polinomio cromatico di $K_4 - e$ e del [grafo farfalla]{.idx}, due triangoli che condividono un vertice. Verifica entrambi i risultati con `ChromaticPolynomial` in `examples/D3/coloring`.
:::

::: exercise exr:vcol-petersen-girth {level=2}
1. Descrivi il grafo di Petersen con i sottoinsiemi a 2 elementi di $\{1, \dots, 5\}$, due dei quali adiacenti quando sono disgiunti. Dimostra che non ha alcun ciclo di lunghezza 3 o 4, quindi il suo calibro è 5.
2. Dimostra che un grafo 3-regolare di calibro almeno 5 ha almeno 10 vertici.
:::

::: exercise exr:vcol-edges-bound {level=2}
Usa il @thm:vcol-szekeres-wilf per dimostrare che ogni grafo con $m$ archi soddisfa
$$ \chi(G) \le \frac{1}{2} + \sqrt{2m + \frac{1}{4}} . $$
Per quali grafi vale l'uguaglianza?
:::

::: exercise exr:vcol-critical-connected {level=2}
Sia $G$ un grafo $k$-critico.

1. Dimostra che $G$ è connesso.
2. Dimostra che $\chi(G - v) = \chi(G - e) = k - 1$ per ogni vertice $v$ e ogni arco $e$.
3. Sia $k \ge 4$. Usa il teorema di Brooks per dimostrare che un grafo $(k - 1)$-regolare $k$-critico è $K_k$.
:::

::: exercise exr:vcol-wheel-polynomial {level=2 compute=true}
Sia $W_n$ la ruota con un bordo di $n$ vertici. Dimostra che
$$ P(W_n, k) = k \bigl( (k - 2)^n + (-1)^n (k - 2) \bigr) . $$
Deduci $\chi(W_n)$ per $n$ pari e per $n$ dispari. Verifica la formula per $3 \le n \le 8$ con `ChromaticPolynomial` e il grafo `Wheel(n)` di `examples/D1/coloring`.
:::

::: exercise exr:vcol-components {level=2}
1. Dimostra che il polinomio cromatico di un'unione disgiunta è il prodotto dei polinomi delle parti.
2. Sia $G$ connesso con $n$ vertici. Dimostra che il coefficiente $c_1$ di $k$ in $P(G, k)$ soddisfa $(-1)^{n-1} c_1 > 0$.
3. Deduci che il numero di componenti connesse di $G$ è il più piccolo $i$ tale che $c_i \ne 0$.
:::

::: exercise exr:vcol-critical-small {level=2 compute=true}
Usa `ChromaticNumber` di `examples/D1/coloring`.

1. Verifica che $W_5$ e il fuso di Moser della @fig:vcol-hajos hanno $\chi = 4$, e che togliendo un arco si ottiene $\chi = 3$.
2. Spiega perché questo test sugli archi mostra che entrambi i grafi sono 4-critici.
3. Perché nessuna ruota con un bordo pari è 4-critica?
:::

::: exercise exr:vcol-zykov {level=3}
Dimostra il @thm:vcol-zykov. Per la stima dal basso, prendi una colorazione con $k$ colori e scegli $x_1, x_2, \dots$ a turno in modo che $x_i$ abbia un colore che $x_1, \dots, x_{i-1}$ non hanno.
:::

::: exercise exr:vcol-hajos-critical {level=3}
Siano $G_1$ e $G_2$ grafi $k$-critici con $k \ge 3$. Dimostra che la loro unione di Hajós è $k$-critica.
:::

::: exercise exr:vcol-chordal-polynomial {level=3 compute=true}
Siano $v_1, \dots, v_n$ un ordine di eliminazione perfetta di $G$, e sia $d_i$ il numero di vicini di $v_i$ che vengono dopo di esso.

1. Dimostra che $P(G, k) = \prod_{i=1}^{n} (k - d_i)$. Quindi il polinomio cromatico di un grafo cordale ha solo radici intere.
2. Calcola $P(G, k)$ per il grafo della @fig:vcol-chordal, e verificalo con `ChromaticPolynomial`.
3. Usa il polinomio di $C_4$ per dimostrare che $C_4$ non è cordale.
:::

::: exercise exr:vcol-interval-chordal {level=3}
1. Dimostra che in un grafo di intervalli, l'intervallo con il più piccolo estremo destro è un vertice simpliciale. Deduci che i grafi di intervalli sono cordali.
2. Sia $S$ l'albero che si ottiene dalla stella $K_{1,3}$ mettendo un nuovo vertice nel mezzo di ogni arco. Dimostra che $S$ è cordale ma non è un grafo di intervalli.
:::

::: exercise exr:vcol-brooks-paper {level=4}
R. L. Brooks enunciò il suo teorema nella seguente forma [@brooks1941]. Sia $G$ un grafo con $\Delta(G) = \Delta \ge 3$ che non contiene $K_{\Delta + 1}$. Dimostra che $\chi(G) \le \Delta$. Mostra con un esempio che la condizione $\Delta \ge 3$ è necessaria.
:::

::: exercise exr:vcol-lovasz-paper {level=4}
La dimostrazione di Lovász [@lovasz1975] non ha bisogno dell'ordine per distanza. Siano $x, y, z$ come nel @lem:vcol-lovasz-triple, e sia $T$ un albero ricoprente di $G - y - z$ con radice $x$.

1. Dimostra che l'algoritmo goloso nell'ordine $y$, $z$, poi in qualsiasi ordine di $G - y - z$ in cui ogni vertice precede il suo genitore in $T$, usa al più $\Delta$ colori.
2. Dimostra che un grafo 3-connesso che non è completo può essere colorato in questo modo in tempo $O(n + m)$.
:::

::: exercise exr:vcol-mycielski-critical {level=4 compute=true}
Dimostra che la costruzione di Mycielski [@mycielski1955] conserva la criticità: se $G$ è $k$-critico con $k \ge 2$, allora $M(G)$ è $(k + 1)$-critico. Tratta separatamente i tre tipi di archi $v_i v_j$, $u_i v_j$ e $u_i w$. Usa il programma per verificare che il grafo di Grötzsch è 4-critico.
:::

::: exercise exr:vcol-erdos-independence {level=4}
Usa la dimostrazione del @thm:vcol-erdos-girth con $g = 3$, come nell'articolo di Erdős [@erdos1959]. Dimostra che per ogni $\varepsilon > 0$ e ogni $N$ abbastanza grande, esiste un grafo privo di triangoli con $N$ vertici e $\alpha(G) < N^{2/3 + \varepsilon}$.
:::

::: exercise exr:vcol-dirac-small {level=4}
Nello spirito di Dirac [@dirac1952b], dimostra che nessun grafo $k$-critico ha esattamente $k + 1$ vertici. Prima dimostra che se $\chi(G) = n - 1$, allora $\overline{G}$ è una stella insieme a vertici isolati. Fornisci un grafo 4-critico con 6 vertici.
:::
