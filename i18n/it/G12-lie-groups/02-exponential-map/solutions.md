---
title: Risposte e soluzioni
source: content/G12-lie-groups/02-exponential-map/solutions.md
source_hash: "93f021fd"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gexp-opening
1. La prima rotazione fissa $\mathbf{e}_1$ e la seconda la manda in $-\mathbf{e}_3$. Allo stesso modo $\mathbf{e}_2 \mapsto \mathbf{e}_3 \mapsto \mathbf{e}_1$ e $\mathbf{e}_3 \mapsto -\mathbf{e}_2 \mapsto -\mathbf{e}_2$. Il vettore $(1, 1, -1)$ è fisso, quindi fornisce l'asse.
2. $\cos\frac{\theta}{2} = 0$, quindi $\theta = 180^\circ$. Resta solo il termine con $k$, quindi l'asse è l'asse $z$.
3. La prima correzione è $\frac{1}{2} \, \mathbf{a} \times \mathbf{b}$. Si annulla esattamente quando $\mathbf{b}$ è un multiplo di $\mathbf{a}$. Per tali $\mathbf{b}$ tutte e due le rotazioni hanno lo stesso asse e gli angoli si sommano.
:::

::: answer chk:gexp-abelian
1. Il vettore $v_1 = (1, 1)$ è uno dei più corti, di lunghezza $\sqrt{2}$. La proiezione di $(2, 0)$ sulla retta ortogonale a $v_1$ è $(1, -1)$, e le proiezioni del gruppo sono i multipli di esso. Quindi $(1, 1)$, $(2, 0)$ è una base. Un'altra base è $(1, 1)$, $(1, -1)$.
2. È $\mathbb{R}^2$. L'applicazione $(s, t) \mapsto \operatorname{diag}(e^s, e^t)$ è un isomorfismo.
3. Sì. $\exp(tY) = \exp(sX) \exp(tY) \exp(-sX) = \exp(t \operatorname{Ad}(\exp sX) Y)$ per ogni $t$ dà $\operatorname{Ad}(\exp sX) Y = Y$. La derivata in $s = 0$ è $[X, Y] = 0$.
:::

