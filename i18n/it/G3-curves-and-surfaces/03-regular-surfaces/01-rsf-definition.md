---
title: Superfici regolari
source: content/G3-curves-and-surfaces/03-regular-surfaces/01-rsf-definition.md
source_hash: "eafa8aef"
translator: agent
reviewed_by: ""
---

In N2 abbiamo lavorato con una carta parametrizzata alla volta. Una sfera non è una carta sola. Un'applicazione di un insieme aperto del piano su tutta la sfera non può essere un omeomorfismo, poiché la sfera è compatta mentre l'insieme aperto non lo è. Descriviamo quindi una superficie con molte carte, ognuna delle quali copre un pezzo, e chiediamo che i pezzi si incastrino tra loro. Questa sezione dà la definizione e la verifica sulla sfera in tre modi.

In tutto il capitolo [liscio]{.idx} significa di classe $C^\infty$. Quasi tutti i risultati valgono per la classe $C^3$ con le stesse dimostrazioni, e nei capitoli successivi servono al più derivate terze di una parametrizzazione. Scriviamo $\mathbf{x}$ per una parametrizzazione, come fa do Carmo, e $\mathbf{x}_u$, $\mathbf{x}_v$ per le sue derivate parziali. La lettera $\mathbf{N}$ è la normale unitaria della superficie. In questo capitolo non ha nulla a che fare con la normale principale di una curva.

## Insiemi aperti di una superficie

Sia $S \subseteq \mathbb{R}^3$. Un insieme $A \subseteq S$ è [aperto in $S$]{.idx} quando $A = V \cap S$ per un [[open-set|insieme aperto]] $V$ di $\mathbb{R}^3$. Un'applicazione $\mathbf{f} \colon A \to \mathbb{R}^k$ su un insieme $A \subseteq \mathbb{R}^3$ è continua in $\mathbf{p} \in A$ quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $\lVert \mathbf{f}(\mathbf{q}) - \mathbf{f}(\mathbf{p}) \rVert < \varepsilon$ per ogni $\mathbf{q} \in A$ con $\lVert \mathbf{q} - \mathbf{p} \rVert < \delta$, come nella @def:continuous-rn. Contano solo i punti di $A$. Una biiezione $\mathbf{f} \colon A \to B$ tra insiemi di spazi euclidei è un [omeomorfismo]{.idx} quando $\mathbf{f}$ e $\mathbf{f}^{-1}$ sono continue.

## La definizione

::: definition def:rsf-regular-surface (Superficie regolare)
Un insieme $S \subseteq \mathbb{R}^3$ è una **superficie regolare** quando per ogni $\mathbf{p} \in S$ esistono un insieme aperto $V$ di $\mathbb{R}^3$ con $\mathbf{p} \in V$, un insieme aperto $U$ di $\mathbb{R}^2$ e un'applicazione $\mathbf{x} \colon U \to V \cap S$ suriettiva su $V \cap S$ tali che:

1. $\mathbf{x}$ è liscia come applicazione di $U$ in $\mathbb{R}^3$;
2. $\mathbf{x}$ è un omeomorfismo di $U$ su $V \cap S$;
3. per ogni $\mathbf{q} \in U$ il differenziale $d\mathbf{x}_{\mathbf{q}} \colon \mathbb{R}^2 \to \mathbb{R}^3$ è iniettivo.
:::

::: lean def:rsf-regular-surface
:::

::: definition def:rsf-parametrization (Parametrizzazione e coordinate)
Un'applicazione $\mathbf{x}$ come nella @def:rsf-regular-surface è una **parametrizzazione di superficie** di $S$, o anche una **carta coordinata**. L'insieme aperto $\mathbf{x}(U) = V \cap S$ è un [intorno coordinato]{.idx}, e $(u, v) = \mathbf{x}^{-1}(\mathbf{p})$ sono le coordinate di $\mathbf{p}$. Per un $v_0$ fissato, la curva $u \mapsto \mathbf{x}(u, v_0)$ è una [curva coordinata]{.idx}, e lo è anche $v \mapsto \mathbf{x}(u_0, v)$.
:::

::: lean def:rsf-parametrization
:::

