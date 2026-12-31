---
title: Cubiche
source: content/G7-algebraic-varieties/06-plane-curves/07-pcrv-cubics.md
source_hash: "ec7593e6"
translator: agent
reviewed_by: ""
---

## Cubiche con tre termini

Una cubica ha dieci coefficienti e una matrice invertibile ha nove elementi. Ci si aspetta quindi che resti un numero libero e che le cubiche non abbiano una forma normale unica, a differenza delle coniche lisce. Quale forma possiamo ottenere?

::: example ex:pcrv-fermat-weierstrass (La cubica di Fermat in un'altra forma)
Sia $\operatorname{char} k \ne 2, 3$ e $F = x^3 + y^3 + z^3$. Il punto $[1 : -1 : 0]$ è un flesso con tangente $x + y = 0$. Poni $u = x + y$ e $v = x - y$. Allora $x^3 + y^3 = \frac{1}{4}(u^3 + 3uv^2)$, quindi
$$ F = \tfrac{3}{4}uv^2 + \tfrac{1}{4}u^3 + z^3 . $$
Con $u = -\frac{4}{3}w$ questa diventa $F = -\bigl(v^2w - z^3 + \frac{16}{27}w^3\bigr)$. Quindi la curva è $v^2w = z^3 - \frac{16}{27}w^3$. Il flesso è andato all'infinito.
:::

::: theorem thm:pcrv-cubics (Forma normale delle cubiche)
Sia $\operatorname{char} k \ne 2, 3$. Sia $F$ una cubica irriducibile.

1. Dopo un cambio proiettivo di coordinate e una moltiplicazione per una costante,
$$ F = y^2z - x^3 - axz^2 - bz^3 \qquad \text{con } a, b \in k . $$ {#eq:pcrv-normal-cubic}
2. Per tutti $a, b \in k$ la forma @eq:pcrv-normal-cubic è irriducibile. È liscia se e solo se $4a^3 + 27b^2 \ne 0$.
3. Una cubica irriducibile non liscia ha esattamente un punto singolare, un nodo o una cuspide. Se è un nodo, allora $F$ diventa $y^2z - x^3 - x^2z$ dopo un cambio di coordinate e una moltiplicazione per una costante. Se è una cuspide, allora $F$ diventa $y^2z - x^3$ in questo modo.
:::

::: lean thm:pcrv-cubics
:::

La @fig:pcrv-cubics mostra le possibili forme reali.

::: figure fig:pcrv-cubics {fig=g7-pcrv-cubics width=0.95}
Quattro cubiche reali $y^2 = x^3 + ax + b$ con i valori di $4a^3 + 27b^2$. Da sinistra $(a, b)$ è $(-3, 1)$, $(-3, 3)$, $(-3, 2)$ e $(0, 0)$. Le prime due sono lisce, la terza ha un nodo e l'ultima una cuspide.
:::

::: proof
*Caso liscio della parte 1.* Sia $F$ liscia. Per il @cor:pcrv-flex ha un flesso. Scegli coordinate in cui il flesso è $[0 : 1 : 0]$ e la sua tangente è $z = 0$. Poiché $F$ è irriducibile, $z$ non divide $F$. Quindi $F(x, y, 0)$ è una forma non nulla di grado $3$ con uno zero di ordine $3$ in $x = 0$, cioè $F(x, y, 0) = cx^3$ con $c \ne 0$. Tutti gli altri termini contengono $z$. Nel pezzo affine $y = 1$ la parte lineare di $F$ nell'origine è un multiplo di $z$ diverso da $0$. Quindi il termine $y^2z$ ha un coefficiente $\alpha \ne 0$, e
$$ F = \alpha y^2z + yz(\beta x + \gamma z) + cx^3 + c_1x^2z + c_2xz^2 + c_3z^3 . $$
Sostituisciamo $y$ con $y - (\beta x + \gamma z)/(2\alpha)$. Questo elimina i termini con $yz$ e modifica solo $c_1, c_2, c_3$. Sostituisciamo $x$ con $x - c_1z/(3c)$. Questo elimina il termine $x^2z$. Ora $F = \alpha y^2z + cx^3 + c_2'xz^2 + c_3'z^3$. Sostituisciamo $z$ con $-(c/\alpha)z$ e dividiamo per $-c$. Si ottiene l'@eq:pcrv-normal-cubic.

*Dimostrazione della parte 2.* Una fattorizzazione dell'@eq:pcrv-normal-cubic darebbe una di $f = y^2 - x^3 - ax - b$, perché $z$ non divide la forma (@lem:pvar-homogenization). Come polinomio in $y$ sopra $k[x]$, $f$ è monico di grado $2$. Una fattorizzazione non banale sarebbe $(y - g)(y + g)$ con $g \in k[x]$ e $g^2 = x^3 + ax + b$. Ma $g^2$ ha grado pari. Quindi la forma è irriducibile.

Per $z = 0$ ottieni $x^3 = 0$, quindi $[0 : 1 : 0]$ è l'unico punto all'infinito. È liscio grazie al termine $y^2z$. Nel piano affine sia $c(x) = x^3 + ax + b$. Le derivate di $f$ sono $2y$ e $-c'(x)$. Quindi un punto singolare è un punto $(r, 0)$ con $c(r) = c'(r) = 0$, cioè con una radice multipla $r$ di $c$. Se $r$ è una radice multipla, allora $c = (x - r)^2(x + 2r)$, poiché la somma delle radici è $0$. Quindi
$$ a = -3r^2 , \qquad b = 2r^3 , \qquad 4a^3 + 27b^2 = -108r^6 + 108r^6 = 0 . $$ {#eq:pcrv-multiple-root}
Viceversa, sia $4a^3 + 27b^2 = 0$. Se $a = 0$, allora $b = 0$ e $r = 0$ è una radice multipla. Se $a \ne 0$, poni $r = -3b/(2a)$. Allora $r^2 = 9b^2/(4a^2) = -a/3$ perché $27b^2 = -4a^3$, e $2r^3 = 2r \cdot r^2 = b$. Quindi $a = -3r^2$ e $b = 2r^3$, e $r$ è una radice multipla di $c = (x - r)^2(x + 2r)$. Questo dimostra la parte 2.

*Dimostrazione della parte 3.* Sia $F$ singolare in $p$. Se $q$ fosse un secondo punto singolare, la retta per $p$ e $q$ sarebbe una componente per la @prop:pcrv-lines, poiché $2 + 2 > 3$. Ma $F$ è irriducibile di grado $3$. Quindi $p$ è l'unico punto singolare. Poni $p$ in $[0 : 0 : 1]$. I termini $z^3$, $xz^2$, $yz^2$ non compaiono, quindi
$$ F = z\,Q(x, y) + B(x, y) , \qquad \deg Q = 2 , \quad \deg B = 3 . $$
Se $Q = 0$, allora $F = B$ è un prodotto di tre forme lineari (@prop:pvar-line-hypersurface), una contraddizione. Quindi $p$ è un punto doppio. La forma $Q$ ha due fattori lineari distinti oppure un fattore doppio, e dopo un cambiamento lineare di $x$ e $y$ è $xy$ oppure $y^2$.

Sia $Q = xy$ e $B = \alpha x^3 + \beta x^2y + \gamma xy^2 + \delta y^3$. Sostituisciamo $z$ con $z - \beta x - \gamma y$. Allora $F = xyz + \alpha x^3 + \delta y^3$. Qui $\alpha \ne 0$ e $\delta \ne 0$, altrimenti $y$ oppure $x$ dividerebbe $F$. Dividendo $x$ e $y$ per le radici cubiche di $\alpha$ e $\delta$ e riscalando $z$, ottieni $F = xyz + x^3 + y^3$. Quindi tutte le cubiche irriducibili con un nodo sono la stessa curva a meno di un cambiamento di coordinate. La cubica $y^2z - x^3 - x^2z$ è una di queste: è irriducibile come nella parte 2, e la sua parte più bassa in $[0 : 0 : 1]$ è $y^2 - x^2$.

Sia $Q = y^2$ e $B$ come prima. Allora $\alpha \ne 0$, altrimenti $y$ dividerebbe $F$. Sostituisciamo $x$ con $x - \beta y/(3\alpha)$. Questo elimina il termine $x^2y$. Sostituisciamo $z$ con $z$ meno una combinazione lineare di $x$ e $y$. Questo elimina $xy^2$ e $y^3$. Quindi $F = y^2z + \alpha x^3$, e con $-\alpha z$ al posto di $z$ ottieni $-\alpha(y^2z - x^3)$. Nel pezzo affine $z = 1$ questa è $y^2 = x^3$, quindi $p$ è una cuspide.

*Caso singolare della parte 1.* La cubica cuspidale ha la forma @eq:pcrv-normal-cubic con $a = b = 0$. In $y^2z - x^3 - x^2z$ sostituisciamo $x$ con $x - \frac{1}{3}z$. Poiché
$$ \left(x - \tfrac{1}{3}\right)^3 + \left(x - \tfrac{1}{3}\right)^2 = x^3 - \tfrac{1}{3}x + \tfrac{2}{27} , $$ {#eq:pcrv-node-normal}
si ottiene la forma normale con $a = -\frac{1}{3}$ e $b = \frac{2}{27}$.
:::

Come verifica, i numeri dell'@eq:pcrv-node-normal danno $4a^3 + 27b^2 = -\frac{4}{27} + \frac{4}{27} = 0$. Quindi una sola forma normale copre tutte e due le cubiche singolari: ha una cuspide per $a = b = 0$ e un nodo per tutti gli altri $a, b$ con $4a^3 + 27b^2 = 0$, poiché allora $r \ne 0$ nell'@eq:pcrv-multiple-root e $y^2 = 3ru^2 + u^3$ con $u = x - r$.

Il numero $-(4a^3 + 27b^2)$ è il discriminante del polinomio $x^3 + ax + b$ (@def:cgal-discriminant). Per tre radici reali distinte è positivo, e la curva reale ha due pezzi, come nella prima immagine della @fig:pcrv-cubics.

## Che cosa non dice la forma normale

I numeri $a$ e $b$ non sono determinati dalla curva. Sostituisciamo $x$ con $s^2x$ e $y$ con $s^3y$ con $s \ne 0$ e dividiamo per $s^6$. Questo trasforma $(a, b)$ in $(a/s^4, b/s^6)$. Per esempio, $s = \frac{1}{3}$ trasforma il numero $-\frac{16}{27}$ dell'@ex:pcrv-fermat-weierstrass in $-432$. Quindi $x^3 + y^3 + z^3 = 0$ è anche la curva $y^2 = x^3 - 432$. Per una cubica liscia il rapporto $a^3 / (4a^3 + 27b^2)$ non cambia con questa sostituzione. Si può dimostrare che dipende solo dalla curva. È il numero libero che ci aspettavamo, e di questo non ci serve altro.

::: check chk:pcrv-cubics
1. Per quali $b \in k$ la curva $y^2 = x^3 - 3x + b$ è liscia, dove $\operatorname{char} k \ne 2, 3$?
2. La curva $y^2z = x^3 + x^2z + z^3$ è liscia per $k = \mathbb{C}$?
3. Quali cubiche riducibili hanno un punto doppio ma nessun punto triplo? Da' due esempi che non si trasformano l'uno nell'altro con un cambio di coordinate.
:::
