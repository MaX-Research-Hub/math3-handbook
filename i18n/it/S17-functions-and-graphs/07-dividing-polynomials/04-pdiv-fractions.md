---
title: Un polinomio più una frazione propria
source: content/S17-functions-and-graphs/07-dividing-polynomials/04-pdiv-fractions.md
source_hash: "7a68589f"
translator: agent
reviewed_by: ""
---

La frazione $\frac{17}{5}$ è maggiore di 1. Poiché $17 = 5 \cdot 3 + 2$, possiamo scriverla come un numero intero più una frazione minore di 1:
$$ \frac{17}{5} = \frac{5 \cdot 3 + 2}{5} = 3 + \frac{2}{5}. $$
Una frazione di polinomi, come $\frac{x^2 + 1}{x - 1}$, può essere scritta nello stesso modo. La divisione tra polinomi di $x^2 + 1$ per $x - 1$ dà $x^2 + 1 = (x - 1)(x + 1) + 2$, e quindi, per $x \ne 1$,
$$ \frac{x^2 + 1}{x - 1} = x + 1 + \frac{2}{x - 1}. $$
La @fig:pdiv-mixed mostra le due divisioni affiancate.

::: figure fig:pdiv-mixed {fig=s17-pdiv-mixed width=1}
(a) 17 quadratini: tre file di 5 e altri due, quindi $17 = 5 \cdot 3 + 2$. (b) La stessa figura per $x^2 + 1$, disegnata con $x = 4$: un rettangolo con lati $x - 1$ e $x + 1$, di area $x^2 - 1$, e altri due quadratini.
:::

## Frazioni proprie di polinomi

Un quoziente $\frac{p}{d}$ di due polinomi, con $d \ne 0$, è una *frazione algebrica*. Il suo valore in $x$ esiste per ogni numero $x$ tale che $d(x) \ne 0$. Per i numeri, una frazione è propria quando il numeratore è minore del denominatore. Per i polinomi confrontiamo i gradi.

::: definition def:pdiv-proper (Frazione algebrica propria)
Una **frazione algebrica propria** è una frazione algebrica $\frac{r}{d}$ tale che $r = 0$ oppure il grado di $r$ è minore del grado di $d$.
:::

Quindi $\frac{2}{x - 1}$, $\frac{x}{x^2 + 1}$ e $\frac{5x - 1}{x^2 + x + 1}$ sono frazioni algebriche proprie. La frazione $\frac{x^2 + 1}{x - 1}$ non è propria, poiché $2 > 1$. Anche la frazione $\frac{2x + 3}{x + 1}$ non è propria: il numeratore e il denominatore hanno lo stesso grado 1.

::: proposition prop:pdiv-fraction (Un polinomio più una frazione propria)
Siano $p$ e $d$ polinomi con $d \ne 0$, e siano $q$ e $r$ il quoziente e il resto della divisione tra polinomi di $p$ per $d$. Allora per ogni numero $x$ con $d(x) \ne 0$,
$$ \frac{p(x)}{d(x)} = q(x) + \frac{r(x)}{d(x)}, $$
e $\frac{r}{d}$ è una frazione algebrica propria.
:::

::: proof
Per il @thm:pdiv-division, $p = d\,q + r$, quindi $p(x) = d(x)\,q(x) + r(x)$ per ogni numero $x$. Se $d(x) \ne 0$, dividiamo entrambi i membri per $d(x)$ e otteniamo $\frac{p(x)}{d(x)} = q(x) + \frac{r(x)}{d(x)}$. La frazione $\frac{r}{d}$ è propria, perché $r = 0$ oppure il grado di $r$ è minore del grado di $d$.
:::

::: example ex:pdiv-fraction-examples
(a) $2x + 3 = 2(x + 1) + 1$, quindi $\dfrac{2x + 3}{x + 1} = 2 + \dfrac{1}{x + 1}$ per $x \ne -1$.

(b) Nell'@ex:pdiv-long-examples[(b)] abbiamo trovato $2x^3 - 3x^2 + 4 = \left(x^2 + 1\right)(2x - 3) + 7 - 2x$. Quindi
$$ \frac{2x^3 - 3x^2 + 4}{x^2 + 1} = 2x - 3 + \frac{7 - 2x}{x^2 + 1}. $$

(c) $4x^2 - 1 = (2x + 1)(2x - 1)$, quindi il resto è 0, e $\dfrac{4x^2 - 1}{2x + 1} = 2x - 1$ per $x \ne -\frac{1}{2}$. In $x = -\frac{1}{2}$ il membro di sinistra non ha valore, mentre quello destro ha valore $-2$.
:::

## Valori interi

La forma «polinomio più frazione propria» risponde a domande sugli interi. Per quali interi $n$ l'espressione $\frac{n^2 + 1}{n - 1}$ è un numero intero?

::: example ex:pdiv-integer-values
Per $n \ne 1$,
$$ \frac{n^2 + 1}{n - 1} = n + 1 + \frac{2}{n - 1}. $$
Per un intero $n$, il numero $n + 1$ è un intero. Quindi $\frac{n^2 + 1}{n - 1}$ è un intero esattamente quando $\frac{2}{n - 1}$ è un intero, cioè quando $n - 1$ divide 2. I divisori di 2 sono $1, -1, 2, -2$, quindi $n - 1 \in \{1, -1, 2, -2\}$ e $n \in \{2, 0, 3, -1\}$.
:::

## Valori grandi di $x$

