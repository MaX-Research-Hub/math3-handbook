---
title: Categorie additive
source: content/F6-category-theory/09-abelian-categories/02-abc-additive.md
source_hash: "dd52de03"
translator: agent
reviewed_by: ""
---

Questa sezione aggiunge a ogni insieme di morfismi la struttura di un gruppo abeliano. Una categoria con questa struttura è preadditiva. In una categoria preadditiva un prodotto finito è anche un coprodotto, e questo oggetto è un biprodotto. Una categoria preadditiva con un oggetto nullo e biprodotti è additiva, e in essa un morfismo tra biprodotti è una matrice di morfismi.

## Categorie preadditive

Due omomorfismi $f, g \colon A \to B$ di gruppi abeliani hanno la somma $(f + g)(x) = f(x) + g(x)$, che è a sua volta un omomorfismo. Con questa somma $\operatorname{Hom}(A, B)$ è un gruppo abeliano, e l'applicazione nulla è il suo elemento neutro. La composizione è distributiva rispetto alla somma: $h \circ (f + g) = h \circ f + h \circ g$ e $(f + g) \circ k = f \circ k + g \circ k$.

::: definition def:abc-preadditive (Categoria preadditiva)
Una **categoria preadditiva** è una categoria $\mathcal{C}$ insieme alla struttura di gruppo abeliano su ogni insieme $\operatorname{Hom}(X, Y)$, tale che la composizione è bilineare: per tutti i morfismi $k \colon W \to X$, $f, g \colon X \to Y$ e $h \colon Y \to Z$,
$$ h \circ (f + g) = h \circ f + h \circ g , \qquad (f + g) \circ k = f \circ k + g \circ k . $$
:::

::: lean def:abc-preadditive
:::

La bilinearità dà $h \circ 0 = 0$ e $0 \circ k = 0$, e $h \circ (-f) = -(h \circ f)$. Seguono tre esempi.

1. Le categorie $\mathsf{Ab}$, $\mathsf{Mod}_R$ e $\mathsf{Vect}_K$ sono preadditive, con la somma puntuale degli omomorfismi. Per un anello commutativo $R$, ogni $\operatorname{Hom}(M, N)$ è perfino un $R$-modulo (@prop:modh-hom-module).
2. La categoria $\mathrm{Mat}_K$ è preadditiva: le matrici $n \times m$ formano un gruppo abeliano rispetto alla somma tra matrici, e il prodotto tra matrici è bilineare.
3. Un anello $R$ è una categoria preadditiva con un solo oggetto $\ast$. I morfismi $\ast \to \ast$ sono gli elementi di $R$, il composto $a \circ b$ è il prodotto $ab$, e la somma è la somma di $R$. Gli assiomi di una categoria preadditiva con un solo oggetto sono gli assiomi di un anello.

Una categoria preadditiva non ha necessariamente un oggetto nullo, come mostra l'anello $\mathbb{Z}$ con un solo oggetto. Quando ne ha uno, i suoi morfismi nulli sono gli elementi neutri dei gruppi $\operatorname{Hom}(X, Y)$. Un oggetto $Z$ è iniziale esattamente quando è terminale, e allora è un oggetto nullo. Infatti $Z$ è iniziale esattamente quando ogni gruppo $\operatorname{Hom}(Z, Y)$ ha un solo elemento. Ciò vale esattamente quando $1_Z = 0$, poiché $f = f \circ 1_Z$ e $f \circ 0 = 0$. Lo stesso criterio $1_Z = 0$ vale esattamente quando $Z$ è terminale.

## Biprodotti

In $\mathsf{Ab}$ la somma diretta $A \oplus B$ ha le proiezioni $p_1(a, b) = a$ e $p_2(a, b) = b$, e le inclusioni $i_1(a) = (a, 0)$ e $i_2(b) = (0, b)$. Con le proiezioni è un prodotto, e con le inclusioni è un coprodotto (@def:lim-product). Cinque equazioni mettono in relazione le quattro applicazioni. In una categoria preadditiva $\mathcal{C}$, un **biprodotto** degli oggetti $A$ e $B$ è un oggetto $A \oplus B$ con morfismi $i_1 \colon A \to A \oplus B$, $i_2 \colon B \to A \oplus B$, $p_1 \colon A \oplus B \to A$ e $p_2 \colon A \oplus B \to B$ tali che
$$ p_1 i_1 = 1_A , \quad p_2 i_2 = 1_B , \quad p_2 i_1 = 0 , \quad p_1 i_2 = 0 , \quad i_1 p_1 + i_2 p_2 = 1_{A \oplus B} . $$
Un biprodotto di $n$ oggetti $A_1, \dots, A_n$ è un oggetto con morfismi $i_j \colon A_j \to A_1 \oplus \dots \oplus A_n$ e $p_j$ nella direzione opposta, con $p_k i_j = 1$ per $k = j$, $p_k i_j = 0$ per $k \ne j$, e $\sum_j i_j p_j = 1$. Per $n = 0$ l'ultima equazione dice $1 = 0$, quindi un biprodotto di nessun oggetto è un oggetto nullo. La @fig:abc-biproduct mostra le quattro applicazioni di un biprodotto di due oggetti.

