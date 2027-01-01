---
title: Esercizi
source: content/C5-data-analysis/07-k-means/exercises.md
source_hash: "d476032e"
translator: agent
reviewed_by: ""
---

::: exercise exr:kmc-lloyd-hand {level=1}
Sei punti nel piano sono $A = (0, 0)$, $B = (2, 0)$, $C = (0, 2)$, $D = (6, 0)$, $E = (6, 2)$ e $F = (8, 2)$. Esegui l'algoritmo di Lloyd con $k = 2$ a partire dai centri $A$ e $B$. Indica i cluster, le medie e $W$ dopo ogni passo di aggiornamento, e di' quando l'algoritmo si ferma.
:::

::: exercise exr:kmc-wcss-hand {level=1}
Sei punti sulla retta si trovano in 1, 2, 3, 7, 8 e 12. Calcola la somma dei quadrati entro i cluster per le partizioni $\{1, 2, 3\}, \{7, 8\}, \{12\}$ e $\{1, 2, 3\}, \{7, 8, 12\}$. Verifica il secondo valore con l'@eq:kmc-pairs.
:::

::: exercise exr:kmc-silhouette-hand {level=1}
Cinque punti sulla retta formano i cluster $\{1, 2, 3\}$ e $\{7, 8\}$. Trova le silhouette $s(i)$ dei punti 3 e 7.
:::

::: exercise exr:kmc-mean-gradient {level=2}
Da' una seconda dimostrazione della @prop:kmc-mean. Dimostra che $f(c) = \sum_i \lVert y_i - c \rVert^2$ ha gradiente $2 \sum_i (c - y_i)$ ed hessiana $2 m I$. Concludi che $f$ è strettamente convessa con unico punto critico in $\bar y$, e trova $f(c) - f(\bar y)$ dallo sviluppo di Taylor.
:::

::: exercise exr:kmc-move-point {level=2}
Siano $A$ e $B$ cluster disgiunti con $a \ge 2$ e $b \ge 1$ punti e medie $\bar a$ e $\bar b$, e sia $x$ un punto di $A$.

1. Usa la @prop:kmc-ward per mostrare che spostare $x$ da $A$ a $B$ varia $W$ di
$$ \frac{b}{b + 1} \lVert x - \bar b \rVert^2 - \frac{a}{a - 1} \lVert x - \bar a \rVert^2 . $$
2. Supponi che la partizione sia ottima. Dimostra che $\lVert x - \bar b \rVert > \lVert x - \bar a \rVert$ quando $x \ne \bar a$. Ciascun punto si trova quindi strettamente all'interno della cella di Voronoi della propria media, in modo più forte di quanto afferma la @prop:kmc-voronoi.
:::

::: exercise exr:kmc-ward-pairs {level=2}
Da' una seconda dimostrazione della @prop:kmc-ward a partire dall'@eq:kmc-pairs. Separa la somma doppia su $A \cup B$ nelle coppie interne ad $A$, nelle coppie interne a $B$ e nelle coppie tra i due, e trova quest'ultima parte con l'@eq:kmc-mean.
:::

::: exercise exr:kmc-ari-self {level=2}
Dimostra che $\operatorname{ARI}(\mathcal{U}, \mathcal{U}) = 1$ per ogni partizione $\mathcal{U}$ di $n \ge 2$ punti in almeno due cluster, non tutti formati da un singolo punto. Poi dimostra il viceversa: se $\operatorname{ARI}(\mathcal{U}, \mathcal{V}) = 1$ e il denominatore dell'@eq:kmc-ari non è 0, allora $\mathcal{U} = \mathcal{V}$.
:::

::: exercise exr:kmc-lloyd-ties {level=3}
Questo esercizio riguarda i limiti del @thm:kmc-lloyd-terminates.

