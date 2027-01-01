---
title: Problemi di Cauchy
source: content/C1-numerical-analysis/10-one-step-methods/01-osm-ivp.md
source_hash: "d8d84733"
translator: agent
reviewed_by: ""
---

N1 ha studiato il [[initial-value-problem|problema di Cauchy]] @eq:ode-ivp per una funzione incognita. In questo capitolo l'incognita è una funzione $y : [t_0, T] \to \mathbb{R}^{n}$, e il problema è
$$ y'(t) = f(t, y(t)), \qquad y(t_0) = y_0 , $$ {#eq:osm-ivp}
con $f : [t_0, T] \times \mathbb{R}^{n} \to \mathbb{R}^{n}$ e $y_0 \in \mathbb{R}^{n}$. Indichiamo la variabile con $t$, per tempo, dove N1 scriveva $x$.

## Esistenza e crescita delle differenze

Fissa una [[norm|norma]] $\lvert \cdot \rvert$ su $\mathbb{R}^{n}$. I programmi usano la norma del massimo. La funzione $f$ soddisfa una [[lipschitz-condition|condizione di Lipschitz]] in $y$ con costante $L$ se
$$ \lvert f(t, y) - f(t, z) \rvert \le L \, \lvert y - z \rvert \quad \text{per ogni } t \in [t_0, T] \text{ e } y, z \in \mathbb{R}^{n} . $$ {#eq:osm-lipschitz}
Se $f$ ha derivate parziali continue in $y$ e la [[jacobian-matrix|matrice jacobiana]] $\partial f / \partial y$ ha norma operatoriale al più $L$ su un insieme convesso, allora vale l'@eq:osm-lipschitz in quell'insieme. Questa è la disuguaglianza del valor medio di N2.

Le dimostrazioni del teorema di Picard e Lindelöf (@thm:picard-lindelof) e della disuguaglianza di Grönwall (@thm:gronwall) usano il valore assoluto solo attraverso la disuguaglianza triangolare, nella forma $\lvert \int g \rvert \le \int \lvert g \rvert$. Questa disuguaglianza vale per una funzione vettoriale $g$ e per qualsiasi norma: vale per le somme di Riemann per la disuguaglianza triangolare, e quindi per l'integrale. Così entrambi i risultati valgono in $\mathbb{R}^{n}$ parola per parola. Se $f$ è continua e soddisfa l'@eq:osm-lipschitz, allora l'@eq:osm-ivp ha esattamente una soluzione su $[t_0, T]$, e due soluzioni $y$ e $z$ soddisfano
$$ \lvert y(t) - z(t) \rvert \le e^{L (t - t_0)} \, \lvert y(t_0) - z(t_0) \rvert . $$ {#eq:osm-growth}
Una differenza nel valore iniziale può crescere del fattore $e^{L(t - t_0)}$, e gli errori di un metodo numerico crescono nello stesso modo. Se la condizione di Lipschitz vale solo su un insieme limitato, la soluzione esiste finché non esce da quell'insieme; i nostri esempi restano in insiemi limitati.

## Equazioni di ordine superiore

Un'equazione di ordine $m$ per un'incognita $u$,
$$ u^{(m)} = g(t, u, u', \dots, u^{(m - 1)}) , $$
diventa un sistema del primo ordine in $\mathbb{R}^{m}$ con incognite $y_1 = u$, $y_2 = u'$, ..., $y_m = u^{(m - 1)}$:
$$ y_1' = y_2, \quad \dots, \quad y_{m - 1}' = y_m, \quad y_m' = g(t, y_1, \dots, y_m) . $$
I valori iniziali sono $u(t_0), u'(t_0), \dots, u^{(m - 1)}(t_0)$. Allo stesso modo un sistema di equazioni del secondo ordine per $d$ incognite diventa un sistema del primo ordine in $\mathbb{R}^{2d}$.

Un sistema non autonomo può anche essere reso [autonomo]{.idx}, cioè libero da $t$ nel secondo membro: aggiungi la componente $y_{n + 1} = t$ con $y_{n + 1}' = 1$. Usiamo questo nella @sec:osm-runge-kutta.

## I problemi di prova

- *Decadimento e crescita.* L'equazione scalare $y' = \lambda y$ ha soluzione $e^{\lambda t} y_0$. Ogni metodo di questo capitolo si riduce su di essa a $y_{n + 1} = R(h\lambda) \, y_n$ con una funzione $R$, e questo dice molto sul metodo. Con $\lambda = 1$ è il problema della @fig:osm-opening.
- *Il pendolo.* L'angolo $u$ di un pendolo soddisfa $u'' = -\sin u$ in unità opportune. Come sistema, $y_1' = y_2$, $y_2' = -\sin y_1$. L'energia $E = \frac{1}{2} y_2^{2} - \cos y_1$ è costante lungo le soluzioni, poiché $E' = y_2 y_2' + \sin y_1 \, y_1' = 0$.
- *Il problema di Keplero.* Un pianeta in $q \in \mathbb{R}^{2}$ attorno a un sole fisso soddisfa $q'' = -q / \lvert q \rvert_2^{3}$. È un sistema in $\mathbb{R}^{4}$, con energia $\frac{1}{2} \lvert q' \rvert_2^{2} - 1 / \lvert q \rvert_2$ e momento angolare $q_1 q_2' - q_2 q_1'$ costanti. Partendo da $q = (1 - e, 0)$ e $q' = (0, \sqrt{(1 + e)/(1 - e)})$, l'orbita è un'ellisse con eccentricità $e$ e periodo $2\pi$.

Il pendolo mostra la prima differenza tra i metodi. Ogni soluzione si muove su una curva di livello chiusa di $E$. La @fig:osm-pendulum mostra il metodo di Eulero e il metodo di Runge-Kutta classico della @sec:osm-runge-kutta, entrambi con passo $0.1$. La soluzione di Eulero si allontana verso l'esterno, la sua energia cresce di $1.2$ in 200 passi, e finisce su una curva di ampiezza molto maggiore.

::: figure fig:osm-pendulum {fig=c1-osm-pendulum width=0.75}
Il pendolo $y_1' = y_2$, $y_2' = -\sin y_1$ da $(1, 0)$ per $0 \le t \le 20$, con passo $h = 0.1$. In grigio: curve di livello dell'energia $E = \frac{1}{2} y_2^{2} - \cos y_1$. In colore: il metodo di Runge-Kutta classico, la cui energia cambia per meno di $10^{-4}$. In nero: il metodo di Eulero, che si allarga a spirale e guadagna $1.2$ di energia.
:::

Il metodo di Eulero non è sbagliato qui. Il suo errore è dell'ordine di $h$ a tempo fisso, come dimostrò N1, e con un passo più piccolo la spirale si allarga meno. Ma l'errore su un intervallo di tempo lungo è grande, e ha una direzione: aggiunge energia. La @sec:osm-long-time torna su questo.

::: check chk:osm-ivp
1. Scrivi $u''' + u u'' = 0$, $u(0) = 0$, $u'(0) = 0$, $u''(0) = 1$ come sistema del primo ordine con il suo valore iniziale.
2. Trova una costante di Lipschitz nella norma del massimo per il sistema del pendolo.
3. Due soluzioni di un sistema con $L = 2$ differiscono di $10^{-8}$ a $t = 0$. Quanto può essere grande la differenza a $t = 5$?
:::