::: figure fig:abc-biproduct {fig=f6-abc-biproduct width=0.95}
Un biprodotto di due oggetti con le sue quattro applicazioni, e le stesse quattro applicazioni per $\mathbb{Z} \oplus \mathbb{Z}$ in $\mathsf{Ab}$. A sinistra: gli oggetti $A$, $A \oplus B$ e $B$, le inclusioni $i_1$, $i_2$ e le proiezioni $p_1$, $p_2$. Le equazioni $p_1 \circ i_1 = 1$, $p_2 \circ i_2 = 1$, $p_2 \circ i_1 = 0$, $p_1 \circ i_2 = 0$ e $i_1 \circ p_1 + i_2 \circ p_2 = 1$ fanno di $A \oplus B$ un prodotto e un coprodotto. A destra: le quattro applicazioni per $\mathbb{Z} \oplus \mathbb{Z} = \mathbb{Z}^2$ come matrici intere. Il programma verifica le cinque equazioni come prodotti di matrici intere. Verifica inoltre che le proiezioni e le inclusioni danno il prodotto e il coprodotto su tutte le applicazioni da $\mathbb{Z}$ e verso $\mathbb{Z}$ con elementi da $-3$ a $3$.
:::

::: theorem thm:abc-biproduct (I biprodotti sono prodotti e coprodotti)
Sia $\mathcal{C}$ una categoria preadditiva, e siano $A$ e $B$ oggetti.

1. Se $(A \oplus B, i_1, i_2, p_1, p_2)$ è un biprodotto, allora $(A \oplus B, p_1, p_2)$ è un prodotto e $(A \oplus B, i_1, i_2)$ è un coprodotto di $A$ e $B$.
2. Se $(P, p_1, p_2)$ è un prodotto di $A$ e $B$, siano $i_1 \colon A \to P$ e $i_2 \colon B \to P$ i morfismi con $p_1 i_1 = 1$, $p_2 i_1 = 0$, $p_1 i_2 = 0$ e $p_2 i_2 = 1$. Allora $(P, i_1, i_2, p_1, p_2)$ è un biprodotto. L'enunciato duale vale per un coprodotto.
:::

::: proof
Per il punto 1, siano $f_1 \colon X \to A$ e $f_2 \colon X \to B$, e poniamo $u = i_1 f_1 + i_2 f_2$. Allora $p_1 u = p_1 i_1 f_1 + p_1 i_2 f_2 = f_1 + 0 = f_1$, e $p_2 u = f_2$ nello stesso modo. Se anche $v \colon X \to A \oplus B$ soddisfa $p_1 v = f_1$ e $p_2 v = f_2$, allora
$$ v = (i_1 p_1 + i_2 p_2) v = i_1 f_1 + i_2 f_2 = u . $$
Quindi $A \oplus B$ è un prodotto. Gli assiomi di una categoria preadditiva e di un biprodotto non cambiano quando si invertono tutti i morfismi e si scambiano $i_k$ con $p_k$. Quindi il ragionamento duale, con $u = g_1 p_1 + g_2 p_2$ per $g_1 \colon A \to Y$ e $g_2 \colon B \to Y$, mostra che $A \oplus B$ è un coprodotto.

Per il punto 2, le quattro equazioni $p_k i_j$ valgono per la scelta di $i_1$ e $i_2$. Poniamo $e = i_1 p_1 + i_2 p_2$. Allora $p_1 e = p_1 i_1 p_1 + p_1 i_2 p_2 = p_1$, e $p_2 e = p_2$ nello stesso modo. L'identità $1_P$ soddisfa anch'essa $p_1 1_P = p_1$ e $p_2 1_P = p_2$. Per l'unicità nella proprietà universale del prodotto, $e = 1_P$. Il ragionamento duale dimostra l'enunciato per un coprodotto.
:::

