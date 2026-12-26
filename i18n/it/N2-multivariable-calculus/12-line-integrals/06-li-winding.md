---
title: Il campo angolare e il numero di avvolgimento
source: content/N2-multivariable-calculus/12-line-integrals/06-li-winding.md
source_hash: "81311701"
translator: agent
reviewed_by: ""
---

Il campo angolare nel piano privato dell'origine è chiuso ma non conservativo, quindi il @thm:poincare-lemma richiede una condizione sull'insieme. Il suo integrale di linea lungo una curva chiusa conta quante volte la curva si avvolge attorno all'origine. Questo conteggio, il numero di avvolgimento, è un intero.

## Il campo angolare

::: definition def:angle-field (Campo angolare)
Il **campo angolare** è il campo vettoriale su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$
$$ \mathbf{A}(x, y) = \Big( \frac{-y}{x^2 + y^2}, \ \frac{x}{x^2 + y^2} \Big) . $$ {#eq:li-angle-field}
:::

::: lean def:angle-field
:::

Le sue frecce girano attorno all'origine in senso antiorario e la loro lunghezza è $1/\lVert (x, y) \rVert$, quindi sono lunghe vicino all'origine e corte lontano da essa (@fig:li-angle-field). Il campo è di classe $C^1$ ed è chiuso:
$$ \frac{\partial}{\partial x} \frac{x}{x^2 + y^2} = \frac{y^2 - x^2}{(x^2 + y^2)^2} = \frac{\partial}{\partial y} \frac{-y}{x^2 + y^2} . $$
Sulla circonferenza di raggio $\rho$ centrata nell'origine, $\boldsymbol{\gamma}(t) = (\rho\cos t, \rho\sin t)$ con $0 \le t \le 2\pi$, si ha $\mathbf{A}(\boldsymbol{\gamma}(t)) = \frac{1}{\rho}(-\sin t, \cos t)$ e $\boldsymbol{\gamma}'(t) = \rho(-\sin t, \cos t)$. Il prodotto scalare è 1, quindi
$$ \oint_{\boldsymbol{\gamma}} \mathbf{A} \cdot d\mathbf{r} = 2\pi , $$ {#eq:li-angle-circle}
per ogni raggio $\rho$.

::: figure fig:li-angle-field {fig=n2-angle-field width=0.6}
Il campo angolare $\mathbf{A}$ nel piano privato dell'origine. Le frecce sono disegnate più corte della loro lunghezza reale vicino all'origine. La circonferenza $C$ si avvolge una volta attorno all'origine in senso antiorario, e $\oint_C \mathbf{A} \cdot d\mathbf{r} = 2\pi$. Il piccolo laccio tratteggiato $L$ non si avvolge attorno all'origine, e $\oint_L \mathbf{A} \cdot d\mathbf{r} = 0$.
:::

::: proposition prop:angle-form-not-exact (Il campo angolare è chiuso ma non conservativo)
Il campo angolare $\mathbf{A}$ è un campo chiuso su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$, ma non è conservativo lì.
:::

::: proof
Abbiamo mostrato sopra che $\mathbf{A}$ è chiuso. Se $\mathbf{A}$ fosse conservativo, il suo integrale di linea lungo ogni curva chiusa sarebbe 0 per il @thm:gradient-theorem. Per l'@eq:li-angle-circle il suo integrale di linea lungo la circonferenza unitaria è $2\pi$.
:::

::: lean prop:angle-form-not-exact
:::

Quindi il @thm:poincare-lemma non vale su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$. Su un insieme senza il buco il campo ha un potenziale, l'angolo in coordinate polari, il che spiega il nome del campo.

::: proposition prop:li-angle-potential (L'angolo è un potenziale) {lean="none: the proof needs the derivative of the angle on the plane without the negative x-axis, and it is long"}
Sia $U = \mathbb{R}^2 \setminus \{(x, 0) : x \le 0\}$ il piano privato del semiasse $x$ negativo e dell'origine. Ogni punto di $U$ è della forma $(r\cos\theta, r\sin\theta)$ con $r > 0$ e un unico $\theta \in (-\pi, \pi)$. La funzione $\theta \colon U \to (-\pi, \pi)$ è di classe $C^1$ e $\nabla \theta = \mathbf{A}$ su $U$.
:::

::: proof
L'insieme $U$ è aperto e stellato rispetto a $(1, 0)$. Infatti un segmento da $(1, 0)$ a un punto di $U$ può incontrare l'asse $x$ solo nel punto iniziale, oppure sta sul semiasse $x$ positivo. Per il @thm:poincare-lemma, $\mathbf{A}$ ha un potenziale $f$ su $U$, e possiamo scegliere $f(1, 0) = 0$. Per il @thm:conservative-iff-path-independent possiamo calcolare $f(r\cos\theta, r\sin\theta)$ lungo qualsiasi curva in $U$ da $(1, 0)$. Si percorre l'asse $x$ da $(1, 0)$ a $(r, 0)$, dove $\mathbf{A} = (0, 1/x)$ è ortogonale al cammino, quindi l'integrale è 0. Poi si percorre l'arco $(r\cos s, r\sin s)$ da $s = 0$ a $s = \theta$, che resta in $U$ poiché $|\theta| < \pi$. Sull'arco l'integrando è 1, come nell'@eq:li-angle-circle, quindi questo integrale è $\theta$. Dunque $f = \theta$, e $\theta$ è di classe $C^1$ con $\nabla \theta = \mathbf{A}$.
:::

Lo stesso ragionamento funziona nel piano privato di qualsiasi semiretta chiusa uscente dall'origine, misurando l'angolo in un opportuno intervallo di lunghezza $2\pi$. Quindi vicino a ogni punto di $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ il campo angolare è il gradiente di una funzione angolo.

## Il numero di avvolgimento

Per un punto $\mathbf{p} \in \mathbb{R}^2$ sia $\mathbf{A}_{\mathbf{p}}(\mathbf{x}) = \mathbf{A}(\mathbf{x} - \mathbf{p})$ il campo angolare traslato nel centro $\mathbf{p}$.

::: definition def:winding-number (Numero di avvolgimento)
Sia $\boldsymbol{\gamma}$ una curva chiusa liscia a tratti in $\mathbb{R}^2$ e sia $\mathbf{p}$ un punto che non appartiene alla sua immagine. Il **numero di avvolgimento** di $\boldsymbol{\gamma}$ attorno a $\mathbf{p}$ è
$$ w(\boldsymbol{\gamma}, \mathbf{p}) = \frac{1}{2\pi} \oint_{\boldsymbol{\gamma}} \mathbf{A}_{\mathbf{p}} \cdot d\mathbf{r} = \frac{1}{2\pi} \oint_{\boldsymbol{\gamma}} \frac{-(y - p_2) \, dx + (x - p_1) \, dy}{(x - p_1)^2 + (y - p_2)^2} . $$ {#eq:li-winding}
:::

::: lean def:winding-number
:::

Per l'@eq:li-angle-circle la circonferenza centrata in $\mathbf{p}$, percorsa una volta in senso antiorario, ha numero di avvolgimento 1 rispetto a $\mathbf{p}$. Percorsa $n$ volte, ha numero di avvolgimento $n$. Percorsa in senso orario, ha numero di avvolgimento $-1$, per il @thm:line-integral-reparametrization. La @fig:li-winding-number mostra una curva con tre numeri di avvolgimento diversi.

::: figure fig:li-winding-number {fig=n2-winding-number width=0.7}
La limaçon $\boldsymbol{\gamma}(t) = (r\cos t, r\sin t)$ con $r = \frac12 + \cos t$, $0 \le t \le 2\pi$. Si avvolge due volte attorno al punto $\mathbf{p}_1$ nel suo piccolo laccio interno, una volta attorno al punto $\mathbf{p}_2$ tra i due lacci, e non si avvolge attorno al punto $\mathbf{p}_3$ all'esterno. I numeri accanto ai punti sono i numeri di avvolgimento $w(\boldsymbol{\gamma}, \mathbf{p}_i)$.
:::

::: theorem thm:winding-integer (Il numero di avvolgimento è un intero) {lean="none: the proof needs a continuous choice of the angle along the curve, and it is long"}
Sia $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$ una curva chiusa liscia a tratti e sia $\mathbf{p}$ un punto che non appartiene alla sua immagine. Allora $w(\boldsymbol{\gamma}, \mathbf{p})$ è un intero.
:::

::: proof
Dopo una traslazione possiamo supporre $\mathbf{p} = \mathbf{0}$. Sia $r(t) = \lVert \boldsymbol{\gamma}(t) \rVert$, che è positivo. Scegliamo un angolo $\theta_0$ del punto iniziale, in modo che $\boldsymbol{\gamma}(a) = r(a)(\cos\theta_0, \sin\theta_0)$, e poniamo
$$ \theta(t) = \theta_0 + \int_a^t \mathbf{A}(\boldsymbol{\gamma}(s)) \cdot \boldsymbol{\gamma}'(s) \, ds . $$
Allora $\theta$ è continua e su ogni tratto liscio $\theta' = \mathbf{A}(\boldsymbol{\gamma}) \cdot \boldsymbol{\gamma}'$. Mostriamo che $\theta(t)$ è un angolo di $\boldsymbol{\gamma}(t)$ per ogni $t$.

Sia $J(x, y) = (-y, x)$ la rotazione di un angolo retto e sia $R(\varphi)$ la rotazione di angolo $\varphi$. Allora $\frac{d}{d\varphi} R(\varphi) = R(\varphi) J$ e $R(\varphi)$ commuta con $J$. Scriviamo $\boldsymbol{\gamma} = (x, y)$. I due vettori $\boldsymbol{\gamma}$ e $J\boldsymbol{\gamma}$ sono ortogonali di lunghezza $r$, quindi su ogni tratto liscio
$$ \boldsymbol{\gamma}' = \frac{\boldsymbol{\gamma}' \cdot \boldsymbol{\gamma}}{r^2} \, \boldsymbol{\gamma} + \frac{\boldsymbol{\gamma}' \cdot J\boldsymbol{\gamma}}{r^2} \, J\boldsymbol{\gamma} = \frac{r'}{r} \, \boldsymbol{\gamma} + \theta' \, J\boldsymbol{\gamma} . $$
Qui $\boldsymbol{\gamma}' \cdot \boldsymbol{\gamma} = r r'$, poiché $r^2 = \boldsymbol{\gamma} \cdot \boldsymbol{\gamma}$, e $\boldsymbol{\gamma}' \cdot J\boldsymbol{\gamma} / r^2 = (-y x' + x y') / r^2 = \mathbf{A}(\boldsymbol{\gamma}) \cdot \boldsymbol{\gamma}' = \theta'$.

Ora poniamo $\mathbf{q}(t) = R(-\theta(t)) \, \boldsymbol{\gamma}(t) / r(t)$, il punto $\boldsymbol{\gamma}(t)$ ruotato indietro dell'angolo $\theta(t)$ e ridotto alla lunghezza 1. Su ogni tratto liscio, per la regola del prodotto e la regola della catena,
$$ \mathbf{q}' = R(-\theta) \Big( -\theta' \, \frac{J\boldsymbol{\gamma}}{r} + \frac{\boldsymbol{\gamma}'}{r} - \frac{r'}{r^2} \, \boldsymbol{\gamma} \Big) = R(-\theta) \Big( -\theta' \, \frac{J\boldsymbol{\gamma}}{r} + \frac{r'}{r^2} \, \boldsymbol{\gamma} + \theta' \, \frac{J\boldsymbol{\gamma}}{r} - \frac{r'}{r^2} \, \boldsymbol{\gamma} \Big) = \mathbf{0} . $$
Quindi $\mathbf{q}$ è costante su ogni tratto e, essendo continua, è costante su $[a, b]$. Il suo valore in $a$ è $R(-\theta_0)(\cos\theta_0, \sin\theta_0) = (1, 0)$. Dunque $\boldsymbol{\gamma}(t) = r(t)(\cos\theta(t), \sin\theta(t))$ per ogni $t$.

