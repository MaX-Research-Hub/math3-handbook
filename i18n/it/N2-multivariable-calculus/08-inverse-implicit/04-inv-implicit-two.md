---
title: Funzioni implicite di una variabile
source: content/N2-multivariable-calculus/08-inverse-implicit/04-inv-implicit-two.md
source_hash: "4f6bffb3"
translator: agent
reviewed_by: ""
---

Un'equazione $F(x, y) = 0$ descrive una curva nel piano. Quando questa curva, in un intorno di uno dei suoi punti, è il grafico di una funzione $y = \varphi(x)$? Per alcune equazioni possiamo risolvere rispetto a $y$. Per la maggior parte delle equazioni, come $x^2 y + y^3 = 2$ o $y^5 + y = x$, non esiste una formula comoda, eppure ogni $x$ determina esattamente un $y$. In questa sezione dimostriamo il teorema in due variabili con una figura e il teorema dei valori intermedi. La sezione successiva dimostra il teorema generale a partire dal teorema della funzione inversa.

## Il teorema

La circonferenza $F(x, y) = x^2 + y^2 - 1 = 0$ mostra che cosa aspettarsi. Intorno al punto $(0.6, 0.8)$, la circonferenza è il grafico di $\varphi(x) = \sqrt{1 - x^2}$. Intorno a $(1, 0)$, non è il grafico di una funzione di $x$: ogni intorno di $(1, 0)$ contiene due punti della circonferenza sopra un dato $x < 1$, e nessuno sopra $x > 1$. In $(1, 0)$ la retta tangente è verticale e la derivata parziale $F_y = 2y$ è nulla. La @fig:inv-implicit-curve mostra le due situazioni.

::: theorem thm:implicit-function-two-variables (Teorema delle funzioni implicite in due variabili)
Sia $U \subseteq \mathbb{R}^2$ un insieme aperto, sia $F \colon U \to \mathbb{R}$ di classe $C^1$ e sia $(a, b)$ un punto di $U$ tale che
$$ F(a, b) = 0 \qquad \text{e} \qquad F_y(a, b) \ne 0 . $$
Allora esistono intervalli aperti $I$ con $a \in I$ e $J$ con $b \in J$, con $I \times J \subseteq U$, e una funzione $\varphi \colon I \to J$ di classe $C^1$, tali che per ogni $(x, y)$ in $I \times J$:
$$ F(x, y) = 0 \iff y = \varphi(x) . $$
La derivata di $\varphi$ è
$$ \varphi'(x) = -\frac{F_x\big(x, \varphi(x)\big)}{F_y\big(x, \varphi(x)\big)} \quad \text{per ogni } x \in I . $$ {#eq:inv-implicit-derivative}
:::

::: lean thm:implicit-function-two-variables
:::

::: figure fig:inv-implicit-curve {fig=n2-implicit-curve width=0.95}
(a) La circonferenza unitaria. In un piccolo intorno di $(0.6, 0.8)$ o di $(0.6, -0.8)$, la circonferenza è il grafico di una funzione di $x$. In ogni intorno di $(1, 0)$ non lo è, poiché l'arco torna indietro. (b) La dimostrazione del @thm:implicit-function-two-variables. Sulla scatola, $F_y > 0$, quindi $F$ cresce lungo ogni segmento verticale. È negativa sul lato inferiore e positiva su quello superiore, quindi si annulla in esattamente un punto di ogni segmento verticale.
:::

::: proof
Sostituendo $F$ con $-F$ se necessario, possiamo supporre che $F_y(a, b) > 0$.

*La scatola.* Poiché $F_y$ è continua e $U$ è aperto, esistono $\delta > 0$ e $K > 0$ tali che la scatola chiusa $Q = [a - \delta, a + \delta] \times [b - K, b + K]$ è contenuta in $U$ e $F_y > 0$ su $Q$. Su ogni segmento verticale di $Q$, la funzione $y \mapsto F(x, y)$ ha derivata positiva, quindi è strettamente crescente. In particolare $F(a, b - K) < 0 < F(a, b + K)$, poiché $F(a, b) = 0$. Le funzioni $x \mapsto F(x, b - K)$ e $x \mapsto F(x, b + K)$ sono continue, quindi esiste un $D$ con $0 < D \le \delta$ tale che
$$ F(x, b - K) < 0 < F(x, b + K) \quad \text{per } |x - a| < D . $$
Poniamo $I = (a - D, a + D)$ e $J = (b - K, b + K)$.

