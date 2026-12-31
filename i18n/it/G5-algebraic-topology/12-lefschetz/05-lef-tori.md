---
title: Applicazioni dei tori
source: content/G5-algebraic-topology/12-lefschetz/05-lef-tori.md
source_hash: "bedceec2"
translator: agent
reviewed_by: ""
---

Su un toro il teorema fa di più che trovare un punto fisso. Per le applicazioni lineari conta tutti i punti fissi, e il conteggio è $|L(f)|$ quando $L(f) \neq 0$.

## Applicazioni lineari del toro

Sia $T^n = \mathbb{R}^n / \mathbb{Z}^n$ e sia $A$ una matrice $n \times n$ a coefficienti interi. Poiché $A \mathbb{Z}^n \subseteq \mathbb{Z}^n$, l'applicazione $x \mapsto A x$ di $\mathbb{R}^n$ induce un'applicazione
$$ f_A \colon T^n \to T^n , \qquad f_A(x + \mathbb{Z}^n) = A x + \mathbb{Z}^n . $$
Per $n = 1$ questa è $z \mapsto z^d$ con $A = (d)$. L'applicazione $f_A$ è un omeomorfismo quando $\det A = \pm 1$, poiché in quel caso $A^{-1}$ è una matrice a coefficienti interi.

Il laccio $t \mapsto t e_j$, $0 \le t \le 1$, è la $j$-esima circonferenza di $T^n$. La sua immagine $t \mapsto t A e_j$ si solleva al cammino da $0$ alla colonna $A e_j$, quindi è omotopa al laccio di $\sum_i a_{ij} e_i$. Quindi $f_*$ è la matrice $A$ su $\pi_1(T^n) \cong \mathbb{Z}^n$, e su $H_1(T^n) \cong \mathbb{Z}^n$ per il @thm:shom-hurewicz.

::: theorem thm:lef-torus (Punti fissi delle applicazioni lineari dei tori) {lean="none: the proof needs the homology of the torus, which this library has not stated yet"}
Sia $A$ una matrice $n \times n$ a coefficienti interi.

1. $L(f_A) = \det(I - A)$.
2. Se $\det(I - A) \neq 0$, allora $f_A$ ha esattamente $|\det(I - A)|$ punti fissi, i punti $x + \mathbb{Z}^n$ con $(A - I) x \in \mathbb{Z}^n$.
:::

::: proof
Parte 1. Siano $\alpha_1, \ldots, \alpha_n$ la base di $H^1(T^n)$ duale alle circonferenze, come nella @prop:cup-tn. Per la @prop:coh-free-case, $f^*$ su $H^1$ è la trasposta di $f_*$, quindi $f^* \alpha_i = \sum_j a_{ij} \alpha_j$. Per $S = \{ i_1 < \cdots < i_k \}$, espandi $f^* \alpha_S = f^* \alpha_{i_1} \cdots f^* \alpha_{i_k}$ con le regole $\alpha_j^2 = 0$ e $\alpha_j \alpha_l = - \alpha_l \alpha_j$. Il coefficiente di $\alpha_S$ è la somma alternata sugli ordini di $S$, che è il minore $\det A_{S S}$ sulle righe e colonne in $S$. Quindi $\operatorname{tr} f^*|_{H^k} = \sum_{|S| = k} \det A_{S S}$. Ancora per la @prop:coh-free-case, $f_*$ su $H_k$ ha la stessa traccia, quindi
$$ L(f_A) = \sum_{S \subseteq \{ 1, \ldots, n \}} (-1)^{|S|} \det A_{S S} . $$
La $j$-esima colonna di $I - A$ è $e_j - A e_j$. Il determinante è lineare in ogni colonna, quindi $\det(I - A)$ è una somma sugli insiemi $S$ di colonne in cui prendi $- A e_j$. In quel termine, lo sviluppo lungo le colonne $e_j$ con $j \notin S$ lascia $(-1)^{|S|} \det A_{S S}$. Quindi le due somme coincidono.

