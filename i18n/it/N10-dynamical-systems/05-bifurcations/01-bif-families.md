---
title: Famiglie di applicazioni e flussi
source: content/N10-dynamical-systems/05-bifurcations/01-bif-families.md
source_hash: "c61a184e"
translator: agent
reviewed_by: ""
---

Un modello ha dei parametri: un tasso di crescita, l'ampiezza di una forza esterna, una costante di accoppiamento. L'oggetto di studio è quindi una famiglia di applicazioni $x \mapsto f(x, \mu)$, oppure di campi vettoriali $x' = f(x, \mu)$, dove $f$ è definita su un aperto di $\mathbb{R}^n \times \mathbb{R}$ ed è di classe $C^k$ nelle due variabili insieme. Scriviamo anche $f_\mu = f(\cdot, \mu)$. Questa sezione mostra che le biforcazioni possono avvenire solo dove un punto fisso non è iperbolico. Richiama poi le biforcazioni di N4 e aggiunge la biforcazione transcritica.

## I punti fissi iperbolici non biforcano

In N4 un valore di biforcazione di un'equazione sulla retta è un parametro in cui cambia il numero o il tipo degli equilibri (@def:foe-bifurcation). Usiamo la parola nello stesso senso per applicazioni e flussi in $\mathbb{R}^n$, vicino a un punto $p_0$. Allora $\mu_0$ è un valore di biforcazione in $p_0$ se, per $\mu$ arbitrariamente vicino a $\mu_0$, il ritratto di $f_\mu$ vicino a $p_0$ differisce da quello di $f_{\mu_0}$. La @sec:bif-normal-forms dà un senso preciso a «stesso ritratto».

::: proposition prop:bif-hyperbolic (I punti fissi iperbolici persistono in una famiglia)
Sia $f(x, \mu)$ di classe $C^1$ in un intorno di $(p_0, \mu_0)$ e sia $p_0$ un punto fisso iperbolico di $f_{\mu_0}$. Esistono intorni $V$ di $p_0$ e $I$ di $\mu_0$ e una curva $p \colon I \to V$ di classe $C^1$ con $p(\mu_0) = p_0$ tale che, per $\mu \in I$:

1. $p(\mu)$ è l'unico punto fisso di $f_\mu$ in $V$;
2. $p(\mu)$ è iperbolico e $D_x f_\mu(p(\mu))$ ha tanti autovalori dentro la circonferenza unitaria quanti ne ha $D_x f_{\mu_0}(p_0)$;
3. $f_\mu$ vicino a $p(\mu)$ è topologicamente coniugato a $f_{\mu_0}$ vicino a $p_0$.
:::

::: proof
Sia $B$ una palla chiusa centrata in $p_0$ come nel @thm:sst-persistence. La derivata $D_x f$ è uniformemente continua sul compatto $B \times [\mu_0 - 1, \mu_0 + 1]$, quindi $d_1(f_{\mu_0}, f_\mu) \to 0$ su $B$ per $\mu \to \mu_0$. Perciò per $\mu$ vicino a $\mu_0$ il @thm:sst-persistence dà 1 e 2. La curva è di classe $C^1$ per il teorema della funzione implicita, come nell'@eq:sst-branch.

Per 3, sia $A = D_x f_{\mu_0}(p_0)$ e $A_\mu = D_x f_\mu(p(\mu))$. Per il @thm:hgr-hartman-grobman, $f_\mu$ vicino a $p(\mu)$ è coniugato ad $A_\mu$ vicino a $0$, e $f_{\mu_0}$ vicino a $p_0$ ad $A$ vicino a $0$. Resta da coniugare $A_\mu$ ad $A$ vicino a $0$. Sia $F(x) = (A_\mu - A)x$ e tronchiamola come nella @prop:hgr-cutoff. La funzione troncata $\tilde F$ è limitata, coincide con $F$ vicino a $0$ e la sua costante di Lipschitz è al più un multiplo fisso di $\lVert A_\mu - A \rVert$, che tende a $0$. Per il @lem:hgr-unique, con $0$ e $\tilde F$ come due perturbazioni, esiste un omeomorfismo $h$ tale che $h \circ A = (A + \tilde F) \circ h$. Le due applicazioni hanno $0$ come unico punto fisso, quindi $h(0) = 0$. Vicino a $0$ l'applicazione $A + \tilde F$ è $A_\mu$. La composizione delle tre coniugazioni dà 3.
:::

