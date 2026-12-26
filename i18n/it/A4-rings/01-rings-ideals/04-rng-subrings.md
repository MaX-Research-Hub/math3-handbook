---
title: Sottoanelli
source: content/A4-rings/01-rings-ideals/04-rng-subrings.md
source_hash: "d9ef73e1"
translator: agent
reviewed_by: ""
---

I interi gaussiani sono contenuti in $\mathbb{C}$ e usano le operazioni di $\mathbb{C}$. A3 ha chiamato [[subgroup|sottogruppo]] un sottoinsieme di un gruppo che è un gruppo rispetto alla stessa operazione. Un sottoanello è la stessa idea per gli anelli.

## Il criterio per i sottoanelli

::: definition def:rng-subring (Sottoanello)
Un sottoinsieme $S$ di un anello $R$ è un **sottoanello** di $R$ quando $S$ è un anello rispetto all'addizione e alla moltiplicazione di $R$, con la stessa identità $1$ di $R$.
:::

::: lean def:rng-subring
:::

Come per i sottogruppi, non è necessario verificare tutti gli assiomi. Le leggi di associatività e distributività valgono in $S$ perché valgono in $R$.

::: proposition prop:rng-subring-test (Criterio per i sottoanelli)
Un sottoinsieme $S$ di un anello $R$ è un sottoanello esattamente quando:

1. $1 \in S$;
2. $a - b \in S$ per ogni $a, b \in S$;
3. $ab \in S$ per ogni $a, b \in S$.
:::

::: proof
Un sottoanello ha queste proprietà, poiché è chiuso rispetto alle operazioni e contiene $1$ e gli opposti dei suoi elementi. Viceversa, supponiamo che $S$ abbia le tre proprietà. Per i punti 1 e 2, $S$ non è vuoto ed è chiuso rispetto a $a - b$, quindi è un sottogruppo di $(R, +)$ per il criterio per i sottogruppi di A3 (@prop:cos-subgroup-test). È abeliano poiché lo è $R$. Per il punto 3, la moltiplicazione di $R$ induce una moltiplicazione su $S$. È associativa e distributiva rispetto all'addizione, poiché queste leggi valgono per tutti gli elementi di $R$. Infine, $1 \in S$ è un'identità per $S$.
:::

::: lean prop:rng-subring-test
:::

::: example ex:rng-subrings (Sottoanelli)
1. Ciascun anello nella catena $\mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}$ è un sottoanello del successivo.
2. $\mathbb{Z}[i]$ è un sottoanello di $\mathbb{C}$ e $\mathbb{Z}[\sqrt{2}]$ è un sottoanello di $\mathbb{R}$: entrambi contengono $1$, e le formule della @sec:rng-examples mostrano che sono chiusi rispetto a differenze e prodotti.
3. Sia $R$ un anello commutativo. Le matrici diagonali formano un sottoanello di $M_n(R)$. Lo stesso vale per le matrici triangolari superiori, poiché il prodotto di due matrici triangolari superiori è una matrice triangolare superiore. Le matrici strettamente triangolari superiori non formano un sottoanello, poiché non contengono $I_n$.
4. Le funzioni continue formano un sottoanello $C[0, 1]$ dell'anello di tutte le funzioni $[0, 1] \to \mathbb{R}$. Le funzioni polinomiali formano un sottoanello di $C[0, 1]$.
5. I polinomi costanti formano un sottoanello di $R[x]$, ed è una copia di $R$. Identifichiamo $R$ con questo sottoanello.
:::

## Sottoinsiemi che non sono sottoanelli

La condizione $1 \in S$ è fondamentale. I numeri interi pari $2\mathbb{Z}$ sono chiusi rispetto a differenze e prodotti, ma non contengono $1$, quindi non sono un sottoanello di $\mathbb{Z}$.

