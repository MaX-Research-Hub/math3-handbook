---
title: Il discriminante
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/02-qf-discriminant.md
source_hash: "33d5f6f3"
translator: agent
reviewed_by: ""
---

Il numero $b^2 - 4ac$ sta sotto la radice quadrata nella formula risolutiva. Se è negativo, la radice non esiste e la formula non dà nulla. Se vale 0, il segno $\pm$ aggiunge e toglie 0. Quindi è proprio questo numero a decidere quante radici ci sono.

::: definition def:qf-discriminant (Discriminante)
Il **discriminante** del polinomio di secondo grado $ax^2 + bx + c$ e dell'equazione $ax^2 + bx + c = 0$ è il numero
$$ D = b^2 - 4ac. $$
:::

La parola viene da un verbo latino che significa «distinguere»: il discriminante distingue i tre casi. Alcuni libri scrivono $\Delta$ (la delta greca maiuscola) al posto di $D$.

## Due radici, una radice o nessuna

::: theorem thm:qf-discriminant (Il numero delle radici)
Sia $a \ne 0$ e sia $D = b^2 - 4ac$ il discriminante di $ax^2 + bx + c = 0$.

1. Se $D > 0$, l'equazione ha esattamente due radici distinte, $\frac{-b + \sqrt{D}}{2a}$ e $\frac{-b - \sqrt{D}}{2a}$.
2. Se $D = 0$, l'equazione ha esattamente una radice, $-\frac{b}{2a}$.
3. Se $D < 0$, l'equazione non ha radici.
:::

::: proof
Per la @prop:cs-equivalent l'equazione ha le stesse soluzioni di $\left(x + \frac{b}{2a}\right)^2 = \frac{D}{4a^2}$. Il denominatore $4a^2$ è positivo, perché $a \ne 0$. Quindi $\frac{D}{4a^2}$ ha lo stesso segno di $D$. Ora la @prop:cs-shifted-square con $h = \frac{b}{2a}$ e $k = \frac{D}{4a^2}$ dà i tre casi.

Se $D > 0$, allora $k > 0$ e ci sono esattamente due soluzioni. Il @thm:qf-formula le dà. Sono distinte, perché differiscono di $\frac{2\sqrt{D}}{2a} = \frac{\sqrt{D}}{a} \ne 0$.

Se $D = 0$, allora $k = 0$ e l'unica soluzione è $x = -h = -\frac{b}{2a}$.

Se $D < 0$, allora $k < 0$ e non c'è soluzione.
:::

::: example ex:qf-count
Quante radici ha ciascuna equazione? Non risolverle.

(a) $2x^2 - 7x + 3 = 0$: $D = 49 - 24 = 25 > 0$. Due radici.

(b) $x^2 - 6x + 9 = 0$: $D = 36 - 36 = 0$. Una radice, $x = 3$.

(c) $x^2 + x + 1 = 0$: $D = 1 - 4 = -3 < 0$. Nessuna radice.

(d) $3x^2 + 5x - 7 = 0$: $D = 25 + 84 = 109 > 0$. Due radici.
:::

Nel caso (d) non abbiamo calcolato $\sqrt{109}$. Basta dare un'occhiata ai segni: quando $a$ e $c$ hanno segni opposti, $-4ac$ è positivo, quindi $D = b^2 - 4ac > 0$. Ogni equazione in cui $a$ e $c$ hanno segni opposti ha due radici. La @fig:qf-three-cases mostra i tre casi con i grafici.

::: figure fig:qf-three-cases {fig=s15-qf-three-cases width=1}
Tre grafici con $a = 1$ e $b = -4$. (a) $y = x^2 - 4x + 3$, con $D = 4 > 0$, interseca l'asse $x$ due volte, in 1 e 3. (b) $y = x^2 - 4x + 4$, con $D = 0$, lo tocca una volta, in 2. (c) $y = x^2 - 4x + 5$, con $D = -4 < 0$, resta sopra di esso.
:::

Le radici di $ax^2 + bx + c = 0$ sono i numeri in cui il grafico di $y = ax^2 + bx + c$ incontra l'asse $x$. Il Capitolo 9 spiega perché il grafico ha questa forma. Qui basta sapere che una «tazza» può intersecare una retta due volte, toccarla una volta o non toccarla affatto.

::: pitfall pit:qf-minus-square
Il discriminante contiene $b^2$, e $b^2$ non è mai negativo. Con $b = -4$ si ha $b^2 = (-4)^2 = 16$, non $-16$. Sulla calcolatrice, $-4^2$ spesso significa $-(4^2) = -16$, quindi scrivi $(-4)^2$ con le parentesi.
:::

::: pitfall pit:qf-negative-c
Quando $c$ è negativo, $-4ac$ cambia segno. Per $x^2 + 2x - 3 = 0$: $D = 4 - 4 \cdot 1 \cdot (-3) = 4 + 12 = 16$. Il valore sbagliato $4 - 12 = -8$ direbbe che non c'è nessuna radice, invece $x = 1$ è una radice.
:::

## La radice doppia

Quando $D = 0$, la forma del quadrato completo del Capitolo 7 ha $k = -\frac{D}{4a} = 0$. Quindi
$$ ax^2 + bx + c = a\left(x + \frac{b}{2a}\right)^2 = a(x - r)^2, \quad\text{con}\quad r = -\frac{b}{2a}. $$
Il polinomio è $a$ volte un quadrato. Il fattore $x - r$ compare due volte.

::: definition def:qf-double-root (Radice doppia)
Se $ax^2 + bx + c = a(x - r)^2$ con $a \ne 0$, allora $r$ è una **radice doppia** del polinomio e dell'equazione $ax^2 + bx + c = 0$.
:::