Quindi una biforcazione in $p_0$ richiede un punto fisso che non sia iperbolico: qualche moltiplicatore sta sulla circonferenza unitaria. Per un equilibrio di un flusso serve un autovalore sull'asse immaginario. L'applicazione al tempo uno del flusso ha come moltiplicatori gli $e^\lambda$ degli autovalori $\lambda$ (@prop:hgr-time-one), quindi le due condizioni coincidono: $\lambda = 0$ dà il moltiplicatore $1$, e $\lambda = \pm i\omega$ dà $e^{\pm i\omega}$. In una famiglia con un parametro, in genere un moltiplicatore reale o una coppia complessa raggiunge la circonferenza, uno alla volta. Questo dà i casi di questo capitolo.

- Un moltiplicatore $1$, oppure un autovalore $0$ di un flusso: la piega (@sec:bif-saddle-node) e, quando la famiglia ha un punto fisso per ogni $\mu$, la biforcazione transcritica qui sotto.
- Un moltiplicatore $-1$: il flip (@sec:bif-flip). Negli equilibri dei flussi non ha un analogo, poiché $e^\lambda \ne -1$ per $\lambda$ reale.
- Una coppia complessa sulla circonferenza unitaria: la biforcazione di Neimark-Sacker (@sec:bif-neimark-sacker). Per i flussi, una coppia sull'asse immaginario dà la biforcazione di Hopf (@sec:bif-hopf).

## Le biforcazioni di N4

N4 trova due biforcazioni sulla retta. Nella biforcazione sella-nodo di $y' = r + y^2$ (@eq:foe-saddle-node) due equilibri si incontrano e scompaiono, e la @prop:foe-saddle-node dà il criterio $f = f_y = 0$, $f_{yy} \ne 0$, $f_r \ne 0$. Nella biforcazione a forcone di $y' = ry - y^3$ (@eq:foe-pitchfork) una simmetria conserva l'equilibrio $0$ per ogni $r$, e da $0$ si diramano due nuovi equilibri. I riquadri (a) e (c) della @fig:bif-opening le disegnano nella notazione di questo capitolo. La @sec:bif-saddle-node dimostra il criterio sella-nodo per le applicazioni, e l'@exr:bif-pitchfork-theorem dà il criterio per la biforcazione a forcone.

## La biforcazione transcritica

Molte famiglie hanno un punto fisso che non si muove col parametro. In un modello di popolazione lo stato $0$, estinzione, è un equilibrio per ogni tasso di crescita. Allora il criterio della piega non vale, poiché $f_\mu = 0$ lungo $x = 0$. L'esempio più semplice è
$$ x' = \mu x - x^2 . $$ {#eq:bif-transcritical}
I suoi equilibri sono $0$ e $\mu$, con autovalori $f_x(0, \mu) = \mu$ e $f_x(\mu, \mu) = \mu - 2\mu = -\mu$. Per $\mu < 0$ l'equilibrio $0$ attira e $\mu$ respinge. Per $\mu > 0$ accade il contrario. I due rami si incrociano in $\mu = 0$ e si scambiano la stabilità (@fig:bif-transcritical).

::: figure fig:bif-transcritical {fig=n10-bif-transcritical width=0.62}
La biforcazione transcritica di $x' = \mu x - x^2$ nel piano $(\mu, x)$. Gli equilibri stanno sulle rette $x = 0$ e $x = \mu$; le parti attrattive sono continue (in colore) e quelle repulsive tratteggiate. Le frecce verticali mostrano la direzione del flusso sulla retta delle fasi per ogni $\mu$. In $\mu = 0$ i due rami si incrociano e si scambiano la stabilità.
:::