Parte 2. Un punto $x + \mathbb{Z}^n$ è fisso quando $A x - x \in \mathbb{Z}^n$. Poni $B = A - I$, con $\det B = \pm \det(I - A) \neq 0$. L'applicazione $x \mapsto B x$ è una biiezione da $B^{-1} \mathbb{Z}^n / \mathbb{Z}^n$, l'insieme dei punti fissi, su $\mathbb{Z}^n / B \mathbb{Z}^n$. Per il @thm:fab-smith, $B = P D Q$ con $P$ e $Q$ unimodulari e una diagonale $D$ con gli elementi $d_1, \ldots, d_n$. Quindi $\mathbb{Z}^n / B \mathbb{Z}^n \cong \mathbb{Z}^n / D \mathbb{Z}^n$, che ha $|d_1 \cdots d_n| = |\det B|$ elementi.
:::

In ogni punto fisso, $f_A$ somiglia all'applicazione lineare $A$ vicino a un punto fisso di $\mathbb{R}^n$. Tutti contano con lo stesso segno, il segno di $\det(I - A)$, quindi il numero di punti fissi è $|L(f_A)|$. Per un'applicazione qualsiasi i punti fissi hanno dei segni, gli indici dei punti fissi, e la loro somma è $L(f)$. Qui l'indice resta senza definizione.

## L'applicazione del gatto

