---
title: La derivata come applicazione lineare
source: content/N3-real-analysis/11-banach-derivatives/01-bder-frechet.md
source_hash: "d4dbb404"
translator: agent
reviewed_by: ""
---

N1 ha definito la derivata di $f$ in $a$ come il limite dei rapporti incrementali $(f(a + h) - f(a))/h$ (@def:derivative). In uno spazio normato non si può dividere per un vettore $h$, quindi si usa la forma equivalente della @prop:linear-approximation: il numero $f'(a)$ dà l'applicazione lineare $h \mapsto f'(a) h$, e
$$ f(a + h) = f(a) + f'(a) h + o(h) \qquad \text{per } h \to 0 . $$
Questa forma ha senso per applicazioni tra spazi normati. In questo capitolo $X$, $Y$ e $Z$ sono spazi normati reali, e $L(X, Y)$ è lo spazio normato delle applicazioni lineari limitate $X \to Y$ con la norma operatore (@def:nsp-operator-norm).

## La definizione

::: definition def:bder-frechet (Derivata di Fréchet)
Sia $U \subseteq X$ aperto, sia $f \colon U \to Y$ e sia $a \in U$. L'applicazione $f$ è differenziabile in $a$ quando esiste un'applicazione lineare limitata $A \in L(X, Y)$ tale che
$$ \lim_{h \to 0} \frac{\lVert f(a + h) - f(a) - A h \rVert}{\lVert h \rVert} = 0 . $$ {#eq:bder-frechet}
Allora $A$ è la **derivata di Fréchet** di $f$ in $a$, e scriviamo $Df(a) = A$. L'applicazione $f$ è differenziabile su $U$ quando è differenziabile in ogni punto di $U$.
:::

::: lean def:bder-frechet
:::

Il limite è per $h \ne 0$ in $X$ con $a + h \in U$, e $U$ contiene una palla intorno ad $a$. In parole, il resto $r(h) = f(a + h) - f(a) - A h$ soddisfa $\lVert r(h) \rVert \le \varepsilon \lVert h \rVert$ per $\lVert h \rVert < \delta$. Così per ogni $\varepsilon > 0$ il grafico del resto sta nel cono di pendenza $\varepsilon$ vicino a $h = 0$, come mostra la @fig:bder-remainder per il seno.

::: figure fig:bder-remainder {fig=n3-bder-remainder width=0.6}
Il resto $r(h) = \sin(1 + h) - \sin 1 - h \cos 1$ del seno in $a = 1$, con i coni $|y| \le \varepsilon |h|$ per $\varepsilon = 0.4$ e $0.2$. Il resto esce dal cono più largo in $h = 0.85$, e dal cono più stretto in $h = 0.44$ e $h = -0.55$. Ciascun cono, per quanto stretto, contiene il grafico vicino a $0$.
:::

Per $X = Y = \mathbb{R}$ le applicazioni lineari limitate sono le applicazioni $h \mapsto c h$, e l'@eq:bder-frechet dice che $f'(a) = c$. Per $X = \mathbb{R}^n$ e $Y = \mathbb{R}^m$ ogni applicazione lineare è limitata e tutte le norme sono equivalenti (@cor:nsp-finite-dim). Allora la definizione è la derivata totale di N2, e $Df(a)$ ha la matrice jacobiana. Due cose cambiano in dimensione infinita. Un'applicazione lineare non è sempre limitata, quindi la definizione richiede un'applicazione limitata. E due norme su uno stesso spazio non sono sempre equivalenti. Un'applicazione può essere differenziabile per una norma e non per un'altra, come mostra l'@exr:bder-superposition-l1. Norme equivalenti danno le stesse derivate, poiché cambiano il rapporto dell'@eq:bder-frechet solo per fattori limitati.

::: proposition prop:bder-unique (La derivata è unica)
Sia $f \colon U \to Y$ differenziabile in $a \in U$. Allora l'applicazione $A$ dell'@eq:bder-frechet è unica, e $f$ è continua in $a$.
:::

::: proof
Valga l'@eq:bder-frechet sia per $A$ sia per $B$. Per la disuguaglianza triangolare,
$$ \lVert (A - B) h \rVert \le \lVert f(a + h) - f(a) - A h \rVert + \lVert f(a + h) - f(a) - B h \rVert , $$
quindi $\lVert (A - B) h \rVert / \lVert h \rVert \to 0$ per $h \to 0$. Fissiamo $v \ne 0$ e poniamo $h = t v$ per $t > 0$ piccolo. Il rapporto è $\lVert (A - B) v \rVert / \lVert v \rVert$ per ogni $t$, quindi è $0$, e $Av = Bv$. Per la continuità, la maggiorazione $\lVert f(a + h) - f(a) \rVert \le \lVert A \rVert \, \lVert h \rVert + \lVert r(h) \rVert$ tende a $0$ con $h$.
:::

::: lean prop:bder-unique
:::

La dimostrazione usa che $U$ è aperto: i punti $a + tv$ stanno in $U$ per $t$ piccolo. Lo stesso ragionamento mostra che un'applicazione lineare limitata $A$ con $\lVert A h \rVert / \lVert h \rVert \to 0$ è nulla.

## Applicazioni lineari e bilineari

Nei primi esempi i resti si possono calcolare esattamente. Su un prodotto $X \times Y$ si usa la norma $\lVert (x, y) \rVert = \max(\lVert x \rVert, \lVert y \rVert)$. Un'applicazione $b \colon X \times Y \to Z$ è bilineare limitata quando è lineare in ciascuna variabile ed esiste una costante $C$ con $\lVert b(x, y) \rVert \le C \lVert x \rVert \, \lVert y \rVert$.

::: example ex:bder-linear-bilinear (Applicazioni lineari e bilineari)
1. Un'applicazione costante ha derivata $0$ in ogni punto.
2. Un'applicazione $A \in L(X, Y)$ ha $DA(a) = A$ in ogni $a$, poiché $A(a + h) - A a - A h = 0$. Per esempio, l'integrale $f \mapsto \int_0^1 f$ è la propria derivata su $C[0, 1]$.
3. Un'applicazione bilineare limitata $b$ ha derivata
$$ Db(x, y)(h, k) = b(h, y) + b(x, k) . $$ {#eq:bder-bilinear}
La bilinearità dà $b(x + h, y + k) - b(x, y) - b(h, y) - b(x, k) = b(h, k)$, e $\lVert b(h, k) \rVert \le C \lVert (h, k) \rVert^2$. L'applicazione dell'@eq:bder-bilinear è lineare in $(h, k)$ e limitata da $C (\lVert x \rVert + \lVert y \rVert) \, \lVert (h, k) \rVert$.
4. Tra le applicazioni bilineari limitate ci sono il prodotto $(f, g) \mapsto fg$ di $C[0, 1]$ con $C = 1$, il prodotto scalare di $\mathbb{R}^n$ e la composizione $(S, T) \mapsto ST$ da $L(Y, Z) \times L(X, Y)$ in $L(X, Z)$, con $C = 1$ per il @thm:nsp-bounded-continuous.
:::

Per il prodotto di funzioni, l'@eq:bder-bilinear è la regola del prodotto $D(fg) = (Df) g + f (Dg)$ in una nuova forma. Per la composizione di operatori dice che la derivata di $(S, T) \mapsto ST$ è $(H, K) \mapsto HT + SK$. L'ordine dei fattori conta, poiché gli operatori in genere non commutano.

## L'inverso di un operatore

Un operatore $A \in L(X, Y)$ è invertibile quando è una biiezione e il suo inverso è limitato. Indichiamo con $\operatorname{GL}(X, Y)$ l'insieme degli operatori invertibili. Per $X = Y = \mathbb{R}$ si tratta dei numeri $a \ne 0$, e la derivata di $a \mapsto 1/a$ è $h \mapsto -h/a^2$. La stessa formula vale per gli operatori, con i fattori ai due lati.

::: proposition prop:bder-inverse-operators (Operatori inversi)
Siano $X$ e $Y$ spazi di Banach, e sia $A \in \operatorname{GL}(X, Y)$ con $\beta = \lVert A^{-1} \rVert$.

1. Ciascun $B \in L(X, Y)$ con $\lVert B - A \rVert < 1/\beta$ è invertibile, e $\lVert B^{-1} \rVert \le \beta / (1 - \beta \lVert B - A \rVert)$. Quindi $\operatorname{GL}(X, Y)$ è aperto in $L(X, Y)$.
2. L'applicazione $\operatorname{inv}(B) = B^{-1}$ su $\operatorname{GL}(X, Y)$ è differenziabile in $A$, con
$$ D \operatorname{inv}(A) H = -A^{-1} H A^{-1} \qquad \text{per } H \in L(X, Y) . $$ {#eq:bder-inverse-derivative}
3. L'applicazione $\operatorname{inv}$ è continua.
:::

::: proof
1. Sia $T = A^{-1}(A - B) \in L(X)$. Allora $B = A(I - T)$ e $\lVert T \rVert \le \beta \lVert A - B \rVert < 1$. Per la @prop:cmap-neumann l'operatore $I - T$ ha un inverso limitato di norma al più $1/(1 - \lVert T \rVert)$. Quindi $B$ ha l'inverso limitato $(I - T)^{-1} A^{-1}$, la cui norma è al più $\beta/(1 - \beta \lVert B - A \rVert)$.

2. Sia $\lVert H \rVert \le 1/(2\beta)$ e $B = A + H$. Per il punto 1, $B$ è invertibile con $\lVert B^{-1} \rVert \le 2\beta$. Da $B^{-1} - A^{-1} = B^{-1}(A - B) A^{-1} = -B^{-1} H A^{-1}$ si ricava
$$ B^{-1} - A^{-1} + A^{-1} H A^{-1} = (A^{-1} - B^{-1}) H A^{-1} = B^{-1} H A^{-1} H A^{-1} . $$
La norma del secondo membro è al più $2\beta \cdot \beta^2 \lVert H \rVert^2$, che è $o(\lVert H \rVert)$. L'applicazione $H \mapsto -A^{-1} H A^{-1}$ è lineare di norma al più $\beta^2$.

3. La maggiorazione $\lVert B^{-1} - A^{-1} \rVert \le 2\beta^2 \lVert H \rVert$ del punto 2 dà la continuità in $A$. Il punto 3 segue anche dal punto 2 e dalla @prop:bder-unique.
:::

::: lean prop:bder-inverse-operators
:::

Per $X = Y = \mathbb{R}^n$ la proposizione dice che le matrici invertibili formano un insieme aperto, e che gli elementi di $B^{-1}$ dipendono in modo regolare da quelle di $B$. La regola di Cramer dà lo stesso risultato con il determinante, ma il determinante non esiste in dimensione infinita.

::: check chk:bder-frechet
1. Dimostra che $f(x) = \lVert x \rVert^2$ su $\mathbb{R}^n$ con la norma euclidea ha $Df(a) h = 2 a \cdot h$.
2. Sia $X = C[0, 1]$ e sia $\delta(f) = f(\tfrac12)$. Trova $D\delta(f)$.
3. Calcola la derivata di $A \mapsto A^{-1}$ in $A = I$ nella direzione $H$, e confrontala con la serie di Neumann $(I + H)^{-1} = I - H + H^2 - \cdots$.
:::
