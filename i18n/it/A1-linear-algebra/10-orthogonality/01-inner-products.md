---
title: Prodotti interni
source: content/A1-linear-algebra/10-orthogonality/01-inner-products.md
source_hash: "e0cfb6b1"
translator: agent
reviewed_by: ""
---

Quanto distano le funzioni $f(x) = 1$ e $g(x) = x$ sull'intervallo $[0, 1]$? Coincidono in $x = 1$ e differiscono di 1 in $x = 0$, quindi la distanza massima non dice tutto. Una misura migliore somma i quadrati degli scarti su tutto l'intervallo, $\int_0^1 (1 - x)^2 \, dx = \tfrac13$, nello stesso modo in cui la lunghezza di un vettore in $\mathbb{R}^n$ somma i quadrati delle sue componenti. L'integrale $\int_0^1 f(x) g(x) \, dx$ fa allora la parte del prodotto scalare. Il Capitolo 1 ha dimostrato le proprietà di lunghezze e angoli a partire da quattro regole del prodotto scalare, e l'integrale obbedisce alle stesse quattro regole. Quindi tutte quelle proprietà valgono anche per le funzioni. In questa sezione diamo un nome alle regole e le verifichiamo in tre spazi.

## Le regole

::: definition def:inner-product (Prodotto interno)
Sia $V$ uno spazio vettoriale reale. Un **prodotto interno** su $V$ associa a ogni coppia di vettori $\mathbf{u}$, $\mathbf{v}$ di $V$ un numero reale $\langle \mathbf{u}, \mathbf{v} \rangle$ tale che, per tutti gli $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ in $V$ e per ogni numero reale $c$:

1. $\langle \mathbf{u}, \mathbf{v} \rangle = \langle \mathbf{v}, \mathbf{u} \rangle$ (simmetria);
2. $\langle \mathbf{u} + \mathbf{w}, \mathbf{v} \rangle = \langle \mathbf{u}, \mathbf{v} \rangle + \langle \mathbf{w}, \mathbf{v} \rangle$ e $\langle c\mathbf{u}, \mathbf{v} \rangle = c \langle \mathbf{u}, \mathbf{v} \rangle$ (linearità);
3. $\langle \mathbf{v}, \mathbf{v} \rangle \ge 0$, e $\langle \mathbf{v}, \mathbf{v} \rangle = 0$ solo per $\mathbf{v} = \mathbf{0}$ (positività).
:::

La regola 2 chiede la linearità al primo posto. La simmetria la porta anche al secondo posto: $\langle \mathbf{u}, \mathbf{v} + \mathbf{w} \rangle = \langle \mathbf{u}, \mathbf{v} \rangle + \langle \mathbf{u}, \mathbf{w} \rangle$ e $\langle \mathbf{u}, c\mathbf{v} \rangle = c \langle \mathbf{u}, \mathbf{v} \rangle$. Con $c = 0$, la regola 2 dà $\langle \mathbf{0}, \mathbf{v} \rangle = 0$ per ogni $\mathbf{v}$.

::: definition def:inner-product-space (Spazio con prodotto interno)
Uno **spazio con prodotto interno** è uno spazio vettoriale reale $V$ insieme a un prodotto interno su $V$. La lunghezza di un vettore $\mathbf{v}$ è $\lVert \mathbf{v} \rVert = \sqrt{\langle \mathbf{v}, \mathbf{v} \rangle}$, la distanza da $\mathbf{u}$ a $\mathbf{v}$ è $\lVert \mathbf{u} - \mathbf{v} \rVert$, e $\mathbf{u}$ e $\mathbf{v}$ sono [[orthogonal|ortogonali]] quando $\langle \mathbf{u}, \mathbf{v} \rangle = 0$.
:::

La lunghezza è detta anche [norma]{.idx} di $\mathbf{v}$. La positività permette di estrarre la radice quadrata e fa di $\mathbf{0}$ l'unico vettore di lunghezza 0. Un vettore di lunghezza 1 è un [[unit-vector|versore]], e per $\mathbf{v} \neq \mathbf{0}$ il vettore $\mathbf{v} / \lVert \mathbf{v} \rVert$ è un versore, perché $\lVert c\mathbf{v} \rVert = \sqrt{c^2 \langle \mathbf{v}, \mathbf{v} \rangle} = |c| \, \lVert \mathbf{v} \rVert$.