La curva è chiusa, quindi $\boldsymbol{\gamma}(b) = \boldsymbol{\gamma}(a)$ e $(\cos\theta(b), \sin\theta(b)) = (\cos\theta_0, \sin\theta_0)$. Due angoli con lo stesso coseno e lo stesso seno differiscono di un multiplo intero di $2\pi$, quindi $\theta(b) - \theta_0 = 2\pi k$ con $k \in \mathbb{Z}$. Ma $\theta(b) - \theta_0 = \oint_{\boldsymbol{\gamma}} \mathbf{A} \cdot d\mathbf{r}$, quindi $w(\boldsymbol{\gamma}, \mathbf{0}) = k$.
:::

La funzione $\theta$ nella dimostrazione è un angolo continuo lungo la curva. Il numero di avvolgimento è la sua variazione totale divisa per $2\pi$.

::: proposition prop:li-winding-rules (Regole del numero di avvolgimento) {lean="none: the proof of rules 2 and 3 needs a potential of the angle field on a half plane, and it is long"}
Sia $\boldsymbol{\gamma}$ una curva chiusa liscia a tratti in $\mathbb{R}^2$ e sia $\mathbf{p}$ un punto che non appartiene alla sua immagine.

1. $w(-\boldsymbol{\gamma}, \mathbf{p}) = -w(\boldsymbol{\gamma}, \mathbf{p})$.
2. Se l'immagine di $\boldsymbol{\gamma}$ sta in un semipiano aperto che non contiene $\mathbf{p}$, allora $w(\boldsymbol{\gamma}, \mathbf{p}) = 0$.
3. Se l'immagine di $\boldsymbol{\gamma}$ sta in un disco $B(\mathbf{c}, \rho)$ e $\lVert \mathbf{p} - \mathbf{c} \rVert \ge \rho$, allora $w(\boldsymbol{\gamma}, \mathbf{p}) = 0$.
:::

