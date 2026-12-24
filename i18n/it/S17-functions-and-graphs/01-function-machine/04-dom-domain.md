---
title: "Intervalli e domini naturali"
source: content/S17-functions-and-graphs/01-function-machine/04-dom-domain.md
source_hash: "a14eee8b"
translator: agent
reviewed_by: ""
---

La formula $\frac{1}{x - 2}$ dà un numero per $x = 5$, ma non per $x = 2$, perché non si può dividere per 0. La formula $\sqrt{3 - x}$ dà un numero per $x = -1$, ma non per $x = 7$, perché un numero negativo non ha radice quadrata tra i numeri reali. Quindi una formula decide quali ingressi accetta. In questa sezione diamo un nome a questi insiemi di ingressi e li troviamo.

## Intervalli

I domini in questo libro sono di solito pezzi della retta dei numeri senza interruzioni. Un pezzo così ha un nome breve.

::: definition def:dom-interval (Intervalli)
Siano $a < b$ numeri reali. Un **intervallo** è uno dei seguenti insiemi di numeri reali $x$.

| Nome | Condizione | Estremi inclusi |
|---|---|---|
| $[a, b]$ | $a \le x \le b$ | entrambi |
| $(a, b)$ | $a < x < b$ | nessuno |
| $[a, b)$ | $a \le x < b$ | solo $a$ |
| $(a, b]$ | $a < x \le b$ | solo $b$ |
| $[a, \infty)$ | $x \ge a$ | $a$ |
| $(a, \infty)$ | $x > a$ | nessuno |
| $(-\infty, b]$ | $x \le b$ | $b$ |
| $(-\infty, b)$ | $x < b$ | nessuno |
| $(-\infty, \infty)$ | ogni reale $x$ | nessuno |

Una parentesi quadra include l'estremo, una parentesi tonda lo esclude.
:::

L'intervallo $[a, b]$ è chiuso, e $(a, b)$ è aperto. Il simbolo $\infty$ si legge «infinito». Non è un numero. L'intervallo $[a, \infty)$ non ha estremo destro: prosegue verso destra senza limite. Quindi una parentesi accanto a $\infty$ è sempre tonda. L'intervallo $(-\infty, \infty)$ è tutta la retta dei numeri $\mathbb{R}$.

Sulla retta dei numeri disegniamo un intervallo come un segmento spesso o una semiretta spessa. Un estremo incluso ha un punto pieno, e un estremo escluso ha un punto vuoto (@fig:dom-intervals).

::: figure fig:dom-intervals {fig=s17-dom-intervals width=0.8}
Quattro intervalli sulla retta dei numeri, dall'alto in basso: $[-1, 3]$, $(-1, 3)$, $[2, \infty)$ e $(-\infty, 1)$. Un punto pieno è un estremo che appartiene all'intervallo; un punto vuoto è un estremo che non gli appartiene.
:::

Alcuni domini hanno un buco. L'insieme di tutti i numeri reali tranne 2 è formato da due intervalli, $(-\infty, 2)$ e $(2, \infty)$. Lo scriviamo $(-\infty, 2) \cup (2, \infty)$. Il simbolo $\cup$ unisce due insiemi: un numero appartiene a $P \cup Q$ quando appartiene a $P$, oppure a $Q$, oppure a entrambi.

::: pitfall pit:dom-interval-order (Parentesi e ordine)
Il numero minore viene prima: scrivi $(-1, 3)$, non $(3, -1)$. Non confondere l'intervallo $(-1, 3)$ con il punto $(-1, 3)$ del piano. Il contesto indica quale dei due si intende. Se il contesto non lo indica, scrivi «l'intervallo $(-1, 3)$».
:::

## Il dominio naturale

Una funzione ha bisogno di un dominio. Quando un problema dà solo una formula, usiamo una convenzione standard.

::: definition def:dom-natural (Dominio naturale)
Sia una funzione data da una formula in $x$. Il suo **dominio naturale** è l'insieme di tutti i numeri reali $x$ per i quali la formula dà un numero reale.
:::

A questo livello, in una formula due cose possono andare storte. Un denominatore può essere 0, e il numero sotto una radice quadrata può essere negativo. Quindi troviamo il dominio naturale in due passi. Prima scriviamo una condizione per ogni denominatore ($\ne 0$) e per ogni radice quadrata ($\ge 0$). Poi risolviamo tutte le condizioni insieme.

::: example ex:dom-natural
(a) $f(x) = \frac{1}{x - 2}$. La condizione è $x - 2 \ne 0$, quindi il dominio naturale è $(-\infty, 2) \cup (2, \infty)$.

(b) $g(x) = \sqrt{3 - x}$. La condizione è $3 - x \ge 0$, cioè $x \le 3$. Il dominio naturale è $(-\infty, 3]$. La @fig:dom-natural mostra entrambi i grafici.

(c) $h(x) = \frac{\sqrt{x}}{x - 4}$. Le condizioni sono $x \ge 0$ e $x \ne 4$. Il dominio naturale è $[0, 4) \cup (4, \infty)$.

(d) $k(x) = \sqrt{x - 1} + \sqrt{5 - x}$. Le condizioni sono $x \ge 1$ e $x \le 5$. Il dominio naturale è $[1, 5]$.

