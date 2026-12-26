---
title: Moduli liberi
source: content/A4-rings/08-modules/05-modh-free.md
source_hash: "1963dbcf"
translator: agent
reviewed_by: ""
---

## Basi

Le parole di A1 valgono anche qui. Una famiglia $(e_i)_{i \in I}$ di elementi di un $R$-modulo $M$ *genera* $M$ quando ogni elemento è una combinazione $r_1 e_{i_1} + \dots + r_k e_{i_k}$ di un numero finito di essi. È *linearmente indipendente* quando una combinazione di questo tipo di $e_i$ distinti è $0$ solo se tutti i suoi coefficienti sono $0$. Una *base* è una famiglia linearmente indipendente che genera $M$.

::: definition def:modh-free (Modulo libero)
Un $R$-modulo è un **modulo libero** quando ammette una base.
:::

::: lean def:modh-free
:::

Se $(e_i)$ è una base di $M$, allora ogni $m \in M$ è una combinazione degli $e_i$ in un modo unico, come in A1. Quindi $M$ è isomorfo alla somma diretta di copie di $R$, una per ogni $i$. Quando la base ha $n$ elementi, $M \cong R^n$.

::: example ex:modh-free (Liberi e non liberi)
1. $R^n$ è libero, con la base $e_1, \dots, e_n$ delle colonne standard. $R[x]$ è libero, con la base $1, x, x^2, \dots$.
2. Un gruppo abeliano libero di A3, Capitolo 8 è un $\mathbb{Z}$-modulo libero, e viceversa.
3. Per $n \geq 2$, $\mathbb{Z}/n$ non è libero su $\mathbb{Z}$. Ogni elemento $m$ soddisfa $nm = 0$ con $n \neq 0$, quindi nessun elemento è linearmente indipendente, e l'unico modulo con base vuota è $0$.
4. L'anello $\mathbb{Z}/6$ è libero come modulo su sé stesso, con base $1$. Il suo sottomodulo $\{0, 2, 4\}$ non è libero su $\mathbb{Z}/6$: ogni suo elemento $m$ soddisfa $3m = 0$ con $3 \neq 0$ in $\mathbb{Z}/6$.
:::

Quindi un sottomodulo di un modulo libero non è necessariamente libero. Su un dominio a ideali principali lo è, per il Capitolo 9.

::: pitfall pit:modh-basis (Insiemi generatori e insiemi indipendenti)
In uno spazio vettoriale ogni insieme generatore contiene una base, e ogni insieme indipendente è contenuto in una base. Su $\mathbb{Z}$ nessuna delle due proprietà vale. L'insieme $\{2, 3\}$ genera $\mathbb{Z}$, poiché $3 - 2 = 1$, ma non è indipendente, poiché $3 \cdot 2 - 2 \cdot 3 = 0$. Nessun suo sottoinsieme è una base: $\{2\}$ e $\{3\}$ non generano. L'insieme $\{2\}$ è indipendente, ma non è contenuto in alcuna base. Le uniche basi di $\mathbb{Z}$ sono $\{1\}$ e $\{-1\}$.
:::

## La proprietà universale

Il pregio di una base è che le applicazioni uscenti da un modulo libero possono essere costruite liberamente.

::: theorem thm:modh-free-universal (Applicazioni uscenti da un modulo libero)
Sia $M$ un $R$-modulo libero con base $(e_i)_{i \in I}$, e sia $N$ un $R$-modulo. Per ogni famiglia $(n_i)_{i \in I}$ di elementi di $N$ esiste esattamente un omomorfismo $\varphi: M \to N$ tale che $\varphi(e_i) = n_i$ per ogni $i$.
:::

::: proof
Ogni $m \in M$ è $\sum_i r_i e_i$ per un'unica famiglia $(r_i)$ con solo un numero finito di $r_i \neq 0$. Poniamo $\varphi(m) = \sum_i r_i n_i$. Questa definizione è ben posta per l'unicità degli $r_i$. È un omomorfismo, poiché i coefficienti di $m + m'$ e di $rm$ sono $r_i + r'_i$ e $r r_i$. Inoltre manda $e_i$ in $n_i$. Qualsiasi omomorfismo $\psi$ con $\psi(e_i) = n_i$ soddisfa $\psi(m) = \sum_i r_i \psi(e_i) = \varphi(m)$, quindi $\varphi$ è l'unico.
:::

