---
title: Eliminazione
source: content/A1-linear-algebra/02-systems/02-elimination.md
source_hash: "3ff4f646"
translator: agent
reviewed_by: ""
---

Torna alle due equazioni dell'@eq:two-by-two, $x - 2y = 1$ e $3x + 2y = 11$. Sottrai 3 volte la prima equazione dalla seconda. I termini in $x$ si annullano, $3x - 3x = 0$, e ciò che resta è

$$ (3x + 2y) - 3(x - 2y) = 11 - 3, \quad\text{cioè}\quad 8y = 8. $$

Quindi $y = 1$, e la prima equazione dà $x = 1 + 2y = 3$. L'eliminazione è tutta qui: combinare le equazioni in modo che un'incognita sparisca, risolvere il problema più piccolo, poi tornare indietro a cercare l'incognita messa da parte.

Perché la risposta è giusta? La nuova coppia di equazioni, $x - 2y = 1$ e $8y = 8$, è un sistema diverso, e la @fig:row-op-pencil mostra che la sua seconda retta è una retta diversa. Ma la nuova retta passa per lo stesso punto $(3, 1)$. Questo non è un caso. Se un punto soddisfa entrambe le vecchie equazioni, soddisfa anche ogni loro combinazione. E se un punto soddisfa $x - 2y = 1$ e $8y = 8$, allora aggiungendo di nuovo 3 volte la prima equazione si ottiene di nuovo $3x + 2y = 11$. Quindi il vecchio e il nuovo sistema hanno le stesse soluzioni.

::: figure fig:row-op-pencil {fig=a1-row-op-pencil width=0.55}
Un passo dell'eliminazione nell'immagine per righe. L'operazione $R_2 \to R_2 - 3R_1$ sostituisce la retta $3x + 2y = 11$ con la retta $8y = 8$. La nuova retta è più facile da leggere e passa per lo stesso punto $(3, 1)$.
:::

Questa sezione trasforma l'idea in un metodo per un numero qualsiasi di equazioni. Servono tre cose: un modo compatto di scrivere un sistema, un elenco di mosse che non cambiano mai le soluzioni e un modo per concludere una volta che il sistema è triangolare.

## La matrice completa

Quando eliminiamo, i nomi $x$, $y$, $z$ non servono a nulla; il lavoro lo fanno i numeri. Quindi lasciamo cadere i nomi e teniamo i numeri.

::: definition def:augmented-matrix (Matrice completa)
La **matrice completa** del sistema lineare $A\mathbf{x} = \mathbf{b}$ con $m$ equazioni e $n$ incognite è la matrice $[A \mid \mathbf{b}]$ di tipo $m \times (n + 1)$ le cui prime $n$ colonne sono le colonne di $A$ e la cui ultima colonna è $\mathbf{b}$.
:::

La riga $i$ di $[A \mid \mathbf{b}]$ è l'equazione $i$ del sistema, scritta come elenco di $n + 1$ numeri. La matrice completa dell'@eq:three-by-three è

$$ [A \mid \mathbf{b}] = \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 2 & 1 & -1 & 1 \\ 1 & -1 & 2 & 5 \end{array}\right]. $$

La barra ricorda che l'ultima colonna contiene i termini noti. Non fa parte della matrice.

## Operazioni per righe

Tre mosse sulle equazioni non cambiano mai le soluzioni: scrivere le equazioni in un altro ordine, moltiplicare un'equazione per un numero non nullo e aggiungere un multiplo di un'equazione a un'altra. Sulla matrice completa agiscono sulle righe.

::: definition def:row-operation (Operazione per righe)
Un'**operazione per righe** su una matrice è una di queste tre mosse: scambiare due righe; moltiplicare una riga per un numero non nullo; aggiungere un multiplo di una riga a un'altra riga.
:::

Scriviamo $R_i$ per la riga $i$. I tre tipi sono allora $R_i \leftrightarrow R_j$ (scambia le righe $i$ e $j$), $R_i \to cR_i$ con $c \neq 0$ (moltiplica la riga $i$ per $c$) e $R_i \to R_i + cR_j$ con $i \neq j$ (aggiunge $c$ volte la riga $j$ alla riga $i$). Nell'ultimo tipo solo la riga $i$ cambia; la riga $j$ resta com'era. Quando $c$ è negativo scriviamo $R_i \to R_i - 3R_j$ invece di $R_i \to R_i + (-3)R_j$.