La @fig:rsf-opening mostra un intorno coordinato su un toro. La matrice di $d\mathbf{x}_{\mathbf{q}}$ è la [[jacobian-matrix|matrice jacobiana]] $3 \times 2$ con colonne $\mathbf{x}_u$ e $\mathbf{x}_v$. È iniettiva esattamente quando le colonne sono linearmente indipendenti, cioè quando $\mathbf{x}_u \times \mathbf{x}_v \ne \mathbf{0}$. Quindi la condizione 3 dice che $\mathbf{x}$ è una [[regular-surface-patch|carta di superficie regolare]] nel senso di N2, con la normale $\mathbf{x}_u \times \mathbf{x}_v$ della @def:normal-vector mai $\mathbf{0}$.

Ogni condizione ha un compito. La condizione 1 ci permette di fare analisi su $S$. La condizione 3 assegna a ogni punto un piano tangente, generato da $\mathbf{x}_u$ e $\mathbf{x}_v$. La condizione 2 è meno visibile. Rende $\mathbf{x}$ iniettiva ed esclude le carte che tornano vicino a se stesse. L'applicazione $(\sin 2u, \sin u, v)$ su $(0, 2\pi) \times \mathbb{R}$ è liscia, iniettiva e regolare, e la sua immagine è un cilindro sopra una figura a otto. La sua inversa non è continua nei punti $(0, 0, v)$, che hanno $u = \pi$, poiché vicino a questi punti ci sono punti dell'immagine con $u$ vicino a $0$ oppure a $2\pi$. Nella @sec:rsf-change-of-parameters la condizione 2 rende liscia il passaggio da una carta all'altra.

Per la condizione 2 serve un criterio. Quello che usiamo più spesso è il lemma seguente.

::: lemma lem:rsf-continuous-inverse (Un'inversa continua da un'applicazione continua)
Sia $U \subseteq \mathbb{R}^2$ aperto e sia $\mathbf{x} \colon U \to \mathbb{R}^3$ continua e iniettiva. Supponiamo che esistano un insieme aperto $W$ di $\mathbb{R}^3$ con $\mathbf{x}(U) \subseteq W$ e un'applicazione continua $\mathbf{g} \colon W \to \mathbb{R}^2$ con $\mathbf{g}(\mathbf{x}(\mathbf{q})) = \mathbf{q}$ per ogni $\mathbf{q} \in U$. Allora $\mathbf{x}^{-1} \colon \mathbf{x}(U) \to U$ è continua.
:::

::: proof
Per $\mathbf{p} \in \mathbf{x}(U)$ vale $\mathbf{x}^{-1}(\mathbf{p}) = \mathbf{g}(\mathbf{p})$. Quindi $\mathbf{x}^{-1}$ è la restrizione di $\mathbf{g}$ a $\mathbf{x}(U)$, e la restrizione di un'applicazione continua è continua.
:::

::: lean lem:rsf-continuous-inverse
:::

## La sfera come grafici

