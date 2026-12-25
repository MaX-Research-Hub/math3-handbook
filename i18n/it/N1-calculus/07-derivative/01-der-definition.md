---
title: La derivata in un punto
source: content/N1-calculus/07-derivative/01-der-definition.md
source_hash: "56dbda04"
translator: agent
reviewed_by: ""
---

Sia $f$ definita su un intervallo aperto che contiene il punto $a$. Per un passo $h \ne 0$ con $a + h$ nell'intervallo, la retta per i punti $(a, f(a))$ e $(a + h, f(a + h))$ del grafico ha pendenza
$$ \frac{f(a + h) - f(a)}{h} . $$
Questo è il **rapporto incrementale** di $f$ in $a$ con passo $h$: l'incremento verticale del grafico diviso per quello orizzontale, come nella @fig:der-difference-quotient. È il tasso medio di variazione di $f$ tra $a$ e $a + h$. Il rapporto è definito per ogni $h \ne 0$ vicino a 0, e non è definito in $h = 0$, dove darebbe $0/0$. Perciò il suo valore «in» $h = 0$ può essere solo un limite, nel senso della @def:function-limit.

::: figure fig:der-difference-quotient {fig=n1-difference-quotient width=0.8}
Il rapporto incrementale è la pendenza della retta secante per $(a, f(a))$ e $(a + h, f(a + h))$: l'incremento verticale $f(a + h) - f(a)$ diviso per quello orizzontale $h$. Per $h < 0$ il secondo punto si trova a sinistra di $a$, e il rapporto è di nuovo la pendenza della retta per i due punti.
:::

::: definition def:derivative (Derivata)
Sia $f$ definita su un intervallo aperto che contiene $a$. La **derivata** di $f$ in $a$ è il limite
$$ f'(a) = \lim_{h \to 0} \frac{f(a + h) - f(a)}{h} , $$ {#eq:der-derivative}
quando questo limite esiste.
:::

::: lean def:derivative
:::

::: definition def:differentiable-at (Derivabile in un punto)
La funzione $f$ è **derivabile** in $a$ quando il limite dell'@eq:der-derivative esiste, cioè quando $f$ ha una derivata in $a$.
:::

Con $x = a + h$ lo stesso limite è
$$ f'(a) = \lim_{x \to a} \frac{f(x) - f(a)}{x - a} , $$
e useremo l'una o l'altra forma secondo la comodità. La derivata è un numero. È la pendenza del grafico nel punto $(a, f(a))$ e il tasso di variazione di $f$ in $a$. Quando $f(t)$ è la posizione di un corpo al tempo $t$, la derivata $f'(t)$ è la sua velocità.

::: example ex:der-from-definition (Derivate dalla definizione)
1. Una costante $f(x) = c$ ha rapporto incrementale $(c - c)/h = 0$ per ogni $h \ne 0$, quindi $f'(a) = 0$.
2. Una funzione lineare $f(x) = mx + c$ ha rapporto incrementale $mh/h = m$, quindi $f'(a) = m$ per ogni $a$.
3. Per $f(x) = x^2$ il rapporto è $\big((a + h)^2 - a^2\big)/h = (2ah + h^2)/h = 2a + h$ per $h \ne 0$, e tende a $2a$. Quindi $f'(a) = 2a$.
4. Per $f(x) = x^3$ il rapporto è $3a^2 + 3ah + h^2$, che tende a $3a^2$.
5. Per $f(x) = 1/x$ e $a \ne 0$, prendi $|h| < |a|$, così che $a + h \ne 0$. Allora
$$ \frac{1}{h} \Big( \frac{1}{a + h} - \frac{1}{a} \Big) = \frac{a - (a + h)}{h \, a (a + h)} = \frac{-1}{a(a + h)} , $$
che tende a $-1/a^2$ per la @prop:cont-limit-algebra. Quindi $f'(a) = -1/a^2$.
6. Per $f(x) = \sqrt x$ e $a > 0$, prendi $|h| < a$. Moltiplichiamo numeratore e denominatore per $\sqrt{a + h} + \sqrt a$:
$$ \frac{\sqrt{a + h} - \sqrt a}{h} = \frac{(a + h) - a}{h \big(\sqrt{a + h} + \sqrt a\big)} = \frac{1}{\sqrt{a + h} + \sqrt a} . $$
La radice quadrata è continua in $a$ (@ex:cont-sqrt), quindi il rapporto tende a $1/(2\sqrt a)$.
:::

Nel caso 4, con $a = 1$, il rapporto è $3 + 3h + h^2$. La tabella ne dà i valori per alcuni passi positivi e negativi.

| $h$ | $0.1$ | $0.01$ | $0.001$ | $-0.001$ | $-0.01$ | $-0.1$ |
| --- | --- | --- | --- | --- | --- | --- |
| rapporto | $3.31$ | $3.0301$ | $3.003001$ | $2.997001$ | $2.9701$ | $2.71$ |

