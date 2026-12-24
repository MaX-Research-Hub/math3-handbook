---
title: Valori assoluti e radici quadrate
source: content/S17-functions-and-graphs/12-sign-charts/04-sgn-abs-roots.md
source_hash: "742851e5"
translator: agent
reviewed_by: ""
---

Risolvi $\lvert 2x - 3 \rvert < x$ e $\sqrt{x + 2} > x$. Nessuna delle due è una disequazione polinomiale o razionale. Abbiamo due strumenti per affrontarle. Il primo strumento è la distinzione in casi, in base al segno dell'espressione dentro il valore assoluto. Il secondo strumento è l'elevamento al quadrato di entrambi i membri, che elimina le barre e la radice. Elevare al quadrato è sicuro solo quando entrambi i membri non sono negativi. In questa sezione dimostriamo quando è sicuro.

## Disequazioni equivalenti

::: definition def:sgn-equivalent (Disequazioni equivalenti)
Sia $D$ un insieme di numeri reali. Due disequazioni in $x$ sono **disequazioni equivalenti** su $D$ quando hanno le stesse soluzioni in $D$: ogni numero di $D$ che rende vera l'una rende vera anche l'altra.
:::

Per esempio, $x + 3 > 5$ e $x > 2$ sono equivalenti su tutta la retta dei numeri, per la @prop:ine-moves. Nella Sezione 3, $\frac{x}{x^2 + 1} \le \frac{1}{2}$ e $2x \le x^2 + 1$ erano equivalenti, poiché abbiamo moltiplicato per il numero positivo $2(x^2 + 1)$. Invece $\frac{6}{x} > x - 1$ e $6 > x^2 - x$ non sono equivalenti sull'insieme di tutti gli $x \ne 0$: il numero $-1$ è soluzione della seconda, ma non della prima (@pit:sgn-multiply).

## Elevare al quadrato entrambi i membri

::: proposition prop:sgn-square (Elevare al quadrato entrambi i membri)
Siano $u \ge 0$ e $v \ge 0$. Allora $u < v$ esattamente quando $u^2 < v^2$, e $u \le v$ esattamente quando $u^2 \le v^2$.
:::

::: proof
Si ha $v^2 - u^2 = (v - u)(v + u)$. Supponiamo dapprima che $u + v > 0$. Allora per la @prop:sgn-product, $v^2 - u^2$ ha il segno di $v - u$. Quindi $v - u > 0$ esattamente quando $v^2 - u^2 > 0$, e $v - u \ge 0$ esattamente quando $v^2 - u^2 \ge 0$. Supponiamo ora che $u + v = 0$. Poiché $u \ge 0$ e $v \ge 0$, si ha $u = v = 0$. Allora $u < v$ e $u^2 < v^2$ sono entrambe false, e $u \le v$ e $u^2 \le v^2$ sono entrambe vere.
:::

Quindi su un insieme $D$ in cui entrambi i membri non sono negativi, elevare al quadrato entrambi i membri produce una disequazione equivalente. Poiché $\lvert a \rvert^2 = a^2$, questo vale per ogni disequazione tra due valori assoluti: $\lvert a \rvert < \lvert b \rvert$ esattamente quando $a^2 < b^2$.

::: example ex:sgn-abs-square (Due valori assoluti)
Risolvi $\lvert x - 1 \rvert < \lvert x + 3 \rvert$.

Entrambi i membri non sono negativi, quindi per la @prop:sgn-square la disequazione è equivalente a $(x - 1)^2 < (x + 3)^2$ su tutta la retta. Sviluppando, $x^2 - 2x + 1 < x^2 + 6x + 9$, cioè $-8 < 8x$, quindi $x > -1$. Per la @prop:abs-distance la disequazione dice che $x$ è più vicino a 1 che a $-3$. Il punto medio tra 1 e $-3$ è $-1$, e i punti più vicini a 1 sono alla sua destra.
:::

::: example ex:sgn-square-non (Controesempio: un membro negativo)
Si ha $-3 < 2$, ma $(-3)^2 = 9$ e $2^2 = 4$, quindi $9 > 4$. L'elevamento al quadrato ha invertito la disuguaglianza, poiché un membro era negativo. Quindi $u < v$ e $u^2 < v^2$ non sono equivalenti su tutta la retta dei numeri. La condizione $u \ge 0$ e $v \ge 0$ nella @prop:sgn-square è necessaria.
:::

## Valori assoluti per casi

Quando solo un membro contiene un valore assoluto, possiamo distinguere due casi. Per la @prop:abs-cases, $\lvert A \rvert = A$ dove $A \ge 0$, e $\lvert A \rvert = -A$ dove $A < 0$. In ogni caso le barre spariscono. L'insieme delle soluzioni è l'unione delle soluzioni dei due casi.

::: example ex:sgn-abs-cases (Un valore assoluto e una retta)
Risolvi $\lvert 2x - 3 \rvert < x$.

Caso $x \ge \frac{3}{2}$. Allora $2x - 3 \ge 0$, e la disequazione diventa $2x - 3 < x$, cioè $x < 3$. Questo caso dà $\frac{3}{2} \le x < 3$.

Caso $x < \frac{3}{2}$. Allora $2x - 3 < 0$, e la disequazione diventa $-(2x - 3) < x$, cioè $3 < 3x$, quindi $x > 1$. Questo caso dà $1 < x < \frac{3}{2}$.

L'insieme delle soluzioni è l'unione dei due casi, $(1, 3)$. La @fig:sgn-abs mostra che il grafico di $y = \lvert 2x - 3 \rvert$ sta sotto la retta $y = x$ esattamente su questo intervallo.
:::

