---
title: Soluzioni
source: content/G5-algebraic-topology/12-lefschetz/solutions.md
source_hash: "07a96173"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lef-examples
1. $z^{-2} = z$ significa $z^3 = 1$, quindi ci sono $3$ punti fissi, e $1 - d = 1 - (-2) = 3$.
2. Sia $\sigma \colon S^2 \setminus \{ N \} \to \mathbb{R}^2$ la proiezione stereografica, e $c \neq 0$. Poni $f(x) = \sigma^{-1}(\sigma(x) + c)$ e $f(N) = N$. È continua, omotopa all'identità attraverso le stesse applicazioni per $s c$, e $N$ è il suo unico punto fisso.
3. Su $W$ la matrice è $\begin{pmatrix} 1 & 0 \\ 1 & 2 \end{pmatrix}$, con traccia $3$. Su $V / W$, $e_3 \mapsto e_1 + e_3 \equiv e_3$, con traccia $1$. Quindi $\operatorname{tr} \varphi = 4 = 1 + 2 + 1$.
:::

::: answer chk:lef-number
1. Su $H_1 \cong \mathbb{Z}^2$ la matrice è $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$, con traccia $2$, e $H_0$ dà $1$. Quindi $L(f) = 1 - 2 = -1$.
2. Per $n = 1$ l'@eq:lef-sphere dà $L(f) = 1 + (-1) \deg f$.
3. Lo spazio $X$ ha l'omologia di un punto, e ogni $f_*$ è l'identità su $H_0(X; \mathbb{Q}) \cong \mathbb{Q}$. Quindi $L(f) = 1$.
:::

::: answer chk:lef-simplicial-approximation
1. Nel tetraedro, $\operatorname{St} v$ è la sfera meno il triangolo chiuso opposto a $v$. Nella suddivisione, la stella di $v$ è l'esagono aperto formato dai $6$ triangolini in $v$, due in ognuno dei $3$ triangoli in $v$.
2. No: un'applicazione simpliciale manda vertici in vertici. L'applicazione $g(0) = g(1) = 0$ è un'approssimazione, poiché il punto medio ha $x_0 = \frac{1}{2} > 0$ e sta in $\operatorname{St} 0$.
3. L'immagine è un'unione finita di simplessi chiusi di $\mathcal{S}^n$ di dimensione al più $k < n$. Non contiene nessun punto interno a un $n$-simplesso.
:::

::: answer chk:lef-theorem
1. Una rotazione di un angolo che non è multiplo di $2 \pi$ non ha punti fissi. È omotopa all'identità, quindi $L = 1 - 1 = 0$.
2. Contrai la circonferenza $a$ nel punto base e poi ruota la circonferenza $b$ di mezzo giro. I punti di $b$ si muovono, e il resto va all'antipode del punto base in $b$. Su $H_1$ l'applicazione manda $a \mapsto 0$ e $b \mapsto b$, quindi $L = 1 - 1 = 0$.
3. Le applicazioni di grado $1 = (-1)^{3+1}$. L'applicazione antipodale di $S^3$ ha grado $1$ e nessun punto fisso.
:::

::: answer chk:lef-tori
1. $\det(I + I) = 4$. I punti fissi soddisfano $2 x \in \mathbb{Z}^2$: sono $(0, 0)$, $(\frac{1}{2}, 0)$, $(0, \frac{1}{2})$ e $(\frac{1}{2}, \frac{1}{2})$.
2. $I - A = \begin{pmatrix} 0 & -1 \\ 0 & 0 \end{pmatrix}$ ha determinante $0$. Il punto $(x, y)$ è fisso quando $(x + y, y) - (x, y) \in \mathbb{Z}^2$, cioè $y \in \mathbb{Z}$. Quindi i punti fissi formano la circonferenza $y = 0$.
3. $(1 - a)(1 - d) - b c = 1 - (a + d) + (a d - b c)$. Per $A^2$ questo dà $1 - 7 + 1 = -5$.
:::

::: answer chk:lef-euler
1. Solo il toro. La superficie $M_g$ ha $\chi = 2 - 2 g$, che è $0$ solo per $g = 1$, e il toro ammette i flussi $x + t c$.
2. Il gruppo ha ordine $4 > 2$, quindi la parte 3 della @prop:lef-free-action lo esclude.
3. $\chi(X) = 3 \chi(X / G)$ per la parte 2 della @prop:lef-free-action.
:::

