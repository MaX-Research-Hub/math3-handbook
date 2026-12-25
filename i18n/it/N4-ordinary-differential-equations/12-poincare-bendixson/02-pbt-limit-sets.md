---
title: Insiemi limite
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/02-pbt-limit-sets.md
source_hash: "fa4f77f7"
translator: agent
reviewed_by: ""
---

Gli esempi della @sec:pbt-cycles suggeriscono la domanda di questo capitolo: dove va una soluzione quando $t \to \infty$? Nel piano, quando la soluzione resta limitata, la risposta è breve. Tende a un equilibrio, a un'orbita chiusa, oppure a una catena di equilibri uniti da orbite. Lo strumento che rende precisa la domanda è l'insieme dei punti ai quali la soluzione torna arbitrariamente vicino in istanti arbitrariamente lontani.

## L'insieme $\omega$-limite

::: definition def:pbt-omega-limit (Insiemi limite)
Sia $\boldsymbol{\xi} \in W$ un punto la cui soluzione esiste per ogni $t \ge 0$. L'**insieme $\omega$-limite** $\omega(\boldsymbol{\xi})$ è l'insieme dei punti $\mathbf{q}$ per i quali esistono istanti $t_k \to \infty$ con $\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$. Quando la soluzione esiste per ogni $t \le 0$, l'**insieme $\alpha$-limite** $\alpha(\boldsymbol{\xi})$ è l'insieme dei punti $\mathbf{q}$ con $\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$ per certi istanti $t_k \to -\infty$.
:::

::: lean def:pbt-omega-limit
:::

Il Capitolo 10 ha usato l'insieme $\omega$-limite per dimostrare il principio di LaSalle. I nomi derivano dalla prima e dall'ultima lettera dell'alfabeto greco: $\alpha$ per il passato remoto e $\omega$ per il futuro remoto. L'insieme $\alpha$-limite di $\boldsymbol{\xi}$ per $\mathbf{f}$ è l'insieme $\omega$-limite per il campo invertito $-\mathbf{f}$, il cui flusso è $\varphi_{-t}$, quindi ogni fatto su $\omega$ dà un fatto su $\alpha$.

