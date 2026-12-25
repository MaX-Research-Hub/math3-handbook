---
title: Dipendenza continua
source: content/N4-ordinary-differential-equations/04-dependence/02-dep-continuous.md
source_hash: "cab49140"
translator: agent
reviewed_by: ""
---

N3 ha dimostrato che la soluzione di un problema di Cauchy cambia di poco quando cambiano di poco il valore iniziale e il secondo membro (@thm:cmap-dependence). La dimostrazione richiedeva una condizione di Lipschitz su un'intera striscia. I sistemi del Capitolo 3 soddisfano una condizione di Lipschitz solo sugli insiemi compatti, e le loro soluzioni possono smettere di esistere in un tempo finito. Questa sezione dimostra la stima con la maggiorazione più precisa del @cor:dep-gronwall-affine, e poi dimostra che il flusso del Capitolo 3 è continuo su un insieme aperto.

## Due equazioni e due condizioni iniziali

Sia $U \subseteq \mathbb{R} \times \mathbb{R}^n$ aperto, e siano $\mathbf{f}$ e $\mathbf{g}$ continue su $U$. Confrontiamo una soluzione di $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ con una soluzione di $\mathbf{y}' = \mathbf{g}(t, \mathbf{y})$. La seconda equazione è un modello di un errore nella prima. Un metodo numerico, per esempio, risolve un'equazione leggermente diversa, come mostra la @sec:dep-one-step.

