---
title: Campi vettoriali e linee di flusso
source: content/N2-multivariable-calculus/12-line-integrals/01-li-fields.md
source_hash: "9568a3cc"
translator: agent
reviewed_by: ""
---

Una carta meteorologica mostra il vento con piccole frecce. In ogni luogo la freccia indica la direzione del vento e la sua lunghezza mostra quanto è forte. La carta è una funzione che assegna un vettore a ogni punto di una regione. Le forze di gravità, il flusso dell'acqua in un tubo e il gradiente di una temperatura sono funzioni dello stesso tipo.

## Campi vettoriali

::: definition def:vector-field (Campo vettoriale)
Sia $U$ un insieme aperto di $\mathbb{R}^n$. Un **campo vettoriale** su $U$ è un'applicazione $\mathbf{F} \colon U \to \mathbb{R}^n$. È continuo, o di classe $C^1$, se l'applicazione $\mathbf{F}$ è continua, o di classe $C^1$.
:::

::: lean def:vector-field
:::

Disegniamo un campo vettoriale con le sue frecce: in un punto $\mathbf{p}$ disegniamo il vettore $\mathbf{F}(\mathbf{p})$ con l'origine in $\mathbf{p}$. Le frecce di un campo reale sono spesso troppo lunghe per il disegno, quindi disegniamo $c \, \mathbf{F}(\mathbf{p})$ con un fattore fisso $c > 0$ per tutto il disegno. Nel piano scriviamo $\mathbf{F} = (P, Q)$, con due funzioni $P, Q \colon U \to \mathbb{R}$, e nello spazio $\mathbf{F} = (P, Q, R)$.

::: example ex:li-gallery (Quattro campi del piano)
La @fig:li-gallery mostra quattro campi su $\mathbb{R}^2$.

1. Il campo costante $\mathbf{F} = (1, \frac12)$ ha la stessa freccia in ogni punto, come un vento uniforme.
2. Il campo radiale $\mathbf{F}(x, y) = (x, y)$ punta verso l'esterno, via dall'origine, e la sua lunghezza è la distanza dall'origine.
3. Il campo di rotazione $\mathbf{F}(x, y) = (-y, x)$ è ortogonale al campo radiale, poiché $(-y, x) \cdot (x, y) = 0$, e ha la stessa lunghezza. Le sue frecce ruotano in senso antiorario attorno all'origine, come le velocità dei punti di una ruota che gira.
4. Il campo $\mathbf{F}(x, y) = (x, -y)$ spinge verso l'esterno lungo l'asse $x$ e verso l'interno lungo l'asse $y$. È il gradiente di $f(x, y) = \frac12 (x^2 - y^2)$.
:::

::: figure fig:li-gallery {fig=n2-vector-field-gallery width=1}
Quattro campi vettoriali del piano, ciascuno disegnato con le frecce $0.18 \, \mathbf{F}(\mathbf{p})$ su una griglia di punti $\mathbf{p}$. (a) Un campo costante. (b) Il campo radiale $(x, y)$. (c) Il campo di rotazione $(-y, x)$. (d) Il campo $(x, -y)$. Nell'origine i campi (b), (c) e (d) sono nulli, indicati con un punto.
:::

Il gradiente di una funzione differenziabile $f \colon U \to \mathbb{R}$ è un campo vettoriale $\nabla f$ su $U$. Per il @thm:gradient-steepest le sue frecce puntano nella direzione in cui $f$ cresce più rapidamente, e per la @prop:chain-gradient-level-set sono ortogonali alle curve di livello di $f$. I campi gradiente sono l'oggetto principale della @sec:li-gradient e della @sec:li-conservative.