Una forma equivalente è
$$ \omega(\boldsymbol{\xi}) = \bigcap_{s \ge 0} \overline{ \{ \varphi_t(\boldsymbol{\xi}) : t \ge s \} } , $$ {#eq:pbt-omega-intersection}
poiché un punto appartiene alla chiusura di ogni coda esattamente quando la soluzione gli torna vicina quanto si vuole in istanti arbitrariamente lontani. Questa è la definizione usata in Mathlib, dove `omegaLimit atTop ϕ s` è l'intersezione, al variare degli insiemi del filtro `atTop`, delle chiusure delle immagini.

L'insieme limite dipende solo dall'orbita: $\omega(\varphi_s(\boldsymbol{\xi})) = \omega(\boldsymbol{\xi})$ per ogni $s$, poiché gli istanti $t_k$ spostati di $s$ tendono comunque a infinito. Tre tipi di esempio sono facili da calcolare.

- Se $\boldsymbol{\xi}$ è un equilibrio, $\omega(\boldsymbol{\xi}) = \{ \boldsymbol{\xi} \}$. Se $\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$, allora $\omega(\boldsymbol{\xi}) = \{ \mathbf{p} \}$.
- Se $\boldsymbol{\xi}$ appartiene a un'orbita periodica $\Gamma$, allora $\omega(\boldsymbol{\xi}) = \alpha(\boldsymbol{\xi}) = \Gamma$: ogni punto $\varphi_s(\boldsymbol{\xi})$ è il limite di $\varphi_{s + kT}(\boldsymbol{\xi})$.
- Nell'@ex:pbt-polar, ogni $\boldsymbol{\xi} \ne \mathbf{0}$ ha $\omega(\boldsymbol{\xi}) = \Gamma$, la circonferenza goniometrica. L'angolo percorre tutti i valori infinite volte mentre il raggio tende a $1$. Per $0 < |\boldsymbol{\xi}| < 1$ si ha anche $\alpha(\boldsymbol{\xi}) = \{ \mathbf{0} \}$, e per $|\boldsymbol{\xi}| > 1$ la soluzione lascia ogni insieme limitato in un tempo finito all'indietro, quindi $\alpha(\boldsymbol{\xi})$ non è definito.

Quando la soluzione non è limitata, $\omega(\boldsymbol{\xi})$ può essere vuoto: per $x' = 1$ ogni soluzione tende a infinito. Per il @lem:lyap-limit-set una soluzione che resta in un insieme compatto $K \subseteq W$ per $t \ge 0$ ha un insieme limite non vuoto, compatto, contenuto in $K$ e invariante, e la soluzione vi tende. Per nessuno di questi fatti serve il piano. Un'altra proprietà vale in qualsiasi dimensione.

::: theorem thm:pbt-limit-set (Gli insiemi limite sono connessi)
Supponiamo che la soluzione di $\boldsymbol{\xi}$ resti in un insieme compatto $K \subseteq W$ per ogni $t \ge 0$. Allora $\omega(\boldsymbol{\xi})$ è un sottoinsieme non vuoto, compatto, connesso e invariante di $K$, e $\operatorname{dist}(\varphi_t(\boldsymbol{\xi}), \omega(\boldsymbol{\xi})) \to 0$ per $t \to \infty$.
:::

::: proof
Tutto tranne la connessità è il @lem:lyap-limit-set. Scriviamo $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ e $\Omega = \omega(\boldsymbol{\xi})$. Supponiamo $\Omega = A \cup B$ con $A$, $B$ non vuoti, chiusi e disgiunti. Entrambi sono compatti, quindi $d = \operatorname{dist}(A, B) > 0$. Sia $g(\mathbf{y}) = \operatorname{dist}(\mathbf{y}, A)$, una funzione continua con $g = 0$ su $A$ e $g \ge d$ su $B$.

La soluzione si avvicina ad $A$ e a $B$ in istanti arbitrariamente lontani. Esistono quindi tempi $s_1 < t_1 < s_2 < t_2 < \cdots \to \infty$ con $g(\mathbf{x}(s_k)) < d/2$ e $g(\mathbf{x}(t_k)) > d/2$. Per il teorema dei valori intermedi esiste un $\tau_k \in (s_k, t_k)$ con $g(\mathbf{x}(\tau_k)) = d/2$. I punti $\mathbf{x}(\tau_k)$ appartengono a $K$, quindi una sottosuccessione converge a un certo $\mathbf{q}$. Allora $\mathbf{q} \in \Omega$ e $g(\mathbf{q}) = d/2$. Ma $g = 0$ su $A$ e $g \ge d$ su $B$, quindi $\mathbf{q} \notin A \cup B = \Omega$. Questa è una contraddizione.
:::

::: lean thm:pbt-limit-set
:::

La compattezza è essenziale. Nell'@exr:pbt-connected una soluzione nella striscia $|x| < 1$ compie giri sempre più lunghi che raggiungono punti via via più alti e più bassi della striscia. Il suo insieme $\omega$-limite è l'unione delle due rette $x = \pm 1$, che non è connesso. La soluzione non è limitata.

## Tre immagini

La @fig:pbt-omega mostra i tre tipi di insieme limite che compaiono nel piano. A sinistra la soluzione va a spirale verso un fuoco stabile, e $\omega(\boldsymbol{\xi})$ è un punto. Al centro va a spirale verso un ciclo limite. A destra va a spirale verso l'esterno e si avvicina al bordo del quadrato $Q = [0, \pi]^2$, e l'insieme limite è tutto il bordo: quattro punti di sella agli angoli e i quattro lati che li uniscono.

::: figure fig:pbt-omega {fig=n4-pbt-omega panels=3 width=1.0}
Tre insiemi $\omega$-limite (in colore). (a) Un fuoco stabile: un punto. (b) Il ciclo limite dell'@ex:pbt-polar. (c) Per l'@eq:pbt-saddle-cycle con $\varepsilon = 0.1$ la soluzione da $(\pi/2, 1.2)$ va a spirale verso il bordo del quadrato, un ciclo di quattro selle e quattro orbite.
:::

Il sistema nel pannello (c) è
$$ \mathbf{x}' = J \nabla H - \varepsilon H \nabla H , \qquad H(x, y) = \sin x \sin y , \qquad J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} , $$ {#eq:pbt-saddle-cycle}
con $\varepsilon > 0$. La sua prima parte è un sistema hamiltoniano che conserva $H$, e la seconda spinge $H$ verso il basso dove $H > 0$:
$$ \frac{d}{dt} H(\mathbf{x}) = \nabla H \cdot J \nabla H - \varepsilon H \lVert \nabla H \rVert^2 = -\varepsilon H \lVert \nabla H \rVert^2 , $$
poiché $\mathbf{v} \cdot J \mathbf{v} = 0$. I lati di $Q$ sono invarianti. Sul lato $x = 0$, per esempio, $H = 0$ e $\nabla H = (\sin y, 0)$, quindi $\mathbf{x}' = (0, -\sin y)$, che è tangente al lato. All'interno di $Q$ la funzione $H$ è positiva, con il suo unico punto critico nel centro $\mathbf{c} = (\pi/2, \pi/2)$, dove $H = 1$.

Sia $\boldsymbol{\xi}$ un punto interno a $Q$ con $\boldsymbol{\xi} \ne \mathbf{c}$. La soluzione resta nell'insieme compatto $Q$, poiché non può attraversare i lati invarianti, e $H$ decresce lungo di essa verso un limite $L \ge 0$. Come nella dimostrazione del @thm:lyap-lasalle, $H = L$ su $\omega(\boldsymbol{\xi})$, e $\frac{d}{dt} H = 0$ lungo le soluzioni in $\omega(\boldsymbol{\xi})$, poiché quell'insieme è invariante. Quindi ogni punto di $\omega(\boldsymbol{\xi})$ soddisfa $H \lVert \nabla H \rVert^2 = 0$. Se $L > 0$, l'insieme limite starebbe in $\{ \nabla H = 0 \} \cap Q^\circ = \{ \mathbf{c} \}$, dove $H = 1 > H(\boldsymbol{\xi})$, il che è impossibile. Quindi $L = 0$ e $\omega(\boldsymbol{\xi}) \subseteq \partial Q$. Il calcolo nella @fig:pbt-omega mostra che è tutto $\partial Q$. La soluzione segue ogni lato avvicinandosi alle separatrici, passa oltre ogni angolo e ritorna vicino a ogni punto del bordo una volta per giro. L'insieme limite contiene le quattro selle $(0,0)$, $(\pi, 0)$, $(\pi, \pi)$, $(0, \pi)$ e non è un'orbita periodica. Ecco perché il teorema di Poincaré-Bendixson della @sec:pbt-theorem deve escludere gli equilibri.

::: check chk:pbt-limit-sets
1. Per il sistema lineare $x' = -y$, $y' = x$, che cos'è $\omega(\boldsymbol{\xi})$ per $\boldsymbol{\xi} = (1, 0)$?
2. Per $x' = -x$, $y' = y$, quali punti hanno un insieme $\omega$-limite, e qual è?
3. L'insieme $\omega$-limite di una soluzione limitata può essere l'unione di due equilibri distinti e nient'altro?
:::