::: lean thm:modh-free-universal
:::

Il teorema mostra che ogni modulo è un quoziente di un modulo libero.

::: proposition prop:modh-quotient-of-free (Ogni modulo è un quoziente di un modulo libero)
Sia $(m_i)_{i \in I}$ una famiglia che genera l'$R$-modulo $M$, e sia $F$ libero con base $(e_i)_{i \in I}$. L'omomorfismo $\pi: F \to M$ con $\pi(e_i) = m_i$ è suriettivo, e $M \cong F / \ker \pi$. Se $M$ è generato da $n$ elementi, allora $M \cong R^n / K$ per un sottomodulo $K$ di $R^n$.
:::

::: proof
L'applicazione $\pi$ esiste per il @thm:modh-free-universal. La sua immagine contiene ogni $m_i$, quindi è $M$. Applichiamo il primo teorema di isomorfismo (@thm:modh-isomorphism-theorems).
:::

::: lean prop:modh-quotient-of-free
:::

## Matrici

Un omomorfismo $\varphi: R^m \to R^n$ è determinato dalle colonne $\varphi(e_1), \dots, \varphi(e_m)$ di $R^n$. Mettiamole una accanto all'altra in una matrice $A$, di tipo $n \times m$, su $R$. Allora $\varphi(v) = Av$ per ogni colonna $v$.

::: proposition prop:modh-free-matrices (Gli omomorfismi di moduli liberi sono matrici)
L'applicazione $A \mapsto (v \mapsto Av)$ è un isomorfismo di $R$-moduli dalle matrici $n \times m$ su $R$ a $\operatorname{Hom}_R(R^m, R^n)$. La composizione di $v \mapsto Bv$ e $v \mapsto Av$ è $v \mapsto ABv$. L'applicazione $v \mapsto Av$ su $R^n$ è un isomorfismo esattamente quando $\det A$ è un elemento invertibile di $R$.
:::

::: proof
Per il @thm:modh-free-universal ogni omomorfismo deriva da un'unica matrice, la matrice con colonne $\varphi(e_j)$. Le somme, i multipli scalari e le composizioni corrispondono, come in A1. Per l'ultima parte, il determinante e l'aggiunta sono definiti su ogni anello commutativo con le stesse formule che su un campo. Le identità $\det(AB) = \det A \det B$ e $A \operatorname{adj}(A) = \operatorname{adj}(A) A = (\det A) I$ valgono anche lì. Ogni elemento di ciascun membro è un polinomio negli elementi di $A$ e $B$, a coefficienti interi. I due membri coincidono per tutti gli elementi reali, quindi sono uguali come polinomi, e di conseguenza coincidono per elementi di qualsiasi anello commutativo. Se $\det A = u$ è un elemento invertibile, allora $u^{-1}\operatorname{adj}(A)$ è un'inversa di $A$. Se $AB = I$, allora $\det A \det B = 1$, quindi $\det A$ è un elemento invertibile.
:::

::: lean prop:modh-free-matrices
:::

Quindi gli automorfismi di $\mathbb{Z}^n$ sono le matrici a elementi interi con determinante $\pm 1$, come in A3 (@prop:fab-unimodular). Su $F[x]$ sono le matrici a elementi polinomiali il cui determinante è una costante non nulla.

## Il rango

Su un campo, uno spazio con una base di $m$ vettori e una base di $n$ vettori ha $m = n$. Su un anello commutativo non nullo vale lo stesso, e la dimostrazione riduce il problema a un campo.

Per un ideale $I$ di $R$ e un modulo $M$, sia $IM$ il sottomodulo generato dai prodotti $am$ con $a \in I$ e $m \in M$. Il quoziente $M/IM$ è un modulo su $R/I$, con $(r + I)(m + IM) = rm + IM$. Questa definizione è ben posta, poiché $am \in IM$ per $a \in I$.

::: theorem thm:modh-rank (Il rango è ben definito)
Sia $R$ un anello commutativo non nullo. Se $R^m \cong R^n$, allora $m = n$. Quindi tutte le basi di un modulo libero con una base finita hanno lo stesso numero di elementi.
:::