Quindi un'equazione di secondo grado ha una radice doppia esattamente quando il suo discriminante vale 0. Per esempio, $4x^2 - 12x + 9 = (2x - 3)^2 = 4\left(x - \frac{3}{2}\right)^2$ ha la radice doppia $\frac{3}{2}$, e $D = 144 - 144 = 0$.

Perché «doppia»? Cambia un po' il termine noto. L'equazione $x^2 - 6x + 9 = 0$ ha la radice doppia 3. L'equazione $x^2 - 6x + 8.99 = 0$ ha le due radici $3 \pm 0.1$, cioè 2.9 e 3.1. Man mano che il termine noto cresce fino a 9, le due radici si avvicinano e si incontrano in 3. In un certo senso la radice doppia è fatta di due radici nello stesso punto. Il Capitolo 11 conta una radice doppia due volte, e il Capitolo 12 usa le radici doppie per trovare le rette tangenti (@def:sys-tangent).

## Simmetria delle due radici

La formula scrive le due radici come
$$ x = -\frac{b}{2a} \pm \frac{\sqrt{D}}{2a}. $$
Quindi le radici stanno sui due lati del numero $-\frac{b}{2a}$, alla stessa distanza $\frac{\sqrt{D}}{2|a|}$ da esso (@fig:qf-symmetric). Il numero $-\frac{b}{2a}$ è la media delle due radici. Quando $D$ si riduce a 0, la distanza si riduce a 0 e le due radici si incontrano nella radice doppia.

::: figure fig:qf-symmetric {fig=s15-qf-symmetric width=0.85}
Le due radici sulla retta dei numeri. Entrambe distano $\frac{\sqrt{D}}{2|a|}$ dal centro $-\frac{b}{2a}$, una su ciascun lato. La loro media è $-\frac{b}{2a}$.
:::

Per $2x^2 + 3x - 1 = 0$ il centro è $-\frac{3}{4}$ e la distanza è $\frac{\sqrt{17}}{4} \approx 1.03$. Le radici sono $-0.75 + 1.03 = 0.28$ e $-0.75 - 1.03 = -1.78$.

## Equazioni con un parametro

Spesso un coefficiente è una lettera, un *parametro*, e ci si chiede per quali valori l'equazione ha un dato numero di radici. Il discriminante risponde senza risolvere.

::: example ex:qf-parameter
Per quali numeri $k$ l'equazione $x^2 + kx + 9 = 0$ ha una radice doppia?

$D = k^2 - 36$. Una radice doppia richiede $D = 0$, quindi $k^2 = 36$ e $k = 6$ oppure $k = -6$. Con $k = 6$ l'equazione è $(x + 3)^2 = 0$, con la radice doppia $-3$. Con $k = -6$ è $(x - 3)^2 = 0$, con la radice doppia 3.

L'equazione ha due radici quando $k^2 > 36$, cioè quando $k > 6$ oppure $k < -6$. Non ha radici quando $-6 < k < 6$. La @fig:qf-family mostra tre membri della famiglia.
:::

::: figure fig:qf-family {fig=s15-qf-family width=0.8}
I grafici di $y = x^2 + kx + 9$ per $k = -8$, $k = -6$ e $k = -4$. Con $k = -8$ ($D = 28$) il grafico interseca l'asse $x$ due volte. Con $k = -6$ ($D = 0$) lo tocca in 3. Con $k = -4$ ($D = -20$) non lo tocca.
:::

::: example ex:qf-parameter-a
Per quali numeri $m$ l'equazione $mx^2 - 4x + 1 = 0$ ha due radici?

Se $m = 0$, l'equazione è $-4x + 1 = 0$. È un'equazione lineare, con l'unica radice $\frac{1}{4}$. Se $m \ne 0$, è un'equazione di secondo grado con $D = 16 - 4m$. Due radici richiedono $D > 0$, quindi $m < 4$. La risposta è: $m < 4$ e $m \ne 0$.
:::

Il caso $m = 0$ merita una riga a parte, perché il teorema vale solo per $a \ne 0$.

## Radici reali nel piano (b, c)

Prendi le equazioni $x^2 + bx + c = 0$ con $a = 1$. Ogni coppia $(b, c)$ è un punto di un piano. Il discriminante $b^2 - 4c$ è almeno 0 esattamente quando $c \le \frac{b^2}{4}$. Quindi le equazioni con radici sono i punti sulla curva $c = \frac{b^2}{4}$ o al di sotto di essa (@fig:qf-bc-plane). Sulla curva la radice è doppia. Al di sopra della curva non c'è nessuna radice.

::: figure fig:qf-bc-plane {fig=s15-qf-bc-plane width=0.75}
Ogni equazione $x^2 + bx + c = 0$ è un punto $(b, c)$. Sulla curva $c = \frac{b^2}{4}$ o al di sotto di essa l'equazione ha radici; sulla curva la radice è doppia. Al di sopra della curva non ha radici. Il punto $(-4, 3)$ sta sotto la curva, e $x^2 - 4x + 3 = 0$ ha le radici 1 e 3.
:::

::: check chk:qf-discriminant
1. Calcola il discriminante e di' quante radici ci sono: (a) $x^2 - 3x - 10 = 0$ (b) $4x^2 + 4x + 1 = 0$ (c) $2x^2 - x + 3 = 0$.
2. Per quale $c$ l'equazione $x^2 - 8x + c = 0$ ha una radice doppia? Qual è la radice?
3. Spiega senza calcolare perché $5x^2 + 17x - 2 = 0$ ha due radici.
4. Per quale $k$ l'equazione $kx^2 + 2x + 1 = 0$ ha esattamente una radice? (Non dimenticare $k = 0$.)
:::
