---
title: Geodetiche e curve più brevi
source: content/G3-curves-and-surfaces/08-geodesics/06-geo-shortest.md
source_hash: "f26c9cfc"
translator: agent
reviewed_by: ""
---

Un segmento rettilineo è la curva più breve tra i suoi estremi. Su una superficie le geodetiche hanno questo ruolo, ma solo localmente: l'arco lungo di una circonferenza massima è una geodetica e non la curva più breve. In questa sezione dimostriamo le due parti dell'enunciato. Una geodetica radiale in un intorno normale è più breve di ogni altra curva con gli stessi estremi, e una curva più breve, percorsa a velocità costante, è una geodetica.

Ammettiamo curve con punti angolosi. Una curva $\boldsymbol{\alpha} \colon [a, b] \to S$ è liscia a tratti se è continua ed esistono punti $a = t_0 < t_1 < \dots < t_k = b$ tali che $\boldsymbol{\alpha}$ è liscia su ogni $[t_{i-1}, t_i]$. La sua lunghezza è la somma delle lunghezze dei tratti, come nella @def:ffm-length.

## Distanza su una superficie

::: definition def:geo-distance (Distanza intrinseca)
Sia $S$ una superficie connessa. La **distanza intrinseca** $d(\mathbf{p}, \mathbf{q})$ tra due punti di $S$ è l'estremo inferiore delle lunghezze delle curve lisce a tratti su $S$ da $\mathbf{p}$ a $\mathbf{q}$.
:::

::: lean def:geo-distance
:::

Ogni curva su $S$ è una curva nello spazio, quindi $d(\mathbf{p}, \mathbf{q}) \ge \lVert \mathbf{p} - \mathbf{q} \rVert$. La distanza dipende solo dalla prima forma fondamentale, quindi un'isometria locale non la aumenta e un'isometria la conserva. L'estremo inferiore può non essere raggiunto. Sul piano privato dell'origine, i punti $(-1, 0)$ e $(1, 0)$ hanno distanza $2$, e ogni curva che li congiunge su questa superficie è più lunga di $2$.

::: theorem thm:geo-locally-shortest (Le geodetiche radiali sono le curve più brevi)
Sia $V$ un intorno normale di $\mathbf{p}$ di raggio $\varepsilon$, e sia $\mathbf{q} = \exp_{\mathbf{p}}(\mathbf{w})$ con $0 < \lVert \mathbf{w} \rVert = r < \varepsilon$. La geodetica radiale $\boldsymbol{\gamma}(t) = \exp_{\mathbf{p}}(t\mathbf{w}/r)$, $0 \le t \le r$, da $\mathbf{p}$ a $\mathbf{q}$ ha lunghezza $r$. Ogni curva liscia a tratti su $S$ da $\mathbf{p}$ a $\mathbf{q}$ ha lunghezza almeno $r$. Se la lunghezza è $r$, la curva percorre $\boldsymbol{\gamma}$ e il suo parametro è una funzione monotona del parametro di $\boldsymbol{\gamma}$. In particolare $d(\mathbf{p}, \mathbf{q}) = r$.
:::

::: proof
Su $V$ sia $\rho(\mathbf{y}) = \lVert \exp_{\mathbf{p}}^{-1}(\mathbf{y}) \rVert$. È continua su $V$ e liscia su $V \setminus \{\mathbf{p}\}$, dove è la coordinata $\rho$ di ogni carta in coordinate polari geodetiche. Sia $\boldsymbol{\alpha} \colon [a, b] \to S$ liscia a tratti con $\boldsymbol{\alpha}(a) = \mathbf{p}$ e $\boldsymbol{\alpha}(b) = \mathbf{q}$.

