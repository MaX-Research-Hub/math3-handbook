---
title: Varietà affini
source: content/G9-differential-topology/06-morse-theory/08-mrse-affine.md
source_hash: "d48550e6"
translator: agent
reviewed_by: ""
---

Una varietà affine complessa di dimensione complessa $n$ ha dimensione reale $2n$. La sua omologia si ferma a metà di questa. Il motivo sta in una riga di algebra lineare sull'indice della distanza quadrata.

## Sottovarietà definite da polinomi

Sia $V \subseteq \mathbb{C}^N$ l'insieme comune degli zeri di un numero finito di polinomi $g_1, \dots, g_r$ a coefficienti complessi. Chiamiamo $V$ una *varietà affine non singolare di dimensione $n$* se ogni $z \in V$ ha la seguente proprietà. Esistono $N - n$ tra i polinomi le cui derivate in $z$ sono linearmente indipendenti su $\mathbb{C}$, e vicino a $z$ l'insieme $V$ è l'insieme degli zeri di questi polinomi.

Per il @thm:sie-regular-level-set $V$ è una sottovarietà di $\mathbb{C}^N = \mathbb{R}^{2N}$ di dimensione reale $2n$, ed è un insieme chiuso. La derivata di un polinomio in $z$ è un'applicazione lineare complessa. Quindi ogni spazio tangente $T_zV$, cioè il nucleo comune di $N - n$ di queste applicazioni, è un sottospazio complesso di $\mathbb{C}^N$ di dimensione complessa $n$. Il caso più semplice è quello di un singolo polinomio $g$ la cui derivata non si annulla in nessun punto di $V$. Allora $n = N - 1$, e $V$ è un'*ipersuperficie affine non singolare*.

Per $p \in \mathbb{C}^N$ sia $L_p(z) = |z - p|^2$. Per il @cor:mrse-proper $L_p$ è una funzione di Morse propria su $V$ per quasi ogni $p$.

## L'indice è al massimo metà della dimensione

