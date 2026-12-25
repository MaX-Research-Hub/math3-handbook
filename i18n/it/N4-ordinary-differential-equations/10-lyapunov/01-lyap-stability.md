---
title: Equilibri stabili e instabili
source: content/N4-ordinary-differential-equations/10-lyapunov/01-lyap-stability.md
source_hash: "a8f39905"
translator: agent
reviewed_by: ""
---

Un equilibrio è una soluzione che non si muove. La domanda di questo capitolo è che cosa accade alle soluzioni che partono lì vicino. Questa sezione enuncia le definizioni per un sistema generale e mostra con esempi che le due proprietà naturali, restare vicino e tornare indietro, sono diverse. In questo capitolo $\mathbf{f}$ è di classe $C^1$ su un insieme aperto $W \subseteq \mathbb{R}^n$, e $\mathbf{p} \in W$ è un equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ (@eq:exu-autonomous), quindi $\mathbf{f}(\mathbf{p}) = \mathbf{0}$. Scriviamo $\varphi_t$ per il flusso (@def:exu-flow), $\lVert \cdot \rVert$ per la norma euclidea e $B_r = \{ \mathbf{x} : \lVert \mathbf{x} - \mathbf{p} \rVert < r \}$ per la palla aperta di centro $\mathbf{p}$.

## Le definizioni

