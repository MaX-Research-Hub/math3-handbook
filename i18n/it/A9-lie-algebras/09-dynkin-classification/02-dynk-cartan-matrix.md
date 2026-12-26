---
title: Matrici di Cartan
source: content/A9-lie-algebras/09-dynkin-classification/02-dynk-cartan-matrix.md
source_hash: "2d87ea58"
translator: agent
reviewed_by: ""
---

Una base ha $n$ vettori, e disponiamo i loro accoppiamenti in una matrice quadrata.

## La matrice di una base

::: definition def:dynk-cartan-matrix (Matrice di Cartan)
Siano $\alpha_1, \dots, \alpha_n$ gli elementi di una base $\Delta$ di $\Phi$, in un ordine fissato. La **matrice di Cartan** della base è la matrice $C = (c_{ij})$ con $c_{ij} = \langle\alpha_i, \alpha_j\rangle$.
:::

::: lean def:dynk-cartan-matrix
:::

Il primo indice è la radice nella posizione in cui l'accoppiamento è lineare. Il secondo è la radice per il cui quadrato della lunghezza si divide:
$$ c_{ij} = \frac{2(\alpha_i, \alpha_j)}{(\alpha_j, \alpha_j)}, \qquad s_{\alpha_j}(\alpha_i) = \alpha_i - c_{ij}\alpha_j . $$ {#eq:dynk-entry}
Questa è la convenzione di Bourbaki e Humphreys. Alcuni libri usano la matrice trasposta.

Un altro ordine della base permuta le righe e le colonne di $C$ nello stesso modo. Chiamiamo questo un riordinamento di $C$.

Come sono fatte gli elementi? Gli elementi sulla diagonale sono $2$. Sia $i \neq j$. Per il @lem:rsys-obtuse, $(\alpha_i, \alpha_j) \leq 0$, quindi $c_{ij}$ e $c_{ji}$ sono $\leq 0$, e oppure entrambi sono $0$ oppure nessuno lo è. Per la @prop:rsys-pairs il prodotto $c_{ij}c_{ji}$ è $0$, $1$, $2$ o $3$. Quindi una coppia $(c_{ij}, c_{ji})$ di elementi diversi da $0$ è $(-1, -1)$, oppure è $(-1, -m)$ o $(-m, -1)$ con $m \in \{2, 3\}$.

::: example ex:dynk-rank-two-matrices (Rango 2)
Per $A_1 \times A_1$ entrambi gli elementi fuori diagonale sono $0$, e per $A_2$ sono $-1$. La base $\alpha_1 = \varepsilon_1 - \varepsilon_2$, $\alpha_2 = \varepsilon_2$ di $B_2$ ha $(\alpha_1, \alpha_2) = -1$. Quindi $c_{12} = -2/1 = -2$ e $c_{21} = -2/2 = -1$. Per $G_2$ prendiamo $\alpha_1$ e $\alpha_2$ dall'@ex:rsys-g2-coordinates. Le matrici di $B_2$ e $G_2$ sono
$$ \begin{pmatrix} 2 & -2 \\ -1 & 2 \end{pmatrix}, \qquad \begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix} . $$
In $B_2$ la seconda radice è corta, e in $G_2$ la prima. In entrambi i casi l'elemento minore di $-1$ si trova nella colonna della radice corta, perché si divide per il quadrato della lunghezza di questa radice.
:::

La @fig:dynk-cartan-g2 mostra la matrice di $G_2$ accanto al suo diagramma e alle sue due radici semplici.

::: figure fig:dynk-cartan-g2 {fig=a9-dynk-cartan-g2 width=1}
La matrice di Cartan di $G_2$ (a), il suo diagramma (b) e il suo sistema di radici (c), con le radici semplici $\alpha_1$ (corta) e $\alpha_2$ (lunga). L'elemento $-3$ dice che la riflessione di $\alpha_1$ porta $\alpha_2$ in $\alpha_2 + 3\alpha_1$, lungo la linea tratteggiata.
:::

