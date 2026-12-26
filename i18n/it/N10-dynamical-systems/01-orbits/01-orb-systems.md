---
title: Sistemi dinamici
source: content/N10-dynamical-systems/01-orbits/01-orb-systems.md
source_hash: "2c7c990b"
translator: agent
reviewed_by: ""
---

Un sistema dinamico è una regola che sposta i punti di uno spazio, applicata ripetutamente. La regola può agire a passi, come un'applicazione, oppure in modo continuo nel tempo, come il flusso di un'equazione differenziale. Questa sezione fissa i termini per entrambi e introduce gli esempi ai quali il resto del libro tornerà.

## Applicazioni e loro iterate

::: definition def:orb-dynamical-system (Sistema dinamico discreto)
Un **sistema dinamico discreto** è un'applicazione continua $f \colon X \to X$ di uno spazio metrico $X$ in se stesso. Le sue iterate sono $f^0 = \mathrm{id}_X$ e $f^{n+1} = f \circ f^n$ per $n \ge 0$. Se $f$ è un omeomorfismo, $f^{-n}$ è l'$n$-esima iterata di $f^{-1}$.
:::

Le iterate sono le iterate di una funzione di S17, e soddisfano
$$ f^{m+n} = f^m \circ f^n \qquad (m, n \ge 0) , $$ {#eq:orb-iterates}
per tutti gli interi $m$ e $n$ quando $f$ è un omeomorfismo. Il numero $n$ ha il ruolo del tempo. Pensa a $x$ come allo stato attuale e a $f(x)$ come allo stato un passo dopo, così $f^n(x)$ è lo stato dopo $n$ passi. La regola non cambia nel tempo, come per un'equazione autonoma di N4.

Le definizioni di questo capitolo hanno senso anche se l'applicazione non è continua, e l'applicazione di raddoppio qui sotto non è continua come applicazione di $[0, 1)$. È continua come applicazione della circonferenza, e la circonferenza è il suo spazio naturale. La maggior parte del libro lavora con applicazioni di classe $C^1$ o $C^2$ di un intervallo, della circonferenza, del piano o di $\mathbb{R}^n$.

## Gli esempi del libro

Cinque applicazioni tornano in tutto il libro.

La **rotazione della circonferenza** di angolo $\alpha$ è $R_\alpha(x) = x + \alpha \bmod 1$, un'applicazione della circonferenza $\mathbb{R}/\mathbb{Z}$, che è l'intervallo $[0, 1)$ con gli estremi uniti. Ogni rotazione è un omeomorfismo, e $R_\alpha^n = R_{n\alpha}$. La @sec:orb-circle mostra che le sue orbite si comportano in due modi diversi, a seconda che $\alpha$ sia razionale o no.

L'**applicazione di raddoppio** è $D(x) = 2x \bmod 1$ su $[0, 1)$, oppure sulla circonferenza. In binario, $D$ cancella la prima cifra dopo il punto:
$$ D(0.b_1 b_2 b_3 \ldots) = 0.b_2 b_3 b_4 \ldots . $$ {#eq:orb-doubling-binary}
Così l'orbita di $x$ legge le cifre binarie di $x$ una a una. Due punti con le stesse prime $40$ cifre sono a distanza minore di $2^{-40}$, e dopo $40$ passi possono trovarsi ovunque. Questa è la dipendenza sensibile di N4, nella sua forma più semplice.

L'**applicazione a tenda** è $T(x) = 1 - |2x - 1|$ su $[0, 1]$, cioè $T(x) = 2x$ per $x \le \frac12$ e $T(x) = 2 - 2x$ per $x \ge \frac12$. Il suo grafico è una tenda di altezza $1$. Come $D$, dilata di un fattore $2$ e copre $[0, 1]$ due volte. A differenza di $D$, piega invece di tagliare, quindi è continua sull'intervallo.

L'applicazione logistica è $f_\mu(x) = \mu x (1 - x)$ su $[0, 1]$, con un parametro $0 < \mu \le 4$. È la forma discreta dell'equazione logistica di N1: una popolazione di dimensione $x_n$, come frazione della sua dimensione massima possibile, ha $x_{n+1} = \mu x_n (1 - x_n)$ nella generazione successiva. Le popolazioni piccole crescono di un fattore $\mu$, e l'affollamento rallenta la crescita. La @fig:orb-opening mostra tre orbite. Il Capitolo 7 riguarda tutta la famiglia.

Il metodo di Newton per una radice di una funzione $g$ è l'applicazione
$$ N(x) = x - \frac{g(x)}{g'(x)} . $$ {#eq:orb-newton}
N1 lo studia vicino a una radice semplice, dove converge rapidamente. Come sistema dinamico può fare molto di più, e per $g(x) = x^2 + 1$, che non ha radici reali, è caotico (@sec:orb-conjugacy).

::: example ex:orb-logistic-fixed
I punti fissi di $f_\mu$ risolvono $\mu x (1 - x) = x$, quindi sono $0$ e $p_\mu = 1 - 1/\mu$, che appartiene a $(0, 1)$ per $\mu > 1$. Per $\mu = 2.8$ ottieni $p_\mu = 9/14 = 0.642857$, e l'orbita di $0.2$ nella @fig:orb-opening tende a $p_\mu$. Per $\mu = 3.3$ l'orbita tende a due punti che $f_\mu$ scambia, e per $\mu = 3.9$ non mostra nessuno schema.
:::

## Flussi e loro applicazioni al tempo uno

Un flusso sposta i punti in modo continuo. Per un sistema autonomo $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ su un aperto $W \subseteq \mathbb{R}^n$, N4 definisce il flusso $\varphi_t(\boldsymbol{\xi})$, il valore al tempo $t$ della soluzione che parte da $\boldsymbol{\xi}$ (@def:exu-flow). Il flusso soddisfa
$$ \varphi_0 = \mathrm{id} , \qquad \varphi_{t + s} = \varphi_t \circ \varphi_s , $$ {#eq:orb-flow-group}
dove i due membri sono definiti. Quando tutte le soluzioni esistono per ogni tempo, ogni $\varphi_t$ è un omeomorfismo di $W$ con inverso $\varphi_{-t}$.

Un flusso dà applicazioni: per ogni $\tau > 0$ fissato l'applicazione $\varphi_\tau$ è un sistema dinamico discreto, e per l'@eq:orb-flow-group le sue iterate sono $\varphi_\tau^n = \varphi_{n\tau}$. L'applicazione $\varphi_1$ è l'**applicazione al tempo uno** del flusso. Fotografa il flusso ai tempi interi, come fa uno stroboscopio. Per il pendolo $\theta'' = -\sin \theta$ l'applicazione al tempo uno manda lo stato $(\theta, \theta')$ nello stato un'unità di tempo dopo. Ha gli stessi equilibri del flusso, e ogni orbita chiusa del flusso è una curva invariante dell'applicazione.

Non tutte le applicazioni sono applicazioni al tempo uno. Un flusso sulla retta muove ogni punto in modo monotono, e una soluzione non può sorpassarne un'altra. Quindi l'applicazione al tempo uno di un flusso su $\mathbb{R}$ è crescente. L'applicazione $x \mapsto -x/2$ è un omeomorfismo decrescente di $\mathbb{R}$, quindi non è l'applicazione al tempo uno di nessun flusso. Le applicazioni dell'intervallo che non sono iniettive, come l'applicazione a tenda e l'applicazione logistica, sono ancora più lontane dai flussi: due orbite di un flusso non si fondono mai. Questo è un motivo per cui le applicazioni in una dimensione possono essere caotiche, mentre i flussi richiedono tre dimensioni (N4, Capitolo 12).

| | tempo discreto | tempo continuo |
| --- | --- | --- |
| la regola | un'applicazione $f \colon X \to X$ | un campo vettoriale $\mathbf{f}$ |
| lo stato al tempo $n$ o $t$ | $f^n(x)$ | $\varphi_t(\boldsymbol{\xi})$ |
| un punto in quiete | $f(p) = p$ | $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ |
| un moto periodico | $f^n(x) = x$ | $\varphi_T(\boldsymbol{\xi}) = \boldsymbol{\xi}$ |
| il modello lineare | $x \mapsto A x$ | $\mathbf{x}' = A \mathbf{x}$ |
| stabile quando | gli autovalori hanno modulo minore di $1$ | gli autovalori hanno parte reale negativa |

La tabella mette in corrispondenza i due tipi di tempo. Le ultime due righe vengono dal Capitolo 2, e si corrispondono attraverso $e^{tA}$: l'applicazione al tempo uno di $\mathbf{x}' = A\mathbf{x}$ è $\mathbf{x} \mapsto e^{A} \mathbf{x}$, i cui autovalori sono $e^\lambda$ per gli autovalori $\lambda$ di $A$, e $|e^\lambda| < 1$ se e solo se $\operatorname{Re} \lambda < 0$.

::: check chk:orb-systems
1. Calcola $D^3(\frac15)$ e $T^3(\frac15)$.
2. Trova i punti fissi di $f_\mu$ per $\mu = 3.9$.
3. Perché $x \mapsto x^3$ è l'applicazione al tempo uno di un flusso su $\mathbb{R}$? Trova il campo vettoriale. (Suggerimento: $\varphi_t(x) = x^{3^t}$ per $x > 0$.)
:::
