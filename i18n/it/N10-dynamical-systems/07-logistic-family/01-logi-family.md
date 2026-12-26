---
title: L'applicazione logistica
source: content/N10-dynamical-systems/07-logistic-family/01-logi-family.md
source_hash: "68b729a9"
translator: agent
reviewed_by: ""
---

L'applicazione logistica è l'applicazione non lineare più semplice di un intervallo, una parabola, e la sua dinamica contiene già la maggior parte dei fenomeni di questo libro. Questa sezione la introduce, mostra da dove viene e dimostra che le sue orbite sono docili finché $\mu \le 3$.

## Dall'equazione logistica all'applicazione logistica

L'equazione logistica (@eq:ode-logistic), $y' = r y (1 - y/K)$, descrive una popolazione che cresce in modo continuo verso la capacità $K$. Le sue soluzioni sono monotone e tendono a $K$. Il metodo di Eulero con passo $h > 0$ la sostituisce con la ricorsione
$$ y_{n+1} = y_n + h r y_n \left( 1 - \frac{y_n}{K} \right) . $$
Poni $\mu = 1 + hr$ e $x_n = \dfrac{hr}{\mu K} \, y_n$. Un breve calcolo dà
$$ x_{n+1} = \mu x_n (1 - x_n) . $$ {#eq:logi-euler}
Quindi lo schema di Eulero è l'applicazione logistica con $\mu = 1 + hr$, in una variabile riscalata. La capacità $y = K$ diventa il punto fisso $x = hr/\mu = 1 - 1/\mu$. Quando il passo $h$ è piccolo, $\mu$ è vicino a $1$ e lo schema segue le soluzioni. Quando $hr > 2$ lo schema oscilla per sempre attorno alla capacità, come mostra la sezione seguente, anche se l'equazione da cui viene non lo fa. Una popolazione di insetti che si riproduce una volta all'anno è descritta meglio dalla ricorsione che dall'equazione, e May propose la ricorsione (@eq:logi-euler) come modello di questo tipo [@may1976].

::: definition def:logi-logistic-map (L'applicazione logistica)
Per $0 < \mu \le 4$, l'**applicazione logistica** è $f_\mu \colon [0, 1] \to [0, 1]$, $f_\mu(x) = \mu x (1 - x)$. Le applicazioni $f_\mu$ formano la *famiglia logistica*.
:::

Il grafico di $f_\mu$ è una parabola rivolta verso il basso, con $f_\mu(0) = f_\mu(1) = 0$ e il massimo $f_\mu(\frac12) = \mu/4$. Quindi $f_\mu$ manda $[0, 1]$ in se stesso se e solo se $\mu \le 4$. Cresce su $[0, \frac12]$ e decresce su $[\frac12, 1]$, il suo unico punto critico è $\frac12$, ed è simmetrica: $f_\mu(1 - x) = f_\mu(x)$. La sua derivata è $f_\mu'(x) = \mu (1 - 2x)$.

Per l'@ex:orb-logistic-fixed i punti fissi di $f_\mu$ sono $0$ e $p_\mu = 1 - 1/\mu$, che appartiene a $(0, 1)$ per $\mu > 1$. I moltiplicatori sono $f_\mu'(0) = \mu$ e $f_\mu'(p_\mu) = 2 - \mu$. Quindi $0$ attira per $\mu < 1$ e respinge per $\mu > 1$, e $p_\mu$ attira per $1 < \mu < 3$ e respinge per $\mu > 3$, per il @thm:orb-attracting e la @prop:orb-repelling. A $\mu = 1$ i due punti fissi si incontrano in $0$ e si scambiano la stabilità.

## Comportamento globale per tassi di crescita piccoli

La derivata dice che cosa accade vicino a un punto fisso. Per $\mu \le 3$ possiamo dire che cosa accade a ogni orbita. La dimostrazione usa un fatto sulle applicazioni monotone.

::: lemma lem:logi-monotone (Orbite di un'applicazione crescente)
Sia $g$ un'applicazione continua non decrescente di un intervallo $[a, b]$ in se stesso. Allora ogni orbita di $g$ è monotona e converge a un punto fisso di $g$.
:::

::: proof
Sia $x \in [a, b]$ con $g(x) \ge x$. Poiché $g$ è non decrescente, $g^2(x) \ge g(x)$, e per induzione $g^{n+1}(x) \ge g^n(x)$ per ogni $n$. L'orbita cresce, è limitata superiormente da $b$ e ha un limite $L$, e $g(L) = L$ per continuità. Il caso $g(x) \le x$ è uguale, con le disuguaglianze invertite.
:::

::: theorem thm:logi-global (L'applicazione logistica per tassi di crescita piccoli)
Sia $0 < \mu \le 3$.

1. Se $\mu \le 1$, allora $f_\mu^n(x) \to 0$ per ogni $x \in [0, 1]$.
2. Se $1 < \mu \le 3$, allora $f_\mu^n(x) \to p_\mu$ per ogni $x \in (0, 1)$, mentre $0$ è fisso e $f_\mu(1) = 0$.
:::

::: proof
Scrivi $f = f_\mu$ e $p = p_\mu$. Per ogni $x$ vale
$$ f(x) - x = \mu x (p - x) , $$ {#eq:logi-above-diagonal}
quindi il grafico sta sopra la diagonale su $(0, p)$ e sotto la diagonale a destra di $p$.

1. Se $\mu \le 1$, allora $p \le 0$, e l'@eq:logi-above-diagonal dà $f(x) < x$ per $x \in (0, 1]$. L'orbita di $x$ decresce ed è limitata inferiormente da $0$, quindi converge, e il suo limite è un punto fisso. L'unico punto fisso in $[0, 1]$ è $0$.

2. Sia $1 < \mu \le 2$, quindi $0 < p \le \frac12$, e $f$ cresce su $[0, p]$ e su $[p, \frac12]$. Se $0 < x < p$, allora $x < f(x) < f(p) = p$, quindi l'orbita cresce dentro $(0, p)$, e il suo limite è un punto fisso in $(0, p]$, cioè $p$. Se $p \le x \le \frac12$, allora $p = f(p) \le f(x) \le x$, quindi l'orbita decresce verso un punto fisso in $[p, \frac12]$, di nuovo $p$. Se $\frac12 < x < 1$, allora $f(x) = f(1 - x)$ appartiene a $(0, \mu/4] \subseteq (0, \frac12]$, e l'orbita prosegue come nei primi due casi.

   Sia $2 < \mu \le 3$, quindi $\frac12 < p \le \frac23$. Considera l'intervallo $I = [\frac12, \mu/4]$, su cui $f$ decresce. La sua immagine è $[f(\mu/4), \mu/4]$, e
   $$ f\left( \frac{\mu}{4} \right) = \frac{\mu^2 (4 - \mu)}{16} \ge \frac12 , $$
   poiché $\varphi(\mu) = \mu^2 (4 - \mu)$ ha $\varphi(2) = 8$, $\varphi(3) = 9$ e un solo punto critico in $[2, 3]$, un massimo in $\frac83$. Quindi $f(I) \subseteq I$, e $g = f^2$ è un'applicazione non decrescente di $I$ in se stesso. Per il @lem:logi-monotone, $g^n(x)$ converge a un punto fisso di $g$ in $I$ per ogni $x \in I$. I punti fissi di $f^2$ sono $0$, $p$ e i punti del $2$-ciclo dell'@ex:orb-logistic-two-cycle, che esiste solo per $\mu > 3$; a $\mu = 3$ il suo fattore quadratico è $9x^2 - 12x + 4 = (3x - 2)^2$, con radice $p = \frac23$. Quindi $g^n(x) \to p$ per $x \in I$, e allora anche $f^{2n+1}(x) = g^n(f(x)) \to p$.

   Resta da dimostrare che ogni orbita che parte da $(0, 1)$ entra in $I$. Se $\frac{\mu}{4} < x < 1$, allora $0 < f(x) < f(\mu/4) \le \frac{\mu}{4}$, poiché $f$ decresce su $[\frac12, 1]$, quindi $f(x)$ sta in $(0, \frac12)$ oppure in $I$. Se $0 < x < \frac12$, l'orbita cresce finché resta in $(0, \frac12)$, per l'@eq:logi-above-diagonal. Non può restarci per sempre, perché il suo limite sarebbe un punto fisso in $(0, \frac12]$. Il primo punto $f(y)$ dell'orbita con $f(y) \ge \frac12$ soddisfa $f(y) \le f(\frac12) = \mu/4$, quindi appartiene a $I$.
:::

La @fig:logi-cobwebs mostra le ragnatele per quattro valori di $\mu$. A $\mu = 2.5$ l'orbita converge a spirale verso $p_\mu = 0.6$, come dice il teorema. A $\mu = 3.2$ e $3.5$ il punto fisso respinge, e l'orbita si assesta su un ciclo di periodo $2$ o $4$. A $\mu = 3.9$ non si assesta su niente.

::: figure fig:logi-cobwebs {fig=n10-logi-cobwebs panels=4 width=1.0}
Ragnatele di $f_\mu$ da $x_0 = 0.2$, con la diagonale (tratteggiata). I primi $30$ passi sono sottili e grigi, e il ciclo su cui si assesta l'orbita è in colore. (a) $\mu = 2.5$: il punto fisso $0.6$. (b) $\mu = 3.2$: un ciclo di periodo $2$. (c) $\mu = 3.5$: un ciclo di periodo $4$. (d) $\mu = 3.9$: non appare nessun ciclo, e sono disegnati i primi $40$ passi.
:::

A $\mu = 3$ il moltiplicatore di $p_\mu$ è $-1$, e il @thm:orb-attracting non dice niente, ma il teorema qui sopra dà comunque la convergenza. È lenta: la distanza da $p_\mu$ decresce circa come $1/\sqrt{n}$, come nel punto fisso neutro dell'@ex:orb-neutral.

::: check chk:logi-family
1. Per quali passi $h$ lo schema di Eulero dell'equazione logistica dà un'applicazione logistica con un punto fisso attrattivo nella capacità?
2. Calcola $p_\mu$ e il suo moltiplicatore per $\mu = 2.5$ e per $\mu = 4$.
3. Perché la dimostrazione del @thm:logi-global per $2 < \mu \le 3$ funziona con $f^2$ su $I$, e non con $f$?
:::