::: example ex:dynk-classical-matrices (I tipi classici)
Per le basi della @prop:rsys-classical, i vicini nella catena $\varepsilon_1 - \varepsilon_2, \varepsilon_2 - \varepsilon_3, \dots$ hanno prodotto scalare $-1$ e lunghezza $\sqrt2$, quindi i loro elementi sono $-1$. Due radici della catena che non sono vicine sono ortogonali. Questo dà $A_n$. Negli altri tipi l'ultima radice $\alpha_n$ è diversa.

- In $B_n$, $\alpha_n = \varepsilon_n$ ha $(\alpha_{n-1}, \alpha_n) = -1$ e $(\alpha_n, \alpha_n) = 1$. Quindi $c_{n-1,n} = -2$ e $c_{n,n-1} = -1$.
- In $C_n$, $\alpha_n = 2\varepsilon_n$ ha $(\alpha_{n-1}, \alpha_n) = -2$ e $(\alpha_n, \alpha_n) = 4$. Quindi $c_{n-1,n} = -1$ e $c_{n,n-1} = -2$.
- In $D_n$ con $n \geq 3$, $\alpha_n = \varepsilon_{n-1} + \varepsilon_n$ è ortogonale ad $\alpha_{n-1}$ e ha prodotto scalare $-1$ con $\alpha_{n-2}$. Quindi $c_{n-2,n} = c_{n,n-2} = -1$.

Questi sono gli interi che la regola della Sezione 9.1 legge dai primi quattro diagrammi della @fig:dynk-opening.
:::

Un programma calcola la matrice dai vettori con frazioni esatte.

::: algorithm alg:dynk-cartan (Matrice di Cartan e diagramma di una base)
Ingressi: una base $\alpha_1, \dots, \alpha_n$. Uscita: la matrice $C$ e l'elenco degli archi del diagramma.

1. Per tutti $i$ e $j$ calcola $c_{ij} = 2(\alpha_i, \alpha_j)/(\alpha_j, \alpha_j)$.
2. Per ogni coppia $i < j$ con $c_{ij} \neq 0$ registra $c_{ij}c_{ji}$ linee tra $i$ e $j$. Se $c_{ij} < -1$, registra una freccia da $i$ a $j$. Se $c_{ji} < -1$, registra una freccia da $j$ a $i$.
:::

```go file=examples/A9/dynkin/dynkin.go region=cartan
for i := range base {
    c[i] = make([]int, n)
    for j := range base {
        c[i][j] = int(rootsys.Pairing(base[i], base[j]).Num().Int64())
    }
}
```

## La matrice determina il sistema di radici

La matrice di Cartan contiene solo $n^2$ interi. Nell'@ex:rsys-g2-positive due di essi sono bastati per trovare tutte le radici di $G_2$. Questo funziona in generale.

::: theorem thm:dynk-cartan-determines (La matrice di Cartan determina il sistema di radici)
Siano $\alpha_1, \dots, \alpha_n$ una base di $\Phi$ in $E$, e siano $\alpha'_1, \dots, \alpha'_n$ una base di un sistema di radici $\Phi'$ in $E'$. Supponiamo che le due matrici di Cartan siano uguali. Allora l'applicazione lineare $f \colon E \to E'$ con $f(\alpha_i) = \alpha'_i$ per ogni $i$ è un isomorfismo da $\Phi$ a $\Phi'$.
:::

::: proof
Per (B1), $f$ è un isomorfismo lineare. Sia $(c_{ij})$ la comune matrice di Cartan.

*Le radici positive.* Dimostriamo per induzione su $h \geq 1$: per interi $k_i \geq 0$ con $\sum k_i = h$, il vettore $\sum k_i\alpha_i$ è una radice esattamente quando $\sum k_i\alpha'_i$ è una radice. Per $h = 1$ entrambi sono radici semplici. Supponiamo che l'affermazione valga per tutte le somme fino a $h$.