::: answer chk:gexp-derivative
1. È $Y$, perché $[X(t), X'(t)] = [X_0 + tY, Y] = 0$.
2. Da $[H, E] = 2E$ e $[H, F] = -2F$ gli autovalori sono $0$, $2$ e $-2$. La matrice $\pi(E - F)$ ha autovalori $\pm i\pi$, quindi $\operatorname{ad} \pi(E - F)$ ha differenze $0$ e $\pm 2\pi i$ come autovalori. Quindi $\exp$ non è un diffeomorfismo locale lì.
3. Per l'@eq:gexp-su2 l'immagine è un punto esattamente se $\sin\frac{\theta}{2} = 0$, cioè per $\theta = 2\pi k$ con $k = 1, 2, \dots$
:::

::: answer chk:gexp-bch
1. $X * Y = tE + tF + \frac{t^2}{2} H + \cdots$, poiché $[E, F] = H$.
2. Per vettori perpendicolari $\mathbf{a} \times (\mathbf{a} \times \mathbf{b}) = -|\mathbf{a}|^2 \, \mathbf{b}$. Il parentesi di $Y$ con $[X, [X, Y]]$ è quindi un multiplo di $\mathbf{b} \times \mathbf{b} = \mathbf{0}$.
3. Per $|X| + |Y| < \frac{1}{3} \ln 2 = 0.231$.
:::

::: answer chk:gexp-coordinates
1. Con $x = y = 1$ e $z = -\frac{1}{2}$ il secondo membro è $\exp(X + Y)$. Quindi $\exp(X + Y) = \exp X \exp Y \exp(-\frac{1}{2} Z)$, con le coordinate $(1, 1, -\frac{1}{2})$.
2. La rotazione di $90^\circ$ attorno all'asse $y$ manda $\mathbf{e}_3$ in $\mathbf{e}_1$. Quindi $\exp(x\hat{\mathbf{e}}_1) \exp(\frac{\pi}{2} \hat{\mathbf{e}}_2) \exp(z\hat{\mathbf{e}}_3) = \exp((x + z)\hat{\mathbf{e}}_1) \exp(\frac{\pi}{2} \hat{\mathbf{e}}_2)$. Tutte le terne $(x, 90^\circ, -x)$ appartengono a questa rotazione. Le coordinate devono essere uniche vicino al punto.
:::

::: answer chk:gexp-continuous
1. Sono $t \mapsto e^{ct}$ con $c \in \mathbb{R}$, per il Passo 2 con $H = \mathbb{R}_{>0}$.
2. Serve per trovare $t_0$ tale che $\gamma(t) \in V$ per $|t| \le t_0$, e per passare dall'insieme denso dei numeri $t_0 k/2^m$ a tutti i $t$.
3. Sì, per il @thm:gexp-continuous-smooth. Sono $(s, t) \mapsto e^{i(as + bt)}$ con $a, b \in \mathbb{R}$.
:::

::: answer chk:gexp-small
1. Sì, il gruppo delle tre radici cubiche di $1$, con gli angoli $0^\circ$ e $\pm 120^\circ$.
2. L'intervallo $(-1, 1)$ non contiene sottogruppi tranne $\{0\}$, quindi $\mathbb{Q}$ è un gruppo senza sottogruppi piccoli. Non è localmente compatto: ogni intorno di $0$ contiene una successione che converge in $\mathbb{R}$ a un numero irrazionale vicino a $0$. Quindi il @thm:gexp-gleason-yamabe non dice niente su $\mathbb{Q}$.
3. $G' = \mathbb{Z}_p$ e $K = p^m \mathbb{Z}_p$. Il quoziente è un gruppo finito con $p^m$ elementi.
:::

::: answer chk:gexp-computing
1. $T_{1, 1} = [Z_1, X + Y] = 0$ e $T_{1, 0} = 0$, quindi $T_{2, 2} = [Z_1, T_{1, 1}] + [Z_2, T_{1, 0}] = 0$. Quindi $3Z_3 = \frac{1}{2} [X - Y, Z_2] = \frac{1}{4} [X - Y, [X, Y]]$. Questo è $Z_3$ dell'@eq:gexp-low.
2. È $A + B$, per il @lem:gexp-commuting.
3. L'errore del primo metodo è di circa $57.1^\circ/n$, quindi servono $n = 115$ passi. L'errore del secondo metodo è di circa $17.3^\circ/n^2$, quindi bastano $6$ passi.
:::

## Esercizi

::: solution exr:gexp-axb
Sia $M$ la matrice. Allora $M^2 = xM$, quindi $M^k = x^{k - 1} M$ per $k \ge 1$. Sia $E(x) = \frac{e^x - 1}{x}$ con $E(0) = 1$. Allora
$$ e^M = I + \sum_{k \ge 1} \frac{x^{k - 1}}{k!} M = I + E(x) M = \begin{pmatrix} e^x & y E(x) \\ 0 & 1 \end{pmatrix} . $$
Quindi $\exp(x, y) = (e^x, y E(x))$, come nell'@eq:gexp-axb. La funzione $E$ è liscia e positiva. Quindi $\exp$ ha l'inversa liscia $(a, b) \mapsto (\ln a, b/E(\ln a))$ ed è un diffeomorfismo su $G$.

Il prodotto di $(a, b)$ e $(a', b')$ è $(aa', ab' + b)$. Quindi
$$ (x, y) * (x', y') = \Big( x + x' , \; \frac{e^x E(x') \, y' + E(x) \, y}{E(x + x')} \Big) . $$
Qui $\exp$ è iniettiva, quindi questa formula vale per tutte le coppie, non solo per quelle piccole.
:::

::: solution exr:gexp-right-angles
Nell'@eq:gexp-quaternion scambia i fattori. Il prodotto $\frac{1}{2} (1 + j)(1 + i) = \frac{1}{2} (1 + i + j + ji)$ ha $ji = -k$. Quindi $\cos\frac{\theta}{2} = \frac{1}{2}$ e l'asse è $(1, 1, -1)$. Il vettore di rotazione è $\frac{2\pi}{3\sqrt{3}} (1, 1, -1) = (1.2092, 1.2092, -1.2092)$.

La rotazione che porta un risultato nell'altro è data dal quaternione
$$ \tfrac{1}{4} (1 + i + j + k)(1 - i - j + k) = \tfrac{1}{2} (1 + i - j + k) , $$
poiché $1 - i - j + k$ è il coniugato di $1 + i + j - k$. La sua parte reale è $\frac{1}{2}$, quindi l'angolo è $120^\circ$. L'ordine di due rotazioni di $90^\circ$ fa una differenza grande quanto il prodotto stesso.
:::

::: solution exr:gexp-degree-two
Fino al grado $2$,
$$ u = e^X e^Y - 1 = (X + Y) + \big( \tfrac{1}{2} X^2 + XY + \tfrac{1}{2} Y^2 \big) + \cdots , \qquad \log(1 + u) = u - \tfrac{1}{2} u^2 + \cdots . $$
La parte di grado $2$ di $u^2$ è $(X + Y)^2 = X^2 + XY + YX + Y^2$. Quindi la parte di grado $2$ del logaritmo è
$$ \tfrac{1}{2} X^2 + XY + \tfrac{1}{2} Y^2 - \tfrac{1}{2} (X^2 + XY + YX + Y^2) = \tfrac{1}{2} (XY - YX) . $$
:::