Ogni operazione per righe può essere annullata da un'operazione per righe dello stesso tipo. Uno scambio si annulla con lo stesso scambio. Moltiplicare la riga $i$ per $c$ si annulla moltiplicandola per $1/c$, che esiste perché $c \neq 0$. Aggiungere $c$ volte la riga $j$ alla riga $i$ si annulla aggiungendo $-c$ volte la riga $j$ alla riga $i$, perché la riga $j$ non è cambiata. Ecco perché ciascuna delle tre mosse è ammessa e perché «moltiplicare una riga per 0» non lo è: non si può annullare.

::: definition def:row-equivalent (Matrici equivalenti per righe)
Due matrici $A$ e $B$ della stessa dimensione sono **equivalenti per righe** se una sequenza finita di operazioni per righe trasforma $A$ in $B$. Scriviamo $A \sim B$.
:::

Poiché ogni passo si può annullare, $A \sim B$ implica $B \sim A$: esegui i passi inversi nell'ordine opposto. Inoltre $A \sim A$ (la sequenza vuota) e $A \sim B$ con $B \sim C$ dà $A \sim C$. Ora possiamo enunciare il fatto che rende corretta l'eliminazione.

::: theorem thm:row-operations-preserve (Le operazioni per righe preservano le soluzioni)
Un'operazione per righe sulla matrice completa $[A \mid \mathbf{b}]$ non modifica l'insieme delle soluzioni di $A\mathbf{x} = \mathbf{b}$. Quindi matrici complete equivalenti per righe danno sistemi con le stesse soluzioni.
:::

::: proof
Sia $[A' \mid \mathbf{b}']$ il risultato di un'operazione per righe su $[A \mid \mathbf{b}]$. Scriviamo $E_i$ per l'equazione $i$ del vecchio sistema e $E'_i$ per l'equazione $i$ del nuovo. Mostriamo prima che ogni soluzione $\mathbf{x}$ del vecchio sistema risolve anche il nuovo.

Uno scambio delle righe $i$ e $j$ elenca le stesse equazioni in un altro ordine, quindi $\mathbf{x}$ le soddisfa tutte. Moltiplicare la riga $i$ per $c$ trasforma $E_i$, che è $a_{i1}x_1 + \dots + a_{in}x_n = b_i$, in $ca_{i1}x_1 + \dots + ca_{in}x_n = cb_i$; se $\mathbf{x}$ soddisfa $E_i$, moltiplicando entrambi i membri per $c$ si vede che soddisfa $E'_i$. Aggiungere $c$ volte la riga $j$ alla riga $i$ trasforma $E_i$ nell'equazione $\sum_k (a_{ik} + ca_{jk})x_k = b_i + cb_j$; se $\mathbf{x}$ soddisfa $E_i$ ed $E_j$, il primo membro è $\sum_k a_{ik}x_k + c\sum_k a_{jk}x_k = b_i + cb_j$. Le altre equazioni non cambiano. Quindi in ogni caso $\mathbf{x}$ risolve il nuovo sistema.

Per il verso opposto, il nuovo sistema torna nel vecchio con un'operazione per righe, il passo inverso descritto sopra. L'argomento del primo paragrafo, applicato a quel passo, mostra che ogni soluzione del nuovo sistema risolve quello vecchio. Quindi i due insiemi di soluzioni sono uguali.

Per matrici complete equivalenti per righe, applichiamo questo a ogni passo della sequenza che le collega. L'insieme delle soluzioni è lo stesso dopo il primo passo, lo stesso dopo il secondo, e così via fino all'ultimo.
:::

## Eliminazione e sostituzione all'indietro

Con le operazioni per righe possiamo trasformare un sistema in una forma che si risolve dal basso verso l'alto. L'**eliminazione** usa le operazioni per righe per annullare gli elementi sotto la diagonale, una colonna alla volta, da sinistra a destra. In ogni colonna, l'elemento sulla diagonale annulla gli elementi sotto di esso. Se vale $p$ e un elemento sotto di esso, nella riga $i$, vale $q$, il passo $R_i \to R_i - (q/p)R_k$ annulla quell'elemento. Il numero $q/p$ è il moltiplicatore.

::: example ex:elimination-three (Eliminazione sull'esempio guida)
Parti dalla matrice completa dell'@eq:three-by-three. Nella colonna 1 l'elemento diagonale è 1. I passi $R_2 \to R_2 - 2R_1$ e $R_3 \to R_3 - R_1$ annullano gli elementi sotto di esso:

$$ \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 2 & 1 & -1 & 1 \\ 1 & -1 & 2 & 5 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & -1 & -3 & -11 \\ 0 & -2 & 1 & -1 \end{array}\right]. $$

