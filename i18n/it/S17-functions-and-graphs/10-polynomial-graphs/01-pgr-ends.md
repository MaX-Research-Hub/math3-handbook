---
title: "Gli estremi del grafico"
source: content/S17-functions-and-graphs/10-polynomial-graphs/01-pgr-ends.md
source_hash: "a2f44cc8"
translator: agent
reviewed_by: ""
---

Lontano dall'origine, il grafico di un polinomio assomiglia al grafico del suo termine di grado massimo. In questa sezione rendiamo preciso questo fatto. Troviamo un numero oltre il quale gli altri termini non possono cambiare il segno, e leggiamo i due estremi del grafico dal grado e dal segno del coefficiente direttore.

## Valori grandi di $x$

Prendiamo $p(x) = x^3 - 4x^2 + x + 6$. Per $x = 10$ i termini sono $1000$, $-400$, $10$ e $6$. Per $x = 100$ sono $1\,000\,000$, $-40\,000$, $100$ e $6$. Il cubo vince, e la sua parte nella somma cresce con $x$. Il lemma seguente dice di quanto.

::: lemma lem:pgr-tail (Il termine di grado massimo vince)
Sia $p(x) = a_n x^n + a_{n - 1} x^{n - 1} + \dots + a_1 x + a_0$ con $n \ge 1$ e $a_n \ne 0$. Sia $C$ il più grande tra i numeri $\left|\frac{a_k}{a_n}\right|$ per $k = 0, 1, \dots, n - 1$, e sia $R$ il più grande tra 1 e $2nC$. Allora per ogni $x$ con $|x| \ge R$,
$$ p(x) = a_n x^n \big(1 + r(x)\big) \quad \text{con} \quad |r(x)| \le \tfrac12. $$
Quindi $p(x)$ ha il segno di $a_n x^n$, e $|p(x)| \ge \frac12 |a_n| \, |x|^n$.
:::

::: proof
Sia $|x| \ge R$. Allora $x \ne 0$, e possiamo raccogliere il fattore $a_n x^n$:
$$ p(x) = a_n x^n \left(1 + \frac{a_{n - 1}}{a_n} \cdot \frac1x + \frac{a_{n - 2}}{a_n} \cdot \frac1{x^2} + \dots + \frac{a_0}{a_n} \cdot \frac1{x^n}\right). $$
Chiamiamo $r(x)$ la somma che segue l'1. Ha $n$ termini della forma $\frac{a_k}{a_n} \cdot \frac{1}{x^{n - k}}$ con $n - k \ge 1$. Poiché $|x| \ge 1$, si ha $|x|^{n - k} \ge |x|$, quindi ogni termine ha valore assoluto al più $\frac{C}{|x|}$. Per la disuguaglianza triangolare, $|r(x)| \le \frac{nC}{|x|}$. Poiché $|x| \ge 2nC$, questo è al più $\frac12$. Allora $1 + r(x)$ sta tra $\frac12$ e $\frac32$. È positivo, quindi $p(x)$ ha il segno di $a_n x^n$, e $|p(x)| = |a_n x^n| \, |1 + r(x)| \ge \frac12 |a_n| \, |x|^n$.
:::

Per $p(x) = x^3 - 4x^2 + x + 6$ si ottiene $C = 6$ e $R = 2 \cdot 3 \cdot 6 = 36$. La stima è generosa: $p$ è positivo già per $x > 3$. Ma funziona per ogni polinomio, e non ha bisogno di un disegno.

## Comportamento agli estremi

Dicendo che $p(x)$ tende a infinito quando $x$ tende a infinito, intendiamo che $p(x)$ diventa più grande di qualsiasi numero dato per tutti gli $x$ abbastanza grandi. In simboli, $p(x) \to \infty$ quando $x \to \infty$. Allo stesso modo, $p(x) \to -\infty$ significa che $p(x)$ diventa più piccolo di qualsiasi numero negativo dato.

::: definition def:pgr-end-behaviour (Comportamento agli estremi)
Il comportamento agli estremi di una funzione $f$ descrive i suoi valori per $x$ positivo grande e per $x$ negativo grande. Per un polinomio dice, a ciascun estremo, se $f(x) \to \infty$ oppure $f(x) \to -\infty$.
:::

Il **comportamento agli estremi** riguarda i due estremi del grafico: all'estremo destro il grafico sale o scende, e all'estremo sinistro sale o scende.

::: theorem thm:pgr-ends (Gli estremi di un polinomio)
Sia $p$ di grado $n \ge 1$ e con coefficiente direttore $a_n$.

1. Se $a_n > 0$, allora $p(x) \to \infty$ quando $x \to \infty$. Se $a_n < 0$, allora $p(x) \to -\infty$ quando $x \to \infty$.
2. Se $n$ è pari, l'estremo sinistro va nella stessa direzione dell'estremo destro. Se $n$ è dispari, l'estremo sinistro va nella direzione opposta.
:::

::: proof
Sia $R$ il numero del @lem:pgr-tail. Per $x \ge R$ il numero $x^n$ è positivo, quindi $p(x)$ ha il segno di $a_n$. Inoltre $|p(x)| \ge \frac12 |a_n| x^n \ge \frac12 |a_n| x$, poiché $x \ge 1$. Fissato un qualsiasi numero $M > 0$, questa quantità è più grande di $M$ per ogni $x$ più grande sia di $R$ sia di $\frac{2M}{|a_n|}$. Questo dimostra il punto 1.