::: solution exr:gexp-heisenberg
Il prodotto di tre matrici $3 \times 3$ strettamente triangolari superiori è $0$. Quindi $e^M = I + M + \frac{1}{2} M^2$, e
$$ e^X e^Y = I + X + Y + \tfrac{1}{2} X^2 + XY + \tfrac{1}{2} Y^2 . $$
Sia $W = X + Y + \frac{1}{2} [X, Y]$. Allora $W^2 = (X + Y)^2$, perché tutti gli altri prodotti hanno almeno tre fattori. Quindi
$$ e^W = I + X + Y + \tfrac{1}{2} (XY - YX) + \tfrac{1}{2} (X^2 + XY + YX + Y^2) = e^X e^Y . $$
Sia $g = I + u$ in $\mathrm{Heis}$, quindi $u$ è strettamente triangolare superiore. Se $e^M = g$, allora $u = M + \frac{1}{2} M^2$ e $u^2 = M^2$, quindi $M = u - \frac{1}{2} u^2$. Viceversa, questa $M$ soddisfa $M^2 = u^2$ ed $e^M = I + u$. Quindi ogni $g$ ha esattamente un logaritmo.
:::

::: solution exr:gexp-unitary
Se $X^* = -X$, allora $(e^X)^* = e^{-X}$, quindi $e^X \in U(n)$. Se inoltre $\operatorname{tr} X = 0$, allora $\det e^X = e^{\operatorname{tr} X} = 1$.

Sia $U \in U(n)$. Essendo normale, si ha $U = VDV^{-1}$ con $V$ unitaria e $D$ diagonale (per il @thm:spec-complex). Le entries di $D$ hanno valore assoluto $1$, quindi $D = \operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$. Poni $X = V \operatorname{diag}(i\theta_1, \dots, i\theta_n) V^{-1}$. Allora $X^* = -X$ e $e^X = U$.

Sia $\det U = 1$. Allora $\theta_1 + \dots + \theta_n = 2\pi m$ con $m \in \mathbb{Z}$. Sostituisci $\theta_1$ con $\theta_1 - 2\pi m$. Questo non cambia $D$ e ora $\operatorname{tr} X = 0$.
:::

::: solution exr:gexp-sl2
Per la @prop:lgp-sl2-not-onto, $\operatorname{tr} e^X \ge -2$, con uguaglianza solo per $-I$. Quindi l'immagine è contenuta nell'insieme dato. Mostriamo che ogni elemento $g$ dell'insieme è un'esponenziale.

- Se $\operatorname{tr} g > 2$, allora $g$ ha due autovalori reali $\lambda$ e $1/\lambda$ con $\lambda > 1$. Quindi $g = P \operatorname{diag}(\lambda, 1/\lambda) P^{-1}$, e questa è $\exp\big( P \operatorname{diag}(\ln\lambda, -\ln\lambda) P^{-1} \big)$.
- Se $\operatorname{tr} g = 2$, poni $N = g - I$. Per il teorema di Cayley-Hamilton $N^2 = 0$. Inoltre $\operatorname{tr} N = 0$, ed $e^N = I + N = g$.
- Se $-2 < \operatorname{tr} g < 2$, scrivi $\operatorname{tr} g = 2\cos\omega$ con $0 < \omega < \pi$. Il teorema di Cayley-Hamilton dà $g^2 - 2\cos\omega \, g + I = 0$, quindi $(g - \cos\omega \, I)^2 = -\sin^2\omega \, I$. Poni $X = \frac{\omega}{\sin\omega} (g - \cos\omega \, I)$. Allora $\operatorname{tr} X = 0$ e $X^2 = -\omega^2 I$. Quindi $e^X = \cos\omega \, I + \frac{\sin\omega}{\omega} X = g$.
- $-I = \exp(\pi(E - F))$, la rotazione di $180^\circ$.
:::

::: solution exr:gexp-so3-dexp
Sia $A = \hat{\mathbf{a}}$. Come applicazione su $\mathbb{R}^3$, $\operatorname{ad} \hat{\mathbf{a}}$ è $\mathbf{y} \mapsto \mathbf{a} \times \mathbf{y}$, cioè proprio $A$. Vale $A^3 = -\theta^2 A$. Quindi le potenze dispari sono $A^{2m + 1} = (-\theta^2)^m A$, mentre quelle pari sono $A^{2m + 2} = (-\theta^2)^m A^2$ per $m \ge 0$. Inseriamole nell'@eq:gexp-beta:
$$ \beta(A) = I - \sum_{m \ge 0} \frac{(-1)^m \theta^{2m}}{(2m + 2)!} A + \sum_{m \ge 0} \frac{(-1)^m \theta^{2m}}{(2m + 3)!} A^2 . $$
Le due somme valgono $\frac{1 - \cos\theta}{\theta^2}$ e $\frac{\theta - \sin\theta}{\theta^3}$.

