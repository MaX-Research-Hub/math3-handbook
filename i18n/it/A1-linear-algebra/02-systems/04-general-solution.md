---
title: Insiemi delle soluzioni
source: content/A1-linear-algebra/02-systems/04-general-solution.md
source_hash: "101bb488"
translator: agent
reviewed_by: ""
---

Due piani nello spazio che non sono paralleli si incontrano secondo una retta. Prendi i piani $x + y + z = 3$ e $x - y + 3z = 1$ e riduci per righe la loro matrice completa. Il passo $R_2 \to R_2 - R_1$ dà la riga $(0, -2, 2, -2)$, il passo $R_2 \to -\frac{1}{2}R_2$ la trasforma in $(0, 1, -1, 1)$ e $R_1 \to R_1 - R_2$ azzera la seconda colonna:

$$ \left[\begin{array}{rrr|r} 1 & 1 & 1 & 3 \\ 1 & -1 & 3 & 1 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 1 & 3 \\ 0 & -2 & 2 & -2 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 0 & 2 & 2 \\ 0 & 1 & -1 & 1 \end{array}\right]. $$

Le variabili pivot sono $x$ e $y$, mentre $z$ è libera. Le righe dicono che $x = 2 - 2z$ e $y = 1 + z$, quindi le soluzioni sono i punti

$$ \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} 2 - 2z \\ 1 + z \\ z \end{bmatrix} = \begin{bmatrix} 2 \\ 1 \\ 0 \end{bmatrix} + z \begin{bmatrix} -2 \\ 1 \\ 1 \end{bmatrix}, \qquad z \in \mathbb{R}. $$ {#eq:line-of-solutions}

Questa è la forma parametrica di una retta, con la variabile libera come parametro. La @fig:free-variable-line disegna i due piani e segna alcuni punti della retta. Il punto $(2, 1, 0)$ deriva da $z = 0$, e il vettore $(-2, 1, 1)$ indica la direzione della retta. Quel vettore è la soluzione speciale del sistema omogeneo $x + y + z = 0$, $x - y + 3z = 0$. Questa sezione mostra che ogni insieme delle soluzioni ha la forma dell'@eq:line-of-solutions: una soluzione, più tutte le soluzioni del sistema omogeneo.

::: figure fig:free-variable-line {fig=a1-free-variable-line width=0.5}
I piani $x + y + z = 3$ e $x - y + 3z = 1$ si intersecano lungo la retta dei punti $(2 - 2z, 1 + z, z)$. Ciascun valore della variabile libera $z$ dà un punto della retta.
:::

## Quando esiste una soluzione

Un sistema lineare è **compatibile** se ha almeno una soluzione, ed è incompatibile se non ne ha nessuna. La riduzione per righe ci dice quale dei due casi si verifica. Cambia l'ultimo termine noto dell'@eq:free-example da 5 a 6 e ripeti i passi dell'@ex:gauss-jordan:

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 2 & 6 & 1 & 7 & 4 \\ 1 & 3 & 2 & 8 & 6 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 2 & 6 & 5 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 0 & 0 & 1 \end{array}\right]. $$

L'ultima riga corrisponde all'equazione $0x_1 + 0x_2 + 0x_3 + 0x_4 = 1$, cioè $0 = 1$. Nessuna scelta delle incognite la soddisfa, quindi l'ultimo sistema non ha soluzioni e, per il @thm:row-operations-preserve, nemmeno il primo ne ha. Nell'immagine per righe, il terzo piano non incontra la retta comune ai primi due. Gauss-Jordan potrebbe continuare e usare questa riga per azzerare l'ultima colonna sopra di essa, ma la risposta c'è già: l'ultima colonna della matrice completa ha un pivot.

Una riga $(0, \dots, 0 \mid c)$ con $c \neq 0$ è l'unico modo perché un sistema non sia compatibile. Una riga nulla $(0, \dots, 0 \mid 0)$ non crea problemi; corrisponde all'equazione $0 = 0$.