## Esercizi

::: solution exr:lef-sphere-identity
1. $H_0$ e $H_n$ sono $\mathbb{Q}$ e l'identità agisce come $1$, quindi $L(\mathrm{id}) = 1 + (-1)^n = \chi(S^n)$.
2. Per la @prop:cell-rpn, $H_k(\mathbb{R}P^n; \mathbb{Q})$ è $\mathbb{Q}$ per $k = 0$, e per $k = n$ quando $n$ è dispari. Quindi $L(\mathrm{id})$ è $1$ per $n$ pari e $0$ per $n$ dispari. Per $\mathbb{C}P^n$, $L(\mathrm{id}) = n + 1$ per la @prop:cell-cpn.
3. Il teorema dice solo che $L(f) \neq 0$ implica l'esistenza di un punto fisso. Quando $L(f) = 0$ non dice niente.
:::

::: solution exr:lef-antipodal
1. $\deg a = (-1)^{n+1}$, quindi $L(a) = 1 + (-1)^n (-1)^{n+1} = 0$ per ogni $n$.
2. Per $n$ dispari, prendi $S^n \subseteq \mathbb{C}^{(n+1)/2}$ e poni $h_t(z) = e^{i \pi t} z$. Allora $L(a) = L(\mathrm{id}) = 1 + (-1)^n = 0$, come nella parte 1.
3. $\deg r = -1$, quindi $L(r) = 1 - (-1)^n$: $0$ per $n$ pari e $2$ per $n$ dispari. I punti fissi sono i punti con quella coordinata uguale a $0$, una sfera $S^{n-1}$.
:::

::: solution exr:lef-power-map
1. Con un vertice in $1$ e un lato, $f_d$ è cellulare, con $f_0 = (1)$ e $f_1 = (d)$. Quindi $L(f_d) = 1 - d$.
2. Metti i vertici nelle $(d-1)$-esime radici dell'unità, che $f_d$ fissa. Un lato di ampiezza angolare $\frac{1}{d - 1}$ va su un arco di $\frac{d}{d - 1} = 1 + \frac{1}{d - 1}$ giri dal suo primo estremo. Quindi $f_1(e_j) = e_j + \sum_i e_i$, con gli elementi diagonali uguali a $2$. Allora $L(f_d) = (d - 1) - 2(d - 1) = 1 - d$.
3. Un'applicazione omotopa a $f_d$ ha $L = 1 - d \neq 0$.
:::

::: solution exr:lef-stars
1. $\operatorname{St} 0 = \{ x : x_0 > 0 \}$ è il triangolo chiuso meno il lato chiuso $\{ 1, 2 \}$. L'intersezione è l'insieme dei punti con tutte e tre le coordinate positive, il triangolo aperto.
2. Le immagini dei simplessi sono $\{ 0, 1 \}$, $\{ 0 \}$, $\{ 0, 1 \}$, $\{ 0, 1 \}$ e vertici, tutte simplessi. L'immagine di $|g|$ è il lato chiuso $|\{ 0, 1 \}|$.
3. $|f|(x_0, x_1, x_2) = (x_2, x_0, x_1)$, che è uguale a $x$ solo nel baricentro $(\frac{1}{3}, \frac{1}{3}, \frac{1}{3})$.
:::

::: solution exr:lef-rp2
1. La sfera $S^2$ è semplicemente connessa, quindi $f p \colon S^2 \to \mathbb{R}P^2$ si solleva attraverso il rivestimento $p$, per il criterio di sollevamento del Capitolo 4.
2. Se $\tilde{f}(x) = \pm x$, allora $f(p(x)) = p(\tilde{f}(x)) = p(x)$.
3. Il polinomio caratteristico ha grado $3$ e coefficienti reali, quindi ha una radice reale, con un autovettore reale $v$. La retta di $v$ è fissata dall'applicazione indotta.
:::

