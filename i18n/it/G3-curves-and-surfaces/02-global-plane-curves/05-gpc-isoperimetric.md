---
title: La disuguaglianza isoperimetrica
source: content/G3-curves-and-surfaces/02-global-plane-curves/05-gpc-isoperimetric.md
source_hash: "5ca88413"
translator: agent
reviewed_by: ""
---

Tra tutte le recinzioni chiuse di una data lunghezza, quale racchiude il campo più grande? La risposta è: quella a forma di circonferenza. Questa sezione dimostra la disuguaglianza $L^2 \ge 4\pi A$ tra la lunghezza e l'area di una regione, con uguaglianza solo per il cerchio. La dimostrazione è di Erhard Schmidt e confronta la curva con una circonferenza della stessa larghezza.

## Area e lunghezza

Sia $\boldsymbol{\beta}$ una curva chiusa semplice, formata da un numero finito di tratti regolari di classe $C^1$, di lunghezza $L$. Per il teorema di Jordan (@thm:jordan-curve) delimita una regione, e sia $A$ la sua area. Percorriamo la curva come [[positively-oriented-boundary|bordo orientato positivamente]] di questa regione. Allora il teorema di Green dà l'area come integrale curvilineo (@prop:area-line-integral):
$$ A = \oint_{\boldsymbol{\beta}} x\,dy = -\oint_{\boldsymbol{\beta}} y\,dx = \int_0^L x(s)\,y'(s)\,ds . $$ {#eq:gpc-area}

