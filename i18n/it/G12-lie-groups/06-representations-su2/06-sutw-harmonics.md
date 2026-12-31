---
title: Funzioni sulla sfera
source: content/G12-lie-groups/06-representations-su2/06-sutw-harmonics.md
source_hash: "b13ada2b"
translator: agent
reviewed_by: ""
---

$SO(3)$ agisce sulle funzioni su $\mathbb{R}^3$ e sulla sfera unitaria $S^2$ con $(gf)(v) = f(g^{-1}v)$. Cominciamo dai polinomi a coefficienti complessi. Sia $\mathcal{P}_l$ lo spazio dei polinomi omogenei di grado $l$ su $\mathbb{R}^3$, insieme a $0$. La sua dimensione è $\frac12(l + 1)(l + 2)$. Sia $L = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} + \frac{\partial^2}{\partial z^2}$ il [[laplacian|laplaciano]], e $|v|^2 = x^2 + y^2 + z^2$ per $v = (x, y, z)$. La regola della catena dà $L(gf) = g(Lf)$ per una rotazione $g$.

::: definition def:sutw-harmonic-polynomial (Polinomio armonico)
Un **polinomio armonico** di grado $l$ è un polinomio omogeneo $p \in \mathcal{P}_l$ con $Lp = 0$. Lo spazio di questi è $\mathcal{H}_l$.
:::

::: lean def:sutw-harmonic-polynomial
:::

Lo spazio $\mathcal{H}_l$ è invariante. Tutte le costanti e tutte le funzioni lineari sono armoniche. Una forma quadratica è armonica se la sua matrice ha traccia $0$, e una base di $\mathcal{H}_2$ è $xy$, $yz$, $xz$, $x^2 - y^2$, $2z^2 - x^2 - y^2$ (@fig:sutw-harmonics).

::: figure fig:sutw-harmonics {fig=g12-sutw-harmonics width=1.0}
Polinomi armonici sulla sfera, una riga per ogni grado $l = 0, 1, 2, 3$. Sono positivi nella parte ombreggiata. La riga $l$ è una base di $\mathcal{H}_l$. L'asse $z$ punta verso l'alto.
:::

## La decomposizione

::: theorem thm:sutw-harmonics (Polinomi armonici) {lean="none: this library has harmonic polynomials, but not this decomposition"}
1. $\mathcal{P}_l = \mathcal{H}_l \oplus |v|^2\mathcal{H}_{l-2} \oplus |v|^4\mathcal{H}_{l-4} \oplus \cdots$, dove l'ultimo termine è $|v|^l\mathcal{H}_0$ oppure $|v|^{l-1}\mathcal{H}_1$.
2. $\dim\mathcal{H}_l = 2l + 1$, e $\mathcal{H}_l$ è irriducibile rispetto a $SO(3)$ e isomorfo a $V_{2l}$.
3. La restrizione di $\mathcal{H}_l$ a $S^2$ è iniettiva. Per $k \ne l$ le restrizioni di $\mathcal{H}_k$ e $\mathcal{H}_l$ sono ortogonali in $L^2(S^2)$. La loro somma su tutti gli $l$ è densa, quindi ogni $f \in L^2(S^2)$ ha uno sviluppo unico $f = \sum_l f_l$ con $f_l \in \mathcal{H}_l$, che converge in $L^2$.
:::

::: proof
*Parte 1.* Per $p, q \in \mathcal{P}_l$ sia $\langle p, q \rangle = \bar p(\partial)q$: sostituisci $x, y, z$ in $\bar p$ con le derivate parziali e applica l'operatore a $q$. Monomi diversi danno $0$, e $\langle x^ay^bz^c, x^ay^bz^c \rangle = a!\,b!\,c!$. Quindi questo è un prodotto scalare. Il fattore $|v|^2$ diventa l'operatore $L$. Quindi $\langle |v|^2p, q \rangle = \langle p, Lq \rangle$ per $p \in \mathcal{P}_{l-2}$ e $q \in \mathcal{P}_l$. Quindi $\mathcal{H}_l$ è il complementare ortogonale di $|v|^2\mathcal{P}_{l-2}$, e $\mathcal{P}_l = \mathcal{H}_l \oplus |v|^2\mathcal{P}_{l-2}$. Ripeti questo per $\mathcal{P}_{l-2}$.

