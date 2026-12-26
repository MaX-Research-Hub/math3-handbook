---
title: Soluzioni
source: content/A4-rings/05-polynomial-rings/solutions.md
source_hash: "80ac88b7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pring-polynomials
1. In $\mathbb{Z}[x]$ il prodotto è $2 + 9x + 7x^2 + 12x^3$, di grado $3$. In $(\mathbb{Z}/6)[x]$ è $2 + 3x + x^2$, di grado $2$, poiché $12 = 0$ e $9 = 3$. In $(\mathbb{Z}/3)[x]$ è $2 + x^2$, di grado $2$.
2. $1 + 3x$ è un elemento invertibile: $(1 + 3x)(1 - 3x) = 1 - 9x^2 = 1$ in $(\mathbb{Z}/9)[x]$.
3. $x^2 - 2$ sta nel nucleo, poiché $(\sqrt 2)^2 - 2 = 0$. $x - 2$ non ci sta, poiché $\sqrt 2 - 2 \neq 0$.
:::

::: answer chk:pring-division
1. $x^3 + 2x + 5 = (x - 2)(x^2 + 2x + 6) + 17$. Il resto è $f(2) = 8 + 4 + 5 = 17$, come afferma la @prop:pring-factor-theorem.
2. $3x^3 + x = 3x(x^2 + 1) - 2x = 3x(x^2 + 1) + 2x$, quindi $q = 3x$ e $r = 2x$.
3. Le radici sono $2$, $4$, $8$ e $10$, poiché $4$, $16$, $64$ e $100$ sono tutti congrui a $4$ modulo $12$. Allora $x^2 - 4 = (x - 2)(x - 10) = (x - 4)(x - 8)$, poiché entrambi i prodotti valgono $x^2 - 12x + 20 = x^2 + 8$ e $x^2 - 12x + 32 = x^2 + 8$ in $(\mathbb{Z}/12)[x]$, e $8 = -4$.
:::

::: answer chk:pring-several
1. $(x + y)^3 - (x - y)^3 = 6x^2 y + 2y^3$, di grado totale $3$.
2. Sono $10$: $x^3, y^3, z^3$, i sei monomi $x^2 y, x^2 z, y^2 x, y^2 z, z^2 x, z^2 y$ e $xyz$.
3. $x^2 + xy = x(x + y)$ sta in $(x, y)$. $1 + xy$ non ci sta, poiché ogni elemento di $(x, y)$ ha termine noto $0$.
:::

::: answer chk:pring-content
1. $15x^3 - 25x + 10 = 5(3x^3 - 5x + 2)$ e $-8x^2 - 12 = -4(2x^2 + 3)$.
2. Moltiplica per $9$ per ottenere $6x^2 + 4x - 18 = 2(3x^2 + 2x - 9)$. Quindi $\tfrac23 x^2 + \tfrac49 x - 2 = \tfrac29 (3x^2 + 2x - 9)$.
3. In $\mathbb{Q}[x]$ ogni polinomio non nullo è primitivo, poiché $2$ è un elemento invertibile. In $\mathbb{Z}[x]$ non lo è, poiché il suo contenuto è $2$.
:::

::: answer chk:pring-gauss-lemma
1. I contenuti sono $2$ e $5$, quindi per la @prop:pring-content-product il contenuto del prodotto è $10$.
2. Le radici di $8x^2 + 2x - 3$ sono $\tfrac12$ e $-\tfrac34$, quindi $\tfrac14(8x^2 + 2x - 3) = (2x - 1)(x + \tfrac34)$. Moltiplica il secondo fattore per $4$ per eliminare il $\tfrac14$: $8x^2 + 2x - 3 = (2x - 1)(4x + 3)$.
3. In $\mathbb{Z}[x]$ si ha $3x + 6 = 3(x + 2)$ e nessuno dei due fattori è un elemento invertibile, quindi non è irriducibile. In $\mathbb{Q}[x]$ ha grado $1$, quindi è irriducibile.
:::

