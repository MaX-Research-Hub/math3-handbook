---
title: Somme dirette di molti sottospazi
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/01-inv-direct-sums.md
source_hash: "af4e5e79"
translator: agent
reviewed_by: ""
---

In A1, nella @sec:subspace-sums, abbiamo unito due sottospazi $U$ e $W$ nella somma $U + W$ e abbiamo chiamato la somma diretta quando ogni suo vettore si spezza in un solo modo (@def:direct-sum-two). Il criterio era $U \cap W = \{0\}$ (@thm:direct-sum-criterion). Un operatore con tre autovalori scompone lo spazio in tre autospazi, e una forma di Jordan può richiedere molti più pezzi. Quindi abbiamo bisogno di somme dirette di un numero qualsiasi di sottospazi. In tutto questo capitolo, $V$ è uno spazio vettoriale su un campo $F$.

::: definition def:inv-direct-sum-family (Somma diretta di sottospazi)
Siano $V_1, \dots, V_k$ sottospazi di $V$. La loro somma $V_1 + \dots + V_k$ è l'insieme di tutti i vettori $v_1 + \dots + v_k$ con $v_j$ in $V_j$ per ogni $j$. La somma è una **somma diretta di sottospazi** quando ogni suo vettore si può scrivere come $v_1 + \dots + v_k$, con $v_j$ in $V_j$, in un solo modo. Allora scriviamo la somma come $V_1 \oplus \dots \oplus V_k$ e chiamiamo $v_j$ la componente del vettore in $V_j$.
:::

::: lean def:inv-direct-sum-family
:::

La somma è un sottospazio: contiene $0 = 0 + \dots + 0$, e le somme e i multipli di vettori di questa forma hanno la stessa forma. Per $k = 2$ la definizione è la somma diretta di A1. Il teorema seguente dà cinque criteri per verificare una somma. Il terzo è il criterio di A1, applicato a un sottospazio alla volta.

::: theorem thm:inv-direct-sum-many (Criteri per una somma diretta)
Siano $V_1, \dots, V_k$ sottospazi di $V$ e sia $S = V_1 + \dots + V_k$. Le affermazioni seguenti sono equivalenti:

1. la somma è diretta;
2. se $v_1 + \dots + v_k = 0$ con $v_j$ in $V_j$, allora $v_j = 0$ per ogni $j$;
3. $V_j \cap (V_1 + \dots + V_{j-1}) = \{0\}$ per $j = 2, \dots, k$.

Quando ogni $V_j$ è di dimensione finita, sono equivalenti anche a:

4. $\dim S = \dim V_1 + \dots + \dim V_k$;
5. se $\mathcal{B}_j$ è una base di $V_j$ per ogni $j$, la lista $\mathcal{B}_1, \dots, \mathcal{B}_k$ ottenuta accostandole è una base di $S$.
:::

::: proof
1 implica 2: il vettore nullo ha la decomposizione $0 + \dots + 0$ e per 1 non ne ha un'altra. 2 implica 1: se $v_1 + \dots + v_k = w_1 + \dots + w_k$ con $v_j, w_j$ in $V_j$, allora $(v_1 - w_1) + \dots + (v_k - w_k) = 0$, quindi $v_j = w_j$ per ogni $j$.

2 implica 3: sia $v$ in $V_j$ e anche $v = v_1 + \dots + v_{j-1}$ con $v_i$ in $V_i$. Allora $v_1 + \dots + v_{j-1} + (-v) + 0 + \dots + 0 = 0$, quindi tutte le parti sono $0$ e $v = 0$. 3 implica 2: supponi $v_1 + \dots + v_k = 0$ con i $v_j$ non tutti uguali a $0$. Sia $j$ l'indice più grande con $v_j \neq 0$. Allora $j \geq 2$, perché $j = 1$ darebbe $v_1 = 0$. Il vettore $v_j = -(v_1 + \dots + v_{j-1})$ è un vettore non nullo di $V_j \cap (V_1 + \dots + V_{j-1})$, in contraddizione con 3.

2 dà 5: la lista unita genera $S$, perché ogni $v_j$ è una combinazione di $\mathcal{B}_j$. Prendiamo una combinazione della lista unita che sia $0$, e sia $w_j$ la sua parte con i vettori di $\mathcal{B}_j$. Allora $w_1 + \dots + w_k = 0$ con $w_j$ in $V_j$, quindi ogni $w_j = 0$ per 2. La lista $\mathcal{B}_j$ è linearmente indipendente, quindi i coefficienti di $w_j$ sono $0$. 5 dà 2: se $v_1 + \dots + v_k = 0$, scriviamo ogni $v_j$ nella base $\mathcal{B}_j$. Questa è una combinazione della lista unita che è $0$, quindi tutti i suoi coefficienti sono $0$, e ogni $v_j = 0$.

5 e 4: la lista unita genera $S$ e ha $\dim V_1 + \dots + \dim V_k$ vettori. Una lista di generatori di $S$ è una base esattamente quando la sua lunghezza è $\dim S$ (A1, il @thm:basis-exists e il @cor:n-vectors-basis). Quindi 5 vale esattamente quando vale 4.
:::

::: lean thm:inv-direct-sum-many
:::