Sia $S^2 = \{ (x, y, z) : x^2 + y^2 + z^2 = 1 \}$ la sfera unitaria, e sia $D = \{ (u, v) : u^2 + v^2 < 1 \}$ il disco unitario aperto. Consideriamo
$$ \mathbf{x}_1(u, v) = \big( u, v, \sqrt{1 - u^2 - v^2} \big) , \qquad (u, v) \in D . $$ {#eq:rsf-hemisphere}
La sua immagine è l'emisfero superiore aperto $\{ z > 0 \} \cap S^2$, e $\{ z > 0 \}$ è aperto in $\mathbb{R}^3$. La radice quadrata è liscia dove $1 - u^2 - v^2 > 0$, quindi la condizione 1 vale. L'applicazione $\mathbf{g}(x, y, z) = (x, y)$ è continua su $W = \{ z > 0 \}$ e inverte $\mathbf{x}_1$, quindi la condizione 2 vale per il @lem:rsf-continuous-inverse. Le derivate parziali $\mathbf{x}_u = (1, 0, *)$ e $\mathbf{x}_v = (0, 1, *)$ sono indipendenti, quindi la condizione 3 vale.

Nello stesso modo l'emisfero inferiore $z < 0$ è l'immagine di $(u, v, -\sqrt{1 - u^2 - v^2})$, e gli emisferi $x > 0$, $x < 0$, $y > 0$, $y < 0$ sono grafici sugli altri due piani coordinati. Un punto di $S^2$ ha una coordinata diversa da $0$, quindi sta in uno dei sei emisferi. Quindi $S^2$ è una superficie regolare, coperta da sei carte (@fig:rsf-sphere-charts).

::: figure fig:rsf-sphere-charts {fig=g3-rsf-sphere-charts width=1.0}
Tre dei sei emisferi che coprono la sfera unitaria, ognuno il grafico di una funzione sul disco unitario aperto in un piano coordinato: $z > 0$, $x > 0$ e $y > 0$. Gli altri tre sono le loro immagini speculari.
:::

## Coordinate sferiche

I geografi usano latitudine e longitudine. Sia
$$ \mathbf{x}(\theta, \varphi) = (\cos\varphi\cos\theta, \ \cos\varphi\sin\theta, \ \sin\varphi) , \qquad U = \{ 0 < \theta < 2\pi, \ -\pi/2 < \varphi < \pi/2 \} , $$ {#eq:rsf-spherical}
con la longitudine $\theta$ e la latitudine $\varphi$. Allora $\mathbf{x}_\theta \times \mathbf{x}_\varphi = \cos\varphi\,\mathbf{x}$, che ha lunghezza $\cos\varphi > 0$ su $U$. L'immagine è la sfera senza la semicirconferenza chiusa $C = \{ (x, 0, z) \in S^2 : x \ge 0 \}$, che va dal polo nord al polo sud. Questo insieme è aperto in $S^2$, poiché $C$ è chiuso in $\mathbb{R}^3$.

L'inversa è continua. La latitudine è $\varphi = \arcsin z$. Per la longitudine, un punto fuori da $C$ ha $(x, y) = \rho(\cos\theta, \sin\theta)$ con $\rho > 0$, e $\theta \in (0, 2\pi)$ è l'angolo con il taglio lungo il semiasse positivo $x$:
$$ \theta = \pi + 2\arctan\frac{y}{x - \rho} , \qquad \rho = \sqrt{x^2 + y^2} . $$
Il punto $-(x, y)$ ha angolo $\theta - \pi \in (-\pi, \pi)$, e questa è la formula di bisezione per il suo angolo. Il denominatore $x - \rho$ è negativo esattamente fuori dal semipiano $\{ y = 0, \ x \ge 0 \}$, quindi la formula è continua sull'insieme aperto di $\mathbb{R}^3$ dove $x - \rho < 0$. Allora si applica il @lem:rsf-continuous-inverse. Una seconda carta della stessa forma, con il taglio dall'altra parte, copre $C$ senza i poli, e gli emisferi $z > 0$ e $z < 0$ coprono i poli. Nei poli si incontrano tutti i meridiani, e nessuna carta di questa forma li contiene, poiché lì $\cos\varphi = 0$.

## Carte stereografiche

La proiezione stereografica dal polo nord $\mathbf{n} = (0, 0, 1)$ manda un punto $\mathbf{p} = (x, y, z) \ne \mathbf{n}$ di $S^2$ nel punto in cui la retta per $\mathbf{n}$ e $\mathbf{p}$ incontra il piano $z = 0$ (@fig:rsf-stereographic). La retta è $\mathbf{n} + t(\mathbf{p} - \mathbf{n})$, e la sua terza coordinata è $0$ per $t = 1/(1 - z)$. Quindi
$$ \pi_{\mathbf{n}}(x, y, z) = \Big( \frac{x}{1 - z}, \ \frac{y}{1 - z} \Big) . $$ {#eq:rsf-stereo}

::: proposition prop:rsf-stereographic (Carte stereografiche)
L'applicazione
$$ \mathbf{x}(u, v) = \frac{1}{u^2 + v^2 + 1} \big( 2u, \ 2v, \ u^2 + v^2 - 1 \big) , \qquad (u, v) \in \mathbb{R}^2 , $$ {#eq:rsf-stereo-inverse}
è una parametrizzazione di $S^2$ con immagine $S^2 \setminus \{ \mathbf{n} \}$, e la sua inversa è $\pi_{\mathbf{n}}$. Con $r^2 = u^2 + v^2$ ha
$$ \mathbf{x}_u \cdot \mathbf{x}_v = 0 , \qquad \lVert \mathbf{x}_u \rVert = \lVert \mathbf{x}_v \rVert = \frac{2}{1 + r^2} . $$ {#eq:rsf-stereo-metric}
La stessa formula con la terza coordinata cambiata di segno è una parametrizzazione con immagine $S^2 \setminus \{ -\mathbf{n} \}$. Queste due carte coprono $S^2$.
:::

::: proof
La somma dei quadrati delle tre coordinate è $\big( 4r^2 + (r^2 - 1)^2 \big)/(r^2 + 1)^2 = 1$, quindi $\mathbf{x}(u, v) \in S^2$. La terza coordinata è minore di $1$, quindi $\mathbf{x}(u, v) \ne \mathbf{n}$. Poiché $1 - z = 2/(r^2 + 1)$, si ottiene $\pi_{\mathbf{n}}(\mathbf{x}(u, v)) = (u, v)$. Viceversa, per $\mathbf{p} \in S^2 \setminus \{\mathbf{n}\}$ il punto $\mathbf{x}(\pi_{\mathbf{n}}(\mathbf{p}))$ sta sulla retta per $\mathbf{n}$ e $\mathbf{p}$ e su $S^2$. Questa retta incontra $S^2$ solo in $\mathbf{n}$ e $\mathbf{p}$, quindi $\mathbf{x}(\pi_{\mathbf{n}}(\mathbf{p})) = \mathbf{p}$. Quindi $\mathbf{x}$ è una biiezione su $S^2 \setminus \{\mathbf{n}\}$, che è aperto in $S^2$, con inversa $\pi_{\mathbf{n}}$. La formula dell'@eq:rsf-stereo è continua sull'insieme aperto $z < 1$ di $\mathbb{R}^3$, quindi la condizione 2 vale per il @lem:rsf-continuous-inverse.

Le derivate sono
$$ \mathbf{x}_u = \frac{2}{(1 + r^2)^2} \big( 1 - u^2 + v^2, \ -2uv, \ 2u \big) , \qquad \mathbf{x}_v = \frac{2}{(1 + r^2)^2} \big( -2uv, \ 1 + u^2 - v^2, \ 2v \big) . $$
Il prodotto scalare dei due vettori tra parentesi è $-2uv(1 - u^2 + v^2) - 2uv(1 + u^2 - v^2) + 4uv = 0$. Il quadrato della lunghezza del primo è $(1 - u^2 + v^2)^2 + 4u^2v^2 + 4u^2 = (1 + u^2 + v^2)^2$, e il secondo è uguale, con $u$ e $v$ scambiati. Questo dà l'@eq:rsf-stereo-metric, e le due derivate sono ortogonali e diverse da $\mathbf{0}$, quindi sono indipendenti. La seconda carta è l'immagine speculare della prima rispetto al piano $z = 0$.
:::

::: lean prop:rsf-stereographic
:::

::: figure fig:rsf-stereographic {fig=g3-rsf-stereographic width=0.7}
Proiezione stereografica dal polo nord $\mathbf{n}$. La retta da $\mathbf{n}$ per un punto $\mathbf{p}$ della sfera incontra il piano $z = 0$ in $\pi_{\mathbf{n}}(\mathbf{p})$. L'emisfero australe va all'interno della circonferenza unitaria, quello boreale all'esterno.
:::

Le carte dell'@eq:rsf-stereo-inverse sono le **carte stereografiche** della sfera. Le uguaglianze dell'@eq:rsf-stereo-metric dicono che la proiezione conserva gli angoli, un fatto che il Capitolo 4 usa. Due carte sono il minimo possibile per la sfera. Una sola carta sarebbe un omeomorfismo di un insieme aperto del piano sull'insieme compatto $S^2$, quindi questo insieme aperto di $\mathbb{R}^2$ sarebbe compatto, cioè chiuso e limitato. Un insieme di $\mathbb{R}^2$ che è aperto e chiuso è vuoto oppure è tutto $\mathbb{R}^2$, e se è limitato è vuoto.

::: check chk:rsf-definition
1. Dimostra che il piano $z = 0$ è una superficie regolare con una carta. Quali insiemi aperti di $\mathbb{R}^3$ lo incontrano nel disco unitario aperto?
2. Trova il punto $\pi_{\mathbf{n}}(\mathbf{p})$ per $\mathbf{p} = (0, \frac35, -\frac45)$, e verificalo con l'@eq:rsf-stereo-inverse.
3. L'applicazione $\mathbf{x}(u, v) = (u^3, v, 0)$ su $\mathbb{R}^2$ è liscia ed è un omeomorfismo sul piano $z = 0$. Quale condizione della @def:rsf-regular-surface non vale? E il piano è comunque una superficie regolare?
:::