Sia $\beta = \sum k_j\alpha_j$ una radice di altezza $h$. Per induzione $f(\beta)$ è una radice. Fissiamo $i$. Affermiamo che $\beta + \alpha_i \in \Phi$ esattamente quando $f(\beta) + \alpha'_i \in \Phi'$. Se $\beta = \alpha_i$, entrambi sono falsi per (R2). Altrimenti siano $r$ e $q$ i numeri della stringa di $\beta$ lungo $\alpha_i$. Poiché $\beta$ non è un multiplo di $\alpha_i$, ha un coefficiente positivo in un'altra radice semplice. Quindi $\beta - j\alpha_i$ con $j \geq 1$ può essere una radice solo se è positiva, e allora la sua altezza è minore di $h$. Per induzione $\beta - j\alpha_i$ è una radice esattamente quando $f(\beta) - j\alpha'_i$ lo è. Quindi $r$ è lo stesso numero per la stringa di $f(\beta)$ lungo $\alpha'_i$. Inoltre
$$ \langle\beta, \alpha_i\rangle = \sum_j k_jc_{ji} = \langle f(\beta), \alpha'_i\rangle . $$
Per la @prop:rsys-strings, $q = r - \langle\beta, \alpha_i\rangle$ è lo stesso numero per entrambe le stringhe. Il vettore $\beta + \alpha_i$ è una radice esattamente quando $q \geq 1$, e questo dimostra l'affermazione.

Per il punto 2 della @prop:rsys-add-simple, ogni radice positiva di altezza $h + 1$ è $\beta + \alpha_i$ per una radice $\beta$ di altezza $h$ e un qualche $i$, e lo stesso vale in $\Phi'$. Quindi l'enunciato vale per $h + 1$.

*Tutte le radici e i loro accoppiamenti.* L'induzione mostra che $f$ manda le radici positive di $\Phi$ su quelle di $\Phi'$. Con le negative si ottiene $f(\Phi) = \Phi'$. Siano $\alpha, \beta \in \Phi$. Se $\beta = \pm\alpha$, allora $\langle\beta, \alpha\rangle = \pm2 = \langle f(\beta), f(\alpha)\rangle$. Altrimenti $\langle\beta, \alpha\rangle = r - q$ per la @prop:rsys-strings. Poiché $f(\beta + i\alpha) = f(\beta) + if(\alpha)$ e $f(\Phi) = \Phi'$, le due stringhe hanno lo stesso $r$ e lo stesso $q$. Quindi gli accoppiamenti coincidono.
:::

::: lean thm:dynk-cartan-determines
:::

La dimostrazione è anche un metodo: troviamo tutte le radici positive dalla matrice, un'altezza dopo l'altra. Il viceversa è facile. Un isomorfismo $f$ manda una base in una base con la stessa matrice di Cartan, poiché conserva gli accoppiamenti.

## Il determinante

Quali matrici a interi sono matrici di Cartan? L'enunciato successivo dà una condizione che un calcolatore può verificare. Un minore principale di una matrice è il determinante che resta quando si cancellano alcune righe, o nessuna, e le colonne con gli stessi numeri.

::: proposition prop:dynk-det (Determinanti delle matrici di Cartan)
1. Tutti i minori principali di una matrice di Cartan sono positivi. In particolare $\det C > 0$.
2. Le matrici dei nove diagrammi hanno i seguenti determinanti.

| Tipo | $A_n$ | $B_n$ | $C_n$ | $D_n$ | $E_6$ | $E_7$ | $E_8$ | $F_4$ | $G_2$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Determinante | $n + 1$ | $2$ | $2$ | $4$ | $3$ | $2$ | $1$ | $1$ | $1$ |
:::

