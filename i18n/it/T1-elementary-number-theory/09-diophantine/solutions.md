---
title: Soluzioni
source: content/T1-elementary-number-theory/09-diophantine/solutions.md
source_hash: "59b03da4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dio-methods
1. Dividi per 3 per ottenere $3x + 5y = 7$. Una soluzione è $(-1, 2)$, quindi tutte le soluzioni sono $(x, y) = (-1 + 5t, 2 - 3t)$ con $t \in \mathbb{Z}$.
2. Scrivi $(x - y)(x + y) = 24$ con tutti e due i fattori della stessa parità, quindi tutti e due pari. Le coppie $(2, 12)$ e $(4, 6)$ danno $(x, y) = (7, 5)$ e $(5, 1)$.
3. Modulo 3 l'equazione diventa $x^2 \equiv 2$, ma i quadrati modulo 3 sono 0 e 1.
:::

::: answer chk:dio-pythagoras
1. $2mn = 20$ e $m^2 - n^2 = 21$ danno $(m, n) = (5, 2)$, e $m^2 + n^2 = 29$.
2. $(3, 4, 5)$, $(5, 12, 13)$, $(15, 8, 17)$, $(7, 24, 25)$, $(21, 20, 29)$, $(35, 12, 37)$ e $(9, 40, 41)$.
3. La retta per $(-1, 0)$ e $(x, y)$ ha pendenza $t = y/(x + 1) = (12/13)/(18/13) = 2/3$.
:::

::: answer chk:dio-descent
1. Sviluppando: $\sqrt 2 (p - q) = 2q - p$ equivale a $\sqrt 2 p + p = 2q + \sqrt 2 q$, cioè $p(\sqrt 2 + 1) = q(2 + \sqrt 2) = q\sqrt 2(\sqrt 2 + 1)$. Questo vale poiché $p = q\sqrt 2$.
2. $(24/5)^2 + (35/12)^2 = (82944 + 30625)/3600 = 113569/3600 = (337/60)^2$, e l'area è $\frac12 \cdot \frac{24}{5} \cdot \frac{35}{12} = 7$.
3. Ogni $n \geq 3$ è divisibile per 4 oppure per un primo dispari $p$. Nel primo caso si applica la @prop:dio-flt4. Nel secondo, una soluzione per $n$ dà una soluzione $(x^{n/p}, y^{n/p}, z^{n/p})$ per $p$.
:::

::: answer chk:dio-conics
1. Poni $x = 1 + s$, $y = 1 + ts$. Allora $(1 + s)^2 + (1 + ts)^2 = 2$ dà $s\bigl((1 + t^2)s + 2 + 2t\bigr) = 0$, quindi $s = -(2 + 2t)/(1 + t^2)$. Per $t = 0$ ottieni $(-1, 1)$, e per $t = 2$ ottieni $(-1/5, -7/5)$.
2. No. Qui $-ab = -1$ dovrebbe essere un quadrato modulo 7, e non lo è, poiché $7 \equiv 3 \pmod 4$.
3. Se hanno lo stesso segno, $ax^2 + by^2 + cz^2$ è una somma di termini di uno stesso segno, che si annulla solo quando $x = y = z = 0$.
:::

::: answer chk:dio-cubic
1. $(1 + \sqrt{-2})^3 = (1 - 6) + (3 - 2)\sqrt{-2} = -5 + \sqrt{-2}$. Quindi $y = -5$, e $x = N(1 + \sqrt{-2}) = 3$: infatti $25 = 27 - 2$.
2. Se $x$ è pari, allora $x^3 + 7 \equiv 3 \pmod 4$, ma i quadrati sono 0 o 1 modulo 4.
3. Un numero dispari è un prodotto di primi dispari. Se tutti fossero $\equiv 1 \pmod 4$, il prodotto sarebbe $\equiv 1 \pmod 4$.
:::

::: answer chk:dio-flt
1. Se $x^6 + y^6 = z^6$, allora $(x^2)^3 + (y^2)^3 = (z^2)^3$.
2. Poiché $1 + \zeta + \zeta^2 = 0$ e $\zeta^3 = 1$, $x^3 + y^3 = (x + y)(x + \zeta y)(x + \zeta^2 y)$.
3. I multipli di 4: $n = 4, 8, 12, 16, 20$.
:::

## Esercizi

::: solution exr:dio-factor
$(x - y)(x + y) = 45$ con $x - y < x + y$ e tutti e due dispari. Le coppie $(1, 45)$, $(3, 15)$, $(5, 9)$ danno $(23, 22)$, $(9, 6)$ e $(7, 2)$.

