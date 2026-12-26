---
title: L'insieme di Mandelbrot
source: content/N10-dynamical-systems/13-julia-sets/05-jul-mandelbrot.md
source_hash: "8f19ef55"
translator: agent
reviewed_by: ""
---

L'@rem:jul-one-cycle dice che l'orbita di $0$ governa $f_c$. I parametri si distinguono secondo il destino di quella singola orbita.

::: definition def:jul-mandelbrot (Insieme di Mandelbrot)
L'**insieme di Mandelbrot** è l'insieme $M$ dei parametri $c$ per cui l'orbita $0, c, c^2 + c, \ldots$ di $0$ con $f_c$ è limitata, cioè $M = \{ c : 0 \in K_c \}$.
:::

$M$ sta nel piano dei parametri, mentre ogni $K_c$ sta nel piano della variabile $z$. Il criterio di fuga della @sec:jul-quadratic vale anche qui, con un raggio che non dipende da $c$.

::: theorem thm:jul-mandelbrot-disc (M è contenuto in un disco)
1. Se $|c| > 2$, allora $c \notin M$.
2. $c \in M$ se e solo se $|f_c^n(0)| \le 2$ per ogni $n \ge 1$.
3. $M$ è compatto.
:::

::: proof
1. Sia $|c| > 2$, quindi il raggio di fuga è $R = |c|$. Allora $|f_c^2(0)| = |c^2 + c| \ge |c|(|c| - 1) > |c| = R$, e per il @thm:jul-escape l'orbita di $0$ è illimitata.
2. Se $|c| \le 2$, allora $R = 2$, ed è la parte 2 del @thm:jul-escape per $z = 0$. Se $|c| > 2$, allora $c \notin M$ per la parte 1, e $|f_c(0)| = |c| > 2$, quindi le due affermazioni sono false.
3. Per ogni $n$ l'applicazione $c \mapsto f_c^n(0)$ è un polinomio in $c$, quindi $\{ c : |f_c^n(0)| \le 2 \}$ è chiuso. Per la parte 2, $M$ è l'intersezione di questi insiemi, che è chiuso e contenuto in $D_2$, quindi è compatto.
:::

Possiamo leggere la definizione anche in un altro modo. Poiché $f(0) = c$ e $K_c$ è completamente invariante (@thm:jul-invariant), $0 \in K_c$ se e solo se $c \in K_c$. Quindi $M$ è l'insieme dei $c$ che appartengono al loro insieme di Julia pieno. Per $c = 1$ l'orbita di $c$ è $1, 2, 5, 26, \ldots$, che fugge, mentre per $c = -2$ è $-2, 2, 2, \ldots$, che resta limitata. Quindi $1 \notin M$ e $-2 \in M$. L'algoritmo del tempo di fuga con $z = 0$, raggio $2$ e variabile $c$ disegna $M$. La @fig:jul-mandelbrot mostra il risultato. La parte principale ha la forma di un cuore con una cuspide in $1/4$, e a sinistra le è attaccato un disco.

::: figure fig:jul-mandelbrot {fig=n10-jul-mandelbrot panels=1 width=1.0}
L'insieme di Mandelbrot, l'interno di $|f_c^{60}(0)| = 2$. Le curve in colore delimitano la cardioide principale e il disco $|c + 1| < 1/4$. Sono segnati la cuspide $1/4$, il punto $-3/4$ dove i due si toccano, l'estremo $-2$, l'aeroplano $-1.7549$ e il coniglio $-0.1226 + 0.7449 i$.
:::

::: definition def:jul-main-cardioid (Cardioide principale)
La **cardioide principale** è l'insieme dei $c = \lambda/2 - \lambda^2/4$ con $|\lambda| < 1$.
:::

::: proposition prop:jul-cardioid (Punti fissi attrattivi)
$f_c$ ha un punto fisso attrattivo se e solo se $c$ appartiene alla cardioide principale. Il suo bordo è la curva $c = e^{it}/2 - e^{2it}/4$, che ha una cuspide in $c = 1/4$ e passa per $-3/4$ in $t = \pi$.
:::

