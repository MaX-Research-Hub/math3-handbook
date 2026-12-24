---
title: Radicali al denominatore
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/04-surd-denominators.md
source_hash: "e44b5115"
translator: agent
reviewed_by: ""
---

Quanto vale $\frac{1}{\sqrt{2}}$ come decimale? Prima delle calcolatrici, per dividere 1 per $1.41421356$ a mano bisognava fare una lunga serie di calcoli. Ma $\frac{1}{\sqrt{2}} = \frac{\sqrt{2}}{2}$, perché $\frac{1}{\sqrt{2}} \cdot \frac{\sqrt{2}}{\sqrt{2}} = \frac{\sqrt{2}}{2}$. La metà di $1.41421356$ è $0.70710678$, e questo si trova facilmente a mano. Una frazione con un numero intero al denominatore è più facile da calcolare, da confrontare e da sommare.

::: definition def:surd-rationalize (Razionalizzare il denominatore)
**Razionalizzare il denominatore** di una frazione significa scrivere la frazione in una forma con il denominatore razionale, senza radicali.
:::

## Un radicale al denominatore

Quando il denominatore è $k\sqrt{b}$ con $b > 0$, moltiplichiamo numeratore e denominatore per $\sqrt{b}$. Il valore non cambia, perché moltiplichiamo per $\frac{\sqrt{b}}{\sqrt{b}} = 1$. Il denominatore diventa $k\sqrt{b}\sqrt{b} = kb$.

::: example ex:surd-one-root
(a) $\dfrac{6}{\sqrt{3}} = \dfrac{6\sqrt{3}}{\sqrt{3}\sqrt{3}} = \dfrac{6\sqrt{3}}{3} = 2\sqrt{3}$.

(b) $\dfrac{5}{2\sqrt{5}} = \dfrac{5\sqrt{5}}{2 \cdot 5} = \dfrac{\sqrt{5}}{2}$.

(c) $\sqrt{\dfrac{2}{3}} = \dfrac{\sqrt{2}}{\sqrt{3}} = \dfrac{\sqrt{2}\sqrt{3}}{3} = \dfrac{\sqrt{6}}{3}$.

(d) $\dfrac{1}{\sqrt{8}} = \dfrac{1}{2\sqrt{2}} = \dfrac{\sqrt{2}}{4}$. Qui prima semplifichiamo $\sqrt{8}$. Poi basta un fattore $\sqrt{2}$, e i numeri restano piccoli.
:::

::: example ex:surd-not-rationalized
La frazione $\frac{\sqrt{3}}{\sqrt{12}}$ ha un radicale al denominatore, quindi il denominatore non è razionalizzato. Ma non è affatto un radicale: per la regola del quoziente, $\frac{\sqrt{3}}{\sqrt{12}} = \sqrt{\frac{3}{12}} = \sqrt{\frac{1}{4}} = \frac{1}{2}$. Semplifica sempre prima.
:::

## Una somma al denominatore

E $\frac{1}{\sqrt{3} - 1}$? Se moltiplichiamo per $\sqrt{3}$, il denominatore diventa $3 - \sqrt{3}$, che ha ancora un radicale. L'idea è moltiplicare per $\sqrt{3} + 1$. Nell'@ex:surd-expand (d) abbiamo visto che un prodotto così elimina i radicali. Qui,
$$ \left(\sqrt{3} - 1\right)\left(\sqrt{3} + 1\right) = 3 + \sqrt{3} - \sqrt{3} - 1 = 2. $$

::: definition def:surd-conjugate (Radicale coniugato)
Siano $p$, $q$ e $r$ numeri razionali con $r > 0$, $q \ne 0$ e $\sqrt{r}$ un radicale. Il **radicale coniugato** di $p + q\sqrt{r}$ è $p - q\sqrt{r}$. Allo stesso modo, il coniugato di $\sqrt{a} + \sqrt{b}$ è $\sqrt{a} - \sqrt{b}$.
:::

Quindi il coniugato di $2 + 3\sqrt{5}$ è $2 - 3\sqrt{5}$, il coniugato di $\sqrt{3} - 1 = -1 + \sqrt{3}$ è $-1 - \sqrt{3}$, e il coniugato di $\sqrt{7} - \sqrt{2}$ è $\sqrt{7} + \sqrt{2}$. Il segno cambia solo davanti alla parte con il radicale. Per $\sqrt{3} - 1$ possiamo usare anche $\sqrt{3} + 1$: è $-1$ volte il coniugato, e fa lo stesso lavoro.

::: example ex:surd-not-conjugate
Il numero $-2 - 3\sqrt{5}$ non è il coniugato di $2 + 3\sqrt{5}$: entrambi i segni sono cambiati, quindi è l'opposto. Il prodotto $\left(2 + 3\sqrt{5}\right)\left(-2 - 3\sqrt{5}\right) = -\left(2 + 3\sqrt{5}\right)^2 = -49 - 12\sqrt{5}$ ha ancora un radicale.
:::

::: proposition prop:surd-conjugate-product (Un radicale per il suo coniugato)
Siano $p$, $q$ e $r$ numeri razionali con $r \ge 0$. Allora
$$ \left(p + q\sqrt{r}\right)\left(p - q\sqrt{r}\right) = p^2 - q^2 r, $$
e questo numero è razionale. Se $\sqrt{r}$ è un radicale e $p$ e $q$ non sono entrambi nulli, il numero non è 0.
:::

