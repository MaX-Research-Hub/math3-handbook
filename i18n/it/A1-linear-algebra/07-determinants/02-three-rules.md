---
title: Le tre regole
source: content/A1-linear-algebra/07-determinants/02-three-rules.md
source_hash: "24d9facc"
translator: agent
reviewed_by: ""
---

Ora scriviamo gli $n$ spigoli di un parallelepipedo come righe $\mathbf{r}_1, \dots, \mathbf{r}_n$ di una matrice $A$ di tipo $n \times n$, e cerchiamo un numero $D(A)$ con le proprietà della @sec:volume. La seconda proprietà di quella sezione, la dilatazione, è metà di una regola più forte. Tieni ferme tutte le righe tranne la riga $i$. Allora $D$ è una funzione lineare della riga $i$: rispetta somme e multipli di quella riga, come il prodotto $A\mathbf{x}$ rispetta somme e multipli di $\mathbf{x}$ (@prop:mulvec-linear).

Per una somma, prendi due parallelogrammi con uno spigolo comune $\mathbf{u}$ e secondi spigoli $\mathbf{v}$ e $\mathbf{w}$. L'altezza di $\mathbf{v} + \mathbf{w}$ rispetto alla retta di $\mathbf{u}$ è la somma delle altezze di $\mathbf{v}$ e $\mathbf{w}$. Quindi l'area su $\mathbf{u}$, $\mathbf{v} + \mathbf{w}$ è la somma delle altre due aree, come mostra la @fig:linearity-in-a-row. Per le aree con segno questo vale sempre: $D(\mathbf{u}, \mathbf{v} + \mathbf{w}) = D(\mathbf{u}, \mathbf{v}) + D(\mathbf{u}, \mathbf{w})$. In coordinate è la regola $a(d + d') - b(c + c') = (ad - bc) + (ad' - bc')$.

::: figure fig:linearity-in-a-row {fig=a1-linearity-in-a-row width=0.95}
L'area è lineare in uno spigolo. (a) I parallelogrammi su $\mathbf{u} = (3, 0)$, $\mathbf{v} = (0.5, 1)$ e su $\mathbf{u}$, $\mathbf{w} = (1, 1.5)$ hanno aree 3 e 4.5. (b) Il parallelogramma su $\mathbf{u}$ e $\mathbf{v} + \mathbf{w} = (1.5, 2.5)$ ha altezza $1 + 1.5$ rispetto alla retta di $\mathbf{u}$, e area $3 + 4.5 = 7.5$.
:::

::: definition def:determinant (Determinante)
Una funzione determinante per matrici $n \times n$ è una regola $D$ che assegna un numero $D(A)$ a ogni matrice $A$ di tipo $n \times n$, con queste tre proprietà:

1. $D$ è lineare in ogni riga: se le altre righe restano fisse, allora $D(\dots, \mathbf{r} + \mathbf{s}, \dots) = D(\dots, \mathbf{r}, \dots) + D(\dots, \mathbf{s}, \dots)$ e $D(\dots, c\mathbf{r}, \dots) = c\, D(\dots, \mathbf{r}, \dots)$ in ogni posizione;
2. se due righe di $A$ sono uguali, allora $D(A) = 0$;
3. $D(I) = 1$.

Per il @thm:det-unique esiste esattamente una funzione determinante per ogni $n$. Il suo valore in $A$ è il **determinante** di $A$, scritto $\det A$ o $|A|$.
:::

Nella notazione con le barre verticali, le righe stanno tra due barre verticali: $\begin{vmatrix} a & b \\ c & d \end{vmatrix} = \det \begin{bmatrix} a & b \\ c & d \end{bmatrix}$. Per $n = 1$ l'unica funzione determinante è $D([a]) = a$, poiché $D([a]) = a\,D([1]) = a$ per le regole 1 e 3.

