---
title: "Confronto tra potenze"
source: content/S18-exponentials-and-logarithms/03-real-exponents/05-rexp-compare.md
source_hash: "8ae26ae8"
translator: agent
reviewed_by: ""
---

Qual è più grande, $2^{100}$ o $3^{60}$? Qual è più grande, $2^{\sqrt{3}}$ o $3^{\sqrt{2}}$? Una calcolatrice risponde alla seconda domanda, ma con numeri più grandi va fuori scala. Le regole di questo capitolo rispondono a entrambe le domande senza calcolatrice. Ci sono due strumenti: confrontare potenze con la stessa base tramite gli esponenti e confrontare potenze con lo stesso esponente tramite le basi.

## La stessa base

Con la stessa base, la @prop:rexp-order-real decide. Per una base maggiore di 1 vince l'esponente più grande, e per una base minore di 1 vince l'esponente più piccolo.

::: example ex:rexp-same-base
(a) $2^{\sqrt{3}}$ o $2^{1.8}$? Poiché $1.8^2 = 3.24 > 3$, si ha $\sqrt{3} < 1.8$. La base 2 è maggiore di 1, quindi $2^{\sqrt{3}} < 2^{1.8}$.

(b) $0.9^{\pi}$ o $0.9^{3}$? Poiché $\pi > 3$ e la base è minore di 1, $0.9^{\pi} < 0.9^{3}$.
:::

## Lo stesso esponente

::: proposition prop:rexp-base-order (Base più grande, potenza più grande)
Sia $0 < a < c$ e sia $x$ un numero reale. Se $x > 0$, allora $a^x < c^x$. Se $x < 0$, allora $a^x > c^x$.
:::

::: proof
Il numero $\frac{c}{a}$ è maggiore di 1. Per la proprietà del prodotto delle basi, $c^x = \left(\frac{c}{a}\right)^x a^x$. Se $x > 0$, allora $\left(\frac{c}{a}\right)^x > \left(\frac{c}{a}\right)^0 = 1$ per la regola d'ordine, quindi $c^x > a^x$, perché $a^x > 0$. Se $x < 0$, allora $\left(\frac{c}{a}\right)^x < 1$ nello stesso modo, quindi $c^x < a^x$.
:::

La @fig:rexp-cross mostra la proposizione sui grafici di $y = 2^x$ e $y = 3^x$. Si intersecano in $(0, 1)$. A destra la base più grande dà il grafico più alto, e a sinistra dà il grafico più basso.

::: figure fig:rexp-cross {fig=s18-rexp-cross width=0.75}
I grafici di $y = 2^x$ e $y = 3^x$ si intersecano in $(0, 1)$. Per $x = 1.5$ il grafico di $3^x$ è sopra il grafico di $2^x$. Per $x = -1.5$ è sotto.
:::

::: pitfall pit:rexp-larger-base (Una base più grande dà sempre una potenza più grande)
Ben dice: «$3^{-2}$ è più grande di $2^{-2}$, perché 3 è più grande di 2». Ma $3^{-2} = \frac{1}{9}$ e $2^{-2} = \frac{1}{4}$. Per un esponente negativo la base più grande dà la potenza più piccola. Guarda il segno dell'esponente prima di confrontare.
:::

## Rendere uguali le basi o gli esponenti

Quando né le basi né gli esponenti coincidono, le proprietà delle potenze spesso permettono di renderli uguali.

::: example ex:rexp-race
Confronta $2^{100}$ e $3^{60}$. Entrambi gli esponenti sono multipli di 20:
$$2^{100} = \left(2^5\right)^{20} = 32^{20}, \qquad 3^{60} = \left(3^3\right)^{20} = 27^{20}.$$
Poiché $32 > 27$ e l'esponente 20 è positivo, $2^{100} > 3^{60}$. La @fig:rexp-race mostra i due prodotti.
:::

::: figure fig:rexp-race {fig=s18-rexp-race width=1}
La gara dell'@ex:rexp-race. Il numero $2^{100}$ è un prodotto di 20 fattori uguali a 32, e $3^{60}$ è un prodotto di 20 fattori uguali a 27. Fattore per fattore, la fila in alto vince.
:::

::: example ex:rexp-roots-race
Confronta $2^{\sqrt{3}}$ e $3^{\sqrt{2}}$. Eleviamo entrambe alla potenza positiva $\sqrt{3}$. Per la @prop:rexp-base-order l'ordine si conserva. Per la proprietà della potenza di potenza,
$$\left(2^{\sqrt{3}}\right)^{\sqrt{3}} = 2^3 = 8, \qquad \left(3^{\sqrt{2}}\right)^{\sqrt{3}} = 3^{\sqrt{6}}.$$
Poiché $6 > 4$, si ha $\sqrt{6} > 2$, e quindi $3^{\sqrt{6}} > 3^2 = 9 > 8$. Quindi $3^{\sqrt{2}} > 2^{\sqrt{3}}$. Una calcolatrice conferma: $3^{\sqrt{2}} \approx 4.73$ e $2^{\sqrt{3}} \approx 3.32$.
:::

L'ultimo passo usa un fatto utile: per $x > 0$, se $u^x < v^x$ con $u, v > 0$, allora $u < v$. Infatti $u = v$ darebbe potenze uguali, e $u > v$ darebbe $u^x > v^x$ per la @prop:rexp-base-order.

## Stimare una potenza

Una potenza con un esponente scomodo si trova tra due potenze con esponenti semplici. Usa esponenti le cui potenze conosci, come i semi e i numeri interi.

::: example ex:rexp-estimate
Stima $5^{1.3}$. Poiché $1 < 1.3 < 1.5$, si ottiene $5 < 5^{1.3} < 5^{1.5} = 5\sqrt{5} \approx 11.2$. Per una stima più stretta, $1.3 > \frac{5}{4}$ e $5^{5/4} = 5 \cdot \sqrt[4]{5} \approx 5 \cdot 1.495 \approx 7.48$. Quindi $7.4 < 5^{1.3} < 11.2$. Una calcolatrice dà $5^{1.3} \approx 8.10$.
:::

::: check chk:rexp-compare
1. Confronta $5^{30}$ e $2^{70}$ scrivendo entrambe con esponente 10.
2. Qual è più grande, $0.5^{-\sqrt{2}}$ o $0.5^{-1.5}$?
3. Confronta $2^{\sqrt{2}}$ e $\sqrt{2}^{\,2}$.
4. Dimostra che $3^{\sqrt{5}}$ è compreso tra 9 e 27.
:::