La seconda equazione è $(x - 3)(y - 2) = 6$. Tutti e due i fattori negativi richiederebbero $y - 2 \leq -3$, quindi $y < 0$. Le coppie positive $(1, 6)$, $(2, 3)$, $(3, 2)$, $(6, 1)$ danno $(4, 8)$, $(5, 5)$, $(6, 4)$ e $(9, 3)$.
:::

::: solution exr:dio-leg
Scrivi $144 = (c - b)(c + b)$ con tutti e due i fattori pari e $c - b < 12$. I valori $c - b = 2, 4, 6, 8$ danno $(12, 35, 37)$, $(12, 16, 20)$, $(12, 9, 15)$ e $(12, 5, 13)$.

Per 15, $225 = (c - b)(c + b)$ con $c - b \in \{1, 3, 5, 9\}$ dà $(15, 112, 113)$, $(15, 36, 39)$, $(15, 20, 25)$ e $(15, 8, 17)$. Solo la prima e l'ultima sono primitive.
:::

::: solution exr:dio-4n3
I quadrati modulo 4 sono 0 e 1, quindi $x^2 + y^2 \in \{0, 1, 2\}$ modulo 4. I quadrati modulo 8 sono 0, 1 e 4, e nessuna somma di tre di questi è congrua a $7 \pmod 8$.
:::

::: solution exr:dio-cubes-mod-9
Modulo 9 ogni cubo è $0$, $1$ oppure $-1$: se $x = 3k \pm 1$, allora $x^3 = 27k^3 \pm 27k^2 + 9k \pm 1$. Una somma di tre valori di questo tipo è compresa tra $-3$ e $3$, e nessuno di questi è $\equiv \pm 4 \pmod 9$.
:::

::: solution exr:dio-hyp-leg
Per il @thm:dio-pythagorean, $c - b = (m - n)^2 = 1$, quindi $m = n + 1$. Le terne sono $(2n + 1, 2n^2 + 2n, 2n^2 + 2n + 1)$ per $n \geq 1$, per esempio $(3, 4, 5)$, $(5, 12, 13)$ e $(7, 24, 25)$.

Se $c - a = 2$, allora $b^2 = (c - a)(c + a) = 4(a + 1)$. Quindi $b = 2t$, $a = t^2 - 1$ e $c = t^2 + 1$ con $t \geq 2$. Se $t$ è dispari, tutti e tre sono pari. Se $t$ è pari, $a$ e $c$ sono dispari e $\gcd(a, c)$ divide 2, quindi la terna è primitiva. Per esempio $t = 4$ dà $(15, 8, 17)$.
:::

::: solution exr:dio-sum-cube
$(a + bi)^3 = (a^3 - 3ab^2) + (3a^2 b - b^3)i$, e passando alle norme si ha $x^2 + y^2 = (a^2 + b^2)^3$ per $x = a^3 - 3ab^2$, $y = 3a^2 b - b^3$. Poni $b = 1$ e $a \geq 2$ pari. Allora $x = a(a^2 - 3) > 0$ e $y = 3a^2 - 1 > 0$. Un primo che divide $x$ e $y$ non divide $a$, poiché $y \equiv -1 \pmod a$. Quindi divide $3(a^2 - 3) - (3a^2 - 1) = -8$, ma $y$ è dispari. Quindi $\gcd(x, y) = 1$. Per $a = 2$ e $a = 4$ si ottengono $2^2 + 11^2 = 5^3$ e $52^2 + 47^2 = 17^3$.
:::

::: solution exr:dio-ellipse-points
La retta $y = t(x + 1)$ interseca l'ellisse dove $(x + 1)\bigl((x - 1) + 3t^2(x + 1)\bigr) = 0$. Quindi i punti razionali sono $(-1, 0)$ e
$$
\left( \frac{1 - 3t^2}{1 + 3t^2}, \frac{2t}{1 + 3t^2} \right), \qquad t \in \mathbb{Q} .
$$
La retta verticale $x = -1$ è tangente e non dà nessun punto nuovo. Per $t = 1$ il punto è $(-1/2, 1/2)$, e $1/4 + 3/4 = 1$.
:::

::: solution exr:dio-congruent
$3^2 + 4^2 = 5^2$ e l'area è 6. $(3/2)^2 + (20/3)^2 = 1681/36 = (41/6)^2$ e l'area è 5. Il terzo triangolo è nel @chk:dio-descent.