::: proof
Un punto fisso $z$ ha moltiplicatore $\lambda = 2z$. Poiché $z^2 - z + c = 0$, vale $c = z - z^2 = \lambda/2 - \lambda^2/4$. Viceversa, per ogni $\lambda$ il punto $z = \lambda/2$ è un punto fisso di $f_c$ con $c = \lambda/2 - \lambda^2/4$, e il suo moltiplicatore è $\lambda$. Quindi $f_c$ ha un punto fisso di moltiplicatore $\lambda$ se e solo se $c = \lambda/2 - \lambda^2/4$, e questo dimostra la prima affermazione. In $t = 0$ la curva passa per $1/4$ con derivata nulla, e in $t = \pi$ dà $-1/2 - 1/4$.
:::

Per $c$ nella cardioide, l'@rem:jul-one-cycle dice che l'orbita di $0$ tende al punto fisso attrattivo. Quindi la cardioide principale è contenuta in $M$. Qui serve il teorema di Fatou, che dimostreremo solo nell'ultima sezione del capitolo.

Per il periodo $2$ togli i punti fissi:
$$ f^2(z) - z = (z^2 - z + c)(z^2 + z + c + 1) . $$
Le radici $z_1, z_2$ del secondo fattore formano il ciclo di periodo $2$, e $z_1 z_2 = c + 1$. Per l'@eq:jul-multiplier il suo moltiplicatore è $4z_1 z_2 = 4(c + 1)$. Quindi il ciclo attira se e solo se $|c + 1| < 1/4$: è un disco di raggio $1/4$ che tocca la cardioide in $-3/4$. Quando $c$ attraversa $-3/4$ da destra lungo l'asse reale, il punto fisso cede la stabilità al ciclo di periodo $2$. È il primo raddoppio del periodo della @sec:logi-period-doubling, visto nel piano complesso.

Il disco è uno dei molti bulbi attaccati alla cardioide. Nel punto del bordo dove il punto fisso ha moltiplicatore $e^{2\pi i p/q}$, con $p/q$ ridotta ai minimi termini, è attaccato un bulbo in cui $f_c$ ha un ciclo attrattivo di periodo $q$ [@douady1984]. Il disco di periodo $2$ è il bulbo $\frac12$, attaccato in $-3/4$, dove il moltiplicatore è $-1$. Ogni bulbo ha un centro, dove $0$ appartiene al ciclo. Il pacchetto Go trova i centri con il metodo di Newton su $f_c^q(0) = 0$, e per ognuno calcola l'argomento del moltiplicatore $2\alpha$ del punto fisso repulsivo $\alpha$:

| bulbo $p/q$ | centro $c$ | $\lvert 2\alpha \rvert$ | argomento di $2\alpha$ in giri |
|---|---|---|---|
| $1/3$ | $-0.1226 + 0.7449 i$ | $1.107251$ | $0.333176$ |
| $1/4$ | $0.2823 + 0.5301 i$ | $1.061428$ | $0.249816$ |
| $1/5$ | $0.3795 + 0.3349 i$ | $1.039786$ | $0.199829$ |
| $2/5$ | $-0.5043 + 0.5628 i$ | $1.040016$ | $0.400016$ |

L'argomento resta vicino a $p/q$. Nell'insieme di Julia del centro, $q$ parti di $K_c$ si incontrano in $\alpha$, e $f$ le ruota di $p/q$ di giro, come le tre parti del coniglio nella @fig:jul-rabbit.

## L'asse reale

::: proposition prop:jul-real-line (Punti reali di M)
$M \cap \mathbb{R} = [-2, \tfrac14]$.
:::

::: proof
Sia $c > 1/4$ e $x_n = f^n(0)$. Allora $x_{n+1} - x_n = (x_n - \frac12)^2 + c - \frac14 \ge c - \frac14$, quindi $x_n \ge n(c - \frac14) \to \infty$. Se $c < -2$, allora $c \notin M$ per il @thm:jul-mandelbrot-disc. Infine sia $-2 \le c \le 1/4$, e sia $\beta = \frac12 + \sqrt{\frac14 - c}$, un punto fisso reale. Per $|x| \le \beta$ vale $f(x) \le \beta^2 + c = \beta$ e $f(x) \ge c$. Se $c \ge -1/2$, allora $c \ge -\beta$, poiché $\beta \ge 1/2$. Se $c < -1/2$, allora $\beta \ge -c$ significa $\frac14 - c \ge (c + \frac12)^2$, cioè $c(c + 2) \le 0$, vero per $-2 \le c < 0$. Quindi $f$ manda $[-\beta, \beta]$ in se stesso, e l'orbita di $0$ resta in questo intervallo.
:::

