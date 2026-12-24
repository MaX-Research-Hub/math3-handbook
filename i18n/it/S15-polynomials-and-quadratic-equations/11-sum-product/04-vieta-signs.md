---
title: "I segni delle radici e verifiche rapide"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/04-vieta-signs.md
source_hash: "fee0fd88"
translator: agent
reviewed_by: ""
---

L'equazione $3x^2 + 100x - 1 = 0$ ha una radice positiva? La formula risolutiva risponde dopo un po' di calcoli. Le formule di Viète rispondono subito: il prodotto delle radici è $-\frac13 < 0$, quindi una radice è positiva e l'altra è negativa. In questa sezione leggiamo i segni delle radici dai coefficienti e verifichiamo rapidamente le soluzioni.

## I segni dalla somma e dal prodotto

::: proposition prop:vieta-signs (I segni delle radici)
Sia $a \ne 0$ e considera $ax^2 + bx + c = 0$ con $D = b^2 - 4ac$, $S = -\frac{b}{a}$ e $P = \frac{c}{a}$.

1. Se $P < 0$, allora $D > 0$ e l'equazione ha due radici di segno opposto.
2. L'equazione ha due radici positive (anche uguali) esattamente quando $D \ge 0$, $S > 0$ e $P > 0$.
3. L'equazione ha due radici negative (anche uguali) esattamente quando $D \ge 0$, $S < 0$ e $P > 0$.
4. Se $P = 0$, allora una radice è 0 e l'altra è $S$.
:::

::: proof
1. $P = \frac{c}{a} < 0$ significa che $a$ e $c$ hanno segno opposto, quindi $ac < 0$. Allora $D = b^2 - 4ac > b^2 \ge 0$ e ci sono due radici $r$ e $s$. Il loro prodotto $rs = P$ è negativo, quindi una è positiva e l'altra è negativa.

2. Supponi che le due radici siano positive. Allora le radici esistono, quindi $D \ge 0$, e $S = r + s > 0$ e $P = rs > 0$. Viceversa, supponi che $D \ge 0$, $S > 0$ e $P > 0$. Allora le radici $r$ e $s$ esistono. Poiché $rs > 0$, nessuna delle due è 0 e hanno lo stesso segno. Se fossero entrambe negative, sarebbe $r + s < 0$, ma $S > 0$. Quindi sono entrambe positive.

3. La dimostrazione è la stessa del punto 2, con i segni della somma scambiati.

4. Se $P = 0$, allora $c = 0$ e $ax^2 + bx = x(ax + b)$. Le radici sono $0$ e $-\frac{b}{a} = S$.
:::

Il punto 1 non ha bisogno del discriminante: quando $a$ e $c$ hanno segno opposto, le radici esistono sempre. I punti 2 e 3 invece ne hanno bisogno. L'equazione $x^2 + x + 1 = 0$ ha $S = -1 < 0$ e $P = 1 > 0$, ma non ha radici.

::: example ex:vieta-signs
(a) $2x^2 - 9x + 4 = 0$. Qui $D = 81 - 32 = 49 > 0$, $S = \frac92 > 0$ e $P = 2 > 0$. Entrambe le radici sono positive. (Sono 4 e $\frac12$.)

(b) $x^2 + 7x + 11 = 0$. Qui $D = 49 - 44 = 5 > 0$, $S = -7 < 0$ e $P = 11 > 0$. Entrambe le radici sono negative.

(c) $3x^2 + 100x - 1 = 0$. Qui $P = -\frac13 < 0$. Le radici hanno segno opposto. La somma $S = -\frac{100}{3}$ è negativa, quindi la radice negativa è più lontana da 0 della positiva.
:::

Quando $a > 0$, la parabola $y = ax^2 + bx + c$ ha la concavità rivolta verso l'alto e interseca l'asse $y$ all'altezza $c$. La @fig:vieta-signs-graphs mostra i tre casi. Se $c < 0$, il grafico sta sotto l'asse $x$ in $x = 0$ e sopra l'asse $x$ quando $x$ è molto lontano da 0, a sinistra e a destra. Quindi interseca l'asse $x$ una volta su ciascun lato di 0. È il punto 1 della proposizione, visto sul disegno.

