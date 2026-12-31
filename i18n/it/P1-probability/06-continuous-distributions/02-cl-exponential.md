---
title: La legge esponenziale
source: content/P1-probability/06-continuous-distributions/02-cl-exponential.md
source_hash: "3ed4ecb5"
translator: agent
reviewed_by: ""
---

Torna al servizio di assistenza della @sec:dl-rare-events, dove le chiamate arrivano in momenti casuali, in media 3 al minuto. Nel modello con intervalli di tempo piccoli, l'attesa della prima chiamata aveva la coda $\mathbb{P}(T_n > t) = (1 - 3/n)^{\lfloor nt \rfloor}$, e questa tende a $e^{-3t}$ (@prop:dl-slots-limit). Il limite è la coda di una legge con densità, la legge esponenziale. Descrive le attese di eventi che arrivano senza preavviso.

## La definizione

::: definition def:exponential-law (Distribuzione esponenziale)
Sia $\lambda > 0$. Una variabile aleatoria $X$ ha la **distribuzione esponenziale** con **tasso** $\lambda$ se ha densità
$$ f(x) = \begin{cases} \lambda e^{-\lambda x} , & x \ge 0 , \\ 0 , & x < 0 . \end{cases} $$
Scrivi $X \sim \operatorname{Exp}(\lambda)$.
:::

::: lean def:exponential-law
:::

