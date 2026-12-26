---
title: Il teorema delle contrazioni in $\mathbb{R}^n$
source: content/N2-multivariable-calculus/08-inverse-implicit/02-inv-contraction.md
source_hash: "3387fe21"
translator: agent
reviewed_by: ""
---

Per invertire un'applicazione vicino a un punto, dobbiamo risolvere l'equazione $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ rispetto a $\mathbf{x}$ quando $\mathbf{y}$ è vicino a $\mathbf{f}(\mathbf{a})$. In generale non esiste una formula per la soluzione. Scriviamo l'equazione come problema di punto fisso $\mathbf{x} = \mathbf{g}(\mathbf{x})$ e usiamo il teorema delle contrazioni di N1 (@thm:contraction-fixed-point). In N1 il teorema vale su un intervallo chiuso. Qui lo dimostriamo su un insieme chiuso di $\mathbb{R}^n$. La dimostrazione è la stessa, con la norma al posto del valore assoluto.

## Il teorema

Sia $E \subseteq \mathbb{R}^n$. Un'applicazione $\mathbf{g} \colon E \to \mathbb{R}^n$ è una contrazione quando esiste un numero $L$ con $0 \le L < 1$ tale che
$$ \lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert \quad \text{per ogni } \mathbf{x}, \mathbf{y} \in E . $$ {#eq:inv-contraction}
Questa è la @def:contraction con la norma di $\mathbb{R}^n$. Il numero $L$ è una costante di contrazione di $\mathbf{g}$. Una contrazione è continua: se $\mathbf{x}_k \to \mathbf{x}$, allora $\lVert \mathbf{g}(\mathbf{x}_k) - \mathbf{g}(\mathbf{x}) \rVert \le L \lVert \mathbf{x}_k - \mathbf{x} \rVert \to 0$.

::: theorem thm:contraction-rn (Teorema delle contrazioni in $\mathbb{R}^n$)
Sia $E$ un insieme chiuso di $\mathbb{R}^n$ non vuoto, e sia $\mathbf{g} \colon E \to E$ una contrazione con costante $L < 1$. Allora:

1. l'applicazione $\mathbf{g}$ ha esattamente un punto fisso $\mathbf{p}$ in $E$;
2. per ogni $\mathbf{x}_0$ in $E$, la successione $\mathbf{x}_{k+1} = \mathbf{g}(\mathbf{x}_k)$ converge a $\mathbf{p}$;
3. l'errore soddisfa
$$ \lVert \mathbf{x}_k - \mathbf{p} \rVert \le \frac{L^k}{1 - L} \, \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert \quad \text{per ogni } k \ge 0 . $$ {#eq:inv-contraction-error}
:::

::: proof
L'applicazione $\mathbf{g}$ manda $E$ in $E$, quindi tutti i punti $\mathbf{x}_k$ appartengono a $E$. Per l'@eq:inv-contraction, $\lVert \mathbf{x}_{j+1} - \mathbf{x}_j \rVert \le L \lVert \mathbf{x}_j - \mathbf{x}_{j-1} \rVert$, e per induzione $\lVert \mathbf{x}_{j+1} - \mathbf{x}_j \rVert \le L^j d$ con $d = \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert$. Per $m > k$ la disuguaglianza triangolare dà
$$ \lVert \mathbf{x}_m - \mathbf{x}_k \rVert \le \sum_{j=k}^{m-1} \lVert \mathbf{x}_{j+1} - \mathbf{x}_j \rVert \le d \, (L^k + L^{k+1} + \dots + L^{m-1}) \le \frac{L^k}{1 - L} \, d . $$
Il secondo membro tende a $0$ al crescere di $k$, quindi $(\mathbf{x}_k)$ è una successione di Cauchy. Per la @prop:top-cauchy-complete essa converge a un punto $\mathbf{p}$ di $\mathbb{R}^n$, e poiché $E$ è chiuso, $\mathbf{p}$ appartiene a $E$ (@prop:top-closed-sequences). L'applicazione $\mathbf{g}$ è continua, quindi
$$ \mathbf{g}(\mathbf{p}) = \lim_{k \to \infty} \mathbf{g}(\mathbf{x}_k) = \lim_{k \to \infty} \mathbf{x}_{k+1} = \mathbf{p} . $$
Quindi $\mathbf{p}$ è un punto fisso. Se $\mathbf{q}$ in $E$ è un altro punto fisso, allora $\lVert \mathbf{p} - \mathbf{q} \rVert = \lVert \mathbf{g}(\mathbf{p}) - \mathbf{g}(\mathbf{q}) \rVert \le L \lVert \mathbf{p} - \mathbf{q} \rVert$. Poiché $L < 1$, ciò impone $\lVert \mathbf{p} - \mathbf{q} \rVert = 0$. Ciò dimostra i punti 1 e 2. Per il punto 3, facciamo tendere $m$ a $\infty$ nella stima per $\lVert \mathbf{x}_m - \mathbf{x}_k \rVert$. La norma è continua, quindi $\lVert \mathbf{p} - \mathbf{x}_k \rVert \le L^k d/(1 - L)$.
:::

::: lean thm:contraction-rn
:::

La stima dell'@eq:inv-contraction-error usa solo il primo passo e la costante $L$. Quindi sappiamo prima di calcolare quanti passi servono per una data precisione. Entrambe le condizioni del teorema sono importanti. L'insieme $E$ deve essere chiuso: l'applicazione $\mathbf{x} \mapsto \mathbf{x}/2$ è una contrazione dell'insieme $\{\mathbf{x} : 0 < \lVert \mathbf{x} \rVert \le 1\}$ in se stesso, ma lì non ha punti fissi, poiché manca il limite $\mathbf{0}$ delle sue iterate. Inoltre $\mathbf{g}$ deve mandare $E$ in $E$, altrimenti le iterate possono uscire dall'insieme dove vale la stima.

## Una stima sulla derivata

Come si trova una costante di contrazione? In N1 una stima $|g'| \le L$ su un intervallo ne forniva una (@prop:num-derivative-contraction). In $\mathbb{R}^n$ la norma operatore della matrice jacobiana prende il posto di $|g'|$, e la disuguaglianza del valor medio del Capitolo 5 (@thm:mean-value-inequality) prende il posto del teorema di Lagrange. Essa richiede un insieme convesso, e una palla chiusa è convessa.

::: proposition prop:inv-derivative-contraction (Una stima sulla derivata fornisce una contrazione)
Sia $U \subseteq \mathbb{R}^n$ aperto, sia $\mathbf{g} \colon U \to \mathbb{R}^n$ differenziabile, e sia la palla chiusa $\bar B = \bar B(\mathbf{c}, r)$ contenuta in $U$. Supponiamo che esista un numero $L < 1$ tale che
$$ \lVert D\mathbf{g}(\mathbf{x}) \rVert \le L \quad \text{per ogni } \mathbf{x} \in \bar B, \qquad \text{e} \qquad \lVert \mathbf{g}(\mathbf{c}) - \mathbf{c} \rVert \le (1 - L) \, r . $$
Allora $\mathbf{g}$ manda $\bar B$ in $\bar B$ ed è una contrazione di $\bar B$ con costante $L$. Quindi $\mathbf{g}$ ha esattamente un punto fisso in $\bar B$.
:::

::: proof
Per $\mathbf{x}, \mathbf{y}$ in $\bar B$, il segmento $[\mathbf{x}, \mathbf{y}]$ sta in $\bar B$, poiché una palla è convessa. La disuguaglianza del valor medio dà $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$. Per $\mathbf{x}$ in $\bar B$,
$$ \lVert \mathbf{g}(\mathbf{x}) - \mathbf{c} \rVert \le \lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{c}) \rVert + \lVert \mathbf{g}(\mathbf{c}) - \mathbf{c} \rVert \le L r + (1 - L) r = r . $$
Quindi $\mathbf{g}(\mathbf{x})$ appartiene a $\bar B$. Una palla chiusa è un insieme chiuso, e il @thm:contraction-rn fornisce il punto fisso.
:::

::: lean prop:inv-derivative-contraction
:::

La seconda condizione dice che il centro non si sposta troppo. Se $\mathbf{g}$ sposta il centro di più di $(1 - L)r$, la palla potrebbe essere troppo piccola per contenere il punto fisso.

::: example ex:inv-contraction-system (Un sistema risolto per iterazione)
Risolviamo il sistema
$$ x = \tfrac12 \sin(x + y), \qquad y = \tfrac12 \cos(x - y) . $$
Il sistema dice $\mathbf{x} = \mathbf{g}(\mathbf{x})$ con $\mathbf{g}(x, y) = \big(\tfrac12 \sin(x + y), \ \tfrac12 \cos(x - y)\big)$. La matrice jacobiana è
$$ D\mathbf{g}(x, y) = \frac12 \begin{bmatrix} c & c \\ s & -s \end{bmatrix}, \qquad c = \cos(x + y), \quad s = \sin(x - y) . $$
Per un vettore $\mathbf{h} = (h_1, h_2)$,
$$ \lVert D\mathbf{g}(x, y)\mathbf{h} \rVert^2 = \tfrac14 \big( c^2 (h_1 + h_2)^2 + s^2 (h_1 - h_2)^2 \big) \le \tfrac14 \big( (h_1 + h_2)^2 + (h_1 - h_2)^2 \big) = \tfrac12 \lVert \mathbf{h} \rVert^2 . $$
Quindi $\lVert D\mathbf{g}(x, y) \rVert \le 1/\sqrt{2}$ in ogni punto. La stima della @prop:operator-norm-bound tramite la radice quadrata della somma dei quadrati degli elementi dà solo $\big(\tfrac14(2c^2 + 2s^2)\big)^{1/2} \le 1/\sqrt2 \cdot \sqrt2 = 1$, che non è minore di $1$. Qui serve la norma operatore stessa.

Il piano $\mathbb{R}^2$ è chiuso e convesso, quindi la disuguaglianza del valor medio dice che $\mathbf{g}$ è una contrazione di $\mathbb{R}^2$ con $L = 1/\sqrt2 \approx 0.7071$. Per il @thm:contraction-rn il sistema ha esattamente una soluzione $\mathbf{p}$. Partendo da $\mathbf{x}_0 = (0, 0)$, le iterate sono

| $k$ | $x_k$ | $y_k$ |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0.5 |
| 2 | 0.23971 | 0.43879 |
| 3 | 0.31381 | 0.49012 |
| 4 | 0.36005 | 0.49225 |
| 5 | 0.37640 | 0.49564 |

e convergono a $\mathbf{p} \approx (0.386451, 0.496951)$. Qui $\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = 0.5$, quindi l'@eq:inv-contraction-error dà $\lVert \mathbf{x}_k - \mathbf{p} \rVert \le 1.7071 \cdot 0.7071^k$. Per un errore inferiore a $10^{-6}$ questa stima richiede $k \ge 42$. L'errore effettivo è inferiore a $10^{-6}$ a partire da $k = 15$: la stima è sicura, ma non è stretta. La @fig:inv-contraction-balls mostra le palle della stima. Ognuna di esse contiene tutte le iterate successive e il punto fisso.
:::

::: figure fig:inv-contraction-balls {fig=n2-contraction-balls width=0.6}
Le iterate della contrazione $\mathbf{g}(x, y) = \big(\tfrac12\sin(x + y), \tfrac12\cos(x - y)\big)$ partendo da $\mathbf{x}_0 = (0, 0)$, e attorno a $\mathbf{x}_k$ per $k = 0, \dots, 4$ la palla chiusa di raggio $L^k \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert/(1 - L)$, con $L = 1/\sqrt2$. Le palle sono una dentro l'altra e si restringono attorno al punto fisso $\mathbf{p}$.
:::

::: check chk:inv-contraction
1. Sia $\mathbf{g}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ con $A = \begin{bmatrix} 0.3 & 0.4 \\ 0 & 0.3 \end{bmatrix}$ e $\mathbf{b} = (1, 1)$. Dimostra che $\lVert A \rVert < 1$ e trova il punto fisso di $\mathbf{g}$.
2. Una contrazione di $\mathbb{R}^n$ ha $L = 0.5$, e il suo primo passo ha lunghezza $\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = 2$. Quanti passi richiede l'@eq:inv-contraction-error per un errore inferiore a $10^{-3}$?
:::