Sull'asse $\mathbb{R}\mathbf{a}$ l'applicazione $\beta(A)$ è l'identità. Sul piano ortogonale a $\mathbf{a}$, $A$ agisce come moltiplicazione per $i\theta$ se si identifica il piano con $\mathbb{C}$. Quindi $\beta(A)$ vi agisce come moltiplicazione per $\beta(i\theta) = \frac{1 - e^{-i\theta}}{i\theta}$. Questo vale $0$ esattamente per $\theta = 2\pi k$ con $k = 1, 2, \dots$. Per tutti gli altri valori $\theta > 0$ l'inversa esiste, e nel piano è la moltiplicazione per
$$ \frac{i\theta}{1 - e^{-i\theta}} = \frac{\theta}{2} \cot\frac{\theta}{2} + \frac{i\theta}{2} . $$
L'applicazione $I + \frac{1}{2} A + cA^2$ è l'identità sull'asse, e nel piano vale $1 + \frac{i\theta}{2} - c\theta^2$. Quindi
$$ \beta(A)^{-1} = I + \tfrac{1}{2} \hat{\mathbf{a}} + \frac{1}{\theta^2} \Big( 1 - \frac{\theta}{2} \cot\frac{\theta}{2} \Big) \hat{\mathbf{a}}^2 . $$
:::

::: solution exr:gexp-su2-singular
Gli autovalori di $\operatorname{ad} X$ sono $0$, $i\theta$ e $-i\theta$, quindi
$$ \det \beta(\operatorname{ad} X) = \beta(0) \beta(i\theta) \beta(-i\theta) = \frac{(1 - e^{-i\theta})(1 - e^{i\theta})}{\theta^2} = \frac{2 - 2\cos\theta}{\theta^2} = \Big( \frac{2}{\theta} \sin\frac{\theta}{2} \Big)^2 . $$
Per $X = 0$ il determinante vale $1$. Quindi i punti in cui $\exp$ non è un differomorfismo locale sono quelli con $\theta = 2\pi k$ e $k = 1, 2, \dots$

In tale punto $\beta(\operatorname{ad} X)$ è l'identità su $\mathbb{R}X$ ed è $0$ sul piano ortogonale a $\mathbf{a}$. Quindi il nucleo di $d\exp_X$ è questo piano, che è il piano tangente alla sfera. L'immagine è la retta generata da $d(L_g) X$ con $g = \exp X = (-1)^k I$.

Intorno a $X$ l'applicazione non è iniettiva: ogni intorno di $X$ contiene infiniti punti della sfera, e tutti vanno in $g$.
:::

::: solution exr:gexp-closed-rn
Sia $V = \{ v \in \mathbb{R}^n : \mathbb{R}v \subseteq H \}$. Per $v, w \in V$ si ha $t(v + w) = tv + tw \in H$, quindi $V$ è uno spazio vettoriale. Siano $v_1, \dots, v_p$ una base di $V$ e sia $H' = H \cap V^\perp$. Scrivi $h \in H$ come $v + w$ con $v \in V$ e $w \in V^\perp$. Allora $w = h - v \in H$, quindi $H = V \oplus H'$.

*$H'$ è discreto.* In caso contrario esistono $h_m \in H'$ con $h_m \ne 0$ e $h_m \to 0$. Passa a una sottosuccessione tale che $h_m/|h_m| \to u$, quindi $|u| = 1$ e $u \in V^\perp$. Sia $t \in \mathbb{R}$ e sia $k_m$ il più grande intero tale che $k_m |h_m| \le t$. Allora $k_m |h_m| \to t$, quindi $k_m h_m \to tu$. L'insieme $H'$ è chiuso, quindi $tu \in H'$. Poiché questo vale per ogni $t$, si ha $u \in V$. Ma $V \cap V^\perp = \{0\}$, una contraddizione.

Per il @lem:gexp-discrete $H' = \mathbb{Z} v_{p + 1} + \dots + \mathbb{Z} v_{p + q}$ con vettori indipendenti di $V^\perp$. Insieme a $v_1, \dots, v_p$ sono indipendenti.
:::

::: solution exr:gexp-degree-four
Sia $B = [X, Y]$. Vale $T_{1, 0} = 0$ e $T_{1, 1} = [Z_1, X + Y] = 0$. Per $n = 1$ ottieni $2Z_2 = \frac{1}{2} [X - Y, X + Y] = B$. Per $n = 2$ inoltre $T_{2, 2} = 0$, quindi
$$ 3Z_3 = \tfrac{1}{2} [X - Y, \tfrac{1}{2} B] , \qquad Z_3 = \tfrac{1}{12} [X - Y, B] = \tfrac{1}{12} \big( [X, [X, Y]] + [Y, [Y, X]] \big) . $$
Per $n = 3$ serve $T_{2, 3} = [Z_1, T_{1, 2}] + [Z_2, T_{1, 1}] + [Z_3, T_{1, 0}] = [X + Y, T_{1, 2}]$. Qui $T_{1, 2} = [Z_1, 0] + [Z_2, X + Y] = -\frac{1}{2} [X + Y, B]$. Ponendo $b_2 = \frac{1}{12}$,
$$ 4Z_4 = \tfrac{1}{24} [X - Y, [X - Y, B]] - \tfrac{1}{24} [X + Y, [X + Y, B]] = -\tfrac{1}{12} \big( [X, [Y, B]] + [Y, [X, B]] \big) . $$
Per l'identità di Jacobi, $[X, [Y, B]] - [Y, [X, B]] = [[X, Y], B] = [B, B] = 0$. Quindi $4Z_4 = -\frac{1}{6} [Y, [X, B]]$ e $Z_4 = -\frac{1}{24} [Y, [X, [X, Y]]]$.
:::

