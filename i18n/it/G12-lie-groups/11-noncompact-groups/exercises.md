---
title: Esercizi
source: content/G12-lie-groups/11-noncompact-groups/exercises.md
source_hash: "7f6521e8"
translator: agent
reviewed_by: ""
---

::: exercise exr:ncss-shear {level=1}
Trova le fattorizzazioni $kan$, $kp$ e $k_1Dk_2$ di $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$.
:::

::: exercise exr:ncss-sopq {level=1}
Siano $p, q \ge 1$, $p + q \ge 3$ e $S = \operatorname{diag}(1, \dots, 1, -1, \dots, -1)$ con $p$ segni $+$. Dimostra che $\theta X = SXS$ è un'involution di Cartan di $\mathfrak{so}(p, q)$. Trova $\mathfrak{k}$, $\mathfrak{p}$ e le loro dimensioni.
:::

::: exercise exr:ncss-ranks {level=1}
Trova un sottospazio abeliano massimale di $\mathfrak{p}$ e il rango reale per $SL(n, \mathbb{C})$, $SO(1, n)_0$ e $SU(p, q)$, senza usare la tabella della Sezione 11.8.
:::

::: exercise exr:ncss-permutation {level=1}
Trova il $w$ tale che $g \in BwB$ per $g = \begin{pmatrix} 1 & 0 & 1 \\ 2 & 2 & 1 \\ 1 & 1 & 1 \end{pmatrix}$, usando i ranghi degli angoli e anche mediante operazioni sulle colonne. Qual è la dimensione della sua cella?
:::

::: exercise exr:ncss-so12 {level=2}
Sia $G = SO(1, 2)_0$ con le coordinate $x_0, x_1, x_2$ e $v = e_0 + e_1$. Sia $a_s$ il boost tale che $a_sv = e^sv$ e $a_se_2 = e_2$, e sia
$$ n_x = \begin{pmatrix} 1 + \frac{x^2}{2} & -\frac{x^2}{2} & x \\ \frac{x^2}{2} & 1 - \frac{x^2}{2} & x \\ x & -x & 1 \end{pmatrix} . $$

1. Dimostra che i $n_x$ formano un sottogruppo di $G$, che $n_xv = v$ e che $a_sn_xa_s^{-1} = n_{e^sx}$. Perché $G = KAN$ con questi gruppi?
2. Per $g = ka_sn_x$ mostra che $e^s$ è la prima coordinata di $gv$. Trova i fattori del boost per $u$ nel piano di $e_0$ ed $e_2$.
:::

::: exercise exr:ncss-half-plane {level=2}
Sia $G = SL(2, \mathbb{R})$ che agisce sul semipiano e su $\mathbb{R} \cup \{\infty\}$ con $\tau \mapsto \frac{a\tau + b}{c\tau + d}$.

1. Dimostra che $B$ è lo stabilizzatore di $\infty$ e che $K$ agisce transitivamente su $\mathbb{R} \cup \{\infty\}$. Quindi $G/B$ è una circonferenza.
2. Dimostra che per ogni $\tau$ nel semipiano esattamente un elemento di $AN$ porta $i$ in $\tau$. Trovalo per $\tau = 3 + 4i$.
:::

::: exercise exr:ncss-roots-su21 {level=2}
Sia $H = E_{13} + E_{31} \in \mathfrak{su}(2, 1)$. Trova gli autospazi di $\operatorname{ad} H$ e verifica le affermazioni dell'@ex:ncss-su21.
:::

::: exercise exr:ncss-order-three {level=2}
La matrice $c = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$ genera un gruppo $C$ di ordine $3$ in $SL(2, \mathbb{R})$. Calcola $S = \frac13\sum_{b \in C} bb^T$ e trova il minimo di $p \mapsto \operatorname{tr}(Sp^{-1})$ sulle matrici positive di determinante $1$. Usalo per coniugare $C$ in $SO(2)$.
:::

