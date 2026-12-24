---
title: "Equazioni logaritmiche"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/04-xeq-log-equations.md
source_hash: "28456dba"
translator: agent
reviewed_by: ""
---

In un'equazione esponenziale l'incognita compare in un esponente. In questa sezione l'incognita è dentro un logaritmo. Queste equazioni nascono dalle stesse domande lette in senso opposto, per esempio «a quale intensità sonora il livello in decibel è 70?».

::: definition def:xeq-log-equation
Un'**equazione logaritmica** è un'equazione in cui l'incognita $x$ compare nell'argomento o nella base di un logaritmo, per esempio $\log_2 (x + 1) = 5$ oppure $\log_x 16 = 2$.
:::

## Un logaritmo: si torna alla potenza

La definizione di logaritmo dà il passo fondamentale. Per $b > 0$ con $b \ne 1$ e per ogni numero $c$,
$$ \log_b y = c \iff y = b^c. $$
Il membro di destra è automaticamente positivo, quindi contiene già la condizione $y > 0$.

::: example ex:xeq-one-log
Risolvi $\log_2 (x + 1) = 5$.

L'equazione è equivalente a $x + 1 = 2^5 = 32$, quindi $x = 31$. Verifica: $\log_2 32 = 5$.
:::

::: example ex:xeq-unknown-base
Risolvi $\log_x 16 = 2$.

Una base deve essere positiva e diversa da 1, quindi servono $x > 0$ e $x \ne 1$. L'equazione dice $x^2 = 16$, quindi $x = 4$ oppure $x = -4$. Solo $x = 4$ è una base ammessa. La soluzione è $x = 4$.
:::

## Il dominio viene prima

Con due o più logaritmi si usano le proprietà dei logaritmi per unirli in uno solo, come nel @thm:logl-product. Ma le proprietà valgono solo per numeri positivi. L'equazione con i logaritmi riuniti può avere un dominio più grande di quello originale e può quindi ammettere soluzioni che l'equazione originale non ha. Sono radici spurie, come in S15 quando eleviamo al quadrato entrambi i membri di un'equazione (@prop:zp-squaring).

::: example ex:xeq-false-root
Risolvi $\log_2 x + \log_2 (x - 2) = 3$.

Dominio: i logaritmi richiedono $x > 0$ e $x - 2 > 0$, quindi $x > 2$.

Su questo dominio la proprietà del prodotto dà $\log_2 \left(x(x - 2)\right) = 3$, quindi $x(x - 2) = 8$, cioè $x^2 - 2x - 8 = (x - 4)(x + 2) = 0$. Le radici sono $x = 4$ e $x = -2$.

Confronto con il dominio: $4 > 2$, mentre $-2$ non appartiene al dominio. Quindi l'unica soluzione è $x = 4$. Verifica: $\log_2 4 + \log_2 2 = 2 + 1 = 3$.
:::

Da dove viene $x = -2$? Soddisfa l'equazione trasformata $\log_2 \left(x(x - 2)\right) = 3$, perché $(-2)(-4) = 8$. L'espressione trasformata è definita per $x < 0$ e per $x > 2$, ma la somma originale solo per $x > 2$. La @fig:xeq-domains mostra i due grafici.

::: figure fig:xeq-domains {fig=s18-xeq-domains width=0.85}
Il grafico di $y = \log_2 \left(x(x - 2)\right)$ ha due rami, per $x < 0$ e per $x > 2$. Il grafico di $y = \log_2 x + \log_2 (x - 2)$ è solo il ramo destro. La retta $y = 3$ incontra il ramo destro in $x = 4$ e il ramo sinistro nella radice spuria $x = -2$.
:::

::: proposition prop:xeq-log-method (Metodo per le equazioni logaritmiche)
Per risolvere un'equazione con logaritmi di espressioni in $x$:

1. Trova il dominio: ogni argomento deve essere positivo e ogni base positiva e diversa da 1.
2. Sul dominio, usa le proprietà per unire i logaritmi, poi usa $\log_b y = c \iff y = b^c$.
3. Risolvi la nuova equazione.
4. Tieni solo le radici che appartengono al dominio. Sono le soluzioni.
:::

::: proof
Sul dominio del passo 1 le proprietà dei logaritmi valgono e vale anche $\log_b y = c \iff y = b^c$. Quindi per $x$ nel dominio, le equazioni dei passi 2 e 3 sono equivalenti all'equazione originale. Una radice fuori dal dominio non è una soluzione, perché l'equazione originale lì non è definita.
:::

La verifica del passo 4 fa parte della soluzione, non è un di più. Se la salti, la risposta può essere sbagliata.

::: example ex:xeq-natural-log
Risolvi $\ln (x + 1) - \ln x = 1$.

Dominio: $x + 1 > 0$ e $x > 0$, quindi $x > 0$. La proprietà del quoziente dà $\ln \frac{x + 1}{x} = 1$, quindi $\frac{x + 1}{x} = e$. Allora $x + 1 = ex$ e $x = \frac{1}{e - 1} \approx 0.582$. Questo valore è positivo, quindi è la soluzione.
:::

::: example ex:xeq-equal-logs
Risolvi $\log (2x + 3) = \log (x^2)$.

Dominio: $2x + 3 > 0$ e $x^2 > 0$, quindi $x > -\frac{3}{2}$ e $x \ne 0$. Poiché il logaritmo è iniettivo, $2x + 3 = x^2$, quindi $x^2 - 2x - 3 = (x - 3)(x + 1) = 0$. Sia $x = 3$ sia $x = -1$ appartengono al dominio, quindi entrambi sono soluzioni. Verifica per $x = -1$: $\log 1 = 0$ in entrambi i membri.
:::

L'@ex:xeq-equal-logs mostra che una radice negativa non è sempre spuria. Quello che conta è il dominio, non il segno della radice.

## Un'equazione di secondo grado in $\log x$

La sostituzione della @sec:xeq-quadratic vale anche con i logaritmi. Qui ogni valore reale di $u$ è ammesso, perché $\log x$ assume ogni valore reale.

::: example ex:xeq-log-quadratic
Risolvi $\left(\log x\right)^2 - 3 \log x + 2 = 0$.

Dominio: $x > 0$. Poniamo $u = \log x$: $u^2 - 3u + 2 = (u - 1)(u - 2) = 0$. Quindi $\log x = 1$ oppure $\log x = 2$, e $x = 10$ oppure $x = 100$.
:::

::: pitfall pit:xeq-log-power (Il quadrato di un logaritmo)
Ken legge $\left(\log x\right)^2$ come $\log \left(x^2\right) = 2 \log x$. Sono cose diverse. Per $x = 1000$, $\left(\log 1000\right)^2 = 3^2 = 9$, mentre $\log \left(1000^2\right) = 2 \cdot 3 = 6$. Il quadrato sta sul logaritmo, non su $x$.
:::

::: check chk:xeq-log-equations
1. Risolvi $\log_3 (2x - 1) = 2$.
2. Risolvi $\log_6 x + \log_6 (x + 5) = 2$.
3. Risolvi $\ln x + \ln (x - 3) = \ln 10$.
4. Risolvi $\left(\log_2 x\right)^2 = \log_2 x + 6$.
:::
