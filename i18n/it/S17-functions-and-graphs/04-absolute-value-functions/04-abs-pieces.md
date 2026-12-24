---
title: "Funzioni definite a tratti"
source: content/S17-functions-and-graphs/04-absolute-value-functions/04-abs-pieces.md
source_hash: "21335f2a"
translator: agent
reviewed_by: ""
---

Un piano telefonico costa 10 al mese fino a 100 minuti di chiamate. Ogni minuto oltre 100 costa 0.2. Il costo mensile $C(m)$ per $m$ minuti ha due formule:
$$C(m) = \begin{cases} 10 & \text{se } 0 \le m \le 100, \\ 10 + 0.2(m - 100) & \text{se } m > 100. \end{cases}$$
Per 80 minuti si applica la prima riga, e $C(80) = 10$. Per 150 minuti si applica la seconda riga, e $C(150) = 10 + 0.2 \cdot 50 = 20$. Il valore assoluto della @prop:abs-cases ha la stessa forma. In questa sezione studiamo queste funzioni in generale.

## La definizione

::: definition def:abs-piecewise (Funzione definita a tratti)
Una funzione è definita a tratti quando il suo dominio è suddiviso in parti che non si sovrappongono e la funzione ha una formula distinta su ciascuna parte.
:::

Le funzioni di questo tipo sono **funzioni definite a tratti**, dette anche funzioni a tratti. Per valutarle in un numero $a$, prima individuiamo la parte che contiene $a$, poi usiamo la formula di quella parte. Per disegnare il grafico, disegniamo ogni formula solo sulla propria parte.

Le parti non devono sovrapporsi. Se due righe della formula si applicano entrambe allo stesso ingresso, l'ingresso potrebbe avere due uscite e la regola non è una funzione. Quando le parti si toccano in un punto, scriviamo $\le$ da un lato e $<$ dall'altro, in modo che il punto appartenga a una sola parte.

::: example ex:abs-pieces-draw (Un raccordo e un salto)
(a) Sia
$$f(x) = \begin{cases} x^2 & \text{se } x < 1, \\ 2 - x & \text{se } x \ge 1. \end{cases}$$
Allora $f(-2) = 4$, $f(1) = 2 - 1 = 1$ e $f(3) = -1$. Per $x < 1$ il grafico è la parte della parabola $y = x^2$ a sinistra di $x = 1$. Si avvicina al punto $(1, 1)$. Per $x \ge 1$ è la semiretta $y = 2 - x$, che parte da $(1, 1)$. I due tratti si uniscono in $(1, 1)$.

(b) Sia
$$g(x) = \begin{cases} x + 1 & \text{se } x < 0, \\ x^2 & \text{se } x \ge 0. \end{cases}$$
Allora $g(0) = 0$, per la seconda riga. Il tratto sinistro si avvicina a $(0, 1)$, ma $(0, 1)$ non è sul grafico, poiché $g(0) = 0$. Disegniamo un punto vuoto in $(0, 1)$ e un punto pieno in $(0, 0)$. Il grafico ha un salto in $x = 0$. La @fig:abs-pieces mostra entrambi i grafici.
:::

::: figure fig:abs-pieces {fig=s17-abs-pieces width=1}
(a) I tratti di $f$ si uniscono in $(1, 1)$. (b) Il grafico di $g$ salta in $x = 0$: il punto vuoto $(0, 1)$ non è sul grafico, mentre il punto pieno $(0, 0)$ lo è.
:::

Un punto vuoto indica un punto a cui il tratto si avvicina ma che non contiene. Un punto pieno indica un punto del grafico. Con queste due indicazioni, il criterio della retta verticale del Capitolo 1 (@thm:dom-vertical-line) si può leggere dal disegno: sopra $x = 0$ nel pannello (b) c'è esattamente un punto pieno.

## Somme di valori assoluti definiti a tratti

Nell'@ex:abs-sum-eq abbiamo eliminato i valori assoluti di $|x - 1| + |x + 2|$ su tre parti. Il risultato è una funzione definita a tratti:
$$|x - 1| + |x + 2| = \begin{cases} -2x - 1 & \text{se } x < -2, \\ 3 & \text{se } -2 \le x \le 1, \\ 2x + 1 & \text{se } x > 1. \end{cases}$$
Lo stesso metodo funziona per ogni somma di questo tipo.

