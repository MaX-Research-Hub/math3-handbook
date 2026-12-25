---
title: Equilibri attrattivi
source: content/N4-ordinary-differential-equations/09-linearization/03-lzn-attracting.md
source_hash: "f0277ccd"
translator: agent
reviewed_by: ""
---

Per un sistema lineare $\mathbf{y}' = A\mathbf{y}$ tutte le soluzioni tendono a $\mathbf{0}$ esattamente quando ogni autovalore di $A$ ha parte reale negativa. La @prop:stability dimostra questo fatto per una matrice diagonalizzabile, e la dimostrazione che segue lo ricava in generale. Questa sezione dimostra che la stessa condizione su $A = D\mathbf{f}(\mathbf{p})$ rende un equilibrio di un sistema non lineare attrattivo per tutte le soluzioni che partono abbastanza vicino, con rapidità esponenziale. La dimostrazione misura la distanza da $\mathbf{p}$ in una norma per la quale il flusso lineare contrae in ogni istante.

## La norma euclidea può crescere

L'approccio ovvio è mostrare che $|\mathbf{y}(t)|^2$ decresce. Lungo una soluzione di $\mathbf{y}' = A\mathbf{y}$,
$$ \frac{d}{dt} |\mathbf{y}|^2 = 2 \, \mathbf{y} \cdot A \mathbf{y} , $$
e questa può non essere negativa, nemmeno quando tutti gli autovalori sono negativi. Per
$$ A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix} $$
con l'autovalore doppio $-1$, la forma quadratica $\mathbf{y} \cdot A\mathbf{y} = -y_1^2 + 4 y_1 y_2 - y_2^2$ è positiva vicino alla diagonale, per esempio vale $2$ in $(1, 1)$. La soluzione da $(0, 0.4)$ è $\big( 1.6 \, t e^{-t}, 0.4 \, e^{-t} \big)$. Tende a $\mathbf{0}$, ma in $t = 1$ la sua lunghezza è $0.607$, metà in più rispetto al valore iniziale. Il pannello sinistro della @fig:lzn-adapted-norm mostra come attraversa le circonferenze verso l'esterno. Il rimedio è un prodotto interno diverso, per il quale il campo vettoriale punta verso l'interno ovunque.