::: proof
Il punto 1 è il @thm:line-integral-reparametrization. Per il punto 2, il campo $\mathbf{A}_{\mathbf{p}}$ è chiuso sul semipiano $H$, poiché $\mathbf{p} \notin H$, e $H$ è convesso. Per il @thm:poincare-lemma è conservativo su $H$, e per il @thm:gradient-theorem il suo integrale di linea lungo la curva chiusa $\boldsymbol{\gamma}$ è 0. Per il punto 3, sia $\mathbf{u} = (\mathbf{p} - \mathbf{c}) / \lVert \mathbf{p} - \mathbf{c} \rVert$. Il semipiano $\{\mathbf{x} : (\mathbf{x} - \mathbf{c}) \cdot \mathbf{u} < \rho\}$ contiene il disco, per la disuguaglianza di Cauchy-Schwarz, e non contiene $\mathbf{p}$, poiché $(\mathbf{p} - \mathbf{c}) \cdot \mathbf{u} = \lVert \mathbf{p} - \mathbf{c} \rVert \ge \rho$. Ora usiamo il punto 2.
:::

Nell'@exr:li-winding-constant dimostri che $w(\boldsymbol{\gamma}, \mathbf{p})$ non cambia quando $\mathbf{p}$ si muove senza attraversare l'immagine. Con il punto 3 questo dimostra che il numero di avvolgimento è 0 per tutti i punti lontani dalla curva. Nell'@exr:li-fta il numero di avvolgimento dà una dimostrazione del teorema fondamentale dell'algebra. Il Capitolo 13 calcola numeri di avvolgimento con il teorema di Green.