## Tre spazi con prodotto interno

::: example ex:orth-dot-product (Il prodotto scalare)
Su $\mathbb{R}^n$ il [[dot-product|prodotto scalare]] $\langle \mathbf{u}, \mathbf{v} \rangle = \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + \dots + u_n v_n$ è un prodotto interno. Le regole 1 e 2 sono la @prop:dot-product-rules, e la regola 3 vale perché $\mathbf{v} \cdot \mathbf{v} = v_1^2 + \dots + v_n^2$ è una somma di quadrati, che è 0 solo quando ogni $v_i$ è 0. In forma di matrice, $\mathbf{u} \cdot \mathbf{v} = \mathbf{u}^{\mathsf T}\mathbf{v}$. Quando questo capitolo lavora in $\mathbb{R}^n$ e non indica un altro prodotto interno, usa questo.
:::

::: example ex:orth-weighted (Un prodotto pesato)
Siano $w_1, \dots, w_n$ numeri positivi. Allora
$$ \langle \mathbf{u}, \mathbf{v} \rangle_w = w_1 u_1 v_1 + w_2 u_2 v_2 + \dots + w_n u_n v_n $$ {#eq:orth-weighted}
è un prodotto interno su $\mathbb{R}^n$. Le regole 1 e 2 valgono per gli stessi motivi del prodotto scalare. Per la regola 3, $\langle \mathbf{v}, \mathbf{v} \rangle_w = \sum w_i v_i^2$ è una somma di termini non negativi, ed è 0 solo quando ogni $v_i$ è 0, perché ogni $w_i > 0$. Un prodotto pesato misura dati le cui componenti contano con pesi diversi: nel Capitolo 11 una misura di cui ci fidiamo di più riceve un peso maggiore.
:::

::: example ex:orth-functions (Funzioni su un intervallo)
Sia $V$ lo spazio delle funzioni continue su $[0, 1]$. Le somme e i multipli di funzioni continue sono continui, quindi $V$ è un sottospazio dello spazio $\mathcal{F}([0, 1])$ della @prop:function-space. Poniamo
$$ \langle f, g \rangle = \int_0^1 f(x) g(x) \, dx . $$ {#eq:orth-integral}
Le regole 1 e 2 seguono dalle proprietà dell'integrale. Per la regola 3, $\langle f, f \rangle = \int_0^1 f(x)^2 \, dx \ge 0$. Se $f$ non è la funzione nulla, allora $f(x_0) \neq 0$ in qualche punto $x_0$. Poiché $f$ è continua, $f(x)^2 > \tfrac12 f(x_0)^2$ su un intervallo vicino a $x_0$ di una certa lunghezza $\delta > 0$, quindi l'integrale è almeno $\tfrac12 \delta f(x_0)^2 > 0$.
:::

Nello spazio delle funzioni il prodotto interno è un'area: l'area sotto il grafico di $f g$, con le parti sotto l'asse contate come negative. Prendiamo $f(x) = 1$ e $g(x) = x$. Allora
$$ \langle f, g \rangle = \int_0^1 x \, dx = \tfrac12, \qquad \lVert f \rVert^2 = \int_0^1 1 \, dx = 1, \qquad \lVert g \rVert^2 = \int_0^1 x^2 \, dx = \tfrac13 . $$
Il pannello (a) della @fig:function-angle mostra l'area $\tfrac12$. Con $g(x) = x - \tfrac12$ al posto di $x$, l'area sopra l'asse compensa quella sotto, come mostra il pannello (b), e $\langle 1, x - \tfrac12 \rangle = \tfrac12 - \tfrac12 = 0$. Le due funzioni sono ortogonali.

::: figure fig:function-angle {fig=a1-function-angle width=0.95}
Il prodotto interno di due funzioni su $[0, 1]$ è l'area con segno sotto il loro prodotto. (a) Per $f = 1$ e $g = x$ il prodotto è $x$, e l'area tratteggiata è $\tfrac12$. (b) Per $f = 1$ e $g = x - \tfrac12$ l'area grigia sotto l'asse compensa quella tratteggiata sopra, quindi il prodotto interno è 0 e le funzioni sono ortogonali.
:::

::: example ex:orth-not-inner (Prodotti che non sono prodotti interni)
1. $\langle \mathbf{u}, \mathbf{v} \rangle = u_1 v_1 - u_2 v_2$ su $\mathbb{R}^2$ non soddisfa la regola 3, perché $\langle \mathbf{e}_2, \mathbf{e}_2 \rangle = -1$.
2. $\langle \mathbf{u}, \mathbf{v} \rangle = u_1 v_1$ su $\mathbb{R}^2$ non soddisfa nemmeno lui la regola 3, perché $\langle \mathbf{e}_2, \mathbf{e}_2 \rangle = 0$ mentre $\mathbf{e}_2 \neq \mathbf{0}$.
3. $\langle p, q \rangle = p(0) q(0)$ sui polinomi di grado al massimo 1 dà $\langle x, x \rangle = 0$, quindi non soddisfa la regola 3 per lo stesso motivo. Guarda i polinomi in un solo punto, e lì $x$ vale 0.
:::

## Lunghezze e angoli

Le dimostrazioni del Capitolo 1 della disuguaglianza di Cauchy-Schwarz, della disuguaglianza triangolare e del teorema di Pitagora usavano solo le tre regole. Quindi valgono in ogni spazio con prodotto interno. Ripetiamo le dimostrazioni nel nuovo linguaggio, perché il resto del capitolo si fonda su di esse.

::: proposition prop:orth-pythagoras (Pitagora in uno spazio con prodotto interno)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori di uno spazio con prodotto interno. Allora $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2$. In particolare, se $\mathbf{u}$ e $\mathbf{v}$ sono ortogonali, allora $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2$.
:::

::: proof
Per la linearità in ciascuno dei due posti e per la simmetria,
$$ \langle \mathbf{u} + \mathbf{v}, \mathbf{u} + \mathbf{v} \rangle = \langle \mathbf{u}, \mathbf{u} \rangle + \langle \mathbf{u}, \mathbf{v} \rangle + \langle \mathbf{v}, \mathbf{u} \rangle + \langle \mathbf{v}, \mathbf{v} \rangle = \lVert \mathbf{u} \rVert^2 + 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2 . $$
Se $\langle \mathbf{u}, \mathbf{v} \rangle = 0$, il termine centrale è 0.
:::

::: theorem thm:orth-cauchy-schwarz (Cauchy-Schwarz in uno spazio con prodotto interno)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori di uno spazio con prodotto interno. Allora $|\langle \mathbf{u}, \mathbf{v} \rangle| \le \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$, con uguaglianza esattamente quando uno dei due vettori è un multiplo dell'altro. Vale anche $\lVert \mathbf{u} + \mathbf{v} \rVert \le \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$.
:::

::: proof
Se $\mathbf{u} = \mathbf{0}$, entrambi i membri sono 0 e $\mathbf{u} = 0\mathbf{v}$. Sia $\mathbf{u} \neq \mathbf{0}$ e poniamo $t = \langle \mathbf{v}, \mathbf{u} \rangle / \langle \mathbf{u}, \mathbf{u} \rangle$ e $\mathbf{r} = \mathbf{v} - t\mathbf{u}$. Allora $\langle \mathbf{r}, \mathbf{u} \rangle = \langle \mathbf{v}, \mathbf{u} \rangle - t \langle \mathbf{u}, \mathbf{u} \rangle = 0$, quindi $t\mathbf{u}$ e $\mathbf{r}$ sono ortogonali. Per la @prop:orth-pythagoras,
$$ \lVert \mathbf{v} \rVert^2 = t^2 \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{r} \rVert^2 \ge t^2 \lVert \mathbf{u} \rVert^2 = \frac{\langle \mathbf{u}, \mathbf{v} \rangle^2}{\lVert \mathbf{u} \rVert^2} . $$
Moltiplichiamo per $\lVert \mathbf{u} \rVert^2$ ed estraiamo le radici quadrate. L'uguaglianza vale esattamente quando $\mathbf{r} = \mathbf{0}$, cioè quando $\mathbf{v} = t\mathbf{u}$. Viceversa, se $\mathbf{v} = c\mathbf{u}$, entrambi i membri valgono $|c| \, \lVert \mathbf{u} \rVert^2$; e se $\mathbf{u} = c\mathbf{v}$ con $\mathbf{u} \neq \mathbf{0}$, allora $c \neq 0$ e $\mathbf{v} = c^{-1}\mathbf{u}$.

Per la disuguaglianza triangolare, la @prop:orth-pythagoras e la prima parte danno $\lVert \mathbf{u} + \mathbf{v} \rVert^2 \le \lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2 = (\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2$.
:::

::: lean thm:orth-cauchy-schwarz
:::

Quindi per $\mathbf{u}$ e $\mathbf{v}$ non nulli il quoziente $\langle \mathbf{u}, \mathbf{v} \rangle / (\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert)$ sta tra $-1$ e $1$, ed è il coseno di un unico [[angle|angolo]] $\theta$ in $[0, \pi]$, come nella @def:angle. Per $f = 1$ e $g = x$ su $[0, 1]$,
$$ \cos \theta = \frac{1/2}{1 \cdot (1/\sqrt3)} = \frac{\sqrt3}{2}, \qquad \theta = 30^\circ . $$
L'angolo tra due funzioni non ha un disegno proprio, ma obbedisce a tutte le leggi degli angoli nel piano, perché due vettori qualsiasi generano uno spazio di dimensione al massimo 2.

::: example ex:orth-make-orthogonal (Rendere un polinomio ortogonale a 1)
Sui polinomi di grado al massimo 2 usiamo il prodotto interno $\langle p, q \rangle = \int_{-1}^{1} p(x) q(x) \, dx$; il ragionamento dell'@ex:orth-functions funziona anche su $[-1, 1]$. Per quale numero $c$ il polinomio $x^2 - c$ è ortogonale alla costante 1? Serve
$$ \langle x^2 - c, 1 \rangle = \int_{-1}^{1} (x^2 - c) \, dx = \tfrac23 - 2c = 0, $$
quindi $c = \tfrac13$. Anche $x^2 - \tfrac13$ è ortogonale a $x$? Il prodotto $x^3 - \tfrac13 x$ è una funzione dispari, quindi il suo integrale su $[-1, 1]$ è 0. E $\langle 1, x \rangle = \int_{-1}^1 x \, dx = 0$. Quindi $1$, $x$ e $x^2 - \tfrac13$ sono ortogonali tra loro. L'@exr:orth-legendre continua questo elenco.
:::

::: pitfall pit:orth-depends-on-product
L'ortogonalità dipende dal prodotto interno. I vettori $\mathbf{u} = (1, 1)$ e $\mathbf{v} = (3, -2)$ hanno $\mathbf{u} \cdot \mathbf{v} = 1$, quindi non sono ortogonali rispetto al prodotto scalare. Per il prodotto pesato con $w_1 = 2$ e $w_2 = 3$, $\langle \mathbf{u}, \mathbf{v} \rangle_w = 2 \cdot 3 + 3 \cdot (-2) = 0$, e lo sono. Prima di dire «ortogonali», di' quale prodotto interno usi.
:::

::: pitfall pit:orth-length-not-additive
Le lunghezze non si sommano: $\lVert \mathbf{u} + \mathbf{v} \rVert$ è al massimo $\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$, con uguaglianza solo quando un vettore è un multiplo non negativo dell'altro. Sono i quadrati delle lunghezze a sommarsi, e solo per vettori ortogonali.
:::

::: check chk:inner-products
1. $\langle \mathbf{u}, \mathbf{v} \rangle = u_1 v_1 + u_1 v_2 + u_2 v_1 + u_2 v_2$ è un prodotto interno su $\mathbb{R}^2$? Prova con $\mathbf{u} = \mathbf{v} = (1, -1)$.
2. Con il prodotto interno @eq:orth-integral su $[0, 1]$, trova la lunghezza di $x^2$.
3. Trova un vettore non nullo ortogonale a $(1, 1)$ rispetto al prodotto pesato con $w_1 = 2$ e $w_2 = 3$.
:::