::: definition def:bif-transcritical (Biforcazione transcritica)
Sia $f(x, \mu)$ una famiglia di classe $C^2$ su $\mathbb{R}$ con $f(0, \mu) = 0$ per ogni $\mu$ vicino a $0$. La famiglia di flussi $x' = f(x, \mu)$ ha una **biforcazione transcritica** in $(0, 0)$ se
$$ f_x(0, 0) = 0 , \qquad f_{x\mu}(0, 0) \ne 0 , \qquad f_{xx}(0, 0) \ne 0 . $$ {#eq:bif-transcritical-test}
La famiglia di applicazioni $x \mapsto f(x, \mu)$ ha una biforcazione transcritica in $(0, 0)$ se valgono le stesse condizioni con $f_x(0, 0) = 1$ al posto di $f_x(0, 0) = 0$.
:::

::: proposition prop:bif-transcritical (Scambio di stabilità)
La famiglia di flussi $x' = f(x, \mu)$ abbia una biforcazione transcritica in $(0, 0)$. Vicino a $(0, 0)$ gli equilibri sono i punti $x = 0$ e i punti di una curva $x = q(\mu)$ di classe $C^1$ con
$$ q(0) = 0 , \qquad q'(0) = -\frac{2 f_{x\mu}(0, 0)}{f_{xx}(0, 0)} . $$
I loro autovalori sono
$$ f_x(0, \mu) = f_{x\mu}(0, 0) \, \mu + o(\mu) , \qquad f_x(q(\mu), \mu) = -f_{x\mu}(0, 0) \, \mu + o(\mu) , $$
quindi per $\mu \ne 0$ piccolo uno dei due attira e l'altro respinge, e si scambiano i ruoli quando $\mu$ attraversa $0$. Per una famiglia di applicazioni vale lo stesso, con moltiplicatori $1 + f_{x\mu}(0, 0)\mu + o(\mu)$ e $1 - f_{x\mu}(0, 0)\mu + o(\mu)$.
:::

::: proof
Scrivi $f(x, \mu) = x \, g(x, \mu)$ con
$$ g(x, \mu) = \int_0^1 f_x(sx, \mu) \, ds , $$
e questo è vero poiché $f(0, \mu) = 0$. La funzione $g$ è di classe $C^1$, con $g(0, \mu) = f_x(0, \mu)$, $g_x(0, 0) = \frac12 f_{xx}(0, 0)$ e $g_\mu(0, 0) = f_{x\mu}(0, 0)$. Gli zeri di $f$ sono $x = 0$ e gli zeri di $g$. Poiché $g(0, 0) = 0$ e $g_x(0, 0) \ne 0$, per il @thm:bder-implicit-function gli zeri di $g$ vicino a $(0, 0)$ formano una curva $x = q(\mu)$ di classe $C^1$, con $q'(0) = -g_\mu(0, 0)/g_x(0, 0)$, che è il valore enunciato. Per $x = 0$ l'autovalore è $g(0, \mu) = f_{x\mu}(0, 0)\mu + o(\mu)$. Per $x = q(\mu)$ vale $g = 0$, quindi
$$ f_x = g + x g_x = q(\mu) \, g_x(q(\mu), \mu) = -\frac{2 f_{x\mu}(0, 0) \, \mu}{f_{xx}(0, 0)} \cdot \frac{f_{xx}(0, 0)}{2} + o(\mu) = -f_{x\mu}(0, 0) \, \mu + o(\mu) . $$
Per un'applicazione, applica il risultato a $f(x, \mu) - x$, i cui equilibri sono i punti fissi di $f_\mu$ e la cui derivata è $f_x - 1$. Un punto fisso attira quando il moltiplicatore sta in $(-1, 1)$ e respinge quando supera $1$ (@thm:orb-attracting, @prop:orb-repelling).
:::

::: example ex:bif-logistic-transcritical (L'applicazione logistica in $\mu = 1$)
Per $f(x, \mu) = \mu x(1 - x)$ vale $f(0, \mu) = 0$, $f_x(0, 1) = 1$, $f_{x\mu}(0, 1) = 1$ e $f_{xx} = -2\mu = -2$. Quindi la famiglia logistica ha una biforcazione transcritica in $\mu = 1$, con il parametro $\mu - 1$ al posto di $\mu$. Il secondo ramo è $q(\mu) = 1 - 1/\mu$, con $q'(1) = 1 = -2 \cdot 1/(-2)$. Qui i moltiplicatori sono esattamente $\mu = 1 + (\mu - 1)$ in $0$ e $2 - \mu = 1 - (\mu - 1)$ in $q(\mu)$. Per $\mu < 1$ il punto fisso $0$ attira, e il secondo punto fisso è negativo e respinge; per $\mu$ un po' maggiore di $1$ i ruoli si scambiano.
:::

::: check chk:bif-families
1. Perché il punto fisso $0$ di $x \mapsto \frac12 x + \mu x^2$ non può biforcare in $\mu = 0$?
2. Trova i moltiplicatori dei punti fissi dell'applicazione al tempo uno dell'@eq:bif-transcritical per $\mu = 0.1$.
3. L'applicazione $x \mapsto \mu \sin x$ ha una biforcazione transcritica in $(0, 1)$? Quale condizione della @def:bif-transcritical non è soddisfatta?
:::
