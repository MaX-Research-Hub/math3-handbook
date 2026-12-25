---
title: Uscire da ogni compatto
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/04-exu-blowup.md
source_hash: "75428fb3"
translator: agent
reviewed_by: ""
---

Un intervallo massimale $(\omega_-, \omega_+)$ può terminare per due motivi. La soluzione può tendere all'infinito, come fa $1/(1 - t)$ in $t = 1$. Oppure il grafico può incontrare il bordo di $U$, come avviene per una soluzione di $y' = -t/y$ nel semipiano $y > 0$ quando raggiunge $y = 0$. In questa sezione dimostriamo che non esiste un terzo motivo. Una soluzione massimale non può fermarsi all'interno di $U$: il suo grafico lascia ogni compatto di $U$ e non vi fa più ritorno.

## Il teorema

Per un compatto $K \subseteq U$ e $\delta > 0$, sia $K_\delta$ l'insieme dei punti $(s, \mathbf{y})$ con $|s - t| \le \delta$ e $\lVert \mathbf{y} - \mathbf{x} \rVert \le \delta$ per un certo $(t, \mathbf{x}) \in K$. La funzione $(t, \mathbf{x}) \mapsto \max(|t|, \lVert \mathbf{x} \rVert)$ è una norma su $\mathbb{R} \times \mathbb{R}^n$, e $K_\delta$ è l'insieme dei punti a distanza al massimo $\delta$ da $K$ rispetto a questa norma. Il complementare di $U$ è chiuso e disgiunto da $K$, quindi la sua distanza da $K$ è positiva (@cor:mcont-nearest-point). Perciò $K_\delta \subseteq U$ per un $\delta > 0$ abbastanza piccolo. L'insieme $K_\delta$ è chiuso e limitato, quindi è compatto.

::: theorem thm:exu-blowup (Una soluzione massimale lascia ogni compatto)
Sia $\mathbf{f}$ continua e localmente lipschitziana in $\mathbf{x}$ su $U$, e sia $\mathbf{x}$ una soluzione massimale su $(\omega_-, \omega_+)$. Allora per ogni compatto $K \subseteq U$ esiste un $t_K < \omega_+$ tale che $(t, \mathbf{x}(t)) \notin K$ per ogni $t \in (t_K, \omega_+)$. Lo stesso vale in $\omega_-$.
:::

::: proof
Se $\omega_+ = \infty$, prendiamo $t_K$ maggiore di tutti i tempi dei punti di $K$. Sia $\omega_+ < \infty$. Scegliamo $\delta > 0$ con $K_\delta \subseteq U$, sia $M > 0$ una maggiorazione per $\lVert \mathbf{f} \rVert$ su $K_\delta$, e sia $h = \min(\delta, \delta/M)$.

Per ogni punto $(s, \boldsymbol{\xi}) \in K$, il rettangolo $[s - \delta, s + \delta] \times \bar B(\boldsymbol{\xi}, \delta)$ è contenuto in $K_\delta$. Perciò il @thm:exu-picard-lindelof, con $a = r = \delta$ e la maggiorazione $M$, fornisce una soluzione per $(s, \boldsymbol{\xi})$ su $[s - h, s + h]$. La lunghezza $h$ è la stessa per tutti i punti di $K$.

Supponiamo che l'enunciato sia falso. Allora esistono tempi $t$ arbitrariamente vicini a $\omega_+$ con $(t, \mathbf{x}(t)) \in K$. Prendiamone uno con $t > \omega_+ - h$. La soluzione $\mathbf{y}$ per $(t, \mathbf{x}(t))$ su $[t - h, t + h]$ coincide con $\mathbf{x}$ in $t$. Per il @lem:exu-gluing le due si incollano in una soluzione su $(\omega_-, \omega_+) \cup [t, t + h]$, e $t + h > \omega_+$. Ciò contraddice la massimalità di $\mathbf{x}$. L'estremo $\omega_-$ si tratta allo stesso modo, con le soluzioni su $[s - h, s]$.
:::

La dimostrazione dà qualcosa di più dell'enunciato: una soluzione che sta in $K$ al tempo $t$ esiste almeno fino a $t + h$, con un $h$ che dipende solo da $K$. La @fig:exu-maximal mostra i due modi di uscire. Nel pannello (a) il dominio è un semipiano e il grafico incontra il suo bordo. Nel pannello (b) il dominio è tutto il piano e la soluzione tende all'infinito.

