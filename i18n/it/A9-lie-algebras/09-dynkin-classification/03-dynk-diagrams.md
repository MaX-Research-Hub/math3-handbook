---
title: Grafi di Coxeter e diagrammi di Dynkin
source: content/A9-lie-algebras/09-dynkin-classification/03-dynk-diagrams.md
source_hash: "92dcc5e9"
translator: agent
reviewed_by: ""
---

Una matrice di Cartan di rango $8$ ha $64$ elementi, e la maggior parte sono $0$ o $2$. Un grafo mostra a colpo d'occhio i pochi rimanenti.

## Due grafi

::: definition def:dynk-coxeter-graph (Grafo di Coxeter)
Sia $C$ la matrice di Cartan di una base $\Delta$ con $n$ elementi. Il **grafo di Coxeter** di $\Delta$ ha i vertici $1, \dots, n$, e per $i \neq j$ i vertici $i$ e $j$ sono uniti da $c_{ij}c_{ji}$ archi.
:::

::: lean def:dynk-coxeter-graph
:::

Per l'@eq:rsys-four-cos il numero di archi è $4\cos^2\theta$, dove $\theta$ è l'angolo tra $\alpha_i$ e $\alpha_j$. Quindi il grafo di Coxeter registra gli angoli.

| Archi tra $i$ e $j$ | Angolo tra $\alpha_i$ e $\alpha_j$ | Rapporto delle lunghezze | Elementi $c_{ij}$ e $c_{ji}$ |
| --- | --- | --- | --- |
| $0$ | $90^\circ$ | qualsiasi | $0$ e $0$ |
| $1$ | $120^\circ$ | $1$ | $-1$ e $-1$ |
| $2$ | $135^\circ$ | $\sqrt2$ | $-1$ e $-2$, in uno dei due ordini |
| $3$ | $150^\circ$ | $\sqrt3$ | $-1$ e $-3$, in uno dei due ordini |

Il grafo non dice quale delle due radici sia più lunga. Se ci sono due o tre archi, bisogna aggiungere questa informazione.

::: definition def:dynk-diagram (Diagramma di Dynkin)
Il **diagramma di Dynkin** di $\Delta$ è il grafo di Coxeter con una freccia su ogni arco doppio e triplo. La freccia punta dalla radice lunga a quella corta.
:::

::: lean def:dynk-diagram
:::

Un isomorfismo tra due diagrammi è una biiezione dei vertici che conserva il numero di archi e le frecce. Diciamo che due diagrammi sono uguali se sono isomorfi.

La freccia assomiglia al segno $>$ tra due lunghezze: l'estremità larga è dalla parte della radice lunga. Se la freccia va da $i$ a $j$, allora $(\alpha_i, \alpha_i) = m(\alpha_j, \alpha_j)$ con $m = c_{ij}c_{ji}$. Quindi $c_{ij} = -m$ e $c_{ji} = -1$ per l'@eq:dynk-entry. Questa è la regola della Sezione 9.1. Quindi il diagramma e la matrice di Cartan contengono la stessa informazione, e il @thm:dynk-cartan-determines dà il seguente risultato: i sistemi di radici con lo stesso diagramma di Dynkin sono isomorfi.

Per l'@ex:dynk-classical-matrices le basi della @prop:rsys-classical hanno i diagrammi della prima colonna della @fig:dynk-opening. In $B_n$ la freccia punta all'ultimo vertice, poiché $\varepsilon_n$ è corta. In $C_n$ punta lontano dall'ultimo vertice, poiché $2\varepsilon_n$ è lunga.

Ecco il passaggio dalla matrice all'elenco di archi nel programma. I vertici si contano da $1$ e gli indici da $0$.

```go file=examples/A9/dynkin/dynkin.go region=diagram
for i := range c {
    for j := range i {
        switch lines := c[i][j] * c[j][i]; {
        case lines == 0:
        case c[i][j] < -1: // the root j+1 is shorter
            edges = append(edges, Edge{i + 1, j + 1, lines})
        default:
            edges = append(edges, Edge{j + 1, i + 1, lines})
        }
    }
}
```

::: pitfall pit:dynk-arrow
L'elemento $-2$ si trova in $(i, j)$ quando la freccia va da $i$ a $j$. Con la convenzione trasposta per la matrice si trova in $(j, i)$, ma la freccia è la stessa. La freccia ha un significato che nessuna convenzione cambia: punta alla radice corta.
:::

## Diagrammi connessi

::: proposition prop:dynk-connected (Diagrammi connessi e sistemi di radici irriducibili)
Un sistema di radici è irriducibile se e solo se il diagramma di Dynkin di una base è connesso. In generale le componenti connesse del diagramma sono i diagrammi di Dynkin delle parti irriducibili di $\Phi$.
:::

::: proof
Il diagramma non è connesso esattamente quando $\Delta$ è l'unione di due sottoinsiemi non vuoti senza archi tra loro. L'assenza di archi vuol dire che sono ortogonali. Quindi la prima affermazione è la @prop:rsys-irreducible-base.

Per la seconda affermazione sia $\Phi$ l'unione ortogonale delle sue parti irriducibili $\Phi_1, \dots, \Phi_m$, e poniamo $\Delta_k = \Delta \cap \Phi_k$. Una radice $\beta \in \Phi_k$ è una combinazione di $\Delta$. I sottospazi generati dalle parti sono ortogonali tra loro, quindi compaiono solo elementi di $\Delta_k$. Quindi $\Delta_k$ è una base di $\Phi_k$. Il suo diagramma è connesso per la prima affermazione, e non c'è alcun arco tra $\Delta_k$ e $\Delta_l$ per $k \neq l$.
:::

::: lean prop:dynk-connected
:::

Quindi basta trovare i diagrammi connessi. Per un'algebra di Lie semisemplice le componenti del diagramma corrispondono agli ideali semplici, per il @thm:rsys-simple-irreducible e il @thm:kill-simple-ideals.

::: example ex:dynk-components (Un diagramma con due componenti)
Prendiamo il diagramma con un singolo arco tra $1$ e $2$ e un altro vertice $3$. Appartiene all'unione ortogonale di $A_2$ e $A_1$. Il sistema di radici ha $6 + 2 = 8$ radici e rango $3$. L'algebra $\mathfrak{sl}_3 \oplus \mathfrak{sl}_2$ ha questo sistema di radici e dimensione $3 + 8 = 11$.
:::

Il diagramma dipende dalla base? La definizione usa una base di $\Phi$. La Sezione 9.6 mostra con un conteggio che tutte le basi di un sistema di radici irriducibile hanno lo stesso diagramma. Fino ad allora parliamo del diagramma di una base.

::: check chk:dynk-diagrams
1. Disegna il diagramma di Dynkin della base $\varepsilon_1 - \varepsilon_2, \varepsilon_2$ di $B_2$ e della base $\varepsilon_1 - \varepsilon_2, 2\varepsilon_2$ di $C_2$. Sono uguali?
2. Come si ottiene il diagramma di Dynkin del sistema di radici duale da quello di $\Phi$?
3. Dimostra che una base di un sistema di radici irriducibile di rango $n$ ha almeno $n - 1$ coppie di radici unite.
:::