::: figure fig:vieta-signs-graphs {fig=s15-vieta-signs-graphs width=1}
Tre parabole con concavità verso l'alto e le loro radici. (a) $y = x^2 - 5x + 4$: $S = 5$, $P = 4$, due radici positive. (b) $y = x^2 + 5x + 4$: $S = -5$, $P = 4$, due radici negative. (c) $y = x^2 - 2x - 3$: $P = -3$, radici di segno opposto, e il grafico interseca l'asse $y$ sotto 0.
:::

La @fig:vieta-sign-regions raccoglie tutti i casi nel piano dei valori $S$ e $P$ della Sezione 2. Sotto l'asse $S$ le radici hanno segno opposto. Tra l'asse $S$ e la parabola le radici hanno il segno di $S$. Sopra la parabola non ci sono radici.

::: figure fig:vieta-sign-regions {fig=s15-vieta-sign-regions width=0.8}
I segni delle radici per ogni punto $(S, P)$. Sopra la parabola $P = \frac{S^2}{4}$: nessuna radice. Tra la parabola e l'asse $S$: due radici positive a destra, due radici negative a sinistra. Sotto l'asse $S$: radici di segno opposto.
:::

## Le radici 1 e $-1$

Due verifiche rapide permettono di trovare una radice senza alcuna formula.

::: proposition prop:vieta-one-root (Quando 1 o $-1$ è una radice)
Sia $a \ne 0$.

1. Se $a + b + c = 0$, allora le radici di $ax^2 + bx + c = 0$ sono $1$ e $\frac{c}{a}$.
2. Se $a - b + c = 0$, allora le radici di $ax^2 + bx + c = 0$ sono $-1$ e $-\frac{c}{a}$.
:::

::: proof
1. In $x = 1$ il polinomio vale $a + b + c = 0$, quindi $1$ è una radice. Allora $D \ge 0$ e per il @thm:vieta-formulas il prodotto delle radici è $\frac{c}{a}$. Quindi l'altra radice è $\frac{c}{a} \div 1 = \frac{c}{a}$.

2. In $x = -1$ il valore è $a - b + c = 0$, quindi $-1$ è una radice, e l'altra radice è $\frac{c}{a} \div (-1) = -\frac{c}{a}$.
:::

::: example ex:vieta-one-root
(a) $5x^2 - 3x - 2 = 0$. Qui $5 - 3 - 2 = 0$, quindi le radici sono $1$ e $-\frac25$.

(b) $2023x^2 + 2024x + 1 = 0$. Qui $2023 - 2024 + 1 = 0$, quindi le radici sono $-1$ e $-\frac{1}{2023}$. Con la formula risolutiva servirebbero numeri grandi.
:::

## Verificare una soluzione

Dopo aver risolto un'equazione, le formule di Viète danno una verifica rapida. Somma le radici e moltiplicale, poi confronta con $-\frac{b}{a}$ e $\frac{c}{a}$.

::: example ex:vieta-check-solution
Uno studente ha risolto $2x^2 + 3x - 5 = 0$ e ha scritto le radici $1$ e $\frac52$. Verifica: la somma dovrebbe essere $-\frac32$, ma $1 + \frac52 = \frac72$. La risposta è sbagliata. Anche il prodotto $\frac52$ ha il segno sbagliato: dovrebbe essere $-\frac52$. Poiché $2 + 3 - 5 = 0$, la radice 1 è corretta, e l'altra radice è $\frac{c}{a} = -\frac52$. Ora la somma è $1 - \frac52 = -\frac32$ e la risposta supera la verifica.
:::

::: pitfall pit:vieta-check-not-proof (Una verifica non è una soluzione)
Due numeri che superano la verifica della somma e del prodotto sono le radici, per la @prop:vieta-converse. Ma una verifica che riguarda solo la somma, o solo il prodotto, non dimostra nulla. I numeri $2$ e $3$ hanno prodotto 6, come le radici di $x^2 - 7x + 6 = 0$, ma le radici sono 1 e 6. Controlla sia la somma sia il prodotto.
:::

::: check chk:vieta-signs
1. Senza risolvere, trova i segni delle radici: (a) $x^2 - 8x + 5 = 0$ (b) $4x^2 + 9x + 2 = 0$ (c) $2x^2 - x - 7 = 0$ (d) $x^2 - 3x + 4 = 0$.
2. Risolvi con la @prop:vieta-one-root: (a) $3x^2 - 7x + 4 = 0$ (b) $4x^2 + 3x - 1 = 0$.
3. Uno studente dice che le radici di $x^2 - 2x - 15 = 0$ sono $-5$ e $3$. Verifica la risposta e correggila.
:::