::: figure fig:exu-maximal {fig=n4-exu-maximal panels=2 cols=2 width=1.0}
(a) La soluzione massimale $y = \sqrt{4 - t^2}$ di $y' = -t/y$ nel semipiano $y > 0$, con $y(0) = 2$. Il suo intervallo massimale è $(-2, 2)$. Lascia il rettangolo compatto $K$ (tratteggiato) e incontra il bordo $y = 0$ del dominio, dove il secondo membro non è definito. (b) La soluzione massimale $y = \tan t$ di $y' = 1 + y^2$ con $y(0) = 0$, su $(-\pi/2, \pi/2)$. Lascia ogni compatto del piano tendendo all'infinito, con gli asintoti $t = \pm\pi/2$ (tratteggiati).
:::

## Esplosione su una striscia

Quando $U$ è una striscia $J \times \mathbb{R}^n$, l'unico bordo che una soluzione può raggiungere in tempo finito è all'infinito.

::: corollary cor:exu-blowup-strip (Esplosione su una striscia)
Sia $U = (\alpha, \beta) \times \mathbb{R}^n$ con $-\infty \le \alpha < \beta \le \infty$, e sia $\mathbf{x}$ una soluzione massimale su $(\omega_-, \omega_+)$. Se $\omega_+ < \beta$, allora $\lVert \mathbf{x}(t) \rVert \to \infty$ per $t \to \omega_+$. Se $\omega_- > \alpha$, allora $\lVert \mathbf{x}(t) \rVert \to \infty$ per $t \to \omega_-$.
:::

::: proof
Sia $\omega_+ < \beta$, sia $t_0 \in (\omega_-, \omega_+)$ e sia $R > 0$. L'insieme $K = [t_0, \omega_+] \times \bar B(\mathbf{0}, R)$ è compatto ed è contenuto in $U$, poiché $\alpha < t_0$ e $\omega_+ < \beta$. Per il @thm:exu-blowup, $(t, \mathbf{x}(t)) \notin K$ per $t$ vicino a $\omega_+$. Per tali $t$ il tempo appartiene a $[t_0, \omega_+]$, quindi $\lVert \mathbf{x}(t) \rVert > R$.
:::

Perciò la soluzione non solo diventa illimitata: la sua norma tende all'infinito. Quando $\omega_+ < \infty$ e $\lVert \mathbf{x}(t) \rVert \to \infty$ per $t \to \omega_+$, diciamo che la soluzione **esplode in tempo finito**, e chiamiamo questo fatto **esplosione in tempo finito**. Per $y' = y^2$ con $y(0) = c > 0$ il tempo di esplosione è $1/c$. Un valore iniziale più grande esplode prima, come mostra la @fig:exu-opening.