::: answer chk:pring-ufd
1. $6x^2 - 6 = 2 \cdot 3 \cdot (x - 1)(x + 1)$.
2. $3$ è irriducibile (tipo 1 della @prop:pring-irreducibles), così come $3x + 1$ (tipo 2). $3x = 3 \cdot x$ e $3x + 3 = 3(x + 1)$ non lo sono.
3. Come polinomio in $y$ a coefficienti in $\mathbb{Q}[x]$, $x - y$ ha coefficienti $x$ e $-1$, quindi è primitivo. Ha grado $1$, quindi è irriducibile su $\mathbb{Q}(x)$, e dunque in $\mathbb{Q}[x][y]$ per la @prop:pring-irreducible-over-fraction-field.
:::

::: answer chk:pring-rational-roots
1. I candidati sono $\pm 1$ e $\pm \tfrac12$. Poiché $2x^3 + x^2 - 2x - 1 = (2x + 1)(x^2 - 1)$, le radici sono $1$, $-1$ e $-\tfrac12$.
2. Il polinomio è monico, quindi una radice razionale è un intero che divide $1$. I valori in $1$ e $-1$ sono $3$ e $-1$, quindi non esiste alcuna radice razionale.
3. $\sqrt[3]{5}$ è una radice del polinomio monico $x^3 - 5$. Una radice razionale sarebbe un intero che divide $5$, e nessuno tra $\pm 1$, $\pm 5$ ha cubo $5$.
:::

## Esercizi

::: solution exr:pring-degree-z6
1. $(2x + 1)(3x + 2) = 6x^2 + 7x + 2 = x + 2$, di grado $1 < 1 + 1$. $(3x^2 + 1)(2x + 3) = 6x^3 + 9x^2 + 2x + 3 = 3x^2 + 2x + 3$, di grado $2 < 2 + 1$.
2. $(2x)(3x) = 6x^2 = 0$. Inoltre $(2x + 2)(3x + 3) = 6(x + 1)^2 = 0$.
3. La formula $\deg fg = \deg f + \deg g$ richiede che il prodotto dei coefficienti direttori sia non nullo, quindi richiede un dominio d'integrità. In $\mathbb{Z}/6$ si ha $2 \cdot 3 = 0$.
:::

::: solution exr:pring-divide-monic
1. $x^5 - 3x^3 + 2x + 7 = (x^2 + 2x - 1)(x^3 - 2x^2 + 2x - 6) + 16x + 1$. Il prodotto è $x^5 - 3x^3 - 14x + 6$, e aggiungendo $16x + 1$ si ottiene il dividendo.
2. $x^4 + 1 = (x^2 + 2)(x^2 + 3)$ in $(\mathbb{Z}/5)[x]$, con resto $0$. Quindi $x^4 + 1$ è riducibile su $\mathbb{F}_5$, benché non vi abbia radici: per il piccolo teorema di Fermat si ha $a^4 = 1$ per ogni $a \neq 0$, quindi $a^4 + 1 = 2$, e $0^4 + 1 = 1$.
:::

::: solution exr:pring-content-compute
1. $18x^4 - 12x^2 + 30 = 6(3x^4 - 2x^2 + 5)$. $-14x^3 + 21x - 35 = -7(2x^3 - 3x + 5)$, con il segno scelto in modo che la parte primitiva abbia coefficiente direttore positivo. $20x^3 - 30x^2 + 45x = 5(4x^3 - 6x^2 + 9x)$.
2. Moltiplica per $12$ per ottenere $9x^2 - 6x + 10$, che è primitivo. Quindi $\tfrac34 x^2 - \tfrac12 x + \tfrac56 = \tfrac1{12}(9x^2 - 6x + 10)$.
:::

::: solution exr:pring-rational-roots-find
Per $2x^4 - x^3 - 8x^2 + x + 6$ i candidati sono $\pm 1, \pm 2, \pm 3, \pm 6, \pm \tfrac12, \pm \tfrac32$. Le radici sono $1$, $-1$, $2$ e $-\tfrac32$, e
$$ 2x^4 - x^3 - 8x^2 + x + 6 = (x - 1)(x + 1)(x - 2)(2x + 3) . $$
Per $3x^3 - x^2 + 3x - 1$ i candidati sono $\pm 1, \pm \tfrac13$, e l'unica radice è $\tfrac13$. Raggruppando si ottiene $3x^3 - x^2 + 3x - 1 = (3x - 1)(x^2 + 1)$. Il fattore $x^2 + 1$ è primitivo di grado $2$ e senza radici razionali, quindi è irriducibile. Tutti i fattori sono primitivi di grado $1$ o irriducibili su $\mathbb{Q}$, quindi entrambe le scomposizioni sono in irriducibili per la @prop:pring-irreducibles.
:::

