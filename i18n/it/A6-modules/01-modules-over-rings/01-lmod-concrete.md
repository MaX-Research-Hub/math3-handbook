---
title: Moduli che hai incontrato
source: content/A6-modules/01-modules-over-rings/01-lmod-concrete.md
source_hash: "0d27e411"
translator: agent
reviewed_by: ""
---

In A4 abbiamo incontrato moduli su tre tipi di anello commutativo, e questa sezione li esamina di nuovo prima che l'anello perda la proprietà commutativa. In ogni caso un modulo è un insieme di oggetti che già conosciamo, con un pezzo di struttura in più.

## Moduli sugli interi e sugli interi modulo n

Un $\mathbb{Z}$-modulo è un gruppo abeliano, e ogni gruppo abeliano è un $\mathbb{Z}$-modulo in un unico modo, con $na = a + \dots + a$ (@prop:modh-abelian-z). L'anello non aggiunge nulla: i [[submodule|sottomoduli]] sono i sottogruppi e gli [[module-homomorphism|omomorfismi]] sono gli omomorfismi di gruppi. Così il gruppo $\mathbb{Z}/12$ è un $\mathbb{Z}$-modulo con sei sottomoduli, uno per ogni divisore di 12, e $\mathbb{Z}/4 \oplus \mathbb{Z}/2$ è un $\mathbb{Z}$-modulo con otto.

Un omomorfismo di anelli $\varphi: R \to S$ trasforma ogni $S$-modulo in un $R$-modulo, con $rm = \varphi(r)m$ (@ex:modh-examples). Per l'applicazione $\mathbb{Z} \to \mathbb{Z}/n$ vale anche il viceversa.

::: proposition prop:lmod-zn-modules (Moduli sugli interi modulo n)
Sia $n \geq 1$. Un $\mathbb{Z}/n$-modulo è la stessa cosa di un gruppo abeliano $A$ con $na = 0$ per ogni $a \in A$. Il prodotto è $(k + n\mathbb{Z})a = ka$.
:::

::: proof
Se $A$ è un $\mathbb{Z}/n$-modulo, allora è un $\mathbb{Z}$-modulo tramite $\mathbb{Z} \to \mathbb{Z}/n$, quindi $ka$ è il $k$-esimo multiplo di $a$, e $na = (n + n\mathbb{Z})a = 0 \cdot a = 0$. Viceversa, se $na = 0$ per ogni $a$, allora $ka$ dipende solo da $k + n\mathbb{Z}$, poiché $(k + nt)a = ka + t(na) = ka$. Così il prodotto $(k + n\mathbb{Z})a = ka$ è ben definito, e i quattro assiomi di un modulo valgono perché valgono per il prodotto di $\mathbb{Z}$.
:::

::: lean prop:lmod-zn-modules
:::

Quindi $\mathbb{Z}/4 \oplus \mathbb{Z}/2$ è un modulo su $\mathbb{Z}/4$ e su $\mathbb{Z}/8$, ma non su $\mathbb{Z}/2$, poiché $2 \cdot (1, 0) \neq 0$. Un modulo su $\mathbb{Z}/p$ con $p$ primo è uno spazio vettoriale sul campo $\mathbb{F}_p$.

## Moduli su k[x]

Sia $k$ un campo. Un $k[x]$-modulo è uno spazio vettoriale $V$ su $k$ con un'applicazione lineare $T: V \to V$, l'azione di $x$, e $f \cdot v = f(T)v$ (@def:rcf-module-of-operator). Quando $V = k^n$ e $T$ è una matrice $A$, scriviamo $V_A$. I sottomoduli di $V_A$ sono i sottospazi che $A$ manda in sé, e un omomorfismo $V_A \to V_B$ è un'applicazione lineare $P$ con $PA = BP$. Così $V_A \cong V_B$ esattamente quando $B = PAP^{-1}$ per una $P$ invertibile: moduli isomorfi sono matrici simili. A4, Capitolo 10 ha classificato questi moduli su un campo mediante le forme razionale e di Jordan (@thm:canf-rational, @thm:canf-jordan).

::: example ex:lmod-three-planes (Tre moduli sul piano)
Prendiamo $k = \mathbb{Q}$ e $V = \mathbb{Q}^2$.

1. $A = \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$. I sottomoduli sono $0$, i due assi e $V$. Una retta per $0$ che $A$ manda in sé è generata da un autovettore, e gli autovettori stanno sugli assi.
2. $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$. I sottomoduli sono $0$, la retta $\langle e_1 \rangle = \ker N$ e $V$. La retta $\langle e_1 \rangle$ non ha un complemento che sia un sottomodulo, quindi $V_N$ non si spezza come somma diretta di due rette.
3. $R = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, la rotazione di un angolo retto. Non ha autovettori in $\mathbb{Q}^2$, quindi i sottomoduli sono solo $0$ e $V$. Qui $x^2 + 1$ annulla ogni vettore, e $V_R \cong \mathbb{Q}[x]/(x^2 + 1) = \mathbb{Q}(i)$.
:::