I valori si avvicinano a 3 dall'alto per $h > 0$ e dal basso per $h < 0$. Una tabella di questo genere suggerisce il limite, e l'algebra dell'esempio lo dimostra. Per una funzione data da un programma è disponibile solo la tabella; l'@exr:der-quotient-compute mostra che allora, per gli errori di arrotondamento, il passo non può essere troppo piccolo.

Per la pietra che cade della pagina iniziale, $s(t) = 5t^2$ dà $s'(t) = 10t$ per il terzo caso. Quindi la velocità al tempo 1 è 10 metri al secondo, come suggerivano le medie.

::: definition def:tangent-line (Retta tangente)
Sia $f$ derivabile in $a$. La **retta tangente** al grafico di $f$ nel punto $(a, f(a))$ è la retta per questo punto con pendenza $f'(a)$:
$$ y = f(a) + f'(a)(x - a) . $$
:::

Per $f(x) = x^3$ con $a = 1$ la retta tangente è $y = 1 + 3(x - 1) = 3x - 2$. Incontra di nuovo il grafico: $x^3 - 3x + 2 = (x - 1)^2 (x + 2)$, quindi la retta e il grafico si incontrano in $x = 1$ e in $x = -2$. Il fattore doppio $(x - 1)^2$ è il segno algebrico della tangenza; il Capitolo 9 lo precisa con l'ordine di contatto.

::: pitfall pit:der-tangent-touch
A scuola una tangente a una circonferenza è una retta che incontra la circonferenza in un punto e lascia tutta la circonferenza da una sola parte. Per i grafici possono essere false entrambe le proprietà. La tangente a $x^3$ in 1 incontra di nuovo il grafico in $-2$. La tangente a $x^3$ in 0 è la retta $y = 0$, e il grafico la attraversa: sta sotto la retta per $x < 0$ e sopra per $x > 0$. A definire la retta tangente è la pendenza $f'(a)$, e nient'altro.
:::

Una funzione può avere una derivata in ogni punto di un intervallo. In questo caso anche la derivata è una funzione.

::: definition def:differentiable-on (Derivabile su un intervallo)
Sia $f$ definita su un intervallo aperto $I$. La funzione $f$ è **derivabile** su $I$ quando è derivabile in ogni punto di $I$. In tal caso la funzione $f' : I \to \mathbb{R}$ che in $x$ vale $f'(x)$ è la derivata di $f$ su $I$. Su un intervallo chiuso $[a, b]$, la funzione $f$ è derivabile quando è derivabile su $(a, b)$ e i limiti laterali
$$ f'_+(a) = \lim_{h \to 0^+} \frac{f(a + h) - f(a)}{h} , \qquad f'_-(b) = \lim_{h \to 0^-} \frac{f(b + h) - f(b)}{h} $$
esistono. Sono la derivata destra in $a$ e la derivata sinistra in $b$.
:::

Quindi $(x^2)' = 2x$ su $\mathbb{R}$, e $(1/x)' = -1/x^2$ su ciascuno degli intervalli $(-\infty, 0)$ e $(0, \infty)$. Leibniz scriveva la derivata di $f$ come $\frac{df}{dx}$, e per $y = f(x)$ anche come $\frac{dy}{dx}$. La notazione ricorda il rapporto incrementale, una piccola variazione di $f$ divisa per una piccola variazione di $x$, ma è un simbolo unico e non una frazione. In questa notazione, $\frac{d}{dx} x^3 = 3x^2$ e $\frac{d}{dx}\sqrt x = \frac{1}{2\sqrt x}$ per $x > 0$.

La @fig:der-derivative-graph disegna una funzione sopra la sua derivata. Il grafico di $f'$ registra la pendenza del grafico di $f$ in ogni punto: $f'$ è positiva dove $f$ cresce, negativa dove decresce, e vale 0 nei tre punti in cui la tangente è orizzontale. Il Capitolo 8 dimostra il legame tra il segno di $f'$ e gli intervalli in cui $f$ cresce o decresce.

::: figure fig:der-derivative-graph {fig=n1-derivative-graph width=0.8}
In alto, il grafico di $f(x) = x^4 - 2x^2$. In basso, sullo stesso asse $x$, la sua derivata $f'(x) = 4x^3 - 4x$, per la @prop:power-rule. I punti indicano $x = -1, 0, 1$, dove la tangente a $f$ è orizzontale e $f'$ vale 0. Tra un punto e l'altro $f'$ non cambia segno, quindi $f$ cresce sempre o decresce sempre.
:::

::: check chk:der-definition
1. Calcola $f'(2)$ per $f(x) = x^2 - 3x$ dalla definizione.
2. Trova la retta tangente al grafico di $1/x$ nel punto $(2, \tfrac12)$.
3. Per $f(x) = |x - 1| + x$, calcola la derivata destra e la derivata sinistra in 1.
:::