Se un triangolo rettangolo con lati razionali ha area $n$, moltiplicando i suoi lati per un razionale $k$ si ottiene un triangolo di area $nk^2$. Moltiplicando per $1/k$ si torna al punto di partenza. Quindi $n$ e $nk^2$ sono tutti e due congruenti o tutti e due non congruenti. I numeri 1, 4 e 9 sono quadrati, quindi non sono congruenti per il @thm:dio-right-triangle.
:::

::: solution exr:dio-legendre-apply
Per $x^2 + y^2 - 13z^2$ le condizioni modulo 1 valgono sempre, e $-1 \equiv 5^2 \pmod{13}$. Quindi esiste una soluzione: $(2, 3, 1)$.

Per $x^2 + y^2 - 7z^2$, $-1$ non è un quadrato modulo 7, quindi non esiste nessuna soluzione non nulla (@chk:dio-conics).

Per $x^2 + 2y^2 - 11z^2$ occorre che $11$ sia un quadrato modulo 2, il che avviene, e che $-2 \equiv 9 = 3^2 \pmod{11}$. Una soluzione è $(3, 1, 1)$.
:::

::: solution exr:dio-rational-slope
La retta $y = t(x + 1)$ dà $(x + 1)\bigl((x - 1) - 2t^2(x + 1)\bigr) = 0$. Quindi i punti razionali sono $(-1, 0)$ e
$$
x = \frac{1 + 2t^2}{1 - 2t^2}, \qquad y = \frac{2t}{1 - 2t^2},
$$
dove $1 - 2t^2 \neq 0$ per ogni $t$ razionale. Con $t = p/q$ ottieni $x = (q^2 + 2p^2)/(q^2 - 2p^2)$ e $y = 2pq/(q^2 - 2p^2)$, interi quando $q^2 - 2p^2 = \pm 1$. Per $t = 2/3$, $q^2 - 2p^2 = 1$ e il punto è $(17, 12)$. Per $t = 5/7$, $q^2 - 2p^2 = -1$ e il punto è $(-99, -70)$.
:::

::: solution exr:dio-three-z
Sia $(x, y, z)$ una soluzione diversa da $(0, 0, 0)$. Allora $z \neq 0$, poiché $x^2 + y^2 = 0$ impone $x = y = 0$. Modulo 3, $x^2 + y^2 \equiv 0$. I quadrati modulo 3 sono 0 e 1, quindi $3 \mid x$ e $3 \mid y$. Allora $9 \mid 3z^2$, quindi $3 \mid z$, e $(x/3, y/3, z/3)$ è una soluzione con un $|z| > 0$ più piccolo. Per la @prop:dio-descent con $h = |z|$, una soluzione di questo tipo non esiste.
:::

::: solution exr:dio-cube-plus-one
Scrivi l'equazione come $x^3 = y^2 + 1$. Se $y$ è dispari, allora $x$ è pari e $8 \mid x^3$, ma $y^2 + 1 \equiv 2 \pmod 4$. Quindi $y$ è pari. In $\mathbb{Z}[i]$, $(y + i)(y - i) = x^3$. Un divisore comune divide $2i = -i(1 + i)^2$. Se $1 + i$ dividesse $y + i$, allora 2 dividerebbe la norma $y^2 + 1$, che è dispari. Quindi i fattori sono coprimi, e $y + i$ è un cubo per un elemento invertibile. Gli elementi invertibili $\pm 1$, $\pm i$ sono cubi, quindi $y + i = (a + bi)^3$. Il coefficiente di $i$ dà $b(3a^2 - b^2) = 1$. Se $b = 1$, allora $3a^2 = 2$, impossibile. Se $b = -1$, allora $a = 0$, quindi $y = a^3 - 3ab^2 = 0$ e $x = 1$.
:::

