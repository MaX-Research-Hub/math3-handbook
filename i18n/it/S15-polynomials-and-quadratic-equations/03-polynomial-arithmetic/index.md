---
title: Addizione e moltiplicazione di polinomi
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/index.md
source_hash: "c5956112"
translator: agent
reviewed_by: ""
---

Prendi un foglio di cartone lungo 30 cm e largo 20 cm. Ritaglia un quadrato di lato $x$ cm da ogni angolo e piega verso l'alto le quattro alette per ottenere una scatola aperta (@fig:poly-opening). La base della scatola è lunga $30 - 2x$ cm e larga $20 - 2x$ cm, e la scatola è alta $x$ cm. Quindi il suo volume in cm³ è
$$ V = x(30 - 2x)(20 - 2x). $$
Per $x = 1$ il volume è $1 \cdot 28 \cdot 18 = 504$ cm³, e per $x = 5$ è $5 \cdot 20 \cdot 10 = 1000$ cm³. Quale taglio dà la scatola più grande?

::: figure fig:poly-opening {fig=s15-poly-opening width=1}
(a) Un foglio di 30 cm per 20 cm con un quadrato di lato $x$ ritagliato da ogni angolo. Le linee tratteggiate sono le pieghe. (b) La scatola aperta: la sua base è di $30 - 2x$ per $20 - 2x$ e la sua altezza è $x$.
:::

La formula di $V$ è un prodotto di tre fattori. Moltiplicandoli, otteniamo
$$ V = 4x^3 - 100x^2 + 600x. $$
Questo è un polinomio: una somma di termini, ciascuno formato da un numero moltiplicato per una potenza di $x$. I polinomi sono gli oggetti principali di questo libro. In questo capitolo diamo un nome alle loro parti e impariamo a sommarli, sottrarli e moltiplicarli. Vedremo anche che un polinomio si comporta come un numero intero scritto in base dieci.

::: note {for=teachers}
Il capitolo trasforma l'algebra di S11 in una teoria dei polinomi in una sola lettera. Gli studenti sanno già ridure i termini simili e sviluppare una parentesi; qui le idee nuove sono il grado, il coefficiente direttore e la forma normale, insieme a due fatti sul grado (@prop:poly-degree-sum e @prop:poly-degree-product). Questi fatti tornano nel Capitolo 6, dove mostrano che un'equazione di secondo grado ha al massimo due radici. La Sezione 5 mette in relazione i polinomi con il valore posizionale delle cifre; è anche un modo rapido per controllare uno sviluppo. Gli errori tipici sono un segno meno perso in una sottrazione (@pit:poly-subtract), un termine che manca in un prodotto (@pit:poly-missing-term) e l'idea che una verifica con un solo valore di $x$ dimostri uno sviluppo (@pit:poly-one-value).
:::

## Obiettivi

Dopo questo capitolo saprai:

1. riconoscere se un'espressione è un monomio o un polinomio e trovarne il grado, i coefficienti e il coefficiente direttore;
2. scrivere un polinomio in forma normale e calcolarne il valore per un dato numero;
3. sommare e sottrarre polinomi, e dire che cosa succede al grado;
4. moltiplicare polinomi con il metodo della griglia e dimostrare che il grado di un prodotto è la somma dei gradi;
5. mettere in relazione un polinomio valutato in $x = 10$ con un numero in base dieci, e controllare uno sviluppo con i valori di $x$.

## Che cosa ti serve

Ti servono le proprietà delle potenze con esponenti interi del Capitolo 1, in particolare $x^m x^n = x^{m+n}$. Dall'algebra di S11 ti servono termini, coefficienti e termini simili, la proprietà distributiva e lo sviluppo di una parentesi. Ti serve anche sostituire un numero a una lettera e calcolare il valore di un'espressione.