::: proof
L'anello $R$ ha un ideale massimale $\mathfrak{m}$, per la @prop:rquo-maximal-exists, e $k = R/\mathfrak{m}$ è un campo (@thm:rquo-prime-maximal). In $R^n$ il sottomodulo $\mathfrak{m}R^n$ è l'insieme delle colonne con tutti gli elementi in $\mathfrak{m}$. Quindi la riduzione di ogni elemento modulo $\mathfrak{m}$ dà un isomorfismo $R^n / \mathfrak{m}R^n \cong k^n$ di spazi vettoriali su $k$.

Sia $\varphi: R^m \to R^n$ un isomorfismo. L'isomorfismo manda $\mathfrak{m}R^m$ in $\mathfrak{m}R^n$, poiché $\varphi(am) = a\varphi(m)$, e il suo inverso manda $\mathfrak{m}R^n$ in $\mathfrak{m}R^m$. Quindi $\varphi$ induce un isomorfismo $R^m/\mathfrak{m}R^m \to R^n/\mathfrak{m}R^n$, ed è $k$-lineare. Quindi $k^m \cong k^n$ come spazi vettoriali su $k$, e $m = n$ per la dimensione di A1.

Se $M$ ha basi con $m$ e con $n$ elementi, allora $R^m \cong M \cong R^n$, e quindi $m = n$.
:::

::: lean thm:modh-rank
:::

::: definition def:modh-rank (Rango di un modulo libero)
Il **rango di un modulo libero** $M$ con una base finita è il numero degli elementi di una base.
:::

::: lean def:modh-rank
:::

Per $R = \mathbb{Z}$ il rango è il rango di un gruppo abeliano libero (A3, @thm:fab-rank-invariant). Lì la dimostrazione riduce modulo $2$: è la stessa dimostrazione con $\mathfrak{m} = 2\mathbb{Z}$.

## I razionali non sono liberi

Un gruppo abeliano privo di torsione non è necessariamente libero. I razionali sono l'esempio standard.

::: proposition prop:modh-q-not-free (I razionali non sono liberi sugli interi)
Il $\mathbb{Z}$-modulo $\mathbb{Q}$ non è libero.
:::

::: proof
Due elementi non nulli qualsiasi $a/b$ e $c/d$ di $\mathbb{Q}$ sono linearmente dipendenti su $\mathbb{Z}$:
$$ bc \cdot \frac{a}{b} - ad \cdot \frac{c}{d} = ac - ac = 0 , $$
e $bc \neq 0$. Quindi una base di $\mathbb{Q}$ ha al più un elemento. Non è vuota, poiché $\mathbb{Q} \neq 0$. Se $\{q\}$ fosse una base, allora $q \neq 0$ e $\mathbb{Q} = \mathbb{Z}q$. Ma $q/2 \notin \mathbb{Z}q$, poiché $q/2 = nq$ darebbe $n = 1/2$.
:::

::: lean prop:modh-q-not-free
:::

La @fig:modh-q-not-free mostra l'idea della dimostrazione. Un sottomodulo ciclico $\mathbb{Z}q$ con $q \neq 0$ non contiene $q/2$, e la catena $\mathbb{Z} \subset \tfrac12\mathbb{Z} \subset \tfrac14\mathbb{Z} \subset \cdots$ non termina mai all'interno di $\mathbb{Q}$. La stessa dimostrazione mostra che $\mathbb{Q}$ non è finitamente generato su $\mathbb{Z}$ (@exr:modh-q-not-free).

::: figure fig:modh-q-not-free {fig=a4-modh-q-not-free width=0.8}
I sottomoduli $\mathbb{Z}$, $\tfrac12\mathbb{Z}$, $\tfrac14\mathbb{Z}$ e $\tfrac18\mathbb{Z}$ di $\mathbb{Q}$, disegnati su quattro copie dell'intervallo da $0$ a $2$. Ogni riga contiene i punti della riga superiore, e un nuovo punto a metà strada tra due punti consecutivi. Nessuna riga contiene tutti i punti della riga successiva.
:::

::: check chk:modh-free
1. Trova una base del sottomodulo $\{(a, b) \in \mathbb{Z}^2 : a + b \text{ è pari}\}$ di $\mathbb{Z}^2$.
2. $\begin{pmatrix} 2 & 3 \\ 1 & 2 \end{pmatrix}$ è un automorfismo di $\mathbb{Z}^2$? E $\begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}$?
3. $\mathbb{Z}[x]$ è libero su $\mathbb{Z}$? E $\mathbb{Z}[\tfrac12]$, l'insieme delle frazioni $a/2^k$?
:::