(e) $m(x) = \frac{1}{x^2 + 1}$. Il denominatore è almeno 1 per ogni $x$, perché $x^2 \ge 0$. Non c'è nessuna condizione, e il dominio naturale è $\mathbb{R}$.
:::

::: figure fig:dom-natural {fig=s17-dom-natural width=1}
(a) Il grafico di $y = \sqrt{3 - x}$ termina nel punto $(3, 0)$. La sua ombra sull'asse $x$, il dominio naturale $(-\infty, 3]$, è indicata. (b) Il grafico di $y = \frac{1}{x - 2}$ ha due pezzi. La retta verticale $x = 2$ non lo interseca e il dominio naturale presenta un buco in 2.
:::

## Prodotti di due fattori

Molte condizioni conducono a una disequazione di secondo grado. Un fatto sui prodotti risolve quelle semplici.

::: proposition prop:dom-two-factors (Il segno di $(x - a)(x - b)$)
Sia $a < b$. Allora $(x - a)(x - b) > 0$ per $x < a$ e per $x > b$, e $(x - a)(x - b) < 0$ per $a < x < b$.
:::

::: proof
Un prodotto di due numeri non nulli è positivo quando hanno lo stesso segno, e negativo quando hanno segni opposti. Se $x < a$, allora anche $x < b$, quindi entrambi i fattori sono negativi e il prodotto è positivo. Se $x > b$, allora anche $x > a$, quindi entrambi i fattori sono positivi e il prodotto è positivo. Se $a < x < b$, allora $x - a > 0$ e $x - b < 0$, quindi il prodotto è negativo.
:::

Il prodotto è 0 in $x = a$ e in $x = b$. Il Capitolo 12 estende questa proposizione a prodotti di molti fattori.

::: example ex:dom-quadratic-condition
Trova il dominio naturale di $f(x) = \frac{1}{\sqrt{x^2 - 4}}$.

La radice richiede $x^2 - 4 \ge 0$, e il denominatore richiede $\sqrt{x^2 - 4} \ne 0$. Insieme, $x^2 - 4 > 0$. Ora $x^2 - 4 = (x + 2)(x - 2)$, e la @prop:dom-two-factors con $a = -2$ e $b = 2$ dà $x < -2$ oppure $x > 2$. Il dominio naturale è $(-\infty, -2) \cup (2, \infty)$.
:::

::: example ex:dom-quadratic-root
Trova il dominio naturale di $g(x) = \sqrt{6 + x - x^2}$.

Serve $6 + x - x^2 \ge 0$, cioè $x^2 - x - 6 \le 0$, oppure $(x + 2)(x - 3) \le 0$. Per la @prop:dom-two-factors il prodotto è negativo per $-2 < x < 3$, ed è 0 agli estremi. Quindi il dominio naturale è $[-2, 3]$.
:::

## Domini da una situazione

Una formula che descrive una situazione reale ha spesso un dominio più piccolo del suo dominio naturale. La situazione decide.

::: example ex:dom-situation
(a) Un quadrato di lato $s$ cm ha area $A(s) = s^2$ cm$^2$. La formula accetta ogni reale $s$. Un lato deve essere positivo, quindi il dominio è $(0, \infty)$.

(b) Una palla viene lanciata verso l'alto. Dopo $t$ secondi la sua altezza è $h(t) = 20t - 5t^2$ metri, finché non tocca terra. Tocca terra quando $20t - 5t^2 = 5t(4 - t) = 0$, cioè in $t = 4$. Quindi il dominio è $[0, 4]$. Per $t = 5$ la formula dà $-25$, ma la palla non si trova 25 m sotto il suolo.

(c) Una scatola senza coperchio è ricavata da un foglio quadrato di 20 cm per 20 cm. Da ogni angolo si ritaglia un quadrato di lato $x$ cm, e i lembi vengono piegati verso l'alto. Il volume è $V(x) = x(20 - 2x)^2$ cm$^3$. Una scatola richiede $x > 0$ e $20 - 2x > 0$, quindi il dominio è $(0, 10)$.
:::

::: pitfall pit:dom-simplify-first (Semplificare dopo il dominio)
Le formule $\frac{x^2 - 4}{x - 2}$ e $x + 2$ non sono la stessa funzione. La prima non è definita in $x = 2$, la seconda sì. Coincidono per ogni altro $x$, perché $x^2 - 4 = (x - 2)(x + 2)$. Quindi trova il dominio prima di semplificare. Il Capitolo 11 mostra che il grafico della prima formula è una retta con un punto mancante.
:::

::: check chk:dom-domain
1. Scrivi come intervalli: (a) $-2 < x \le 5$ (b) $x \ge 0$ (c) $x < -1$.
2. Trova il dominio naturale: (a) $\frac{3}{2x + 1}$ (b) $\sqrt{2x - 6}$ (c) $\frac{x}{\sqrt{4 - x}}$.
3. Trova il dominio naturale di $\sqrt{x^2 - 9}$.
4. Un rettangolo ha perimetro 24 cm e larghezza $w$ cm. Scrivi la sua area come funzione di $w$ e indica il dominio dalla situazione.
:::