::: solution exr:lef-torus-matrix
1. $\det \begin{pmatrix} 0 & -2 \\ -3 & -3 \end{pmatrix} = -6$, quindi $L(f_A) = -6$.
2. $(A - I)(x, y) = (2 y, 3 x + 3 y)$ deve essere intero. Quindi $y \in \{ 0, \frac{1}{2} \}$ e $x + y \in \frac{1}{3} \mathbb{Z}$. I $6$ punti sono $(0, 0)$, $(\frac{1}{3}, 0)$, $(\frac{2}{3}, 0)$, $(\frac{1}{6}, \frac{1}{2})$, $(\frac{1}{2}, \frac{1}{2})$, $(\frac{5}{6}, \frac{1}{2})$.
3. $\operatorname{tr} A^2 = 29$ e $\det A^2 = 4$, quindi $L(f_A^2) = 1 - 29 + 4 = -24$, e $f_A^2$ ha $24$ punti fissi.
:::

::: solution exr:lef-free-z3
1. $3 > 2$.
2. $\chi(S^{2n}) = 2$ dovrebbe essere uguale a $3 \chi(X / G)$, e questo è impossibile per un intero $\chi(X / G)$.
3. Su $S^1$ usa la rotazione di un terzo di giro, e su $S^3$ l'applicazione $(z_1, z_2) \mapsto (\zeta z_1, \zeta z_2)$ con $\zeta = e^{2 \pi i / 3}$. Tutte e due sono omotope all'identità, quindi $L(g) = 1 - 1 = 0$ in tutti e due i casi.
:::

::: solution exr:lef-contractible
1. $L(f) = 1$ per la parte 3 della @prop:lef-homotopy-invariance.
2. Se $f = h g$ con $g \colon X \to C$ e $C$ contraibile, allora $g = \mathrm{id}_C \circ g$ è omotopa a un'applicazione costante, e lo è anche $f$. Usa la parte 1.
3. Se $f$ non raggiunge $y$, passa per $S^n \setminus \{ y \} \cong \mathbb{R}^n$, che è contraibile.
:::

::: solution exr:lef-klein
1. Per la @prop:shom-klein, $H_1(K) \cong \mathbb{Z} \oplus \mathbb{Z}/2$ e $H_2(K) = 0$. Quindi $L(f) = 1 - t$.
2. Scrivi $K = \mathbb{R}^2 / G$ per il gruppo $G$ delle applicazioni $(x, y) \mapsto ((-1)^n x + m, y + n)$. L'applicazione $s(x, y) = (x + \frac{1}{2}, y)$ soddisfa $s g s^{-1} \in G$ per ogni $g \in G$, quindi induce un'applicazione di $K$. Un punto fisso richiede $g(x, y) = (x + \frac{1}{2}, y)$ per un $g \in G$, quindi $n = 0$ e $m = \frac{1}{2}$, e questo è impossibile. Il laccio $b$ va in un laccio di classe $b - a$, quindi $t = 1$ e $L = 0$.
3. $L(f) = L(\mathrm{id}) = \chi(K) = 0$. Le applicazioni $(x, y) \mapsto (x, y + c)$ commutano con $G$ per ogni $c$, quindi inducono un'omotopia dall'identità all'applicazione con $c = \frac{1}{2}$. Quell'applicazione non ha punti fissi, poiché un punto fisso richiederebbe $n = \frac{1}{2}$.
:::

::: solution exr:lef-surface-maps
1. I gruppi razionali sono $H_0 \cong \mathbb{Q}$, $H_1 \cong \mathbb{Q}^{2g}$ e $H_2 \cong \mathbb{Q}$, e $f_*$ è l'identità su $H_0$, poiché $M_g$ è connessa per archi. Quindi $L(f) = 1 - \operatorname{tr} B + d$.
2. La rotazione conserva l'orientamento di $\mathbb{R}^3$ e manda la normale esterna di $M_g$ in ogni punto nella normale esterna nell'immagine, quindi conserva l'orientamento di $M_g$ e $d = 1$. Con $B = -I$, $\operatorname{tr} B = -2g$ e $L(f) = 2g + 2$. Questo è il numero di punti fissi, i punti di $M_g$ sulla retta. Vicino a ognuno di loro $f$ ruota il piano tangente di $\pi$, e ognuno conta con indice $1$.
3. Allora $L(f) = 2 - 2g \neq 0$, e puoi usare il @thm:lef-lefschetz, poiché $M_g$ è un complesso CW finito.
:::