::: example ex:exu-cubic-damping (Un'esplosione nel passato)
L'equazione $x' = -x^3$ su $U = \mathbb{R}^2$ ha le soluzioni $x = x_0/\sqrt{1 + 2x_0^2 t}$ con $x(0) = x_0 \ne 0$. L'intervallo massimale è $(-1/(2x_0^2), \infty)$. In avanti nel tempo la soluzione decade a $0$, mentre all'indietro esplode in $t = -1/(2x_0^2)$. La retta di fase del Capitolo 1 vede solo il decadimento: mostra le frecce verso $0$, ma non il tempo che una soluzione richiede.
:::

::: example ex:exu-riccati-blowup (L'esempio guida esplode)
Dimostriamo l'affermazione del Capitolo 1 secondo cui le soluzioni di $y' = y^2 - t$ che lasciano l'antimbuto per $\beta(t) = \sqrt{t + 1}$ tendono all'infinito in tempo finito.

Per prima cosa, una soluzione che raggiunge un punto $(t_1, b)$ con $b \ge 1$ e $b^2 \ge 2t_1 + 4$ esplode prima di $t_1 + 2/b$. Finché $y \ge b$ e $t_1 \le t \le t_1 + 2/b$, si ha $t \le t_1 + 2 \le b^2/2 \le y^2/2$, quindi $y' \ge y^2/2 > 0$. Perciò $y$ cresce e resta sopra $b$ su questo intervallo, e $(1/y)' = -y'/y^2 \le -\tfrac12$. Allora $1/y(t) \le 1/b - (t - t_1)/2$, e il secondo membro è $0$ in $t_1 + 2/b$. Una soluzione positiva non può raggiungere questo istante, quindi $\omega_+ \le t_1 + 2/b$, e per il @cor:exu-blowup-strip $y \to \infty$.

Ora prendiamo una soluzione che attraversa $\beta$ verso l'alto al tempo $t_0$. Per la @prop:foe-fences resta sopra $\beta$, quindi $y \ge \sqrt{t + 1}$ e $y' = y^2 - t \ge 1$ per $t \ge t_0$. Se $\omega_+ < \infty$, abbiamo finito per il @cor:exu-blowup-strip. Altrimenti $y(t) \ge t - t_0$ per ogni $t \ge t_0$, e per $t$ grandi ciò dà $y(t) \ge 1$ e $y(t)^2 \ge (t - t_0)^2 \ge 2t + 4$. Per la prima parte la soluzione esplode, quindi $\omega_+ < \infty$ in entrambi i casi.
:::

## Esistenza globale

Il teorema trasforma il problema dell'esistenza globale in un problema di limitatezza. Una soluzione che resta limitata su una striscia non può lasciare i compatti, quindi esiste finché esiste la striscia. La maggiorazione più semplice è una condizione di crescita su $\mathbf{f}$.

::: proposition prop:exu-linear-growth (Campi a crescita lineare)
Sia $\mathbf{f}$ continua e localmente lipschitziana in $\mathbf{x}$ su $U = (\alpha, \beta) \times \mathbb{R}^n$, e supponi che esistano funzioni continue $a, b \ge 0$ su $(\alpha, \beta)$ tali che
$$ \lVert \mathbf{f}(t, \mathbf{x}) \rVert \le a(t) + b(t) \lVert \mathbf{x} \rVert \qquad \text{for all } (t, \mathbf{x}) \in U . $$ {#eq:exu-linear-growth}
Allora ogni soluzione massimale esiste su tutto $(\alpha, \beta)$.
:::

::: proof
Sia $\mathbf{x}$ una soluzione massimale su $(\omega_-, \omega_+)$ con $\mathbf{x}(t_0) = \mathbf{x}_0$, e supponiamo $\omega_+ < \beta$. Sull'intervallo compatto $[t_0, \omega_+]$ le funzioni $a$ e $b$ hanno massimi $A$ e $B$. Per $t_0 \le t < \omega_+$ l'equazione integrale dà
$$ \lVert \mathbf{x}(t) \rVert \le \lVert \mathbf{x}_0 \rVert + \int_{t_0}^t \big( A + B \lVert \mathbf{x}(s) \rVert \big) \, ds \le \lVert \mathbf{x}_0 \rVert + A(\omega_+ - t_0) + B \int_{t_0}^t \lVert \mathbf{x}(s) \rVert \, ds . $$
Per ogni $c \in (t_0, \omega_+)$, la disuguaglianza di Grönwall su $[t_0, c]$ dà $\lVert \mathbf{x}(t) \rVert \le \big( \lVert \mathbf{x}_0 \rVert + A(\omega_+ - t_0) \big) e^{B(\omega_+ - t_0)}$. La maggiorazione non dipende da $c$, quindi $\mathbf{x}$ è limitata su $[t_0, \omega_+)$. Ciò contraddice il @cor:exu-blowup-strip. L'estremo $\omega_-$ si tratta allo stesso modo.
:::

I sistemi lineari $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ soddisfano l'@eq:exu-linear-growth con $a = \lVert \mathbf{b} \rVert$ e $b = \lVert A \rVert$, quindi le loro soluzioni esistono su tutto l'intervallo dei coefficienti. Lo stesso vale per ogni campo con derivata $D_{\mathbf{x}}\mathbf{f}$ limitata, come il pendolo, poiché allora $\lVert \mathbf{f}(t, \mathbf{x}) \rVert \le \lVert \mathbf{f}(t, \mathbf{0}) \rVert + L \lVert \mathbf{x} \rVert$. Una crescita più che lineare può far esplodere le soluzioni oppure no: $x' = x^2$ esplode e $x' = -x^3$ no, in avanti nel tempo. Le maggiorazioni che vengono dall'equazione stessa, come un'energia conservata, sono spesso migliori di quelle su $\mathbf{f}$. La @sec:exu-time-change fornisce un esempio.

::: check chk:exu-blowup
1. Ogni soluzione di $x' = x \cos x + \sin t$ esiste su tutto $\mathbb{R}$?
2. Trova l'intervallo massimale della soluzione di $y' = y^3$ con $y(0) = 1$, e il limite di $y$ al suo estremo destro.
3. Una soluzione massimale sulla striscia $\mathbb{R} \times \mathbb{R}^n$ è limitata su $[0, \omega_+)$. Che cosa puoi dire di $\omega_+$?
:::
