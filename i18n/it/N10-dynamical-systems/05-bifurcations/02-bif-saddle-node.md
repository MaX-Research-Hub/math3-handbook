---
title: Il teorema sella-nodo
source: content/N10-dynamical-systems/05-bifurcations/02-bif-saddle-node.md
source_hash: "00c8c392"
translator: agent
reviewed_by: ""
---

La biforcazione sella-nodo di N4 è il modo tipico in cui gli equilibri appaiono e scompaiono: due di loro si avvicinano, si incontrano e scompaiono. Per le applicazioni lo stesso evento è una **biforcazione a piega**: il grafico di $f_\mu$ si avvicina alla diagonale, la tocca e poi se ne stacca (@fig:bif-fold-map). Questa sezione dimostra il criterio per le applicazioni, calcola i moltiplicatori dei due punti fissi e spiega come il criterio si applica in dimensione più alta.

## Il criterio per le applicazioni

::: theorem thm:bif-saddle-node (Teorema sella-nodo per le applicazioni)
Sia $f(x, \mu)$ una famiglia di classe $C^2$ di applicazioni di un intervallo, con
$$ f(0, 0) = 0 , \qquad f_x(0, 0) = 1 , \qquad f_{xx}(0, 0) \ne 0 , \qquad f_\mu(0, 0) \ne 0 . $$ {#eq:bif-fold-test}
Allora esistono $\varepsilon, \delta > 0$ e una funzione $\rho$ di classe $C^2$ su $(-\delta, \delta)$ con
$$ \rho(0) = 0 , \qquad \rho'(0) = 0 , \qquad \rho''(0) = -\frac{f_{xx}(0, 0)}{f_\mu(0, 0)} , $$ {#eq:bif-fold-curve}
tali che per $|x| < \delta$ e $|\mu| < \varepsilon$ il punto $x$ è un punto fisso di $f_\mu$ se e solo se $\mu = \rho(x)$. Quindi da un lato di $\mu = 0$ l'applicazione $f_\mu$ ha due punti fissi vicino a $0$, e dall'altro nessuno. Il moltiplicatore del punto fisso $x$ è
$$ f_x(x, \rho(x)) = 1 + f_{xx}(0, 0) \, x + o(x) , $$ {#eq:bif-fold-multipliers}
quindi per $x \ne 0$ abbastanza piccolo uno dei due punti fissi attira e l'altro respinge.
:::

::: proof
I punti fissi di $f_\mu$ sono gli zeri di $G(x, \mu) = f(x, \mu) - x$. Qui $G(0, 0) = 0$, $G_x(0, 0) = 0$, $G_{xx}(0, 0) = f_{xx}(0, 0) \ne 0$ e $G_\mu(0, 0) = f_\mu(0, 0) \ne 0$. Queste sono le condizioni della @prop:foe-saddle-node per l'equazione $y' = f(r, y)$ con $f(r, y) = G(y, r)$, $r = \mu$ e $y = x$. La sua dimostrazione usa il @thm:bder-implicit-function per risolvere $G = 0$ come $\mu = \rho(x)$, di classe $C^2$ poiché lo è $G$, e poi deriva due volte $G(x, \rho(x)) = 0$, e trova l'@eq:bif-fold-curve. Poiché $\rho''(0) \ne 0$, la funzione $\rho$ ha un estremo stretto in $0$. Se è un minimo, $\rho(x) = \mu$ ha due soluzioni vicino a $0$ per $\mu > 0$ piccolo e nessuna per $\mu < 0$; un massimo dà il risultato contrario.

Per i moltiplicatori, $f_x$ è di classe $C^1$, quindi $f_x(x, \mu) = 1 + f_{xx}(0, 0)x + f_{x\mu}(0, 0)\mu + o(|x| + |\mu|)$. Sulla curva $\mu = \rho(x) = O(x^2)$, questo dà l'@eq:bif-fold-multipliers. Per $x \ne 0$ abbastanza piccolo il moltiplicatore sta in $(0, 1)$ da un lato di $0$ e supera $1$ dall'altro. Per il @thm:orb-attracting e la @prop:orb-repelling il primo punto fisso attira e il secondo respinge.
:::

La versione per i flussi è la @prop:foe-saddle-node stessa, con $f_x(0, 0) = 0$ al posto di $f_x(0, 0) = 1$: allora vale di nuovo $\rho''(0) = -f_{xx}/f_\mu$, e gli autovalori dei due equilibri sono $f_{xx}(0, 0) \, x + o(x)$, di segno opposto. Nel modello $x' = \mu - x^2$ della @fig:bif-opening (a) la curva è esattamente $\rho(x) = x^2$.

::: example ex:bif-exp-fold (Una piega di $x \mapsto \mu e^x$)
Sia $f(x, \mu) = \mu e^x$ per $\mu > 0$. Un punto fisso soddisfa $\mu e^x = x$, cioè $\mu = x e^{-x}$. Quindi la curva dei punti fissi è il grafico di $\rho(x) = x e^{-x}$, su tutta la retta e non solo nelle vicinanze della piega. La sua derivata $(1 - x)e^{-x}$ si annulla in $x = 1$, dove $\mu = 1/e$. In $(1, 1/e)$ vale $f = 1$, $f_x = \mu e^x = 1$, $f_{xx} = 1$ e $f_\mu = e^x = e$. Quindi le condizioni dell'@eq:bif-fold-test sono soddisfatte, nel punto $(1, 1/e)$ al posto di $(0, 0)$, e l'@eq:bif-fold-curve prevede $\rho''(1) = -1/e$. Infatti $\rho''(x) = (x - 2)e^{-x}$ dà $-1/e$ in $x = 1$.

Per $0 < \mu < 1/e$ ci sono due punti fissi $x_- < 1 < x_+$, e per $\mu > 1/e$ non ce ne sono. In un punto fisso il moltiplicatore è $\mu e^x = x$, quindi qui l'@eq:bif-fold-multipliers è esatta: $x_-$ attira, poiché $0 < x_- < 1$, e $x_+$ respinge. Per $\mu = 0.3$ i punti fissi sono $x_- = 0.4894$ e $x_+ = 1.7813$. Per $\mu > 1/e$ il grafico sta sopra la diagonale, e ogni orbita cresce fino a $\infty$ (@fig:bif-fold-map).
:::

::: figure fig:bif-fold-map {fig=n10-bif-fold-map width=0.62}
I grafici di $x \mapsto \mu e^x$ e la diagonale, per $\mu = 0.3$ (due punti fissi, quello attrattivo pieno e quello repulsivo vuoto), $\mu = 1/e$ (tangente in $x = 1$) e $\mu = 0.39$ (nessun punto fisso). La ragnatela dell'orbita di $0$ per $\mu = 0.39$ attraversa lentamente il passaggio stretto vicino a $x = 1$, con $11$ passi in $[0.5, 1.5]$.
:::

Per $\mu$ poco oltre la piega un'orbita attraversa ancora lentamente il passaggio stretto tra il grafico e la diagonale. Vicino a $(1, 1/e)$ poni $x = 1 + u$ e $\mu = 1/e + \nu$. Allora $f(x) - x = e\nu + \frac12 u^2 + O(|\nu u| + |u|^3)$, quindi ogni passo sposta $u$ di circa $e\nu + \frac12 u^2$. Il flusso $u' = e\nu + \frac12 u^2$ attraversa tutta la retta nel tempo
$$ \int_{-\infty}^{\infty} \frac{du}{e\nu + \frac12 u^2} = \pi \sqrt{\frac{2}{e\nu}} , $$
che cresce come $\nu^{-1/2}$ per $\nu \to 0$. Per $\mu = 0.39$ l'orbita di $0$ impiega $11$ passi in $[0.5, 1.5]$, e il flusso impiega il tempo $11.1$ per attraversare $[-\frac12, \frac12]$. La stessa radice quadrata ritorna nel periodo della @prop:bif-snic-period.

## In dimensione più alta

Sia $f(x, \mu)$ una famiglia di applicazioni di $\mathbb{R}^n$ con un punto fisso $0$ di $f_0$, in cui $D_x f_0(0)$ ha un autovalore semplice $1$ e nessun altro autovalore sulla circonferenza unitaria. Allora la piega avviene nella direzione dell'autovettore, e le altre direzioni attraggono o respingono soltanto. Per dirlo con precisione, aggiungi il parametro come variabile. L'applicazione $F(x, \mu) = (f(x, \mu), \mu)$ di $\mathbb{R}^{n + 1}$ ha il punto fisso $(0, 0)$, e la sua derivata in quel punto ha l'autovalore $1$ due volte, una volta lungo l'autovettore e una volta nella direzione di $\mu$. Per il teorema della varietà centrale (@thm:stm-center-manifold, che per l'osservazione che lo segue vale anche per le applicazioni) esiste una superficie localmente invariante di dimensione $2$ per $(0, 0)$, tangente a queste direzioni. Sulla superficie $\mu$ è costante lungo le orbite, quindi c'è una famiglia di curve, una per ogni $\mu$, e su queste curve $F$ si riduce a una famiglia in dimensione $1$, $x_c \mapsto g(x_c, \mu)$. Tutti i punti fissi vicino a $0$ stanno sulla varietà centrale, poiché ci sta ogni orbita che resta vicino a $0$ [@kuznetsov2004, Sezione 5.1]. Quindi il @thm:bif-saddle-node applicato a $g$ descrive tutti i punti fissi di $f_\mu$ vicino a $0$. Le derivate di $g$ si trovano da quelle di $f$ con il metodo delle serie di potenze dell'@eq:stm-center-equation, applicato all'equazione di invarianza dell'applicazione.

::: example ex:bif-henon-fold (La piega dell'applicazione di Hénon)
Per l'applicazione di Hénon $(x, y) \mapsto (1 - ax^2 + y, \, bx)$ con $0 < b < 1$, un punto fisso soddisfa $y = bx$ e $ax^2 + (1 - b)x - 1 = 0$. Per $a \ne 0$ le radici sono reali quando $(1 - b)^2 + 4a \ge 0$, quindi ci sono due punti fissi per $a > a_0 = -(1 - b)^2/4$ con $a \ne 0$ e nessuno per $a < a_0$. Per $a = a_0$ la radice doppia è $x_0 = 2/(1 - b)$ e la matrice jacobiana
$$ \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix} $$
ha polinomio caratteristico $\lambda^2 + 2ax\lambda - b$. In $(x_0, a_0)$ è $\lambda^2 - (1 - b)\lambda - b = (\lambda - 1)(\lambda + b)$. Quindi i moltiplicatori sono $1$ e $-b$, e la piega avviene lungo l'autovettore relativo a $1$ mentre la direzione relativa a $-b$ si contrae. Per $b = 0.3$ la piega è in $a_0 = -0.1225$.
:::

::: check chk:bif-saddle-node
1. Dimostra che $x \mapsto x + \mu - x^2$ soddisfa l'@eq:bif-fold-test in $(0, 0)$, e trova $\rho$ esattamente.
2. Per $x \mapsto \mu e^x$ con $\mu = 0.2$, quale punto fisso attira, e qual è il suo moltiplicatore?
3. Perché il @thm:bif-saddle-node non vale per $x \mapsto \mu x(1 - x)$ in $(0, 1)$?
:::
