---
title: Gruppi abeliani liberi
source: content/A3-groups/08-abelian-groups/02-fab-free.md
source_hash: "cc3e7403"
translator: agent
reviewed_by: ""
---

I vettori $e_1 = (1, 0)$ e $e_2 = (0, 1)$ generano $\mathbb{Z}^2$, e fanno di più: ogni elemento di $\mathbb{Z}^2$ è una combinazione $x e_1 + y e_2$ in un solo modo. I vettori $u = (2, 1)$ e $v = (3, 2)$ fanno lo stesso. Per scrivere $(x, y) = a u + b v$ risolviamo $2a + 3b = x$ e $a + 2b = y$, e otteniamo
$$ a = 2x - 3y, \qquad b = 2y - x , $$
che sono interi per tutti gli interi $x$ e $y$. I vettori $(2, 1)$ e $(1, 3)$ non generano $\mathbb{Z}^2$. Lo stesso calcolo dà $a = (3x - y)/5$ e $b = (2y - x)/5$, che non sono interi per $(x, y) = (1, 0)$. La @fig:fab-lattice-bases mostra le tre coppie. Il parallelogramma di una coppia che genera $\mathbb{Z}^2$ ha area 1 e non contiene altri punti della griglia. Il parallelogramma di $(2, 1)$ e $(1, 3)$ ha area 5 e contiene altri quattro punti.

::: figure fig:fab-lattice-bases {fig=a3-fab-lattice-bases width=1.0}
Tre coppie di vettori in $\mathbb{Z}^2$ e i parallelogrammi che generano. (a) La base standard. (b) I vettori $(2, 1)$ e $(3, 2)$ formano un'altra base di $\mathbb{Z}^2$; il loro parallelogramma ha area 1. (c) I vettori $(2, 1)$ e $(1, 3)$ generano un sottoreticolo di indice 5; i quattro punti interni al loro parallelogramma non sono combinazioni a coefficienti interi dei due vettori.
:::

## Basi

::: definition def:fab-free-abelian (Gruppo abeliano libero)
Una *base* di un gruppo abeliano $F$ è un elenco $f_1, \dots, f_n$ di elementi di $F$ tale che ogni elemento di $F$ è una combinazione $a_1 f_1 + \dots + a_n f_n$ con interi $a_i$ in un solo modo. Un **gruppo abeliano libero** è un gruppo abeliano dotato di una base finita. Consideriamo libero anche il gruppo banale, con la base vuota.
:::

Un elenco $f_1, \dots, f_n$ è una base di $F$ esattamente quando l'applicazione $\mathbb{Z}^n \to F$, $(a_1, \dots, a_n) \mapsto a_1 f_1 + \dots + a_n f_n$, è un isomorfismo. L'applicazione è suriettiva quando gli $f_i$ generano $F$, ed è iniettiva quando l'unica combinazione uguale a $0$ ha tutti gli $a_i = 0$. Quindi un gruppo abeliano libero con una base di $n$ elementi è isomorfo a $\mathbb{Z}^n$. Questo è l'analogo di una [[basis|base]] di uno spazio vettoriale (@def:basis), con gli interi al posto degli scalari di un campo.

L'analogia ha dei limiti. Un gruppo abeliano libero è privo di torsione, poiché $n f = 0$ con $n \neq 0$ obbliga ogni coefficiente di $f$ a essere $0$. Quindi $\mathbb{Z}/2$ non è libero: il suo generatore $1$ soddisfa $2 \cdot 1 = 0$. In uno spazio vettoriale ogni elenco indipendente si estende a una base, ma $2 \in \mathbb{Z}$ è indipendente e non fa parte di una base di $\mathbb{Z}$, poiché le uniche basi di $\mathbb{Z}$ sono $1$ e $-1$.

## Cambiamenti di base

