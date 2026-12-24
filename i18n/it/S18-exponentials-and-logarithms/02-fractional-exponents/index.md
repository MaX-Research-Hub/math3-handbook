---
title: "Radici ed esponenti frazionari"
source: content/S18-exponentials-and-logarithms/02-fractional-exponents/index.md
source_hash: "aa7c6b55"
translator: agent
reviewed_by: ""
---

In S12, Capitolo 7, hai trovato il lato di un serbatoio cubico che contiene $2 \text{ m}^3$. È la radice cubica di 2, scritta $\sqrt[3]{2}$, circa 1.26 m. In S15 hai imparato le potenze $2^3$, $2^0$ e $2^{-3}$, con esponenti interi. La @fig:rtx-opening mostra il serbatoio e queste potenze di 2.

::: figure fig:rtx-opening {fig=s18-rtx-opening width=1}
(a) Un cubo di volume $2 \text{ m}^3$ accanto a un cubo di volume $1 \text{ m}^3$. Il suo spigolo è $\sqrt[3]{2} \approx 1.26$ m. (b) I punti $\left(n, 2^n\right)$ per esponenti interi $n$ da $-2$ a 2. Il punto vuoto in $x = \frac{1}{3}$ ha altezza $\sqrt[3]{2}$. È una potenza di 2?
:::

Esiste una potenza di 2 uguale a $\sqrt[3]{2}$? La regola $\left(a^m\right)^n = a^{mn}$ dà un indizio. Se $2^{1/3}$ ha un significato, allora $\left(2^{1/3}\right)^3 = 2^{1} = 2$. Quindi $2^{1/3}$ deve essere il lato del serbatoio.

In questo capitolo definiamo radici di ogni ordine: radici quadrate, radici cubiche, radici quarte e così via. Dimostriamo le regole per le radici. Poi diamo un significato alle potenze $a^{1/n}$ e $a^{m/n}$ per una base positiva $a$, e dimostriamo che le proprietà delle potenze restano valide. Alla fine vediamo perché una base negativa deve essere esclusa.

::: note {for=teachers}
La radice cubica di S12, Capitolo 7, è il modello. La Sezione 1 definisce la radice $n$-esima e conta le soluzioni di $x^n = c$ per $n$ pari e dispari. La Sezione 2 dimostra le regole per le radici a partire da un fatto: una radice $n$-esima positiva è unica. La Sezione 3 mostra che le proprietà delle potenze impongono $a^{1/n} = \sqrt[n]{a}$, e la Sezione 4 definisce $a^{m/n}$ e dimostra le proprietà per gli esponenti razionali. L'esistenza delle radici si dà per nota, dalla retta dei numeri reali, come in S15 per le radici quadrate; ogni altro enunciato ha una dimostrazione. Il riquadro «Attenzione» della Sezione 4, con $(-8)^{1/3}$ e $(-8)^{2/6}$, è il motivo per cui il libro usa gli esponenti razionali solo per basi positive. Ci vuole tempo per capirla.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare radici cubiche e radici $n$-esime, anche di numeri negativi quando $n$ è dispari;
2. risolvere equazioni come $x^4 = 81$ e $x^5 = -32$, e dire quante soluzioni reali ha $x^n = c$;
3. moltiplicare, dividere e semplificare radici, come $\sqrt[3]{54} = 3\sqrt[3]{2}$;
4. calcolare potenze con esponenti razionali, come $8^{2/3} = 4$ e $27^{-1/3} = \frac{1}{3}$;
5. usare le proprietà delle potenze per gli esponenti razionali, e spiegare perché la base deve essere positiva.

## Che cosa ti serve

Da S12, Capitolo 7, serve la radice cubica (@def:sqr-cube-root). Da S15, Capitolo 1, servono le potenze con esponenti interi e le loro proprietà (@thm:exp-laws-integers). Da S15, Capitolo 2, servono la radice quadrata, le sue regole (@prop:surd-product e @prop:surd-quotient) e la forma più semplice di un radicale. Da S17, Capitolo 6, serve l'idea di funzione iniettiva.
