---
title: Il limite di una funzione
source: content/N1-calculus/05-continuity/01-cont-function-limits.md
source_hash: "406f625c"
translator: agent
reviewed_by: ""
---

La formula $f(x) = \dfrac{x^2 - 1}{x - 1}$ non dà alcun valore in $x = 1$, perché lì richiede $0/0$. In punti vicini a 1 dà valori senza difficoltà:

| $x$ | $0.9$ | $0.99$ | $0.999$ | $1.001$ | $1.01$ | $1.1$ |
| --- | --- | --- | --- | --- | --- | --- |
| $f(x)$ | $1.9$ | $1.99$ | $1.999$ | $2.001$ | $2.01$ | $2.1$ |

I valori si avvicinano a 2 quando $x$ si avvicina a 1, da entrambe le parti. A scuola si scrive $\lim_{x \to 1} f(x) = 2$, e lo si trova semplificando: $f(x) = x + 1$ per $x \ne 1$. Una tabella non può dimostrare un limite, perché mostra solo un numero finito di punti. Abbiamo bisogno di una definizione nello stile del limite di una successione (@def:sequence-limit), con la distanza di $x$ da 1 al posto dell'indice $n$.

Prendiamo $f(x) = x^2$ vicino ad $a = 1$, dove i valori si avvicinano a $L = 1$. Facciamo una domanda con un numero dentro: quanto vicino a 1 deve essere $x$ affinché $x^2$ sia entro $0.5$ da 1? Abbiamo bisogno di $0.5 < x^2 < 1.5$, cioè $0.707\dots < x < 1.224\dots$. Quindi ogni $x$ con $|x - 1| < 0.22$ funziona. Per la tolleranza $0.2$ lo stesso calcolo dà $0.894\dots < x < 1.095\dots$, e ogni $x$ con $|x - 1| < 0.09$ funziona. La @fig:cont-epsilon-delta mostra le due risposte come rettangoli. La tolleranza sui valori è una fascia orizzontale di altezza $2\varepsilon$, e i valori permessi di $x$ formano una fascia verticale di larghezza $2\delta$. Il grafico sopra la fascia verticale resta dentro il rettangolo in cui le due fasce si intersecano.

::: figure fig:cont-epsilon-delta {fig=n1-epsilon-delta width=1}
Il grafico di $x^2$ vicino ad $a = 1$, con $L = 1$. La fascia orizzontale contiene i valori entro $\varepsilon$ da $L$. Sopra la fascia verticale di larghezza $2\delta$ il grafico resta dentro il rettangolo. (a) Per $\varepsilon = 0.5$ ogni $\delta \le 0.22$ funziona. (b) Per $\varepsilon = 0.2$, più piccolo, il rettangolo deve essere più stretto, $\delta \le 0.095$.
:::

Un $\varepsilon$ più piccolo richiede un $\delta$ più piccolo. Il limite è $L$ quando possiamo rispondere per ogni $\varepsilon$. Due dettagli richiedono attenzione. Non è necessario che la funzione sia definita in $a$, e il suo eventuale valore in $a$ non ha alcun ruolo, quindi guardiamo solo i punti con $x \ne a$. Inoltre devono esserci punti del dominio vicini ad $a$, altrimenti la domanda non ha senso.

