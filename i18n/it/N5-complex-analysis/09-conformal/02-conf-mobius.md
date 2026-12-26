---
title: Le trasformazioni di Möbius
source: content/N5-complex-analysis/09-conformal/02-conf-mobius.md
source_hash: "8ccb1608"
translator: agent
reviewed_by: ""
---

Le applicazioni di questa sezione sono quozienti di due polinomi di primo grado. Sono definite su tutto il [[extended-complex-plane|piano complesso esteso]] $\hat{\mathbb{C}} = \mathbb{C} \cup \{\infty\}$, e ciascuna di esse è una biiezione di $\hat{\mathbb{C}}$ su se stessa.

::: definition def:conf-mobius (Trasformazione di Möbius)
Siano $a, b, c, d \in \mathbb{C}$ con $ad - bc \ne 0$. La **trasformazione di Möbius** con questi coefficienti è l'applicazione $T \colon \hat{\mathbb{C}} \to \hat{\mathbb{C}}$ data da
$$ T(z) = \frac{az + b}{cz + d} . $$ {#eq:conf-mobius}
Se $c \ne 0$, poniamo $T(-d/c) = \infty$ e $T(\infty) = \frac{a}{c}$. Se $c = 0$, poniamo $T(\infty) = \infty$. Scriviamo $T_M$ per l'applicazione con matrice $M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$.
:::

::: lean def:conf-mobius
:::

La condizione $ad - bc \ne 0$ afferma che il [[determinant|determinante]] di $M$ non è $0$. Esclude le applicazioni costanti: se $ad = bc$, il numeratore e il denominatore sono proporzionali. I valori in $\infty$ e in $-d/c$ sono i limiti di $T(z)$, quindi $T$ è continua su $\hat{\mathbb{C}}$ munito della distanza cordale del Capitolo 1. Dove $cz + d \ne 0$,
$$ T'(z) = \frac{a (cz + d) - c (az + b)}{(cz + d)^2} = \frac{ad - bc}{(cz + d)^2} \ne 0 , $$ {#eq:conf-mobius-derivative}
quindi $T$ è conforme su $\mathbb{C}$ privato del polo.

## Matrici

Un punto $z \in \mathbb{C}$ corrisponde al vettore $\binom{z}{1}$ di $\mathbb{C}^2$ e a tutti i suoi multipli non nulli, e $\infty$ corrisponde ai multipli di $\binom{1}{0}$. Ogni vettore non nullo $\binom{z_1}{z_2}$ rappresenta allora un punto di $\hat{\mathbb{C}}$, il quoziente $\frac{z_1}{z_2}$, con $\frac{z_1}{0} = \infty$. In questo linguaggio una trasformazione di Möbius è un prodotto di matrici: poiché
$$ M \binom{z}{1} = \binom{az + b}{cz + d} , $$
il vettore $M \binom{z}{1}$ rappresenta $T_M(z)$, e $M \binom{1}{0} = \binom{a}{c}$ rappresenta $T_M(\infty)$.

::: theorem thm:conf-mobius-group (Trasformazioni di Möbius e matrici)
Siano $M$ e $N$ matrici complesse invertibili $2 \times 2$.

1. $T_M \circ T_N = T_{MN}$, e $T_I$ è l'identità.
2. $T_M$ è una biiezione di $\hat{\mathbb{C}}$, con inversa $T_{M^{-1}}$. L'inversa di $\frac{az + b}{cz + d}$ è $\frac{dw - b}{-cw + a}$.
3. $T_M = T_N$ esattamente quando $N = \lambda M$ per un numero $\lambda \ne 0$.

Quindi le trasformazioni di Möbius sono chiuse rispetto alla composizione e all'inversione. Ciascuna ha una matrice con determinante $1$, e tale matrice è unica a meno del segno.
:::

::: proof
1. Se il vettore $v$ rappresenta $z$, allora $N v$ rappresenta $T_N(z)$, e $M(Nv) = (MN) v$ rappresenta $T_M(T_N(z))$.
2. Per il punto 1, $T_M \circ T_{M^{-1}} = T_{M^{-1}} \circ T_M = T_I$. La matrice $\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$ è un multiplo di $M^{-1}$, quindi per il punto 3 definisce la stessa applicazione.
3. Se $N = \lambda M$, i vettori $Nv$ e $Mv$ sono proporzionali. Viceversa, supponi che $T_M = T_N$. Allora $P = M^{-1} N$ soddisfa $T_P = T_I$. L'applicazione $T_P$ fissa $0$, $\infty$ e $1$, quindi $P \binom01$ è un multiplo di $\binom01$, $P \binom10$ è un multiplo di $\binom10$, e $P$ è diagonale, $P = \operatorname{diag}(\lambda, \mu)$. Allora $T_P(1) = \frac{\lambda}{\mu} = 1$, quindi $P = \lambda I$ e $N = \lambda M$. Se $\det M = 1$, allora $\lambda M$ ha determinante $1$ esattamente quando $\lambda^2 = 1$.
:::

::: lean thm:conf-mobius-group
:::

In termini algebrici, le trasformazioni di Möbius formano un gruppo rispetto alla composizione, e tale gruppo è il gruppo delle matrici invertibili modulo le matrici scalari non nulle. Il programma del capitolo memorizza una trasformazione di Möbius come una matrice complessa $2 \times 2$, compone le applicazioni tramite il [[matrix-product|prodotto di matrici]] e le inverte con la matrice del punto 2.

## Quattro tipi di fattori

Ogni trasformazione di Möbius è una composizione di applicazioni di quattro tipi semplici: le traslazioni $z \mapsto z + b$, le dilatazioni $z \mapsto r z$ con $r > 0$, le rotazioni $z \mapsto e^{i\theta} z$, e l'inversione $z \mapsto \frac{1}{z}$. Se $c = 0$, allora $T(z) = \frac{a}{d} z + \frac{b}{d}$ è una rotazione e una dilatazione seguite da una traslazione. Se $c \ne 0$, la divisione dà
$$ \frac{az + b}{cz + d} = \frac{a}{c} - \frac{ad - bc}{c^2} \cdot \frac{1}{z + d/c} , $$ {#eq:conf-mobius-factors}
quindi $T$ è la traslazione di $\frac{d}{c}$, poi l'inversione, poi la moltiplicazione per $-\frac{ad - bc}{c^2}$, poi la traslazione di $\frac{a}{c}$.

## Circonferenze e rette

Per *circonferenza in* $\hat{\mathbb{C}}$ intendiamo una circonferenza in $\mathbb{C}$ o una retta in $\mathbb{C}$ insieme al punto $\infty$. Per il @thm:hol-stereographic-circles queste sono le immagini delle circonferenze sulla [[riemann-sphere|sfera di Riemann]]. Ogni circonferenza in $\hat{\mathbb{C}}$ è l'insieme delle soluzioni $z \in \mathbb{C}$, insieme a $\infty$ quando $A = 0$, di un'equazione
$$ A z \bar z + \bar\beta z + \beta \bar z + D = 0 , \qquad A, D \in \mathbb{R}, \quad \beta \in \mathbb{C}, \quad |\beta|^2 > AD . $$ {#eq:conf-circle}
Per $A \ne 0$ questa è la circonferenza di centro $-\beta/A$ e raggio $\sqrt{|\beta|^2 - AD}/|A|$, e per $A = 0$ è una retta. Questa è l'@eq:hol-circle-equation in forma complessa.

::: theorem thm:conf-circles (Le circonferenze vanno in circonferenze) {lean="none: needs the circles of the extended plane and a split of a map into simple maps; the proof is long"}
Una trasformazione di Möbius manda ogni circonferenza in $\hat{\mathbb{C}}$ in una circonferenza in $\hat{\mathbb{C}}$.
:::

::: proof
Per l'@eq:conf-mobius-factors basta verificare i quattro tipi di fattori. Le traslazioni, le dilatazioni e le rotazioni trasformano circonferenze in circonferenze e rette in rette. Per l'inversione poni $z = \frac{1}{w}$ nell'@eq:conf-circle e moltiplica per $w \bar w$. Si ottiene
$$ D w \bar w + \beta w + \bar\beta \bar w + A = 0 , $$
un'equazione della stessa forma con $A$ e $D$ scambiati e $\beta$ sostituito da $\bar\beta$, e con la stessa condizione $|\beta|^2 > AD$. I punti $z = 0$ e $z = \infty$ vanno in $w = \infty$ e $w = 0$. Appartengono alla prima circonferenza quando $D = 0$ o $A = 0$, e le loro immagini appartengono alla seconda circonferenza per lo stesso motivo.
:::

Quindi una trasformazione di Möbius trasforma una circonferenza passante per il suo polo $-d/c$ in una retta, e ogni altra circonferenza in una circonferenza. La @fig:conf-mobius-grid mostra l'immagine di una griglia quadrata: ogni linea della griglia va in un arco di circonferenza passante per $T(\infty)$.

::: figure fig:conf-mobius-grid {fig=n5-conf-mobius-grid width=0.66 panels=2}
(a) La griglia delle rette $x = k/4$ e $y = k/4$, $-4 \le k \le 4$, nel quadrato $[-1, 1]^2$. (b) La sua immagine tramite $T(z) = \frac{z + 1}{z - 2}$. Ogni linea della griglia si estende a una retta per $\infty$, quindi la sua immagine è un arco di circonferenza passante per $T(\infty) = 1$. La retta $y = 0$ passa per il polo $2$, e la sua immagine è un segmento dell'asse reale. Le immagini delle rette orizzontali e delle rette verticali si incontrano ad angolo retto.
:::

::: check chk:conf-mobius
1. Trova la matrice della composizione di $z \mapsto \frac{z + 1}{z}$ con $z \mapsto 2z - 1$, in entrambi gli ordini.
2. Trova l'inversa di $T(z) = \frac{2z + i}{z - i}$.
3. Trova l'immagine della circonferenza $|z - 1| = 1$ tramite $z \mapsto \frac{1}{z}$.
:::