::: solution exr:dio-berggren
1. Sostituisci: $B(a, -b, c) = (a - 2b + 2c, 2a - b + 2c, 2a - 2b + 3c) = A(a, b, c)$, e analogamente per $C$. Sviluppando $B(a', b', c')$ ottieni $(a, b, c)$.
2. Sviluppando ottieni $a'^2 + b'^2 - c'^2 = a^2 + b^2 - c^2 = 0$. Poiché $c < a + b$, $c' = 3c - 2(a + b) < c$. Poiché $(a + b)^2 = c^2 + 2ab \leq 2c^2$, $a + b \leq \sqrt 2 c < \frac32 c$, quindi $c' > 0$.
3. $a' \equiv a \pmod 2$, quindi $a'$ è dispari. Le applicazioni hanno inverse a coefficienti interi, quindi $\gcd(a', b', c') = \gcd(a, b, c) = 1$. Se $b' = 0$, allora $|a'| = c' = 1$, e $B(\pm 1, 0, 1)$ è $(3, 4, 5)$ oppure $(1, 0, 1)$, tutti e due esclusi. Se $a' < 0$ e $b' < 0$, allora $|a'| + |b'| = 4c - 3(a + b)$. Poiché $a'^2 + b'^2 = c'^2$, questa somma è almeno $c' = 3c - 2(a + b)$, e quindi $c \geq a + b$, una contraddizione.
4. Per la parte 3, $(a, b, c)$ è $B(a', b', c')$, $A(a', -b', c')$ oppure $C(-a', b', c')$, a seconda dei segni di $a'$ e $b'$. Il genitore ha componenti positive, prima componente dispari e un'ipotenusa più piccola. Ripetendo, si raggiunge una terna senza genitore, che può essere solo $(3, 4, 5)$. Quindi ogni terna appartiene all'albero. Il genitore e l'applicazione sono determinati dai segni di $a'$ e $b'$, quindi il percorso da $(3, 4, 5)$ è unico e ogni terna appare una sola volta.
:::

::: solution exr:dio-sqrt-minus-two
La divisione è nella @sec:dio-cubic: $N(\rho) \leq \frac34 N(\beta) < N(\beta)$. Quindi l'algoritmo di Euclide termina, e l'ultimo resto non nullo $\delta$ è un massimo comune divisore con $\delta = \mu\alpha + \nu\beta$. Se un primo $\pi$ divide $\alpha\beta$ ma non $\alpha$, allora $1 = \mu\alpha + \nu\pi$ a meno di un elemento invertibile, e $\pi$ divide $\beta = \mu\alpha\beta + \nu\pi\beta$. La fattorizzazione unica segue come per $\mathbb{Z}$, per induzione sulla norma. Infine, se $\alpha\beta = \gamma^3$ con $\alpha$, $\beta$ coprimi, ogni primo di $\gamma$ divide solo uno tra $\alpha$, $\beta$, quindi l'esponente di ogni primo in $\alpha$ è un multiplo di 3. Quindi $\alpha = \pm \kappa^3$ per qualche $\kappa$, e $\pm 1 = (\pm 1)^3$.
:::

::: solution exr:dio-catalan
Mihăilescu ha dimostrato che $x^a - y^b = 1$ in interi $x, y, a, b \geq 2$ ha l'unica soluzione $3^2 - 2^3 = 1$. Se $b = 2$, l'equazione è $x^a = y^2 + 1$, che Lebesgue risolse in $\mathbb{Z}[i]$ come nell'@exr:dio-cube-plus-one. Se $a = 2$, è $x^2 = y^b + 1$, che si scompone come $(x - 1)(x + 1) = y^b$ e fu risolto nel 1965. Per due esponenti primi dispari $p$ e $q$, Mihăilescu lavorò nel campo ciclotomico delle radici $p$-esime dell'unità. Usò il teorema di Stickelberger sul suo gruppo delle classi e dimostrò prima che $p^{q - 1} \equiv 1 \pmod{q^2}$ e $q^{p - 1} \equiv 1 \pmod{p^2}$ [@mihailescu2004].
:::

::: solution exr:dio-wiles
Wiles dimostrò che ogni curva ellittica semistabile su $\mathbb{Q}$ è modulare [@wiles1995]. Se $a^p + b^p = c^p$ con $p \geq 5$ primo, la curva di Frey $y^2 = x(x - a^p)(x + b^p)$ è semistabile dopo un'opportuna scelta di segni e ordine. Ribet dimostrò che non può essere modulare, quindi non esiste nessuna soluzione. La dimostrazione di Wiles confronta un anello di deformazioni di rappresentazioni di Galois con un anello di Hecke. Un passaggio di questo confronto aveva una lacuna. L'articolo di Taylor e Wiles dimostra che gli anelli di Hecke possiedono la proprietà algebrica necessaria, e questo colma la lacuna [@taylorwiles1995].
:::

::: solution exr:dio-mordell-table
Per $|x| \leq 10^4$ l'elenco è vuoto per 42 dei 100 valori di $k$. Il valore con più punti è $k = 17$: sedici punti, con $x = -2, -1, 2, 4, 8, 43, 52, 5234$ e tutti e due i segni di $y$. Il valore più grande di $x$ è $8158$, per $k = 24$: $8158^3 + 24 = 736844^2$. La ricerca non può dimostrare che dove l'elenco è vuoto non ci siano soluzioni.
:::