Scriviamo i vettori $f_1, \dots, f_n$ di $\mathbb{Z}^n$ come righe di una matrice $B$ di tipo $n \times n$. La combinazione $a_1 f_1 + \dots + a_n f_n$ è il vettore riga $aB$, dove $a = (a_1, \dots, a_n)$.

::: proposition prop:fab-unimodular (Basi di $\mathbb{Z}^n$)
Le righe di una matrice $B$ di tipo $n \times n$ a interi formano una base di $\mathbb{Z}^n$ esattamente quando $\det B = \pm 1$.
:::

::: proof
Supponiamo che le righe formino una base. Ogni $e_i$ è una combinazione a coefficienti interi delle righe, quindi esiste una matrice $C$ a interi con $CB = I$. Per la regola del prodotto (@thm:det-product), $\det C \cdot \det B = 1$. Entrambi i fattori sono interi, quindi $\det B = \pm 1$.

Viceversa, supponiamo che $\det B = \pm 1$. Per la @prop:adjugate, $B^{-1} = (\det B)^{-1} \operatorname{adj} B = \pm \operatorname{adj} B$. L'aggiunta è fatta di cofattori di $B$, che sono interi. Quindi $C = B^{-1}$ è una matrice a coefficienti interi. Ogni $x \in \mathbb{Z}^n$ è $x = (xC) B$, una combinazione a coefficienti interi delle righe con coefficienti $xC$. La combinazione è unica, poiché $aB = a'B$ dà $a = a'$ moltiplicando per $C$.
:::

Una matrice quadrata a interi con determinante $\pm 1$ si dice *unimodulare*. Queste matrici formano un gruppo rispetto alla moltiplicazione, $\mathrm{GL}_n(\mathbb{Z})$, poiché l'inversa di una è ancora una matrice a coefficienti interi con determinante $\pm 1$. Per $u = (2, 1)$ e $v = (3, 2)$ il determinante è $2 \cdot 2 - 1 \cdot 3 = 1$, e la formula per $a$ e $b$ all'inizio della sezione è la matrice inversa. Per $(2, 1)$ e $(1, 3)$ il determinante è $5$.

## Il rango

Il gruppo $\mathbb{Z}^2$ ha basi di due elementi, e tutte le sue basi sembrano avere due elementi. Per gli spazi vettoriali questa è l'invarianza della dimensione. Su $\mathbb{Z}$ ci riduciamo a un conteggio.

::: theorem thm:fab-rank-invariant (Il rango è ben definito)
Se $\mathbb{Z}^m \cong \mathbb{Z}^n$, allora $m = n$. Quindi due basi qualsiasi di un gruppo abeliano libero hanno lo stesso numero di elementi.
:::

::: proof
Sia $\varphi \colon \mathbb{Z}^m \to \mathbb{Z}^n$ un isomorfismo. Manda $2\mathbb{Z}^m$, l'insieme dei doppi $2x$, su $2\mathbb{Z}^n$, poiché $\varphi(2x) = 2\varphi(x)$ e $\varphi$ è suriettiva. Quindi $\varphi$ induce un isomorfismo
$$ \mathbb{Z}^m / 2\mathbb{Z}^m \to \mathbb{Z}^n / 2\mathbb{Z}^n . $$
Un vettore di $\mathbb{Z}^m$ appartiene a $2\mathbb{Z}^m$ esattamente quando tutte le sue coordinate sono pari. Quindi due vettori appartengono alla stessa classe laterale quando le loro coordinate coincidono modulo 2, e il quoziente ha $2^m$ elementi. Allo stesso modo il secondo quoziente ha $2^n$ elementi. Quindi $2^m = 2^n$ e $m = n$.
:::

::: definition def:fab-rank (Rango)
Il **rango** di un gruppo abeliano libero $F$ è il numero di elementi di una base di $F$. Per il @thm:fab-rank-invariant non dipende dalla base.
:::

## Sottogruppi di gruppi liberi

In uno spazio vettoriale di dimensione $n$ ogni sottospazio ha dimensione al più $n$. Lo stesso vale per i sottogruppi di $\mathbb{Z}^n$, con una nuova dimostrazione, poiché non possiamo dividere.