1. Dimostra che il numero di passi è al più il numero $S(n, 1) + \dots + S(n, k)$ di partizioni in al più $k$ cluster.
2. Tre punti sulla retta si trovano in 0, 2 e 3. Dimostra che la partizione $\{0, 2\}, \{3\}$ con i centri 1 e 3 è stabile per l'algoritmo di Lloyd. Dimostra che $\varphi(1, 3 - \varepsilon) < \varphi(1, 3)$ per $\varepsilon > 0$ sufficientemente piccolo, quindi i centri non sono un minimo locale di $\varphi$. Quale ipotesi della parte 3 del teorema non è soddisfatta?
3. Esegui l'algoritmo di Lloyd a partire dai centri 1 e $3 - \varepsilon$, e trova dove si ferma.
:::

::: exercise exr:kmc-first-centre-median {level=3}
Questo esercizio generalizza il @lem:kmc-first-centre.

1. Il problema k-median usa le distanze al posto delle distanze al quadrato. Sia $A$ un insieme non vuoto di punti e $c^*$ un punto che minimizza $\sum_{i \in A} \lVert x_i - c \rVert$. Sia $a$ scelto uniformemente da $A$. Dimostra che $E \sum_{i \in A} \lVert x_i - x_a \rVert \le 2 \sum_{i \in A} \lVert x_i - c^* \rVert$.
2. Sia $k = 1$. Dimostra che il inizializzazione k-means++ ha $E \, \varphi(M) = 2 W_1$, e che l'algoritmo di Lloyd raggiunge $W_1$ dopo un passo di aggiornamento.
:::

::: exercise exr:kmc-single-spacing {level=3}
La spaziatura di una partizione in $k \ge 2$ cluster è la distanza minima $e_{il}$ tra coppie di punti in cluster diversi. Supponi che le distanze siano tutte distinte. Dimostra che i $k$ cluster del collegamento singolo hanno la spaziatura massima tra tutte le partizioni in $k$ cluster. Dimostra che questa spaziatura è la lunghezza dell'arco $(k-1)$-esimo più lungo dell'albero ricoprente minimo. Usa il @thm:kmc-single-mst.
:::

::: exercise exr:kmc-lance-williams {level=3}
1. Dimostra il @thm:kmc-lance-williams per il collegamento completo e il collegamento medio.
2. Il collegamento dei centroidi usa $d(A, B) = \lVert \bar a - \bar b \rVert^2$. Dimostra che soddisfa l'@eq:kmc-lance-williams con $\alpha_A = \frac{a}{a + b}$, $\alpha_B = \frac{b}{a + b}$, $\beta = -\frac{ab}{(a + b)^2}$ e $\gamma = 0$.
3. Dimostra che le altezze del collegamento dei centroidi possono diminuire, con tre punti nei vertici di un triangolo equilatero di lato 1.
:::