::: solution exr:pring-units-z4
1. $(1 + 2x)^2 = 1 + 4x + 4x^2 = 1$, quindi $1 + 2x$ è l'inverso di sé stesso.
2. Scrivi $f = a_0 + n$ con $n = a_1 x + a_2 x^2$. Tutti i coefficienti di $n^2$ sono multipli di $4$, quindi $n^2 = 0$. Poiché $a_0^2 = 1$, si ha $f = a_0(1 + m)$ con $m = a_0 n$ e $m^2 = 0$. Allora $(1 + m)(1 - m) = 1$, quindi $f$ è un elemento invertibile. I polinomi di questo tipo sono $2 \cdot 2 \cdot 2 = 8$.
3. La @prop:pring-units suppone che $R$ sia un dominio d'integrità, e $\mathbb{Z}/4$ non lo è, poiché $2 \cdot 2 = 0$.
:::

::: solution exr:pring-roots-z15
1. Le radici sono $1$, $4$, $11$ e $14$, poiché $1$, $16$, $121$ e $196$ sono tutti congrui a $1$ modulo $15$. Allora $x^2 - 1 = (x - 1)(x - 14) = (x - 4)(x - 11)$, poiché $x^2 - 15x + 44 = x^2 - 1$ in $(\mathbb{Z}/15)[x]$.
2. $15 \mid a^2 - 1$ esattamente quando $3 \mid a^2 - 1$ e $5 \mid a^2 - 1$, cioè quando $a \equiv \pm 1 \pmod 3$ e $a \equiv \pm 1 \pmod 5$. Le quattro scelte dei segni danno le quattro radici: $1$ è $(1, 1)$, $4$ è $(1, -1)$, $11$ è $(-1, 1)$ e $14$ è $(-1, -1)$.
3. $\mathbb{Z}/15$ non è un dominio d'integrità, poiché $3 \cdot 5 = 0$.
:::

::: solution exr:pring-content-product
1. $fg = 36x^3 + 78x^2 + 54x + 12$, con contenuto $6 = 2 \cdot 3 = \operatorname{cont}(f) \operatorname{cont}(g)$.
2. Per la @prop:pring-content-product, $\operatorname{cont}(f) \operatorname{cont}(g) \sim \operatorname{cont}(fg)$, che è un elemento invertibile. Un divisore di un elemento invertibile è un elemento invertibile, quindi entrambi i contenuti sono elementi invertibili.
3. Sia $p$ un primo, sia $m = \deg g$ e sia $i$ l'indice più piccolo tale che $p \nmid a_i$. Il coefficiente di $x^{i + m}$ in $fg$ è $\sum_k a_k b_{i + m - k}$. I termini con $k < i$ sono divisibili per $p$, i termini con $k > i$ sono $0$, poiché $b_j = 0$ per $j > m$, e il termine con $k = i$ è $a_i b_m = a_i$. Quindi $p$ non divide questo coefficiente.
:::

::: solution exr:pring-x4-plus-1
1. Il polinomio è monico, quindi una radice razionale sarebbe $\pm 1$, e $(\pm 1)^4 + 1 = 2$.
2. Per il punto 1 non esiste alcun fattore di grado $1$ o $3$. Se $x^4 + 1 = GH$ in $\mathbb{Q}[x]$ con due fattori di grado $2$, il punto 1 della @prop:pring-irreducible-over-fraction-field dà $x^4 + 1 = gh$ in $\mathbb{Z}[x]$ con $\deg g = \deg h = 2$. I coefficienti direttori moltiplicati danno $1$, quindi sono entrambi $1$ o entrambi $-1$. In questo secondo caso sostituisci $g$ e $h$ con $-g$ e $-h$.
3. Allora $bd = 1$, $a + c = 0$, $b + d + ac = 0$ e $ad + bc = 0$. Quindi $b = d = \pm 1$, $c = -a$ e $a^2 = b + d = \pm 2$. Nessun intero ha quadrato $2$ o $-2$. Quindi $x^4 + 1$ è irriducibile in $\mathbb{Q}[x]$ e, essendo primitivo, anche in $\mathbb{Z}[x]$.
:::

