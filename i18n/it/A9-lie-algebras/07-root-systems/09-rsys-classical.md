---
title: I sistemi di radici classici
source: content/A9-lie-algebras/07-root-systems/09-rsys-classical.md
source_hash: "dca432d9"
translator: agent
reviewed_by: ""
---

Il rango $2$ ha quattro sistemi di radici. In ogni rango $n \geq 1$ esistono sistemi che provengono da vettori a coordinate intere, e appartengono alle algebre classiche.

## Quattro serie

::: proposition prop:rsys-classical (I sistemi di radici $A_n$, $B_n$, $C_n$, $D_n$) {lean="none: Mathlib does not construct the root systems of types A, B, C and D"}
Sia $E = \mathbb{R}^n$ per i tipi $B_n$, $C_n$ e $D_n$. Per $A_n$ sia $E$ lo spazio dei vettori in $\mathbb{R}^{n+1}$ con somma delle coordinate uguale a $0$. I seguenti insiemi sono sistemi di radici di rango $n$ con le basi date. Negli elenchi $i \neq j$, e tutte le combinazioni di segni sono ammesse.

| Tipo | Radici | Numero | Base |
| --- | --- | --- | --- |
| $A_n$, $n \geq 1$ | $\varepsilon_i - \varepsilon_j$ | $n(n + 1)$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_n - \varepsilon_{n+1}$ |
| $B_n$, $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$ e $\pm\varepsilon_i$ | $2n^2$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, \varepsilon_n$ |
| $C_n$, $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$ e $\pm2\varepsilon_i$ | $2n^2$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, 2\varepsilon_n$ |
| $D_n$, $n \geq 2$ | $\pm\varepsilon_i \pm \varepsilon_j$ | $2n(n - 1)$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, \varepsilon_{n-1} + \varepsilon_n$ |

Il duale di $B_n$ è $C_n$, e il duale di $C_n$ è $B_n$. Tutti questi sistemi di radici sono irriducibili tranne $D_2$, che è $A_1 \times A_1$.
:::

