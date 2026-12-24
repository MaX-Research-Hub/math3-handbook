---
title: "Esponenti razionali"
source: content/S18-exponentials-and-logarithms/02-fractional-exponents/04-rtx-rational.md
source_hash: "4d2f844e"
translator: agent
reviewed_by: ""
---

Sappiamo che cos'è $a^{1/n}$. Che cosa dovrebbe essere $8^{2/3}$? L'esponente $\frac{2}{3}$ è $2 \cdot \frac{1}{3}$, quindi la proprietà $\left(a^m\right)^n = a^{mn}$ suggerisce che $8^{2/3} = \left(8^{1/3}\right)^2 = 2^2 = 4$. Suggerisce anche che $8^{2/3} = \left(8^2\right)^{1/3} = \sqrt[3]{64} = 4$. Entrambi i modi danno 4, e la @prop:rtx-power-root della Sezione 2 dice che concordano sempre.

## La definizione

::: definition def:rtx-rational-exponent (Esponente razionale)
Sia $a > 0$. Sia $m$ un intero e $n \ge 1$ un numero intero. La potenza di $a$ con **esponente razionale** $\frac{m}{n}$ è

$$a^{m/n} = \left(\sqrt[n]{a}\right)^m = \sqrt[n]{a^m}.$$
:::

Per $n = 1$ questa è la potenza $a^m$ di S15, e per $m = 1$ è $a^{1/n}$ della Sezione 3. Le due forme nella definizione sono uguali per la @prop:rtx-power-root. Ogni potenza $a^{m/n}$ è positiva.

::: example ex:rtx-compute
Calcola (a) $8^{2/3}$, (b) $27^{-4/3}$, (c) $\left(\frac{1}{16}\right)^{3/4}$ e (d) $32^{0.4}$.

(a) $8^{2/3} = \left(\sqrt[3]{8}\right)^2 = 2^2 = 4$.

(b) $27^{-4/3} = \left(\sqrt[3]{27}\right)^{-4} = 3^{-4} = \frac{1}{81}$.

(c) $\left(\frac{1}{16}\right)^{3/4} = \left(\frac{1}{2}\right)^3 = \frac{1}{8}$.

(d) $0.4 = \frac{2}{5}$, quindi $32^{0.4} = \left(\sqrt[5]{32}\right)^2 = 2^2 = 4$.
:::

## Una frazione, molti nomi

La frazione $\frac{2}{3}$ è anche $\frac{4}{6}$ e $\frac{-6}{-9}$. Una definizione che usa $m$ e $n$ deve dare la stessa potenza per ogni nome della frazione. Altrimenti $8^{2/3}$ avrebbe due valori.

::: proposition prop:rtx-well-defined (La potenza non dipende dal nome della frazione)
Sia $a > 0$. Se $\frac{m}{n} = \frac{p}{q}$, con numeri interi $n, q \ge 1$, allora $a^{m/n} = a^{p/q}$.
:::

::: proof
Sia $x = a^{m/n}$ e $y = a^{p/q}$. Per la definizione, $x > 0$ e $x^n = a^m$, e nello stesso modo $y > 0$ e $y^q = a^p$. Allora $x^{nq} = \left(x^n\right)^q = a^{mq}$ e $y^{nq} = \left(y^q\right)^n = a^{pn}$. Da $\frac{m}{n} = \frac{p}{q}$ si ha $mq = pn$. Quindi $x^{nq} = y^{nq}$, e $x$ e $y$ sono positivi. Per la @prop:rtx-power-order, $x = y$.
:::

## Le proprietà per gli esponenti razionali

::: theorem thm:rtx-laws (Le proprietà delle potenze per gli esponenti razionali)
Siano $a > 0$ e $b > 0$, e siano $r$ e $s$ numeri razionali. Allora

1. $a^r \cdot a^s = a^{r+s}$;
2. $\dfrac{a^r}{a^s} = a^{r-s}$;
3. $\left(a^r\right)^s = a^{rs}$;
4. $(ab)^r = a^r b^r$;
5. $\left(\dfrac{a}{b}\right)^r = \dfrac{a^r}{b^r}$.
:::

::: proof
L'idea è scrivere ogni potenza come potenza intera di una radice, e poi usare le proprietà per gli esponenti interi (@thm:exp-laws-integers).

1 e 2. Scriviamo $r = \frac{m}{n}$ e $s = \frac{p}{n}$ con lo stesso denominatore $n$, e poniamo $u = \sqrt[n]{a}$. Per la definizione, $a^r = u^m$ e $a^s = u^p$. Quindi $a^r a^s = u^{m+p} = a^{(m+p)/n} = a^{r+s}$, e $\frac{a^r}{a^s} = u^{m-p} = a^{r-s}$.

3. Scriviamo $r = \frac{m}{n}$ e $s = \frac{p}{q}$, e poniamo $u = \sqrt[nq]{a}$, quindi $u^{nq} = a$. Allora $a^r = a^{mq/(nq)} = u^{mq}$ per la @prop:rtx-well-defined. Poniamo $v = \left(a^r\right)^{1/q}$. È positivo e $v^q = a^r = u^{mq} = \left(u^m\right)^q$, quindi $v = u^m$ per la @prop:rtx-power-order. Quindi $\left(a^r\right)^s = v^p = u^{mp} = a^{mp/(nq)} = a^{rs}$.

4. Scriviamo $r = \frac{m}{n}$. Per la @prop:rtx-product, $\sqrt[n]{ab} = \sqrt[n]{a} \cdot \sqrt[n]{b}$. Eleviamo entrambi i membri alla $m$ e usiamo $(uv)^m = u^m v^m$.

5. La dimostrazione è la stessa, con la @prop:rtx-quotient.
:::