::: solution exr:pring-two-x
1. Un elemento $2g + xh$ ha termine noto $2g(0)$, che è pari. Viceversa, se $f$ ha termine noto $2c$, allora $f = 2c + x \cdot \tfrac{f - 2c}{x}$ e $\tfrac{f - 2c}{x}$ appartiene a $\mathbb{Z}[x]$.
2. Sia $(2, x) = (d)$. Allora $d \mid 2$, quindi $\deg d = 0$ e $d \in \{\pm 1, \pm 2\}$. Se $d = \pm 1$, allora $1 \in (2, x)$, contro il punto 1. Se $d = \pm 2$, allora $2 \mid x$, il che è falso.
3. L'applicazione $f \mapsto f(0) \bmod 2$ è un omomorfismo suriettivo da $\mathbb{Z}[x]$ su $\mathbb{F}_2$, e per il punto 1 il suo nucleo è $(2, x)$. Per il @thm:rquo-first-isomorphism, $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$, che è un campo, quindi $(2, x)$ è massimale (@thm:rquo-prime-maximal).
:::

::: solution exr:pring-evaluation-kernel
1. Dividi per il polinomio monico $x - 3$: $f = (x - 3)q + f(3)$. Quindi $f(3) = 0$ esattamente quando $x - 3$ divide $f$, e il nucleo è $(x - 3)$. L'immagine è $\mathbb{Z}$, che non è un campo.
2. Dividi per $x^2 + 1$: $f = (x^2 + 1)q + a + bx$ con $a, b \in \mathbb{Z}$, e $f(i) = a + bi$. Questo è $0$ esattamente quando $a = b = 0$, quindi il nucleo è $(x^2 + 1)$. L'immagine è $\mathbb{Z}[i]$, che non è un campo, poiché $2$ non ha inverso.
3. Dividi per $x^2 - 2$: $f(\sqrt 2) = a + b\sqrt 2$ con $a, b \in \mathbb{Q}$. Se $b \neq 0$, allora $\sqrt 2 = -a/b$ è razionale, il che è falso. Quindi $f(\sqrt 2) = 0$ esattamente quando $a = b = 0$, e il nucleo è $(x^2 - 2)$. L'immagine $\{a + b\sqrt 2\}$ è un campo, poiché $x^2 - 2$ è irriducibile su $\mathbb{Q}$, quindi il nucleo è massimale (@cor:ufd-polynomial-field).
:::

::: solution exr:pring-gauss-proof
Il coefficiente di $x^{i + j}$ in $fg$ è $\sum_k a_k b_{i + j - k}$. Per $k < i$ si ha $p \mid a_k$. Per $k > i$ l'indice $i + j - k$ è minore di $j$, quindi $p \mid b_{i + j - k}$. Il termine rimanente è $a_i b_j$, e $p \nmid a_i b_j$ per il lemma di Euclide, poiché $p$ è primo. Quindi $p$ non divide la somma. La dimostrazione usa il fatto che $p$ è un elemento primo. La dimostrazione della @sec:pring-gauss-lemma usa la stessa proprietà nella forma secondo cui $\mathbb{Z}/(p)$ è un dominio d'integrità. Il ragionamento qui sopra è la dimostrazione che $(\mathbb{Z}/(p))[x]$ è un dominio d'integrità, letta con i termini di minimo grado al posto dei termini direttori.
:::

::: solution exr:pring-ufd-proof
1. Il lemma di Gauss entra in gioco in tre punti. La @prop:pring-content-product mostra che una costante prima è prima in $\mathbb{Z}[x]$. Il @lem:pring-divides-primitive riporta una divisione in $\mathbb{Q}[x]$ a $\mathbb{Z}[x]$. La @prop:pring-irreducible-over-fraction-field mette in corrispondenza gli elementi irriducibili di $\mathbb{Z}[x]$ di grado positivo con quelli di $\mathbb{Q}[x]$. L'esistenza delle scomposizioni usa solo il grado e il contenuto.
2. Come polinomio in $y$ a coefficienti in $R = F[x]$, $y^2 - x^3$ è monico, quindi primitivo. Ha grado $2$ in $y$, quindi è riducibile su $K = F(x)$ solo se ha una radice $r$ in $K$. Per il @cor:pring-rational-roots, $r \in F[x]$, e $r^2 = x^3$ dà $2 \deg r = 3$, il che è impossibile. Quindi $y^2 - x^3$ è irriducibile su $K$, e in $F[x][y]$ per la @prop:pring-irreducible-over-fraction-field.
3. $x^3 y - x y^3 = xy(x^2 - y^2) = x \cdot y \cdot (x - y)(x + y)$. Ciascun fattore ha grado totale $1$, quindi in una scomposizione un fattore ha grado totale $0$, cioè una costante non nulla, che è un elemento invertibile. Quindi ogni fattore è irriducibile.
:::