Sull'asse reale la famiglia quadratica è la famiglia logistica in altre coordinate. L'applicazione $z = \mu(\frac12 - x)$ coniuga $f_\mu(x) = \mu x(1 - x)$ a $f_c$ con
$$ c = \frac{\mu}{2} - \frac{\mu^2}{4} , $$ {#eq:jul-logistic-parameter}
con lo stesso calcolo di prima (@eq:jul-logistic-chebyshev). I parametri $\mu = 1, 3, 1 + \sqrt6, 1 + \sqrt8, 4$ della famiglia logistica vanno a $c = 1/4, -3/4, -5/4, -7/4, -2$, e l'estremo $\mu_\infty$ della cascata (@eq:logi-mu-infinity) va a $c = -1.401155$. La @fig:jul-real mostra gli attrattori di $f_c$ sull'asse reale sotto la parte di $M$ vicina. La finestra di periodo $3$ si apre in $c = -7/4$, e l'aeroplano $-1.7549$ è il suo centro. Il pacchetto Go trova i centri $c_k$ della cascata, dove $0$ ha periodo $2^k$, con il metodo di Newton, partendo da $c_0 = 0$ e $c_1 = -1$:

| periodo | centro $c_k$ | $(c_{k-1} - c_{k-2})/(c_k - c_{k-1})$ |
|---|---|---|
| $4$ | $-1.3107026413$ | $3.218511$ |
| $8$ | $-1.3815474844$ | $4.385678$ |
| $16$ | $-1.3969453597$ | $4.600949$ |
| $32$ | $-1.4002530812$ | $4.655130$ |
| $64$ | $-1.4009619629$ | $4.666112$ |
| $128$ | $-1.4011138049$ | $4.668549$ |

I centri sono le immagini (@eq:jul-logistic-parameter) dei parametri superstabili $s_k$ della @sec:logi-feigenbaum. Il cambio di parametro non è affine, quindi i primi rapporti sono diversi da quelli degli $s_k$. La sua derivata in $\mu_\infty$ non è $0$, quindi le due successioni di rapporti tendono alla costante di Feigenbaum del @thm:logi-feigenbaum.

::: figure fig:jul-real {fig=n10-jul-real panels=1 width=1.0}
In alto: la parte di $M$ con $|\operatorname{Im} c| \le 0.3$. In basso, sullo stesso asse: per $c \in [-2, 1/4]$, gli ultimi $1000$ punti dell'orbita di $0$ dopo $2000$ passi. Tratteggiati: i punti fissi $(1 \mp \sqrt{1 - 4c})/2$. Linee sottili: $c = -3/4$, $-5/4$, $-1.4012$ e $-7/4$.
:::

::: pitfall pit:jul-slow
Il criterio di fuga per $M$ vale in un verso solo: un punto che non è fuggito dopo $n_{\max}$ passi potrebbe fuggire più tardi. Vicino alla cuspide e vicino a $-3/4$ la fuga è lenta. Il pacchetto Go e un controllo con $60$ cifre confermano che $c = 1/4 + \varepsilon$ fugge dopo $30$, $312$ e $3140$ passi per $\varepsilon = 10^{-2}, 10^{-4}, 10^{-6}$, e che $c = -3/4 + \varepsilon i$ fugge dopo $33$, $315$ e $3143$ passi per $\varepsilon = 10^{-1}, 10^{-2}, 10^{-3}$. I numeri di passi crescono come $\pi/\sqrt\varepsilon$ e $\pi/\varepsilon$ [@klebanoff2001]. Un'immagine con $n_{\max} = 100$ conta tutti questi punti in $M$.
:::

L'effetto si vede nelle stime dell'area di $M$. La funzione `Area` conta le celle di lato $h$ i cui centri superano il test, e conta senza calcoli le celle della cardioide principale e del disco di periodo $2$. Con $h = 0.0025$ ottiene $1.5467$, $1.5103$ e $1.5068$ per $n_{\max} = 100, 10^3, 10^4$. Le celle diverse da una cella vicina coprono $0.065$, quindi l'errore della griglia è maggiore dell'ultima variazione. L'area esatta di $M$ non è nota, e non si conosce una formula semplice.

::: check chk:jul-mandelbrot
1. Dimostra che $c = -2$ e $c = i$ appartengono a $M$, calcolando l'orbita di $0$.
2. Trova $\lambda$ tale che $c = \lambda/2 - \lambda^2/4$ per $c = 0$ e per $c = -3/4$.
3. $c = 1/2$ appartiene a $M$? Quanti passi servono all'orbita di $0$ per uscire da $D_2$?
:::