::: proof
1. Sia $S$ un insieme di indici, e sia $G_S$ la matrice con gli elementi $(\alpha_i, \alpha_j)$ per $i, j \in S$. È definita positiva, perché $\sum x_ix_j(\alpha_i, \alpha_j)$ è il quadrato della lunghezza di $\sum x_i\alpha_i$. Quindi $\det G_S > 0$. La parte di $C$ con le righe e le colonne in $S$ si ottiene da $G_S$ moltiplicando ogni colonna $j$ per $2/(\alpha_j, \alpha_j) > 0$. Quindi il suo determinante è positivo.

2. Sia $v$ un vertice che è collegato a un solo vertice $w$. Indichiamo con $C - v$ la matrice senza la riga e la colonna di $v$. Sviluppiamo $\det C$ lungo la riga di $v$ e poi lungo la colonna di $v$, e otteniamo
$$ \det C = 2\det(C - v) - c_{vw}c_{wv}\det(C - v - w) . $$ {#eq:dynk-leaf}
La matrice vuota ha determinante $1$.

Per $A_n$ i numeri $a_n = \det C$ soddisfano $a_0 = 1$, $a_1 = 2$ e $a_n = 2a_{n-1} - a_{n-2}$, quindi $a_n = n + 1$. Per $B_n$ e $C_n$ eliminiamo l'ultimo vertice. Il resto è $A_{n-1}$, e $2n - 2(n - 1) = 2$. Per $D_n$ eliminiamo il vertice $n$, che è collegato a $n - 2$. Il resto è $A_{n-1}$. Senza anche $n - 2$, il resto è $A_{n-3}$ insieme al vertice isolato $n - 1$. Si ottiene $2n - (n - 2) \cdot 2 = 4$.

Per i tipi E eliminiamo l'ultimo vertice e poi quello precedente. I vertici $1, \dots, 5$ di $E_6$ formano un diagramma $D_5$ con determinante $4$, e i vertici $1, \dots, 4$ formano $A_4$ con determinante $5$. Quindi $E_6$ dà $2 \cdot 4 - 5 = 3$, $E_7$ dà $2 \cdot 3 - 4 = 2$, e $E_8$ dà $2 \cdot 2 - 3 = 1$. Per $F_4$ eliminiamo il vertice $4$. Il resto è $B_3$, e senza il vertice $3$ è $A_2$. Quindi il determinante è $2 \cdot 2 - 3 = 1$. Per $G_2$ è $4 - 3 = 1$.
:::

::: lean prop:dynk-det
:::

Il passo da $E_7$ a $E_8$ mostra perché la serie si ferma. Se si aggiunge un altro vertice al braccio lungo di $E_8$, il determinante è $2 \cdot 1 - 2 = 0$. Quindi questa matrice non è una matrice di Cartan, e la stessa ricorsione dà numeri negativi da lì in poi.

::: pitfall pit:dynk-transpose
La matrice $C$ non è simmetrica quando ci sono due lunghezze, e la matrice trasposta appartiene al sistema di radici duale. La matrice trasposta di $B_n$ è quella di $C_n$, e queste sono tipi diversi per $n \geq 3$. Prima di usare una tabella o un programma, controlla quale indice sta nella posizione lineare.
:::

::: check chk:dynk-cartan-matrix
1. Trova la matrice di Cartan della base $\varepsilon_1 - \varepsilon_2, \varepsilon_2 - \varepsilon_3, 2\varepsilon_3$ di $C_3$ e il suo determinante.
2. Siano $\langle\alpha_1, \alpha_2\rangle = -2$ e $\langle\alpha_2, \alpha_1\rangle = -1$. Trova tutte le radici positive con il metodo della dimostrazione del @thm:dynk-cartan-determines.
3. La matrice con le righe $(2, -1, -1)$, $(-1, 2, -1)$, $(-1, -1, 2)$ può essere una matrice di Cartan?
:::