::: pitfall pit:rng-other-identity (Un anello contenuto in un anello con un'altra identità)
Un sottoinsieme può essere un anello con una propria identità e non essere un sottoanello. In $\mathbb{Z}/6$, l'insieme $S = \{0, 3\}$ è chiuso rispetto a somme e prodotti, e $3 \cdot 3 = 9 = 3$. Quindi $S$ è un anello con identità $3$, una copia di $\mathbb{Z}/2$. Ma l'identità di $\mathbb{Z}/6$ è $1$, che non appartiene a $S$, quindi $S$ non è un sottoanello. Allo stesso modo, $R \times \{0\}$ in $R \times R$ è un anello con identità $(1, 0)$, e non è un sottoanello quando $1 \neq 0$ in $R$.
:::

## Intersezioni e sottoanelli generati

L'intersezione di qualsiasi famiglia di sottoanelli di $R$ è un sottoanello, poiché ciascuna delle tre proprietà della @prop:rng-subring-test vale in ogni sottoanello della famiglia. Per un sottoinsieme $X$ di $R$, l'intersezione di tutti i sottoanelli che contengono $X$ è il più piccolo sottoanello che contiene $X$. Lo chiamiamo il sottoanello generato da $X$.

Ad esempio, il sottoanello di $\mathbb{C}$ generato da $i$ è $\mathbb{Z}[i]$. Infatti, un sottoanello che contiene $i$ contiene $1$, e quindi tutte le somme $a + bi$ con $a$ e $b$ interi. Viceversa, $\mathbb{Z}[i]$ è un sottoanello che contiene $i$. Allo stesso modo, il sottoanello generato da $\sqrt{2}$ in $\mathbb{R}$ è $\mathbb{Z}[\sqrt{2}]$. Il sottoanello di $\mathbb{R}$ generato da $\sqrt[3]{2}$ richiede anche il quadrato $\sqrt[3]{4}$, ed è l'insieme dei numeri $a + b\sqrt[3]{2} + c\sqrt[3]{4}$ con $a, b, c$ interi.

## Il centro

::: definition def:rng-center (Centro di un anello)
Il centro di un anello $R$ è l'insieme $Z(R) = \{a \in R : ab = ba \text{ per ogni } b \in R\}$.
:::

::: lean def:rng-center
:::

Il centro è un sottoanello. Contiene $1$. Se $a$ e $a'$ commutano con ogni $b$, allora $(a - a')b = ab - a'b = ba - ba' = b(a - a')$ e $(aa')b = a(ba') = (ab)a' = b(aa')$. Quindi $Z(R)$ soddisfa il criterio per i sottoanelli. L'anello $R$ è commutativo esattamente quando $Z(R) = R$. Il centro del gruppo $R^{\times}$ nel senso di A3 è un insieme diverso: il [[center-of-group|centro]] del gruppo degli elementi invertibili.

::: proposition prop:rng-matrix-center (Il centro di un anello di matrici)
Sia $F$ un campo e sia $n \geq 1$. Il centro di $M_n(F)$ è l'insieme delle matrici scalari $cI_n$ con $c \in F$.
:::

::: proof
Una matrice scalare commuta con ogni matrice, poiché $(cI_n)B = cB = B(cI_n)$. Viceversa, sia $A$ una matrice che commuta con ogni matrice, e usiamo le matrici $E_{ij}$ dell'@eq:rng-matrix-units. Il prodotto $AE_{ij}$ ha la colonna $j$ uguale alla colonna $i$ di $A$ ed è $0$ altrove. Il prodotto $E_{ij}A$ ha la riga $i$ uguale alla riga $j$ di $A$ ed è $0$ altrove. Confrontiamo i due prodotti in posizione $(i, j)$ e nelle altre posizioni della riga $i$ e della colonna $j$. Per $i \neq j$ ciò dà $A_{ii} = A_{jj}$ e $A_{ki} = 0$ per $k \neq i$. Quindi $A$ è diagonale con elementi diagonali uguali.
:::

::: lean prop:rng-matrix-center
:::

Il centro dei quaternioni è $\mathbb{R}$, i quaternioni della forma $a + 0i + 0j + 0k$. Un numero reale commuta con tutti i quaternioni. Viceversa, se $q = a + bi + cj + dk$ commuta con $i$, allora $c = d = 0$, e se commuta anche con $j$, allora $b = 0$.

::: check chk:rng-subrings
1. $\{a + 2bi : a, b \in \mathbb{Z}\}$ è un sottoanello di $\mathbb{Z}[i]$? E $\{2a + bi : a, b \in \mathbb{Z}\}$?
2. L'insieme delle matrici reali $2 \times 2$ con determinante $1$ è un sottoanello di $M_2(\mathbb{R})$?
3. L'insieme delle matrici $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix}$ con $a, b \in \mathbb{R}$ è un sottoanello di $M_2(\mathbb{R})$? È commutativo?
4. Dimostra che $q = a + bi + cj + dk$ commuta con $i$ esattamente quando $c = d = 0$.
:::