::: solution exr:gexp-symmetric
Per $s$ piccolo poni $S(s) = \log\big( \exp(\frac{s}{2} X) \exp(sY) \exp(\frac{s}{2} X) \big)$. Il coefficiente di $s^n$ è la parte di grado $n$. L'inverso del prodotto è $\exp(-\frac{s}{2} X) \exp(-sY) \exp(-\frac{s}{2} X)$. Quindi $\exp S(-s) = \exp(-S(s))$. Poiché $\exp$ è iniettiva vicino a $0$, si ha $S(-s) = -S(s)$. Quindi tutti i poteri pari di $s$ hanno coefficiente $0$.

Sia $B = [X, Y]$. Per l'@eq:gexp-low, $W = (\frac{1}{2} X) * Y$ ha le parti
$$ W_1 = \tfrac{1}{2} X + Y , \qquad W_2 = \tfrac{1}{4} B , \qquad W_3 = \tfrac{1}{48} [X, B] - \tfrac{1}{24} [Y, B] . $$
Sia $V = \frac{1}{2} X$. La parte di grado $3$ di $W * V$ è
$$ W_3 + \tfrac{1}{2} [W_2, V] + \tfrac{1}{12} \big( [W_1, [W_1, V]] + [V, [V, W_1]] \big) . $$
Il secondo termine è $-\frac{1}{16} [X, B]$. Poiché $[W_1, V] = -\frac{1}{2} B$, il terzo è $\frac{1}{12} [-\frac{1}{2} W_1 + \frac{1}{2} V, B] = -\frac{1}{24} [Y, B]$. La somma è
$$ -\tfrac{1}{24} [X, [X, Y]] - \tfrac{1}{12} [Y, [X, Y]] . $$
:::

::: solution exr:gexp-unipotent
L'algebra di Lie $\mathfrak{n}$ è costituita dalle matrici triangolari superiori strette, e un prodotto di $n$ di esse è $0$. Quindi per $M \in \mathfrak{n}$ e $u = g - I$ con $g \in N$,
$$ \exp M = \sum_{k = 0}^{n - 1} \frac{M^k}{k!} , \qquad \log g = \sum_{k = 1}^{n - 1} \frac{(-1)^{k - 1}}{k} u^k . $$
Tutte e due sono applicazioni polinomiali, da $\mathfrak{n}$ a $N$ e da $N$ a $\mathfrak{n}$. Le serie formali di potenze di $e^z - 1$ e $\log(1 + w)$ sono inverse l'una dell'altra. Quindi $\log \exp M = M$ e $\exp \log g = g$, perché tutti i termini dalla potenza $n$ in poi sono $0$. Le applicazioni polinomiali sono lisce, quindi $\exp$ è un diffeomorfismo.

Sia $\mathfrak{h}$ una sott'algebra e siano $X, Y \in \mathfrak{h}$. L'algebra $\mathfrak{n}$ è nilpotente, quindi per la @prop:gexp-nilpotent vale $\exp X \exp Y = \exp(X * Y)$. Qui $X * Y$ è una somma finita di parentesi di $X$ e $Y$, quindi appartiene a $\mathfrak{h}$. Inoltre $(\exp X)^{-1} = \exp(-X)$. Quindi $\exp \mathfrak{h}$ è un sottogruppo. Il sottospazio $\mathfrak{h}$ è chiuso in $\mathfrak{n}$, e $\exp$ è un omeomorfismo, quindi $\exp \mathfrak{h}$ è chiuso in $N$.
:::

::: solution exr:gexp-borel
*Il caso $G = \mathbb{R}$.* Sia $V$ un intorno di $e$ in $H$. Per la continuità di $(g, h) \mapsto gh^{-1}$ esiste un intorno aperto $V_0$ di $e$ tale che $V_0 V_0^{-1} \subseteq V$. La topologia di $H$ ha una base numerabile, quindi un numero numerabile delle traslazioni $V_0 h$ ricopre $H$, diciamo $V_0 h_1, V_0 h_2, \dots$. Gli insiemi $B_m = F^{-1}(V_0 h_m)$ sono insiemi di Borel e ricoprono $\mathbb{R}$. Quindi uno di essi ha misura di Lebesgue positiva. Per $s, t \in B_m$,
$$ F(s - t) = F(s) F(t)^{-1} \in V_0 h_m h_m^{-1} V_0^{-1} \subseteq V . $$
Per l'@exr:omeas-steinhaus le differenze $s - t$ contengono un intorno di $0$. Quindi $F$ è continua in $0$. Poiché $F(t_0 + t) = F(t_0) F(t)$, è continua dappertutto.