::: solution exr:lef-degree-square
1. Il vertice $k$ di $\operatorname{Sd} \mathcal{S}$ ha la stella di angoli compresi tra $\frac{k-1}{6}$ e $\frac{k+1}{6}$. L'applicazione $z \mapsto z^{-2}$ la manda sull'arco tra $-\frac{k+1}{3}$ e $-\frac{k-1}{3}$, la stella del vertice $-k$ modulo $3$.
2. Ogni lato di $\mathcal{S}$ è ricoperto da due lati in verso opposto, quindi $p = 0$, $q = 2$ e $\deg = -2$.
3. La stella di un vertice di $\operatorname{Sd}^r \mathcal{S}$ nell'angolo $\frac{k}{3 \cdot 2^r}$ va sull'arco di semiampiezza $\frac{1}{2^r}$ centrato in $\frac{k}{2^r}$. Sta nella stella di un vertice $\frac{j}{3}$ quando $|\frac{k}{2^r} - \frac{j}{3}| \le \frac{1}{3} - \frac{1}{2^r}$. Per $r = 1$ l'arco è tutta la circonferenza meno un punto. Per $r = 2$ e $k = 2$ il centro $\frac{1}{2}$ ha distanza $\frac{1}{6} > \frac{1}{12}$ da ogni vertice. Per $r = 3$ ogni punto è entro $\frac{1}{6} \le \frac{5}{24}$ da un vertice, quindi il vertice più vicino va bene.
:::

::: solution exr:lef-hopf-trace-proof
1. I vettori sono indipendenti, e ce ne sono $\dim Z_k + \dim B_{k-1} = \dim C_k$. L'applicazione $\varphi_k$ conserva $B_k$ e $Z_k$, quindi la sua matrice è triangolare superiore a blocchi. I blocchi diagonali sono $\varphi_k|_{B_k}$, $\varphi_*$ su $Z_k / B_k = H_k(C)$, e l'applicazione su $C_k / Z_k$, che $\partial$ coniuga a $\varphi_{k-1}|_{B_{k-1}}$. La somma si cancella a catena come nella dimostrazione del @lem:lef-chain-trace.
2. Le matrici di $f_k \otimes \mathbb{Z}/p$ sono quelle di $f_k$ modulo $p$. Per la parte 1 su $\mathbb{Z}/p$, la somma delle tracce su $H_k(X; \mathbb{Z}/p)$ è $\sum_k (-1)^k \operatorname{tr} f_k$ modulo $p$, che è $L(f)$ per il @thm:lef-hopf-trace.
3. La somma è $1 - 1 + 1 = 1 = L(\mathrm{id})$.
:::

::: solution exr:lef-approximation-proof
1. $|\mathcal{K}| \subseteq \mathbb{R}^{m+1}$, e $x_v$ è una coordinata. La chiusura di un simplesso aperto è il simplesso chiuso, e $\operatorname{St} v$ è un'unione finita di simplessi aperti.
2. Le stelle aperte di $\mathcal{L}$ ricoprono $|\mathcal{L}|$, e sono aperte per la parte 1, quindi le loro controimmagini formano un ricoprimento aperto. Lo spazio $|\mathcal{K}|$ è uno spazio metrico compatto, quindi il @thm:cpt-lebesgue-number dà $\delta$, con ogni palla $B(x, \delta)$ contenuta in un insieme del ricoprimento. Un insieme $A$ di diametro minore di $\delta$ che contiene un punto $a$ è contenuto in $B(a, \delta)$.
3. Per il @lem:exc-diameter, $\operatorname{mesh} \operatorname{Sd}^r \mathcal{K} \le (\frac{n}{n+1})^r \operatorname{mesh} \mathcal{K}$, che tende a $0$. Lo stesso lemma applicato a $\operatorname{Sd}^r \mathcal{K}$ mostra che la finezza non cresce con $r$.
4. Se $x \in \operatorname{St} v$, allora $v$ è un vertice del supporto di $x$, quindi $x$ e $v$ stanno in un simplesso chiuso e $|x - v| < \delta$. Quindi $\operatorname{St} v \subseteq B(v, \delta)$, che è contenuto in un $f^{-1}(\operatorname{St} w)$, e poni $g(v) = w$. Allora il @lem:lef-approximation-close mostra che $g$ è simpliciale e omotopa a $f$.
5. Se $x_v > 0$, allora $|g|(x) = \sum_u x_u e_{g(u)}$ ha coordinata almeno $x_v > 0$ in $g(v)$.
6. Per $r = 0$, $\operatorname{St} 0 = [0, 1)$ contiene $0$ e $\frac{1}{2}$, con $f(0) = 0 \notin \operatorname{St} 1$ e $f(\frac{1}{2}) = 1 \notin \operatorname{St} 0$. Per $r = 1$, poni $g(0) = 0$, $g(\frac{1}{2}) = 1$ e $g(1) = 0$. Allora $f([0, \frac{1}{2})) = [0, 1)$, $f((0, 1)) = (0, 1]$ e $f((\frac{1}{2}, 1]) = [0, 1)$ stanno nelle stelle giuste.
:::