::: theorem thm:dep-continuous (Dipendenza continua dai dati)
Sia $J$ un intervallo con $t_0 \in J$ e siano $\mathbf{x}, \mathbf{y} \colon J \to \mathbb{R}^n$ soluzioni di $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ e $\mathbf{y}' = \mathbf{g}(t, \mathbf{y})$. Sia $D \subseteq U$ un insieme che contiene i grafici di $\mathbf{x}$ e $\mathbf{y}$ e siano $L > 0$ e $\varepsilon \ge 0$ numeri tali che
$$ \lVert \mathbf{f}(t, \mathbf{u}) - \mathbf{f}(t, \mathbf{v}) \rVert \le L \lVert \mathbf{u} - \mathbf{v} \rVert \quad \text{e} \quad \lVert \mathbf{f}(t, \mathbf{v}) - \mathbf{g}(t, \mathbf{v}) \rVert \le \varepsilon $$
per ogni $(t, \mathbf{u}), (t, \mathbf{v}) \in D$. Allora per ogni $t \in J$
$$ \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \le \lVert \mathbf{x}(t_0) - \mathbf{y}(t_0) \rVert \, e^{L|t - t_0|} + \frac{\varepsilon}{L} \big( e^{L|t - t_0|} - 1 \big) . $$ {#eq:dep-continuous}
:::

::: proof
Supponiamo dapprima $t \ge t_0$, e poniamo $u(s) = \lVert \mathbf{x}(s) - \mathbf{y}(s) \rVert$. L'equazione integrale @eq:exu-integral per entrambe le soluzioni dà
$$ \mathbf{x}(s) - \mathbf{y}(s) = \mathbf{x}(t_0) - \mathbf{y}(t_0) + \int_{t_0}^{s} \big( \mathbf{f}(r, \mathbf{x}(r)) - \mathbf{f}(r, \mathbf{y}(r)) \big) \, dr + \int_{t_0}^{s} \big( \mathbf{f}(r, \mathbf{y}(r)) - \mathbf{g}(r, \mathbf{y}(r)) \big) \, dr . $$
I punti $(r, \mathbf{x}(r))$ e $(r, \mathbf{y}(r))$ appartengono a $D$. Quindi il primo integrando ha norma al massimo $L u(r)$ e il secondo al massimo $\varepsilon$, e
$$ u(s) \le u(t_0) + \int_{t_0}^{s} \big( L u(r) + \varepsilon \big) \, dr \qquad (t_0 \le s \le t) . $$
Il @cor:dep-gronwall-affine su $[t_0, t]$ dà l'@eq:dep-continuous per $s = t$.

Per $t < t_0$ invertiamo il tempo. Le applicazioni $\tilde{\mathbf{x}}(s) = \mathbf{x}(-s)$ e $\tilde{\mathbf{y}}(s) = \mathbf{y}(-s)$ risolvono $\tilde{\mathbf{x}}' = -\mathbf{f}(-s, \tilde{\mathbf{x}})$ e $\tilde{\mathbf{y}}' = -\mathbf{g}(-s, \tilde{\mathbf{y}})$ su $-J$. I nuovi secondi membri soddisfano le stesse due disuguaglianze con lo stesso $L$ e $\varepsilon$ sull'insieme riflesso. La prima parte, al tempo $-t > -t_0$, dà la maggiorazione con $e^{L(t_0 - t)}$.
:::

::: lean thm:dep-continuous
:::

Due casi particolari meritano un nome. Con $\mathbf{g} = \mathbf{f}$ si può prendere $\varepsilon = 0$, e due soluzioni della stessa equazione soddisfano
$$ \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \le \lVert \mathbf{x}(t_0) - \mathbf{y}(t_0) \rVert \, e^{L|t - t_0|} . $$ {#eq:dep-two-starts}
Con $\mathbf{x}(t_0) = \mathbf{y}(t_0)$ resta solo il secondo termine: un errore $\varepsilon$ nel campo produce un errore al massimo $\varepsilon (e^{L|t - t_0|} - 1)/L$ nella soluzione. Per $L|t - t_0|$ piccolo questo è circa $\varepsilon |t - t_0|$, l'errore di una deriva costante. N3 aveva la maggiorazione $\big( \lVert \mathbf{x}(t_0) - \mathbf{y}(t_0) \rVert + \varepsilon (t - t_0) \big) e^{L(t - t_0)}$. Poiché $e^{Lx} - 1 = \int_0^x L e^{Ls} \, ds \le L x e^{Lx}$, la maggiorazione @eq:dep-continuous non è mai maggiore.

La costante $L$ deve valere solo sull'insieme $D$ in cui si muovono le due soluzioni, e $D$ non deve per forza essere convesso. Ma il teorema richiede in anticipo i grafici di entrambe le soluzioni, e spesso ne conosciamo solo uno. Il lemma della parte successiva colma questa lacuna.

La @fig:dep-tube mostra il teorema in azione per l'equazione $y' = \sin y + \cos t$, con $L = 1$. Cinque soluzioni partono da un intervallo di lunghezza $0.2$, e l'@eq:dep-two-starts le mantiene in un tubo attorno a quella centrale la cui larghezza cresce come $0.2 e^t$. L'ampiezza effettiva cresce dapprima un poco e poi si riduce. La maggiorazione tiene conto solo del tasso di crescita massimo.

::: figure fig:dep-tube {fig=n4-dep-tube width=0.55}
Cinque soluzioni di $y' = \sin y + \cos t$ con $y(0) = 0.4, 0.45, \dots, 0.6$ su $[0, 2]$, e il tubo $|y - y_{\text{mid}}(t)| \le 0.1 e^t$ dell'@eq:dep-two-starts con $L = 1$. L'ampiezza dei cinque valori cresce da $0.2$ a circa $0.27$ verso $t = 0.6$ e poi scende a circa $0.10$ per $t = 2$, mentre la larghezza del tubo cresce fino a $0.2 e^2 \approx 1.48$.
:::

Il tubo qui è molto più largo del necessario. La maggiorazione usa il tasso di crescita massimo in ogni punto, ma le soluzioni passano la maggior parte del tempo dove $\partial f / \partial y = \cos y < 0$, e lì si avvicinano. L'equazione variazionale della @sec:dep-variational misura il tasso effettivo.

## Le soluzioni che partono da punti vicini restano vicine

Una soluzione per $\boldsymbol{\xi}$ esiste su un qualche intervallo compatto $[t_0, t_1]$. La domanda è se le soluzioni per punti vicini esistano sullo stesso intervallo. Su un intervallo più lungo non è detto che esistano. Per $x' = x^2$ la soluzione con $x(0) = 1$ esiste su $[0, 1)$, e per ogni $\eta > 1$ la soluzione con $x(0) = \eta$ cessa in $1/\eta < 1$ (@ex:exu-flow-quadratic). Ma su ogni intervallo compatto contenuto nell'intervallo massimale, tutte le soluzioni con condizione iniziale vicina esistono.

::: lemma lem:dep-near (Le soluzioni vicine esistono altrettanto a lungo)
Sia $\mathbf{f}$ continua e localmente lipschitziana in $\mathbf{x}$ su $U$, e sia $\mathbf{x}$ una soluzione di $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ su $[t_0, t_1]$ con $\mathbf{x}(t_0) = \boldsymbol{\xi}$. Allora esistono numeri $\delta > 0$ e $L$ con la seguente proprietà. Per ogni $\boldsymbol{\eta}$ con $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \delta$, la soluzione massimale $\mathbf{y}$ con $\mathbf{y}(t_0) = \boldsymbol{\eta}$ esiste su $[t_0, t_1]$, e
$$ \lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L(t - t_0)} \qquad (t_0 \le t \le t_1) . $$
Lo stesso vale su un intervallo $[t_1, t_0]$ a sinistra di $t_0$, con $e^{L(t_0 - t)}$.
:::

::: proof
Per $r > 0$ sia $K_r$ l'insieme dei punti $(t, \mathbf{z})$ con $t_0 \le t \le t_1$ e $\lVert \mathbf{z} - \mathbf{x}(t) \rVert \le r$. È chiuso e limitato, quindi compatto. Per $r = 0$ è il grafico di $\mathbf{x}$, un sottoinsieme compatto di $U$. Affermiamo che $K_r \subseteq U$ per un qualche $r > 0$. In caso contrario esistono punti $(s_k, \mathbf{z}_k) \notin U$ con $s_k \in [t_0, t_1]$ e $\lVert \mathbf{z}_k - \mathbf{x}(s_k) \rVert \le 1/k$. Una sottosuccessione di $(s_k)$ converge a un punto $s^* \in [t_0, t_1]$, e lungo essa $\mathbf{z}_k \to \mathbf{x}(s^*)$ per la continuità di $\mathbf{x}$. Il complementare di $U$ è chiuso, quindi $(s^*, \mathbf{x}(s^*)) \notin U$. Questo è falso, poiché il grafico di $\mathbf{x}$ è contenuto in $U$.

Fissato un tale $r$, per il @lem:exu-compact-lipschitz esiste un $L > 0$ tale che $\lVert \mathbf{f}(t, \mathbf{u}) - \mathbf{f}(t, \mathbf{v}) \rVert \le L \lVert \mathbf{u} - \mathbf{v} \rVert$ su $K_r$. Poniamo $\delta = r e^{-L(t_1 - t_0)}$, sia $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \delta$, e sia $\mathbf{y}$ la soluzione massimale con $\mathbf{y}(t_0) = \boldsymbol{\eta}$, con estremo destro $\omega_+$ del suo intervallo. Sia $\tau$ l'estremo superiore dei tempi $s < \min(t_1, \omega_+)$ tali che $\lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert < r$ per ogni $t \in [t_0, s]$. Su $[t_0, \tau)$ i grafici di $\mathbf{x}$ e $\mathbf{y}$ sono contenuti in $K_r$, e l'@eq:dep-two-starts con $D = K_r$ dà
$$ \lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L(t - t_0)} < \delta e^{L(t_1 - t_0)} = r . $$ {#eq:dep-near-bound}
Se $\omega_+ \le t_1$, allora $\tau = \omega_+$, perché altrimenti la maggiorazione stretta in $\tau$ e la continuità di $\mathbf{y} - \mathbf{x}$ fornirebbero un $s$ più grande. Allora il grafico di $\mathbf{y}$ su $[t_0, \omega_+)$ resta nel compatto $K_r$, il che è escluso dal @thm:exu-blowup. Quindi $\omega_+ > t_1$. Lo stesso ragionamento dà $\tau = t_1$, e l'@eq:dep-near-bound vale su $[t_0, t_1)$, e in $t_1$ per continuità.

Per un intervallo a sinistra di $t_0$ applichiamo il risultato all'equazione riflessa $\mathbf{x}' = -\mathbf{f}(-t, \mathbf{x})$.
:::

## Il flusso è continuo

Sia ora $\mathbf{f} \colon W \to \mathbb{R}^n$ localmente lipschitziana su un insieme aperto $W \subseteq \mathbb{R}^n$, con flusso $\varphi$ sull'insieme $\Omega$ della @def:exu-flow. Il Capitolo 3 ha lasciato aperte due domande: $\Omega$ è aperto, e $\varphi$ è continuo su di esso? Il lemma risponde a entrambe.

::: proposition prop:dep-flow-continuous (Il flusso è continuo)
L'insieme $\Omega$ è aperto in $\mathbb{R} \times W$, e il flusso $(t, \boldsymbol{\xi}) \mapsto \varphi_t(\boldsymbol{\xi})$ è continuo su $\Omega$.
:::

::: proof
Sia $(t, \boldsymbol{\xi}) \in \Omega$. L'intervallo massimale $J(\boldsymbol{\xi})$ è aperto e contiene $0$ e $t$, quindi contiene un intervallo $[t_-, t_+]$ con $t_- < \min(0, t)$ e $t_+ > \max(0, t)$. Il @lem:dep-near su $[0, t_+]$ e su $[t_-, 0]$ fornisce numeri $\delta > 0$ e $L$ tali che per $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \delta$ l'intervallo $J(\boldsymbol{\eta})$ contiene $[t_-, t_+]$, e
$$ \lVert \varphi_s(\boldsymbol{\eta}) - \varphi_s(\boldsymbol{\xi}) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L|s|} \qquad (t_- \le s \le t_+) . $$
Quindi l'insieme aperto $(t_-, t_+) \times B(\boldsymbol{\xi}, \delta)$ contiene $(t, \boldsymbol{\xi})$ ed è contenuto in $\Omega$. Ciò dimostra che $\Omega$ è aperto. Per $(s, \boldsymbol{\eta})$ in questo insieme,
$$ \lVert \varphi_s(\boldsymbol{\eta}) - \varphi_t(\boldsymbol{\xi}) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L \max(|t_-|, t_+)} + \lVert \varphi_s(\boldsymbol{\xi}) - \varphi_t(\boldsymbol{\xi}) \rVert . $$
Il primo termine è piccolo quando $\boldsymbol{\eta}$ è vicino a $\boldsymbol{\xi}$. Il secondo è piccolo quando $s$ è vicino a $t$, poiché la soluzione $s \mapsto \varphi_s(\boldsymbol{\xi})$ è continua.
:::