Supponiamo prima che $\boldsymbol{\alpha}$ stia in $V$. Sia $a_0$ l'ultimo istante tale che $\boldsymbol{\alpha}(a_0) = \mathbf{p}$. Su $(a_0, b]$ il punto $\boldsymbol{\alpha}(t)$ sta nell'immagine di una carta in coordinate polari e, su ogni tratto, $\boldsymbol{\alpha}' = \rho'\,\mathbf{x}_\rho + \theta'\,\mathbf{x}_\theta$, con $\rho' = (\rho \circ \boldsymbol{\alpha})'$. Per il @thm:geo-gauss-lemma i vettori $\mathbf{x}_\rho$ e $\mathbf{x}_\theta$ sono ortogonali e $\lVert \mathbf{x}_\rho \rVert = 1$, quindi
$$ \lVert \boldsymbol{\alpha}' \rVert = \sqrt{\rho'^2 + G\,\theta'^2} \ge \lvert \rho' \rvert \ge \rho' . $$ {#eq:geo-radial-bound}
Per $a_0 < c < b$ la lunghezza di $\boldsymbol{\alpha}$ su $[c, b]$ è almeno $\int_c^b \rho'\,dt = r - \rho(\boldsymbol{\alpha}(c))$. Per $c \to a_0$ vale $\rho(\boldsymbol{\alpha}(c)) \to 0$, quindi la lunghezza di $\boldsymbol{\alpha}$ è almeno $r$.

Se la lunghezza è $r$, allora tutte le disuguaglianze sono uguaglianze. La curva ha lunghezza $0$ su $[a, a_0]$, quindi resta ferma in $\mathbf{p}$. Su $(a_0, b]$ vale $\theta' = 0$ poiché $G > 0$, e $\rho' \ge 0$. Quindi $\theta$ è costante, e la curva esce lungo una geodetica radiale con $\rho$ crescente, che deve essere quella che termina in $\mathbf{q}$.

