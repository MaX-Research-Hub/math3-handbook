---
title: La tabella di S4
source: content/A8-representations-of-finite-groups/04-character-tables/01-ctab-opening.md
source_hash: "afd0724e"
translator: agent
reviewed_by: ""
---

## La tabella di un gruppo

Sia $G$ un gruppo finito con classi di coniugio $C_1, \dots, C_r$, e scegliamo $g_i \in C_i$. Per il @thm:chor-basis, $G$ ha esattamente $r$ caratteri irriducibili $\chi_1, \dots, \chi_r$. Un carattere è costante su ogni classe, quindi i suoi valori in $g_1, \dots, g_r$ contengono tutte le informazioni su di esso.

::: definition def:ctab-table (Tabella dei caratteri)
La **tabella dei caratteri** di $G$ è la matrice $X$, di tipo $r \times r$, con elementi $X_{ij} = \chi_i(g_j)$. Le sue righe sono i caratteri irriducibili e le sue colonne sono le classi. Poniamo $\chi_1 = 1$ e $C_1 = \{1\}$, così la prima riga è formata tutta da $1$ e la prima colonna contiene i gradi. Le dimensioni delle classi sono scritte sopra o sotto le colonne.
:::

::: lean def:ctab-table
:::

La tabella dipende dall'ordine delle righe e delle colonne, e da nient'altro. Ogni riga è una funzione sulle classi, e la scelta di $g_i$ in $C_i$ non la cambia. Consideriamo uguali due tabelle quando una permutazione delle righe e una permutazione delle colonne trasformano una nell'altra, e la permutazione delle colonne conserva le dimensioni delle classi.

## Le classi di S4

Due permutazioni sono coniugate in $S_n$ esattamente quando hanno lo stesso tipo di ciclo (@thm:alt-conjugacy). Quindi $S_4$ ha cinque classi, una per ogni partizione di $4$. La @prop:alt-class-size dà le loro dimensioni.

| tipo di ciclo | $1^4$ | $2\,1^2$ | $2^2$ | $3\,1$ | $4$ |
|---|---|---|---|---|---|
| elemento | $1$ | $(1\ 2)$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 2\ 3\ 4)$ |
| dimensione della classe | $1$ | $6$ | $3$ | $8$ | $6$ |

Le dimensioni sommano a $24$. Quindi $S_4$ ha cinque caratteri irriducibili, e per il @cor:chor-sum-squares i quadrati dei loro gradi sommano a $24$.

## La tabella riga per riga

Troviamo le righe senza un elenco di rappresentazioni, a partire da tre fonti: caratteri che sappiamo scrivere esplicitamente, il criterio $\langle \chi, \chi \rangle = 1$ del @thm:chor-irreducibility, e il carattere regolare.

Le prime due righe sono i caratteri lineari $1$ e $\operatorname{sgn}$. Per il terzo, sia $\pi$ il numero di punti fissi di una permutazione su $\{1, 2, 3, 4\}$. Sulle cinque classi, $\pi$ assume i valori $4, 2, 0, 1, 0$. Allora $\chi_3 = \pi - 1$ assume i valori $3, 1, -1, 0, -1$, e
$$ \langle \chi_3, \chi_3 \rangle = \frac{1}{24}\left(9 + 6 \cdot 1 + 3 \cdot 1 + 8 \cdot 0 + 6 \cdot 1\right) = 1 . $$
Quindi $\chi_3$ è irriducibile. Il prodotto $\chi_3' = \operatorname{sgn} \cdot \chi_3$ è il carattere del prodotto tensoriale con il segno, per la @prop:chor-constructions. Assume i valori $3, -1, -1, 0, 1$. La sua norma è $1$ per la stessa somma, e differisce da $\chi_3$, quindi è un quarto carattere irriducibile.

I gradi finora sono $1, 1, 3, 3$, e $1 + 1 + 9 + 9 = 20$. Il quinto carattere $\chi_2$ ha grado $d$ con $d^2 = 24 - 20 = 4$, quindi $d = 2$. Per i suoi valori usiamo il carattere regolare. Per il @cor:chor-regular, $\sum_\chi \chi(1)\chi(g) = 0$ per ogni $g \ne 1$. Risolvendo rispetto al termine mancante, si ottiene
$$ \chi_2(g) = -\tfrac{1}{2}\left(1 + \operatorname{sgn}(g) + 3\chi_3(g) + 3\chi_3'(g)\right) \qquad (g \ne 1) . $$
In $(1\ 2)$ ciò dà $-\frac{1}{2}(1 - 1 + 3 - 3) = 0$. In $(1\ 2)(3\ 4)$ dà $-\frac{1}{2}(1 + 1 - 3 - 3) = 2$. In $(1\ 2\ 3)$ dà $-\frac{1}{2}(1 + 1) = -1$, e in $(1\ 2\ 3\ 4)$ dà $-\frac{1}{2}(1 - 1 - 3 + 3) = 0$. Quindi $\chi_2$ assume i valori $2, 0, 2, -1, 0$.

| | $1$ | $(1\ 2)$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 2\ 3\ 4)$ |
|---|---|---|---|---|---|
| dimensione | $1$ | $6$ | $3$ | $8$ | $6$ |
| $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\operatorname{sgn}$ | $1$ | $-1$ | $1$ | $1$ | $-1$ |
| $\chi_2$ | $2$ | $0$ | $2$ | $-1$ | $0$ |
| $\chi_3$ | $3$ | $1$ | $-1$ | $0$ | $-1$ |
| $\chi_3'$ | $3$ | $-1$ | $-1$ | $0$ | $1$ |

Questa è la tabella della Sezione 3.4. Lì $\chi_2$ derivava dal piano del triangolo e dall'applicazione $S_4 \to S_3$, e qui deriva dalle altre righe. Il cubo della @fig:ctab-opening dà la riga $\chi_3'$. Un mezzo giro attorno a un asse per una faccia ha traccia $-1$, un quarto di giro ha traccia $1$, e un terzo di giro attorno a una diagonale ha traccia $0$.

## Cosa vogliamo leggere

Ogni elemento della tabella è reale. Ogni permutazione è coniugata alla sua inversa, poiché entrambe hanno lo stesso tipo di ciclo, quindi $\chi(g) = \chi(g^{-1}) = \overline{\chi(g)}$ per la @prop:chor-basic. Gli elementi reali non sono per forza interi. Ogni elemento di $A_5$ è anch'esso coniugato alla sua inversa, e la tabella di $A_5$ nella Sezione 4.5 ha l'elemento $(1 + \sqrt{5})/2$. La tabella di $A_4$ nella Sezione 4.4 ha elementi non reali.

Il resto di questo capitolo esplora cosa ci dice ancora la tabella. Le righe danno già i gradi, e quindi l'ordine $24 = \sum \chi(1)^2$. La Sezione 4.2 legge le dimensioni delle classi dalle colonne. La Sezione 4.3 legge i sottogruppi normali $1 \subset V_4 \subset A_4 \subset S_4$ dalle righe.

::: check chk:ctab-opening
1. Calcola $\langle \chi_2, \chi_3 \rangle$ dalla tabella.
2. Dimostra che $\operatorname{sgn} \cdot \chi_2 = \chi_2$.
3. Quali righe assumono il valore $\chi(1)$ in $(1\ 2)(3\ 4)$?
:::