::: proposition prop:abs-sum-pieces (Somme di valori assoluti)
Sia $f(x) = c_1|x - a_1| + c_2|x - a_2| + \dots + c_n|x - a_n| + mx + b$, con $a_1 < a_2 < \dots < a_n$. Allora $f$ è una funzione definita a tratti. Su ciascuna delle parti $x \le a_1$, $a_1 \le x \le a_2$, fino a $x \ge a_n$, la sua formula è $px + q$ per opportuni numeri $p$ e $q$. I tratti contigui danno lo stesso valore nel punto di giunzione tra loro.
:::

::: proof
Su una singola parte, ogni $x - a_i$ mantiene un segno. Quindi per la @prop:abs-cases ogni termine $c_i|x - a_i|$ vale $c_i(x - a_i)$ su tutta la parte, oppure $-c_i(x - a_i)$ su tutta la parte. La somma di questi termini e di $mx + b$ ha la forma $px + q$. In un punto di giunzione $a_i$, entrambe le formule contigue danno il valore $f(a_i)$, perché ciascuna coincide con $f(x)$ sulla propria parte e $a_i$ appartiene a entrambe le parti chiuse.
:::

::: example ex:abs-difference (Una differenza di distanze)
Scrivi $f(x) = |x| - |x - 2|$ a tratti e trova la sua immagine.

Per $x < 0$: $f(x) = -x - (2 - x) = -2$. Per $0 \le x \le 2$: $f(x) = x - (2 - x) = 2x - 2$. Per $x > 2$: $f(x) = x - (x - 2) = 2$. Il grafico è orizzontale all'altezza $-2$, sale da $(0, -2)$ a $(2, 2)$, e poi è orizzontale all'altezza 2. L'immagine è $[-2, 2]$, come prevede la disuguaglianza triangolare: $\big||x| - |x - 2|\big| \le 2$ è l'enunciato dell'@exr:abs-reverse.
:::

## Il maggiore e il minore di due numeri

Scriviamo $\max(a, b)$ per il maggiore tra i due numeri $a$ e $b$, e $\min(a, b)$ per il minore. Se $a = b$, entrambi valgono $a$. Sono funzioni definite a tratti di due variabili. Il valore assoluto dà una formula per ciascuna.

::: proposition prop:abs-max-min (Massimo e minimo)
Per tutti i numeri reali $a$ e $b$,
$$\max(a, b) = \frac{a + b + |a - b|}{2}, \qquad \min(a, b) = \frac{a + b - |a - b|}{2}.$$
:::

::: proof
Se $a \ge b$, allora $|a - b| = a - b$. La prima frazione è $\frac{2a}{2} = a = \max(a, b)$, e la seconda è $\frac{2b}{2} = b = \min(a, b)$. Se $a < b$, allora $|a - b| = b - a$, e le frazioni danno $b = \max(a, b)$ e $a = \min(a, b)$.
:::

La formula si vede anche sulla retta. Il punto medio tra $a$ e $b$ è $\frac{a + b}{2}$, e metà della distanza tra loro è $\frac{|a - b|}{2}$. Dal punto medio, metà della distanza verso destra dà il numero maggiore, e verso sinistra quello minore.

::: example ex:abs-max-lines (La più alta tra due rette)
Sia $h(x) = \max(x, 2 - x)$. Per la @prop:abs-max-min,
$$h(x) = \frac{x + (2 - x) + |x - (2 - x)|}{2} = \frac{2 + |2x - 2|}{2} = 1 + |x - 1|.$$
Quindi il grafico di $h$ è una V con lo spigolo $(1, 1)$, dove le due rette si intersecano. Questo è coerente con il disegno: a destra di 1 la retta $y = x$ è più alta, e a sinistra la retta $y = 2 - x$ è più alta.
:::

::: pitfall pit:abs-overlap (Tratti sovrapposti)
La regola «$f(x) = x$ se $x \le 2$, e $f(x) = 3$ se $x \ge 2$» dà due uscite per $x = 2$: i valori 2 e 3. Non è una funzione. La regola «$f(x) = x$ se $x \le 2$, e $f(x) = 4 - x$ se $x \ge 2$» è una funzione, perché entrambe le rette danno 2 in $x = 2$. Per evitare il problema, assegna ogni punto di giunzione a una sola parte.
:::

::: check chk:abs-pieces
1. Sia $f(x) = 3 - x$ per $x \le 1$ e $f(x) = x^2 + 1$ per $x > 1$. Calcola $f(-1)$, $f(1)$ e $f(2)$. I tratti si uniscono?
2. Nel piano telefonico, quanti minuti danno un costo di 25?
3. Scrivi $|x + 1| - 2|x - 1|$ a tratti.
4. Usa la @prop:abs-max-min per scrivere $\min(x, 4)$ con un valore assoluto.
:::