::: proposition prop:mrse-half-index (L'indice della distanza quadrata) {lean="none: Mathlib has no Morse functions"}
Sia $V$ una varietà affine non singolare di dimensione $n$. Allora ogni punto critico non degenere di $L_p$ su $V$ ha indice $\lambda \leq n$.
:::

::: proof
Sia $z_0$ il punto critico. Una traslazione e un'applicazione unitaria di $\mathbb{C}^N$ conservano le distanze e conservano i sottospazi complessi. Quindi possiamo supporre $z_0 = \mathbf{0}$ e $T_{z_0}V = \mathbb{C}^n \times \{ \mathbf{0} \}$. Per il teorema della funzione implicita $V$ è vicino a $\mathbf{0}$ il grafico $\{ (w, g(w)) \}$ di un'applicazione liscia $g$ da un intorno di $\mathbf{0}$ in $\mathbb{C}^n$ a $\mathbb{C}^{N-n}$, con $g(\mathbf{0}) = \mathbf{0}$ e $dg_{\mathbf{0}} = 0$.

Gli spazi tangenti di $V$ sono complessi, quindi $dg_w$ è lineare complessa per ogni $w$. Quindi la derivata seconda $B(v, v') = D^2g_{\mathbf{0}}(v, v')$ è lineare complessa in $v'$. Essendo simmetrica, è lineare complessa anche in $v$, e
$$ B(iv, iv) = -B(v, v) . $$ {#eq:mrse-minus}
La derivata di $L_p$ in $\mathbf{0}$ nella direzione $v \in \mathbb{C}^n$ è $-2\operatorname{Re}\langle v, p \rangle$, e questa è uguale a $0$. Quindi $p = (\mathbf{0}, p'')$, e sul grafico
$$ L_p = |w|^2 + |p''|^2 - 2\operatorname{Re}\langle g(w), p'' \rangle + |g(w)|^2 . $$
L'ultimo termine è di ordine quarto. Quindi l'hessiana di $L_p$ su $V$ è
$$ H(v, v) = 2|v|^2 - 2 \operatorname{Re}\langle B(v, v), p'' \rangle , \qquad H(v, v) + H(iv, iv) = 4|v|^2 . $$ {#eq:mrse-half}
Sia $E \subseteq \mathbb{C}^n$ un sottospazio reale su cui $H$ è definita negativa. Se $v \in E$ e $iv \in E$, allora la somma nell'@eq:mrse-half è al più $0$, quindi $v = \mathbf{0}$. Quindi $E \cap iE = \{ \mathbf{0} \}$. Quindi $2\dim_{\mathbb{R}} E \leq 2n$.
:::

Quindi una direzione in cui $V$ si curva verso $p$ così fortemente che la distanza diventa minore ha una compagna in cui $V$ si allontana da $p$. Per $n = 1$ questo è noto dalle superfici: una curva complessa in $\mathbb{C}^2$ è una superficie minima, e le sue due curvature principali per ogni vettore normale sono opposte. La @fig:mrse-affine mostra una curva con un minimo e una sella.

::: figure fig:mrse-affine {fig=g9-mrse-affine width=0.95}
La curva $z_1z_2 = 1$ in $\mathbb{C}^2$ con $z_1 = e^{s + i\theta}$, un cilindro con le coordinate $\theta$ e $s$. (a) Curve di livello di $L_p$ per $p = (0.8, 0.3)$, con un minimo e un punto di sella. I lati $\theta = -\pi$ e $\theta = \pi$ vanno pensati incollati. (b) I valori di $L_p$ lungo le due rette $\theta = 0$ e $\theta = \pi$.
:::

## Un numero finito di punti critici

Per $n \geq 1$ la varietà $V$ non è compatta, quindi una funzione di Morse su di essa potrebbe avere infiniti punti critici. Qui questo non può accadere, poiché tutte le equazioni sono polinomiali.

::: lemma lem:mrse-finite (Zeri non degeneri di polinomi) {lean="none: Mathlib has no bound for the number of nondegenerate zeros of a square system of polynomials"}
Sia $F \colon \mathbb{R}^m \to \mathbb{R}^m$ un'applicazione le cui componenti sono polinomi. Allora esistono solo un numero finito di punti $x$ con $F(x) = \mathbf{0}$ in cui $dF_x$ è invertibile.
:::

::: proof
*Una relazione per ogni coordinata.* Fissa $i$, e sia $e \geq 1$ maggiore dei gradi di $F_1, \dots, F_m$. I monomi di grado al più $d$ in $m + 1$ variabili $s_1, \dots, s_m, T$ sono $\binom{d+m+1}{m+1}$. Se vi sostituiamo $s = F(x)$ e $T = x_i$, otteniamo polinomi in $x_1, \dots, x_m$ di grado al più $de$. Formano uno spazio di dimensione $\binom{de+m}{m}$. Per $d$ grande il primo numero è maggiore, poiché cresce come $d^{m+1}$ mentre il secondo cresce come $d^m$. Quindi esiste un polinomio $P_i(s, T) \neq 0$ tale che $P_i(F(x), x_i) = 0$ per ogni $x$. Sia $k_i$ il suo grado in $T$, e sia $a_i(s) \neq 0$ il coefficiente di $T^{k_i}$.

*Conteggio.* Per $s \in \mathbb{R}^m$ con $a_i(s) \neq 0$ per ogni $i$, e per ogni soluzione $x$ di $F(x) = s$, la coordinata $x_i$ è uno degli al più $k_i$ zeri di $P_i(s, T)$. Questo vale per ogni $i$. Quindi ci sono al più $C = k_1 \cdots k_m$ soluzioni.

Supponi che $F$ abbia $C + 1$ zeri con derivata invertibile. Per il teorema della funzione inversa essi hanno intorni disgiunti che $F$ manda su intorni di $\mathbf{0}$. Quindi per ogni $s$ vicino a $\mathbf{0}$ ci sono almeno $C + 1$ soluzioni di $F(x) = s$. Ma esiste un $s$ vicino a $\mathbf{0}$ con $a_1(s) \cdots a_m(s) \neq 0$, poiché un polinomio non nullo non si annulla su un insieme aperto. Questa è una contraddizione.
:::

::: proposition prop:mrse-finite (Un numero finito di punti critici) {lean="none: Mathlib has no Morse functions"}
Se $L_p$ è una funzione di Morse sulla varietà affine non singolare $V$, allora ha solo un numero finito di punti critici.
:::

::: proof
Esistono un numero finito di modi per scegliere $N - n$ tra i polinomi che definiscono $V$. Quindi è sufficiente dimostrare l'affermazione per i punti critici $z$ in cui una scelta fissa, diciamo $g_1, \dots, g_m$ con $m = N - n$, descrive $V$ vicino a $z$. Per un polinomio $g$ sia $\overline{\nabla g}$ il vettore delle derivate coniugate $\overline{\partial g/\partial z_k}$. Quindi $dg_z(v) = \langle v, \overline{\nabla g}(z) \rangle$, con il prodotto scalare $\langle v, u \rangle = \sum v_k \bar{u}_k$. Considera le equazioni
$$ z - p - \sum_{j=1}^{m} \mu_j \overline{\nabla g_j}(z) = \mathbf{0} , \qquad g_1(z) = \dots = g_m(z) = 0 $$ {#eq:mrse-lagrange}
per $z \in \mathbb{C}^N$ e $\mu \in \mathbb{C}^m$. Le parti reale e immaginaria sono $2N + 2m$ polinomi in $2N + 2m$ variabili reali.

Il punto $z \in V$ è critico esattamente quando $z - p$ è ortogonale a $T_zV$, e questo significa che $z - p$ è una combinazione dei vettori $\overline{\nabla g_j}(z)$. Quindi $z$ sta in esattamente una soluzione $(z, \mu)$ dell'@eq:mrse-lagrange. Mostriamo che la derivata del sistema è invertibile lì. Allora il @lem:mrse-finite conclude la dimostrazione.

Sia $(v, \nu)$ nel nucleo della derivata. Le ultime equazioni danno $dg_j(v) = 0$, quindi $v \in T_zV$. Prendi la parte reale del prodotto scalare di un vettore $u \in T_zV$ con la prima equazione. I termini con $\nu_j$ si annullano, poiché $dg_j(u) = 0$, e otteniamo
$$ \operatorname{Re}\Bigl( \langle u, v \rangle - \sum_j \bar{\mu}_j \, D^2g_j(u, v) \Bigr) = 0 \qquad \text{per tutti gli } u \in T_zV . $$
Il primo membro è la metà dell'hessiana di $L_p$ su $V$. Per vedere questo, sia $\gamma$ una curva in $V$ con $\gamma(0) = z$ e $\gamma'(0) = v$. Allora $(L_p \circ \gamma)''(0) = 2|v|^2 + 2\operatorname{Re}\langle \gamma''(0), z - p \rangle$. Qui $\langle \gamma''(0), z - p \rangle = \sum_j \bar\mu_j \, dg_j(\gamma''(0))$, e $dg_j(\gamma''(0)) = -D^2g_j(v, v)$, poiché $g_j \circ \gamma = 0$. L'hessiana è non degenere, quindi $v = \mathbf{0}$. Allora $\sum \nu_j \overline{\nabla g_j}(z) = \mathbf{0}$, e $\nu = \mathbf{0}$ poiché le derivate sono indipendenti.
:::

## Il teorema

::: theorem thm:mrse-affine-varieties (Teorema di Andreotti-Frankel) {lean="none: Mathlib has no Morse functions"}
Sia $V \subseteq \mathbb{C}^N$ una varietà affine non singolare di dimensione complessa $n$. Allora $V$ è omotopicamente equivalente a un complesso CW finito di dimensione al più $n$. In particolare $H_k(V; \mathbb{Z}) = 0$ per $k > n$, e $H_n(V; \mathbb{Z})$ è un gruppo abeliano libero di rango finito.
:::

Questo è il **teorema di Andreotti-Frankel**.

::: proof
Scegli $p$ tale che $L_p$ sia una funzione di Morse propria su $V$. Per la @prop:mrse-finite essa ha un numero finito di punti critici, e per la @prop:mrse-half-index i loro indici sono al più $n$. Quindi il @thm:mrse-cw dà il complesso $K$. I suoi gruppi cellulari di catena si annullano sopra $n$, e $H_n(K)$ è il nucleo di $\partial_n$ in un gruppo abeliano libero di rango finito.
:::

Sia $W$ una sottovarietà complessa chiusa non vuota di $\mathbb{C}P^N$ definita da polinomi omogenei, e sia $n$ la sua dimensione complessa. È orientabile, quindi la sua omologia nel grado massimo $2n$ non è $0$. Ma la parte di $W$ esterna a un iperpiano $P$ è una varietà affine. Il teorema confronta allora $W$ con $W \cap P$, e questo è il teorema della sezione iperpiana di Lefschetz (@exr:mrse-lefschetz).

::: example ex:mrse-cubic (Una curva cubica)
Sia $V$ la curva $w^2 = z^3 - z$ in $\mathbb{C}^2$. La derivata di $g = w^2 - z^3 + z$ è $(1 - 3z^2, 2w)$. Si annulla solo per $w = 0$ e $z^2 = \frac13$, e questi punti non stanno in $V$. Quindi $V$ è una superficie in $\mathbb{R}^4$, con $n = 1$.

Per il @thm:mrse-affine-varieties $V$ è omotopicamente equivalente a un grafo. Per vedere quale, usa la coordinata $z$. Su ogni $z$ ci sono due punti di $V$, tranne sopra $0$ e $\pm 1$, dove ce n'è uno. Il piano si retrae sul segmento $[-1, 1]$, e i punti di $V$ possono seguire il movimento. La parte di $V$ sopra il segmento ha $3$ vertici e $4$ archi: due circonferenze che si incontrano nel punto sopra $0$. Quindi $\chi(V) = -1$, $b_0 = 1$ e $b_1 = 2$.

Il numero di punti critici di $L_p$ dipende da $p$. Il metodo di Newton per l'@eq:mrse-lagrange trova un punto di indice $0$ e due di indice $1$ per $p = (0.2 + 0.1i, 0.3 + 0.4i)$. Per $p = (0.3 + 0.2i, 0.4 + 0.1i)$ trova due di indice $0$ e tre di indice $1$. In tutti e due i casi $c_0 - c_1 = -1$, come richiede l'@eq:mrse-euler. La prima funzione è perfetta, la seconda no.
:::

::: pitfall pit:mrse-closed (Insiemi aperti)
Il teorema richiede un insieme chiuso di $\mathbb{C}^N$ definito da polinomi. L'insieme aperto $\mathbb{C}^2 \setminus \{ \mathbf{0} \}$ è una varietà complessa di dimensione $2$ con $H_3 \cong \mathbb{Z}$. Quindi non è isomorfa a una varietà affine non singolare. La distanza quadrata da un punto non è propria su di esso.
:::

::: check chk:mrse-affine
1. L'iperboloide $V = \{ z_1^2 + z_2^2 + z_3^2 = 1 \} \subset \mathbb{C}^3$ è omotopicamente equivalente a $S^2$. Confronta questo con il @thm:mrse-affine-varieties. Quali punti critici ha $|z|^2$ su $V$?
2. Perché nessuna varietà chiusa di dimensione positiva è una varietà affine non singolare?
3. Dove nella dimostrazione della @prop:mrse-half-index si usa che $dg_w$ è lineare complessa per ogni $w$, e non solo per $w = \mathbf{0}$?
:::
