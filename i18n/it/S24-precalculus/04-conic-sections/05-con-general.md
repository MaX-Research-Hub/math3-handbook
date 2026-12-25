---
title: "Quale conica è?"
source: content/S24-precalculus/04-conic-sections/05-con-general.md
source_hash: "75683db1"
translator: agent
reviewed_by: ""
---

Le equazioni di questo capitolo, scritte senza frazioni, hanno tutte la forma
$$ Ax^2 + Cy^2 + Dx + Ey + F = 0 $$
con numeri $A$, $C$, $D$, $E$ e $F$, con $A$ e $C$ non entrambi nulli. Una circonferenza, un'ellisse o un'iperbole con centro in $(h, k)$, oppure una parabola con il vertice in quel punto, dà un'equazione di questo tipo una volta sviluppati i quadrati. Questa sezione fa il cammino inverso: dall'equazione trova la curva.

## Completare i quadrati

Il metodo è quello di S15, usato due volte. Raggruppa i termini in $x$ e i termini in $y$, e [[completing-the-square|completa il quadrato]] in ciascuno.

::: example ex:con-general-ellipse (Un'ellisse travestita)
Trova la curva $4x^2 + 9y^2 - 16x + 18y - 11 = 0$. Raggruppa e raccogli i coefficienti di $x^2$ e $y^2$:
$$ 4\left(x^2 - 4x\right) + 9\left(y^2 + 2y\right) = 11. $$
Completa i quadrati dentro le parentesi: $x^2 - 4x = (x - 2)^2 - 4$ e $y^2 + 2y = (y + 1)^2 - 1$. Allora
$$ 4(x - 2)^2 - 16 + 9(y + 1)^2 - 9 = 11, \quad\text{quindi}\quad 4(x - 2)^2 + 9(y + 1)^2 = 36. $$
Dividi per 36: $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$. Questa è l'ellisse dell'@ex:con-ellipse-read con i semiassi 3 e 2, traslata in modo che il suo centro sia $(2, -1)$. I suoi vertici sono $(2 \pm 3, -1)$, cioè $(-1, -1)$ e $(5, -1)$, e con $c = \sqrt{9 - 4} = \sqrt{5}$ i suoi fuochi sono $\left(2 \pm \sqrt{5}, -1\right)$.
:::

::: example ex:con-general-hyperbola (Un'iperbole travestita)
Trova la curva $x^2 - 4y^2 - 2x - 8y - 7 = 0$. Raggruppa: $\left(x^2 - 2x\right) - 4\left(y^2 + 2y\right) = 7$. Completa i quadrati:
$$ (x - 1)^2 - 1 - 4(y + 1)^2 + 4 = 7, \quad\text{quindi}\quad (x - 1)^2 - 4(y + 1)^2 = 4. $$
Dividi per 4: $\frac{(x - 1)^2}{4} - (y + 1)^2 = 1$. Questa è un'iperbole con centro $(1, -1)$, $a = 2$ e $b = 1$. Si apre a sinistra e a destra, con vertici $(-1, -1)$ e $(3, -1)$. Poiché $c = \sqrt{5}$, i fuochi sono $\left(1 \pm \sqrt{5}, -1\right)$. Gli asintoti sono le rette traslate $y + 1 = \pm\frac{1}{2}(x - 1)$.
:::

La @fig:con-general mostra entrambe le curve. Con un solo quadrato, il risultato è una parabola.

::: figure fig:con-general {fig=s24-con-general width=0.9}
(a) L'ellisse $4x^2 + 9y^2 - 16x + 18y - 11 = 0$ dell'@ex:con-general-ellipse, con centro $(2, -1)$. (b) L'iperbole $x^2 - 4y^2 - 2x - 8y - 7 = 0$ dell'@ex:con-general-hyperbola, con centro $(1, -1)$, i vertici e gli asintoti.
:::

::: example ex:con-general-parabola (Una parabola travestita)
Trova la curva $y^2 - 4y - 8x + 28 = 0$. Non c'è un termine $x^2$, quindi completa il quadrato solo in $y$: $(y - 2)^2 - 4 = 8x - 28$, cioè $(y - 2)^2 = 8(x - 3)$. Questa è la parabola $y^2 = 8x$ traslata di 3 a destra e di 2 in alto. Il suo vertice è $(3, 2)$, si apre verso destra e il suo asse è la retta $y = 2$. Per l'@ex:con-parabola-family con $4f = 8$, il suo fuoco è $(3 + 2, 2) = (5, 2)$.
:::

## Il criterio dei segni

Nei tre esempi, il tipo di curva si poteva leggere prima di qualsiasi calcolo: dai segni di $A$ e $C$.

::: proposition prop:con-sign-test (Il criterio dei segni)
Siano $A$ e $C$ non entrambi nulli. La curva $Ax^2 + Cy^2 + Dx + Ey + F = 0$ è

1. un'ellisse, una circonferenza, un singolo punto o nessun punto, se $AC > 0$;
2. un'iperbole o due rette incidenti, se $AC < 0$;
3. una parabola, una coppia di rette parallele, una retta o nessun punto, se $AC = 0$.
:::

::: proof
Se $A \ne 0$ e $C \ne 0$, completiamo entrambi i quadrati:
$$ A(x - h)^2 + C(y - k)^2 = G, \qquad h = -\frac{D}{2A},\quad k = -\frac{E}{2C}, $$
con un opportuno numero $G$. Se $AC > 0$, moltiplichiamo per $-1$ se serve, in modo che $A$ e $C$ siano positivi. Per $G > 0$ dividendo per $G$ si ottiene un'ellisse, che è una circonferenza quando $A = C$. Per $G = 0$ l'unico punto è $(h, k)$, e per $G < 0$ non c'è nessun punto. Se $AC < 0$, per esempio $A > 0 > C$, l'equazione è $A(x - h)^2 - |C|(y - k)^2 = G$. Per $G \ne 0$ dividendo per $G$ si ottiene un'iperbole, che si apre a sinistra e a destra se $G > 0$ e in alto e in basso se $G < 0$. Per $G = 0$ si scompone in due rette per $(h, k)$:
$$ \left(\sqrt{A}(x - h) - \sqrt{|C|}(y - k)\right)\left(\sqrt{A}(x - h) + \sqrt{|C|}(y - k)\right) = 0. $$
Se $AC = 0$, per esempio $C = 0$ e $A \ne 0$, completiamo il quadrato in $x$: $A(x - h)^2 + Ey + G = 0$. Se $E \ne 0$, si ottiene $y = -\frac{A}{E}(x - h)^2 - \frac{G}{E}$, una parabola. Se $E = 0$, allora $(x - h)^2 = -\frac{G}{A}$, che dà due rette parallele $x = h \pm \sqrt{-G/A}$, una retta, o nulla, a seconda del segno di $-\frac{G}{A}$. Il caso $A = 0$ è analogo con $x$ e $y$ scambiati.
:::

I casi con punti, rette e nessun punto sono le coniche degeneri. Un punto, due rette incidenti e una retta sono le sezioni per il vertice della @prop:con-degenerate. Le rette parallele sono la sezione di un cilindro, che è un cono con il vertice portato all'infinito.

::: example ex:con-degenerate (Tre equazioni degeneri)
(a) $x^2 - y^2 = 0$ ha $AC < 0$, e si scompone come $(x - y)(x + y) = 0$: le due rette $y = x$ e $y = -x$. (b) $x^2 + 2y^2 + 1 = 0$ ha $AC > 0$, ma il primo membro è almeno 1, quindi nessun punto la soddisfa. (c) $x^2 + y^2 - 2x + 1 = 0$ è $(x - 1)^2 + y^2 = 0$, il singolo punto $(1, 0)$: una circonferenza di raggio 0.
:::

::: pitfall pit:con-constant (Attento alla costante)
Quando completi il quadrato dentro una parentesi con un fattore davanti, il numero che aggiungi viene moltiplicato per quel fattore. Nell'@ex:con-general-ellipse, $9\left(y^2 + 2y\right)$ è $9(y + 1)^2 - 9$, non $9(y + 1)^2 - 1$. Un errore qui cambia $G$, e un segno sbagliato di $G$ fa sparire un'ellisse, o un'iperbole in una che si apre nel verso opposto.
:::

## Il termine $xy$

L'equazione generale di secondo grado ha un termine in più, $Bxy$. La curva $xy = 1$ dell'@ex:con-xy mostra che cosa fa: ruota la conica, in modo che i suoi assi non siano più paralleli agli assi coordinati. Una rotazione degli assi di un angolo opportuno elimina il termine $Bxy$, e allora il criterio dei segni si applica. Qui non dimostriamo la regola generale, ma l'enunciato è breve. La curva $Ax^2 + Bxy + Cy^2 + Dx + Ey + F = 0$ è un'ellisse (o una curva degenere) quando $B^2 - 4AC < 0$, un'iperbole (o una curva degenere) quando $B^2 - 4AC > 0$, e una parabola (o una curva degenere) quando $B^2 - 4AC = 0$. Per $xy = 1$ abbiamo $B = 1$ e $A = C = 0$, quindi $B^2 - 4AC = 1 > 0$: un'iperbole, come abbiamo trovato. Per $B = 0$ la regola è il criterio dei segni, poiché $-4AC$ ha segno opposto a $AC$.

::: check chk:con-general
1. Trova il centro e i semiassi di $x^2 + 4y^2 + 6x - 8y + 9 = 0$.
2. Trova il centro, i vertici e gli asintoti di $4x^2 - y^2 - 8x - 4y - 4 = 0$.
3. Trova il vertice e l'asse di $x^2 + 6x - 4y + 1 = 0$.
4. Senza completare i quadrati, di' quale tipo di curva può essere $3x^2 - 5y^2 + x - y + 7 = 0$.
:::
