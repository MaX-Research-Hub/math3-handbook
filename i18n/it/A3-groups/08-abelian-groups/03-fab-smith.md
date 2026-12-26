---
title: La forma di Smith sugli interi
source: content/A3-groups/08-abelian-groups/03-fab-smith.md
source_hash: "9d9562e4"
translator: agent
reviewed_by: ""
---

L'algoritmo di Euclide (@thm:division-algorithm, @thm:bezout) calcola $\gcd(12, 42)$ con divisioni ripetute con resto. Lo applichiamo alla riga $\begin{pmatrix} 12 & 42 \end{pmatrix}$, agendo sulle colonne. Sottraiamo 3 volte la prima colonna dalla seconda, poi 2 volte la seconda dalla prima, infine scambiamo:
$$ \begin{pmatrix} 12 & 42 \end{pmatrix} \to \begin{pmatrix} 12 & 6 \end{pmatrix} \to \begin{pmatrix} 0 & 6 \end{pmatrix} \to \begin{pmatrix} 6 & 0 \end{pmatrix} . $$
Ogni passo è una moltiplicazione a destra per una [[elementary-matrix|matrice elementare]] (@def:elementary-matrix) a coefficienti interi. Se applichiamo gli stessi passi alla matrice identità, otteniamo il loro prodotto
$$ Q = \begin{pmatrix} -3 & 7 \\ 1 & -2 \end{pmatrix}, \qquad \begin{pmatrix} 12 & 42 \end{pmatrix} Q = \begin{pmatrix} 6 & 0 \end{pmatrix}, \qquad \det Q = -1 . $$
La prima colonna di $Q$ dà l'identità di Bézout $12 \cdot (-3) + 42 \cdot 1 = 6$. In questa sezione applichiamo lo stesso algoritmo a una matrice intera, agendo contemporaneamente su righe e colonne.

## Operazioni sugli interi

Un'operazione elementare per righe sugli interi, su una matrice a coefficienti interi, è una delle seguenti:

1. scambiare due righe;
2. moltiplicare una riga per $-1$;
3. aggiungere a una riga un multiplo intero di un'altra riga.

Le operazioni elementari per colonne si definiscono nello stesso modo. Su un campo si può anche dividere una riga per un numero non nullo; su $\mathbb{Z}$ gli unici numeri per cui si può dividere sono $1$ e $-1$. Ogni operazione sulle righe di una matrice $A$ di tipo $m \times n$ è il prodotto $EA$ con una matrice elementare $E$ di tipo $m \times m$ (per la @prop:row-operation-product), e ogni operazione sulle colonne è un prodotto $AE$. La matrice $E$ ha elementi interi e determinante $\pm 1$, e la sua inversa annulla l'operazione ed è dello stesso tipo. Quindi una sequenza di operazioni elementari sulle righe moltiplica $A$ a sinistra per una matrice unimodulare $P$, e una sequenza di operazioni sulle colonne la moltiplica a destra per una matrice unimodulare $Q$.

::: definition def:fab-smith-form (Forma di Smith)
Una matrice $D$ di tipo $m \times n$ a interi è in **forma di Smith** quando $d_{ij} = 0$ per $i \neq j$, gli elementi diagonali $d_1 = d_{11}, \dots, d_r = d_{rr}$, con $r = \min(m, n)$, sono tutti maggiori o uguali a $0$ e
$$ d_1 \mid d_2 \mid \dots \mid d_r . $$
:::

Poiché ogni intero divide $0$ e $0$ divide solo $0$, gli elementi diagonali nulli vengono per ultimi. Per esempio $\operatorname{diag}(1, 2, 6, 0)$ è in forma di Smith, mentre $\operatorname{diag}(2, 3)$ non lo è, perché $2$ non divide $3$.

::: theorem thm:fab-smith (Forma di Smith)
Per ogni matrice $m \times n$ a elementi interi $A$ esistono matrici unimodulari $P$, di dimensione $m \times m$, e $Q$, di dimensione $n \times n$, tali che $D = PAQ$ sia in forma di Smith.
:::

::: proof
Procediamo per induzione su $m + n$. Se $A = 0$ non c'è nulla da fare. Altrimenti ripetiamo i seguenti passi.

1. Porta un elemento non nullo di valore assoluto minimo in posizione $(1, 1)$ scambiando due righe e due colonne. Chiamalo pivot $a = a_{11}$.
2. Per ogni $i > 1$ dividi $a_{i1} = q a + s$ con $|s| < |a|$ (@thm:division-algorithm) e sottrai $q$ volte la riga 1 dalla riga $i$. Si ottiene $s$ in posizione $(i, 1)$. Fai lo stesso con le colonne per gli elementi $a_{1j}$. Se un resto $s$ non è $0$, torna al passo 1. Il valore assoluto minimo di un elemento non nullo è ora $|s| < |a|$.
3. Ora $a$ è l'unico elemento non nullo della prima riga e della prima colonna. Se $a$ non divide qualche elemento $a_{ij}$ con $i, j > 1$, aggiungi la riga $i$ alla riga 1 e torna al passo 2. L'elemento $a_{1j}$ non è più un multiplo di $a$, quindi il passo 2 lascia un resto più piccolo di $|a|$ e ritorna al passo 1.