::: lean thm:abc-biproduct
:::

Quindi in una categoria preadditiva, un prodotto finito e un coprodotto finito degli stessi oggetti sono lo stesso oggetto. In $\mathsf{Ab}$ il prodotto $A \times B$ e la somma diretta $A \oplus B$ coincidono, come mostra A3. In $\mathsf{Grp}$ il prodotto $G \times H$ e il prodotto libero $G \ast H$ sono diversi, e l'@exr:abc-grp-not-additive mostra che $\mathsf{Grp}$ non ha una struttura preadditiva. L'@exr:abc-prove-biproduct scrive esplicitamente la metà del punto 1 sul coprodotto senza usare la dualità.

## Categorie additive e funtori additivi

::: definition def:abc-additive (Categoria additiva e funtore additivo)
Una **categoria additiva** è una categoria preadditiva che ha un oggetto nullo e un biprodotto di ogni coppia di oggetti. Un funtore $F \colon \mathcal{C} \to \mathcal{D}$ tra categorie preadditive è un **funtore additivo** se $F(f + g) = F(f) + F(g)$ per tutti i morfismi $f, g \colon X \to Y$ di $\mathcal{C}$.
:::

::: lean def:abc-additive
:::

Una categoria additiva ha un biprodotto di ogni famiglia finita di oggetti, per induzione sul numero di oggetti. Un funtore additivo conserva le cinque equazioni di un biprodotto, poiché queste usano solo composti, somme, elementi nulli e identità. Quindi manda ogni biprodotto in un biprodotto. Manda inoltre i morfismi nulli in morfismi nulli, poiché $F(0) = F(0 + 0) = F(0) + F(0)$. Seguono tre esempi di categorie additive.

1. Le categorie $\mathsf{Ab}$, $\mathsf{Mod}_R$ e $\mathsf{Vect}_K$, con la somma diretta come biprodotto (@def:modh-direct-sum).
2. La categoria $\mathrm{Mat}_K$. Il biprodotto di $m$ e $n$ è $m + n$, dove $i_1$ è la matrice $(m + n) \times m$ $\left(\begin{smallmatrix} I_m \\ 0 \end{smallmatrix}\right)$ e $p_1$ è la matrice $m \times (m + n)$ $\left(\begin{smallmatrix} I_m & 0 \end{smallmatrix}\right)$.
3. La sottocategoria piena di $\mathsf{Ab}$ dei [[free-abelian-group|gruppi abeliani liberi]] di rango finito, e la sottocategoria piena dei gruppi abeliani finiti. Ciascuna contiene $0$ ed è chiusa rispetto alle somme dirette.

Seguono tre esempi di funtori additivi.

1. Per un oggetto $X$ di una categoria preadditiva $\mathcal{C}$, il funtore Hom $\operatorname{Hom}(X, -)$ è un funtore additivo $\mathcal{C} \to \mathsf{Ab}$, poiché $(f + g) \circ h = f \circ h + g \circ h$. Lo stesso vale per $\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Ab}$.
2. Per un gruppo abeliano $B$, il funtore $- \otimes B \colon \mathsf{Ab} \to \mathsf{Ab}$ è additivo, poiché $(f + g) \otimes 1 = f \otimes 1 + g \otimes 1$. Il funtore $A \mapsto A / 2A$ è additivo, ed è isomorfo a $- \otimes \mathbb{Z}/2$.
3. Il funtore dimenticante $\mathsf{Mod}_R \to \mathsf{Ab}$ è additivo, poiché non cambia le somme degli omomorfismi.

Il funtore $A \mapsto A \oplus A$ su $\mathsf{Ab}$ è additivo, e il funtore $\mathsf{Ab} \to \mathsf{Set}$ che dimentica la struttura di gruppo non è affatto un funtore tra categorie preadditive. Un funtore tra categorie additive che conserva i biprodotti è additivo, poiché $f + g$ è il composto $X \to X \oplus X \to Y \oplus Y \to Y$ della diagonale, la matrice $\left(\begin{smallmatrix} f & 0 \\ 0 & g \end{smallmatrix}\right)$ e la codiagonale.

## Matrici di morfismi

Un omomorfismo $f \colon \mathbb{Z}^2 \to \mathbb{Z}^3$ è dato da una matrice intera $3 \times 2$, e ogni elemento è un omomorfismo $\mathbb{Z} \to \mathbb{Z}$. La @fig:abc-matrices ricava gli elementi con le inclusioni e le proiezioni dei biprodotti.