Prendi
$$ A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad \det A = 1 , \qquad \operatorname{tr} A = 3 . $$ {#eq:lef-cat-matrix}
L'applicazione $f_A$ è un omeomorfismo di $T^2$. Dilata il quadrato unitario lungo l'autovettore dell'autovalore $\lambda = \frac{3 + \sqrt{5}}{2}$ e lo comprime lungo l'altro, poi taglia e rimette i pezzi nel quadrato (@fig:lef-cat-map).

::: figure fig:lef-cat-map {fig=g5-lef-cat-map width=0.95}
(a) L'immagine del quadrato unitario con $A$, il parallelogramma con vertici $0$, $(2, 1)$, $(3, 2)$, $(1, 1)$. (b) Il parallelogramma tagliato lungo le rette di $\mathbb{Z}^2$, e i suoi pezzi riportati nel quadrato unitario con vettori a coordinate intere. Riempiono il quadrato una volta, poiché $\det A = 1$.
:::

::: proposition prop:lef-cat-map (L'applicazione del gatto) {lean="none: the proof needs the homology of the torus, which this library has not stated yet"}
Per la matrice $A$ dell'@eq:lef-cat-matrix, $L(f_A) = -1$, e $0$ è l'unico punto fisso di $f_A$. L'applicazione $f_{A^2}$ ha i $5$ punti fissi $\frac{k}{5}(1, 2)$ per $k = 0, \ldots, 4$, modulo $\mathbb{Z}^2$.
:::

::: proof
Vale $\det(I - A) = (1 - 2)(1 - 1) - (-1)(-1) = -1$. Quindi il @thm:lef-torus dà $L(f_A) = -1$ e un punto fisso, che è $0$. Poi $A^2 =  \begin{pmatrix} 5 & 3 \\ 3 & 2 \end{pmatrix}$ e $\det(I - A^2) = (-4)(-1) - 9 = -5$. Quindi $f_{A^2}$ ha $5$ punti fissi. Per $x = \frac{1}{5}(1, 2)$, $(A^2 - I) x = \frac{1}{5}(4 + 6, 3 + 2) = (2, 1) \in \mathbb{Z}^2$. Quindi i $5$ multipli di $x$ sono fissi, e sono distinti modulo $\mathbb{Z}^2$.
:::

I quattro punti con $k \neq 0$ non sono fissi per $f_A$. Poiché $A x = \frac{1}{5}(4, 3) \equiv 4 x$, l'applicazione $f_A$ moltiplica $k$ per $4 \equiv -1$ modulo $5$. Quindi scambia $k = 1$ con $k = 4$ e $k = 2$ con $k = 3$: due orbite di periodo $2$ (@fig:lef-periodic). La funzione `TorusFixed` in `examples/G5/lefschetz/lefschetz.go` elenca i punti fissi di $f_A$ per ogni $A$, e `TorusCount` restituisce $|\det(I - A)|$.

::: figure fig:lef-periodic {fig=g5-lef-periodic width=0.5}
I $5$ punti fissi di $f_{A^2}$ nel quadrato unitario, i punti $\frac{k}{5}(1, 2)$ modulo $\mathbb{Z}^2$, ognuno con il suo $k$. Il punto $0$ è fisso per $f_A$, e le frecce mostrano le due orbite $\{ \frac{1}{5}(1, 2), \frac{1}{5}(4, 3) \}$ e $\{ \frac{1}{5}(2, 4), \frac{1}{5}(3, 1) \}$ di periodo $2$.
:::

::: algorithm alg:lef-torus (Punti fissi di un'applicazione lineare del toro)
1. In ingresso: una matrice $A$ di tipo $n \times n$ a coefficienti interi con $D = \det(I - A) \neq 0$
2. restituisci il conteggio $|D|$ del @thm:lef-torus
3. per elencare i punti, osserva che $D (A - I)^{-1}$ è una matrice a coefficienti interi per la formula dell'aggiunta, quindi ogni punto fisso $x$ soddisfa $|D| x \in \mathbb{Z}^n$
4. per $n = 2$: per ogni $i \in \{ 0, \ldots, |D| - 1 \}$, risolvi la congruenza $(A - I) (i, j) \equiv 0$ modulo $|D|$ in $j$, ed elenca i punti $\frac{1}{|D|}(i, j)$
:::

Il passo 4 risolve, per ogni $i$, una congruenza $b j \equiv c$ modulo $|D|$, dove $b$ è l'elemento in alto a destra di $A - I$. Ha al massimo $\gcd(b, D)$ soluzioni. Quindi il passo richiede circa $|D| \gcd(b, D)$ operazioni: $|D|$ quando $b$ è primo rispetto a $D$, e fino a $|D|^2$ quando $|D|$ divide $b$. Per le applicazioni $f_{A^n}$ dell'applicazione del gatto, i conteggi $|\det(I - A^n)|$ per $n = 1, \ldots, 5$ sono $1$, $5$, $16$, $45$, $121$, e i test in Go li verificano rispetto agli elenchi.

## Il numero di Nielsen

Il teorema dà un minimo per il numero dei punti fissi solo quando $L(f) \neq 0$, e quel minimo è soltanto $1$. Nielsen definì un numero più preciso $N(f)$, il **numero di Nielsen** di $f$. Divise i punti fissi di $f$ in classi: due punti fissi stanno nella stessa classe quando un cammino dall'uno all'altro è omotopo alla sua immagine con $f$, con gli estremi fissi. Ogni classe ha un indice, e $N(f)$ conta le classi con indice non nullo. Il numero di Nielsen è un invariante di omotopia, e ogni applicazione omotopa a $f$ ha almeno $N(f)$ punti fissi. Per le applicazioni lineari dei tori con $\det(I - A) \neq 0$, ogni punto fisso è una classe a sé, e $N(f_A) = |\det(I - A)|$. Quindi nessuna applicazione omotopa a $f_A$ ha meno punti fissi di $f_A$. Questi fatti restano senza dimostrazione.

::: check chk:lef-tori
1. Calcola $L(f_A)$ per $A = -I$ su $T^2$, ed elenca i punti fissi.
2. Dimostra che $f_A$ per $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ha $L(f_A) = 0$, e trova i suoi punti fissi.
3. Verifica la formula $\det(I - A) = 1 - \operatorname{tr} A + \det A$ per matrici $2 \times 2$, e usala per $A^2$ dell'@eq:lef-cat-matrix.
:::