*La funzione.* Sia $x \in I$. La funzione $y \mapsto F(x, y)$ è continua su $[b - K, b + K]$, negativa in basso e positiva in alto. Per il teorema dei valori intermedi (@thm:intermediate-value) essa si annulla in un punto di $J$ e, essendo strettamente crescente, si annulla in un solo punto. Chiamiamo tale zero $\varphi(x)$. Allora i punti di $I \times J$ con $F = 0$ sono esattamente i punti $(x, \varphi(x))$.

*Continuità.* Sia $x_0 \in I$ e sia $\varepsilon > 0$ abbastanza piccolo che $[\varphi(x_0) - \varepsilon, \varphi(x_0) + \varepsilon] \subseteq J$. Poiché $F(x_0, \cdot)$ è strettamente crescente con zero $\varphi(x_0)$,
$$ F\big(x_0, \varphi(x_0) - \varepsilon\big) < 0 < F\big(x_0, \varphi(x_0) + \varepsilon\big) . $$
Per la continuità di $F$ rispetto a $x$, le stesse due disuguaglianze valgono per ogni $x$ in $I$ vicino a $x_0$. Per questi $x$, lo zero $\varphi(x)$ di $F(x, \cdot)$ è compreso tra $\varphi(x_0) - \varepsilon$ e $\varphi(x_0) + \varepsilon$. Quindi $\varphi$ è continua in $x_0$.

*La derivata.* Siano $x$ e $x + h$ in $I$ con $h \ne 0$ e poniamo $k = \varphi(x + h) - \varphi(x)$. La scatola $I \times J$ è convessa, quindi il segmento da $(x, \varphi(x))$ a $(x + h, \varphi(x) + k)$ è contenuto in essa. Entrambi gli estremi sono zeri di $F$. Per il teorema di Lagrange in più variabili (@prop:chain-mvt-scalar) esiste un punto $\mathbf{c}$ sul segmento tale che
$$ 0 = F\big(x + h, \varphi(x) + k\big) - F\big(x, \varphi(x)\big) = F_x(\mathbf{c}) \, h + F_y(\mathbf{c}) \, k . $$
Quindi $k/h = -F_x(\mathbf{c})/F_y(\mathbf{c})$. Quando $h \to 0$, anche $k \to 0$ per la continuità di $\varphi$, quindi $\mathbf{c} \to (x, \varphi(x))$. Le derivate parziali sono continue e $F_y \ne 0$ sulla scatola, quindi $k/h$ tende al secondo membro dell'@eq:inv-implicit-derivative. Questo secondo membro è una funzione continua di $x$, quindi $\varphi$ è di classe $C^1$.
:::

La funzione $\varphi$ è la **funzione implicita** definita dall'equazione $F(x, y) = 0$ intorno a $(a, b)$. Il teorema non fornisce una formula per essa, ma fornisce la sua derivata in termini di $F$. La formula dell'@eq:inv-implicit-derivative si trova anche senza il teorema, purché si sappia che $\varphi$ è derivabile. Deriviamo l'identità $F(x, \varphi(x)) = 0$ mediante la regola della catena, come nell'@eq:chain-implicit:
$$ F_x\big(x, \varphi(x)\big) + F_y\big(x, \varphi(x)\big) \, \varphi'(x) = 0 . $$
Il teorema garantisce che $\varphi$ esiste ed è derivabile, quindi questo calcolo è valido.

I ruoli di $x$ e $y$ possono essere scambiati. Se $F_x(a, b) \ne 0$, lo stesso teorema con le variabili invertite afferma che in un intorno di $(a, b)$ la curva è il grafico di una funzione $x = \psi(y)$. Quindi in un intorno di un punto dove $\nabla F \ne \mathbf{0}$, l'insieme degli zeri è il grafico di una funzione di $x$ o di una funzione di $y$.

## Esempi