::: example ex:li-gravity (Il campo di gravità)
Una massa $M$ nell'origine dello spazio attira una massa $m$ nel punto $\mathbf{x} \ne \mathbf{0}$ con la forza
$$ \mathbf{F}(\mathbf{x}) = -\frac{G M m}{\lVert \mathbf{x} \rVert^3} \, \mathbf{x} , $$ {#eq:li-gravity}
dove $G$ è la costante di gravitazione universale. Questo è un campo vettoriale sull'insieme aperto $\mathbb{R}^3 \setminus \{ \mathbf{0} \}$ di classe $C^1$. Le sue frecce puntano verso l'origine e la loro lunghezza $GMm / \lVert \mathbf{x} \rVert^2$ decresce con il quadrato della distanza. Un campo della forma $\mathbf{F}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$ è un campo centrale. Qui $g(r) = -GMm/r^2$.
:::

## Linee di flusso

Getta un tappo di sughero nel fiume. Si muove con la corrente, quindi a ogni istante la sua velocità è il vettore del campo nella sua posizione.

::: definition def:flow-line (Linea di flusso)
Sia $\mathbf{F}$ un campo vettoriale su $U$. Una **linea di flusso** di $\mathbf{F}$ è una curva $\boldsymbol{\gamma} \colon I \to U$ di classe $C^1$ su un intervallo aperto $I$ tale che
$$ \boldsymbol{\gamma}'(t) = \mathbf{F}(\boldsymbol{\gamma}(t)) \quad \text{per ogni } t \in I . $$ {#eq:li-flow-line}
Le linee di flusso sono dette anche curve integrali.
:::

::: lean def:flow-line
:::

Quindi una linea di flusso è una soluzione di un sistema di equazioni differenziali. Nel piano, con $\boldsymbol{\gamma} = (x, y)$, il sistema è $x' = P(x, y)$, $y' = Q(x, y)$.

::: example ex:li-flow-rotation (Linee di flusso del campo di rotazione)
Per $\mathbf{F} = (-y, x)$ il sistema è $x' = -y$, $y' = x$. La curva $\boldsymbol{\gamma}(t) = (r\cos(t + t_0), \, r\sin(t + t_0))$ lo risolve, poiché $x' = -r\sin(t + t_0) = -y$ e $y' = r\cos(t + t_0) = x$. Quindi le linee di flusso sono le circonferenze centrate nell'origine, percorse in senso antiorario con velocità angolare 1, come nella @fig:li-flow-lines (a). Per $r = 0$ la linea di flusso resta nell'origine, dove il campo è nullo.
:::

::: example ex:li-flow-saddle (Linee di flusso di un campo di sella)
Per $\mathbf{F} = (x, -y)$ il sistema è $x' = x$, $y' = -y$, con le soluzioni $x(t) = x_0 e^t$ e $y(t) = y_0 e^{-t}$. Il prodotto $x(t) \, y(t) = x_0 y_0$ è costante, quindi ogni linea di flusso percorre un ramo di un'iperbole $xy = c$, oppure un semiasse quando $c = 0$. I punti entrano lungo l'asse $y$ ed escono lungo l'asse $x$ (@fig:li-flow-lines (b)).
:::

::: figure fig:li-flow-lines {fig=n2-flow-lines width=1}
Linee di flusso di due campi, con le frecce del campo in grigio. (a) Per il campo di rotazione le linee di flusso sono circonferenze, percorse in senso antiorario. (b) Per il campo $(x, -y)$ sono parti delle iperboli $xy = c$ e i quattro semiassi. Le punte delle frecce indicano la direzione del moto. Nell'origine entrambi i campi sono nulli, e la linea di flusso che passa di lì resta ferma.
:::

Le linee di flusso di un campo gradiente $\nabla f$ sono le curve di massima salita di $f$. Lungo una curva di questo tipo, $(f \circ \boldsymbol{\gamma})'(t) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = \lVert \nabla f(\boldsymbol{\gamma}(t)) \rVert^2 \ge 0$ per la regola della catena, quindi $f$ cresce lungo la linea di flusso.

::: remark rem:li-flow-existence (Esistono le linee di flusso?)
Per un campo di classe $C^1$ per ogni punto passa una linea di flusso, e due linee di flusso che passano per lo stesso punto nello stesso istante coincidono. Questo è il teorema di Picard e Lindelöf sulle equazioni differenziali, che è fuori dall'ambito di questo capitolo. Non lo usiamo: in questo capitolo le linee di flusso ci servono per visualizzare un campo, e in ogni esempio le troviamo con una formula.
:::

::: pitfall pit:li-flow-speed
Una linea di flusso ha un'immagine e una velocità. Il campo $2\mathbf{F}$ ha le stesse linee di flusso di $\mathbf{F}$ come insiemi, ma percorse a velocità doppia. Quindi un disegno delle immagini mostra la direzione del campo, ma non la sua lunghezza. Nella @fig:li-flow-lines le frecce del campo mostrano la lunghezza.
:::

::: check chk:li-fields
1. Disegna il campo $\mathbf{F}(x, y) = (y, 0)$ e trova le sue linee di flusso.
2. Dimostra che $\boldsymbol{\gamma}(t) = (e^t, e^{2t})$ è una linea di flusso di $\mathbf{F}(x, y) = (x, 2y)$. Su quale curva sta la sua immagine?
3. Tre dei quattro campi dell'@ex:li-gallery sono gradienti. Trova una funzione per ciascuno di essi.
:::