*Parte 2.* La moltiplicazione per $|v|^2$ è iniettiva. Quindi $\dim\mathcal{H}_l = \frac12(l + 1)(l + 2) - \frac12(l - 1)l = 2l + 1$. Il polinomio $(x - iy)^l$ è armonico, perché le sue derivate seconde in $x$ e in $y$ hanno somma $l(l - 1)(1 + i^2)(x - iy)^{l-2} = 0$. La rotazione di $\theta = 2t$ attorno all'asse $z$ manda $x - iy$ in $e^{i\theta}(x - iy)$ (@ex:sutw-small). Quindi una delle parti irriducibili $V_m$ di $\mathcal{H}_l$ ha peso $2l$. Allora $m \ge 2l$, e la dimensione di questa parte è almeno $2l + 1 = \dim\mathcal{H}_l$. Quindi $\mathcal{H}_l \cong V_{2l}$.

*Parte 3.* Se $p \in \mathcal{H}_l$ è $0$ su $S^2$, allora $p(v) = |v|^lp(v/|v|) = 0$ per ogni $v \ne 0$. La misura di superficie di $S^2$ è invariante per le rotazioni (@thm:cvar-polar), quindi il prodotto scalare di $L^2(S^2)$ è invariante. Per $k \ne l$ le restrizioni di $\mathcal{H}_k$ e $\mathcal{H}_l$ sono irriducibili con dimensioni diverse. Quindi sono ortogonali per il @lem:sutw-orthogonal.

Su $S^2$ si ha $|v|^2 = 1$. Per la parte 1 la restrizione di ogni polinomio è una somma di armonici. I polinomi a coefficienti complessi formano un'algebra di funzioni su $S^2$ che contiene $1$ e il coniugato di ogni elemento e separa i punti. Quindi è densa in $C(S^2)$ rispetto alla norma del supremo (@thm:sw-complex). Poiché $S^2$ ha area finita, questa norma moltiplicata per una costante limita la norma di $L^2$, e $C(S^2)$ è densa in $L^2(S^2)$ (@thm:rmk-cc-dense). Quindi la somma degli $\mathcal{H}_l$ è densa. Sia $f_l$ la proiezione ortogonale di $f$ su $\mathcal{H}_l$. Allora $f_0 + \dots + f_n$ è la migliore approssimazione di $f$ in $\mathcal{H}_0 \oplus \dots \oplus \mathcal{H}_n$, quindi converge a $f$.
:::

Lo spazio $L^2(S^2)$ è una rappresentazione nel senso della @def:sutw-representation. Per $f$ continua le funzioni $gf$ convergono uniformemente a $f$ per $g \to e$. Per $f \in L^2(S^2)$ scegli una funzione continua $f'$ con $\|f - f'\| < \varepsilon$. Le applicazioni sono unitarie, quindi $\|gf - f\| \le 2\varepsilon + \|gf' - f'\| < 3\varepsilon$ per $g$ vicino a $e$.

::: example ex:sutw-cubic (Forme cubiche)
Per il grado $3$ la parte 1 è $\mathcal{P}_3 = \mathcal{H}_3 \oplus |v|^2\mathcal{H}_1$, quindi $10 = 7 + 3$. Per trovare le parti di $p$, scrivi $p = h + |v|^2q$ con $q \in \mathcal{H}_1$. Poiché $L(|v|^2q) = 6q + 4q = 10q$, ottieni $q = \frac{1}{10}Lp$. Per $p = x^3$ questo dà $q = \frac35x$, e $x^3 = \big( x^3 - \frac35x|v|^2 \big) + \frac35x|v|^2$.
:::

::: example ex:sutw-sum (Somme parziali di $|z|$)
Sia $f = |z|$ su $S^2$. Compaiono solo valori pari di $l$, e $f_0 = \frac12$, $f_2 = \frac{5}{16}(3z^2 - 1)$, $f_4 = -\frac{3}{128}(35z^4 - 30z^2 + 3)$. La media di $|f|^2$ sulla sfera è $\frac13$. Le medie di $f_0^2$, $f_2^2$ e $f_4^2$ sono $\frac14$, $\frac{5}{64}$ e $\frac{1}{256}$. Quindi l'errore quadratico medio di $f_0 + f_2 + f_4$ è $\frac{1}{768}$, e la sua radice è circa $0.036$ (@fig:sutw-sum).
:::