Per la seconda riga: $2 - 2 \cdot 1 = 0$, $1 - 2 \cdot 1 = -1$, $-1 - 2 \cdot 1 = -3$ e $1 - 2 \cdot 6 = -11$. Nella colonna 2 l'elemento diagonale è ora $-1$, e l'elemento sotto di esso è $-2$, quindi il moltiplicatore è $(-2)/(-1) = 2$ e il passo è $R_3 \to R_3 - 2R_2$:

$$ \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & -1 & -3 & -11 \\ 0 & -2 & 1 & -1 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & -1 & -3 & -11 \\ 0 & 0 & 7 & 21 \end{array}\right]. $$

L'ultima riga è $(-2 + 2, \; 1 + 6, \; -1 + 22) = (0, 7, 21)$ nelle sue ultimi tre elementi. Il sistema è ora triangolare:

$$ \begin{aligned} x + y + z &= 6 \\ -y - 3z &= -11 \\ 7z &= 21 \end{aligned} $$

Leggilo dal basso. L'ultima equazione dà $z = 3$. Quella centrale dà $-y = -11 + 3z = -2$, quindi $y = 2$. La prima dà $x = 6 - y - z = 1$. La soluzione è $(1, 2, 3)$, il punto della @fig:systems-opening.
:::

I numeri 1, $-1$ e 7 sulla diagonale del sistema triangolare hanno fatto il lavoro: ciascuno ha annullato la propria colonna. La @sec:row-reduction li chiama pivot. La @fig:elimination-steps mostra che cosa fanno i tre passi nell'immagine per righe. Ogni passo sostituisce un piano con un altro piano passante per lo stesso punto, e gli ultimi piani sono più semplici. Dopo i primi due passi il secondo e il terzo piano non dipendono più da $x$, e dopo il terzo passo l'ultimo piano è $z = 3$.

::: figure fig:elimination-steps {fig=a1-elimination-steps width=0.85}
I piani dell'@eq:three-by-three durante l'eliminazione. (a) Il sistema. (b) Dopo $R_2 \to R_2 - 2R_1$ e $R_3 \to R_3 - R_1$, il secondo e il terzo piano sono paralleli all'asse $x$. (c) Dopo $R_3 \to R_3 - 2R_2$, il terzo piano è $z = 3$. La soluzione $(1, 2, 3)$ non si muove.
:::

La seconda metà del metodo risolve un sistema triangolare dal basso verso l'alto. Questa è la **sostituzione all'indietro**: l'ultima equazione ha una sola incognita; risolvila, sostituisci il valore nell'equazione sopra, a cui resta allora una sola incognita, e continua verso l'alto. Sia $U$ una matrice $n \times n$ con zeri sotto la diagonale e nessun elemento nullo sulla diagonale, e sia $\mathbf{c}$ in $\mathbb{R}^n$. L'algoritmo risolve $U\mathbf{x} = \mathbf{c}$.