::: exercise exr:kmc-plusplus {level=4 source=arthur2007}
Dimostra il @thm:kmc-plusplus. Fissa una partizione ottima $\mathcal{A}$, e chiama coperto un cluster di $\mathcal{A}$ quando contiene un centro. Sia $M$ l'insieme dei centri scelti finora, con $u > 0$ cluster non coperti. Sia $U$ l'insieme degli indici dei punti nei cluster non coperti e $C$ gli altri indici. Aggiungi $t \le u$ centri con campionamento $D^2$, e chiama $M'$ il nuovo insieme dei centri. Dimostra per induzione su $t$ e $u$ che
$$ E \, \varphi(M') \le \Bigl( \varphi_C(M) + 8 \sum_{A \subseteq U} W(A) \Bigr) (1 + H_t) + \frac{u - t}{u} \, \varphi_U(M) , $$
dove la somma è estesa ai cluster non coperti $A$ e $H_t = 1 + \frac12 + \dots + \frac1t$. Poi applica la disuguaglianza dopo il primo centro con $t = u = k - 1$, e usa il @lem:kmc-first-centre.
:::

::: exercise exr:kmc-kleinberg {level=4 source=kleinberg2002}
Dimostra il @thm:kmc-kleinberg. Dimostra prima che se $f$ è invariante di scala e coerente, nessuna partizione $\Gamma_0 = f(d_0)$ è un raffinamento proprio di un'altra partizione $\Gamma_1 = f(d_1)$. Costruisci una funzione di distanza alla quale la coerenza si applica sia con $\Gamma_0$ sia con $\Gamma_1$. Poi usa la ricchezza con la partizione in punti singoli e la partizione con un solo cluster.
:::

::: exercise exr:kmc-seeding-compute {level=2 compute=true}
Usa i nove gruppi della @sec:kmc-plusplus, con il generatore `NewRng(20261221)` del pacchetto `cluster` e la funzione `DiscGroups`. Trova $W^*$ e la distanza minima $\Delta$ tra punti di gruppi diversi, e verifica che $\Delta^2 > 2 W^*$. Con il generatore `NewRng(5)`, esegui l'algoritmo di Lloyd 100 volte a partire da semi uniformi e poi 100 volte a partire da semi k-means++. Per ogni tipo di inizializzazione stampa il rapporto medio e quello peggiore tra il costo finale e $W^*$, e il numero di esecuzioni che raggiungono $W^*$. Stampa anche il rapporto medio tra il costo dei semi, prima dell'algoritmo di Lloyd, e $W^*$.
:::

::: exercise exr:kmc-iris-kmeans {level=1 compute=true}
Esegui k-means con $k = 3$ sui 150 fiori di iris in cm, prendendo il migliore di 20 esecuzioni con semi k-means++ e il generatore `NewRng(3)`. Stampa la tabella dei cluster rispetto alle specie, il numero di fiori collocati male, l'indice di Rand aggiustato e $W$. Confronta $W$ con il taglio di Ward della @sec:kmc-hierarchical.
:::

::: exercise exr:kmc-raw-penguins {level=2 compute=true}
Esegui k-means con $k = 3$ sulle misurazioni grezze dei 342 pinguini, senza standardizzazione, prendendo il migliore di 20 esecuzioni con il generatore `NewRng(1)`. Stampa la tabella dei cluster rispetto alle specie, il numero di uccelli collocati male, l'indice di Rand aggiustato e la massa corporea media di ciascun cluster. Spiega il risultato a partire dalle varianze delle colonne.
:::

::: exercise exr:kmc-penguins-two {level=1 compute=true}
Esegui k-means con $k = 2$ sui pinguini standardizzati, prendendo il migliore di 20 esecuzioni con il generatore `NewRng(1)`. Stampa la tabella dei cluster rispetto alle specie, il numero di uccelli collocati male rispetto alle tre specie, l'indice di Rand aggiustato e il coefficiente di silhouette. Quali specie condividono un cluster?
:::

::: exercise exr:kmc-lean-midpoint {level=2 lean=true}
In Lean con Mathlib, dimostra l'identità alla base della @prop:kmc-mean per due numeri $a$ e $b$ con punto medio $m = (a + b)/2$:
$$ (a - c)^2 + (b - c)^2 = (a - m)^2 + (b - m)^2 + 2 (m - c)^2 . $$
Quindi il punto medio dà la somma minima delle distanze al quadrato da $a$ e $b$. La tattica `ring` dimostra identità negli anelli commutativi.

```lean
import Mathlib.Tactic.Ring
import Mathlib.Basic.Real.Basic

theorem kmc_midpoint (a b c : ℝ) :
    (a - c) ^ 2 + (b - c) ^ 2 = (a - (a + b) / 2) ^ 2 + (b - (a + b) / 2) ^ 2 + 2 * ((a + b) / 2 - c) ^ 2 := by
  sorry
```
:::

::: lean exr:kmc-lean-midpoint
:::

## Approfondimenti

- La silhouette individua due gruppi di pinguini, la statistica gap cinque e le specie tre. Quale risultato consegneresti a un biologo, e come spiegheresti gli altri?
- k-means sui pinguini grezzi trova gruppi di massa corporea. È una risposta sbagliata, oppure la risposta giusta a un'altra domanda?
- Il teorema di Kleinberg afferma che ogni metodo di clustering rinuncia a invarianza di scala, ricchezza o coerenza. A quale proprietà rinunceresti per i pinguini, e quale per gli anelli?