::: figure fig:sutw-sum {fig=g12-sutw-sum width=1.0}
La funzione $|z|$ sulla sfera e le somme parziali fino ai gradi $0$, $2$ e $4$. Un tono più scuro indica un valore maggiore. In basso, le stesse funzioni dell'altezza $z$: la linea tratteggiata è $|z|$.
:::

## L'elemento di Casimir

Siano $X_1, X_2, X_3 \in \mathfrak{su}(2)$ gli elementi i cui esponenziali $\exp(\theta X_k)$ danno le rotazioni di angolo $\theta$ attorno agli assi $x$, $y$ e $z$. Per l'@eq:sutw-rotation
$$ X_1 = \tfrac{i}{2}(E + F) , \qquad X_2 = \tfrac12(F - E) , \qquad X_3 = \tfrac{i}{2}H . $$ {#eq:sutw-generators}
In una rappresentazione si forma $C = X_1^2 + X_2^2 + X_3^2$. Questo è l'[[casimir-element|elemento di Casimir]] della @def:ssla-casimir per la forma invariante $\beta(X, Y) = -2\operatorname{tr}(XY)$, perché $X_1, X_2, X_3$ sono ortonormali rispetto a $\beta$. Quindi $C$ commuta con l'algebra (@prop:ssla-casimir-commutes), e agisce su $V_m$ come un numero.

::: proposition prop:sutw-casimir (L'elemento di Casimir e la sfera) {lean="none: the statement uses the Casimir element and the Laplace operator of the sphere, which Mathlib does not have"}
1. $C$ agisce su $V_m$ come $-\frac14m(m + 2)$, quindi su $V_{2l}$ come $-l(l + 1)$.
2. Per ogni funzione liscia $f$ su $S^2$, $Cf = L_Sf$, dove $L_S$ è l'[[laplace-beltrami|operatore di Laplace-Beltrami]] di $S^2$ con la metrica di $\mathbb{R}^3$. In particolare $L_Sf = -l(l + 1)f$ per $f \in \mathcal{H}_l$.
:::

::: proof
*Parte 1.* Per l'@eq:sutw-generators $C = -\frac14\big( H^2 + 2EF + 2FE \big)$. Applica questo a $p_0$. Per l'@eq:sutw-ladder $Hp_0 = mp_0$, $Ep_0 = 0$ e $EFp_0 = mp_0$. Quindi il numero è $-\frac14(m^2 + 2m)$.

*Parte 2.* Sia $Y_k$ il campo vettoriale $Y_k(v) = \mathbf{e}_k \times v$ su $S^2$. Il suo flusso è la rotazione attorno all'asse $k$-esimo. Poiché $(\exp(\theta X_k)f)(v)$ è $f$ nel punto ruotato di $-\theta$, si ha $X_kf = -Y_kf$ e $Cf = \sum_k Y_k(Y_kf)$. Per un vettore tangente $u$ in $v \in S^2$,
$$ \sum_k \langle Y_k(v), u \rangle Y_k(v) = \sum_k \langle \mathbf{e}_k, v \times u \rangle \, \mathbf{e}_k \times v = (v \times u) \times v = u . $$
Si prende $u = \operatorname{grad} f$ e ottieni $\operatorname{grad} f = \sum_k (Y_kf)Y_k$. Il flusso di $Y_k$ conserva la forma d'area, quindi $\operatorname{div} Y_k = 0$ (@eq:stk-divergence). La regola del prodotto $\operatorname{div}(hY) = Yh + h\operatorname{div} Y$ segue dall'@eq:stk-divergence-chart. Quindi $L_Sf = \operatorname{div}\operatorname{grad} f = \sum_k Y_k(Y_kf) = Cf$.
:::

Un'altra forma invariante cambia il numero per un fattore. La forma traccia $\operatorname{tr}(XY)$ dà l'elemento $c = -2C$ dell'@eq:sltw-c, con valore $\frac12m(m + 2)$.

::: check chk:sutw-harmonics
1. Trova la dimensione dello spazio dei polinomi omogenei di grado $4$ su $\mathbb{R}^3$ e delle sue parti irriducibili.
2. Scrivi $x^2$ come polinomio armonico più un multiplo di $|v|^2$.
3. Esiste un polinomio armonico di grado $4$ che tutte le rotazioni attorno all'asse $z$ lasciano invariante? Quanti a meno di un fattore?
:::
