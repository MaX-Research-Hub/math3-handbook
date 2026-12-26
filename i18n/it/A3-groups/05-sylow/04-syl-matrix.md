---
title: Sottogruppi di Sylow dei gruppi di matrici
source: content/A3-groups/05-sylow/04-syl-matrix.md
source_hash: "e972c47c"
translator: agent
reviewed_by: ""
---

I gruppi lineari generali su campi finiti danno sottogruppi di Sylow che si possono scrivere esplicitamente. Per un primo $p$, sia $\mathbb{F}_p$ l'insieme $\mathbb{Z}/p$ con la somma e il prodotto delle classi. È un campo: le regole dell'aritmetica valgono per le classi perché valgono per gli interi, e ogni classe non nulla ha un inverso, poiché ogni classe non nulla appartiene a $U(p)$ (@def:grp-units-mod-n). Il campo $\mathbb{F}_2$ di A1 è il caso $p = 2$. L'algebra lineare su $\mathbb{F}_p$ funziona come su $\mathbb{R}$: una matrice è invertibile esattamente quando le sue colonne sono linearmente indipendenti (@thm:invertible-matrix, con la stessa dimostrazione), e $\mathbb{F}_p^n$ ha $p^n$ vettori.

## L'ordine di $\mathrm{GL}_n(\mathbb{F}_p)$