::: corollary cor:consistency (Compatibilità)
Il sistema $A\mathbf{x} = \mathbf{b}$ ha una soluzione se e solo se $\operatorname{rank} [A \mid \mathbf{b}] = \operatorname{rank} A$.
:::

::: proof
Sia $A$ una matrice $m \times n$ e sia $[R \mid \mathbf{c}] = \operatorname{rref}([A \mid \mathbf{b}])$. Rimuovere l'ultima colonna da una matrice in forma a scala ridotta lascia una matrice in forma a scala ridotta, e le operazioni per righe che trasformano $[A \mid \mathbf{b}]$ in $[R \mid \mathbf{c}]$ trasformano $A$ in $R$. Per il @thm:rref-unique, $R = \operatorname{rref}(A)$. Quindi i pivot di $[A \mid \mathbf{b}]$ sono i pivot di $A$, più un altro se l'ultima colonna è una colonna pivot.

Se l'ultima colonna è una colonna pivot, il suo pivot è l'elemento principale di una riga $(0, \dots, 0 \mid 1)$, il sistema $R\mathbf{x} = \mathbf{c}$ contiene l'equazione $0 = 1$ e non ha soluzioni, e $\operatorname{rank} [A \mid \mathbf{b}] = \operatorname{rank} A + 1$. Se non lo è, i due ranghi sono uguali. Allora $R$ ha i pivot nelle righe da $1$ a $r$ e nelle colonne $p_1, \dots, p_r$. Inoltre $c_{r+1}, \dots, c_m$ sono nulle, perché un valore non nullo darebbe un pivot nell'ultima colonna. Poniamo a 0 tutte le variabili libere e poniamo $x_{p_i} = c_i$ per $i = 1, \dots, r$. La riga $i \le r$ di $R\mathbf{x}$ diventa allora $x_{p_i} = c_i$, mentre le altre righe danno $0 = 0$, quindi $\mathbf{x}$ risolve $R\mathbf{x} = \mathbf{c}$. In entrambi i casi, il @thm:row-operations-preserve riporta la soluzione a $A\mathbf{x} = \mathbf{b}$.
:::

L'immagine per colonne dice la stessa cosa in un altro modo. $A\mathbf{x}$ è una combinazione delle colonne di $A$, quindi il sistema ha una soluzione esattamente quando $\mathbf{b}$ è una combinazione delle colonne. Prendi $A = \left[\begin{smallmatrix} 1 & 2 \\ 2 & 4 \end{smallmatrix}\right]$. Le sue colonne $\mathbf{a}_1 = (1, 2)$ e $\mathbf{a}_2 = (2, 4)$ stanno su una stessa retta per l'origine, e ogni loro combinazione resta su quella retta, come mostra la @fig:consistency-column. Il termine noto $\mathbf{b} = (3, 6)$ sta sulla retta, e $[A \mid \mathbf{b}]$ si riduce a $\left[\begin{smallmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \end{smallmatrix}\right]$, di rango 1, che è il rango di $A$. Il termine noto $\mathbf{b}' = (4, 3)$ non sta sulla retta, e $R_2 \to R_2 - 2R_1$ trasforma $[A \mid \mathbf{b}']$ in $\left[\begin{smallmatrix} 1 & 2 & 4 \\ 0 & 0 & -5 \end{smallmatrix}\right]$, di rango 2.

::: figure fig:consistency-column {fig=a1-consistency-column width=0.5}
L'immagine per colonne di un sistema compatibile e di uno incompatibile con la stessa matrice. Le colonne $\mathbf{a}_1 = (1, 2)$ e $\mathbf{a}_2 = (2, 4)$ stanno su una retta, e ci stanno anche tutte le loro combinazioni. $A\mathbf{x} = \mathbf{b}$ ha soluzioni per $\mathbf{b} = (3, 6)$, che sta sulla retta, e non ne ha per $\mathbf{b}' = (4, 3)$, che non ci sta.
:::

## Una soluzione più le soluzioni dell'omogeneo

