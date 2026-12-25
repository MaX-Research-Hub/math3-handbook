---
title: Dipendenza sensibile
source: content/N4-ordinary-differential-equations/04-dependence/08-dep-sensitive.md
source_hash: "d48d64b0"
translator: agent
reviewed_by: ""
---

I teoremi di questo capitolo valgono fino a un dato istante $T$ e le loro maggiorazioni contengono il fattore $e^{LT}$. Questa sezione prende in esame un'equazione in cui questo fattore c'è davvero: le soluzioni si separano in modo esponenziale, eppure restano in un insieme limitato. La figura iniziale del capitolo ne mostrava due soluzioni.

## Le equazioni di Lorenz

Nel 1963 Lorenz studiò un modello di convezione in uno strato di fluido riscaldato dal basso, ridotto a tre equazioni [@lorenz1963]:
$$ x' = \sigma (y - x) , \qquad y' = x (\rho - z) - y , \qquad z' = xy - \beta z , $$ {#eq:dep-lorenz}
con $\sigma = 10$, $\rho = 28$ e $\beta = 8/3$. A grandi linee, $x$ misura la velocità del moto convettivo e $y$ e $z$ misurano le differenze di temperatura. Il membro di destra è un polinomio, quindi il flusso è di classe $C^\infty$ (@cor:dep-ck) sul suo dominio.

Gli equilibri soddisfano $y = x$, $x(\rho - 1 - z) = 0$ e $x^2 = \beta z$. Quindi sono l'origine e i due punti
$$ C_\pm = \big( \pm\sqrt{\beta(\rho - 1)}, \, \pm\sqrt{\beta(\rho - 1)}, \, \rho - 1 \big) = \big( \pm\sqrt{72}, \, \pm\sqrt{72}, \, 27 \big) . $$
Nell'origine la matrice jacobiana ha il blocco $\begin{bmatrix} -10 & 10 \\ 28 & -1 \end{bmatrix}$ in $(x, y)$, con traccia $-11$ e determinante $-270$. Ha quindi un autovalore positivo, circa $11.8$, e l'origine respinge le soluzioni in una direzione. La divergenza del campo è
$$ \operatorname{div} \mathbf{f} = -\sigma - 1 - \beta = -\tfrac{41}{3} $$
ovunque. Per la @prop:dep-volume ogni regione di stati iniziali perde volume secondo il fattore $e^{-41t/3}$.

Il volume si riduce, ma non tutte le soluzioni tendono a un equilibrio. Una soluzione gira attorno a $C_+$ alcune volte, passa poi a girare attorno a $C_-$ alcune volte, e così via, in uno schema che non si ripete mai. La @fig:dep-lorenz mostra una soluzione nel piano $(x, z)$. Resta in una regione limitata dello spazio, come dimostra la proposizione seguente.

::: proposition prop:dep-lorenz-bounded (Le soluzioni di Lorenz sono limitate)
Sia $V(x, y, z) = x^2 + y^2 + (z - \sigma - \rho)^2$. Lungo ogni soluzione dell'@eq:dep-lorenz,
$$ \frac{d}{dt} V = -2 \big( \sigma x^2 + y^2 + \beta z^2 - \beta(\sigma + \rho) z \big) . $$
Esiste un numero $M$ tale che $V(\mathbf{x}(t)) \le \max\big(V(\mathbf{x}(0)), M\big)$ per ogni $t \ge 0$. In particolare, ogni soluzione esiste per ogni $t \ge 0$ e resta limitata.
:::

::: proof
La derivata di $V$ lungo una soluzione è
$$ 2x \sigma(y - x) + 2y \big( x(\rho - z) - y \big) + 2(z - \sigma - \rho)(xy - \beta z) . $$
I termini in $xy$ sono $2\sigma xy + 2\rho xy - 2(\sigma + \rho) xy = 0$, e i termini $-2xyz$ e $2xyz$ si annullano. Ciò che resta è $-2\sigma x^2 - 2y^2 - 2\beta z^2 + 2\beta(\sigma + \rho)z$, cioè la formula.