::: solution exr:pring-pid-field
1. L'applicazione $f \mapsto f(0)$ è un omomorfismo suriettivo da $R[x]$ su $R$. La divisione per il polinomio monico $x$ dà $f = xq + f(0)$, quindi il suo nucleo è $(x)$, e per il @thm:rquo-first-isomorphism si ha $R[x]/(x) \cong R$.
2. Poiché $R$ è un dominio d'integrità, $(x)$ è un ideale primo (@thm:rquo-prime-maximal), quindi $x$ è un elemento primo (@prop:ufd-prime-ideal) e dunque irriducibile. In un dominio a ideali principali, la @prop:ufd-pid-irreducible-maximal afferma che $(x)$ è massimale. Quindi $R \cong R[x]/(x)$ è un campo.
3. Se $R$ è un campo, $R[x]$ è un dominio a ideali principali per il @cor:ufd-polynomial-field. Il punto 2 dà il viceversa.
4. Prendi $(a, x)$. Sia $(a, x) = (d)$. Allora $d \mid a$, quindi $\deg d = 0$ e $d \in R$. Inoltre $d \mid x$, quindi $x = d h$, e confrontando i coefficienti direttori si vede che $d$ è un elemento invertibile. Quindi $1 \in (a, x)$, diciamo $1 = ag + xh$. I termini noti danno $1 = a g(0)$, quindi $a$ è un elemento invertibile, contro la scelta di $a$.
:::

::: solution exr:pring-nilpotent-units
1. Sia $a^N = 0$. Allora $(1 + a)(1 - a + a^2 - \cdots + (-a)^{N - 1}) = 1 - (-a)^N = 1$.
2. In un anello commutativo, una somma di elementi nilpotenti è nilpotente: se $u^s = 0$ e $v^t = 0$, ogni termine di $(u + v)^{s + t}$ secondo il teorema del binomio contiene $u^s$ o $v^t$. Quindi $h = a_1 x + \dots + a_n x^n$ è nilpotente in $R[x]$. Allora $f = a_0(1 + a_0^{-1} h)$, e $a_0^{-1} h$ è nilpotente, quindi $f$ è un elemento invertibile per il punto 1.
3. Sia $g = b_0 + \dots + b_m x^m$ con $fg = 1$, e sia $n \geq 1$. I termini noti danno $a_0 b_0 = 1$. Per $0 \leq r \leq m$, il coefficiente di $x^{n + m - r}$ in $fg$ è $0$, poiché $n + m - r \geq n \geq 1$:
$$ a_n b_{m - r} + a_{n - 1} b_{m - r + 1} + \dots + a_{n - r} b_m = 0 , $$
con $a_k = 0$ per $k < 0$. Moltiplica per $a_n^r$. Per induzione ogni termine $a_n^r b_{m - s}$ con $s < r$ è $a_n^{r - s - 1} (a_n^{s + 1} b_{m - s}) = 0$. Quindi $a_n^{r + 1} b_{m - r} = 0$. Per $r = m$ si ottiene $a_n^{m + 1} b_0 = 0$, e $b_0$ è un elemento invertibile, quindi $a_n^{m + 1} = 0$. Allora $f - a_n x^n$ è la somma di un elemento invertibile e di un elemento nilpotente, quindi è un elemento invertibile, di grado minore di $n$. Per induzione su $n$, i suoi coefficienti $a_1, \dots, a_{n - 1}$ sono nilpotenti.
4. In $\mathbb{Z}/4$ gli elementi invertibili sono $1$ e $3$, e gli elementi nilpotenti sono $0$ e $2$. Questo dà gli elementi invertibili della soluzione dell'@exr:pring-units-z4.
:::