*Il caso generale.* Siano $E_1, \dots, E_n$ una base di $\mathfrak{g}$. L'applicazione $t \mapsto F(\exp tE_i)$ è misurabile di Borel, come composizione di un'applicazione continua e di una misurabile di Borel. È un omomorfismo, quindi è continua per il primo caso. Per il Passo 2 della dimostrazione del @thm:gexp-continuous-smooth essa vale $\exp(tY_i)$. Il Passo 3 di quella dimostrazione usa solo questo fatto, e mostra che $F$ è liscio.
:::

::: solution exr:gexp-sl2c
*Non suriettiva.* Sia $g = -(I + E)$ con $E = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$. La sua traccia è $-2$. Supponi che $g = e^X$ con $\operatorname{tr} X = 0$. Per il teorema di Cayley-Hamilton $X^2 = \mu^2 I$ per qualche $\mu \in \mathbb{C}$. Se $\mu = 0$, allora $e^X = I + X$ ha traccia $2$. Quindi $\mu \ne 0$, e la serie dà $e^X = \cosh\mu \, I + \frac{\sinh\mu}{\mu} X$. La traccia dà $\cosh\mu = -1$. Allora $\sinh^2\mu = \cosh^2\mu - 1 = 0$, quindi $e^X = -I \ne g$.

*Surgettiva dopo il quoziente.* Sia $g \in SL(2, \mathbb{C})$. Se $g$ è diagonalizzabile, allora $g = P \operatorname{diag}(z, 1/z) P^{-1}$. Scegli $\mu$ tale che $e^\mu = z$. Allora $g = \exp\big( P \operatorname{diag}(\mu, -\mu) P^{-1} \big)$. Se $g$ non è diagonalizzabile, i suoi due autovalori sono uguali, quindi tutti e due valgono $1$ o tutti e due valgono $-1$. Allora $g = \pm(I + N)$ con $N^2 = 0$ e $\operatorname{tr} N = 0$. Qui $I + N = e^N$, quindi la classe di $g$ è quella di $e^N$.
:::

::: solution exr:gexp-goldberg
*La funzione generatrice.* Per un numero $t$ sia
$$ \Gamma(z) = \frac{e^z - 1}{1 + t(e^z - 1)} = \sum_{s \ge 1} \gamma_s(t) z^s . $$
Il primo coefficiente è $1$. Un calcolo diretto dà $\frac{\partial\Gamma}{\partial t} = -\Gamma^2$ e
$$ \frac{\partial\Gamma}{\partial z} = \frac{e^z}{(1 + t(e^z - 1))^2} = (1 - t\Gamma)\big( 1 + (1 - t)\Gamma \big) = 1 + (1 - 2t)\Gamma - t(1 - t)\Gamma^2 = 1 + \frac{\partial}{\partial t} \big( t(1 - t)\Gamma \big) . $$
I coefficienti di $z^{s - 1}$ con $s \ge 2$ danno $s\gamma_s = \frac{d}{dt} \big( t(1 - t)\gamma_{s - 1} \big)$. Quindi questi sono i $\gamma_s$ dell'esercizio.

*L'inverso di $1 + tu$.* Sia $u = e^x e^y - 1$, $p = \Gamma(x)$ e $q = \Gamma(y)$. Allora $(1 - tp)^{-1} = 1 + t(e^x - 1)$ e $(1 - tp)^{-1} p = e^x - 1$, e lo stesso vale per $q$ e $y$. Quindi
$$ (1 - tp)^{-1} \big( 1 - t(t - 1) pq \big) (1 - tq)^{-1} = (1 - t + te^x)(1 - t + te^y) - t(t - 1)(e^x - 1)(e^y - 1) . $$
Il secondo membro è $1 - t + te^x e^y = 1 + tu$. Prendendo gli inversi otteniamo
$$ \frac{u}{1 + tu} = \frac{1}{t} \big( 1 - (1 + tu)^{-1} \big) = \frac{1}{t} \Big( 1 - (1 - tq) \sum_{k \ge 0} t^k (t - 1)^k (pq)^k (1 - tp) \Big) . $$

