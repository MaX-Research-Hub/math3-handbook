---
title: L'alternativa di Fredholm
source: content/N7-functional-analysis/09-compact-fredholm/05-fred-alternative.md
source_hash: "3cb33099"
translator: agent
reviewed_by: ""
---

Per una matrice quadrata essere iniettiva ed essere suriettiva sono la stessa cosa, per il teorema della nullità più rango. In dimensione infinita questo non vale: lo shift a destra è iniettivo e non suriettivo, e lo shift a sinistra è suriettivo e non iniettivo. Questa sezione dimostra che per $z - T$, con $T$ compatto e $z \ne 0$, le due proprietà tornano a coincidere. La @fig:fred-alternative mostra i due casi.

::: figure fig:fred-alternative {fig=n7-fred-alternative width=0.95}
I due casi dell'alternativa di Fredholm per $z - T$. A sinistra: il nucleo è $\{0\}$ e $z - T$ manda $X$ su $X$. A destra: il nucleo ha dimensione $n \ge 1$ e l'immagine è un sottospazio chiuso di codimensione $n$. I funzionali che si annullano sull'immagine sono il nucleo di $z - T'$.
:::

::: theorem thm:fred-alternative (Alternativa di Fredholm)
Sia $X$ uno spazio di Banach, sia $T \in B(X)$ compatto e sia $z \in \mathbb{K}$ con $z \ne 0$.