::: lemma lem:lzn-adapted (Un prodotto interno adattato)
Sia $A$ una matrice reale $n \times n$, sia $\alpha$ la massima parte reale degli autovalori di $A$ e sia $\varepsilon > 0$. Esiste un prodotto interno $(\cdot, \cdot)_*$ su $\mathbb{R}^n$, con norma $|\mathbf{y}|_* = (\mathbf{y}, \mathbf{y})_*^{1/2}$, tale che
$$ (A\mathbf{y}, \mathbf{y})_* \le (\alpha + \varepsilon) \, |\mathbf{y}|_*^2 \quad \text{for all } \mathbf{y} \in \mathbb{R}^n . $$ {#eq:lzn-adapted}
:::

::: proof
Il ragionamento è quello del @lem:man-norm-near-rho. Per il @thm:spec-schur, $A = U T U^*$ con $U$ matrice unitaria complessa e $T$ triangolare superiore, i cui elementi diagonali $t_{ii}$ sono gli autovalori di $A$. Per $0 < s \le 1$ sia $D = \operatorname{diag}(1, s, \dots, s^{n-1})$. Allora $B = D^{-1} T D = \Lambda + N$, dove $\Lambda = \operatorname{diag}(t_{11}, \dots, t_{nn})$ e $N$ ha gli elementi $s^{j-i} t_{ij}$ per $j > i$ e $0$ altrove. Poiché $s^{j-i} \le s$ per $j > i$, la disuguaglianza di Cauchy-Schwarz dà $|N\mathbf{u}| \le s \, \|T\|_F \, |\mathbf{u}|$ per $\mathbf{u} \in \mathbb{C}^n$, dove $\|T\|_F$ è la radice quadrata della somma dei $|t_{ij}|^2$. Scegliamo $s$ tale che $s \|T\|_F \le \varepsilon$.

Sia $S = U D$, quindi $A = S B S^{-1}$, e definiamo
$$ (\mathbf{y}, \mathbf{z})_* = \operatorname{Re} \big( (S^{-1}\mathbf{z})^* (S^{-1}\mathbf{y}) \big) \qquad (\mathbf{y}, \mathbf{z} \in \mathbb{R}^n) . $$
Questa è bilineare su $\mathbb{R}$ e simmetrica, e $(\mathbf{y}, \mathbf{y})_* = |S^{-1}\mathbf{y}|^2 > 0$ per $\mathbf{y} \ne \mathbf{0}$, quindi è un prodotto interno. Per $\mathbf{y} \in \mathbb{R}^n$ sia $\mathbf{u} = S^{-1}\mathbf{y}$. Allora $S^{-1} A \mathbf{y} = B\mathbf{u}$ e
$$ (A\mathbf{y}, \mathbf{y})_* = \operatorname{Re} (\mathbf{u}^* \Lambda \mathbf{u}) + \operatorname{Re} (\mathbf{u}^* N \mathbf{u}) \le \sum_i \operatorname{Re}(t_{ii}) \, |u_i|^2 + |\mathbf{u}| \, |N\mathbf{u}| \le (\alpha + \varepsilon) |\mathbf{u}|^2 . $$
Poiché $|\mathbf{u}|^2 = |\mathbf{y}|_*^2$, questo è l'@eq:lzn-adapted.
:::

Per la matrice qui sopra, $A$ è già triangolare superiore, e $D = \operatorname{diag}(1, \frac14)$ dà $D^{-1} A D = \begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix}$. La norma adattata è $|\mathbf{y}|_*^2 = y_1^2 + 16 y_2^2$, e $(A\mathbf{y}, \mathbf{y})_* = -u_1^2 + u_1 u_2 - u_2^2 \le -\frac12 |\mathbf{u}|^2$ con $\mathbf{u} = (y_1, 4y_2)$. I suoi insiemi di livello sono le ellissi allungate a destra della @fig:lzn-adapted-norm, e ogni soluzione le attraversa verso l'interno.

::: figure fig:lzn-adapted-norm {fig=n4-lzn-adapted-norm width=1.0}
Il sistema $\mathbf{y}' = A\mathbf{y}$ con $A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix}$ e le soluzioni da $(0, \pm 0.4)$. A sinistra: circonferenze centrate in $\mathbf{0}$. Sugli archi in evidenza il campo punta verso l'esterno, e le soluzioni lasciano la circonferenza di raggio $0.45$ prima di rientrarvi. A destra: le ellissi $y_1^2 + 16 y_2^2 = c^2$ della norma adattata, che le soluzioni attraversano solo verso l'interno.
:::

## Il teorema