Quando un sistema è compatibile, una qualsiasi delle sue soluzioni è una **soluzione particolare**, solitamente indicata con $\mathbf{x}_p$. La dimostrazione del @cor:consistency ne costruisce una: poni a 0 le variabili libere e leggi le variabili pivot dall'ultima colonna. Per la retta dell'@eq:line-of-solutions questo dà $\mathbf{x}_p = (2, 1, 0)$. Nulla però la rende migliore delle altre; $(0, 2, 1)$ è una soluzione particolare dello stesso sistema, come puoi verificare in entrambe le equazioni.

::: theorem thm:solution-structure (Struttura dell'insieme delle soluzioni)
Sia $\mathbf{x}_p$ una soluzione di $A\mathbf{x} = \mathbf{b}$. Allora le soluzioni di $A\mathbf{x} = \mathbf{b}$ sono esattamente i vettori $\mathbf{x}_p + \mathbf{x}_h$, dove $\mathbf{x}_h$ è una soluzione di $A\mathbf{x} = \mathbf{0}$.
:::

::: proof
Se $A\mathbf{x}_h = \mathbf{0}$, allora $A(\mathbf{x}_p + \mathbf{x}_h) = A\mathbf{x}_p + A\mathbf{x}_h = \mathbf{b} + \mathbf{0} = \mathbf{b}$ per la @prop:mulvec-linear, quindi $\mathbf{x}_p + \mathbf{x}_h$ è una soluzione. Viceversa, se $A\mathbf{x} = \mathbf{b}$, poniamo $\mathbf{x}_h = \mathbf{x} - \mathbf{x}_p$. Allora $A\mathbf{x}_h = A\mathbf{x} - A\mathbf{x}_p = \mathbf{b} - \mathbf{b} = \mathbf{0}$, e $\mathbf{x} = \mathbf{x}_p + \mathbf{x}_h$.
:::

Insieme al @thm:rank-nullity, questo dà la **soluzione generale** di un sistema compatibile: una soluzione particolare più ogni combinazione delle soluzioni speciali,

$$ \mathbf{x} = \mathbf{x}_p + c_1\mathbf{s}_1 + \dots + c_k\mathbf{s}_k, \qquad c_1, \dots, c_k \in \mathbb{R}, $$ {#eq:general-solution}

con $k = n - \operatorname{rank} A$. Per l'@eq:free-example, la soluzione particolare con le variabili libere nulle è $\mathbf{x}_p = (1, 0, 2, 0)$, e le soluzioni speciali le abbiamo trovate nella @sec:row-reduction:

$$ \mathbf{x} = \begin{bmatrix} 1 \\ 0 \\ 2 \\ 0 \end{bmatrix} + x_2 \begin{bmatrix} -3 \\ 1 \\ 0 \\ 0 \end{bmatrix} + x_4 \begin{bmatrix} -2 \\ 0 \\ -3 \\ 1 \end{bmatrix}. $$

Leggendola elemento per elemento si ritrova $x_1 = 1 - 3x_2 - 2x_4$ e $x_3 = 2 - 3x_4$. La soluzione generale contiene le stesse informazioni della forma ridotta, disposte in modo che la loro struttura sia evidente: l'insieme delle soluzioni è l'insieme delle soluzioni del sistema omogeneo, traslato di $\mathbf{x}_p$.

La @fig:particular-plus-null mostra il caso più semplice, un'equazione in due incognite. Le soluzioni di $x + 2y = 0$ formano una retta per l'origine, le combinazioni di $\mathbf{s} = (-2, 1)$. Le soluzioni di $x + 2y = 4$ formano la retta parallela passante per $\mathbf{x}_p = (4, 0)$. Ciascun suo punto è $\mathbf{x}_p + c\mathbf{s}$; il punto $(0, 2)$ è $\mathbf{x}_p + 2\mathbf{s}$.

::: figure fig:particular-plus-null {fig=a1-particular-plus-null width=0.5}
Le soluzioni di $x + 2y = 4$ sono le soluzioni di $x + 2y = 0$ traslate della soluzione particolare $\mathbf{x}_p = (4, 0)$. Ogni soluzione è $\mathbf{x}_p + c\mathbf{s}$ con $\mathbf{s} = (-2, 1)$; il punto $(0, 2)$ ha $c = 2$.
:::

## Tre casi

Le rette della @fig:lines-three-cases e i piani della @fig:planes-meet hanno suggerito che un sistema non ha soluzioni, ne ha una sola oppure ne ha infinite, e mai due o cinque. Ora possiamo dimostrarlo.

::: corollary cor:three-cases (Nessuna, una o infinite)
Sui numeri reali, un sistema lineare non ha soluzioni, ne ha esattamente una, oppure ne ha infinite.
:::

::: proof
Sia $A\mathbf{x} = \mathbf{b}$ un sistema con $n$ incognite e supponiamo che ammetta una soluzione $\mathbf{x}_p$. Se $A$ ha rango $n$, non ci sono variabili libere né soluzioni speciali, quindi per il @thm:rank-nullity l'unica soluzione di $A\mathbf{x} = \mathbf{0}$ è $\mathbf{0}$, e per il @thm:solution-structure l'unica soluzione di $A\mathbf{x} = \mathbf{b}$ è $\mathbf{x}_p$. Se il rango è minore di $n$, esiste una soluzione speciale $\mathbf{s}$, e $\mathbf{x}_p + c\mathbf{s}$ è una soluzione per ogni numero reale $c$. Due numeri $c$ diversi danno vettori diversi, perché $\mathbf{s}$ ha un elemento uguale a 1 e quindi $c\mathbf{s} \ne c'\mathbf{s}$ quando $c \ne c'$. Ci sono infiniti numeri reali, quindi ci sono infinite soluzioni.
:::

La dimostrazione ci dice anche in quale caso ci troviamo. Per un sistema con $n$ incognite non ci sono soluzioni quando $\operatorname{rank}[A \mid \mathbf{b}] > \operatorname{rank} A$; ce n'è una quando entrambi i ranghi valgono $n$; ce ne sono infinite quando i ranghi sono uguali e minori di $n$. Un sistema quadrato la cui matrice ha rango $n$ ha quindi esattamente una soluzione per ogni termine noto $\mathbf{b}$, che è la situazione della @sec:elimination.

L'espressione «sui numeri reali» è importante. Il metodo di questo capitolo funziona con qualsiasi insieme di numeri nei quali si possano sommare, sottrarre, moltiplicare e dividere (per elementi diversi da 0), ciò che l'algebra chiama un campo. Nel campo con i due elementi 0 e 1, dove $1 + 1 = 0$, una variabile libera assume due valori e non infiniti, e un sistema con $k$ variabili libere ha esattamente $2^k$ soluzioni. L'@exr:lights-out risolve un rompicapo in questo modo.

::: lean thm:solution-structure
:::

::: pitfall pit:zero-row
Una riga nulla alla fine della riduzione non dice che il sistema non ha soluzioni e non dice che ne ha molte. La riga $(0, \dots, 0 \mid 0)$ dice $0 = 0$; il segnale d'allarme è $(0, \dots, 0 \mid c)$ con $c \ne 0$. Conta le variabili libere per decidere tra una soluzione e infinite soluzioni.
:::

::: check chk:solution-sets
1. La riduzione per righe di un sistema porta a $\left[\begin{smallmatrix} 1 & 0 & 4 & 2 \\ 0 & 1 & -1 & 3 \\ 0 & 0 & 0 & 0 \end{smallmatrix}\right]$. Scrivi la soluzione generale.
2. Per quali valori di $h$ il sistema $x + 2y = 3$, $2x + 4y = h$ è compatibile?
3. $(4, 0, -1)$ è una soluzione particolare del sistema dell'@eq:line-of-solutions? Se lo è, quale valore di $z$ la produce?
4. Un sistema di 4 equazioni in 6 incognite è compatibile e la sua matrice ha rango 4. Quante soluzioni ha, e quante soluzioni speciali ha il suo sistema omogeneo?
:::