::: algorithm alg:back-substitution (Sostituzione all'indietro)
1. per $i = n, n - 1, \dots, 1$
2. | poni $s = c_i - (u_{i,i+1}x_{i+1} + \dots + u_{in}x_n)$
3. | poni $x_i = s / u_{ii}$
4. restituisci $\mathbf{x}$
:::

La funzione Go `BackSubstitute` degli esempi fa lo stesso, con righe e colonne contate da 0 come le conta Go. La funzione `Solve` dello stesso pacchetto esegue l'eliminazione e poi `BackSubstitute`, e il suo test risolve l'@eq:three-by-three e ottiene $(1, 2, 3)$.

```go file=examples/A1/rref/backsub.go region=backsub
n := len(u)
x := make([]float64, n)
for i := n - 1; i >= 0; i-- { // from the last equation up
    if u[i][i] == 0 {
        return nil, ErrSingular
    }
    s := c[i]
    for j := i + 1; j < n; j++ {
        s -= u[i][j] * x[j] // move the known terms to the right
    }
    x[i] = s / u[i][i]
}
return x, nil
```

## Quando un elemento diagonale è nullo

L'eliminazione richiede un elemento non nullo sulla diagonale per annullare la colonna sotto di esso. A volte l'elemento è nullo. Nel sistema $y + z = 3$, $x + y = 2$, $x + z = 3$ la prima equazione non contiene $x$. Il rimedio è uno scambio. Scambia le prime due righe, $R_1 \leftrightarrow R_2$, in modo che un'equazione con $x$ venga prima, e continua. In generale, se l'elemento diagonale della colonna $k$ è nullo, cerca sotto di esso una riga con un elemento non nullo nella colonna $k$ e portala su con uno scambio. Se anche tutti gli elementi sotto sono nulli, la colonna non ha nulla con cui annullare, e la @sec:row-reduction spiega che cosa ciò significa per le soluzioni.

::: example ex:nine-chapters (Il problema dei Nove capitoli)
Torna al problema del grano dell'apertura del capitolo, con $x$, $y$, $z$ le rese di un fascio del raccolto buono, di quello mediocre e di quello scarso. Il metodo della tavoletta da calcolo dei *Nove capitoli* evita le frazioni fino alla fine: per annullare un elemento si moltiplica prima la riga per il pivot e poi si sottrae un multiplo della riga pivot [@hart2011, Capitolo 1]. Sono due operazioni per righe insieme, una moltiplicazione per un numero non nullo e un'addizione. Lo seguiamo:

$$ \left[\begin{array}{rrr|r} 3 & 2 & 1 & 39 \\ 2 & 3 & 1 & 34 \\ 1 & 2 & 3 & 26 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 3 & 2 & 1 & 39 \\ 0 & 5 & 1 & 24 \\ 0 & 4 & 8 & 39 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 3 & 2 & 1 & 39 \\ 0 & 5 & 1 & 24 \\ 0 & 0 & 36 & 99 \end{array}\right]. $$

La prima freccia è $R_2 \to 3R_2 - 2R_1$ e $R_3 \to 3R_3 - R_1$; per esempio $3 \cdot (2, 3, 1, 34) - 2 \cdot (3, 2, 1, 39) = (0, 5, 1, 24)$. La seconda freccia è $R_3 \to 5R_3 - 4R_2$, e $5 \cdot (0, 4, 8, 39) - 4 \cdot (0, 5, 1, 24) = (0, 0, 36, 99)$. La sostituzione all'indietro dà $z = 99/36 = 11/4$, poi $5y = 24 - 11/4 = 85/4$, quindi $y = 17/4$, poi $3x = 39 - 2 \cdot 17/4 - 11/4 = 111/4$, quindi $x = 37/4$. Un fascio del raccolto buono rende $9\frac{1}{4}$ misure, il mediocre $4\frac{1}{4}$ e lo scarso $2\frac{3}{4}$, la stessa risposta dei *Nove capitoli*.
:::

::: lean thm:row-operations-preserve
:::

Questo è il primo enunciato formale del volume. Il riquadro mostra il teorema così come è enunciato e dimostrato in math3-lean, la libreria Lean che accompagna questo libro; l'appendice «Come leggere Lean» spiega come leggerlo. Puoi saltare tutti i riquadri Lean: il testo non dipende mai da loro.

::: pitfall pit:right-side
Un'operazione per righe agisce sulla riga intera, termine noto incluso. Da $x - 2y = 1$ e $3x + 2y = 11$, il passo $R_2 \to R_2 - 3R_1$ dà $8y = 8$. Se dimentichi l'ultima colonna ottieni $8y = 11$ e la risposta sbagliata $y = 11/8$.
:::

::: pitfall pit:one-at-a-time
Esegui le operazioni una alla volta, ciascuna sulle righe correnti. Per $x + y = 2$, $x - y = 0$, i due passi «$R_1 \to R_1 - R_2$ e $R_2 \to R_2 - R_1$», entrambi calcolati dalle vecchie righe, danno $2y = 2$ e $-2y = -2$. Questa coppia ha perso $x$: ogni punto $(x, 1)$ la soddisfa. Eseguiti in ordine, il secondo passo usa il nuovo $R_1$ e dà $R_2 = (x - y) - 2y$, cioè $x - 3y = -2$, e il sistema ha ancora l'unica soluzione $(1, 1)$.
:::

::: check chk:elimination
1. Risolvi $2x + y = 5$, $4x - y = 7$ per eliminazione e sostituzione all'indietro.
2. Quale operazione per righe annulla $R_3 \to R_3 - 4R_1$?
3. $R_1 \to 2R_1 + R_2$ è un'operazione per righe? Cambia l'insieme delle soluzioni?
4. L'eliminazione ha trasformato un sistema in $x + y + z = 2$, $y - z = 1$, $2z = 4$. Trova $x$, $y$ e $z$.
:::
