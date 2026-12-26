---
title: Esercizi
source: content/A3-groups/08-abelian-groups/exercises.md
source_hash: "dd1a28a8"
translator: agent
reviewed_by: ""
---

::: exercise exr:fab-order-36 {level=1}
Elenca i gruppi abeliani di ordine 36 a meno di isomorfismo. Dai ciascuno tramite i suoi divisori elementari e tramite i suoi fattori invarianti.
:::

::: exercise exr:fab-which-iso {level=1}
Quali dei seguenti gruppi di ordine 72 sono isomorfi?
$$ \mathbb{Z}/6 \times \mathbb{Z}/12, \qquad \mathbb{Z}/2 \times \mathbb{Z}/36, \qquad \mathbb{Z}/4 \times \mathbb{Z}/18, \qquad \mathbb{Z}/3 \times \mathbb{Z}/24 . $$
:::

::: exercise exr:fab-convert {level=1}
1. Trova i divisori elementari del gruppo con fattori invarianti $2, 6, 60$.
2. Trova i fattori invarianti del gruppo con divisori elementari $2, 4, 3, 9, 5$.
:::

::: exercise exr:fab-smith-two {level=1}
Trova la forma di Smith di $A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$ mediante operazioni per righe e per colonne, e verificala con i minori. Qual è il gruppo $\mathbb{Z}^2 / R(A)$?
:::

::: exercise exr:fab-torsion-examples {level=1}
Trova il sottogruppo di torsione di ciascun gruppo.

1. $\mathbb{Z} \times \mathbb{Z}/4 \times \mathbb{Z}/6$.
2. $\mathbb{R}^\times$, i numeri reali non nulli con la moltiplicazione.
3. $\mathbb{C}^\times$, e i suoi elementi di ordine che divide 4.
:::

::: exercise exr:fab-primitive-root {level=1}
Dimostra che $2$ è una radice primitiva modulo 11 e modulo 13, e che non lo è modulo 7. Trova una radice primitiva modulo 17.
:::

::: exercise exr:fab-count {level=1}
Quanti gruppi abeliani ci sono di ordine 1000? Di ordine 360? Di ordine $p^2 q^3$, con $p$ e $q$ primi distinti?
:::

::: exercise exr:fab-smith-three {level=2}
Trova la forma di Smith di
$$ A = \begin{pmatrix} 6 & 4 & 2 \\ 4 & 8 & 6 \\ 2 & 6 & 10 \end{pmatrix} , $$
e il gruppo $\mathbb{Z}^3 / R(A)$. Verifica che il suo ordine è $\det A$.
:::

::: exercise exr:fab-z3-quotient {level=2}
Sia $L \leq \mathbb{Z}^3$ generato da $(2, 2, 2)$, $(0, 4, 4)$ e $(0, 0, 6)$. Trova i fattori invarianti e i divisori elementari di $\mathbb{Z}^3 / L$, e trova un vettore di $\mathbb{Z}^3$ la cui classe laterale abbia il massimo ordine possibile.
:::

::: exercise exr:fab-units-small {level=2}
Scrivi $U(15)$, $U(16)$, $U(20)$ e $U(24)$ come prodotti di gruppi ciclici. Quali di essi sono isomorfi?
:::

::: exercise exr:fab-index-triangular {level=2}
Siano $a, c \geq 1$ e $b$ interi, e sia $L \leq \mathbb{Z}^2$ generato da $(a, 0)$ e $(b, c)$. Dimostra direttamente, senza la forma di Smith, che ogni $(x, y) \in \mathbb{Z}^2$ è congruo modulo $L$ a esattamente un punto $(x', y')$ con $0 \leq x' < a$ e $0 \leq y' < c$. Deduci che $[\mathbb{Z}^2 : L] = ac = \det$, come afferma la @prop:fab-index-det.
:::

::: exercise exr:fab-q-not-fg {level=2}
Dimostra che il gruppo additivo $\mathbb{Q}$ non è finitamente generato. Suggerimento: un insieme finito di frazioni ha un denominatore comune.
:::

::: exercise exr:fab-q-not-free {level=2}
1. Dimostra che due elementi qualsiasi non nulli di $\mathbb{Q}$ soddisfano una relazione $ma + nb = 0$ con interi $m, n$ non entrambi $0$.
2. Deduci che $\mathbb{Q}$ è privo di torsione ma non libero. Perché ciò non contraddice il @cor:fab-torsion-free?
:::

::: exercise exr:fab-exponent-small {level=2}
Trova l'esponente di $\mathbb{Z}/4 \times \mathbb{Z}/6$, di $U(21)$ e di $S_4$. In quale dei tre gruppi esiste un elemento il cui ordine è l'esponente?
:::

::: exercise exr:fab-smith-compute {level=2 compute=true}
Usa il pacchetto `smith` sulla matrice
$$ A = \begin{pmatrix} 4 & 6 & 8 & 2 \\ 2 & 6 & 4 & 8 \\ 6 & 12 & 12 & 10 \end{pmatrix} . $$

1. Trova $P$, $D$ e $Q$ con $PAQ = D$, e verifica a mano che $\det P$ e $\det Q$ sono $\pm 1$.
2. Leggi il gruppo $\mathbb{Z}^4 / R(A)$ con `Structure`.
3. Spiega lo zero sulla diagonale di $D$ mediante una relazione tra le righe di $A$.
:::

