---
title: Gruppi diedrali
source: content/A3-groups/01-symmetries/04-grp-dihedral.md
source_hash: "5a66e91f"
translator: agent
reviewed_by: ""
---

Il quadrato ha 8 simmetrie, il triangolo 6 e il fiocco di neve, che ha le simmetrie di un esagono regolare, 12. Questa sezione dimostra lo schema per ogni poligono regolare: un $n$-gono regolare ha esattamente $2n$ simmetrie. Sono generate da da una rotazione e da una riflessione.

## Tre punti fissano una simmetria

::: lemma lem:grp-three-points (Tre punti fissano un'applicazione che conserva le distanze)
Sia $g$ un'applicazione del piano in sé che conserva le distanze. Se $g$ fissa tre punti $A$, $B$, $C$ non allineati, allora $g$ è l'identità. Quindi due applicazioni di questo tipo che coincidono in $A$, $B$ e $C$ sono uguali.
:::

::: proof
Sia $P$ un punto qualsiasi e $P' = g(P)$. Allora $|P' - A| = |g(P) - g(A)| = |P - A|$, e lo stesso vale per $B$ e $C$. Supponiamo che $P' \neq P$. I punti equidistanti da $P$ e da $P'$ formano una retta, l'asse del segmento $PP'$. Quindi $A$, $B$ e $C$ stanno su quella retta, il che è falso. Perciò $P' = P$ per ogni $P$. Per la seconda affermazione, siano $g$ e $h$ biiezioni che conservano le distanze e coincidono in $A$, $B$, $C$. Allora $h^{-1}g$ conserva le distanze e fissa i tre punti, quindi $h^{-1}g = e$ e $g = h$.
:::

## La rotazione e la riflessione

Sia $n \geq 3$ e sia $P$ un $n$-gono regolare con centro $O$. Numera i suoi vertici $p_1, p_2, \dots, p_n$ in senso antiorario. Leggiamo gli indici modulo $n$, quindi $p_{n+1} = p_1$ e $p_0 = p_n$.

::: definition def:grp-dihedral (Gruppo diedrale)
Il **gruppo diedrale** $D_n$ è il gruppo delle simmetrie di un $n$-gono regolare, con la composizione come operazione. In esso, $r$ è la rotazione di $360/n$ gradi attorno al centro in senso antiorario, e $s$ è la riflessione rispetto alla retta per il centro e il vertice $p_1$.
:::

La rotazione $r$ manda ogni vertice $p_k$ in $p_{k+1}$. La riflessione $s$ fissa $p_1$ e manda $p_k$ in $p_{2-k}$: scambia $p_2$ con $p_n$, $p_3$ con $p_{n-1}$, e così via. Alcuni testi scrivono $D_{2n}$ per questo gruppo, indicando l'ordine nell'indice. Il nome viene dal greco per «due facce»: un poligono regolare ritagliato in cartoncino ha due facce, e le riflessioni lo girano.

::: theorem thm:grp-dihedral-elements (Gli elementi di $D_n$)
Il gruppo $D_n$ ha esattamente $2n$ elementi,
$$ e, \ r, \ r^2, \ \dots, \ r^{n-1}, \qquad s, \ rs, \ r^2 s, \ \dots, \ r^{n-1} s . $$
Le potenze $r^k$ sono le rotazioni di $360k/n$ gradi, e le $r^k s$ sono riflessioni.
:::

::: proof
Sia $g$ una simmetria di $P$. Come nella @sec:grp-symmetries, $g$ manda vertici in vertici, poiché un vertice è un punto di $P$ che non è interno a nessun segmento contenuto in $P$. La distanza da $p_i$ a $p_j$ è minima quando i due sono vicini, cioè quando $j = i \pm 1$. Quindi $g$ manda vicini in vicini. Sia $g(p_1) = p_{1+k}$. Allora $g(p_2)$ è un vicino di $p_{1+k}$, quindi è $p_{2+k}$ oppure $p_k$.

Nel primo caso $g$ coincide con $r^k$ in $p_1$ e $p_2$. Coincide anche in $p_3$: questo è il vicino di $p_2$ diverso da $p_1$, quindi $g(p_3)$ è il vicino di $p_{2+k}$ diverso da $p_{1+k}$, cioè $p_{3+k}$. I punti $p_1$, $p_2$, $p_3$ non sono allineati, quindi $g = r^k$ per il @lem:grp-three-points. Nel secondo caso $g$ coincide con $r^k s$ in $p_1$ e $p_2$, poiché $r^k s$ manda $p_1$ in $p_{1+k}$ e $p_2$ in $p_{n+k} = p_k$. Lo stesso ragionamento dà $g = r^k s$.

Quindi ogni simmetria è nell'elenco. I $2n$ elementi dell'elenco sono distinti, poiché mandano la coppia $(p_1, p_2)$ in $2n$ coppie diverse. Ciascuna $r^k s$ inverte l'ordine dei vertici attorno al centro, quindi non è una rotazione. Le matrici in fondo a questa sezione mostrano che è una riflessione.
:::

## Calcoli in $D_n$

Un prodotto in $D_n$ si calcola con tre regole.

::: proposition prop:grp-dihedral-relations (Le regole di $D_n$)
In $D_n$,
$$ r^n = e, \qquad s^2 = e, \qquad srs = r^{-1} . $$
Perciò $s r^k = r^{-k} s$ per ogni intero $k$, e ogni riflessione $r^k s$ è la propria inversa.
:::

::: proof
La rotazione $r^n$ è di $360$ gradi, che è $e$. Una riflessione fatta due volte è $e$. Per la terza regola, confrontiamo $srs$ e $r^{-1}$ su due vertici vicini. L'applicazione $srs$ manda $p_1$ in $s(r(p_1)) = s(p_2) = p_n$, e $p_2$ in $s(r(p_n)) = s(p_1) = p_1$. La rotazione $r^{-1}$ manda $p_1$ in $p_n$ e anche lei $p_2$ in $p_1$. Come nella dimostrazione del @thm:grp-dihedral-elements, una simmetria è determinata dalle immagini di due vertici vicini, quindi $srs = r^{-1}$.

Da $srs = r^{-1}$ e $s = s^{-1}$ si ricava $sr = r^{-1}s$. Allora $sr^k = r^{-1}sr^{k-1} = \dots = r^{-k}s$ per $k \geq 1$, e il caso $k < 0$ segue prendendo gli inversi. Infine $(r^k s)(r^k s) = r^k r^{-k} s s = e$.
:::

La @fig:grp-dihedral-polygon illustra la terza regola su un pentagono. Con le regole, ogni prodotto si riduce alla forma normale $r^a$ oppure $r^a s$. Per tutti gli interi $a$ e $b$,
$$ r^a \cdot r^b = r^{a+b}, \quad r^a \cdot r^b s = r^{a+b} s, \quad r^a s \cdot r^b = r^{a-b} s, \quad r^a s \cdot r^b s = r^{a-b} , $$ {#eq:grp-dihedral-products}
con gli esponenti letti modulo $n$. Per esempio, in $D_4$, $(rs)(r^3 s) = r^{1-3} = r^{-2} = r^2$.

::: figure fig:grp-dihedral-polygon {fig=a3-grp-dihedral-polygon width=0.95}
La regola $srs = r^{-1}$ su un pentagono regolare. Da sinistra: la situazione iniziale, dopo $s$ (la riflessione rispetto all'asse verticale tratteggiato), dopo $r$ (la rotazione di $72$ gradi in senso antiorario), e dopo $s$ di nuovo. L'ultimo pentagono è il primo ruotato di un passo in senso orario.
:::

::: example ex:grp-dihedral-table-rule (Leggere la tabella del triangolo)
Per $n = 3$, l'@eq:grp-dihedral-products dà la tabella della @fig:grp-triangle-table. La riga $s$ e la colonna $r$ contengono $s \cdot r = r^0 s \cdot r^1 = r^{-1} s = r^2 s$. La riga $r^2 s$ e la colonna $rs$ contengono $r^{2-1} = r$. Le quattro formule sono i quattro blocchi della figura: rotazione per rotazione è una rotazione, e riflessione per riflessione è una rotazione.
:::

## D_n come gruppo di matrici

Metti il centro del poligono nell'origine e il vertice $p_1$ in $(1, 0)$. Allora i vertici sono $p_k = (\cos\theta_k, \sin\theta_k)$ con $\theta_k = 2\pi(k - 1)/n$. Sia $\theta = 2\pi/n$. La rotazione $r$ e la riflessione $s$ rispetto all'asse orizzontale sono le matrici ortogonali
$$ r = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}, \qquad s = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix} . $$
I loro prodotti sono
$$ r^k = \begin{bmatrix} \cos k\theta & -\sin k\theta \\ \sin k\theta & \cos k\theta \end{bmatrix}, \qquad r^k s = \begin{bmatrix} \cos k\theta & \sin k\theta \\ \sin k\theta & -\cos k\theta \end{bmatrix} . $$
Per la @prop:orth-two-by-two, la matrice $r^k s$ è la riflessione rispetto alla retta per l'origine con angolo $k\theta/2 = \pi k/n$. Quindi gli assi delle $n$ riflessioni sono distanziati di $180/n$ gradi. Per $n$ dispari ogni asse passa per un vertice e per il punto medio del lato opposto. Per $n$ pari, metà degli assi passa per due vertici opposti e metà per i punti medi di due lati opposti, come nel quadrato della @fig:grp-opening.

Quindi $D_n$ è un insieme di $2n$ matrici in $\mathrm{O}(2)$, chiuso rispetto ai prodotti e agli inversi. Le rotazioni $r^k$ hanno determinante $1$ e le riflessioni $r^k s$ hanno determinante $-1$. Poiché il determinante di un prodotto è il prodotto dei determinanti, un prodotto di due riflessioni è una rotazione, come mostra la tabella del triangolo.

Le stesse regole hanno senso anche per $n = 2$. Un «poligono» con due vertici è un segmento, e il gruppo generato dal mezzo giro $r$ e dalla riflessione $s$ è il gruppo di Klein a quattro elementi. Alcuni testi ammettono anche $n = 1$, e allora $D_1$ ha due elementi, $e$ e $s$.

::: check chk:grp-dihedral
1. Scrivi $r^3 s r^2$ in $D_5$ nella forma normale $r^a s$.
2. Qual è l'inverso di $r^2$ in $D_6$? E di $r^2 s$?
3. Quali elementi di $D_4$ commutano con ogni elemento di $D_4$?
:::