Un computer calcola i numeri di avvolgimento a partire da un elenco di punti sulla curva, con la regola dell'@eq:li-polyline della @sec:li-integrals applicata ad $\mathbf{A}_{\mathbf{p}}$. La stima non è esattamente un intero, ma l'errore è piccolo e l'arrotondamento dà il numero di avvolgimento. Per la limaçon con 2000 punti le stime sono $2.000007$, $1.000002$ e $0.000000$ per $\mathbf{p}_1$, $\mathbf{p}_2$ e $\mathbf{p}_3$ (@exr:li-compute).

::: remark rem:li-wire (Un campo nello spazio con un buco)
Il campo $\mathbf{B}(x, y, z) = \frac{1}{x^2 + y^2}(-y, x, 0)$ su $\mathbb{R}^3$ privato dell'asse $z$ è chiuso, per il calcolo fatto per $\mathbf{A}$ e perché le sue componenti non dipendono da $z$. Il suo integrale di linea attorno a una circonferenza centrata sull'asse $z$ è $2\pi$, quindi non è conservativo. A meno di un fattore costante, è il campo magnetico attorno a un lungo filo rettilineo percorso da una corrente elettrica. La legge di Ampère afferma che l'integrale di linea del campo magnetico lungo una curva chiusa è proporzionale alla corrente che attraversa la curva.
:::

::: pitfall pit:li-winding-on-curve
Il numero di avvolgimento $w(\boldsymbol{\gamma}, \mathbf{p})$ è definito solo per punti $\mathbf{p}$ che non appartengono all'immagine. Per un punto sull'immagine l'integrando dell'@eq:li-winding ha un denominatore nullo e l'integrale può non esistere. Un computer con un elenco di punti restituirà comunque un numero, che non significa nulla.
:::

::: check chk:li-winding
1. Qual è il numero di avvolgimento di $(\cos 3t, -\sin 3t)$, $0 \le t \le 2\pi$, attorno all'origine?
2. Sia $\boldsymbol{\gamma}$ il bordo del quadrato $[1, 2] \times [1, 2]$. Quanto vale $w(\boldsymbol{\gamma}, \mathbf{0})$ e quale parte della @prop:li-winding-rules lo dà?
3. $\mathbf{A}$ è conservativo nel semipiano destro $\{x > 0\}$? Se sì, trova un potenziale.
:::