::: proposition prop:syl-gl-order (L'ordine del gruppo lineare generale)
Per un primo $p$ e $n \geq 1$,
$$ |\mathrm{GL}_n(\mathbb{F}_p)| = (p^n - 1)(p^n - p)(p^n - p^2) \cdots (p^n - p^{n-1}) . $$ {#eq:syl-gl-order}
:::

::: proof
Una matrice è invertibile esattamente quando le sue $n$ colonne sono linearmente indipendenti. Contiamo i modi di sceglierle una alla volta. Supponiamo che le prime $i$ colonne $\mathbf{v}_1, \dots, \mathbf{v}_i$ siano indipendenti. Allora le combinazioni $c_1 \mathbf{v}_1 + \dots + c_i \mathbf{v}_i$ sono distinte per coefficienti distinti, quindi il loro sottospazio generato ha esattamente $p^i$ vettori. Le colonne $\mathbf{v}_1, \dots, \mathbf{v}_{i+1}$ sono indipendenti esattamente quando $\mathbf{v}_{i+1}$ sta fuori da questo sottospazio generato. Quindi ci sono $p^n - p^i$ scelte per la colonna $i + 1$, per ogni $i$ da 0 a $n - 1$.
:::

Ad esempio, $|\mathrm{GL}_2(\mathbb{F}_2)| = 3 \cdot 2 = 6$, come nel Capitolo 1, e
$$ |\mathrm{GL}_2(\mathbb{F}_3)| = 8 \cdot 6 = 48, \qquad |\mathrm{GL}_3(\mathbb{F}_2)| = 7 \cdot 6 \cdot 4 = 168, \qquad |\mathrm{GL}_2(\mathbb{F}_5)| = 24 \cdot 20 = 480 . $$

Raccogliamo il fattore $p^i$ da ogni termine: $p^n - p^i = p^i (p^{n-i} - 1)$. Il secondo fattore non è un multiplo di $p$, quindi la più grande potenza di $p$ che divide $|\mathrm{GL}_n(\mathbb{F}_p)|$ è
$$ p^{0 + 1 + \dots + (n - 1)} = p^{n(n-1)/2} . $$
Questo è l'ordine di un $p$-sottogruppo di Sylow. Cerchiamo un sottogruppo con questo numero di elementi: ci sono $n(n-1)/2$ elementi sopra la diagonale di una matrice $n \times n$.

## Il gruppo unitriangolare

::: definition def:syl-unitriangular (Matrici unitriangolari)
Una matrice $n \times n$ è unitriangolare superiore quando i suoi elementi sotto la diagonale sono 0 e quelli sulla diagonale sono 1. Il **gruppo unitriangolare** $U_n(\mathbb{F})$ è l'insieme delle matrici $n \times n$ unitriangolari superiori su un campo $\mathbb{F}$, con il prodotto tra matrici.
:::

::: proposition prop:syl-unitriangular (Un sottogruppo di Sylow di $\mathrm{GL}_n$)
$U_n(\mathbb{F})$ è un sottogruppo di $\mathrm{GL}_n(\mathbb{F})$. Su $\mathbb{F}_p$ ha $p^{n(n-1)/2}$ elementi, quindi è un $p$-sottogruppo di Sylow di $\mathrm{GL}_n(\mathbb{F}_p)$.
:::

::: proof
Siano $A$ e $B$ unitriangolari superiori. L'elemento $(AB)_{ij} = \sum_l a_{il} b_{lj}$ ha un termine non nullo solo quando $i \leq l \leq j$. Dunque è 0 quando $i > j$, ed è $a_{ii} b_{ii} = 1$ quando $i = j$. Perciò $AB$ è unitriangolare superiore. Scriviamo $A = I + N$, dove $N$ ha zeri sulla diagonale e sotto. Con lo stesso conteggio dei termini, l'elemento $(N^j)_{il}$ è 0 a meno che $l \geq i + j$, quindi $N^n = 0$. Perciò
$$ (I + N)(I - N + N^2 - \dots + (-1)^{n-1} N^{n-1}) = I + (-1)^{n-1} N^n = I , $$
quindi $A$ è invertibile, e il suo inverso $I - N + N^2 - \dots + (-1)^{n-1} N^{n-1}$ è unitriangolare superiore. Quindi $U_n(\mathbb{F})$ è un sottogruppo. Su $\mathbb{F}_p$ ciascuno degli $n(n-1)/2$ elementi sopra la diagonale assume $p$ valori.
:::

Per il @thm:syl-second ogni $p$-sottogruppo di Sylow di $\mathrm{GL}_n(\mathbb{F}_p)$ è un coniugato $g U_n(\mathbb{F}_p) g^{-1}$. Nel linguaggio di A1, è l'insieme delle matrici che sono unitriangolari nella base data dalle colonne di $g$.

Per $n = 3$ e $p = 3$ il gruppo $U_3(\mathbb{F}_3)$ ha 27 elementi
$$ M(a, b, c) = \begin{bmatrix} 1 & a & c \\ 0 & 1 & b \\ 0 & 0 & 1 \end{bmatrix} , \qquad a, b, c \in \mathbb{F}_3 , $$
che puoi rappresentare come i punti di una scatola $3 \times 3 \times 3$ (@fig:syl-heisenberg). Questo è il gruppo dell'@exr:act-heisenberg. Il suo centro è l'insieme delle tre matrici $M(0, 0, c)$.

::: figure fig:syl-heisenberg {fig=a3-syl-heisenberg width=0.55}
Le 27 matrici $M(a, b, c)$ di $U_3(\mathbb{F}_3)$ come punti di una scatola. I tre punti grandi sulla linea verticale $a = b = 0$ formano il centro. $U_3(\mathbb{F}_3)$ è un 3-sottogruppo di Sylow di $\mathrm{GL}_3(\mathbb{F}_3)$, il cui ordine è $26 \cdot 24 \cdot 18 = 11232 = 27 \cdot 416$.
:::

::: example ex:syl-gl-counts (Conteggio dei sottogruppi di Sylow di gruppi di matrici)
1. $\mathrm{GL}_2(\mathbb{F}_3)$ ha ordine $48 = 16 \cdot 3$ e $U_2(\mathbb{F}_3)$ è il sottogruppo di ordine 3 delle matrici $\begin{bmatrix} 1 & b \\ 0 & 1 \end{bmatrix}$. Queste matrici fissano ogni vettore della retta per l'origine e $(1, 0)$. Un 3-sottogruppo di Sylow $gU_2g^{-1}$ fissa i vettori della retta generata dalla prima colonna di $g$, e rette diverse danno sottogruppi diversi. $\mathbb{F}_3^2$ ha $8/2 = 4$ rette per l'origine, quindi $n_3 = 4$. Infatti $4$ divide 16 e $4 \equiv 1 \pmod 3$.
2. $\mathrm{GL}_3(\mathbb{F}_2)$ ha ordine $168 = 8 \cdot 3 \cdot 7$. Il programma della @sec:syl-conjugacy, applicato alla sua azione sui 7 vettori non nulli di $\mathbb{F}_2^3$, trova $n_2 = 21$, $n_3 = 28$ e $n_7 = 8$. Verifica questi valori con il @thm:syl-third: $21$ divide 21 ed è dispari, $28$ divide 56 e $28 \equiv 1 \pmod 3$, e $8$ divide 24 e $8 \equiv 1 \pmod 7$.
:::

Il conteggio di $n_7$ nel secondo esempio dà $8 \cdot 6 = 48$ elementi di ordine 7, poiché due sottogruppi di ordine 7 si intersecano solo in $e$. La @sec:syl-not-simple usa conteggi di questo tipo.

::: check chk:syl-matrix
1. Trova $|\mathrm{GL}_2(\mathbb{F}_7)|$ e l'ordine dei suoi 7-sottogruppi di Sylow.
2. Dimostra che $U_2(\mathbb{F}_p)$ è isomorfo a $\mathbb{Z}/p$.
3. Qual è l'ordine di un 2-sottogruppo di Sylow di $\mathrm{GL}_4(\mathbb{F}_2)$?
:::