::: solution exr:lef-torus-proof
1. Gli insiemi sono $\varnothing$, $\{ 1 \}$, $\{ 2 \}$ e $\{ 1, 2 \}$, che danno $1 - a_{11} - a_{22} + \det A$.
2. L'insieme vuoto dà $1$, gli insiemi con un elemento $-(0 + 0 + 1)$, le coppie $0 + 0 + 0$, e l'insieme intero $-\det A = -1$. La somma è $-1$, e $\det(I - A) = -1$ con lo sviluppo lungo l'ultima riga.
3. Il nucleo di $A - I$ è un sottospazio non nullo di $\mathbb{R}^n$. I suoi punti sono fissi, e una retta per $0$ ha infiniti punti distinti modulo $\mathbb{Z}^n$.
:::

::: solution exr:lef-periodic-count
1. $\det(I - A^n) = 1 - t_n + 1 = 2 - t_n$ e $t_n = \lambda^n + \lambda^{-n} > 2$. I numeri $\lambda^{\pm 1}$ sono le radici di $x^2 - 3 x + 1$, che dà la ricorrenza.
2. $t_n = 2, 3, 7, 18, 47, 123, 322$, quindi $N_1, \ldots, N_6 = 1, 5, 16, 45, 121, 320$.
3. Un punto con $f^n x = x$ ha periodo minimo $d$ che divide $n$. Quindi $P_1, \ldots, P_6 = 1, 4, 15, 40, 120, 300$. I punti di periodo minimo $n$ si raggruppano in orbite di $n$ punti ognuna.
:::

::: solution exr:lef-lefschetz1926
1. I punti $(z, z^d)$ con $z^d = z$, il cui numero è $|d - 1|$.
2. $\det = 1 - d = L(f_d)$.
3. In ogni intersezione il grafico ha pendenza $3$ e la diagonale pendenza $1$, quindi la coppia di direzioni tangenti ha ogni volta lo stesso orientamento. Ogni intersezione conta $-1$, e la somma $-2$ è il numero di intersezione $1 - 3$ della parte 2.
:::

::: solution exr:lef-hopf1929
1. Se $x$ ha supporto $s$, allora $|f|(x)$ ha supporto $f(s)$. Un punto fisso dà $f(s) = s$.
2. Componi $r$ con la rotazione di $\pi$ attorno all'asse verticale. La composizione è l'applicazione antipodale, e la rotazione è omotopa all'identità.
3. $L(f) = 1 + \deg f = 0$ dà $\deg f = -1 = \deg a$. Per il teorema di Hopf $f \simeq a$, che non ha punti fissi.
:::

::: solution exr:lef-compute
1. `Number` dà $2$, $0$ e $1$, e lo fa anche `HomologyTraces`.
2. I conteggi sono $1, 5, 16, 45, 121, 320, 841, 2205, \ldots$, fino a $228826125$ per $n = 20$, e `TorusFixed` è d'accordo per $n \le 8$.
3. Ci sono $120$ matrici di questo tipo, $60$ con $\det(I - A) = 1$ e $60$ con $\det(I - A) = -1$.
:::

::: solution exr:lef-lean-cat
`Matrix.det_fin_two` sviluppa il determinante, e `simp` calcola gli elementi di $I - A$ e l'aritmetica.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic

example : Matrix.det ((1 : Matrix (Fin 2) (Fin 2) ℤ) - !![2, 1; 1, 1]) = -1 := by
  simp [Matrix.det_fin_two]
```
:::