Quindi tutte le proprietà di S15 restano valide. Le usiamo per semplificare espressioni con radici.

::: example ex:rtx-laws
Semplifica, per $x > 0$: (a) $\sqrt{x} \cdot \sqrt[3]{x}$, (b) $\dfrac{x^{3/4}}{x^{1/4}}$, (c) $\left(x^{2/3}\right)^{9}$ e (d) $\sqrt[3]{x\sqrt{x}}$.

(a) $x^{1/2} \cdot x^{1/3} = x^{1/2 + 1/3} = x^{5/6} = \sqrt[6]{x^5}$.

(b) $x^{3/4 - 1/4} = x^{1/2} = \sqrt{x}$.

(c) $x^{(2/3) \cdot 9} = x^6$.

(d) $x\sqrt{x} = x^{1} \cdot x^{1/2} = x^{3/2}$, quindi $\sqrt[3]{x\sqrt{x}} = \left(x^{3/2}\right)^{1/3} = x^{1/2} = \sqrt{x}$.
:::

## I formati della carta

Un foglio A4 misura circa 210 mm per 297 mm. I formati A0, A1, A2 e così via seguono due regole. A0 ha area $1 \text{ m}^2$. Se si taglia un foglio in due metà uguali, con un taglio a metà del lato lungo, si ottiene il formato successivo, e le metà hanno la stessa forma del foglio. La @fig:rtx-paper mostra i tagli.

::: figure fig:rtx-paper {fig=s18-rtx-paper width=0.75}
Un foglio A0 tagliato in A1, A2, A3, A4 e A5. Ogni taglio dimezza l'area e mantiene la forma: il lato lungo è $\sqrt{2}$ volte il lato corto.
:::

::: example ex:rtx-paper
Trova i lati di A0 e di A4.

Siano $x$ e $y$ i lati di un foglio, con $y > x$. Metà del foglio ha lati $\frac{y}{2}$ e $x$, e avere la stessa forma significa $\frac{y}{x} = \frac{x}{y/2}$. Quindi $y^2 = 2x^2$ e $y = 2^{1/2} x$. Per A0, $xy = 2^{1/2}x^2 = 1$, quindi $x^2 = 2^{-1/2}$ e

$$x = 2^{-1/4} \approx 0.841 \text{ m}, \qquad y = 2^{1/2} \cdot 2^{-1/4} = 2^{1/4} \approx 1.189 \text{ m}.$$

A4 si ottiene dopo 4 tagli, e due tagli dimezzano ogni lato. Quindi A4 ha i lati $2^{-1/4} \cdot 2^{-2} = 2^{-9/4} \approx 0.210$ m e $2^{1/4} \cdot 2^{-2} = 2^{-7/4} \approx 0.297$ m, cioè i 210 mm per 297 mm del foglio.
:::

## Perché la base deve essere positiva

::: pitfall pit:rtx-negative-base (Che cos'è $(-8)^{1/3}$?)
Si è tentati di scrivere $(-8)^{1/3} = \sqrt[3]{-8} = -2$. Ma $\frac{1}{3} = \frac{2}{6}$, e la definizione con $\frac{2}{6}$ darebbe $(-8)^{2/6} = \sqrt[6]{(-8)^2} = \sqrt[6]{64} = 2$. Una potenza non può avere i due valori $-2$ e 2. Per una base negativa, la @prop:rtx-well-defined non vale, e così pure le proprietà: $\left((-8)^2\right)^{1/2} = 8$, non $-8$. Quindi questo libro usa gli esponenti razionali solo per una base positiva. Per la radice cubica di un numero negativo, scrivi $\sqrt[3]{-8}$ con il segno di radice.
:::

La @fig:rtx-negative-base mostra i due percorsi da $-8$ che terminano in numeri diversi.

::: figure fig:rtx-negative-base {fig=s18-rtx-negative-base width=0.9}
Due percorsi da $-8$. In alto, la radice cubica dà $-2$. In basso, il quadrato dà 64 e la radice sesta dà 2. Gli esponenti $\frac{1}{3}$ e $\frac{2}{6}$ sono uguali, ma i percorsi terminano in numeri diversi.
:::

Molte calcolatrici restituiscono un errore per $(-8)^{1/3}$, e alcune danno un numero complesso, che incontrerai in S23. Entrambe le risposte rispettano la regola di questa sezione.

## Punti su una curva

Per la base 2 ora conosciamo $2^x$ per ogni $x$ razionale. La @fig:rtx-points mostra i punti $(x, 2^x)$ per $x$ a passi di $\frac{1}{4}$. Si trovano su una curva liscia crescente. Tra i punti ci sono dei vuoti, in corrispondenza dei numeri irrazionali come $x = \sqrt{2}$. Il Capitolo 3 riempie i vuoti.

::: figure fig:rtx-points {fig=s18-rtx-points width=0.8}
I punti $\left(x, 2^x\right)$ per $x = -2, -\frac{7}{4}, \ldots, 3$, a passi di $\frac{1}{4}$. I punti grandi hanno esponenti interi. Quanto vale $2^x$ per $x = \sqrt{2}$, tra due punti?
:::

::: check chk:rtx-rational
1. Calcola $9^{3/2}$, $16^{-3/4}$, $\left(\frac{27}{8}\right)^{2/3}$ e $100^{0.5}$.
2. Scrivi come potenza di $x$, per $x > 0$: $\sqrt[4]{x^3}$, $\dfrac{1}{\sqrt[3]{x}}$ e $x^2\sqrt{x}$.
3. Semplifica $\left(a^{1/2} b^{1/3}\right)^6$ per $a, b > 0$.
4. Quali tra $2^{2/3}$, $4^{1/3}$ e $8^{2/9}$ sono uguali? Giustifica la risposta.
:::