::: definition def:function-limit (Limite di una funzione)
Sia $D$ un insieme di numeri reali, sia $f : D \to \mathbb{R}$ una funzione e sia $a$ un numero reale tale che ogni intervallo $(a - r, a + r)$ con $r > 0$ contenga un punto di $D$ diverso da $a$. Un numero $L$ è il **limite della funzione** $f$ in $a$, si scrive $\lim_{x \to a} f(x) = L$ oppure $f(x) \to L$ per $x \to a$, quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che
$$ |f(x) - L| < \varepsilon \quad\text{per ogni } x \in D \text{ con } 0 < |x - a| < \delta . $$ {#eq:cont-limit-def}
:::

La condizione $0 < |x - a|$ esclude il punto $a$ stesso. La condizione su $a$ è verificata, in un intervallo con più di un punto, da ogni punto interno e da ciascuno dei due estremi. Quindi per funzioni definite su intervalli non è una restrizione. Con essa, una funzione ha al massimo un limite in $a$.

::: proposition prop:cont-limit-unique (Il limite è unico)
Se $\lim_{x \to a} f(x) = L$ e $\lim_{x \to a} f(x) = M$, allora $L = M$.
:::

::: proof
Supponiamo che $L \ne M$ e poniamo $\varepsilon = |L - M|/2 > 0$. I due limiti forniscono due numeri $\delta_1$ e $\delta_2$. Sia $\delta$ il più piccolo dei due e scegliamo un punto $x \in D$ con $0 < |x - a| < \delta$, che esiste per la condizione su $a$. Allora $|L - M| \le |L - f(x)| + |f(x) - M| < 2\varepsilon = |L - M|$, il che è falso.
:::

::: lean prop:cont-limit-unique
:::

Una dimostrazione che $\lim_{x \to a} f(x) = L$ è una ricetta che trasforma ogni $\varepsilon$ in un $\delta$. La ricetta si trova come per le successioni: scriviamo $|f(x) - L|$ come prodotto di $|x - a|$ per un altro fattore, e maggioriamo quest'altro fattore.

::: example ex:cont-limit-proofs (Limiti dalla definizione)
1. $\lim_{x \to 3} (2x + 1) = 7$. Qui $|(2x + 1) - 7| = 2|x - 3|$. Dato $\varepsilon > 0$, poni $\delta = \varepsilon/2$. Se $0 < |x - 3| < \delta$, allora $|(2x + 1) - 7| < 2\delta = \varepsilon$.
2. $\lim_{x \to 1} x^2 = 1$. Qui $|x^2 - 1| = |x - 1|\,|x + 1|$. Il secondo fattore non è costante, quindi prima teniamo $x$ vicino a 1: se $|x - 1| < 1$, allora $0 < x < 2$ e $|x + 1| < 3$. Dato $\varepsilon > 0$, poni $\delta = \min(1, \varepsilon/3)$. Se $0 < |x - 1| < \delta$, allora $|x^2 - 1| < 3\delta \le \varepsilon$. Per $\varepsilon = 0.5$ questo dà $\delta = 1/6$, più piccolo del miglior $\delta \approx 0.22$ della @fig:cont-epsilon-delta. Va bene qualunque $\delta$ che funzioni.
3. $\lim_{x \to 1} \dfrac{x^2 - 1}{x - 1} = 2$. Per $x \ne 1$ la funzione vale $x + 1$, quindi $|f(x) - 2| = |x - 1|$ e $\delta = \varepsilon$ funziona. La definizione non guarda mai il punto $x = 1$.
4. $\lim_{x \to 2} \dfrac1x = \dfrac12$. Qui $\left|\dfrac1x - \dfrac12\right| = \dfrac{|x - 2|}{2|x|}$. Se $|x - 2| < 1$, allora $x > 1$ e la frazione è minore di $|x - 2|/2$. Quindi $\delta = \min(1, 2\varepsilon)$ funziona.
:::

::: example ex:cont-no-limit (Una funzione senza limite)
Sia $H(x) = 0$ per $x < 0$ e $H(x) = 1$ per $x \ge 0$. Dimostriamo che $H$ non ha limite in 0. Supponiamo che $\lim_{x \to 0} H(x) = L$ e poniamo $\varepsilon = \tfrac12$. Ogni intervallo $(-\delta, \delta)$ contiene un punto $x < 0$ con $H(x) = 0$ e un punto $x > 0$ con $H(x) = 1$. Entrambi i valori sarebbero entro $\tfrac12$ da $L$, quindi $1 = |1 - 0| < \tfrac12 + \tfrac12$, il che è falso.
:::

La funzione $H$ non ha limite perché fa due cose diverse sui due lati di 0. Ciascun lato, da solo, si comporta bene, e un limite laterale guarda un lato soltanto. La @fig:cont-one-sided mostra una funzione i cui due lati tendono a due valori diversi.

::: figure fig:cont-one-sided {fig=n1-one-sided-limits width=0.8}
La funzione $f(x) = 1 + x^2/2$ per $x < 1$ e $f(x) = x - \tfrac12$ per $x \ge 1$. Da sinistra i valori tendono a $\tfrac32$ (punto vuoto); da destra tendono a $\tfrac12$, che è anche $f(1)$ (punto pieno). I due limiti laterali esistono e sono diversi, quindi $\lim_{x \to 1} f(x)$ non esiste.
:::

::: definition def:one-sided-limit (Limiti laterali)
Sia $f : D \to \mathbb{R}$ e sia $a$ un numero tale che ogni intervallo $(a, a + r)$ con $r > 0$ contenga un punto di $D$. Il numero $L$ è il **limite laterale** di $f$ in $a$ da destra, che si scrive $\lim_{x \to a^+} f(x) = L$, quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $|f(x) - L| < \varepsilon$ per ogni $x \in D$ con $a < x < a + \delta$. Il limite da sinistra, $\lim_{x \to a^-} f(x)$, è la stessa cosa con $a - \delta < x < a$.
:::

Per la funzione $H$ di prima, $\lim_{x \to 0^-} H(x) = 0$ e $\lim_{x \to 0^+} H(x) = 1$: su ciascun lato la funzione è costante, e ogni $\delta$ funziona. In un estremo di un intervallo c'è un solo lato. Per esempio $\lim_{x \to 0^+} \sqrt x = 0$, perché $\sqrt x < \varepsilon$ per $0 < x < \varepsilon^2$.

::: proposition prop:cont-two-sides (Il limite esiste quando i due limiti laterali sono uguali)
Supponiamo che in ogni intervallo $(a - r, a + r)$ ci siano punti di $D$ sia a sinistra sia a destra di $a$. Allora $\lim_{x \to a} f(x) = L$ se e solo se entrambi i limiti laterali in $a$ esistono e sono uguali a $L$.
:::

::: proof
Se $\lim_{x \to a} f(x) = L$, il $\delta$ relativo a un $\varepsilon$ funziona per entrambi i lati, perché sia $a < x < a + \delta$ sia $a - \delta < x < a$ implicano $0 < |x - a| < \delta$. Viceversa, siano i due limiti laterali entrambi $L$ e sia $\varepsilon > 0$. I due lati forniscono $\delta_1$ e $\delta_2$. Con $\delta = \min(\delta_1, \delta_2)$, ogni $x$ con $0 < |x - a| < \delta$ sta su uno dei due lati, quindi $|f(x) - L| < \varepsilon$.
:::

Nell'ultimo tipo di limite $x$ cresce oltre ogni numero. La funzione $f(x) = \dfrac{2x + 1}{x + 1}$ assume i valori $1.5$, $1.833\dots$, $1.990\dots$ in $x = 1, 5, 100$. I valori tendono a 2, e la @fig:cont-limit-at-infinity mostra il grafico che entra in una fascia attorno al valore 2 e ci resta dentro. Ora la domanda non è «quanto vicino ad $a$» ma «quanto grande».

::: figure fig:cont-limit-at-infinity {fig=n1-limit-at-infinity width=0.8}
Il grafico di $f(x) = (2x + 1)/(x + 1) = 2 - 1/(x + 1)$. Per $\varepsilon = 0.2$ il grafico resta dentro la fascia $|y - 2| < \varepsilon$ per ogni $x > M = 4$. Un $\varepsilon$ più piccolo richiede un $M$ più grande.
:::

::: definition def:limit-at-infinity (Limite all'infinito)
Sia $f : D \to \mathbb{R}$, dove $D$ non è limitato superiormente. Il numero $L$ è il **limite all'infinito** di $f$, che si scrive $\lim_{x \to \infty} f(x) = L$, quando per ogni $\varepsilon > 0$ esiste un numero $M$ tale che $|f(x) - L| < \varepsilon$ per ogni $x \in D$ con $x > M$. Il limite $\lim_{x \to -\infty} f(x)$ è la stessa cosa con $x < M$, per un insieme $D$ non limitato inferiormente.
:::

Nell'esempio, $|f(x) - 2| = \dfrac{1}{x + 1}$, che è minore di $\varepsilon$ quando $x > 1/\varepsilon - 1$. Quindi $M = 1/\varepsilon - 1$ funziona, e per $\varepsilon = 0.2$ si ottiene $M = 4$ come in figura. Una successione $(a_n)$ è una funzione sull'insieme $D = \{1, 2, 3, \dots\}$, e per essa la @def:limit-at-infinity coincide con la @def:sequence-limit.

::: remark rem:cont-infinite-limits (Limiti infiniti)
Vicino a un punto una funzione può anche crescere oltre ogni numero. Scriviamo $\lim_{x \to a} f(x) = \infty$ quando per ogni numero $K$ esiste un $\delta > 0$ tale che $f(x) > K$ per ogni $x \in D$ con $0 < |x - a| < \delta$. Per esempio $\lim_{x \to 0} 1/x^2 = \infty$, con $\delta = 1/\sqrt K$ per $K > 0$. Cambiando le parole nello stesso modo si definiscono $\lim_{x \to \infty} f(x) = \infty$ e i limiti infiniti da un solo lato. Dire che un limite è infinito vuol dire precisare in che modo il limite, come numero, non esiste.
:::

::: pitfall pit:cont-plug-in
A scuola un limite si trova spesso sostituendo $x = a$ nella formula. Questa non è la definizione, e può dare la risposta sbagliata. Per $H$ dell'@ex:cont-no-limit il valore $H(0) = 1$ esiste, ma il limite non esiste. Per $(x^2 - 1)/(x - 1)$ il limite esiste, ma il valore non esiste. Il limite guarda solo i punti vicini ad $a$, mai $a$ stesso. Sostituire $x = a$ è corretto esattamente per le funzioni continue della @sec:cont-continuity.
:::

::: check chk:cont-function-limits
1. Per $\lim_{x \to 4} (5 - 3x) = -7$, trova un $\delta$ che funzioni per $\varepsilon = 0.03$ e una formula per $\delta$ in termini di $\varepsilon$.
2. Trova $\lim_{x \to 0^-} \dfrac{|x|}{x}$ e $\lim_{x \to 0^+} \dfrac{|x|}{x}$. Esiste $\lim_{x \to 0} \dfrac{|x|}{x}$?
3. Per $\lim_{x \to \infty} \dfrac{x}{x + 3} = 1$, trova un $M$ che funzioni per $\varepsilon = 0.01$.
:::
