---
title: "Risolvere un triangolo qualsiasi"
source: content/S19-trigonometry/04-sine-cosine-laws/04-law-solving.md
source_hash: "f63d43e2"
translator: agent
reviewed_by: ""
---

Risolvere un triangolo significa trovare i suoi tre lati e i suoi tre angoli a partire dagli elementi che conosciamo. Il Capitolo 1 ha risolto i triangoli rettangoli. Ora possiamo risolvere ogni triangolo. I criteri di congruenza di S16 ci dicono quali tre elementi fissano un triangolo, e i due teoremi permettono di calcolare gli altri.

## Quattro casi

| Elementi noti | Criterio di S16 | Primo passo | Poi |
| --- | --- | --- | --- |
| tre lati (LLL) | @thm:cgr-sss | teorema del coseno per un angolo | teorema del coseno per un secondo angolo |
| due lati e l'angolo compreso (LAL) | @def:cgr-axiom-sas | teorema del coseno per il terzo lato | teorema del coseno per un secondo angolo |
| due angoli e un lato (ALA o AAL) | @thm:cgr-asa, @thm:pll-aas | somma degli angoli per il terzo angolo | teorema dei seni per i due lati |
| due lati e un angolo opposto a uno di essi (LLA) | nessuno | teorema dei seni per un secondo angolo | zero, uno o due triangoli |

In ogni caso il terzo angolo si ricava dalla somma degli angoli $A + B + C = 180^\circ$. Quando puoi, usa i dati di partenza e non risultati arrotondati. Quindi gli errori non crescono da un passo all'altro.

Il teorema dei seni dà un angolo dal suo seno, e vale il @pit:law-one-sine: l'angolo può essere acuto o ottuso. Il teorema del coseno dà un angolo dal suo coseno, e questo lo determina (@prop:law-cosine-fixes). Perciò nei casi LLL e LAL usa il teorema del coseno per gli angoli. Se lì usi il teorema dei seni, usalo solo per un angolo opposto a un lato che non è il più lungo. Un tale angolo è acuto, poiché un triangolo ha al massimo un angolo non acuto (@cor:pll-one-obtuse) ed è opposto al lato più lungo (@thm:iso-larger-side).