Per $x \le -R$, il segno di $x^n$ è $+$ se $n$ è pari e $-$ se $n$ è dispari. Quindi $p(x)$ ha il segno di $a_n$ se $n$ è pari, e il segno opposto se $n$ è dispari. La stima $|p(x)| \ge \frac12 |a_n| \, |x|$ rende di nuovo $|p(x)|$ grande quanto si vuole. Questo dimostra il punto 2.
:::

La @fig:pgr-ends mostra i quattro casi. Un polinomio di grado dispari sale a un estremo e scende all'altro. Un polinomio di grado pari va nella stessa direzione a entrambi gli estremi.

::: figure fig:pgr-ends {fig=s17-pgr-ends width=1}
I quattro tipi di comportamento agli estremi. (a) Grado pari, coefficiente direttore positivo: sale a entrambi gli estremi. (b) Grado pari, coefficiente direttore negativo: scende a entrambi gli estremi. (c) Grado dispari, coefficiente direttore positivo: scende a sinistra, sale a destra. (d) Grado dispari, coefficiente direttore negativo: sale a sinistra, scende a destra.
:::

::: corollary cor:pgr-odd-root (Il grado dispari dà un cambio di segno)
Un polinomio di grado dispari assume un valore positivo e un valore negativo.
:::

::: proof
Per il @thm:pgr-ends, i valori ai due estremi hanno segni opposti per $|x|$ grande.
:::

Nella Sezione 3 vedremo che un cambio di segno dà una radice. Quindi ogni polinomio di grado dispari ha una radice reale. Un polinomio di grado pari invece non è obbligato ad averne una: $x^2 + 1$ non ne ha nessuna.

## Il termine di grado massimo di un prodotto

Spesso un polinomio si presenta come prodotto di fattori. Non serve svolgerlo per trovare il suo comportamento agli estremi.

::: proposition prop:pgr-leading-product (Il termine di grado massimo di un prodotto)
Il termine di grado massimo di un prodotto di polinomi non nulli è il prodotto dei loro termini di grado massimo.
:::

::: proof
Sia $p = a x^m + (\text{termini di grado inferiore})$ e $q = b x^k + (\text{termini di grado inferiore})$ con $a \ne 0$ e $b \ne 0$. Quando moltiplichiamo, il termine $ab x^{m + k}$ nasce dai due termini di grado massimo. Ogni altro prodotto fra un termine di $p$ e un termine di $q$ ha grado minore di $m + k$. Poiché $ab \ne 0$, il termine di grado massimo di $pq$ è $ab x^{m + k}$. Con più fattori si ripete più volte questo passo.
:::

::: example ex:pgr-ends-examples (Leggere gli estremi)
(a) $p(x) = -2x^3 + x^2 + 5$. Il grado è 3 e $a_3 = -2 < 0$. Quindi $p(x) \to -\infty$ quando $x \to \infty$ e $p(x) \to \infty$ quando $x \to -\infty$: sale a sinistra, scende a destra.

(b) $q(x) = (1 - x)(x + 2)^2$. I termini di grado massimo dei fattori sono $-x$ e $x^2$, quindi il termine di grado massimo di $q$ è $-x^3$. Gli estremi sono come in (a).

(c) $r(x) = x^2(3 - x)(2x - 1)^3$. Il termine di grado massimo è $x^2 \cdot (-x) \cdot (2x)^3 = -8x^6$. Il grado è pari e il coefficiente direttore è negativo: scende a entrambi gli estremi.
:::

## La vista da lontano

La @fig:pgr-zoom mostra $p(x) = x^3 - 4x^2 + x + 6 = (x + 1)(x - 2)(x - 3)$ e il cubo $y = x^3$ in due finestre. Vicino all'origine differiscono molto: $p$ ha tre radici e due svolte. In una finestra molto più grande, i due grafici sono quasi coincidenti. Il @lem:pgr-tail spiega il motivo: lì $p(x)$ sta tra $\frac12 x^3$ e $\frac32 x^3$, e in realtà è molto più vicino a $x^3$.

::: figure fig:pgr-zoom {fig=s17-pgr-zoom width=1}
(a) Vicino all'origine, $y = (x + 1)(x - 2)(x - 3)$ (tratto pieno) e $y = x^3$ (tratteggiato) sembrano diversi. (b) Nella finestra da $-40$ a $40$, con i valori in migliaia, i due grafici sono quasi la stessa curva.
:::

::: pitfall pit:pgr-ends-middle (Gli estremi non dicono com'è nel mezzo)
Il comportamento agli estremi non dice nulla sulla parte centrale del grafico. I polinomi $x^4$ e $x^4 - 10x^2 + 9 = (x^2 - 1)(x^2 - 9)$ hanno gli stessi estremi: salgono a entrambi. Il primo ha una sola radice, in 0. Il secondo ne ha quattro, $\pm 1$ e $\pm 3$, e scende due volte sotto l'asse delle $x$. Per disegnare la parte centrale servono le radici, e le sezioni che seguono.
:::

::: check chk:pgr-ends
1. Indica il comportamento agli estremi di $5 - 3x + x^4$, di $7x - 2x^5$ e di $(2 - x)^3 (x + 1)$.
2. Per $p(x) = 2x^3 - 6x^2 + 4$, trova i numeri $C$ e $R$ del @lem:pgr-tail. Che cosa dice il lemma sul segno di $p(-7)$?
3. Un polinomio sale a entrambi gli estremi. Il suo grado può essere 5? Può non avere radici reali? Indica un esempio o un motivo.
:::