::: theorem thm:gpc-isoperimetric (La disuguaglianza isoperimetrica)
Sia $\boldsymbol{\beta}$ una curva chiusa semplice piana, formata da un numero finito di tratti regolari di classe $C^1$, di lunghezza $L$, e sia $A$ l'area della regione che delimita. Allora
$$ L^2 \ge 4\pi A , $$ {#eq:gpc-isoperimetric}
con uguaglianza se e solo se $\boldsymbol{\beta}$ è una circonferenza.
:::

::: proof
Sia $\boldsymbol{\beta}$ parametrizzata per lunghezza d'arco e percorsa come bordo orientato positivamente. La sua prima coordinata $x$ raggiunge un valore massimo e un valore minimo. Dopo una traslazione questi sono $r$ e $-r$, per un opportuno $r > 0$, quindi la curva sta tra le rette $x = r$ e $x = -r$ e le tocca tutte e due. Cambiando il punto iniziale, $x(0) = r$ e $x(s_1) = -r$ per un certo $s_1 \in (0, L)$.

Ora consideriamo la circonferenza di raggio $r$ con centro nell'origine, che tocca le stesse due rette. La percorriamo con la stessa prima coordinata della curva. Per $s \in [0, L]$ poniamo
$$ \bar y(s) = \sqrt{r^2 - x(s)^2} \ \text{ per } 0 \le s \le s_1 , \qquad \bar y(s) = -\sqrt{r^2 - x(s)^2} \ \text{ per } s_1 \le s \le L . $$
Il punto $\bar{\boldsymbol{\alpha}}(s) = (x(s), \bar y(s))$ sta sulla circonferenza, nella metà superiore mentre $\boldsymbol{\beta}$ va dalla retta destra alla retta sinistra, e nella metà inferiore mentre torna indietro, come nella @fig:gpc-schmidt. La funzione $F(x) = \int_{-r}^x \sqrt{r^2 - u^2}\,du$ ha $F' = \sqrt{r^2 - x^2}$, quindi per la regola della catena
$$ -\int_0^{s_1} \bar y\,x'\,ds = -\big( F(x(s_1)) - F(x(0)) \big) = F(r) - F(-r) = \frac{\pi r^2}{2} , $$
cioè l'area di un semidisco. Nello stesso modo l'integrale su $[s_1, L]$ vale $\pi r^2/2$. Quindi $-\int_0^L \bar y\,x'\,ds = \pi r^2$. Questo passaggio non richiede che $x$ sia monotona.

Sommiamo questo risultato all'@eq:gpc-area:
$$ A + \pi r^2 = \int_0^L \big( x\,y' - \bar y\,x' \big)\,ds = \int_0^L (x, -\bar y) \cdot (y', x')\,ds . $$
Per ogni $s$ il vettore $(x, -\bar y)$ ha lunghezza $r$, e $(y', x')$ ha lunghezza $1$. Per la disuguaglianza di Cauchy-Schwarz la funzione integranda è al più $r$, quindi
$$ A + \pi r^2 \le L r . $$ {#eq:gpc-schmidt}
La disuguaglianza tra media aritmetica e media geometrica (@prop:lag-am-gm) dà $2\sqrt{A\,\pi r^2} \le A + \pi r^2 \le Lr$. Eleviamo al quadrato e dividiamo per $r^2$: $4\pi A \le L^2$.

Uguaglianza. Se $L^2 = 4\pi A$, tutte e due le disuguaglianze sono uguaglianze. Dalla prima, $A = \pi r^2$, quindi $L = 2\pi r$ e $r = L/2\pi$. Per l'@eq:gpc-schmidt, la funzione continua $r - (x, -\bar y) \cdot (y', x')$, che è $\ge 0$, ha integrale $0$ su ogni tratto, quindi è $0$. L'uguaglianza nella disuguaglianza di Cauchy-Schwarz dà $(x, -\bar y) = r\,(y', x')$, e in particolare $x = r\,y'$. Lo stesso ragionamento funziona in coordinate ruotate, e $r = L/2\pi$ non dipende dalla direzione. Prendiamo le coordinate $(X, Y) = (y, -x)$, ruotate di $-\pi/2$. La rotazione è propria, quindi la curva è ancora orientata positivamente. Le sue due rette sono $X = c \pm r$ per una costante $c$, e il risultato $X - c = r\,dY/ds$ diventa $y - c = -r\,x'$. Allora
$$ x^2 + (y - c)^2 = r^2\big( y'^2 + x'^2 \big) = r^2 , $$
quindi $\boldsymbol{\beta}$ sta su una circonferenza. Poiché è semplice e chiusa, la percorre una volta. Viceversa, la circonferenza di raggio $r$ ha $L^2 = 4\pi^2 r^2 = 4\pi A$.
:::

::: figure fig:gpc-schmidt {fig=g3-gpc-schmidt width=0.7}
La circonferenza di confronto di Schmidt. La curva sta tra le rette $x = \pm r$ e le tocca tutte e due. La circonferenza di raggio $r$ tocca le stesse rette. Il punto $\bar{\boldsymbol{\alpha}}(s)$ della circonferenza ha la stessa prima coordinata di $\boldsymbol{\beta}(s)$, nella metà superiore mentre $\boldsymbol{\beta}$ va da destra a sinistra.
:::

## Il rapporto isoperimetrico

::: definition def:gpc-isoperimetric-ratio (Rapporto isoperimetrico)
Il [rapporto isoperimetrico]{.idx} di una curva chiusa semplice di lunghezza $L$ che delimita l'area $A$ è $Q = 4\pi A/L^2$.
:::

::: lean def:gpc-isoperimetric-ratio
:::

Il rapporto non cambia per moti rigidi e similitudini. Per il @thm:gpc-isoperimetric, $0 < Q \le 1$, e $Q = 1$ solo per una circonferenza. Quindi $Q$ misura quanto una curva è rotonda. Il quadrato di lato $1$ ha $Q = 4\pi/16 = \pi/4 \approx 0.785$. La disuguaglianza $L^2 \ge 4\pi A$ del @thm:gpc-isoperimetric è la **disuguaglianza isoperimetrica** del piano. La @fig:gpc-polygons mostra i rapporti dei poligoni regolari.

::: proposition prop:gpc-polygons (Poligoni regolari)
Il poligono regolare di $n$ lati ha rapporto isoperimetrico
$$ Q_n = \frac{\pi}{n\tan(\pi/n)} . $$ {#eq:gpc-polygon-ratio}
Il rapporto cresce con $n$ e tende a $1$.
:::

::: proof
Prendiamo il poligono regolare di $n$ lati inscritto nella circonferenza unitaria. È formato da $n$ triangoli con due lati uguali a $1$ e l'angolo compreso di $2\pi/n$. Quindi $A = \frac{n}{2}\sin(2\pi/n) = n\sin(\pi/n)\cos(\pi/n)$, e ogni lato ha lunghezza $2\sin(\pi/n)$, quindi $L = 2n\sin(\pi/n)$. Allora $Q_n = 4\pi n \sin\cos/(4n^2\sin^2) = \pi/(n\tan(\pi/n))$.

Poniamo $x = \pi/n$, così che $Q_n = x/\tan x$ con $0 < x \le \pi/3$. La funzione $g(x) = \tan x/x$ ha derivata $(x - \sin x\cos x)/(x^2\cos^2 x)$, che è positiva poiché $\sin 2x < 2x$. Quindi $g$ cresce, e $Q_n = 1/g(\pi/n)$ cresce con $n$. Per $x \to 0$, $\tan x/x \to 1$.
:::

::: lean prop:gpc-polygons
:::

::: figure fig:gpc-polygons {fig=g3-gpc-polygons width=1.0}
A sinistra: i poligoni regolari con $n = 3, 4, 6, 12$ inscritti nella circonferenza unitaria. A destra: il rapporto $Q_n$ dell'@eq:gpc-polygon-ratio per $3 \le n \le 24$, che si avvicina al valore $1$ del cerchio. Sono indicati i rapporti $0.605$, $0.785$, $0.907$ e $0.977$ dei quattro poligoni a sinistra.
:::

Un poligono è una curva chiusa semplice con angoli, quindi il teorema vale anche per lui. Nella @sec:gpc-numeric un programma calcola il rapporto di migliaia di poligoni casuali, e nessuno supera il poligono regolare con altrettanti lati. Che tra tutti i poligoni di $n$ lati quello regolare abbia il rapporto massimo è un teorema classico, che non dimostriamo.

Esistono molte altre dimostrazioni del @thm:gpc-isoperimetric. Adolf Hurwitz ne diede una nel 1902 con le serie di Fourier [@hurwitz1902]. Scrisse le coordinate di una curva parametrizzata per lunghezza d'arco come serie di Fourier e confrontò i coefficienti nelle formule per $L^2$ e $A$. L'@exr:gpc-wirtinger svolge la sua dimostrazione per le curve le cui coordinate sono polinomi trigonometrici.

::: check chk:gpc-isoperimetric
1. Calcola il rapporto isoperimetrico di un rettangolo con lati $1$ e $2$, e del triangolo equilatero.
2. Una recinzione chiusa di lunghezza $100$ m racchiude un campo. Qual è la massima area possibile?
3. Nella dimostrazione di Schmidt, in che punto si usa che la curva tocca tutte e due le rette $x = \pm r$?
:::