::: definition def:lyap-stable (Equilibrio stabile)
Il punto $\mathbf{p}$ è un **equilibrio stabile** se per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che ogni $\boldsymbol{\xi} \in B_\delta$ ha una soluzione definita per ogni $t \ge 0$, con
$$ \lVert \varphi_t(\boldsymbol{\xi}) - \mathbf{p} \rVert < \varepsilon \qquad \text{for all } t \ge 0 . $$ {#eq:lyap-stable}
Un equilibrio che non è stabile è un **equilibrio instabile**.
:::

::: lean def:lyap-stable
:::

Alcuni libri dicono «stabile nel senso di Ljapunov». Basta verificare la definizione per $\varepsilon$ piccolo, poiché un $\delta$ che vale per $\varepsilon$ funziona anche per ogni valore maggiore. Instabile significa la negazione: esiste un $\varepsilon > 0$ tale che ogni palla $B_\delta$ contiene un punto la cui soluzione lascia $B_\varepsilon$ in un certo istante $t \ge 0$, oppure cessa di esistere. Basta una soluzione che esce, anche se tutte le altre restano.

::: definition def:lyap-asymptotic (Equilibrio asintoticamente stabile)
Il punto $\mathbf{p}$ è un **equilibrio asintoticamente stabile** se è stabile ed esiste un $\eta > 0$ tale che $\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$ per $t \to \infty$ per ogni $\boldsymbol{\xi} \in B_\eta$.
:::

::: lean def:lyap-asymptotic
:::

La seconda condizione da sola dice che $\mathbf{p}$ attrae i punti vicini. Per un sistema lineare $\mathbf{x}' = A\mathbf{x}$, A1 chiamava stabile il sistema quando ogni soluzione tende a $\mathbf{0}$ (@def:stable). Nel linguaggio di questo capitolo questo significa che $\mathbf{0}$ è un equilibrio asintoticamente stabile. Per il @cor:jor-stability accade esattamente quando ogni autovalore di $A$ ha parte reale negativa.

La @fig:lyap-definitions mostra i tre casi. In ogni pannello la circonferenza tratteggiata ha raggio $\varepsilon$, e il disco colorato ha raggio $\delta$.

::: figure fig:lyap-definitions {fig=n4-lyap-definitions width=1.0}
(a) Il centro $x_1' = x_2$, $x_2' = -4 x_1$: le orbite sono le ellissi $4 x_1^2 + x_2^2 = c$, e una soluzione che parte dal disco di raggio $\delta = \varepsilon/2$ resta nel disco di raggio $\varepsilon$. (b) Il fuoco stabile $x_1' = -\frac14 x_1 + x_2$, $x_2' = -x_1 - \frac14 x_2$: la soluzione resta vicino a $\mathbf{0}$ e vi tende. (c) Il sistema dell'@ex:lyap-attract: ogni orbita tranne quella per l'origine tende all'equilibrio $(1, 0)$, ma l'orbita che parte appena sopra compie un giro completo attorno alla circonferenza.
:::

## Esempi lineari

::: example ex:lyap-linear-cases (Sistemi lineari piani)
Sia $\mathbf{x}' = A\mathbf{x}$ con $A$ matrice reale $2 \times 2$, come nel @thm:lsys-classification.

1. Se entrambi gli autovalori hanno parte reale negativa (un nodo o un fuoco stabile), allora $\mathbf{0}$ è asintoticamente stabile. La maggiorazione $\lVert e^{tA} \rVert \le M$ per $t \ge 0$ dà la stabilità con $\delta = \varepsilon / M$.
2. Se $A$ ha gli autovalori $\pm i\omega$ con $\omega > 0$ (un centro), le orbite sono ellissi attorno a $\mathbf{0}$. Le soluzioni sono limitate da una costante volta il valore iniziale, quindi $\mathbf{0}$ è stabile. Nessuna soluzione diversa da $\mathbf{0}$ tende a $\mathbf{0}$, quindi non è asintoticamente stabile.
3. Se un autovalore $\lambda$ è reale e positivo, con autovettore $\mathbf{v}$, allora $\varphi_t(s\mathbf{v}) = s e^{\lambda t} \mathbf{v}$ lascia ogni palla, per quanto piccolo sia $s \ne 0$. Quindi $\mathbf{0}$ è instabile. Questo comprende il punto di sella e il nodo instabile.
:::

Per un sistema non lineare il Capitolo 9 confronta $\mathbf{f}$ vicino a $\mathbf{p}$ con la sua linearizzazione $A = D\mathbf{f}(\mathbf{p})$. Il suo teorema sugli equilibri attrattivi dice che $\mathbf{p}$ è asintoticamente stabile quando ogni autovalore di $A$ ha parte reale negativa. Quando un autovalore ha parte reale positiva, $\mathbf{p}$ è instabile. Quando gli autovalori stanno sull'asse immaginario, la linearizzazione non decide. Per esempio, $x' = -x^3$ e $x' = x^3$ hanno la stessa linearizzazione $x' = 0$ in $0$. La retta di fase mostra che $0$ è asintoticamente stabile per la prima equazione e instabile per la seconda. Le funzioni di Ljapunov decidono questi casi nel piano e in $\mathbb{R}^n$, dove non esiste una retta di fase.

## Attrarre non basta

In una dimensione un equilibrio che attrae tutti i punti vicini è stabile. Nel piano non è così.

::: example ex:lyap-attract (Attrattivo ma non stabile)
Su $W = \mathbb{R}^2 \setminus \{\mathbf{0}\}$ prendiamo il sistema che in coordinate polari si scrive
$$ r' = r (1 - r) , \qquad \theta' = \sin^2 (\theta / 2) . $$ {#eq:lyap-attract}
Nelle coordinate $x_1 = r\cos\theta$, $x_2 = r\sin\theta$ è $x_1' = (1 - r) x_1 - \frac12 (r - x_1) x_2 / r$, $x_2' = (1 - r) x_2 + \frac12 (r - x_1) x_1 / r$, poiché $\sin^2(\theta/2) = \frac12 (1 - \cos\theta)$. Il membro di destra è di classe $C^1$ su $W$. Il suo unico equilibrio è $\mathbf{p} = (1, 0)$, dove $r = 1$ e $\theta = 0$.

Ogni soluzione tende a $\mathbf{p}$. Il raggio risolve $r' = r(1 - r)$, quindi $r(t) \to 1$ se $r(0) > 0$. L'angolo ha $\theta' \ge 0$, e gli equilibri dell'equazione dell'angolo sono i multipli di $2\pi$. Se $\theta(0) \in (0, 2\pi)$, l'angolo cresce fino a $2\pi$ per il @thm:foe-phase-line, e se $\theta(0) = 0$ resta $0$. In entrambi i casi $\varphi_t(\boldsymbol{\xi}) \to (1, 0)$.

Ma $\mathbf{p}$ non è stabile. Prendiamo $\varepsilon = 1$ e un qualsiasi $\delta > 0$, e partiamo da $r = 1$ con un angolo piccolo $\theta(0) \in (0, \delta)$. La soluzione resta sulla circonferenza goniometrica e il suo angolo cresce da $\theta(0)$ a $2\pi$. Lungo il cammino passa per l'angolo $\pi$, cioè per il punto $(-1, 0)$, alla distanza $2$ da $\mathbf{p}$.
:::

Il pannello (c) della @fig:lyap-definitions mostra questo flusso. Vinograd diede un esempio dello stesso tipo su tutto il piano, con l'origine come unico equilibrio. Esempi come questi mostrano che una dimostrazione di stabilità asintotica deve dimostrare anche la stabilità.

::: check chk:lyap-stability
1. $0$ è un equilibrio stabile di $x' = 0$? È asintoticamente stabile?
2. Dimostra che $0$ è un equilibrio instabile di $x' = x^2$, benché ogni soluzione che parte da un punto $\xi < 0$ tenda a $0$.
3. Per quali valori reali di $a$ l'origine $\mathbf{0}$ è un equilibrio stabile di $x_1' = a x_1$, $x_2' = -x_2$? Per quali $a$ è asintoticamente stabile?
:::
