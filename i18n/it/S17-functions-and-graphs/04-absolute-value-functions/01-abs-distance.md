---
title: "Il valore assoluto come distanza"
source: content/S17-functions-and-graphs/04-absolute-value-functions/01-abs-distance.md
source_hash: "787bdc6c"
translator: agent
reviewed_by: ""
---

In S10 il valore assoluto $|a|$ è la distanza del numero $a$ da 0 sulla retta dei numeri (la @def:opp-absolute-value). Quindi $|-5| = 5$ e $|5| = 5$. In questa sezione trasformiamo questa idea in una formula e dimostriamo le regole che servono nel resto del capitolo.

## La formula in due casi

Le regole di S10 (la @prop:opp-abs-rules) contengono già la formula. Un numero positivo o nullo è la propria distanza da 0. Un numero negativo $a$ si trova $-a$ unità a sinistra di 0.

::: proposition prop:abs-cases (Il valore assoluto in due casi)
Per ogni numero reale $a$,
$$|a| = \begin{cases} a & \text{se } a \ge 0, \\ -a & \text{se } a < 0. \end{cases}$$
:::

La seconda riga spesso sorprende: $|a| = -a$ per $a$ negativo. Il segno «meno» in $-a$ non rende negativo il risultato. Per $a = -7$ la formula dà $-a = -(-7) = 7$.

::: example ex:abs-cases-use (Togliere le barre)
Scrivi $|x - 4|$ senza barre.

Il numero all'interno è $x - 4$. È positivo o nullo quando $x \ge 4$, e negativo quando $x < 4$. Quindi
$$|x - 4| = \begin{cases} x - 4 & \text{se } x \ge 4, \\ 4 - x & \text{se } x < 4. \end{cases}$$
Per $x = 1$ la seconda riga dà $4 - 1 = 3$, e infatti $|1 - 4| = |-3| = 3$.
:::

## La distanza tra due numeri

La distanza da $a$ a $b$ sulla retta dei numeri è la lunghezza del segmento che li unisce. È il numero maggiore meno il numero minore.

::: proposition prop:abs-distance (Distanza sulla retta dei numeri)
Per tutti i numeri reali $a$ e $b$, la distanza tra $a$ e $b$ sulla retta dei numeri è $|a - b|$. Inoltre $|a - b| = |b - a|$.
:::

::: proof
Se $a \ge b$, la distanza è $a - b$. Questo numero è positivo o nullo, quindi è uguale a $|a - b|$ per la @prop:abs-cases. Se $a < b$, la distanza è $b - a$. Ora $a - b$ è negativo, quindi $|a - b| = -(a - b) = b - a$ per la @prop:abs-cases. In entrambi i casi la distanza è $|a - b|$. La distanza da $a$ a $b$ è la distanza da $b$ a $a$, quindi $|a - b| = |b - a|$.
:::

La @fig:abs-distance mostra due esempi. La distanza tra $-2$ e 3 è $|-2 - 3| = |-5| = 5$. La distanza tra $-4$ e $-1$ è $|-4 - (-1)| = |-3| = 3$.

::: figure fig:abs-distance {fig=s17-abs-distance width=0.8}
(a) La distanza tra $-2$ e 3 è $|-2 - 3| = 5$. (b) La distanza tra $-4$ e $-1$ è $|-4 - (-1)| = 3$.
:::

Questa lettura trasforma molte frasi in formule. «Il numero $x$ dista meno di 2 unità da 5» diventa $|x - 5| < 2$. «Il numero $x$ dista 3 unità da $-1$» diventa $|x - (-1)| = 3$, cioè $|x + 1| = 3$. Il segno dentro le barre è opposto al segno del punto: $|x + 1|$ è la distanza da $x$ a $-1$.

::: example ex:abs-distance-read (Leggere le barre come distanza)
Trova tutti gli $x$ tali che $|x + 1| = 3$.

L'equazione dice che $x$ dista 3 unità da $-1$. Sulla retta dei numeri ci si sposta di 3 unità a destra di $-1$ e di 3 unità a sinistra. Quindi $x = 2$ oppure $x = -4$. Verifica: $|2 + 1| = 3$ e $|-4 + 1| = |-3| = 3$.
:::

## Prodotti e quozienti

Il valore assoluto di un prodotto è il prodotto dei valori assoluti. La dimostrazione usa la radice di un quadrato di S15: $\sqrt{a^2} = |a|$ per ogni $a$ (la @prop:surd-sqrt-square).

::: proposition prop:abs-product (Prodotti e quozienti)
Per tutti i numeri reali $a$ e $b$, $|ab| = |a| \cdot |b|$. Se $b \ne 0$, allora $\left|\frac ab\right| = \frac{|a|}{|b|}$.
:::

::: proof
Per la @prop:surd-sqrt-square, $|ab| = \sqrt{(ab)^2} = \sqrt{a^2 b^2}$. La radice di un prodotto di due numeri positivi o nulli è il prodotto delle radici, quindi $\sqrt{a^2 b^2} = \sqrt{a^2} \cdot \sqrt{b^2} = |a| \cdot |b|$.