In particolare ogni applicazione tempo-$t$ $\varphi_t$ è definita su un insieme aperto $W_t = \{ \boldsymbol{\xi} : t \in J(\boldsymbol{\xi}) \}$ ed è continua su di esso. Per il @thm:exu-flow porta $W_t$ su $W_{-t}$ in modo biunivoco, con inversa $\varphi_{-t}$, che è anch'essa continua. Quindi ogni applicazione tempo-$t$ è un omeomorfismo tra insiemi aperti. Per $x' = x^2$ si ha $W_t = (-\infty, 1/t)$ per $t > 0$, che è aperto, come afferma la proposizione.

La continuità vale su ogni intervallo compatto di tempi, ma le costanti dipendono dall'intervallo. Per $x' = x$ il flusso è $\varphi_t(\xi) = \xi e^t$, e due condizioni iniziali alla distanza $d$ sono alla distanza $d e^t$ al tempo $t$. Il numero $\delta = \varepsilon e^{-T}$ mantiene la distanza sotto $\varepsilon$ fino al tempo $T$, ma nessun $\delta$ funziona per ogni $T$. La continuità è un enunciato su un tempo fissato, e la @sec:dep-sensitive torna sui tempi lunghi.

## Parametri

Sia $P \subseteq \mathbb{R}^m$ aperto, e consideriamo
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}, \boldsymbol{\mu}) , \qquad \mathbf{x}(t_0) = \boldsymbol{\xi} , $$ {#eq:dep-parameter-system}
dove $\mathbf{f}$ è continua su un insieme aperto $V \subseteq \mathbb{R} \times \mathbb{R}^n \times P$ e localmente lipschitziana in $(\mathbf{x}, \boldsymbol{\mu})$. Sia $\mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu})$ la soluzione massimale. L'idea è trattare il parametro come un'ulteriore incognita che non varia.