::: proof
Sviluppiamo per la proprietà distributiva:
$$ \left(p + q\sqrt{r}\right)\left(p - q\sqrt{r}\right) = p^2 - pq\sqrt{r} + pq\sqrt{r} - q^2\left(\sqrt{r}\right)^2 = p^2 - q^2 r. $$
I termini centrali si annullano. Il risultato è ottenuto da numeri razionali con prodotti e una differenza, quindi è razionale. Supponiamo ora che $\sqrt{r}$ sia un radicale e che $p^2 - q^2 r = 0$. Se $q \ne 0$, allora $r = \frac{p^2}{q^2}$, quindi $\sqrt{r} = \left|\frac{p}{q}\right|$ per la @prop:surd-sqrt-square. Questo è un numero razionale, e un radicale non lo è mai. Quindi $q = 0$, e allora $p^2 = 0$ dà $p = 0$.
:::

La @fig:surd-conjugate mostra l'identità alla base della dimostrazione, per numeri positivi $x > y$: $(x + y)(x - y) = x^2 - y^2$. Il Capitolo 4 studia a fondo questa identità, la differenza di quadrati.

::: figure fig:surd-conjugate {fig=s15-surd-conjugate width=0.9}
(a) Un quadrato di lato $x$ con un quadrato di lato $y$ ritagliato in un angolo lascia l'area $x^2 - y^2$. (b) Ritaglia la striscia scura, ruotala e mettila alla fine della parte chiara. Il risultato è un rettangolo con lati $x + y$ e $x - y$. Quindi $(x + y)(x - y) = x^2 - y^2$. Con $x = \sqrt{3}$ e $y = 1$ si ottiene $\left(\sqrt{3} + 1\right)\left(\sqrt{3} - 1\right) = 2$.
:::

Per razionalizzare un denominatore $p + q\sqrt{r}$, moltiplichiamo numeratore e denominatore per il suo radicale coniugato. La proposizione dice che il nuovo denominatore è razionale e diverso da 0.

::: example ex:surd-conjugate
(a) $\dfrac{1}{\sqrt{3} - 1} = \dfrac{\sqrt{3} + 1}{\left(\sqrt{3} - 1\right)\left(\sqrt{3} + 1\right)} = \dfrac{\sqrt{3} + 1}{3 - 1} = \dfrac{\sqrt{3} + 1}{2}$.

(b) $\dfrac{4}{3 + \sqrt{5}} = \dfrac{4\left(3 - \sqrt{5}\right)}{9 - 5} = 3 - \sqrt{5}$.

(c) $\dfrac{\sqrt{2}}{\sqrt{6} + \sqrt{2}} = \dfrac{\sqrt{2}\left(\sqrt{6} - \sqrt{2}\right)}{6 - 2} = \dfrac{\sqrt{12} - 2}{4} = \dfrac{2\sqrt{3} - 2}{4} = \dfrac{\sqrt{3} - 1}{2}$.

(d) $\dfrac{1 + \sqrt{2}}{1 - \sqrt{2}} = \dfrac{\left(1 + \sqrt{2}\right)^2}{1 - 2} = -\left(3 + 2\sqrt{2}\right) = -3 - 2\sqrt{2}$.
:::

Verifichiamo (a) con i decimali. Il membro di sinistra è $\frac{1}{0.7320508} \approx 1.3660$, e il membro di destra è $\frac{2.7320508}{2} \approx 1.3660$. I valori coincidono.

::: pitfall pit:surd-conjugate-sign (Il denominatore diventa sempre positivo?)
No, e non è un problema. Nell'@ex:surd-conjugate (d) il nuovo denominatore è $1 - 2 = -1$. Un denominatore negativo va bene; si porta il segno davanti. L'errore da evitare è cambiare il segno solo al denominatore: il numeratore va moltiplicato per lo stesso coniugato.
:::

## Confrontare radicali con il coniugato

Il coniugato aiuta anche a confrontare radicali vicini.

::: example ex:surd-compare-conjugate
Qual è maggiore, $\sqrt{11} - \sqrt{10}$ oppure $\sqrt{10} - \sqrt{9}$? Ogni differenza $\sqrt{n + 1} - \sqrt{n}$ è positiva, e la moltiplichiamo per $\frac{\sqrt{n + 1} + \sqrt{n}}{\sqrt{n + 1} + \sqrt{n}} = 1$:
$$ \sqrt{n + 1} - \sqrt{n} = \frac{(n + 1) - n}{\sqrt{n + 1} + \sqrt{n}} = \frac{1}{\sqrt{n + 1} + \sqrt{n}}. $$
Per $n = 10$ il denominatore $\sqrt{11} + \sqrt{10}$ è maggiore del denominatore $\sqrt{10} + \sqrt{9}$ per $n = 9$. Un denominatore maggiore dà una frazione minore. Quindi $\sqrt{11} - \sqrt{10} < \sqrt{10} - \sqrt{9}$.
:::

L'esempio spiega la @fig:surd-graph. I passi $\sqrt{n + 1} - \sqrt{n}$ diventano sempre più piccoli al crescere di $n$, quindi il grafico di $y = \sqrt{x}$ sale sempre più lentamente.

::: check chk:surd-denominators
1. Razionalizza i denominatori: $\dfrac{10}{\sqrt{5}}$, $\dfrac{3}{2\sqrt{6}}$, $\dfrac{1}{\sqrt{12}}$.
2. Scrivi il radicale coniugato di $5 - 2\sqrt{3}$ e calcola il prodotto dei due.
3. Razionalizza il denominatore di $\dfrac{2}{\sqrt{5} + 1}$.
:::