::: example ex:law-sas (Due lati e l'angolo compreso)
Risolvi il triangolo con $b = 8$, $c = 5$ e $A = 110^\circ$.

Per il teorema del coseno, $a^2 = 64 + 25 - 80 \cos 110^\circ \approx 89 + 27.36 = 116.36$, quindi $a \approx 10.79$. Il lato $c = 5$ non è il più lungo, dunque $C$ è acuto, e il teorema dei seni dà $\sin C = \frac{5 \sin 110^\circ}{10.79} \approx 0.4355$, quindi $C \approx 25.82^\circ$. Poi $B \approx 180^\circ - 110^\circ - 25.82^\circ = 44.18^\circ$.
:::

## Due lati e un angolo opposto a uno di essi

Non esiste un criterio di congruenza LLA, e il motivo sta nella @fig:law-ssa. Siano dati l'angolo $A$ e i lati $b = CA$ e $a = CB$. Disegna l'angolo $A$ e segna $C$ su un lato alla distanza $b$ da $A$. Il punto $B$ sta sull'altro lato dell'angolo e alla distanza $a$ da $C$. Quindi $B$ sta sulla circonferenza di centro $C$ e raggio $a$. Questa circonferenza può incontrare il lato dell'angolo in due punti, in un punto o in nessuno.

::: figure fig:law-ssa {fig=s19-law-ssa width=0.9}
L'angolo $A = 30^\circ$ con $b = CA = 10$ e $a = 6$. L'altezza da $C$ è 5. La circonferenza di centro $C$ e raggio 6 incontra l'altro lato dell'angolo in $B_1$ e in $B_2$, quindi due triangoli hanno questi elementi.
:::

::: proposition prop:law-ssa (Il caso ambiguo)
Siano dati l'angolo $A$ e i lati $a$ e $b$, e sia $h = b \sin A$.

1. Se $A$ è acuto: non esiste alcun triangolo quando $a < h$, esiste un triangolo rettangolo quando $a = h$, esistono due triangoli quando $h < a < b$ e un solo triangolo quando $a \ge b$.
2. Se $A$ è retto o ottuso: esiste un triangolo quando $a > b$ e nessuno quando $a \le b$.
:::

::: proof
Sia il primo lato dell'angolo la semiretta da $A$ lungo l'asse $x$ positivo, con $A$ nell'origine. Allora $C = (b \cos A, b \sin A) = (p, h)$ con $p = b \cos A$, come nella dimostrazione del @thm:law-cosines. Un punto $B = (x, 0)$ ha $CB = a$ quando $(x - p)^2 + h^2 = a^2$. Il triangolo esiste quando $x > 0$, poiché $B$ deve stare sulla semiretta ed essere diverso da $A$.

Se $a < h$, l'equazione non ha soluzioni. Se $a = h$, ha l'unica soluzione $x = p$, e l'angolo in $B$ è retto. Se $a > h$, ha le due soluzioni $x = p \pm k$ con $k = \sqrt{a^2 - h^2}$. La maggiore è positiva quando $p + k > 0$, e la minore è positiva quando $p - k > 0$.

Sia $A$ acuto, quindi $p > 0$, e sia $a > h$. Allora $p + k > 0$, quindi esiste almeno un triangolo. Inoltre $p - k > 0$ significa $k < p$, cioè $a^2 - h^2 < p^2$, ovvero $a^2 < p^2 + h^2 = b^2$. Perciò la seconda soluzione dà un secondo triangolo esattamente quando $a < b$.

Sia $A$ retto o ottuso, quindi $p \le 0$. Allora $p - k < 0$, e $p + k > 0$ significa $k > -p \ge 0$, cioè $a^2 - h^2 > p^2$, ovvero $a > b$.
:::

Il nome **caso ambiguo** per LLA deriva da questi due triangoli. Nel caso dei due triangoli, gli angoli in $B_1$ e $B_2$ sono supplementari: il triangolo $CB_1B_2$ è isoscele, quindi i suoi angoli alla base sono uguali, e l'angolo $AB_1C$ è supplementare a uno di essi. Questa è la coppia di angoli con lo stesso seno della Sezione 1.

::: example ex:law-two (Due triangoli)
Risolvi il triangolo con $A = 30^\circ$, $b = 10$ e $a = 6$ (@fig:law-ssa).

Qui $h = 10 \sin 30^\circ = 5$, e $5 < 6 < 10$, quindi ci sono due triangoli. Per il teorema dei seni, $\sin B = \frac{10 \sin 30^\circ}{6} = \frac56$. Quindi $B \approx 56.44^\circ$ oppure $B \approx 123.56^\circ$.

Nel primo triangolo, $C \approx 180^\circ - 30^\circ - 56.44^\circ = 93.56^\circ$, e $c = \frac{6 \sin 93.56^\circ}{\sin 30^\circ} \approx 11.98$. Nel secondo, $C \approx 26.44^\circ$ e $c \approx 5.34$.
:::

::: example ex:law-one (Un solo triangolo)
Risolvi il triangolo con $A = 30^\circ$, $b = 10$ e $a = 12$.

Ora $a \ge b$, quindi esiste un solo triangolo. Il teorema dei seni dà $\sin B = \frac{10 \cdot \frac12}{12} = \frac{5}{12}$, quindi $B \approx 24.62^\circ$ oppure $B \approx 155.38^\circ$. Il secondo valore è impossibile, poiché $30^\circ + 155.38^\circ > 180^\circ$. Quindi $B \approx 24.62^\circ$, $C \approx 125.38^\circ$ e $c = \frac{12 \sin 125.38^\circ}{\sin 30^\circ} \approx 19.57$.
:::

::: pitfall pit:law-ssa-calculator (La calcolatrice mostra un solo angolo)
Nel caso LLA la calcolatrice dà solo l'angolo acuto $B$. Controlla sempre anche l'angolo ottuso $180^\circ - B$: dà un secondo triangolo quando $A + (180^\circ - B) < 180^\circ$, cioè quando $B > A$. Se $\sin B > 1$, non esiste alcun triangolo.
:::

::: check chk:law-solving
1. Quanti triangoli hanno $A = 50^\circ$, $b = 10$ e $a = 8$? E con $a = 7$?
2. Risolvi il triangolo con $a = 7$, $b = 8$ e $c = 9$.
3. Risolvi il triangolo con $A = 120^\circ$, $a = 14$ e $b = 10$.
:::
