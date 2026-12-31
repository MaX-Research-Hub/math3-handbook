---
title: Tre curve
source: content/G6-riemann-surfaces/08-algebraic-curves/01-acrv-examples.md
source_hash: "ea5dcabc"
translator: agent
reviewed_by: ""
---

Il volume ha incontrato più volte tre superfici compatte: un toro, la superficie $y^2 = x^5 - 1$ e la quartica di Klein. Ognuna di esse è una curva data da polinomi. Raccogliamo quello che sappiamo di queste curve e chiediamoci quanto sono speciali.

::: example ex:acrv-torus (Un toro come cubica)
Sia $X = \mathbb{C}/\Lambda$. Per la @prop:divl-torus-cubic l'applicazione $(\wp : \wp' : 1)$ è un embedding di $X$ in $\mathbb{P}^2$ con immagine $Y^2 Z = 4 X^3 - g_2 X Z^2 - g_3 Z^3$. Per il @thm:ell-rational-in-wp ogni funzione meromorfa su $X$ è un'espressione razionale in $\wp$ e $\wp'$. L'equazione stessa nasce da un conteggio. Le sette funzioni
$$ 1, \ \wp, \ \wp', \ \wp^2, \ \wp \wp', \ \wp^3, \ \wp'^2 $$ {#eq:acrv-seven}
hanno poli di ordine al più $6$ in $0$ e nessun altro. Appartengono a $L(6 [0])$, che ha dimensione $6$ per la @prop:divl-torus-spaces. Quindi soddisfano una relazione lineare, e questa relazione è l'equazione cubica.
:::

::: example ex:acrv-genus-two (Una superficie di genere 2)
Sia $X$ la superficie compatta di $y^2 = x^5 - 1$, con la seconda carta $v^2 = u - u^6$ dell'@eq:rsurf-second-chart, dove $u = 1/x$ e $v = y/x^3$. In $\infty$ le funzioni $x$ e $y$ hanno poli di ordine rispettivamente $2$ e $5$. Le dieci funzioni
$$ 1, \ x, \ x^2, \ y, \ x^3, \ xy, \ x^4, \ x^2 y, \ x^5, \ y^2 $$ {#eq:acrv-ten}
appartengono a $L(10 \infty)$, che ha dimensione $9$ per la @prop:divl-hyperelliptic-basis. Anche qui esiste una relazione lineare, $y^2 - x^5 + 1 = 0$. La chiusura proiettiva della curva in $\mathbb{P}^2$ è singolare nel suo punto all'infinito. Ma $(1 : x : x^2 : y)$ è un embedding di $X$ in $\mathbb{P}^3$ (@ex:divl-genus-two-map).
:::

::: example ex:acrv-klein (La quartica di Klein)
La curva $x^3 y + y^3 z + z^3 x = 0$ in $\mathbb{P}^2$ è liscia (@prop:rsurf-fermat-klein-smooth) e connessa di genere $3$ (@prop:brc-plane-curve-genus). Qui la superficie è data fin dall'inizio come curva proiettiva. Ponendo $z = 1$, l'equazione $y^3 + x^3 y + x = 0$ ha grado $3$ in $y$, quindi la funzione $x$ ha grado $3$.
:::

In tutti e tre i casi siamo partiti da funzioni o da un'equazione. Una superficie di Riemann compatta astratta $X$ ha solo le sue carte. Questo capitolo dimostra che è comunque una curva in qualche $\mathbb{P}^n$, l'insieme degli zeri comuni di alcuni polinomi. Il primo strumento è l'algebra della Sezione 8.2: due funzioni meromorfe qualsiasi su $X$ soddisfano un'equazione polinomiale.

::: check chk:acrv-examples
1. Nell'@eq:acrv-seven, trova l'ordine del polo di ogni funzione e verifica che gli ordini $0, 2, 3, 4, 5, 6$ compaiano tutti.
2. Nell'@eq:acrv-ten, quali due funzioni hanno lo stesso ordine di polo?
3. Per la quartica di Klein con $z = 1$, trova il grado della funzione $y$.
:::
