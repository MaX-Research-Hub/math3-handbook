---
title: Il teorema di Schwarz
source: content/N2-multivariable-calculus/06-higher-derivatives/02-hder-schwarz.md
source_hash: "453363d6"
translator: agent
reviewed_by: ""
---

Perché $f_{xy}$ e $f_{yx}$ dovrebbero coincidere? Entrambe misurano come cambia la pendenza in una direzione quando ci si muove nell'altra. Un'unica quantità le contiene entrambe. Fissiamo un punto $(a, b)$ e numeri piccoli $h, k \ne 0$, e poniamo
$$ S(h, k) = f(a + h, b + k) - f(a + h, b) - f(a, b + k) + f(a, b) . $$ {#eq:hder-double-difference}
Questa è la somma dei valori di $f$ nei quattro vertici di un rettangolo con segni $+$ e $-$ alternati, come nella @fig:hder-mixed-partials.

::: figure fig:hder-mixed-partials {fig=n2-mixed-partials width=0.55}
La differenza doppia $S(h, k)$. I valori di $f$ nei vertici $(a + h, b + k)$ e $(a, b)$ entrano con segno $+$, i valori negli altri due vertici con segno $-$. Raggruppando i vertici per colonne si ottiene una differenza in $x$ di differenze in $y$, e raggruppandoli per righe una differenza in $y$ di differenze in $x$.
:::

Raggruppiamo i quattro termini per colonne. Con $g(x) = f(x, b + k) - f(x, b)$ si ottiene $S(h, k) = g(a + h) - g(a)$, una differenza in $x$ di una differenza in $y$. Raggruppiamoli per righe. Con $q(y) = f(a + h, y) - f(a, y)$ si ottiene $S(h, k) = q(b + k) - q(b)$, una differenza in $y$ di una differenza in $x$. Divisa per $hk$, la prima forma tende a $f_{xy}$ e la seconda a $f_{yx}$, se i limiti si comportano bene. Il teorema dice quando ciò avviene.

::: theorem thm:schwarz (Teorema di Schwarz)
Sia $U \subseteq \mathbb{R}^2$ aperto, sia $f \colon U \to \mathbb{R}$ e sia $(a, b) \in U$. Supponiamo che $f_x$, $f_y$, $f_{xy}$ e $f_{yx}$ esistano su $U$ e che $f_{xy}$ e $f_{yx}$ siano continue in $(a, b)$. Allora
$$ f_{xy}(a, b) = f_{yx}(a, b) . $$
:::

::: proof
Scegliamo $r > 0$ tale che il quadrato $[a - r, a + r] \times [b - r, b + r]$ sia contenuto in $U$, e sia $0 < |h|, |k| < r$.

Prendiamo il primo raggruppamento, $S(h, k) = g(a + h) - g(a)$ con $g(x) = f(x, b + k) - f(x, b)$. La funzione $g$ è derivabile tra $a$ e $a + h$ con $g'(x) = f_x(x, b + k) - f_x(x, b)$. Per il teorema di Lagrange (@thm:mean-value) esiste un $\xi$ tra $a$ e $a + h$ tale che
$$ S(h, k) = h \, \big( f_x(\xi, b + k) - f_x(\xi, b) \big) . $$
La funzione $y \mapsto f_x(\xi, y)$ ha derivata $f_{xy}(\xi, y)$. Ancora per il teorema di Lagrange esiste un $\eta$ tra $b$ e $b + k$ tale che
$$ S(h, k) = hk \, f_{xy}(\xi, \eta) . $$
Il secondo raggruppamento fornisce nello stesso modo un punto $(\xi', \eta')$ del rettangolo con $S(h, k) = hk \, f_{yx}(\xi', \eta')$. Quindi
$$ f_{xy}(\xi, \eta) = f_{yx}(\xi', \eta') . $$
Ora facciamo tendere $h = k \to 0$. Entrambi i punti tendono a $(a, b)$, poiché appartengono al rettangolo di vertici $(a, b)$ e $(a + h, b + k)$. Per la continuità di $f_{xy}$ e $f_{yx}$ in $(a, b)$, il primo membro tende a $f_{xy}(a, b)$ e il secondo a $f_{yx}(a, b)$. Così i due limiti coincidono.
:::

::: lean thm:schwarz
:::

In $n$ variabili due delle coordinate hanno il ruolo di $x$ e $y$ e le altre restano fisse. Così il teorema dà $\partial_j \partial_i f(\mathbf{a}) = \partial_i \partial_j f(\mathbf{a})$ ogni volta che entrambe le derivate parziali miste sono continue in $\mathbf{a}$.

::: proposition prop:hessian-symmetric (La matrice hessiana è simmetrica)
Sia $U \subseteq \mathbb{R}^n$ aperto e sia $f \colon U \to \mathbb{R}$ con derivate parziali seconde continue su $U$. Allora $H_f(\mathbf{a})$ è una matrice simmetrica per ogni $\mathbf{a} \in U$.
:::

::: proof
L'elemento $(i, j)$ è $\partial_j \partial_i f(\mathbf{a})$ e l'elemento $(j, i)$ è $\partial_i \partial_j f(\mathbf{a})$. Applichiamo il @thm:schwarz alla funzione delle variabili $x_i$ e $x_j$ che si ottiene da $f$ quando le altre coordinate sono fissate a quelle di $\mathbf{a}$.
:::

::: lean prop:hessian-symmetric
:::

La continuità non si può eliminare. L'esempio che segue è dovuto a Peano.

::: example ex:hder-peano-counterexample (Derivate parziali miste diverse)
Sia
$$ f(x, y) = \frac{xy(x^2 - y^2)}{x^2 + y^2} \quad \text{per } (x, y) \ne (0, 0), \qquad f(0, 0) = 0 . $$
Per $(x, y) \ne (0, 0)$ la regola del quoziente dà
$$ f_x(x, y) = \frac{y(x^4 + 4x^2 y^2 - y^4)}{(x^2 + y^2)^2} , \qquad f_y(x, y) = \frac{x(x^4 - 4x^2 y^2 - y^4)}{(x^2 + y^2)^2} . $$
Nell'origine $f(x, 0) = 0$ e $f(0, y) = 0$, quindi $f_x(0, 0) = f_y(0, 0) = 0$. Le formule danno allora $f_x(0, y) = -y$ per ogni $y$ e $f_y(x, 0) = x$ per ogni $x$. Dunque
$$ f_{xy}(0, 0) = \frac{d}{dy} (-y) = -1 , \qquad f_{yx}(0, 0) = \frac{d}{dx} \, x = 1 . $$
La funzione è di classe $C^1$: poiché $|x^4 + 4x^2y^2 - y^4| \le 3(x^2 + y^2)^2$, si ha $|f_x(x, y)| \le 3|y|$, e allo stesso modo $|f_y(x, y)| \le 3|x|$, quindi entrambe le derivate parziali sono continue nell'origine. Lontano dall'origine un calcolo più lungo dà
$$ f_{xy}(x, y) = f_{yx}(x, y) = \frac{(x^2 - y^2)(x^4 + 10x^2y^2 + y^4)}{(x^2 + y^2)^3} . $$
Questa funzione vale $1$ sull'asse $x$ e $-1$ sull'asse $y$, quindi non ha limite nell'origine. Il @thm:schwarz non si applica e la sua conclusione non vale. La @fig:hder-schwarz-counterexample mostra il grafico e le due pendenze.
:::

::: figure fig:hder-schwarz-counterexample {fig=n2-schwarz-counterexample width=0.95}
L'esempio di Peano. (a) Il grafico di $f(x, y) = xy(x^2 - y^2)/(x^2 + y^2)$ sopra un quadrato intorno all'origine; nell'origine è orizzontale al primo ordine. (b) Le due funzioni alla base delle derivate parziali miste: $f_x(0, y) = -y$ ha pendenza $-1$, quindi $f_{xy}(0, 0) = -1$, mentre $f_y(x, 0) = x$ ha pendenza $1$, quindi $f_{yx}(0, 0) = 1$.
:::

::: check chk:hder-schwarz
1. Calcola $S(h, k)$ per $f(x, y) = xy$ in $(0, 0)$ e dividi per $hk$.
2. Nell'@ex:hder-peano-counterexample verifica la formula $f_x(0, y) = -y$ dalla definizione di derivata parziale, senza usare la formula generale per $f_x$.
:::