Ogni ritorno al passo 1 abbassa il valore assoluto minimo degli elementi non nulli, che è un intero positivo. Quindi dopo un numero finito di passi si arriva a una matrice
$$ \begin{pmatrix} a & 0 \\ 0 & A' \end{pmatrix} $$
in cui $a$ divide ogni elemento della matrice più piccola $A'$. Per induzione esistono $P'$ e $Q'$ unimodulari con $P' A' Q'$ in forma di Smith. Una combinazione a coefficienti interi di multipli di $a$ è un multiplo di $a$, quindi ogni elemento di $P' A' Q'$ è ancora un multiplo di $a$. Moltiplichiamo la riga 1 per $-1$ se $a < 0$. Il risultato è in forma di Smith e ogni passo è stato un'operazione elementare per righe o per colonne.
:::

La dimostrazione è un algoritmo. Nella forma che segue registra anche $P$ e $Q$. Applica ogni operazione elementare per righe a una copia della matrice identità di dimensione $m$, e ogni operazione elementare per colonne a una copia della matrice identità di dimensione $n$.

::: algorithm alg:fab-smith (Forma di Smith sugli interi)
Ingressi: una matrice $m \times n$ a interi $A$. Output: $P$ e $Q$ unimodulari e la forma di Smith $D = PAQ$.

1. Poni $D = A$, $P = I_m$ e $Q = I_n$.
2. Per $k = 1, \dots, \min(m, n)$:
   | ripeti: scegli un elemento non nullo di minimo valore assoluto tra le righe e le colonne $k$ e successive, e fai scambi in modo da portarlo in $(k, k)$; se non ce n'è nessuno, fermati. Annulla il resto della colonna $k$ e della riga $k$ con la divisione con resto. Se un resto non è $0$, ripeti. Se qualche elemento successivo non è un multiplo di $d_{kk}$, somma la sua riga alla riga $k$ e ripeti. Altrimenti esci dal ciclo.
   | Se $d_{kk} < 0$, moltiplica la riga $k$ per $-1$.
3. Restituisci $P$, $D$ e $Q$. Ogni operazione sulle righe di $D$ viene eseguita anche su $P$, e ogni operazione sulle colonne di $D$ viene eseguita su $Q$.
:::

Il pacchetto `smith` memorizza gli elementi come valori di `math/big`, così i numeri non possono traboccare. Il ciclo per una posizione diagonale è il seguente; le funzioni di supporto `addRow` e `addCol` aggiungono a una riga o a una colonna un multiplo di un'altra riga o di un'altra colonna, sia in $D$ sia in $P$ o $Q$.

```go file=examples/A3/smith/smith.go region=pivot
for {
    i, j := smallest(d, k)
    if i < 0 {
        return p, d, q // the rest of d is 0
    }
    d[k], d[i], p[k], p[i] = d[i], d[k], p[i], p[k]
    for _, m := range []Matrix{d, q} {
        for _, row := range m {
            row[k], row[j] = row[j], row[k]
        }
    }
    if !reduce(d, p, q, k) {
        continue // a remainder is smaller than the pivot
    }
    bad := -1
    for i := k + 1; i < len(d) && bad < 0; i++ {
        for j := k + 1; j < len(d[i]); j++ {
            if r.Rem(d[i][j], d[k][k]).Sign() != 0 {
                bad = i
                break
            }
        }
    }
    if bad < 0 {
        break // the pivot divides every entry below and right of it
    }
    addRow(d, p, k, bad, one)
}
```

## Un esempio svolto

Sia
$$ A = \begin{pmatrix} 2 & 4 & 4 \\ -6 & 6 & 12 \\ 10 & -4 & -16 \end{pmatrix} . $$
La @fig:fab-smith-steps mostra i passi. Il pivot $2$ divide ogni elemento della prima riga e della prima colonna. Nel passo (1) aggiungiamo 3 volte la riga 1 alla riga 2, sottraiamo 5 volte la riga 1 dalla riga 3 e sottraiamo 2 volte la colonna 1 dalle colonne 2 e 3. Il resto della matrice è
$$ A' = \begin{pmatrix} 18 & 24 \\ -24 & -36 \end{pmatrix} , $$
e ogni elemento è pari. L'elemento di valore assoluto minimo in $A'$ è $18$, e $-24 = (-2) \cdot 18 + 12$, quindi la prima divisione lascia un resto. È più veloce aggiungere la riga 2 alla riga 3, passo (2), che dà l'elemento $-6$. Nel passo (3) aggiungiamo 3 volte la riga 3 alla riga 2, il che annulla la posizione $(2, 2)$, e scambiamo le righe 2 e 3. Nel passo (4) sottraiamo 2 volte la colonna 2 dalla colonna 3 e cambiamo i segni delle righe 2 e 3. Il risultato è
$$ D = \operatorname{diag}(2, 6, 12) , $$
con $2 \mid 6 \mid 12$.

