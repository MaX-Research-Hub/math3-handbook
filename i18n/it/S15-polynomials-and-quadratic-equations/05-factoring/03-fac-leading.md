---
title: Quando il coefficiente direttore non è 1
source: content/S15-polynomials-and-quadratic-equations/05-factoring/03-fac-leading.md
source_hash: "ada3c21e"
translator: agent
reviewed_by: ""
---

Ora prendi due tessere quadrate $x^2$, sette strisce $x$ e tre quadratini: il polinomio $2x^2 + 7x + 3$. Con qualche tentativo formano un rettangolo di lati $2x + 1$ e $x + 3$ (@fig:fac-tiles-two). Quindi $2x^2 + 7x + 3 = (2x + 1)(x + 3)$. Come possiamo trovarlo senza tessere?

::: figure fig:fac-tiles-two {fig=s15-fac-tiles-two width=0.6}
Le tessere di $2x^2 + 7x + 3$ in un rettangolo. I due quadrati $x^2$ stanno uno sopra l'altro, con una striscia appoggiata sopra. Sei strisce e tre quadratini completano il resto. I lati sono $2x + 1$ e $x + 3$.
:::

## Un fattore numerico comune prima di tutto

Se tutti i coefficienti hanno un fattore comune, raccoglilo prima di tutto. Allora la parentesi può avere coefficiente direttore 1:
$$ 3x^2 + 6x - 24 = 3\left(x^2 + 2x - 8\right) = 3(x + 4)(x - 2). $$
Allo stesso modo, un coefficiente direttore negativo diventa positivo quando raccogli $-1$:
$$ -x^2 + x + 6 = -\left(x^2 - x - 6\right) = -(x - 3)(x + 2). $$
Ma $2x^2 + 7x + 3$ non ha un fattore comune, e serve un nuovo metodo.

## Scissione del termine centrale

Guarda lo sviluppo del risultato, e tieni separati i due termini centrali:
$$ (2x + 1)(x + 3) = 2x^2 + 6x + x + 3. $$
Il termine centrale $7x$ si spezza in $6x$ e $x$. I coefficienti $6$ e $1$ hanno somma $b = 7$, e prodotto $6 = 2 \cdot 3 = ac$. Una volta spezzato il termine centrale, il raccoglimento parziale conclude:
$$ 2x^2 + 6x + x + 3 = 2x(x + 3) + (x + 3) = (x + 3)(2x + 1). $$

::: definition def:fac-split (Scissione del termine centrale)
**Scissione del termine centrale** è il metodo che scompone $ax^2 + bx + c$ in tre passi. Prima trova due numeri $m$ e $n$ con $m + n = b$ e $mn = ac$. Poi scrivi $bx$ come $mx + nx$. Infine scomponi $ax^2 + mx + nx + c$ per raccoglimento parziale.
:::

Quando $a = 1$, il metodo è la regola della Sezione 2: servono $m + n = b$ e $mn = c$. Molti libri lo chiamano *metodo ac*, dal prodotto $ac$. La @fig:fac-split-grid mostra la scissione come una griglia di quattro celle, come nel Capitolo 3.

::: figure fig:fac-split-grid {fig=s15-fac-split-grid width=0.75}
La griglia di $6x^2 + 7x - 3$ dopo la scissione $7x = 9x - 2x$. Le celle $6x^2$, $9x$, $-2x$ e $-3$ riempiono una griglia di due righe e due colonne. I fattori comuni delle righe e delle colonne, $3x$, $-1$ e $2x$, $3$, danno i lati $3x - 1$ e $2x + 3$.
:::

::: example ex:fac-split
Scomponi $6x^2 + 7x - 3$.

Passo 1. $ac = 6 \cdot (-3) = -18$. Serve una coppia con prodotto $-18$ e somma 7. Le coppie $(18, -1)$, $(9, -2)$, $(6, -3)$ hanno le somme 17, 7 e 3. Quindi $m = 9$ e $n = -2$.

Passo 2. $6x^2 + 7x - 3 = 6x^2 + 9x - 2x - 3$.

Passo 3. $6x^2 + 9x - 2x - 3 = 3x(2x + 3) - (2x + 3) = (2x + 3)(3x - 1)$.

Verifica: $(2x + 3)(3x - 1) = 6x^2 - 2x + 9x - 3 = 6x^2 + 7x - 3$.
:::

L'ordine di $m$ e $n$ non conta. Con $6x^2 - 2x + 9x - 3$ si ottiene $2x(3x - 1) + 3(3x - 1) = (3x - 1)(2x + 3)$, lo stesso prodotto.

## Perché il metodo funziona