I tre moduli hanno lo stesso spazio vettoriale e anelli di endomorfismi diversi. Le applicazioni $P$ con $PA = AP$ nel caso 1 sono le matrici diagonali. Nel caso 2 sono le matrici $aI + bN$, e nel caso 3 sono le matrici $aI + bR$, una copia di $\mathbb{Q}(i)$. La @sec:lmod-endomorphisms calcola anelli di questo tipo in generale.

## Moduli su k[x, y]

L'anello $k[x, y]$ dei polinomi in due variabili dà luogo a un nuovo tipo di modulo. Le sue due variabili commutano, quindi le loro azioni devono commutare.

::: proposition prop:lmod-commuting-pairs (Moduli su k[x, y]) {lean="none: this library has only one direction, and only for part 1"}
Sia $k$ un campo e $V$ uno spazio vettoriale su $k$.

1. Una struttura di $k[x, y]$-modulo su $V$ è la stessa cosa di una coppia di applicazioni lineari $X, Y: V \to V$ con $XY = YX$. Il prodotto è $f \cdot v = f(X, Y)v$.
2. I sottomoduli sono i sottospazi che sia $X$ sia $Y$ mandano in sé.
3. Per $V = k^n$, i moduli dati dalle coppie $(A, B)$ e $(A', B')$ sono isomorfi esattamente quando esiste una $P$ invertibile con $A' = PAP^{-1}$ e $B' = PBP^{-1}$.
:::

::: proof
1. Dato un modulo, siano $X$ e $Y$ le azioni di $x$ e $y$. Sono lineari, poiché le costanti agiscono come scalari. Commutano, perché $xy = yx$ nell'anello, quindi $XYv = x \cdot (y \cdot v) = (xy) \cdot v = (yx) \cdot v = YXv$. Viceversa, per $X$ e $Y$ che commutano il valore $f(X, Y)$ non dipende dall'ordine con cui sono scritti i monomi, e $(fg)(X, Y) = f(X, Y)g(X, Y)$ e $(f + g)(X, Y) = f(X, Y) + g(X, Y)$. Queste sono le proprietà che definiscono un modulo.
2. $f(X, Y)$ è una somma di prodotti di $X$, $Y$ e scalari.
3. Un omomorfismo è un'applicazione lineare $P$ con $P(f \cdot v) = f \cdot Pv$ per ogni $f$, e questo vale esattamente quando vale per $x$ e $y$, cioè quando $PA = A'P$ e $PB = B'P$. Un isomorfismo è una tale $P$ invertibile.
:::

Quindi un $k[x, y]$-modulo di dimensione $n$ è una coppia di matrici $n \times n$ che commutano, a meno di coniugio di entrambe con la stessa matrice. Per una matrice, le forme razionale e di Jordan forniscono un elenco di tutte le classi. Per due matrici un elenco del genere non è noto quando $n$ è grande. In dimensione 2 possiamo ancora farlo a mano.

::: example ex:lmod-pairs-plane (Coppie che commutano sul piano)
Sia $V = k^2$ e $X = A$ una delle matrici dell'@ex:lmod-three-planes, con $k = \mathbb{Q}$.

1. Per $A = \operatorname{diag}(1, 2)$, una matrice $B$ commuta con $A$ esattamente quando è diagonale. Quindi $B = \operatorname{diag}(b_1, b_2)$, e i sottomoduli della coppia sono quelli di $V_A$: $0$, i due assi e $V$.
2. Per $A = N$, le matrici che commutano con $N$ sono le $B = bI + cN$. Ciascuna manda $\langle e_1 \rangle$ in sé, quindi i sottomoduli sono di nuovo $0$, $\langle e_1 \rangle$ e $V$.
3. Per $A = 0$, ogni $B$ commuta con $A$, e la coppia $(0, B)$ è il $k[y]$-modulo $V_B$. Se anche $B = 0$, ogni sottospazio è un sottomodulo, e ce ne sono infiniti.
:::

La @fig:lmod-commuting-pair disegna i sottomoduli della coppia $(N, 0)$ e della coppia $(\operatorname{diag}(1, 2), \operatorname{diag}(3, 3))$ come reticoli. L'@exr:lmod-compute-pairs conta tutti i $k[x, y]$-moduli su $\mathbb{F}_2^2$ con un programma.

::: figure fig:lmod-commuting-pair {fig=a6-lmod-commuting-pair width=0.9}
I reticoli dei sottomoduli di due $\mathbb{Q}[x, y]$-moduli sul piano. A sinistra: $x$ agisce come $\operatorname{diag}(1, 2)$ e $y$ come $\operatorname{diag}(3, 3)$; il reticolo ha $0$, i due assi e il piano, come un rombo. A destra: $x$ agisce come la matrice nilpotente $N$ e $y$ come $0$; il reticolo è una catena $0 \subset \langle e_1 \rangle \subset \mathbb{Q}^2$. Un segmento unisce due sottomoduli quando uno contiene l'altro senza nulla in mezzo.
:::

::: check chk:lmod-concrete
1. $\mathbb{Z}/6$ è un modulo su $\mathbb{Z}/3$? E $\mathbb{Z}/3 \oplus \mathbb{Z}/3$?
2. Trova i sottomoduli di $V_A$ per $A = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ su $\mathbb{Q}$.
3. Le matrici $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ e $\begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$ definiscono un $\mathbb{Q}[x, y]$-modulo su $\mathbb{Q}^2$?
:::
