---
title: "Quali basi?"
source: content/S18-exponentials-and-logarithms/03-real-exponents/04-rexp-bases.md
source_hash: "eef3ec63"
translator: agent
reviewed_by: ""
---

Finora la base era maggiore di 1. In questa sezione ammettiamo ogni base positiva e spieghiamo perché il libro non scrive mai $b^x$ per una base negativa $b$ e un esponente $x$ che non è un numero intero.

## La base 1 e le basi minori di 1

Per la base 1 non c'è nulla da stringere: ogni potenza razionale di 1 è 1, quindi poniamo $1^x = 1$ per ogni $x$ reale.

Per una base $b$ con $0 < b < 1$, il numero $\frac{1}{b}$ è maggiore di 1, quindi $\left(\frac{1}{b}\right)^x$ ha già un significato. Le proprietà delle potenze ci dicono che cosa deve essere $b^x$.

::: definition def:rexp-small-base (Una base tra 0 e 1)
Sia $0 < b < 1$ e sia $x$ un numero reale. Allora $b^x = \left(\dfrac{1}{b}\right)^{-x}$.
:::

Per un $x$ razionale questa è la vecchia potenza, perché $b^r = \left(\frac{1}{b}\right)^{-r}$ per esponenti razionali. Le proprietà del @thm:rexp-laws valgono anche qui: per esempio $b^x b^y = \left(\frac{1}{b}\right)^{-x}\left(\frac{1}{b}\right)^{-y} = \left(\frac{1}{b}\right)^{-x-y} = b^{x+y}$. La regola d'ordine si capovolge, come nella @prop:rexp-order-small: per $0 < b < 1$ e $x < y$ si ha $b^x > b^y$.

::: example ex:rexp-half-root-two
$\left(\frac{1}{2}\right)^{\sqrt{2}} = 2^{-\sqrt{2}} = \dfrac{1}{2^{\sqrt{2}}} \approx \dfrac{1}{2.665} \approx 0.375$.
:::

La @fig:rexp-bases mostra i grafici per le basi 3, 2, 1, $\frac{1}{2}$ e $\frac{1}{3}$. Tutti passano per il punto $(0, 1)$, perché $b^0 = 1$. Il grafico di $\frac{1}{b}$ è l'immagine simmetrica del grafico di $b$ rispetto all'asse $y$, perché $\left(\frac{1}{b}\right)^x = b^{-x}$. Il Capitolo 4 studia questi grafici come funzioni.

::: figure fig:rexp-bases {fig=s18-rexp-bases width=0.8}
I grafici di $y = b^x$ per $b = 3$, 2, 1, $\frac{1}{2}$ e $\frac{1}{3}$. Tutti passano per $(0, 1)$. I grafici di $2$ e $\frac{1}{2}$ sono immagini simmetriche rispetto all'asse $y$, e lo stesso vale per i grafici di $3$ e $\frac{1}{3}$.
:::

## La base 0

Per $x > 0$ è naturale porre $0^x = 0$. Per $x < 0$ la potenza sarebbe $\frac{1}{0^{-x}} = \frac{1}{0}$, che non ha significato. La potenza $0^0$ è una storia lunga, e S15 l'ha lasciata da parte. In questo libro la base di $b^x$ è sempre positiva, quindi la base 0 non compare.

## Basi negative

Per un esponente intero una base negativa non crea problemi: $(-2)^3 = -8$ e $(-2)^{-2} = \frac{1}{4}$. I guai cominciano con le frazioni. Nel Capitolo 2 abbiamo incontrato il caso di $(-8)^{1/3}$ e $(-8)^{2/6}$. La radice cubica di $-8$ è $-2$, ma $(-8)^{2/6}$ letta come $\sqrt[6]{(-8)^2} = \sqrt[6]{64}$ dà $2$. Due nomi di uno stesso esponente, $\frac{1}{3} = \frac{2}{6}$, danno due valori diversi.

Anche se usiamo solo frazioni ai minimi termini con denominatori dispari, dove una radice dispari di un numero negativo esiste, i punti non formano una curva. La @fig:rexp-negative mostra i punti $\left(\frac{p}{q}, (-2)^{p/q}\right)$ per $q$ dispari con $q \le 9$. Un numeratore pari dà una potenza positiva, e un numeratore dispari dà una potenza negativa. Intorno a ogni esponente ci sono punti di entrambi i tipi, circa a $2^x$ sopra l'asse e circa a $-2^x$ sotto.

::: figure fig:rexp-negative {fig=s18-rexp-negative width=0.85}
I punti $\left(\frac{p}{q}, (-2)^{p/q}\right)$ per frazioni $\frac{p}{q}$ ai minimi termini tra 0 e 2 con $q = 1, 3, 5, 7, 9$. I punti pieni hanno numeratore pari e stanno sopra l'asse. I cerchietti vuoti hanno numeratore dispari e stanno sotto. Le curve tratteggiate sono $y = 2^x$ e $y = -2^x$.
:::

Quindi non c'è nessuna morsa per $(-2)^{\sqrt{2}}$: le potenze vicine all'esponente $\sqrt{2}$ non si avvicinano a un solo numero. Le proprietà delle potenze forniscono una seconda ragione, con una dimostrazione di una riga.

::: proposition prop:rexp-no-negative (Nessuna potenza reale per una base negativa)
Non esiste un numero reale $c$ con $c^2 = -2$. Quindi nessun significato di $(-2)^{1/2}$ come numero reale può soddisfare la proprietà $\left(b^x\right)^y = b^{xy}$, che darebbe $\left((-2)^{1/2}\right)^2 = (-2)^1 = -2$.
:::

::: proof
Per ogni numero reale $c$, il quadrato $c^2 = c \cdot c$ è un prodotto di due numeri con lo stesso segno, oppure è 0, quindi $c^2 \ge 0$. Ma $-2 < 0$.
:::

::: pitfall pit:rexp-calculator (La calcolatrice sa tutto)
Kim digita $(-8)^{\wedge}(1/3)$ sulla calcolatrice e ottiene un errore, oppure un numero strano con $i$ dentro. Poi digita $(-8)^{\wedge}(2/6)$ e ottiene 2. La calcolatrice non è rotta. Le potenze con esponente frazionario richiedono una base positiva. Per la radice cubica di $-8$, scrivi $\sqrt[3]{-8} = -2$ e usa le regole per le radici dispari del Capitolo 2.
:::

D'ora in poi, la base di una potenza con esponente reale è un numero positivo. Il risultato è sempre positivo: $b^x > 0$ per ogni $b > 0$ e ogni $x$ reale.

::: check chk:rexp-bases
1. Scrivi $\left(\frac{1}{3}\right)^{\pi}$ come potenza di 3 e stabilisci se è maggiore o minore di $\left(\frac{1}{3}\right)^{3}$.
2. Quali dei punti $(0, 1)$, $(1, 2)$ e $(-1, 2)$ appartengono al grafico di $y = \left(\frac{1}{2}\right)^x$?
3. Calcola $(-2)^{1/3}$, $(-2)^{2/3}$ e $(-2)^{3/3}$ come numeri reali, con radici dispari. Stanno sopra o sotto l'asse?
4. Perché il libro non definisce $(-3)^{\sqrt{2}}$?
:::