::: solution exr:pring-gauss-art42
1. Siano $f$ e $g$ monici in $\mathbb{Q}[x]$ con $fg \in \mathbb{Z}[x]$. Scrivi $f = c f_1$ e $g = d g_1$ con $c, d \in \mathbb{Q}$ e $f_1$, $g_1$ primitivi in $\mathbb{Z}[x]$ (@prop:pring-content-fraction). Allora $fg = cd \, f_1 g_1$, e $f_1 g_1$ è primitivo per il @thm:pring-gauss-lemma. Inoltre $fg$ è monico, quindi è primitivo. L'unicità nella @prop:pring-content-fraction dà $cd = \pm 1$. Siano $\alpha$ e $\beta$ i coefficienti direttori di $f_1$ e $g_1$. Allora $c \alpha = 1$ e $d \beta = 1$, quindi $\alpha \beta = \pm 1$. Entrambi valgono allora $\pm 1$, quindi $c = \pm 1$ e $d = \pm 1$, e $f = \pm f_1$ e $g = \pm g_1$ appartengono a $\mathbb{Z}[x]$.
2. Sia $f$ monico in $\mathbb{Z}[x]$ con $f = GH$ in $\mathbb{Q}[x]$. Dividi $G$ per il suo coefficiente direttore e moltiplica $H$ per esso, così che $G$ e $H$ siano monici. L'enunciato di Gauss dà $G, H \in \mathbb{Z}[x]$. Questo è il punto 1 della @prop:pring-irreducible-over-fraction-field per $f$ monico, e il punto 2 ne segue come nel testo. Per un $f$ primitivo non monico l'enunciato di Gauss non si applica direttamente, ed è necessario il contenuto.
3. In sintesi, Gauss prende un primo $p$ che divide un denominatore, e le più alte potenze di $p$ nei denominatori di ciascun fattore. Trova poi un coefficiente del prodotto il cui denominatore conserva il prodotto di queste due potenze. Eliminati i denominatori, si arriva al ragionamento con l'indice minimo della soluzione dell'@exr:pring-gauss-proof.
:::

::: solution exr:pring-lagrange
1. Gauss divide la congruenza per $x - a$ per una radice $a$, e mostra che ogni altra radice $b$ è una radice del quoziente, poiché $(b - a) q(b) \equiv 0$ e $p \nmid b - a$ danno $p \mid q(b)$. Questa è la dimostrazione del @thm:pring-roots, con il dominio $\mathbb{F}_p$ scritto in termini di congruenze.
2. Dividi l'@eq:pring-fermat-product per $x$: $x^{p - 1} - 1 = \prod_{a \neq 0} (x - a)$ in $\mathbb{F}_p[x]$. I termini noti danno $-1 = (-1)^{p - 1} (p - 1)!$. Per $p$ dispari, $(-1)^{p - 1} = 1$, quindi $(p - 1)! \equiv -1 \pmod p$. Per $p = 2$, $1! = 1 \equiv -1 \pmod 2$.
3. Il polinomio $x^2 - 1$ ha le quattro radici $1, 3, 5, 7$ modulo $8$ e le quattro radici $1, 4, 11, 14$ modulo $15$. Il passo che non funziona è la cancellazione: modulo $8$ si ha $(3 - 1)(3 + 1) = 8 \equiv 0$, ma né $2$ né $4$ valgono $0$.
:::

::: solution exr:pring-content-compute-go
1. Costruisci le coppie con `New` e coefficienti casuali, moltiplica con `Mul` e confronta `Content` del prodotto con il prodotto dei due contenuti. Il test `TestGaussLemma` del pacchetto fa questo, e la verifica regge in ogni caso.
2. In un esperimento con 200000 polinomi per ogni $N$, le frazioni di polinomi primitivi erano circa $0{,}958$ per $N = 10$, $0{,}963$ per $N = 100$ e $0{,}964$ per $N = 1000$. Per $N$ piccolo i coefficienti sono più spesso piccoli e condividono un fattore, e la frazione tende al limite al crescere di $N$.
3. Le radici sono $\tfrac{k + 1}{k}$ per $k = 1, \dots, 8$, cioè $\tfrac98, \tfrac87, \dots, \tfrac32, 2$. Qui $a_0 = 9!$ ha $160$ divisori positivi e $a_8 = 8!$ ne ha $96$, quindi la ricerca verifica al più $2 \cdot 160 \cdot 96 = 30720$ frazioni, e meno di queste dopo il criterio del massimo comune divisore.
:::