Per il quoziente, sia $q = \frac ab$. Allora $a = qb$, quindi $|a| = |q| \cdot |b|$ per la prima parte. Poiché $b \ne 0$, anche $|b| \ne 0$, e $|q| = \frac{|a|}{|b|}$.
:::

Due casi particolari sono frequenti. Con $b = -1$ si ottiene $|-a| = |a|$, la regola di S10. Con $a = b$ si ottiene $|a^2| = |a|^2$, e poiché $a^2 \ge 0$, questo vuol dire $a^2 = |a|^2$.

::: example ex:abs-factor-out (Raccogliere un fattore dalle barre)
Per la @prop:abs-product, $|2x - 6| = |2(x - 3)| = 2|x - 3|$ e $|-3x| = 3|x|$. Inoltre $|5 - x| = |-(x - 5)| = |x - 5|$. La distanza da $x$ a 5 è la distanza da 5 a $x$.
:::

## La disuguaglianza triangolare

Per le somme l'uguaglianza non vale sempre. Prendi $a = 3$ e $b = -5$. Allora $|a + b| = |-2| = 2$, ma $|a| + |b| = 8$. Qui la somma dei valori assoluti è troppo grande. Non è mai troppo piccola.

::: theorem thm:abs-triangle (Disuguaglianza triangolare)
Per tutti i numeri reali $a$ e $b$, $|a + b| \le |a| + |b|$. L'uguaglianza vale esattamente quando $ab \ge 0$, cioè quando $a$ e $b$ non hanno segni opposti.
:::

::: proof
Entrambi i membri sono positivi o nulli, quindi confrontiamo i loro quadrati. Per la @prop:abs-product, $|a|^2 = a^2$, $|b|^2 = b^2$ e $|a| \cdot |b| = |ab|$. Quindi
$$(|a| + |b|)^2 - |a + b|^2 = a^2 + 2|ab| + b^2 - (a^2 + 2ab + b^2) = 2(|ab| - ab).$$
Per la @prop:abs-cases, $|ab| - ab = 0$ quando $ab \ge 0$, e $|ab| - ab = -2ab > 0$ quando $ab < 0$. Quindi la differenza dei quadrati è positiva o nulla, ed è nulla esattamente quando $ab \ge 0$.

Resta da passare dai quadrati ai numeri. Sia $u = |a + b|$ e $v = |a| + |b|$, entrambi positivi o nulli. Se $u > v$, allora $u^2 > v^2$, perché $u^2 - v^2 = (u - v)(u + v)$ ed entrambi i fattori sono positivi. Abbiamo dimostrato che $u^2 \le v^2$, quindi $u \le v$. Allo stesso modo, $u^2 = v^2$ dà $u = v$, e $u = v$ dà $u^2 = v^2$. Quindi l'uguaglianza vale esattamente quando $ab \ge 0$.
:::

Il nome deriva dalla geometria. In un triangolo, un lato non è mai più lungo della somma degli altri due lati. Sulla retta dei numeri, il percorso che va da 0 ad $a$ e poi si sposta ancora di $b$ ha lunghezza $|a| + |b|$. Termina in $a + b$, che dista $|a + b|$ da 0. Il percorso è più lungo della distanza quando cambia verso, e questo accade quando $a$ e $b$ hanno segni opposti.

::: example ex:abs-triangle-use (Una limitazione con la disuguaglianza triangolare)
Sia $|x| \le 2$. Trova un limite superiore per $|x^2 - 3x + 1|$.

Usando due volte il @thm:abs-triangle e la @prop:abs-product,
$$|x^2 - 3x + 1| \le |x^2| + |3x| + 1 = |x|^2 + 3|x| + 1 \le 4 + 6 + 1 = 11.$$
Il limite 11 è raggiunto in $x = -2$: $4 + 6 + 1 = 11$. In quel punto tutti e tre i termini sono positivi.
:::

::: pitfall pit:abs-minus-x (Le barre non eliminano i segni meno)
Un errore comune è «$|-x| = x$» oppure «$|a - b| = a + b$». Le barre non trasformano ogni segno meno in un segno più. La regola è $|-x| = |x|$, e $|-x| = x$ vale solo per $x \ge 0$. Per $x = -3$, $|-x| = 3$, non $-3$. Allo stesso modo, $|a - b|$ è una distanza, e $|a + b| = |a| + |b|$ vale solo quando $a$ e $b$ non hanno segni opposti.
:::

::: check chk:abs-distance
1. Scrivi $|2x + 5|$ senza barre, nei due casi.
2. Calcola la distanza tra $-3.5$ e 2, e tra $-7$ e $-12$.
3. Scrivi la frase «il numero $t$ dista al più 4 unità da $-2$» con i valori assoluti.
4. Trova $a$ e $b$ tali che $|a + b| < |a| + |b|$, e trova $a$ e $b$ tali che $|a + b| = |a| + |b|$ e $a \ne b$.
:::