::: theorem thm:fab-subgroup-free (Sottogruppi di $\mathbb{Z}^n$)
Ogni sottogruppo $H$ di $\mathbb{Z}^n$ è libero di rango al più $n$.
:::

::: proof
Procediamo per induzione su $n$. Per $n = 0$ il gruppo $\mathbb{Z}^0$ è banale, e lo è anche $H$.

Sia $n \geq 1$, e sia $\pi \colon \mathbb{Z}^n \to \mathbb{Z}$ l'applicazione che manda un vettore nella sua ultima coordinata. L'immagine $\pi(H)$ è un sottogruppo di $\mathbb{Z}$, quindi $\pi(H) = d\mathbb{Z}$ per un intero $d \geq 0$, per il @thm:cos-subgroups-of-z. Il nucleo $H' = \{ h \in H : \pi(h) = 0 \}$ è un sottogruppo della copia $\mathbb{Z}^{n-1} \times \{0\}$ di $\mathbb{Z}^{n-1}$. Per induzione, $H'$ ha una base $h_1, \dots, h_k$ con $k \leq n - 1$.

Se $d = 0$, allora $H = H'$ e abbiamo finito. Altrimenti scegliamo $h \in H$ con $\pi(h) = d$. Dimostriamo che $h_1, \dots, h_k, h$ è una base di $H$. Sia $x \in H$. Allora $\pi(x) = cd$ per un intero $c$, quindi $x - ch$ appartiene a $H$ e ha ultima coordinata $0$. Quindi $x - ch \in H'$, e $x - ch = a_1 h_1 + \dots + a_k h_k$. Questo scrive $x$ come combinazione. Per l'unicità, supponiamo che $a_1 h_1 + \dots + a_k h_k + ch = 0$. Applichiamo $\pi$: $cd = 0$, quindi $c = 0$. Allora $a_1 = \dots = a_k = 0$, poiché gli $h_i$ formano una base di $H'$. Quindi $H$ è libero di rango $k + 1 \leq n$.
:::

La dimostrazione è una versione della riduzione a forma a scala. Nella base che si costruisce, ogni vettore ha il suo ultimo elemento non nullo più a destra del vettore precedente. Due avvertenze. Un sottogruppo di rango $n$ può non essere tutto $\mathbb{Z}^n$; il sottogruppo $2\mathbb{Z}$ di $\mathbb{Z}$ ha rango 1. E una base di $H$ può non estendersi a una base di $\mathbb{Z}^n$. La @sec:fab-structure trova una base di $\mathbb{Z}^n$ e una base di $H$ che si adattano insieme.

::: corollary cor:fab-subgroup-fg (I sottogruppi sono finitamente generati)
Ogni sottogruppo di un gruppo abeliano finitamente generato è finitamente generato.
:::

::: proof
Sia $G$ generato da $n$ elementi, sia $\varphi \colon \mathbb{Z}^n \to G$ l'applicazione della @prop:fab-quotient-of-zn, e sia $H \leq G$. L'immagine inversa $\varphi^{-1}(H)$ è un sottogruppo di $\mathbb{Z}^n$, quindi ha una base finita per il @thm:fab-subgroup-free. Le immagini dei vettori della base generano $\varphi(\varphi^{-1}(H)) = H$, poiché $\varphi$ è suriettiva.
:::

::: check chk:fab-free
1. Le righe di $\begin{pmatrix} 3 & 5 \\ 4 & 7 \end{pmatrix}$ formano una base di $\mathbb{Z}^2$? Scrivi $(1, 0)$ come combinazione delle righe.
2. Dimostra che $\mathbb{Z}/3$ non ha una base.
3. Sia $H = \{(x, y) \in \mathbb{Z}^2 : x + y \text{ è pari}\}$. Segui la dimostrazione del @thm:fab-subgroup-free per trovare una base di $H$.
:::