*I coefficienti.* Il prodotto $(pq)^k$ con $k \ge 1$ ha coefficiente $-t^{k - 1}(t - 1)^k = a_{2k}$. I prodotti $(pq)^k p$ e $q(pq)^k$ hanno tutti e due $t^k(t - 1)^k = a_{2k + 1}$. Il prodotto $(qp)^k$ con $k \ge 1$ ha $-t^k(t - 1)^{k - 1}$. Ora inserisci $p = \sum \gamma_s x^s$ e $q = \sum \gamma_s y^s$. Una parola $w$ che inizia con $x$ e ha $m$ blocchi proviene solo dal prodotto $pqp\cdots$ con $m$ fattori. Il suo coefficiente lì è $\gamma_{s_1} \cdots \gamma_{s_m}$. Integra rispetto a $t$.

*Parole che iniziano con $y$.* Per $m$ dispari non cambia niente. Per $m = 2k$ il fattore $a_{2k}$ viene sostituito da $-t^k(t - 1)^{k - 1}$. Qui la sostituzione $t \mapsto 1 - t$ è utile. Da $\frac{e^z - 1}{1 + (1 - t)(e^z - 1)} = -\frac{e^{-z} - 1}{1 + t(e^{-z} - 1)}$ si ricava $\gamma_s(1 - t) = (-1)^{s - 1} \gamma_s(t)$. Sia $n$ il numero di lettere. La sostituzione moltiplica il prodotto dei $\gamma_{s_i}$ per $(-1)^{n - m}$, che vale $(-1)^n$ per $m = 2k$, e trasforma $-t^k(t - 1)^{k - 1}$ in $-a_{2k}$. Quindi il coefficiente è $(-1)^{n - 1}$ volte quello della parola con $x$ e $y$ scambiate.

*Esempi.* Vale $\gamma_2 = \frac{1}{2} - t$. Quindi
$$ c_{xy} = \int_0^1 (1 - t) \, dt = \tfrac{1}{2} , \qquad c_{xxy} = \int_0^1 (1 - t)(\tfrac{1}{2} - t) \, dt = \tfrac{1}{12} , $$
$$ c_{xyx} = \int_0^1 t(t - 1) \, dt = -\tfrac{1}{6} , \qquad c_{xyxy} = -\int_0^1 t(t - 1)^2 \, dt = -\tfrac{1}{12} . $$
:::

::: solution exr:gexp-zassenhaus
*Un intorno.* Scegli una norma su $\mathfrak{g}$. Sia $c(X, Y)$ il logaritmo del commutatore $\exp X \exp Y \exp(-X) \exp(-Y)$. È definito e liscio per $|X|, |Y| \le \varepsilon_0$ con un opportuno $\varepsilon_0 > 0$. Poiché $c(X, 0) = c(0, Y) = 0$,
$$ c(X, Y) = \int_0^1 \!\! \int_0^1 \frac{\partial^2}{\partial s \, \partial t} \, c(sX, tY) \, ds \, dt , \qquad |c(X, Y)| \le K |X| |Y| $$
con una costante $K$. Scegli $\varepsilon \le \varepsilon_0$ con $K\varepsilon \le \frac{1}{2}$ e sufficientemente piccolo perché $\exp$ sia un omeomorfismo dalla palla chiusa di raggio $\varepsilon$ alla sua immagine e perché immagini la palla aperta $B_\varepsilon$ su un insieme aperto. Sia $U = \exp B_\varepsilon$ e poni $|g| = |X|$ per $g = \exp X \in U$. Allora per $g, h \in U$ il commutatore $[g, h]$ appartiene a $U$ e $|[g, h]| \le \frac{1}{2} |h|$.

*Un numero finito di elementi.* Sia $\Gamma$ discreto e generato da elementi di $U$, e sia $S = \Gamma \cap U$. Se $S$ fosse infinito, i suoi elementi si accumulerebbero in un punto dell'insieme compatto $\exp \overline{B_\varepsilon}$. Allora esisterebbero $g \ne h$ in $S$ con $g^{-1} h$ tanto vicino a $e$ quanto vogliamo, in contraddizione con la discrezione. Quindi $S$ è finito. Il commutatore di due elementi di $S$ appartiene a $S$.

*Commutatori lunghi.* Sia $S_1 = S$ e $S_{i + 1} = \{ [g, h] : g \in S, h \in S_i \}$. Da $S_2 \subseteq S_1$ si ottiene per induzione $S_{i + 1} \subseteq S_i$. Gli elementi di $S_{i + 1}$ hanno lunghezza al più $2^{-i} \varepsilon$. Poiché $S$ è finito, esiste un $c$ tale che $S_{c + 1} = \{e\}$.