Restano due domande. Dopo la scissione il raccoglimento parziale riesce sempre? E se esiste una scomposizione con interi, la ricerca di $m$ e $n$ trova sempre una coppia? Entrambe le risposte sono sì.

::: proposition prop:fac-split
Sia $a \ne 0$, e siano $m + n = b$ e $mn = ac$. Allora
$$ a\left(ax^2 + bx + c\right) = (ax + m)(ax + n). $$
:::

::: proof
| Passo | Motivo |
|---|---|
| $a\left(ax^2 + bx + c\right) = a^2x^2 + abx + ac$ | proprietà distributiva |
| $= a^2x^2 + (m + n)ax + mn$ | $b = m + n$ e $ac = mn$ |
| $= a^2x^2 + max + nax + mn$ | proprietà distributiva |
| $= (ax + m)(ax + n)$ | sviluppo del prodotto |
:::

Così $ax^2 + bx + c = \frac{1}{a}(ax + m)(ax + n)$. Nell'@ex:fac-split, $6\left(6x^2 + 7x - 3\right) = (6x + 9)(6x - 2) = 3(2x + 3) \cdot 2(3x - 1)$ e il fattore $3 \cdot 2 = 6$ si semplifica. Il raccoglimento parziale arriva allo stesso risultato un passaggio alla volta.

::: proposition prop:fac-split-converse
Sia $ax^2 + bx + c = (px + q)(rx + s)$ con $p$, $q$, $r$ e $s$ interi. Allora gli interi $m = ps$ e $n = qr$ soddisfano $m + n = b$ e $mn = ac$.
:::

::: proof
Lo sviluppo è $(px + q)(rx + s) = prx^2 + (ps + qr)x + qs$. Quindi $ax^2 + bx + c = prx^2 + (ps + qr)x + qs$ per ogni $x$. Il valore in $x = 0$ dà $c = qs$. I valori in $x = 1$ e $x = -1$ danno $a + b = pr + (ps + qr)$ e $a - b = pr - (ps + qr)$. Somma queste due uguaglianze e dividi per 2: $a = pr$. Allora $b = ps + qr$. Inoltre $m + n = ps + qr = b$ e $mn = ps \cdot qr = (pr)(qs) = ac$.
:::

Quindi se $ax^2 + bx + c$ si scompone con interi, esiste una coppia $m$, $n$ tra le molte coppie con prodotto $ac$. Se nessuna coppia della lista ha somma $b$, il trinomio non si scompone con interi.

::: example ex:fac-split-two
(a) $2x^2 - 5x - 12$. Qui $ac = -24$, e la coppia $-8$, $3$ ha somma $-5$. Quindi $2x^2 - 8x + 3x - 12 = 2x(x - 4) + 3(x - 4) = (x - 4)(2x + 3)$.

(b) $4x^2 - 4x - 15$. Qui $ac = -60$, e la coppia $-10$, $6$ ha somma $-4$. Quindi $4x^2 - 10x + 6x - 15 = 2x(2x - 5) + 3(2x - 5) = (2x - 5)(2x + 3)$.

(c) $3x^2 + 4x + 2$. Qui $ac = 6$, e le coppie positive $(1, 6)$, $(2, 3)$ hanno le somme 7 e 5. Nessuna coppia ha somma 4, quindi per la @prop:fac-split-converse il trinomio non si scompone con interi.
:::

::: pitfall pit:fac-split-ac
La coppia deve avere prodotto $ac$, non $c$. Per $2x^2 + 7x + 3$ le coppie con prodotto $c = 3$ sono $1$, $3$ e $-1$, $-3$, e nessuna ha somma 7. Il prodotto giusto è $ac = 6$, con la coppia $1$, $6$.
:::

## Tentativo e verifica

Per coefficienti piccoli puoi anche provare direttamente con le parentesi $(px + q)(rx + s)$. Il prodotto $pr$ deve essere $a$ e il prodotto $qs$ deve essere $c$. Prova le possibilità una per una e calcola ogni volta il termine centrale $(ps + qr)x$. Per $3x^2 + 10x + 8$: con $(3x + q)(x + s)$ e $qs = 8$, la scelta $q = 4$, $s = 2$ dà il termine centrale $6x + 4x = 10x$. Quindi $3x^2 + 10x + 8 = (3x + 4)(x + 2)$. Questo è veloce quando $a$ e $c$ hanno pochi divisori, mentre la scissione del termine centrale è più sicura quando ne hanno molti.

::: check chk:fac-leading
1. Scomponi $2x^2 + 11x + 5$ e $3x^2 - 10x + 8$ per scissione del termine centrale.
2. Scomponi $6x^2 + x - 2$.
3. Scomponi $-2x^2 + 8x + 10$.
4. Dimostra che $2x^2 + 3x + 4$ non si scompone con interi.
:::