Per $x$ grande, la parte propria $\frac{2}{x - 1}$ di $\frac{x^2 + 1}{x - 1}$ è piccola: per $x = 101$ vale $0.02$ e per $x = 1001$ vale $0.002$. Quindi per $x$ grande il valore della frazione è vicino a $x + 1$ e il suo grafico si avvicina alla retta $y = x + 1$ (@fig:pdiv-fraction-graphs). La proposizione seguente afferma che questo succede per ogni frazione algebrica propria. Puoi rimandare la sua dimostrazione a una seconda lettura.

::: figure fig:pdiv-fraction-graphs {fig=s17-pdiv-fraction-graphs width=1}
(a) Il grafico di $y = \frac{2x + 3}{x + 1}$ e la retta tratteggiata $y = 2$. (b) Il grafico di $y = \frac{x^2 + 1}{x - 1}$ e la retta tratteggiata $y = x + 1$. La distanza tra una curva e la sua retta tratteggiata è la parte propria, $\frac{1}{x + 1}$ oppure $\frac{2}{x - 1}$. Le rette punteggiate indicano i numeri $-1$ e $1$, dove le frazioni non hanno valore.
:::

::: proposition prop:pdiv-proper-small (Una frazione propria diventa piccola)
Sia $\frac{r}{d}$ una frazione algebrica propria. Allora esistono numeri positivi $C$ e $M$ tali che $d(x) \ne 0$ e
$$ \left|\frac{r(x)}{d(x)}\right| \le \frac{C}{|x|} $$
per ogni numero $x$ con $|x| \ge M$.
:::

::: proof
Per prima cosa troviamo un numero $M$ tale che $d(x) \ne 0$ per $|x| \ge M$. Se $r = 0$, la frazione è 0 per questi valori di $x$ e ogni $C$ va bene. Il caso $r \ne 0$ viene dopo. Usiamo il fatto che $|u + v| \le |u| + |v|$ per tutti i numeri $u$ e $v$: se $u$ e $v$ hanno lo stesso segno, i due membri sono uguali, e in caso contrario la somma $u + v$ ha valore assoluto minore.

Sia $d$ di grado $n$ e coefficiente direttore $b$, quindi $d(x) = bx^n + e(x)$, dove $e$ è 0 oppure ha grado al più $n - 1$. Sia $B$ la somma dei valori assoluti $|c|$ dei coefficienti $c$ di $e$. Per $|x| \ge 1$, ogni termine $cx^i$ di $e$ ha $i \le n - 1$, quindi $\left|cx^i\right| = |c|\,|x|^i \le |c|\,|x|^{n-1}$. Sommando, $|e(x)| \le B\,|x|^{n-1}$.

Poiché $bx^n = d(x) - e(x)$, si ha $|b|\,|x|^n \le |d(x)| + |e(x)|$, quindi
$$ |d(x)| \ge |b|\,|x|^n - B\,|x|^{n-1} = |x|^{n-1}\left(|b|\,|x| - B\right). $$
Ora sia $M$ il più grande tra 1 e $\frac{2B}{|b|}$, e sia $|x| \ge M$. Allora $B \le \frac{1}{2}|b|\,|x|$, quindi $|b|\,|x| - B \ge \frac{1}{2}|b|\,|x|$, e
$$ |d(x)| \ge \tfrac{1}{2}|b|\,|x|^n > 0. $$
In particolare $d(x) \ne 0$.

Ora sia $r \ne 0$. Il grado di $r$ è al più $n - 1$, perché $\frac{r}{d}$ è propria. Sia $R$ la somma dei valori assoluti dei coefficienti di $r$. Come per $e$, per $|x| \ge 1$ si ha $|r(x)| \le R\,|x|^{n-1}$. Quindi per $|x| \ge M$,
$$ \left|\frac{r(x)}{d(x)}\right| \le \frac{R\,|x|^{n-1}}{\frac{1}{2}|b|\,|x|^n} = \frac{2R}{|b|} \cdot \frac{1}{|x|}. $$
Quindi i numeri $C = \frac{2R}{|b|}$ e $M$ vanno bene.
:::

Mettiamo insieme la @prop:pdiv-fraction e la @prop:pdiv-proper-small. Per $|x|$ grande, la distanza tra $\frac{p(x)}{d(x)}$ e il quoziente $q(x)$ è al più $\frac{C}{|x|}$, che è piccola quanto vogliamo quando $|x|$ è grande. Se $q$ ha grado 1, il grafico di $\frac{p}{d}$ si avvicina a una retta obliqua, come nella @fig:pdiv-fraction-graphs[(b)]. Il Capitolo 11 chiama asintoto obliquo una retta di questo tipo e la trova con la divisione tra polinomi.

::: pitfall pit:pdiv-cancel
Non semplificare i termini in una frazione algebrica. La frazione $\frac{x^2 + 4}{x + 2}$ non è $x + 2$, e non è $\frac{x^2}{x} + \frac{4}{2}$. Si può semplificare solo un fattore comune all'intero numeratore e all'intero denominatore. La divisione tra polinomi dà $x^2 + 4 = (x + 2)(x - 2) + 8$, quindi $\frac{x^2 + 4}{x + 2} = x - 2 + \frac{8}{x + 2}$.
:::

::: check chk:pdiv-fractions
1. Quali di queste sono frazioni algebriche proprie: $\frac{3}{x + 1}$, $\frac{x + 1}{x + 3}$, $\frac{x^2}{x^3 - 1}$, $\frac{5}{1}$?
2. Scrivi $\frac{3x + 7}{x + 2}$ come polinomio più una frazione propria.
3. Scrivi $\frac{x^3 + x}{x^2 + 1}$ come polinomio più una frazione propria.
4. Per quali interi $n$ la frazione $\frac{2n + 3}{n + 1}$ è un numero intero?
:::