L'integrale della densità su $[0, b]$ vale $1 - e^{-\lambda b}$, che tende a 1. Quindi la funzione di ripartizione e la coda della distribuzione sono
$$ F(x) = 1 - e^{-\lambda x} , \qquad \mathbb{P}(X > x) = e^{-\lambda x} \qquad \text{per } x \ge 0 , $$ {#eq:cl-exponential-tail}
e $F(x) = 0$ per $x < 0$. Il Capitolo 3 ha incontrato questa legge come immagine di una variabile uniforme, $-\frac1\lambda \ln U$ (@ex:rv-exponential-from-uniform). La @fig:cl-exponential mostra tre densità. Un tasso elevato significa attese brevi: la densità parte alta in $\lambda$ e decresce rapidamente.

::: figure fig:cl-exponential {fig=p1-exponential-density width=1}
(a) Le densità esponenziali $\lambda e^{-\lambda t}$ per $\lambda = \frac12$, 1 e 2. Ogni curva parte dall'altezza $\lambda$. (b) Le code $\mathbb{P}(G_n / n > t)$ delle variabili geometriche riscalate, con $G_n \sim \operatorname{Geom}(1/n)$, a gradini per $n = 3$ e $n = 12$, rispetto al loro limite $e^{-t}$.
:::

Esempi di variabili esponenziali, nel caso ideale:

- il tempo fino alla prossima chiamata a un servizio di assistenza, quando le chiamate arrivano in momenti casuali a un tasso costante;
- la vita di un atomo radioattivo;
- il tempo tra due clic di un contatore Geiger;
- la vita di un componente elettronico che si guasta per caso, non per usura.

## Momenti con la funzione gamma

I momenti della legge esponenziale sono valori della funzione gamma $\Gamma(x) = \int_0^\infty t^{x-1} e^{-t} \, dt$ della @def:gamma-function. Ricorda che $\Gamma(n + 1) = n!$ per interi $n \ge 0$ (@prop:gamma-factorial).

::: proposition prop:cl-exponential-moments (Momenti della legge esponenziale)
Sia $X \sim \operatorname{Exp}(\lambda)$ e sia $s > -1$ reale. Allora
$$ \mathbb{E}[X^s] = \frac{\Gamma(s + 1)}{\lambda^s} . $$
In particolare $\mathbb{E}[X^k] = k! / \lambda^k$ per interi $k \ge 0$, $\mathbb{E}[X] = \dfrac1\lambda$ e $\operatorname{Var}(X) = \dfrac{1}{\lambda^2}$.
:::

::: proof
La variabile $X^s$ è non negativa, quindi per il @thm:lotus il suo valore atteso è $\int_0^\infty x^s \lambda e^{-\lambda x} \, dx$. Sostituisci $t = \lambda x$ su $[c, b]$ con $0 < c < b$ (@cor:ftc-linear-substitution), e fai tendere $c \to 0^+$ e $b \to \infty$:
$$ \int_0^\infty x^s \lambda e^{-\lambda x} \, dx = \int_0^\infty \Big( \frac{t}{\lambda} \Big)^s e^{-t} \, dt = \frac{1}{\lambda^s} \int_0^\infty t^{(s+1) - 1} e^{-t} \, dt = \frac{\Gamma(s + 1)}{\lambda^s} . $$
L'ultimo integrale converge poiché $s + 1 > 0$. Con $s = 1$ e $s = 2$ ottieni $\mathbb{E}[X] = 1/\lambda$ e $\mathbb{E}[X^2] = 2/\lambda^2$, quindi $\operatorname{Var}(X) = 2/\lambda^2 - 1/\lambda^2 = 1/\lambda^2$ per la @prop:variance-formula.
:::

::: lean prop:cl-exponential-moments
:::

Quindi il tasso è il reciproco dell'attesa media, e la deviazione standard è uguale alla media. La mediana $m$ risolve $e^{-\lambda m} = \frac12$, quindi $m = \ln 2 / \lambda$, che è circa il 69% della media. Per un atomo radioattivo la mediana è l'emivita.

## Il limite delle leggi geometriche

Il modello a intervalli del Capitolo 5 rende preciso il legame tra le due attese. Un'attesa geometrica conta intervalli di lunghezza $1/n$ e nel limite diventa un'attesa esponenziale.

::: proposition prop:exponential-geometric-limit (La legge esponenziale come limite di leggi geometriche)
Sia $\lambda > 0$ e per ogni intero $n > \lambda$ sia $G_n \sim \operatorname{Geom}(\lambda / n)$. Allora per ogni reale $t$,
$$ \mathbb{P}\Big( \frac{G_n}{n} \le t \Big) \to F(t) \qquad (n \to \infty) , $$
dove $F$ è la funzione di ripartizione di $\operatorname{Exp}(\lambda)$. Inoltre $\mathbb{E}[G_n / n] = 1/\lambda$ per ogni $n$.
:::

::: proof
Per $t < 0$ tutti e due i membri sono 0, poiché $G_n \ge 1$. Sia $t \ge 0$. La variabile $G_n$ assume valori interi, quindi $G_n > nt$ vale esattamente quando $G_n > \lfloor nt \rfloor$. Per l'@eq:dl-geometric-tail,
$$ \mathbb{P}\Big( \frac{G_n}{n} > t \Big) = \Big( 1 - \frac{\lambda}{n} \Big)^{\lfloor nt \rfloor} = \exp\Big( \frac{\lfloor nt \rfloor}{n} \cdot n \ln\Big( 1 - \frac\lambda n \Big) \Big) . $$
Per $n \to \infty$, $(1 - \lambda/n)^n \to e^{-\lambda}$ per la @prop:elem-exp-limit, quindi $n \ln(1 - \lambda/n) \to -\lambda$, per la continuità del logaritmo. Inoltre $nt - 1 < \lfloor nt \rfloor \le nt$, quindi $\lfloor nt \rfloor / n \to t$. L'esponente tende a $-\lambda t$ e per la continuità della funzione esponenziale la coda tende a $e^{-\lambda t}$. Quindi $\mathbb{P}(G_n / n \le t) \to 1 - e^{-\lambda t} = F(t)$. La media è $\frac1n \cdot \frac{n}{\lambda} = \frac1\lambda$ per la @prop:dl-geometric-mean-variance.
:::

::: lean prop:exponential-geometric-limit
:::

Il riquadro (b) della @fig:cl-exponential mostra la convergenza per $\lambda = 1$. Anche le varianze convergono: $\operatorname{Var}(G_n / n) = (1 - \lambda/n) / \lambda^2 \to 1/\lambda^2$. Il Capitolo 11 dà a questa convergenza il nome di convergenza in distribuzione.

## Nessuna memoria

La legge geometrica non ha memoria (@thm:geometric-memoryless). La proprietà si conserva nel limite.

::: theorem thm:exponential-memoryless (La legge esponenziale non ha memoria)
Sia $X \sim \operatorname{Exp}(\lambda)$. Allora per ogni $s, t \ge 0$,
$$ \mathbb{P}(X > s + t \mid X > s) = \mathbb{P}(X > t) . $$
Inoltre, per $s \ge 0$, la legge condizionata di $X - s$ dato $X > s$ è di nuovo $\operatorname{Exp}(\lambda)$.
:::

::: proof
L'evento $\{X > s + t\}$ è contenuto in $\{X > s\}$, e $\mathbb{P}(X > s) = e^{-\lambda s} > 0$. Per l'@eq:cl-exponential-tail,
$$ \mathbb{P}(X > s + t \mid X > s) = \frac{\mathbb{P}(X > s + t)}{\mathbb{P}(X > s)} = \frac{e^{-\lambda (s + t)}}{e^{-\lambda s}} = e^{-\lambda t} = \mathbb{P}(X > t) . $$
Quindi, dato $X > s$, la variabile $X - s$ ha coda $e^{-\lambda t}$ per $t \ge 0$, ed è non negativa. La sua funzione di ripartizione condizionata è $1 - e^{-\lambda t}$ per $t \ge 0$ e 0 per $t < 0$, la funzione di ripartizione di $\operatorname{Exp}(\lambda)$.
:::

::: lean thm:exponential-memoryless
:::

La @fig:cl-memoryless mostra la dimostrazione con un'immagine. Taglia la densità in $s$, conserva la parte a destra, falla partire da 0 e dividila per $e^{-\lambda s}$. Il risultato è la densità originale. Gli atomi non invecchiano.

::: figure fig:cl-memoryless {fig=p1-memoryless-exponential width=1}
Nessuna memoria per $\operatorname{Exp}(1)$. (a) La densità $e^{-t}$, con la parte dove $T > s = 1$ in grigio. (b) La parte in grigio spostata di $s$ a sinistra e divisa per $\mathbb{P}(T > s) = e^{-s}$. Coincide con la densità originale, disegnata con un tratteggio.
:::

La proprietà di assenza di memoria dà un secondo significato al tasso. Per un piccolo $h > 0$,
$$ \mathbb{P}(X \le s + h \mid X > s) = 1 - e^{-\lambda h} = \lambda h + O(h^2) . $$
Quindi in ogni breve intervallo di lunghezza $h$, un componente che funziona ancora si guasta con probabilità circa $\lambda h$, qualunque sia la sua età. Tra le leggi con densità su $[0, \infty)$, solo le leggi esponenziali non hanno memoria (@exr:cl-memoryless-characterization).

Un controesempio: l'attesa di un autobus che passa ogni 10 minuti secondo un orario fisso è $\operatorname{Unif}(0, 10)$ per la @sec:cl-uniform. Dopo 9 minuti di attesa, l'autobus arriva entro un minuto con certezza. L'attesa passata dice molto sull'attesa futura.

## Il primo di più eventi

Una macchina ha due componenti. Il primo si guasta dopo un tempo $\operatorname{Exp}(\lambda)$ e il secondo dopo un tempo $\operatorname{Exp}(\mu)$ indipendente. La macchina si ferma al primo guasto. Quando si ferma?

::: proposition prop:cl-exponential-minimum (Il minimo di esponenziali indipendenti)
Siano $X_1, \ldots, X_n$ indipendenti con $X_i \sim \operatorname{Exp}(\lambda_i)$. Allora
$$ \min(X_1, \ldots, X_n) \sim \operatorname{Exp}(\lambda_1 + \cdots + \lambda_n) . $$
:::

::: proof
Sia $M = \min(X_1, \ldots, X_n)$ e $t \ge 0$. Il minimo supera $t$ esattamente quando ogni $X_i$ supera $t$. Gli eventi $\{X_i \le t\}$ sono mutuamente indipendenti, quindi lo sono anche i loro complementari $\{X_i > t\}$ (@prop:cp-independent-complements). Perciò
$$ \mathbb{P}(M > t) = \prod_{i=1}^n \mathbb{P}(X_i > t) = \prod_{i=1}^n e^{-\lambda_i t} = e^{-(\lambda_1 + \cdots + \lambda_n) t} . $$
Per $t < 0$, $\mathbb{P}(M \le t) = 0$. Questa è la funzione di ripartizione di $\operatorname{Exp}(\lambda_1 + \cdots + \lambda_n)$, quindi per il @thm:cdf-determines-distribution $M$ ha questa legge.
:::

::: lean prop:cl-exponential-minimum
:::

I tassi si sommano. Supponi che le chiamate di adulti arrivino con un tasso di 2 al minuto e le chiamate di bambini con un tasso di 1 al minuto, in modo indipendente. Allora la prima chiamata dei due tipi arriva con tasso 3.

::: example ex:cl-exponential-lamps (Un esempio svolto: due lampade)
Una stanza ha due lampade. Le loro vite sono indipendenti, con medie di 1000 e 500 ore, e non invecchiano. Trova il tempo medio fino al primo guasto di una lampada, e la probabilità che tutte e due funzionino ancora dopo 400 ore.

Le vite sono $X \sim \operatorname{Exp}(\frac{1}{1000})$ e $Y \sim \operatorname{Exp}(\frac{1}{500})$, con i tassi in guasti all'ora. Per la @prop:cl-exponential-minimum, il primo guasto è esponenziale con tasso $\frac{1}{1000} + \frac{2}{1000} = \frac{3}{1000}$. La sua media è $\frac{1000}{3} \approx 333$ ore. Tutte e due le lampade funzionano dopo 400 ore quando il primo guasto arriva dopo 400 ore, il che ha probabilità $e^{-400 \cdot 3/1000} = e^{-1.2} \approx 0.30$.
:::

::: pitfall pit:cl-rate-or-mean (Tasso o media)
I libri scrivono la legge esponenziale in due modi. Questo libro e Mathlib (`ProbabilityTheory.expMeasure r`) usano il tasso $\lambda$, con densità $\lambda e^{-\lambda x}$ e media $1/\lambda$. Altri libri e alcuni software usano la media $\theta = 1/\lambda$, con densità $\frac1\theta e^{-x/\theta}$. Quindi «il parametro 2» può significare la media $\frac12$ o la media 2. Controlla quale dei due si intende prima di calcolare.
:::

::: check chk:cl-exponential
1. Sia $X \sim \operatorname{Exp}(2)$. Trova $\mathbb{P}(X > 1)$, $\mathbb{P}(1 < X \le 2)$ e la mediana di $X$.
2. Un componente ha una vita esponenziale con media 4 anni. Ha già funzionato per 3 anni. Trova la probabilità che funzioni ancora per 2 anni.
3. Tre server indipendenti si guastano dopo tempi esponenziali con medie 10, 20 e 20 giorni. Trova la legge del tempo fino al primo guasto, e la sua media.
:::