::: proposition prop:dep-parameters (Dipendenza dai parametri)
Supponiamo che $\mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu})$ esista su $[t_0, t_1]$. Allora esiste un $\delta > 0$ tale che per $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert + \lVert \boldsymbol{\nu} - \boldsymbol{\mu} \rVert < \delta$ la soluzione $\mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu})$ esiste su $[t_0, t_1]$, e $\mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu}) \to \mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu})$ uniformemente in $t \in [t_0, t_1]$ per $(\boldsymbol{\eta}, \boldsymbol{\nu}) \to (\boldsymbol{\xi}, \boldsymbol{\mu})$.
:::

::: proof
Il sistema
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}, \mathbf{m}) , \qquad \mathbf{m}' = \mathbf{0} $$
nell'incognita $(\mathbf{x}, \mathbf{m})$ in $\mathbb{R}^{n + m}$ ha un secondo membro continuo, localmente lipschitziano in $(\mathbf{x}, \mathbf{m})$. La sua soluzione con condizione iniziale $(\boldsymbol{\eta}, \boldsymbol{\nu})$ è $(\mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu}), \boldsymbol{\nu})$, poiché $\mathbf{m}$ resta uguale a $\boldsymbol{\nu}$. Usiamo la norma $\lVert \mathbf{x} \rVert + \lVert \mathbf{m} \rVert$ su $\mathbb{R}^{n + m}$ e applichiamo il @lem:dep-near a questo sistema. Dà l'esistenza su $[t_0, t_1]$ e la maggiorazione $\lVert \mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu}) - \mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu}) \rVert \le \big( \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert + \lVert \boldsymbol{\nu} - \boldsymbol{\mu} \rVert \big) e^{L(t_1 - t_0)}$.
:::