::: figure fig:sgn-abs {fig=s17-sgn-abs width=0.75}
Il grafico di $y = \lvert 2x - 3 \rvert$ e la retta $y = x$. Si incontrano in $x = 1$ e $x = 3$. Tra questi punti il grafico del valore assoluto sta sotto la retta.
:::

Possiamo risolvere anche l'@ex:sgn-abs-cases con la @prop:abs-basic. Per $x > 0$, la disequazione $\lvert 2x - 3 \rvert < x$ equivale a $-x < 2x - 3 < x$. Per $x \le 0$ non c'è soluzione, poiché $\lvert 2x - 3 \rvert$ non è mai minore di un numero $x \le 0$.

## Radici quadrate

Una radice quadrata $\sqrt{A}$ ha un valore solo dove $A \ge 0$, e allora $\sqrt{A} \ge 0$. Quindi il dominio naturale di una disequazione con $\sqrt{A}$ è una parte dell'insieme in cui $A \ge 0$ (@def:dom-natural).

::: proposition prop:sgn-sqrt (Disequazioni con una radice quadrata)
Siano $A$ e $B$ due numeri.

1. $\sqrt{A} < B$ esattamente quando $A \ge 0$, $B > 0$ e $A < B^2$.
2. $\sqrt{A} > B$ esattamente quando $B < 0$ e $A \ge 0$, oppure quando $B \ge 0$ e $A > B^2$.
:::

::: proof
Parte 1. Supponiamo $\sqrt{A} < B$. Allora $\sqrt{A}$ ha un valore, quindi $A \ge 0$, e $B > \sqrt{A} \ge 0$. Né $\sqrt{A}$ né $B$ sono negativi, quindi per la @prop:sgn-square, $A = (\sqrt{A})^2 < B^2$. Supponiamo ora $A \ge 0$, $B > 0$ e $A < B^2$. Allora $(\sqrt{A})^2 < B^2$ con entrambi i numeri non negativi, e la @prop:sgn-square dà $\sqrt{A} < B$.

Parte 2. Supponiamo $\sqrt{A} > B$. Allora $A \ge 0$. Se $B < 0$, siamo nel primo caso. Se $B \ge 0$, entrambi i membri non sono negativi, e la @prop:sgn-square dà $A > B^2$. Ora il viceversa. Se $B < 0$ e $A \ge 0$, allora $\sqrt{A} \ge 0 > B$. Se $B \ge 0$ e $A > B^2$, allora $A > 0$, e $B^2 < (\sqrt{A})^2$ con $B \ge 0$ e $\sqrt{A} \ge 0$. Per la @prop:sgn-square, $B < \sqrt{A}$.
:::

::: example ex:sgn-sqrt-greater (Una radice sopra una retta)
Risolvi $\sqrt{x + 2} > x$.

Usiamo la parte 2 della @prop:sgn-sqrt con $A = x + 2$ e $B = x$.

Caso $x < 0$. Serve $x + 2 \ge 0$, quindi questo caso dà $-2 \le x < 0$.

Caso $x \ge 0$. Serve $x + 2 > x^2$, cioè $x^2 - x - 2 < 0$, ossia $(x - 2)(x + 1) < 0$. Per la @prop:dom-two-factors questo significa $-1 < x < 2$. Con $x \ge 0$, il caso dà $0 \le x < 2$.

L'insieme delle soluzioni è l'unione, $[-2, 2)$. La @fig:sgn-sqrt mostra i due grafici.
:::

::: figure fig:sgn-sqrt {fig=s17-sgn-sqrt width=0.75}
Il grafico di $y = \sqrt{x + 2}$ parte da $(-2, 0)$ e sta sopra la retta $y = x$ su $[-2, 2)$. Si incontrano in $(2, 2)$. Su $[-2, -1]$ la retta sta sotto l'asse $x$, e questa parte della soluzione si perderebbe se elevassimo al quadrato entrambi i membri subito.
:::

::: example ex:sgn-sqrt-less (Una radice sotto una retta)
Risolvi $\sqrt{6 - x} < x$.

Usiamo la parte 1 della @prop:sgn-sqrt con $A = 6 - x$ e $B = x$. Servono $6 - x \ge 0$, quindi $x \le 6$, e $x > 0$. Serve inoltre $6 - x < x^2$, cioè $x^2 + x - 6 > 0$, ossia $(x + 3)(x - 2) > 0$. Questo significa $x < -3$ oppure $x > 2$. Tutte e tre le condizioni insieme danno $2 < x \le 6$. Come verifica, per $x = 6$ si ottiene $\sqrt{0} = 0 < 6$, che è vero.
:::

::: pitfall pit:sgn-squaring (Elevare al quadrato un membro che può essere negativo)
Se eleviamo al quadrato entrambi i membri di $\sqrt{x + 2} > x$ subito, otteniamo $x + 2 > x^2$, con insieme delle soluzioni $(-1, 2)$. Si perdono le soluzioni in $[-2, -1]$, come $x = -2$, dove $\sqrt{0} = 0 > -2$. Lì l'elevamento al quadrato non era lecito, poiché il membro di destra $x$ era negativo (@ex:sgn-square-non). Lo stesso errore avviene nel passo da $x^2 > 4$ a $x > 2$, che perde $x = -3$. Il passo corretto è $\lvert x \rvert > 2$, quindi $x < -2$ oppure $x > 2$.
:::

::: check chk:sgn-abs-roots
1. Risolvi $\lvert x - 2 \rvert \le \lvert x + 4 \rvert$.
2. Risolvi $\lvert x + 1 \rvert > 2x$.
3. Risolvi $\sqrt{2x + 3} < x$.
:::