::: example ex:inv-circle (La circonferenza)
Per $F(x, y) = x^2 + y^2 - 1$ si ha $F_x = 2x$ e $F_y = 2y$. In $(0.6, 0.8)$, $F_y = 1.6 \ne 0$. Il teorema fornisce $\varphi$ con $\varphi(0.6) = 0.8$, che è $\sqrt{1 - x^2}$, e
$$ \varphi'(0.6) = -\frac{2 \cdot 0.6}{2 \cdot 0.8} = -0.75 . $$
La formula $\varphi'(x) = -x/\sqrt{1 - x^2}$ dà lo stesso valore. In $(1, 0)$, $F_y = 0$ e il teorema non si applica rispetto a $y$. Ma $F_x = 2 \ne 0$, quindi intorno a $(1, 0)$ la circonferenza è il grafico di una funzione di $y$, precisamente $x = \sqrt{1 - y^2}$. Solo nei punti dove entrambe le derivate parziali sono nulle il teorema non si applica in nessuna delle due direzioni, e la circonferenza non ha punti di questo tipo.
:::

::: example ex:inv-cubic-curve (Una curva senza formula)
Sia $F(x, y) = x^2 y + y^3 - 2$. Allora
$$ F_x = 2xy, \qquad F_y = x^2 + 3y^2 . $$
In $(1, 1)$ si ha $F = 0$ e $F_y = 4 \ne 0$. Quindi in un intorno di $(1, 1)$ la curva è il grafico di una funzione $\varphi$ di classe $C^1$ con $\varphi(1) = 1$, e
$$ \varphi'(1) = -\frac{F_x(1, 1)}{F_y(1, 1)} = -\frac{2}{4} = -\frac12 . $$
La retta tangente è $y = 1 - \tfrac12(x - 1)$, come nella @fig:inv-implicit-slope, e stima $\varphi(1.1) \approx 0.95$. L'equazione cubica $y^3 + 1.21 y = 2$ ha la radice $0.94824$. Qui $\varphi$ è definita su tutta la retta reale. Per ogni $x$, la funzione $y \mapsto y^3 + x^2 y$ è strettamente crescente e tende a $\pm\infty$, quindi assume il valore $2$ una sola volta. Per esempio $\varphi(0) = 2^{1/3}$.
:::

::: figure fig:inv-implicit-slope {fig=n2-implicit-slope width=0.6}
La curva $x^2 y + y^3 = 2$, grafico di una funzione implicita $\varphi$. In $(1, 1)$ il gradiente $(F_x, F_y) = (2, 4)$ è normale alla curva, e la retta tangente ha pendenza $-F_x/F_y = -\tfrac12$.
:::

Il gradiente $\nabla F(1, 1) = (2, 4)$ nella figura è ortogonale alla direzione tangente $(1, -\tfrac12)$. È il fatto del Capitolo 5 per cui il gradiente è ortogonale alla curva di livello (@prop:chain-gradient-level-set). La formula dell'@eq:inv-implicit-derivative dice lo stesso: la direzione tangente $(1, \varphi'(x))$ soddisfa $F_x \cdot 1 + F_y \cdot \varphi'(x) = 0$.

::: pitfall pit:inv-vertical-tangent
La condizione $F_y(a, b) \ne 0$ è sufficiente, ma non necessaria. Per $F(x, y) = y^3 - x$ in $(0, 0)$, si ha $F_y = 3y^2 = 0$, ma la curva è il grafico di $\varphi(x) = x^{1/3}$, una funzione continua e non derivabile in $0$. Per $F(x, y) = (y - x)^2$, vale ancora $F_y(0, 0) = 0$, ma l'insieme degli zeri è il grafico di $\varphi(x) = x$, che è derivabile. Quando $F_y(a, b) = 0$, il teorema non decide. Bisogna studiare l'equazione direttamente. Per $F(x, y) = x^2 - y^2$ nell'origine, l'insieme degli zeri è la coppia di rette $y = \pm x$ e non è un grafico rispetto a nessuno dei due assi vicino a $(0, 0)$.
:::

::: check chk:inv-implicit-two
1. Dimostra che l'equazione $y^5 + y = x$ definisce $y$ come funzione $\varphi$ di classe $C^1$ di $x$ su tutto $\mathbb{R}$, e calcola $\varphi'(2)$, dove $\varphi(2) = 1$.
2. L'equazione $e^{y} + xy = 1$ è soddisfatta in $(0, 0)$. Trova la pendenza della curva in quel punto.
:::