L'insieme $E$ dove $\sigma x^2 + y^2 + \beta z^2 \le \beta(\sigma + \rho) z$ è un ellissoide, quindi è compatto, e $V$ ha un massimo $M$ su di esso. Fuori da $E$ si ha $\frac{d}{dt}V < 0$. Sia $c = \max(V(\mathbf{x}(0)), M)$ e supponiamo che $V(\mathbf{x}(t)) > c$ per un certo $t > 0$ nell'intervallo massimale. Sia $s$ l'ultimo istante prima di $t$ tale che $V(\mathbf{x}(s)) = c$. Su $(s, t]$ si ha $V(\mathbf{x}) > c \ge M$, quindi $\mathbf{x}$ sta fuori da $E$ e lì $V$ decresce. Allora $V(\mathbf{x}(t)) < V(\mathbf{x}(s)) = c$, il che è falso. Quindi la soluzione resta nell'insieme compatto $\{V \le c\}$ e, per il @thm:exu-blowup, esiste per ogni $t \ge 0$.
:::

::: lean prop:dep-lorenz-bounded
:::

::: figure fig:dep-lorenz {fig=n4-dep-lorenz width=0.55}
Una soluzione delle equazioni di Lorenz per $0 \le t \le 40$, a partire da un punto vicino all'attrattore, disegnata nel piano $(x, z)$. I punti contrassegnano gli equilibri $C_\pm$ con $z = 27$, attorno ai quali la soluzione gira ora all'uno, ora all'altro. L'origine è il terzo equilibrio.
:::

Insieme alla perdita di volume, la proposizione implica che le soluzioni si addensano su un insieme limitato di volume $0$. Questo insieme è detto attrattore di Lorenz, e la figura ne mostra una parte. La sua forma è un argomento di N10.

## Due condizioni iniziali

La figura iniziale usa il punto di partenza $\boldsymbol{\xi} \approx (13.79, 12.95, 34.90)$, il punto che la soluzione che parte da $(1, 1, 1)$ raggiunge al tempo $20$, e il secondo punto di partenza $\boldsymbol{\xi} + 10^{-8} \mathbf{e}_1$. Entrambe le soluzioni sono state calcolate con il metodo di Runge-Kutta con $h = 0.001$. La @fig:dep-error-growth mostra la loro distanza $d(t)$ su scala logaritmica. Fino a $d \approx 10^{-2}$ il logaritmo di $d$ cresce lungo una retta, con molte piccole oscillazioni, e una retta adattata a questa parte ha pendenza $0.88$. Quindi la distanza cresce in media come $e^{0.88 t}$. La distanza raggiunge $1$ per la prima volta in $t \approx 18.2$, con passo $0.001$ e con passo $0.0005$. Dopo smette di crescere, poiché entrambe le soluzioni restano sull'attrattore limitato, e oscilla fra circa $1$ e l'ampiezza dell'attrattore.

::: figure fig:dep-error-growth {fig=n4-dep-error-growth width=0.8}
La distanza $d(t)$ in $\mathbb{R}^3$ delle due soluzioni di Lorenz della figura iniziale, che partono a distanza $10^{-8}$, su scala logaritmica. La linea tratteggiata ha pendenza $0.88$, adattata alla parte in cui $d < 10^{-2}$. Dopo il tempo $18$ la distanza è grande quanto l'attrattore e smette di crescere.
:::

Per l'@eq:dep-two-starts la distanza può crescere al massimo come $e^{Lt}$, con una costante di Lipschitz $L$ su una regione che contiene l'attrattore. Lungo la soluzione calcolata la norma operatore $\lVert D\mathbf{f} \rVert$ raggiunge circa $30$, quindi la maggiorazione consente una crescita molto maggiore di quella osservata. Il tasso effettivo viene dall'equazione variazionale. Lungo la soluzione, $X(t)$ dilata una direzione di circa $e^{0.88t}$ in media, mentre $\det X(t) = e^{-41t/3}$ per la formula di Liouville.

Il comportamento della figura ha un nome.