*Una serie centrale.* Sia $\Gamma_i$ il sottogruppo generato da $S_i$. Quindi $\Gamma_1 = \Gamma$, $\Gamma_{i + 1} \subseteq \Gamma_i$ e $\Gamma_{c + 1} = \{e\}. Affermiamo che $\Gamma_i$ è normale e $[\Gamma, \Gamma_i] \subseteq \Gamma_{i + 1}$ per $i \le c$. Scendiamo da $i = c$ e supponi che $\Gamma_{i + 1}$ sia normale in $\Gamma$. In $\Gamma/\Gamma_{i + 1}$ le immagini di $S_i$ commutano con le immagini di $S$, perché $[g, h] \in S_{i + 1}$ per $g \in S$ e $h \in S_i$. L'insieme $S$ genera $\Gamma$, quindi l'immagine di $\Gamma_i$ è centrale in $\Gamma/\Gamma_{i + 1}$. Questa è l'affermazione per $i$. Quindi $\Gamma_1 \supseteq \Gamma_2 \supseteq \dots \supseteq \Gamma_{c + 1} = \{e\}$ è una serie centrale e $\Gamma$ è nilpotente (@def:solv-nilpotent).
:::

::: solution exr:gexp-radius
*La stima.* La ricorsione @eq:gexp-recursion fornisce $Z_n(1)$ per $n \le 60$. Il più piccolo dei numeri $|Z_n(1)|^{-1/n}$ è $3.316$ per $10 \le n \le 20$, $3.488$ per $20 \le n \le 40$ e $3.573$ per $40 \le n \le 60$. Crescono lentamente, quindi il raggio di convergenza è un po' più grande di $3.57$.

*Il valore esatto.* Per l'@eq:gexp-quaternion il prodotto ha angolo $2\arccos c$ con $c = \cos^2\frac{\theta}{2} = \frac{1}{2} (1 + \cos\theta)$. Gli ultimi tre termini sono $\frac{1}{2} \sin\theta$, $\frac{1}{2} \sin\theta$ e $\frac{1}{2} (1 - \cos\theta)$, e la lunghezza di questo vettore è $\sqrt{1 - c^2}$. Quindi il vettore di rotazione è
$$ h(c) \, \big( \tfrac{1}{2} \sin\theta, \; \tfrac{1}{2} \sin\theta, \; \tfrac{1}{2} (1 - \cos\theta) \big) , \qquad h(c) = \frac{2\arccos c}{\sqrt{1 - c^2}} . $$
Con $c = \cos w$ si ha $h = 2w/\sin w$, una funzione pari di $w$ analitica per $|\operatorname{Re} w| < \pi$. Quindi $h$ è una funzione analitica di $c$ su $\mathbb{C}$ private del semioro $(-\infty, -1]$, e $|h| \to \infty$ per $c \to -1$.

Il numero $c$ appartiene al raggio esattamente quando $\cos\theta \le -3$. Per $\theta$ complesso questo significa $\theta = (2k + 1)\pi \pm i\tau$ con $\cosh\tau \ge 3$. I punti più vicini a $0$ di questo tipo sono $\pm\pi \pm i \operatorname{arcosh} 3$. Quindi il vettore di rotazione è analitico nel disco attorno a $0$ fino al raggio
$$ \rho = \sqrt{\pi^2 + (\operatorname{arcosh} 3)^2} = 3.6023 , $$
e la sua serie di potenze vi converge. Per $\theta$ piccolo è la serie $\sum Z_n(\theta)$. In $\theta = \pi + i \operatorname{arcosh} 3$ si ha $c = -1$ e $\frac{1}{2} (1 - \cos\theta) = 2$, quindi la terza coordinata non è limitata intorno a questo punto. Quindi il raggio è proprio $\rho$, cioè $206.4^\circ$. Questo è molto più della limitazione $\frac{1}{2} \ln 2$ del @thm:gexp-dynkin, che è $19.9^\circ$.

*Le rotazioni di $0.3$ e $0.4$.* Sostituisci gli angoli con $0.3s$ e $0.4s$. Allora $c(s) = \cos(0.15s) \cos(0.2s)$, e per $|s| \le 1$ si ha $|c(s) - 1| \le \cosh 0.15 \cosh 0.2 - 1 < 0.04$. Questo vale anche con $0.05$ su un disco leggermente più grande. Quindi $c(s)$ resta lontano dal raggio, il vettore di rotazione è analitico lì e la serie converge in $s = 1$.
:::

::: solution exr:gexp-lean
Per matrici che commutano vale il teorema del binomio, quindi
$$ \sum_{m \ge 0} \frac{(A + B)^m}{m!} = \sum_{m \ge 0} \sum_{k = 0}^{m} \frac{A^k}{k!} \frac{B^{m - k}}{(m - k)!} = e^A e^B . $$
La serie doppia converge assolutamente, quindi l'ordine dei suoi termini è libero. In Mathlib questo è un solo teorema.

```lean
import Mathlib.Analysis.Normed.Algebra.MatrixExponential

open Matrix NormedSpace

theorem exp_add_of_commuting {n : Type*} [Fintype n] [DecidableEq n]
    (A B : Matrix n n ℂ) (h : A * B = B * A) :
    exp (A + B) = exp A * exp B :=
  Matrix.exp_add_of_commute A B h
```
```

L'ipotesi `h` è un termine di tipo `Commute A B`. Il file è stato verificato con Mathlib.
:::
