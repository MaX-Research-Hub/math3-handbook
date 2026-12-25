---
title: Polinomi a coefficienti complessi
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/01-polynomials.md
source_hash: "cab8c5ef"
translator: agent
reviewed_by: ""
---

Nei volumi precedenti un polinomio aveva coefficienti reali e cercavamo radici reali. Ora i coefficienti e le radici possono essere numeri complessi. Quasi tutte le regole restano le stesse: le dimostrazioni usano solo addizione e moltiplicazione, quindi valgono anche in $\mathbb{C}$.

::: definition def:fta-polynomial (Polinomi e radici)
Un [polinomio]{.idx} a coefficienti complessi è un'espressione
$$ p(z) = a_n z^n + a_{n - 1} z^{n - 1} + \dots + a_1 z + a_0, $$ {#eq:fta-polynomial}
dove $a_0, a_1, \dots, a_n$ sono numeri complessi, i [coefficienti]{.idx}. Se $a_n \ne 0$, il numero $n$ è il [grado]{.idx} di $p$ e $a_n$ è il suo *coefficiente direttore*. Un numero complesso $c$ con $p(c) = 0$ è una [radice]{.idx} di $p$.
:::

::: lean def:fta-polynomial
:::

Una costante $a_0 \ne 0$ è un polinomio di grado $0$ e non ha radici. Il polinomio nullo, con tutti i coefficienti uguali a $0$, non ha grado e ogni numero è una sua radice. In questo capitolo «un polinomio di grado $n$» ha sempre $a_n \ne 0$.

::: example ex:fta-quadratic
Il Capitolo 10 ha risolto $z^2 - 2z + (1 - 2i) = 0$ con la formula risolutiva. Le radici sono $2 + i$ e $-i$. Controlliamo la prima:
$$ (2 + i)^2 - 2(2 + i) + 1 - 2i = (3 + 4i) - (4 + 2i) + 1 - 2i = 0. $$
Moltiplichiamo ora i due fattori che corrispondono alle radici:
$$ (z - (2 + i))(z + i) = z^2 + iz - (2 + i)z - (2 + i)i = z^2 - 2z + (1 - 2i). $$
Quindi il polinomio è il prodotto di $z - (2 + i)$ e di $z - (-i)$. Le due radici sono simmetriche rispetto al loro punto medio $1$ (@fig:fta-quadratic).
:::

::: figure fig:fta-quadratic {fig=s23-fta-quadratic width=0.45}
Le radici $2 + i$ e $-i$ di $z^2 - 2z + (1 - 2i)$. Il loro punto medio è $1$, metà della somma delle radici. La Sezione 4 spiega perché la somma delle radici è $2$.
:::

## Teorema del fattore

L'esempio mostra un fatto generale: ogni radice $c$ dà un fattore $z - c$. La dimostrazione richiede una sola identità. Per $k \ge 1$,
$$ z^k - c^k = (z - c)\left(z^{k - 1} + z^{k - 2}c + \dots + z c^{k - 2} + c^{k - 1}\right). $$ {#eq:fta-difference}
Per dimostrarla, sviluppa il secondo membro. I termini $z \cdot z^{k - 1 - j}c^j$ e $c \cdot z^{k - j}c^{j - 1}$ si cancellano a coppie e resta solo $z^k - c^k$. Per $k = 2$ è la regola $z^2 - c^2 = (z - c)(z + c)$.

::: theorem thm:fta-factor (Teorema del fattore)
Sia $p$ un polinomio di grado $n \ge 1$ a coefficienti complessi e sia $c$ un numero complesso. Allora $p(c) = 0$ esattamente quando
$$ p(z) = (z - c)\,q(z) $$
per un polinomio $q$ di grado $n - 1$. Il coefficiente direttore di $q$ è il coefficiente direttore di $p$.
:::

::: proof
Se $p(z) = (z - c)\,q(z)$, allora $p(c) = 0 \cdot q(c) = 0$.

Viceversa, supponiamo $p(c) = 0$ e scriviamo $p$ come nell'@eq:fta-polynomial. Allora
$$ p(z) = p(z) - p(c) = a_n(z^n - c^n) + a_{n - 1}(z^{n - 1} - c^{n - 1}) + \dots + a_1(z - c). $$
Il termine $a_0$ si cancella. Per l'@eq:fta-difference, ogni parentesi $z^k - c^k$ è $z - c$ per un polinomio di grado $k - 1$ con coefficiente direttore $1$. Raccogliamo $z - c$ da tutti i termini. Ciò che resta è un polinomio $q$, il cui unico termine di grado $n - 1$ è $a_n z^{n - 1}$.
:::

::: lean thm:fta-factor
:::

::: example ex:fta-factor-cubic
Scomponiamo $p(z) = z^3 - z^2 + z - 1$.

Poiché $p(1) = 1 - 1 + 1 - 1 = 0$, il numero $1$ è una radice e $z - 1$ è un fattore. Raggruppiamo i termini: $p(z) = z^2(z - 1) + (z - 1) = (z - 1)(z^2 + 1)$. Le radici di $z^2 + 1$ sono $i$ e $-i$, quindi
$$ z^3 - z^2 + z - 1 = (z - 1)(z - i)(z + i). $$
Il polinomio reale ha una radice reale e due radici che non sono reali.
:::

::: pitfall pit:fta-factor-sign (Il fattore della radice $-c$)
La radice $c$ dà il fattore $z - c$. Quindi la radice $-i$ dà $z - (-i) = z + i$ e la radice $-2 + 3i$ dà $z + 2 - 3i$. Un fattore con il segno sbagliato dà un polinomio con le radici sbagliate. Per controllare un fattore $z - c$, poni $z = c$: il fattore deve diventare $0$.
:::

## Al massimo n radici

::: corollary cor:fta-at-most-n (Al massimo n radici)
Un polinomio di grado $n \ge 1$ a coefficienti complessi ha al massimo $n$ radici distinte.
:::

::: proof
Procediamo per induzione su $n$. Un polinomio $a_1 z + a_0$ di grado $1$ ha l'unica radice $-\frac{a_0}{a_1}$. Sia $n \ge 2$ e supponiamo che l'enunciato sia vero per il grado $n - 1$. Se $p$ non ha radici non c'è nulla da dimostrare. Altrimenti sia $c$ una radice e scriviamo $p(z) = (z - c)\,q(z)$ per il @thm:fta-factor. Sia $d \ne c$ un'altra radice. Allora $(d - c)\,q(d) = 0$ e $d - c \ne 0$, quindi $q(d) = 0$. Un prodotto di due numeri complessi è $0$ solo se un fattore è $0$, perché $|uv| = |u|\,|v|$. Quindi ogni radice diversa da $c$ è una radice di $q$. Per l'ipotesi induttiva, $q$ ha al massimo $n - 1$ radici distinte e $p$ ne ha al massimo $n$.
:::

::: lean cor:fta-at-most-n
:::

Il @cor:fta-at-most-n completa un discorso del Capitolo 10. Il polinomio $z^n - 1$ ha grado $n$, quindi ha al massimo $n$ radici, e gli $n$ numeri distinti $\omega^k$ sono tutte le radici. Il corollario dà solo un limite superiore: non dice che una radice esista. La sezione seguente dice che una radice esiste sempre.

::: check chk:fta-polynomials
1. Determina il grado e il coefficiente direttore di $(z - i)^2(2z + 1)$.
2. $1 + i$ è una radice di $z^2 - 2z + 2$? In caso affermativo, scrivi il polinomio come $(z - 1 - i)\,q(z)$.
3. Scomponi $z^3 + 4z$ in fattori di grado $1$.
:::