::: exercise exr:fab-rank-matrices {level=3}
Dai una seconda dimostrazione del @thm:fab-rank-invariant. Sia $\varphi \colon \mathbb{Z}^m \to \mathbb{Z}^n$ un isomorfismo.

1. Dimostra che esistono matrici a coefficienti interi $B$, di dimensione $m \times n$, e $C$, di dimensione $n \times m$, tali che $\varphi(x) = xB$ e $\varphi^{-1}(y) = yC$.
2. Dimostra che $BC = I_m$ e $CB = I_n$.
3. Considera $B$ e $C$ come matrici su $\mathbb{Q}$, e usa il rango di una matrice, studiato in A1, per concludere che $m = n$.
:::

::: exercise exr:fab-full-rank {level=3}
Sia $H$ un sottogruppo di $\mathbb{Z}^n$.

1. Dimostra che esiste una base $f_1, \dots, f_n$ di $\mathbb{Z}^n$ e interi $d_1 \mid \dots \mid d_k$, con $k \leq n$ e $d_i \geq 1$, tali che $d_1 f_1, \dots, d_k f_k$ sia una base di $H$.
2. Deduci che $\mathbb{Z}^n / H$ è finito esattamente quando $H$ ha rango $n$.
:::

::: exercise exr:fab-subgroups-all-orders {level=3}
Sia $G$ un gruppo abeliano finito e sia $m$ un divisore di $|G|$. Dimostra che $G$ ha un sottogruppo di ordine $m$. Usa i divisori elementari. Mostra con un esempio che ciò non vale per gruppi non abeliani.
:::

::: exercise exr:fab-exponent-element {level=3}
Dimostra senza il teorema di struttura che un gruppo abeliano finito $G$ ha un elemento il cui ordine è l'esponente di $G$.

1. Siano $g$ e $h$ di ordini $m$ e $n$ con $\gcd(m, n) = 1$. Dimostra che $g + h$ ha ordine $mn$.
2. Sia $e = p_1^{a_1} \cdots p_k^{a_k}$ l'esponente. Dimostra che per ogni $i$ esiste un elemento il cui ordine è divisibile per $p_i^{a_i}$, e trova un elemento di ordine esattamente $p_i^{a_i}$.
3. Somma questi elementi.
:::

::: exercise exr:fab-units-two {level=3}
Sia $k \geq 3$.

1. Dimostra che $5^{2^j} \equiv 1 + 2^{j+2} \pmod{2^{j+3}}$ per ogni $j \geq 0$.
2. Deduci che $5$ ha ordine $2^{k-2}$ modulo $2^k$.
3. Dimostra che $U(2^k)$ ha esattamente tre elementi di ordine 2, e trovali.
:::

::: exercise exr:fab-uniqueness-direct {level=3}
Sia $G$ un gruppo abeliano finito e $p$ un primo. Dimostra che il numero di divisori elementari di $G$ che sono potenze di $p$ è $\log_p |G[p]|$. Usa ciò per dimostrare che $\mathbb{Z}/2 \times \mathbb{Z}/8 \not\cong \mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/4$. Dimostra che $\mathbb{Z}/2 \times \mathbb{Z}/8$ e $\mathbb{Z}/4 \times \mathbb{Z}/4$ hanno lo stesso numero di elementi annullati da $2$, e trova un conteggio che li distingua.
:::

::: exercise exr:fab-smith-1861 {level=4 source=smith1861}
Smith studiò sistemi di equazioni lineari $Ax = b$ in interi. Sia $A$ una matrice $n \times n$ a interi con $\det A \neq 0$, e sia $b \in \mathbb{Z}^n$, vista come colonna.

1. Usa la forma di Smith $PAQ = D$ per dimostrare che $Ax = b$ ha una soluzione $x \in \mathbb{Z}^n$ esattamente quando $d_i$ divide la $i$-esima componente di $Pb$ per ogni $i$.
2. Dimostra che il numero di $b$ con $0 \leq b_i < |\det A|$ per ogni $i$ per cui il sistema ha una soluzione intera è $|\det A|^{n-1}$.
3. Risolvi in interi $2x + 4y = 6$, $6x + 8y = 10$, e dimostra che $2x + 4y = 1$, $6x + 8y = 0$ non ha soluzione intera.
:::

::: exercise exr:fab-basis-theorem {level=4 source=frobeniusstickelberger1879}
Dimostra la parte di esistenza del @cor:fab-elementary per un $p$-gruppo abeliano finito $G$ senza matrici, per induzione su $|G|$.

1. Sia $g \in G$ di massimo ordine $p^a$. Dimostra che basta trovare un sottogruppo $K$ con $\langle g \rangle \cap K = \{0\}$ e $\langle g \rangle + K = G$.
2. Supponi che $G \neq \langle g \rangle$. Dimostra che esiste $h \notin \langle g \rangle$ con $ph \in \langle g \rangle$. Scrivi $ph = cg$ e usa la massimalità di $p^a$ per dimostrare che $p \mid c$.
3. Sostituisci $h$ con $h' = h - (c/p) g$, in modo che $h'$ abbia ordine $p$ e $h' \notin \langle g \rangle$. Applica l'induzione a $G / \langle h' \rangle$, in cui $g + \langle h' \rangle$ ha ancora ordine $p^a$, e riporta il complemento a $G$.
:::