1. $z - T$ è iniettivo esattamente quando è suriettivo. In questo caso il suo inverso è limitato.
2. $\dim \ker(z - T) = \dim \ker(z - T')$, e questo numero è finito.
:::

::: lean thm:fred-alternative
:::

Questa è l'**alternativa di Fredholm**: o $(z - T) x = y$ ha una e una sola soluzione per ogni $y$, oppure l'equazione omogenea $(z - T) x = 0$ ha una soluzione non nulla.

::: proof
Poni $z = 1$ e usa le catene $N_k$ e $R_k$ della Sezione 9.4.

1. Sia $I - T$ iniettivo e supponi che $R_1 \ne X$. Ogni potenza $(I - T)^k$ è iniettiva. Manda $X$ su $R_k$ e $R_1$ su $R_{k+1}$. Poiché $R_1 \ne X$, si ha $R_{k+1} \ne R_k$ per ogni $k$, contro la @prop:fred-chains. Viceversa, sia $I - T$ suriettivo e supponi che $x_1 \ne 0$ appartenga a $N_1$. Poiché ogni potenza di $I - T$ è suriettiva, esistono $x_k$ con $(I - T)^{k-1} x_k = x_1$. Allora $x_k \in N_k$ e $x_k \notin N_{k-1}$, quindi la catena dei nuclei non si ferma mai, di nuovo contro la @prop:fred-chains. L'inverso è limitato per il @thm:omap-bounded-inverse.
2. Per il @thm:fred-schauder, $T'$ è compatto sullo spazio di Banach $X^*$. Quindi $n = \dim \ker(I - T)$ e $m = \dim \ker(I - T')$ sono finiti per il @thm:fred-riesz. Supponi che $n < m$. Sia $x_1, \dots, x_n$ una base di $\ker(I - T)$ e prendi $f_1, \dots, f_n \in X^*$ con $f_i(x_j) = 1$ per $i = j$ e $0$ altrimenti (@prop:hahn-finite-complemented). Sia $g_1, \dots, g_m$ una base di $\ker(I - T')$. L'applicazione $y \mapsto (g_1(y), \dots, g_m(y))$ da $X$ a $\mathbb{K}^m$ è suriettiva. Altrimenti la sua immagine starebbe nel nucleo di un funzionale non nullo $(a_i) \mapsto \sum_i c_i a_i$ su $\mathbb{K}^m$, e allora $\sum_i c_i g_i = 0$. Quindi esistono $y_1, \dots, y_m$ con $g_i(y_j) = 1$ per $i = j$ e $0$ altrimenti. Poniamo
$$ T_1 x = T x + \sum_{i=1}^{n} f_i(x) \, y_i , $$
un operatore compatto per la @prop:fred-ideal. Sia $x - T_1 x = 0$. Allora $(I - T) x = \sum_i f_i(x) y_i$. Per $j \le n$, applica $g_j$. Poiché $g_j((I - T) x) = ((I - T') g_j)(x) = 0$, ottieni $f_j(x) = 0$. Quindi $(I - T) x = 0$, e $x = \sum_i f_i(x) x_i = 0$. Per la parte 1, $I - T_1$ è suriettivo, quindi $(I - T_1) x = y_{n+1}$ per un certo $x$. Applica $g_{n+1}$: il primo membro dà $0 - \sum_{i \le n} f_i(x) g_{n+1}(y_i) = 0$, mentre il secondo dà $1$. Questa contraddizione dimostra che $m \le n$.

Applica questo all'operatore compatto $T'$ su $X^*$: $\dim \ker(I - T'') \le m$. L'immersione canonica $J$ soddisfa $T'' J = J T$, come nella dimostrazione del @thm:fred-schauder, quindi $J$ manda $\ker(I - T)$ in $\ker(I - T'')$, ed è iniettiva. Dunque $n \le m$.
:::

## Risolvibilità

Sia $R$ l'immagine di $I - T$. Un funzionale $f$ si annulla su $R$ esattamente quando $f(x - T x) = 0$ per ogni $x$, cioè quando $f - T' f = 0$. Quindi l'annullatore $R^0$ è $\ker(I - T')$.

::: proposition prop:fred-solvability (Risolvibilità)
Sia $X$ uno spazio di Banach, sia $T \in B(X)$ compatto e sia $z \ne 0$.

1. L'equazione $(z - T) x = y$ ha una soluzione esattamente quando $f(y) = 0$ per ogni $f \in X^*$ con $T' f = z f$.
2. L'immagine di $z - T$ ha codimensione $\dim \ker(z - T)$.
:::

::: proof
Poni $z = 1$. L'immagine $R$ è chiusa per il @thm:fred-riesz.

1. Se $y \in R$, allora $f(y) = 0$ per $f \in R^0$. Se $y \notin R$, allora $\operatorname{dist}(y, R) > 0$, e la @prop:hahn-distance dà un $f \in R^0$ con $f(y) \ne 0$.
2. Siano $x_1, \dots, x_k$ linearmente indipendenti modulo $R$. Su $E = R + \operatorname{span}(x_1, \dots, x_k)$ il funzionale $\varphi_i(r + \sum_j a_j x_j) = a_i$ è limitato. È la composizione dell'applicazione quoziente su $E/R$, uno spazio normato di dimensione $k$ poiché $R$ è chiuso, con una coordinata. Estendi ogni $\varphi_i$ a $X$ con il @thm:hahn-norming. Le estensioni sono $k$ elementi linearmente indipendenti di $R^0$. Quindi la codimensione di $R$ è al più $\dim R^0$, che è finita per il @thm:fred-alternative. Ora sia $k$ la codimensione, con $X = R \oplus \operatorname{span}(x_1, \dots, x_k)$. Ogni $f \in R^0$ è determinato da $f(x_1), \dots, f(x_k)$, quindi $\dim R^0 \le k$. Così la codimensione è $\dim R^0 = \dim \ker(I - T') = \dim \ker(I - T)$.
:::

::: lean prop:fred-solvability
:::

Su uno spazio di Hilbert, letti attraverso il teorema di Riesz-Fréchet come nella Sezione 9.3, i funzionali $f$ con $T' f = z f$ sono gli $\langle h, \cdot \rangle$ con $T^* h = \bar z h$. Quindi la parte 1 della @prop:fred-solvability chiede che $\langle h, y \rangle = 0$ per questi $h$. Per l'operatore $A$ della Sezione 9.1 su $L^2[0, 1]$, l'aggiunto $A^*$ ha nucleo $y x$, quindi $A^* = A$. Per $z = \frac13$ il nucleo di $\frac13 - A^*$ è generato da $x$. Quindi $f - 3 A f = g$ ha una soluzione esattamente quando $\int_0^1 y \, g(y) \, dy = 0$, come avevamo trovato nella Sezione 9.1. Per $g = 2 - 3 x$ la condizione è soddisfatta, poiché $\int_0^1 (2 y - 3 y^2) \, dy = 1 - 1 = 0$, e le soluzioni sono $f = 2 + t x$ per $t \in \mathbb{K}$. Per $g = 1$ non lo è.

## Nuclei continui

Le equazioni di Fredholm hanno un nucleo continuo $k$ su $[0, 1]^2$ e funzioni continue. Prendiamo scalari reali. Sia $T$ l'operatore integrale di $k$ su $C[0, 1]$, compatto per il @thm:asc-integral-operator, e sia $\lambda \ne 0$. L'equazione $f - \lambda T f = g$ è $(z - T) f = z g$ con $z = 1/\lambda$. Una misura di Radon con segno $\nu$ appartiene a $\ker(I - \lambda T')$ quando
$$ \nu(f) = \lambda \int_0^1 \!\! \int_0^1 k(x, y) f(y) \, dy \, d\nu(x) = \int_0^1 f(y) \, \psi(y) \, dy , \qquad \psi(y) = \lambda \int_0^1 k(x, y) \, d\nu(x) , $$
per ogni $f$. La seconda forma usa il teorema di Fubini (@thm:fub-fubini) per la parte positiva e la parte negativa di $\nu$. La funzione $\psi$ è continua, poiché $k$ è uniformemente continua. Quindi $\nu$ ha densità $\psi$, e allora $\psi(y) = \lambda \int_0^1 k(x, y) \, \psi(x) \, dx$. Viceversa, ogni soluzione continua $\psi$ di questa equazione trasposta dà l'elemento $\psi \, dy$ di $\ker(I - \lambda T')$. Con il @thm:fred-alternative e la @prop:fred-solvability otteniamo la forma dell'alternativa data da Fredholm. O $f - \lambda T f = g$ ha una e una sola soluzione continua per ogni $g$ continua. Oppure l'equazione omogenea ha $n \ge 1$ soluzioni linearmente indipendenti, l'equazione omogenea trasposta ne ha altrettante, e $f - \lambda T f = g$ è risolvibile esattamente quando $\int_0^1 g \psi = 0$ per ogni soluzione $\psi$ dell'equazione trasposta. Così è mantenuta la promessa dei Capitoli 8 e 10 di N3, la teoria di Fredholm per ogni $\lambda$. La Sezione 9.6 mostra che i valori eccezionali di $\lambda$ formano un insieme senza punti di accumulazione finiti.

## Soluzione numerica

Nyström risolse queste equazioni nel 1930 sostituendo l'integrale con una formula di quadratura [@nystrom1930]. Con nodi $x_j$ e pesi $w_j$, l'equazione nei nodi diventa un sistema lineare nei valori $f_j \approx f(x_j)$.

::: algorithm alg:fred-nystrom (Metodo di Nyström)
1. in ingresso $\lambda$, il nucleo $k$, la funzione $g$ e una formula di quadratura con nodi $x_1, \dots, x_n$ e pesi $w_1, \dots, w_n$ su $[0, 1]$
2. risolvi il sistema lineare $f_i - \lambda \sum_j w_j \, k(x_i, x_j) \, f_j = g(x_i)$ per $i = 1, \dots, n$; se è singolare, segnala l'errore
3. restituisci la funzione $f(x) = g(x) + \lambda \sum_j w_j \, k(x, x_j) \, f_j$
:::

```go file=examples/N7/fredholm/fredholm.go region=nystrom
n := len(r.X)
a := make([][]float64, n)
b := make([]float64, n)
for i := range n {
    a[i] = make([]float64, n)
    for j := range n {
        a[i][j] = -lambda * r.W[j] * k(r.X[i], r.X[j])
    }
    a[i][i] += 1
    b[i] = g(r.X[i])
}
f, err := solve(a, b)
if err != nil {
    return nil, err
}
interp := func(x float64) float64 {
    s := g(x)
    for j := range n {
        s += lambda * r.W[j] * k(x, r.X[j]) * f[j]
    }
    return s
}
```

Il passo 3 coincide con $f_i$ nei nodi. Per il nucleo $x y$, $g = 1$ e la formula dei trapezi con $n$ nodi equispaziati e passo $h = 1/(n - 1)$, il metodo si può risolvere a mano. La formula integra $y$ senza errore e dà $\frac13 + \frac{h^2}{6}$ per $\int_0^1 y^2 \, dy$. Quindi la soluzione di Nyström è $1 + \lambda c_n x$ con $c_n = \frac12 / \big( 1 - \lambda (\frac13 + \frac{h^2}{6}) \big)$. La @fig:fred-nystrom la confronta con la soluzione esatta per $\lambda = 2$.

::: figure fig:fred-nystrom {fig=n7-fred-nystrom width=0.95}
A sinistra: le soluzioni di Nyström con la formula dei trapezi su $4$, $8$ e $16$ nodi per il nucleo $x y$, $g = 1$ e $\lambda = 2$, con la soluzione esatta $1 + 3 x$. A destra: l'errore in $x = 1$ in funzione del numero di nodi, su scale logaritmiche. I valori in $x = 1$ sono $4.375$, $4.0625$ e circa $4.0134$.
:::

::: check chk:fred-alternative
1. Sia $T$ compatto su $X$ e $z \ne 0$. Supponi che $(z - T) x = 0$ abbia solo la soluzione $x = 0$. $z - T'$ è suriettivo su $X^*$?
2. Nell'esempio con $A$, per quali costanti $a$ l'equazione $f - 3 A f = a + x$ ha soluzione?
3. Nel metodo di Nyström con la formula dei trapezi per il nucleo $x y$ e $\lambda = 2$, per quali numeri $n$ di nodi il sistema lineare è singolare?
:::