::: theorem thm:lzn-attracting (Equilibri attrattivi)
Sia $\mathbf{p}$ un equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ e supponiamo che ogni autovalore di $A = D\mathbf{f}(\mathbf{p})$ abbia parte reale negativa. Sia $\alpha < 0$ la massima di queste parti reali e sia $0 < \mu < -\alpha$. Allora esistono $\delta > 0$ e $C \ge 1$ tali che per ogni $\boldsymbol{\xi}$ con $|\boldsymbol{\xi} - \mathbf{p}| < \delta$ la soluzione $\varphi_t(\boldsymbol{\xi})$ esiste per ogni $t \ge 0$ e
$$ |\varphi_t(\boldsymbol{\xi}) - \mathbf{p}| \le C e^{-\mu t} |\boldsymbol{\xi} - \mathbf{p}| \qquad (t \ge 0) . $$ {#eq:lzn-exp-decay}
:::

::: proof
Sia $\varepsilon = \frac12(-\alpha - \mu) > 0$ e prendiamo il prodotto interno del @lem:lzn-adapted per questo $\varepsilon$, quindi $(A\mathbf{y}, \mathbf{y})_* \le (-\mu - \varepsilon) |\mathbf{y}|_*^2$. Tutte le norme su $\mathbb{R}^n$ sono equivalenti, quindi esistono $c_1, c_2 > 0$ con $c_1 |\mathbf{y}| \le |\mathbf{y}|_* \le c_2 |\mathbf{y}|$. Per l'@eq:lzn-remainder esiste $\rho > 0$ tale che l'insieme $K = \{ \mathbf{p} + \mathbf{y} : |\mathbf{y}|_* \le \rho \}$ sta in $W$ e $|\mathbf{r}(\mathbf{y})|_* \le \varepsilon |\mathbf{y}|_*$ per $|\mathbf{y}|_* \le \rho$. L'insieme $K$ è chiuso e limitato, quindi è compatto.

Sia $|\boldsymbol{\xi} - \mathbf{p}|_* < \rho$ e sia $\mathbf{y}(t) = \varphi_t(\boldsymbol{\xi}) - \mathbf{p}$ sull'intervallo massimale $[0, \omega_+)$. In ogni istante $t$ con $|\mathbf{y}(t)|_* \le \rho$ la disuguaglianza di Cauchy-Schwarz rispetto a $(\cdot, \cdot)_*$ dà
$$ \frac{d}{dt} |\mathbf{y}|_*^2 = 2 (A\mathbf{y}, \mathbf{y})_* + 2 (\mathbf{r}(\mathbf{y}), \mathbf{y})_* \le 2(-\mu - \varepsilon) |\mathbf{y}|_*^2 + 2 \varepsilon |\mathbf{y}|_*^2 = -2\mu |\mathbf{y}|_*^2 . $$
Quindi $e^{2\mu t} |\mathbf{y}(t)|_*^2$ non cresce su ogni intervallo $[0, t_1]$ su cui $|\mathbf{y}|_* \le \rho$, e lì $|\mathbf{y}(t)|_* \le e^{-\mu t} |\mathbf{y}(0)|_*$.

La soluzione non raggiunge mai il bordo di $K$. Se $t_1$ fosse il primo istante con $|\mathbf{y}(t_1)|_* = \rho$, la stima su $[0, t_1]$ darebbe $|\mathbf{y}(t_1)|_* \le |\mathbf{y}(0)|_* < \rho$. Quindi $\varphi_t(\boldsymbol{\xi}) \in K$ per ogni $t \in [0, \omega_+)$. Se $\omega_+$ fosse finito, i punti $(t, \varphi_t(\boldsymbol{\xi}))$ starebbero nell'insieme compatto $[0, \omega_+] \times K$, il che è escluso dal @thm:exu-blowup. Quindi $\omega_+ = \infty$, e $|\mathbf{y}(t)|_* \le e^{-\mu t} |\mathbf{y}(0)|_*$ per ogni $t \ge 0$. Per l'equivalenza delle norme, $|\mathbf{y}(t)| \le c_1^{-1} |\mathbf{y}(t)|_* \le (c_2/c_1) e^{-\mu t} |\mathbf{y}(0)|$. Quindi il teorema vale con $C = c_2 / c_1$ e $\delta = \rho / c_2$, poiché $|\boldsymbol{\xi} - \mathbf{p}| < \delta$ implica $|\boldsymbol{\xi} - \mathbf{p}|_* < \rho$.
:::

Il tasso è qualunque $\mu$ minore di $-\alpha$, il tasso del flusso lineare. In generale non può essere $-\alpha$: per $\mathbf{y}' = A\mathbf{y}$ con $A$ come sopra, le soluzioni si comportano come $t e^{-t}$ e non come $e^{-t}$. Se $A$ è diagonalizzabile su $\mathbb{C}$, allora $N = 0$ nella dimostrazione del lemma, e lì si può prendere $\varepsilon = 0$. Un'altra dimostrazione usa una forma quadratica $\mathbf{y}^\mathsf{T} P \mathbf{y}$ al posto di $|\mathbf{y}|_*^2$, con una matrice $P$ che soddisfa $A^\mathsf{T} P + P A = -I$. L'@exr:lzn-quadratic-form sviluppa questa idea, e il Capitolo 10 lo estende al metodo delle funzioni di Ljapunov.

Negli esempi, gli equilibri $(3, 0)$ e $(0, 2)$ delle specie in competizione attraggono i loro vicini con ogni tasso $\mu < 1$, e l'equilibrio inferiore $(0, 0)$ del pendolo con $c = \frac12$ attrae con ogni tasso $\mu < \frac14$. L'equilibrio $(0, 0)$ delle specie in competizione ha gli autovalori $3$ e $2$, e invertendo il tempo si ottiene l'enunciato opposto.

::: proposition prop:lzn-repelling (Equilibri repulsivi)
Sia $\mathbf{p}$ un equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ e supponiamo che ogni autovalore di $A = D\mathbf{f}(\mathbf{p})$ abbia parte reale positiva. Sia $\mu > 0$ minore di tutte queste parti reali. Allora esistono $\delta > 0$ e $C \ge 1$ tali che per $|\boldsymbol{\xi} - \mathbf{p}| < \delta$ la soluzione $\varphi_t(\boldsymbol{\xi})$ esiste per ogni $t \le 0$, con $|\varphi_t(\boldsymbol{\xi}) - \mathbf{p}| \le C e^{\mu t} |\boldsymbol{\xi} - \mathbf{p}|$ per $t \le 0$. Ogni soluzione con $\boldsymbol{\xi} \ne \mathbf{p}$ lascia la palla di raggio $\delta$ centrata in $\mathbf{p}$ in un certo istante $t > 0$.
:::

::: proof
Se $\mathbf{x}(t)$ risolve $\mathbf{x}' = \mathbf{f}(\mathbf{x})$, allora $\mathbf{x}(-t)$ risolve $\mathbf{x}' = -\mathbf{f}(\mathbf{x})$. Quindi il flusso di $-\mathbf{f}$ è $\psi_t = \varphi_{-t}$. Il punto $\mathbf{p}$ è un equilibrio di $-\mathbf{f}$ con matrice jacobiana $-A$, i cui autovalori sono i numeri $-\lambda$, con parti reali minori di $-\mu$. Il @thm:lzn-attracting per $-\mathbf{f}$ dà il primo enunciato. Per il secondo, supponiamo che $|\varphi_t(\boldsymbol{\xi}) - \mathbf{p}| < \delta$ per ogni $t \ge 0$ nell'intervallo di esistenza. Allora questo intervallo contiene $[0, \infty)$ per il @thm:exu-blowup. Per ogni $t \ge 0$ il punto $\boldsymbol{\eta} = \varphi_t(\boldsymbol{\xi})$ appartiene alla palla, e $\boldsymbol{\xi} = \varphi_{-t}(\boldsymbol{\eta})$. Il primo enunciato dà $|\boldsymbol{\xi} - \mathbf{p}| \le C e^{-\mu t} |\boldsymbol{\eta} - \mathbf{p}| \le C \delta e^{-\mu t}$. Per $t \to \infty$ questo impone $\boldsymbol{\xi} = \mathbf{p}$.
:::

Se un autovalore ha parte reale positiva e un altro parte reale negativa, come in un punto di sella, nessuno dei due risultati si applica. Alcune soluzioni vicino a $\mathbf{p}$ vi tendono e altre se ne allontanano. La @sec:lzn-hartman-grobman e la @sec:lzn-stable-manifold descrivono le une e le altre. L'@exr:lzn-unstable-not-stable mostra che un solo autovalore con parte reale positiva basta a far allontanare alcune soluzioni.

::: check chk:lzn-attracting
1. Il @thm:lzn-attracting si applica all'origine di $x' = -x + y^2$, $y' = -2y + x^2$? Con quali tassi?
2. Per $A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix}$, trova il valore massimo di $|e^{tA} (0, 1)|$ per $t \ge 0$.
3. Perché il @thm:lzn-attracting non dice nulla sull'equilibrio $(1, 1)$ del sistema predatore-preda dell'@ex:lzn-predator-prey?
:::
