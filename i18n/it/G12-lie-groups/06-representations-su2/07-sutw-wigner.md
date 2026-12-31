---
title: Matrici delle rotazioni
source: content/G12-lie-groups/06-representations-su2/07-sutw-wigner.md
source_hash: "7023337d"
translator: agent
reviewed_by: ""
---

::: definition def:sutw-wigner (Matrice di Wigner) {lean="none: the definition uses the representations V_m of SU(2), which this library has not defined yet"}
La **matrice di Wigner** $D^m(g)$ è la matrice di $g \in SU(2)$ su $V_m$ nella base $p_0, \dots, p_m$ dell'@eq:sutw-basis, con righe e colonne numerate da $0$:
$$ gp_k = \sum_{j=0}^m D^m_{jk}(g) \, p_j . $$ {#eq:sutw-wigner}
:::

Quindi $D^m(gh) = D^m(g)D^m(h)$, e $D^m(g)$ è unitaria (@prop:sutw-scalar-product). Per l'@ex:sutw-small $D^1(g) = g$. Per l'@eq:sutw-torus-action $D^m(d(t))$ è diagonale con elementi $e^{i(m-2j)t}$. Il prodotto $d(\alpha/2)\,r(\beta)\,d(\gamma/2)$ ha $a = e^{i(\alpha+\gamma)/2}\cos\frac\beta2$ e $b = -e^{i(\alpha-\gamma)/2}\sin\frac\beta2$. Quindi ogni $g$ ha questa forma con $0 \le \beta \le \pi$ e $\alpha$ e $\gamma$ reali. Questi sono gli angoli di Eulero di $\rho(g)$ (confronta l'@ex:lhaa-euler). Quindi $D^m_{jk}(g) = e^{i(m-2j)\alpha/2}\,D^m_{jk}(r(\beta))\,e^{i(m-2k)\gamma/2}$, e basta studiare solo le rotazioni $r(\beta)$ attorno all'asse $y$.

::: theorem thm:sutw-wigner-formula (Gli elementi) {lean="none: the statement uses Wigner matrices, which this library has not defined yet"}
Per $g$ come nell'@eq:sutw-element
$$ D^m_{jk}(g) = \sqrt{(m-j)!\,j!\,(m-k)!\,k!} \; \sum_s \frac{a^{m-k-s}\,(-\bar b)^s\,\bar a^{\,j-s}\,b^{k-j+s}}{(m-k-s)!\;s!\;(j-s)!\;(k-j+s)!} , $$ {#eq:sutw-wigner-formula}
dove $s$ varia tra gli interi per cui nessun fattoriale ha argomento negativo. Per $r(\beta)$ poni $a = \cos\frac\beta2$ e $b = -\sin\frac\beta2$.
:::

::: proof
Poni $u = -z_1$. Per l'@eq:sutw-action $g$ sostituisce $z_2$ con $az_2 - \bar bu$ e $u$ con $bz_2 + \bar au$. Quindi
$$ gp_k = \frac{(az_2 - \bar bu)^{m-k}(bz_2 + \bar au)^k}{\sqrt{(m-k)!\,k!}} . $$
Prendi $u$ da $s$ fattori del primo e da $j - s$ fattori del secondo. Così il coefficiente di $z_2^{m-j}u^j$ nel numeratore è $\sum_s \binom{m-k}{s}\binom{k}{j-s}\,a^{m-k-s}(-\bar b)^s\,b^{k-j+s}\,\bar a^{\,j-s}$. Poiché $z_2^{m-j}u^j = \sqrt{(m-j)!\,j!}\,p_j$, ottieni l'@eq:sutw-wigner-formula.
:::

Le matrici $D^m(r(\beta))$ sono reali, quindi sono ortogonali. Per la rotazione di $90^\circ$ e $m = 4$
$$ D^4\big( r(\tfrac\pi2) \big) = \begin{pmatrix} \frac14 & -\frac12 & \frac{\sqrt6}4 & -\frac12 & \frac14 \\ \frac12 & -\frac12 & 0 & \frac12 & -\frac12 \\ \frac{\sqrt6}4 & 0 & -\frac12 & 0 & \frac{\sqrt6}4 \\ \frac12 & \frac12 & 0 & -\frac12 & -\frac12 \\ \frac14 & \frac12 & \frac{\sqrt6}4 & \frac12 & \frac14 \end{pmatrix} . $$ {#eq:sutw-ninety}

## Gli elementi centrali

Il polinomio di Legendre di grado $l$ è $P_l(x) = \frac{1}{2^l\,l!}\,\frac{d^l}{dx^l}(x^2 - 1)^l$. Quindi $P_0 = 1$, $P_1 = x$ e $P_2 = \frac12(3x^2 - 1)$.

::: proposition prop:sutw-middle (Elementi centrali) {lean="none: the statement uses Wigner matrices, which this library has not defined yet"}
1. $D^{2l}_{ll}(r(\beta)) = P_l(\cos\beta)$.
2. La funzione $P_l(z)$ su $S^2$ appartiene a $\mathcal{H}_l$ e, a meno di un fattore, è l'unico elemento di $\mathcal{H}_l$ che tutte le rotazioni attorno all'asse $z$ lasciano invariante.
:::

::: proof
*Parte 1.* Poni $x = \cos\beta$, così $\cos^2\frac\beta2 = \frac{1+x}2$ e $\sin^2\frac\beta2 = \frac{1-x}2$. Per $m = 2l$ e $j = k = l$ la formula diventa
$$ D^{2l}_{ll}(r(\beta)) = \frac{1}{2^l} \sum_{s=0}^l \binom ls^2 (x+1)^{l-s}(x-1)^s . $$
La regola del prodotto per la derivata $l$-esima di $(x-1)^l(x+1)^l$ dà la stessa somma per $P_l(x)$.

*Parte 2.* Sia $\mathbf{e}_3 = (0, 0, 1)$ e definisci $f_j(\rho(g)\mathbf{e}_3) = \overline{D^{2l}_{jl}(g)}$ per $j = 0, \dots, 2l$. Le rotazioni che fissano $\mathbf{e}_3$ vengono dalle $d(t)$. Agiscono su $p_l$ con fattore $1$, quindi la colonna $l$ di $D^{2l}(g\,d(t))$ è quella di $D^{2l}(g)$, e $f_j$ è ben definita. Per $h \in SU(2)$ si ha $D^{2l}(h^{-1}g) = D^{2l}(h)^*D^{2l}(g)$, quindi $hf_j = \sum_k D^{2l}_{kj}(h)f_k$. Quindi $p_j \mapsto f_j$ è un'applicazione $G$-equivariante da $V_{2l}$ alle funzioni continue su $S^2$. Non è $0$, perché $f_l(\mathbf{e}_3) = 1$. Quindi la sua immagine è isomorfa a $V_{2l}$. Per il @lem:sutw-orthogonal essa è ortogonale a $\mathcal{H}_k$ per $k \ne l$, e per il @thm:sutw-harmonics essa appartiene a $\mathcal{H}_l$. La funzione $f_l$ corrisponde a $p_l$, quindi le rotazioni attorno all'asse $z$ la fissano. All'altezza $z = \cos\beta$ il suo valore è $P_l(z)$, per la parte 1, perché gli angoli $\alpha$ e $\gamma$ non cambiano un elemento centrale. Il peso $0$ compare una sola volta in $V_{2l}$, quindi è quello unico.
:::

::: example ex:sutw-ninety (La rotazione di $90^\circ$ su $\mathcal{H}_2$)
L'elemento centrale della matrice $5 \times 5$ è $P_2(0) = -\frac12$. Lo verifichiamo con i polinomi. La rotazione trasforma $2z^2 - x^2 - y^2$ in $2x^2 - y^2 - z^2 = -\frac12(2z^2 - x^2 - y^2) + \frac32(x^2 - y^2)$. La @fig:sutw-wigner mostra gli elementi per tutti gli angoli.
:::

::: figure fig:sutw-wigner {fig=g12-sutw-wigner width=1.0}
Elementi di $D^4(r(\beta))$ per $0 \le \beta \le \pi$. A sinistra: la riga $j = 0$, per $k = 0, \dots, 4$. A destra: la riga centrale $j = 2$. Il suo elemento per $k = 2$ è $P_2(\cos\beta)$, con valore $-\frac12$ in $\beta = 90^\circ$ (punto). Le curve tratteggiate appartengono a $k = 3$ e $k = 4$. A destra le curve per $k = 0$ e $k = 4$ sono uguali.
:::

::: pitfall pit:sutw-conventions (Tabelle di altri libri)
Prima di usare una tabella stampata, verificala per $m = 1$. I libri differiscono nell'ordine e nei segni dei vettori della base, e nella direzione della rotazione. Ogni variazione sostituisce $D^m$ con un'altra matrice, spesso con la sua trasposta.
:::

::: check chk:sutw-wigner
1. Calcola $D^2_{11}(r(\beta))$ dall'@eq:sutw-wigner-formula e dalla @prop:sutw-middle.
2. Quali elementi di $D^m(r(\beta))$ non sono $0$ per $\beta = 0$ e quali per $\beta = \pi$?
3. Che cos'è $\chi_m(g)$ in termini di $D^m(g)$? Verificalo per $m = 4$ e per la rotazione di $90^\circ$ attorno all'asse $y$.
:::