::: figure fig:fab-smith-steps {fig=a3-fab-smith-steps width=1.0}
La forma di Smith di una matrice $3 \times 3$. Ogni freccia è un gruppo di operazioni elementari per righe e per colonne. Le caselle evidenziate sono gli elementi non nulli fuori dalla diagonale. La forma diagonale $\operatorname{diag}(2, 6, 12)$ si ottiene dopo quattro passi.
:::

## La forma di Smith è unica

Le matrici $P$ e $Q$ dipendono dalle scelte dell'algoritmo, ma $D$ no. La dimostrazione usa i massimi comuni divisori dei minori. Un *minore $k \times k$* di $A$ è il determinante della matrice che si ottiene da $A$ scegliendo $k$ delle sue righe e $k$ delle sue colonne. Indichiamo con $\Delta_k(A)$ il massimo comune divisore di tutti i minori $k \times k$ di $A$, ponendo $\Delta_k(A) = 0$ quando sono tutti $0$.

::: proposition prop:fab-smith-minors (La forma di Smith dai minori)
Siano $P$ e $Q$ unimodulari. Allora $\Delta_k(PAQ) = \Delta_k(A)$ per ogni $k$. Se $D = \operatorname{diag}(d_1, \dots, d_r)$ è una forma di Smith di $A$, allora
$$ d_1 d_2 \cdots d_k = \Delta_k(A) \qquad (1 \leq k \leq r) . $$
Quindi la forma di Smith di $A$ è unica.
:::

::: proof
Ogni riga di $PA$ è una combinazione a coefficienti interi delle righe di $A$. Prendiamo un minore $k \times k$ di $PA$ ed esprimiamo ciascuna delle sue righe come combinazione di questo tipo. Il determinante è lineare in ogni riga (@def:determinant), quindi il minore è una combinazione a coefficienti interi di determinanti di matrici $k \times k$ le cui righe sono righe di $A$, ristrette alle $k$ colonne scelte. Ciascuno di questi è un minore $k \times k$ di $A$, oppure $0$ quando una riga si ripete, oppure un minore di $A$ a meno del segno quando le righe sono in un altro ordine. Quindi $\Delta_k(A)$ divide ogni minore $k \times k$ di $PA$, e $\Delta_k(A) \mid \Delta_k(PA)$. Poiché $A = P^{-1}(PA)$ e $P^{-1}$ è unimodulare, anche $\Delta_k(PA) \mid \Delta_k(A)$. Entrambi sono maggiori o uguali a $0$, quindi sono uguali. Lo stesso ragionamento con le colonne dà $\Delta_k(AQ) = \Delta_k(A)$.

Se $D$ è in forma di Smith, un minore $k \times k$ è $0$ a meno che le sue righe e le sue colonne non siano gli stessi indici $i_1 < \dots < i_k$, e in tal caso vale $d_{i_1} \cdots d_{i_k}$. Poiché $d_j \mid d_{i_j}$ per ogni $j$, ogni prodotto di questo tipo è un multiplo di $d_1 \cdots d_k$, che è a sua volta un minore. Quindi $\Delta_k(D) = d_1 \cdots d_k$. Se $D$ e $D'$ sono due forme di Smith di $A$, allora $d_1 \cdots d_k = d'_1 \cdots d'_k$ per ogni $k$. Procedendo per induzione su $k$, o entrambi i prodotti sono $0$ da un certo $k$ in poi, oppure $d_k = d'_k$ per divisione. In entrambi i casi $D = D'$.
:::

Nell'esempio precedente, gli elementi di $A$ hanno $\gcd$ $2$, quindi $d_1 = 2$. I minori $2 \times 2$ hanno $\gcd$ $12$ e $\det A = -144$. Quindi $d_2 = 12/2 = 6$ e $d_3 = 144/12 = 12$, come trovato. Per $\begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$ i minori danno $d_1 = 2$ e $d_1 d_2 = |16 - 24| = 8$, quindi la forma di Smith è $\operatorname{diag}(2, 4)$ senza alcun calcolo di $P$ e $Q$. I minori costituiscono una buona verifica, ma sono lenti per matrici grandi, poiché i minori sono molti.

::: check chk:fab-smith
1. Trova la forma di Smith di $\begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$ con operazioni per righe e per colonne, e confrontala con i minori.
2. Trova la forma di Smith della matrice $1 \times 3$ $\begin{pmatrix} 6 & 10 & 15 \end{pmatrix}$.
3. Spiega perché la forma di Smith di una matrice unimodulare è la matrice identità.
:::