::: figure fig:abc-matrices {fig=f6-abc-matrices width=0.95}
Un morfismo $f \colon \mathbb{Z}^2 \to \mathbb{Z}^3$ in $\mathsf{Ab}$ è una matrice $3 \times 2$ di morfismi $\mathbb{Z} \to \mathbb{Z}$, e la composizione è il prodotto tra matrici. A sinistra: l'elemento $f_{ij} = p_i \circ f \circ i_j \colon \mathbb{Z} \to \mathbb{Z}$ è il composto dell'inclusione $i_j$, dell'applicazione $f$ e della proiezione $p_i$. A destra: per $f$ con le righe $(1, 2)$, $(0, 3)$, $(4, -1)$ e $g \colon \mathbb{Z}^3 \to \mathbb{Z}$ con la riga $(1, -1, 2)$, il composto $g \circ f$ è la riga $(9, -3)$. Il programma verifica ogni $f_{ij}$ rispetto a $p_i \circ f \circ i_j$, e verifica $g(f(x)) = 9 x_1 - 3 x_2$ per tutti gli $x$ in $\mathbb{Z}^2$ con elementi da $-3$ a $3$.
:::

::: proposition prop:abc-matrices (I morfismi tra biprodotti sono matrici)
Sia $\mathcal{C}$ una categoria additiva, e siano $A = A_1 \oplus \dots \oplus A_n$ e $B = B_1 \oplus \dots \oplus B_m$ biprodotti. Per $f \colon A \to B$ poni $f_{ij} = p_i f i_j \colon A_j \to B_i$. Allora
$$ f = \sum_{i = 1}^{m} \sum_{j = 1}^{n} i_i f_{ij} p_j , $$
quindi $f \mapsto (f_{ij})$ è una biiezione da $\operatorname{Hom}(A, B)$ alle matrici $m \times n$ con elementi $f_{ij} \in \operatorname{Hom}(A_j, B_i)$. Manda $f + g$ in $(f_{ij} + g_{ij})$. Per $g \colon B \to C = C_1 \oplus \dots \oplus C_l$, il composto ha elementi $(g f)_{kj} = \sum_i g_{ki} f_{ij}$.
:::

::: proof
Inserisci $1_B = \sum_i i_i p_i$ e $1_A = \sum_j i_j p_j$ ai due lati di $f$. La bilinearità dà $f = \sum_{i, j} i_i (p_i f i_j) p_j$, che è la formula indicata. Quindi gli elementi determinano $f$. Viceversa, per ogni matrice $(h_{ij})$ il morfismo $h = \sum_{i, j} i_i h_{ij} p_j$ soddisfa $p_k h i_l = h_{kl}$, poiché $p_k i_i = 0$ per $i \ne k$ e $p_j i_l = 0$ per $j \ne l$. Quindi l'applicazione è una biiezione. La somma si fa elemento per elemento, per bilinearità. Per il composto,
$$ (g f)_{kj} = p_k g f i_j = p_k g \Big( \sum_i i_i p_i \Big) f i_j = \sum_i g_{ki} f_{ij} . $$
:::

::: lean prop:abc-matrices
:::

In $\mathsf{Ab}$ con $A_j = B_i = \mathbb{Z}$, ogni $f_{ij}$ è una moltiplicazione per un intero, e la @prop:abc-matrices dà la matrice intera di $f$ (@prop:modh-free-matrices). Le applicazioni del biprodotto stesso sono matrici: $i_1 = \left(\begin{smallmatrix} 1 \\ 0 \end{smallmatrix}\right)$ e $p_1 = \left(\begin{smallmatrix} 1 & 0 \end{smallmatrix}\right)$. Per un anello $R$ e un modulo $M$, gli endomorfismi di $M^n$ sono le matrici $n \times n$ sull'anello $\operatorname{End}(M)$. Per $M = R$ quest'anello è $R^{\mathrm{op}}$ quando le applicazioni agiscono a sinistra, e si ritrovano le matrici di A4.

::: check chk:abc-additive
1. In $\mathsf{Ab}$, scrivi le quattro applicazioni del biprodotto $\mathbb{Z}/2 \oplus \mathbb{Z}/3$, e verifica le cinque equazioni.
2. Sia $f \colon A \oplus B \to A \oplus B$ la matrice $\left(\begin{smallmatrix} 1 & h \\ 0 & 1 \end{smallmatrix}\right)$ con $h \colon B \to A$. Trova l'inverso di $f$.
3. L'anello $\mathbb{Z}$, come categoria con un solo oggetto, è una categoria additiva?
:::