Ora supponiamo che $\boldsymbol{\alpha}$ esca da $V$, e sia $r < r' < \varepsilon$. L'insieme $\exp_{\mathbf{p}}(\overline{B}_{r'}(\mathbf{0}))$ è compatto, quindi è chiuso in $S$, e contiene l'insieme aperto $\exp_{\mathbf{p}}(B_{r'}(\mathbf{0}))$. Sia $t_1$ il primo istante tale che $\boldsymbol{\alpha}(t_1) \notin \exp_{\mathbf{p}}(B_{r'}(\mathbf{0}))$. Allora $\boldsymbol{\alpha}(t_1)$ appartiene alla circonferenza geodetica di raggio $r'$, e per il primo caso la parte di $\boldsymbol{\alpha}$ su $[a, t_1]$ ha lunghezza almeno $r' > r$.
:::

Quindi una geodetica è la curva più breve tra due suoi punti sufficientemente vicini. Sulla sfera ogni $\varepsilon \le \pi$ dà un intorno normale, quindi l'arco minore di una circonferenza massima tra due punti a distanza $r < \pi$ è l'unica curva più breve che li congiunge, a meno del parametro. L'@exr:geo-sphere-shortest lo dimostra in un altro modo.

## La prima variazione

Per dimostrare il viceversa deformiamo una curva e calcoliamo come cambia la sua lunghezza. Sia $\boldsymbol{\alpha} \colon [a, b] \to S$ liscia a tratti, liscia su ogni $[t_{i-1}, t_i]$, con $\boldsymbol{\alpha}(a) = \mathbf{p}$ e $\boldsymbol{\alpha}(b) = \mathbf{q}$. Una variazione di $\boldsymbol{\alpha}$ a estremi fissi è un'applicazione continua $\mathbf{H} \colon [a, b] \times (-\delta, \delta) \to S$ liscia su ogni $[t_{i-1}, t_i] \times (-\delta, \delta)$, con $\mathbf{H}(t, 0) = \boldsymbol{\alpha}(t)$, $\mathbf{H}(a, s) = \mathbf{p}$ e $\mathbf{H}(b, s) = \mathbf{q}$. Il suo campo di variazione è $\mathbf{W}(t) = \mathbf{H}_s(t, 0)$, un campo tangente liscio a tratti lungo $\boldsymbol{\alpha}$ con $\mathbf{W}(a) = \mathbf{W}(b) = \mathbf{0}$. Sia $L(s)$ la lunghezza della curva $t \mapsto \mathbf{H}(t, s)$. In un punto angoloso $t_i$ scriviamo $\Delta\boldsymbol{\alpha}'(t_i) = \boldsymbol{\alpha}'(t_i^+) - \boldsymbol{\alpha}'(t_i^-)$ per il salto della velocità.

::: definition def:geo-energy (Energia di una curva)
L'**energia** di una curva liscia a tratti $\boldsymbol{\alpha} \colon [a, b] \to S$ è
$$ \mathcal{E}(\boldsymbol{\alpha}) = \frac12 \int_a^b \lVert \boldsymbol{\alpha}'(t) \rVert^2\,dt . $$ {#eq:geo-energy}
:::

::: lean def:geo-energy
:::

Per la disuguaglianza di Cauchy-Schwarz vale $L(\boldsymbol{\alpha})^2 \le 2(b - a)\,\mathcal{E}(\boldsymbol{\alpha})$, con uguaglianza esattamente quando la velocità è costante (@exr:geo-energy-length). L'energia, a differenza della lunghezza, dipende dal parametro, e ha il vantaggio che la sua funzione integranda non contiene radici. La usiamo negli esercizi. Qui calcoliamo la prima variazione della lunghezza stessa.

::: theorem thm:geo-first-variation (Prima variazione della lunghezza)
Sia $\boldsymbol{\alpha}$ a velocità costante $c > 0$ su ogni tratto, e sia $\mathbf{H}$ una variazione a estremi fissi con campo di variazione $\mathbf{W}$. Allora $L$ è derivabile in $0$, e
$$ L'(0) = -\frac{1}{c} \Big( \int_a^b \Big\langle \frac{D\boldsymbol{\alpha}'}{dt}, \mathbf{W} \Big\rangle\,dt + \sum_{i=1}^{k-1} \big\langle \mathbf{W}(t_i), \Delta\boldsymbol{\alpha}'(t_i) \big\rangle \Big) . $$ {#eq:geo-first-variation}
Questa formula è la **prima variazione della lunghezza**.
:::

::: proof
Su ogni rettangolo $[t_{i-1}, t_i] \times (-\delta, \delta)$ l'applicazione $\mathbf{H}$ è liscia e $\lVert \mathbf{H}_t(t, 0) \rVert = c > 0$. Per compattezza, $\mathbf{H}_t \ne \mathbf{0}$ per $\lvert s \rvert$ piccolo, quindi $\lVert \mathbf{H}_t \rVert$ è liscia lì, e possiamo derivare sotto il segno di integrale. Poiché $\mathbf{H}_{ts} = \mathbf{H}_{st}$ e $\mathbf{H}_t$ è tangente,
$$ \frac{\partial}{\partial s} \lVert \mathbf{H}_t \rVert = \frac{\langle \mathbf{H}_{st}, \mathbf{H}_t \rangle}{\lVert \mathbf{H}_t \rVert} = \frac{1}{\lVert \mathbf{H}_t \rVert} \Big\langle \frac{D\mathbf{H}_s}{\partial t}, \mathbf{H}_t \Big\rangle , $$
dove $D/\partial t$ è la derivata covariante lungo le curve $s = \text{cost}$. Per $s = 0$ questo dà $\frac1c \langle D\mathbf{W}/dt, \boldsymbol{\alpha}' \rangle$, e per l'@eq:geo-covariant-rules
$$ \Big\langle \frac{D\mathbf{W}}{dt}, \boldsymbol{\alpha}' \Big\rangle = \frac{d}{dt} \langle \mathbf{W}, \boldsymbol{\alpha}' \rangle - \Big\langle \mathbf{W}, \frac{D\boldsymbol{\alpha}'}{dt} \Big\rangle . $$
Integriamo su ogni tratto e sommiamo. Il primo termine dà $\sum_{i=1}^{k} \big( \langle \mathbf{W}(t_i), \boldsymbol{\alpha}'(t_i^-) \rangle - \langle \mathbf{W}(t_{i-1}), \boldsymbol{\alpha}'(t_{i-1}^+) \rangle \big)$. Poiché $\mathbf{W}(t_0) = \mathbf{W}(t_k) = \mathbf{0}$, questa somma è $-\sum_{i=1}^{k-1} \langle \mathbf{W}(t_i), \Delta\boldsymbol{\alpha}'(t_i) \rangle$.
:::

Ogni campo tangente è il campo di variazione di una variazione. Sia $\mathbf{W}$ un campo tangente liscio a tratti lungo $\boldsymbol{\alpha}$ con $\mathbf{W}(a) = \mathbf{W}(b) = \mathbf{0}$, e poniamo
$$ \mathbf{H}(t, s) = \exp_{\boldsymbol{\alpha}(t)}\big(s\,\mathbf{W}(t)\big) . $$ {#eq:geo-variation-exp}
Il compatto $\boldsymbol{\alpha}([a, b])$ è coperto da un numero finito degli insiemi $V$ della parte 3 del @thm:geo-existence, quindi esiste un $\delta > 0$ per cui $\mathbf{H}$ è definita e liscia su ogni rettangolo. Soddisfa $\mathbf{H}(t, 0) = \boldsymbol{\alpha}(t)$, ha estremi fissi e $\mathbf{H}_s(t, 0) = \mathbf{W}(t)$ per il @thm:geo-exp-diffeo.

::: proposition prop:geo-shortest-is-geodesic (Le curve più brevi sono geodetiche)
Sia $\boldsymbol{\alpha} \colon [a, b] \to S$ una curva liscia a tratti a velocità costante da $\mathbf{p}$ a $\mathbf{q}$, di lunghezza $d(\mathbf{p}, \mathbf{q})$. Allora $\boldsymbol{\alpha}$ è liscia ed è una geodetica.
:::

::: proof
Se $\mathbf{p} = \mathbf{q}$, allora $\boldsymbol{\alpha}$ ha lunghezza $0$ ed è costante. Altrimenti la velocità $c$ è positiva. Per ogni variazione a estremi fissi, $L(s) \ge d(\mathbf{p}, \mathbf{q}) = L(0)$, quindi $L$ ha un minimo in $0$ e $L'(0) = 0$.

Sia $f \colon [a, b] \to \mathbb{R}$ liscia, positiva su ogni $(t_{i-1}, t_i)$ e nulla in ogni $t_i$, per esempio $f(t) = \prod_i (t - t_i)^2$. Prendiamo la variazione dell'@eq:geo-variation-exp con $\mathbf{W} = f\,D\boldsymbol{\alpha}'/dt$. Il suo campo si annulla in tutti i $t_i$, e l'@eq:geo-first-variation dà $\int_a^b f\,\lVert D\boldsymbol{\alpha}'/dt \rVert^2\,dt = 0$. Quindi $D\boldsymbol{\alpha}'/dt = \mathbf{0}$ su ogni tratto, e ogni tratto è una geodetica.

Ora fissiamo un punto angoloso $t_j$. Sia $\mathbf{P}$ il campo parallelo lungo $\boldsymbol{\alpha}$ vicino a $t_j$ con $\mathbf{P}(t_j) = \Delta\boldsymbol{\alpha}'(t_j)$, e sia $g$ una funzione liscia con $g(t_j) = 1$ che si annulla fuori di un piccolo intorno di $t_j$ che non contiene altri $t_i$. Con $\mathbf{W} = g\,\mathbf{P}$, l'integrale nell'@eq:geo-first-variation è $0$ per il primo passaggio, e la somma è $\lVert \Delta\boldsymbol{\alpha}'(t_j) \rVert^2$. Quindi $\boldsymbol{\alpha}'$ non ha salti in $t_j$. I due tratti in $t_j$ sono geodetiche con lo stesso punto e la stessa velocità in $t_j$, quindi per il @thm:geo-existence sono parti di un'unica geodetica.
:::

La condizione di velocità costante non costa nulla: possiamo riparametrizzare una curva più breve per lunghezza d'arco, e la sua lunghezza non cambia. Quindi ogni curva più breve percorre una geodetica. Una curva più breve potrebbe non esistere, come mostra il piano privato di un punto, e potrebbe non essere unica, come mostrano due punti antipodali della sfera. Il teorema di Hopf-Rinow, in G8, dà una condizione di esistenza: se ogni geodetica è definita per ogni $t$, allora due punti qualsiasi sono uniti da una geodetica che è la curva più breve.

::: check chk:geo-shortest
1. Sulla sfera unitaria, quanto vale $d(\mathbf{p}, -\mathbf{p})$? Quante curve più brevi congiungono $\mathbf{p}$ e $-\mathbf{p}$?
2. Una curva del piano ha velocità $1$ su $[0, 1]$ e $2$ su $[1, 2]$. Calcola la sua lunghezza e la sua energia, e confronta $L^2$ con $2(b - a)\mathcal{E}$.
3. Perché il @thm:geo-first-variation richiede che gli estremi della variazione siano fissi?
:::