Le tre regole bastano per calcolare. Ecco il caso $2 \times 2$. Scrivi le righe come $(a, b) = a\mathbf{e}_1 + b\mathbf{e}_2$ e $(c, d) = c\mathbf{e}_1 + d\mathbf{e}_2$, e usa la regola 1 nella riga 1 e poi nella riga 2:
$$ D\!\begin{bmatrix} a & b \\ c & d \end{bmatrix} = ac\, D(\mathbf{e}_1, \mathbf{e}_1) + ad\, D(\mathbf{e}_1, \mathbf{e}_2) + bc\, D(\mathbf{e}_2, \mathbf{e}_1) + bd\, D(\mathbf{e}_2, \mathbf{e}_2) . $$
La regola 2 elimina il primo e l'ultimo termine, e la regola 3 dà $D(\mathbf{e}_1, \mathbf{e}_2) = 1$. La proposizione seguente dà $D(\mathbf{e}_2, \mathbf{e}_1) = -1$. Quindi
$$ \det \begin{bmatrix} a & b \\ c & d \end{bmatrix} = ad - bc , $$ {#eq:det-two}
l'area con segno della @sec:volume, e il numero che nell'@eq:inverse-two decide se la matrice è invertibile.

## Tre conseguenze

Le tre regole danno l'effetto di ogni operazione per righe del Capitolo 2.

::: proposition prop:axiom-consequences (Operazioni per righe e funzione determinante)
Sia $D$ una funzione determinante e sia $A$ una matrice $n \times n$.

1. Se $A$ ha una riga nulla, allora $D(A) = 0$.
2. Se $B$ si ottiene da $A$ scambiando due righe, allora $D(B) = -D(A)$.
3. Se $B$ si ottiene da $A$ sommando $c$ volte la riga $j$ alla riga $i$, con $i \neq j$, allora $D(B) = D(A)$.
:::

::: proof
1. Una riga nulla è $0$ volte sé stessa, quindi per la regola 1 $D(A) = 0 \cdot D(A) = 0$.

3. Per la regola 1 nella riga $i$, $D(\dots, \mathbf{r}_i + c\mathbf{r}_j, \dots, \mathbf{r}_j, \dots) = D(\dots, \mathbf{r}_i, \dots, \mathbf{r}_j, \dots) + c\, D(\dots, \mathbf{r}_j, \dots, \mathbf{r}_j, \dots)$. L'ultima matrice ha la riga $j$ in due posizioni, quindi per la regola 2 il suo valore è 0.

2. Scriviamo solo le righe $i$ e $j$, poiché le altre restano fisse. La matrice con $\mathbf{r}_i + \mathbf{r}_j$ in entrambe le posizioni ha due righe uguali. Per la regola 2 e poi per la regola 1 in entrambe le posizioni,
$$ 0 = D(\mathbf{r}_i + \mathbf{r}_j, \mathbf{r}_i + \mathbf{r}_j) = D(\mathbf{r}_i, \mathbf{r}_i) + D(\mathbf{r}_i, \mathbf{r}_j) + D(\mathbf{r}_j, \mathbf{r}_i) + D(\mathbf{r}_j, \mathbf{r}_j) . $$
Il primo e l'ultimo termine sono 0 per la regola 2. Quindi $D(\mathbf{r}_j, \mathbf{r}_i) = -D(\mathbf{r}_i, \mathbf{r}_j)$.
:::

La terza operazione per righe del Capitolo 2, $R_i \to cR_i$ con $c \neq 0$, moltiplica $D$ per $c$; questa è la regola 1. Quindi ogni operazione per righe moltiplica il valore di $D$ per un numero che non dipende da $D$: per $-1$, per $c$ o per $1$. La parte 3 è lo scorrimento della @fig:shear-preserves-area, ora in ogni dimensione.

## Esattamente un determinante

::: theorem thm:det-unique (Esistenza e unicità del determinante)
Per ogni $n \ge 1$ esiste esattamente una funzione determinante per matrici $n \times n$.
:::

::: proof
Primo: ce n'è al massimo una. Siano $D$ e $D'$ due funzioni determinanti e sia $A$ una matrice $n \times n$. La riduzione di Gauss-Jordan (@alg:gauss-jordan) trasforma $A$ in forma a scala ridotta $R$ mediante operazioni per righe. Per la @prop:axiom-consequences e la regola 1, ogni operazione moltiplica $D$ e $D'$ per lo stesso numero non nullo. Quindi $D(R) = m\,D(A)$ e $D'(R) = m\,D'(A)$ con un numero $m \neq 0$. Se $R = I$, allora $D(R) = D'(R) = 1$ per la regola 3. Se $R \neq I$, allora $R$ ha meno di $n$ pivot, quindi la sua ultima riga è nulla, e $D(R) = D'(R) = 0$ per la parte 1 della @prop:axiom-consequences. In entrambi i casi $D(R) = D'(R)$, e dunque $D(A) = D'(A)$.

Secondo: ce n'è almeno una. Il @thm:det-formula nella @sec:permutations scrive una funzione esplicita e ne verifica le tre regole.
:::

::: lean thm:det-unique
:::

La dimostrazione dell'unicità è anche un metodo. Calcola $\det A$ dalle operazioni che riducono $A$, e la @sec:by-elimination lo rende veloce. L'esistenza richiede più lavoro, perché il metodo non dimostra che due riduzioni diverse di $A$ diano lo stesso numero. Una formula che non dipende da alcuna scelta risolve il problema.

::: remark rem:exchange-rule (Un'altra forma della regola 2)
Molti testi prendono come regola 2 la parte 2 della @prop:axiom-consequences: lo scambio di due righe cambia il segno. Per i numeri reali e complessi le due forme dicono la stessa cosa. Se due righe di $A$ sono uguali, il loro scambio lascia $A$ invariata e cambia il segno di $D(A)$, quindi $D(A) = -D(A)$ e $D(A) = 0$. L'ultimo passo divide per 2. Nel campo con i due elementi 0 e 1 della @sec:general-solution, dove $1 + 1 = 0$, la forma con lo scambio non dice nulla sulle righe uguali, e la regola 2 è quella giusta. L'@exr:lights-out calcola in quel campo.
:::

::: pitfall pit:det-sum
Il determinante è lineare in ogni riga, non nell'intera matrice. In generale $\det(A + B) \neq \det A + \det B$. Per $A = B = I_2$ il primo membro è $\det(2I_2) = 4$ e il secondo è 2.
:::

::: pitfall pit:det-scalar
Moltiplicare l'intera matrice per $c$ moltiplica ciascuna delle sue $n$ righe per $c$. Quindi $\det(cA) = c^n \det A$, non $c \det A$. Raddoppiare tutti gli spigoli di un cubo nello spazio moltiplica il suo volume per $2^3 = 8$.
:::

::: check chk:three-rules
1. Usa solo le tre regole per calcolare $\det \begin{bmatrix} 0 & 3 \\ 2 & 0 \end{bmatrix}$.
2. Una matrice $A$ di tipo $3 \times 3$ ha $\det A = 5$. Calcola $\det(2A)$, $\det(-A)$ e il determinante della matrice con le righe 1 e 3 di $A$ scambiate.
3. La riga 3 di $A$ è la riga 1 più la riga 2. Dimostra che $\det A = 0$.
:::