::: exercise exr:ncss-finite-field {level=2}
Sia $\mathbb{F}$ un campo con $q$ elementi. Dimostra che $|BwB| = q^{\ell(w)}|B|$ in $SL(n, \mathbb{F})$. Conta le bandiere di $\mathbb{F}^n$ in due modi e dimostra che
$$ \sum_w q^{\ell(w)} = \prod_{i = 1}^n \frac{q^i - 1}{q - 1} . $$ {#eq:ncss-flag-count}
:::

::: exercise exr:ncss-ball-growth {level=2}
Dimostra che $\mu_G(B_r)/(\pi e^{2r}) \to 1$ per le palle dell'@ex:ncss-ball. Poi usa $|g| = (\sum g_{ij}^2)^{1/2}$ al posto di $\lVert g \rVert$ e calcola esattamente il volume di $\{g : \log|g| \le r\}$.
:::

::: exercise exr:ncss-big-cell {level=2}
Sia $w_0$ la permutazione $j \mapsto n + 1 - j$. Dimostra che $g \in SL(n, \mathbb{R})$ appartiene a $Bw_0B$ esattamente quando per ogni $j < n$ il determinante dell'angolo in basso a sinistra $j \times j$ non è $0$.
:::

::: exercise exr:ncss-p-generates {level=3}
Sia $\mathfrak{g}$ semplice e non compatta. Dimostra che $[\mathfrak{p}, \mathfrak{p}] = \mathfrak{k}$. Quindi $\mathfrak{p}$ genera $\mathfrak{g}$. Che cosa succede per $\mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$?
:::

::: exercise exr:ncss-overgroups {level=3}
Sia $G = SL(3, \mathbb{R})$. Dimostra che un sottogruppo chiuso $Q$ di $G$ che contiene $B = MAN$ è uno dei quattro gruppi $P_I$.
:::

::: exercise exr:ncss-normalizer {level=3}
Dimostra che $K$ è il proprio normalizzatore in $G$.
:::

::: exercise exr:ncss-kostant {level=4 source=kostant1973}
Sia $a = \exp H$ con $H = \operatorname{diag}(t_1, \dots, t_n)$ e $t_1 \ge \dots \ge t_n$ in $SL(n, \mathbb{R})$. Per $k \in K$ sia $y(k) \in \mathfrak{a}$ il logaritmo della parte $A$ di $ak$.

1. Per $n = 2$ mostra che i $y(k)$ riempiono esattamente il segmento tra $\operatorname{diag}(t_1, t_2)$ e $\operatorname{diag}(t_2, t_1)$.
2. Per ogni $n$ mostra che $y(k)$ appartiene all'inviluppo convesso dei punti $wH$ con $w \in W$.

Kostant dimostra che i $y(k)$ riempiono tutto l'inviluppo convesso, e questo vale per ogni $G$ semisemplice.
:::

::: exercise exr:ncss-self-adjoint {level=4 source=mostow1955}
Sia $G \subseteq GL(n, \mathbb{R})$ un sottogruppo di Lie connesso con algebra di Lie semisemplice $\mathfrak{g} \ne 0$. Dimostra che esiste un $h \in GL(n, \mathbb{R})$ tale che $hGh^{-1}$ contiene $g^T$ per ogni $g$. (Considera $\mathfrak{k} \oplus i\mathfrak{p}$. Usa il @thm:ccls-weyl-finite.) Mostova dimostra questo risultato per tutti i gruppi algebrici di matrici reali che sono completamente riducibili.
:::

::: exercise exr:ncss-hexagon {level=2 compute=true}
Per $a = \exp\operatorname{diag}(1, \frac14, -\frac54)$ in $SL(3, \mathbb{R})$ calcola le parti $A$ di $ak$ per $2000$ rotazioni casuali $k$. Disegna i loro logaritmi nel piano $y_1 + y_2 + y_3 = 0$ e confronta con l'@exr:ncss-kostant.
:::

::: exercise exr:ncss-lean {level=2 lean=true}
Sia $F$ un campo e $g \in SL(2, F)$. Dimostra in Lean che $g$ è triangolare superiore, oppure $g = bwb'$ con $w = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ e $b, b'$ triangolari superiori di determinante $1$.
:::

::: lean exr:ncss-lean
:::