::: proof
*Le basi.* In ogni riga la base data ha $n$ elementi. Scriviamo ogni radice, o il suo opposto, come combinazione di essi con coefficienti interi $\geq 0$. Per $i < j$,
$$ \varepsilon_i - \varepsilon_j = (\varepsilon_i - \varepsilon_{i+1}) + \dots + (\varepsilon_{j-1} - \varepsilon_j) . $$ {#eq:rsys-sum-of-simple}
Questo basta per $A_n$. Per $B_n$ si ha $\varepsilon_i = (\varepsilon_i - \varepsilon_n) + \varepsilon_n$ e $\varepsilon_i + \varepsilon_j$ è la somma di $\varepsilon_i$ e $\varepsilon_j$. Per $C_n$ si ha $2\varepsilon_i = 2(\varepsilon_i - \varepsilon_n) + 2\varepsilon_n$ e $\varepsilon_i + \varepsilon_j = (\varepsilon_i - \varepsilon_j) + 2\varepsilon_j$. Per $D_n$ e $i < j < n$ si ha $\varepsilon_i + \varepsilon_j = (\varepsilon_i - \varepsilon_{n-1}) + (\varepsilon_j - \varepsilon_n) + (\varepsilon_{n-1} + \varepsilon_n)$. Per $i < n - 1$ si ha $\varepsilon_i + \varepsilon_n = (\varepsilon_i - \varepsilon_{n-1}) + (\varepsilon_{n-1} + \varepsilon_n)$. Le differenze $\varepsilon_i - \varepsilon_i$ in queste formule sono $0$. Questo dimostra (B2). Ogni insieme di radici genera $E$: in $A_n$ un vettore $v$ con somma delle coordinate uguale a $0$ è $\sum_{i=1}^n (v_1 + \dots + v_i)(\varepsilon_i - \varepsilon_{i+1})$, e negli altri tipi $E$ è il sottospazio generato dai $\varepsilon_i$, che sono combinazioni di radici. Quindi $n$ vettori generano $E$ con $\dim E = n$, e (B1) è verificato.

*Gli assiomi per $A_n$, $B_n$ e $D_n$.* Sia $M$ l'insieme dei vettori di $E$ a coordinate intere. Un vettore di $M$ con $(v, v) = 2$ ha due coordinate uguali a $\pm1$ e le altre nulle, e uno con $(v, v) = 1$ ha una coordinata uguale a $\pm1$. Quindi
$$ A_n, D_n = \{v \in M : (v, v) = 2\}, \qquad B_n = \{v \in M : (v, v) \in \{1, 2\}\} . $$ {#eq:rsys-short-vectors}
Questi insiemi sono finiti e non contengono $0$, e generano $E$. Per due vettori di questo tipo, $(\beta, \alpha)$ è un intero e $(\alpha, \alpha)$ vale $1$ o $2$, quindi $\langle\beta, \alpha\rangle = 2(\beta, \alpha)/(\alpha, \alpha) \in \mathbb{Z}$. Questo è (R4). Quindi $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$ appartiene a $M$ e ha la stessa lunghezza di $\beta$, e (R3) è verificato. Se $\alpha$ e $c\alpha$ appartengono entrambi all'insieme, le loro coordinate non nulle sono $\pm1$, quindi $c = \pm1$. Questo è (R2).

*$C_n$ e dualità.* In $B_n$ la coradice di $\pm\varepsilon_i$ è $\pm2\varepsilon_i$, e la coradice di $\pm\varepsilon_i \pm \varepsilon_j$ è lo stesso vettore. Quindi $B_n^\vee = C_n$. Per la @prop:rsys-dual, $C_n$ è un sistema di radici e $C_n^\vee = B_n$.

*I numeri.* Esistono $(n + 1)n$ coppie ordinate $i \neq j$ in $A_n$. Esistono $\tfrac12n(n - 1)$ insiemi $\{i, j\}$ con quattro scelte di segni, quindi $D_n$ ha $2n(n - 1)$ radici. Per $B_n$ e $C_n$ aggiungiamo $2n$ e otteniamo $2n^2$.

*Irriducibilità.* Usiamo la @prop:rsys-irreducible-base. In $A_n$, $B_n$ e $C_n$ ogni elemento della base non è ortogonale al successivo. Quindi se $\Delta$ è l'unione di due sottoinsiemi ortogonali, tutto $\Delta$ appartiene a uno di essi e l'altro è vuoto. In $D_n$ con $n \geq 3$ vale lo stesso per i primi $n - 1$ elementi, e $\varepsilon_{n-1} + \varepsilon_n$ non è ortogonale a $\varepsilon_{n-2} - \varepsilon_{n-1}$. In $D_2$ i due elementi della base sono ortogonali.
:::

## Le algebre classiche ancora una volta

Per la @prop:rtsp-classical-roots e l'@eq:rtsp-classical-form, le radici di $\mathfrak{so}_{2n+1}$, $\mathfrak{sp}_{2n}$ e $\mathfrak{so}_{2n}$ sono questi vettori, e il prodotto scalare è un multiplo di quello standard. Quindi i loro sistemi di radici sono $B_n$, $C_n$ e $D_n$. Per $\mathfrak{sl}_{n+1}$ la formula dell'@ex:rtsp-hexagon dà $t_{\varepsilon_i - \varepsilon_j} = \tfrac{1}{2(n + 1)}(E_{ii} - E_{jj})$. Quindi il prodotto scalare di due radici è $\tfrac{1}{2(n+1)}$ volte quello standard, e il sistema di radici è $A_n$. Tranne $\mathfrak{so}_2$, queste algebre sono semisemplici (@ex:kill-semisimple). Per il @thm:rsys-simple-irreducible le algebre $\mathfrak{sl}_{n+1}$, $\mathfrak{so}_{2n+1}$ e $\mathfrak{sp}_{2n}$ con $n \geq 1$, e $\mathfrak{so}_{2n}$ con $n \geq 3$, sono semplici.

Nei ranghi bassi alcuni nomi coincidono. $A_1$, $B_1$ e $C_1$ sono isomorfi, e così pure $B_2$ e $C_2$ per il @thm:rsys-rank-two. Anche $A_3$ e $D_3$ sono isomorfi (@exr:rsys-a3-d3).

::: example ex:rsys-rank-three (Tre dimensioni)
Il sistema di radici $A_3$ ha $12$ radici, tutte della stessa lunghezza. Nelle coordinate di $D_3$ sono i vettori $\pm\varepsilon_i \pm \varepsilon_j$ in $\mathbb{R}^3$. Sono i punti medi dei $12$ spigoli di un cubo con vertici $(\pm1, \pm1, \pm1)$. Sono i vertici di un solido con $8$ triangoli e $6$ quadrati, il cubottaedro (@fig:rsys-a3).

Gli spigoli sono le coppie di radici con angolo $60^\circ$, quindi con prodotto scalare $1$. Queste radici hanno in comune una coordinata non nulla, e le loro altre coordinate non nulle si trovano in posizioni diverse. Le tre radici $\varepsilon_1 + \varepsilon_2$, $\varepsilon_1 + \varepsilon_3$, $\varepsilon_2 + \varepsilon_3$ formano un triangolo nel vertice $(1, 1, 1)$ del cubo. Le quattro radici $\varepsilon_1 \pm \varepsilon_2$, $\varepsilon_1 \pm \varepsilon_3$ formano un quadrato sulla faccia $x_1 = 1$. Gli altri vertici e facce danno gli altri triangoli e quadrati. Ogni spigolo appartiene a un triangolo e a un quadrato, quindi ci sono $8 \cdot 3 = 6 \cdot 4 = 24$ spigoli.

Se si aggiungono i sei vettori $\pm\varepsilon_i$, i centri delle facce del cubo, si ottengono le $18$ radici di $B_3$ (@fig:rsys-b3).
:::

::: figure fig:rsys-a3 {fig=a9-rsys-a3 width=0.55}
Le $12$ radici di $A_3$ nelle coordinate di $D_3$. Sono i vertici di un cubottaedro, con i suoi spigoli in grigio. La base $\alpha_1 = \varepsilon_2 - \varepsilon_3$, $\alpha_2 = \varepsilon_1 - \varepsilon_2$, $\alpha_3 = \varepsilon_2 + \varepsilon_3$ dell'@exr:rsys-a3-d3 è disegnata a colori.
:::

::: figure fig:rsys-b3 {fig=a9-rsys-b3 width=0.55}
Le $18$ radici di $B_3$: le $12$ radici lunghe puntano ai punti medi degli spigoli del cubo, e le $6$ radici corte, in colore, puntano ai centri delle sue facce.
:::

Esistono altri cinque sistemi di radici irriducibili. $G_2$ è uno di essi. Gli altri portano i nomi $F_4$, $E_6$, $E_7$ ed $E_8$, con $48$, $72$, $126$ e $240$ radici. Il Capitolo 9 li costruisce e dimostra che l'elenco è completo.

::: check chk:rsys-classical
1. Trova le radici positive di $B_3$ rispetto alla base della @prop:rsys-classical, e l'altezza di $\varepsilon_1 + \varepsilon_2$.
2. Quante radici hanno $B_4$, $C_4$ e $D_4$? Quante delle radici di $C_4$ sono lunghe?
3. Perché $B_n$ per $n \geq 2$ non è uguale al proprio duale, e perché $B_3$ e $C_3$ non sono isomorfi?
:::
