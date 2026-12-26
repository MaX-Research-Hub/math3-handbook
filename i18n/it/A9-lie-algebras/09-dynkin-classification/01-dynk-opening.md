---
title: Nove diagrammi
source: content/A9-lie-algebras/09-dynkin-classification/01-dynk-opening.md
source_hash: "74cfc0b3"
translator: agent
reviewed_by: ""
---

Cominciamo dalla risposta ed esaminiamola prima di dimostrarla.

## L'elenco

La tabella dà per ogni diagramma della @fig:dynk-opening il numero delle radici del suo sistema di radici e la dimensione della sua algebra di Lie semplice.

| Tipo | Condizione | Numero di radici | Dimensione | Algebra |
| --- | --- | --- | --- | --- |
| $A_n$ | $n \geq 1$ | $n(n + 1)$ | $n(n + 2)$ | $\mathfrak{sl}_{n+1}$ |
| $B_n$ | $n \geq 2$ | $2n^2$ | $n(2n + 1)$ | $\mathfrak{so}_{2n+1}$ |
| $C_n$ | $n \geq 3$ | $2n^2$ | $n(2n + 1)$ | $\mathfrak{sp}_{2n}$ |
| $D_n$ | $n \geq 4$ | $2n(n - 1)$ | $n(2n - 1)$ | $\mathfrak{so}_{2n}$ |
| $E_6$ | | $72$ | $78$ | $\mathfrak{e}_6$ |
| $E_7$ | | $126$ | $133$ | $\mathfrak{e}_7$ |
| $E_8$ | | $240$ | $248$ | $\mathfrak{e}_8$ |
| $F_4$ | | $48$ | $52$ | $\mathfrak{f}_4$ |
| $G_2$ | | $12$ | $14$ | $\mathfrak{g}_2$ |

L'indice è il rango, cioè il numero di vertici del diagramma. In ogni riga la dimensione è il rango più il numero di radici. Questa è la decomposizione in spazi delle radici: ogni radice dà una retta, e la sottoalgebra torale massimale ha dimensione $n$. Abbiamo trovato i numeri delle prime quattro righe nel Capitolo 7. Lì $G_2$ era l'ultimo sistema di radici del piano.

Le condizioni su $n$ evitano ripetizioni. Nel Capitolo 7 anche i nomi $B_1$, $C_1$, $C_2$ e $D_3$ hanno un significato, ma $B_1$ e $C_1$ sono $A_1$, $C_2$ è $B_2$, e $D_3$ è $A_3$. Torneremo su questi casi nella Sezione 9.8.

## Come leggere un diagramma

Un diagramma ha un vertice per ogni radice semplice. Due vertici sono uniti da nessuna linea, da una linea, o da due o tre linee con una freccia. Il diagramma codifica gli interi $c_{ij} = \langle\alpha_i, \alpha_j\rangle$ secondo la regola seguente.

- $c_{ii} = 2$.
- Se i vertici $i$ e $j$ non sono uniti, allora $c_{ij} = c_{ji} = 0$.
- Se sono uniti da una linea, allora $c_{ij} = c_{ji} = -1$.
- Se sono uniti da $m \geq 2$ linee con una freccia da $i$ a $j$, allora $c_{ij} = -m$ e $c_{ji} = -1$.

Nell'ultimo caso $\alpha_i$ è la più lunga delle due radici. Per esempio, la freccia di $G_2$ va da $2$ a $1$. Quindi $c_{21} = -3$ e $c_{12} = -1$, e $\alpha_1$ è corta. Questi sono i due interi dell'@ex:rsys-g2-coordinates.

::: example ex:dynk-read-f4 (La matrice di $F_4$)
Il diagramma di $F_4$ è una catena $1, 2, 3, 4$, con due linee e una freccia da $2$ a $3$. Per la regola $c_{23} = -2$ e $c_{32} = -1$, e gli altri vicini danno $-1$. Quindi gli interi formano la matrice
$$ \begin{pmatrix} 2 & -1 & 0 & 0 \\ -1 & 2 & -2 & 0 \\ 0 & -1 & 2 & -1 \\ 0 & 0 & -1 & 2 \end{pmatrix} . $$
Le radici $\alpha_1$ e $\alpha_2$ sono lunghe, e $\alpha_3$ e $\alpha_4$ sono corte.
:::

## Le domande

Alcuni grafi mancano dall'elenco. Non ci sono triangoli, né vertici con quattro vicini, né diagrammi con due frecce. Una catena può avere un ramo con braccia delle lunghezze di $E_8$, ma il grafo successivo di questa forma non c'è. Dunque ci sono due domande.

- Perché esistono solo questi nove tipi?
- Perché ciascuno di essi esiste davvero, prima come sistema di radici e poi come algebra di Lie?

Le Sezioni da 9.2 a 9.5 rispondono alla prima domanda. Usano solo la geometria dei vettori con pochi angoli possibili. La Sezione 9.6 scrive esplicitamente i sistemi di radici. Le Sezioni 9.7 e 9.8 passano dai sistemi di radici alle algebre.

::: check chk:dynk-opening
1. Scrivi gli interi $c_{ij}$ per il diagramma di $B_3$. Quale radice semplice è corta?
2. Tre tipi della tabella hanno un'algebra di dimensione $78$. Quali?
3. Quali algebre semplici della tabella hanno rango dispari e al più $24$ radici?
:::