La stessa idea elimina il tempo dal secondo membro. Per l'incognita $(\tau, \mathbf{x})$ il sistema autonomo $\tau' = 1$, $\mathbf{x}' = \mathbf{f}(\tau, \mathbf{x})$ ha soluzione $(t_0 + t, \mathbf{x}(t_0 + t))$ per la condizione iniziale $(t_0, \boldsymbol{\xi})$. Il suo flusso contiene le soluzioni per tutti i tempi iniziali in una volta sola. Perché il flusso di questo sistema sia continuo occorre un campo localmente lipschitziano in $(\tau, \mathbf{x})$, il che vale quando $\mathbf{f}$ è di classe $C^1$. Allora la @prop:dep-flow-continuous afferma che la soluzione dipende con continuità da $(t, t_0, \boldsymbol{\xi})$ nel loro insieme.

::: example ex:dep-parameter-growth (Un tasso di crescita)
Per $x' = \mu x$, $x(0) = \xi$, la soluzione è $x(t; \xi, \mu) = \xi e^{\mu t}$. È continua in $(t, \xi, \mu)$, come afferma la proposizione. Con $\xi = 1$, un errore di $0.01$ in $\mu = 1$ modifica $x(t)$ di circa $0.01\, t e^t$: di circa $0.03$ per $t = 1$ e di circa $7.4$ per $t = 5$. Su un intervallo lungo un piccolo errore in un parametro produce un grande errore nella soluzione, e il fattore $t$ davanti a $e^t$ è un primo indizio dei termini secolari della @sec:dep-differentiable.
:::

::: check chk:dep-continuous
1. Due soluzioni di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ con costante di Lipschitz $L = 2$ partono alla distanza $10^{-6}$. Stima la loro distanza in $t = 3$.
2. Il campo $\mathbf{g}$ differisce da $\mathbf{f}$ al massimo di $10^{-3}$, e $L = 1$. Due soluzioni partono dallo stesso punto. Stima la loro distanza in $t = 2$.
3. Perché il @lem:dep-near richiede un intervallo compatto $[t_0, t_1]$ contenuto nell'intervallo massimale?
:::