::: example ex:inv-three-lines-direct (Tre rette nello spazio)
Siano $V_1$, $V_2$ e $V_3$ le rette di $\mathbb{R}^3$ per $(1, 0, 0)$, $(1, 1, 0)$ e $(1, 1, 1)$. I tre vettori sono le colonne di una matrice triangolare superiore con determinante $1$, quindi formano una base. Per il criterio 5, $\mathbb{R}^3 = V_1 \oplus V_2 \oplus V_3$. Per decomporre $v = (2, 3, 5)$, risolvi $a(1, 0, 0) + b(1, 1, 0) + c(1, 1, 1) = v$ dal basso verso l'alto: $c = 5$, $b = -2$ e $a = -1$. Le componenti sono $(-1, 0, 0)$, $(-2, -2, 0)$ e $(5, 5, 5)$.
:::

::: pitfall pit:inv-pairwise (Le coppie non bastano)
Con più di due sottospazi, $V_i \cap V_j = \{0\}$ per ogni coppia $i \neq j$ non rende la somma diretta. Tre rette distinte passanti per $0$ in $\mathbb{R}^2$ si incontrano a coppie solo in $0$, ma la loro somma è il piano, di dimensione $2 < 1 + 1 + 1$ (A1, il @pit:three-lines). Il criterio 3 confronta ogni sottospazio con la somma di tutti quelli precedenti, non con ciascuno di essi singolarmente.
:::

La @fig:inv-direct-sum-lines mostra il caso $k = 2$ nel piano. Due rette distinte $U$ e $W$ per $0$ danno $\mathbb{R}^2 = U \oplus W$, e le componenti di un vettore sono i lati di un parallelogramma.

::: figure fig:inv-direct-sum-lines {fig=a2-inv-direct-sum-lines width=0.6}
Il piano è la somma diretta delle rette $U$ e $W$. Il vettore $v = (4, 3)$ si spezza in un solo modo come $u + w$, con $u = (3, 1)$ su $U$ e $w = (1, 2)$ su $W$.
:::

Finora i sottospazi vivevano in uno stesso spazio $V$. Possiamo anche partire da spazi che non hanno nulla in comune e costruire uno spazio che contiene una copia di ciascuno.

::: definition def:inv-external-direct-sum (Somma diretta esterna)
Siano $V_1, \dots, V_k$ spazi vettoriali su $F$. La loro **somma diretta esterna** $V_1 \oplus \dots \oplus V_k$ è l'insieme delle liste $(v_1, \dots, v_k)$ con $v_j$ in $V_j$, con la somma e i multipli presi elemento per elemento.
:::

::: lean def:inv-external-direct-sum
:::

Ogni regola di uno spazio vettoriale vale elemento per elemento, quindi la somma diretta esterna è uno spazio vettoriale, con elemento nullo $(0, \dots, 0)$. Lo spazio $F^n$ è la somma diretta esterna di $n$ copie di $F$. Se $\mathcal{B}_j$ è una base di $V_j$, le liste con un elemento in $\mathcal{B}_j$ e tutti gli altri elementi uguali a $0$ formano una base. Quindi la dimensione è $\dim V_1 + \dots + \dim V_k$.

::: proposition prop:inv-internal-external (Somme interna ed esterna)
Siano $V_1, \dots, V_k$ sottospazi di $V$. L'applicazione $\sigma(v_1, \dots, v_k) = v_1 + \dots + v_k$ dalla somma diretta esterna a $V$ è lineare e la sua immagine è $V_1 + \dots + V_k$. È iniettiva esattamente quando la somma $V_1 + \dots + V_k$ è diretta.
:::

::: proof
L'applicazione è lineare perché lo è la somma in $V$. La sua immagine è l'insieme di tutte le somme $v_1 + \dots + v_k$. Il suo nucleo è l'insieme delle liste con $v_1 + \dots + v_k = 0$. Un'applicazione lineare è iniettiva esattamente quando il suo nucleo è $\{0\}$, e il nucleo è $\{0\}$ esattamente quando vale il criterio 2.
:::

::: lean prop:inv-internal-external
:::

Quindi una somma diretta di sottospazi è una copia della somma diretta esterna, tramite l'applicazione $\sigma$. Ecco perché entrambe usano lo stesso simbolo $\oplus$. Nel resto del libro, il contesto indica quale delle due intendiamo.

::: example ex:inv-eigenspace-sum (Autospazi)
Sia $T$ un operatore su uno spazio $V$ di dimensione finita, con autovalori distinti $\lambda_1, \dots, \lambda_k$ e autospazi $E_1, \dots, E_k$. Le basi degli autospazi, messe insieme, sono linearmente indipendenti (A1, la @prop:eig-union-independent; la dimostrazione vale su qualsiasi campo). Per il criterio 5, la somma $E_1 + \dots + E_k$ è diretta. Il @thm:diagonalizable-criterion dice che $T$ è diagonalizzabile esattamente quando $\dim E_1 + \dots + \dim E_k = \dim V$. Per il criterio 4, questo significa
$$ V = E_1 \oplus E_2 \oplus \dots \oplus E_k . $$
:::

::: check chk:inv-direct-sums
Lo spazio $\mathbb{R}^3$ è la somma diretta delle rette per $(1, 0, 0)$, $(0, 1, 0)$ e $(1, 1, 0)$? Quale criterio del @thm:inv-direct-sum-many non è soddisfatto?
:::