::: definition def:dep-sensitive (Dipendenza sensibile dalle condizioni iniziali)
Sia $A$ un insieme invariante di un flusso $\varphi$ su cui tutte le soluzioni esistono per $t \ge 0$. Il flusso ha **dipendenza sensibile dalle condizioni iniziali** su $A$ se esiste un $\delta > 0$ con la proprietà seguente. Per ogni $\boldsymbol{\xi} \in A$ e ogni $\varepsilon > 0$ esistono un punto $\boldsymbol{\eta} \in A$ con $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \varepsilon$ e un tempo $t \ge 0$ tali che $\lVert \varphi_t(\boldsymbol{\eta}) - \varphi_t(\boldsymbol{\xi}) \rVert \ge \delta$.
:::

::: lean def:dep-sensitive
:::

La definizione non contraddice la @prop:dep-flow-continuous. La continuità fissa prima il tempo $T$ e poi richiede un $\varepsilon$ piccolo. La dipendenza sensibile fissa prima $\varepsilon$ e poi lascia crescere il tempo. Per l'@eq:dep-two-starts il tempo $t$ nella definizione è almeno $\tfrac1L \log(\delta/\varepsilon)$, quindi cresce solo come il logaritmo della precisione.

La definizione è interessante su un insieme limitato. Il flusso $\varphi_t(\xi) = \xi e^t$ di $x' = x$ su $\mathbb{R}$ ha dipendenza sensibile, ma le sue soluzioni lasciano ogni insieme limitato. Nel flusso di Lorenz le soluzioni restano limitate e soluzioni vicine si separano. Lorenz dedusse dai suoi calcoli che condizioni iniziali leggermente diverse possono evolvere in stati molto diversi [@lorenz1963]. Una dimostrazione che il suo flusso ha dipendenza sensibile è molto più difficile e va oltre gli scopi di questo libro.

## Che cosa può dare un calcolo

Un metodo numerico introduce un piccolo errore a ogni passo e, sull'attrattore di Lorenz, l'equazione amplifica questi errori come una variazione della condizione iniziale. Perciò una soluzione calcolata resta vicina alla soluzione esatta solo per un tempo limitato. Due calcoli che partono da $\boldsymbol{\xi}$ con passi $0.001$ e $0.0005$ differiscono di $5.4 \cdot 10^{-6}$ al tempo $10$, e la loro distanza raggiunge $1$ per $t \approx 21.8$. Anche gli errori di arrotondamento, di ordine $10^{-16}$, crescono fino all'ordine di $1$ in un tempo di circa $40$, con un tasso di $0.88$. Nessun metodo in aritmetica a virgola mobile calcola la soluzione che parte da $\boldsymbol{\xi}$ al tempo $100$.

Ciò che sopravvive è la statistica del moto. Su $[20, 220]$ la media temporale di $z(t)$, calcolata a partire da tre condizioni iniziali con due passi ciascuna, è compresa tra $23.49$ e $23.71$ in tutte e sei le esecuzioni, benché le sei soluzioni siano completamente diverse.

La tolleranza di un risolutore come nella @sec:dep-step-control non cambia questo. Controlla l'errore di ogni passo, e l'errore globale è quindi circa $\mathrm{tol}$ volte il fattore di crescita $e^{0.88t}$. Per la molla dell'ultima sezione il fattore era circa $1$. Sull'attrattore il fattore è circa $4 \cdot 10^{7}$ in $t = 20$ e $10^{38}$ in $t = 100$.

::: check chk:dep-sensitive
1. Verifica che $C_+ = (\sqrt{72}, \sqrt{72}, 27)$ è un equilibrio dell'@eq:dep-lorenz.
2. Due soluzioni di un sistema si separano al tasso $e^{0.9t}$. La condizione iniziale è nota con precisione $10^{-6}$ e la soluzione è utile finché l'errore resta sotto $0.1$. Per quanto tempo è utile? E se la condizione iniziale è nota con precisione $10^{-12}$?
3. La rotazione $x' = -y$, $y' = x$ ha dipendenza sensibile dalle condizioni iniziali sulla circonferenza goniometrica? Perché?
:::
