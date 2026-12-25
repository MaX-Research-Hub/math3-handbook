---
title: Il teorema di Poincaré-Bendixson
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/04-pbt-theorem.md
source_hash: "c70ef6c9"
translator: agent
reviewed_by: ""
---

Ora possiamo dimostrare il teorema principale. Poincaré lo trovò per campi analitici con un numero finito di equilibri nel 1881, e Bendixson diede la dimostrazione generale nel 1901.

::: theorem thm:pbt-poincare-bendixson (Teorema di Poincaré-Bendixson)
Sia $\mathbf{f} \colon W \to \mathbb{R}^2$ di classe $C^1$ su un insieme aperto $W \subseteq \mathbb{R}^2$. Supponiamo che la soluzione di $\boldsymbol{\xi}$ rimanga in un insieme compatto $K \subseteq W$ per ogni $t \ge 0$, e che $\omega(\boldsymbol{\xi})$ non contenga equilibri. Allora $\omega(\boldsymbol{\xi})$ è un'orbita periodica.
:::

::: proof
Per il @thm:pbt-limit-set l'insieme $\Omega = \omega(\boldsymbol{\xi})$ è non vuoto, compatto, connesso e invariante.

*$\Omega$ contiene un'orbita periodica.* Prendiamo $\mathbf{y} \in \Omega$. La sua soluzione resta in $\Omega$ per ogni $t \in \mathbb{R}$, quindi $\omega(\mathbf{y})$ è non vuoto, e $\omega(\mathbf{y}) \subseteq \Omega$ poiché $\Omega$ è chiuso. Prendiamo $\mathbf{z} \in \omega(\mathbf{y})$. Non è un equilibrio, quindi sta su una trasversale $L$. Per il @lem:pbt-flow-box la soluzione di $\mathbf{y}$ incontra $L$ in istanti arbitrariamente grandi, in punti che tendono a $\mathbf{z}$. Questi punti appartengono all'orbita di $\mathbf{y}$, quindi a $\Omega$, e $\Omega \cap L$ ha al massimo un punto per la @prop:pbt-one-crossing. Quindi la soluzione di $\mathbf{y}$ passa per $\mathbf{z}$ in due istanti diversi. Non è costante, quindi è periodica (@exr:exu-periodic). Sia $\Gamma$ la sua orbita, un'orbita periodica in $\Omega$.

*$\Omega = \Gamma$.* Supponiamo il contrario. L'insieme $\Gamma$ è compatto, quindi è chiuso in $\Omega$, e poiché $\Omega$ è connesso non è aperto in $\Omega$. Esistono quindi punti $\mathbf{w}_k \in \Omega \setminus \Gamma$ con $\mathbf{w}_k \to \mathbf{w} \in \Gamma$. Prendiamo una trasversale $L$ per $\mathbf{w}$ e una scatola di flusso $\Psi$ in $\mathbf{w}$. Per $k$ grande il punto $\mathbf{w}_k$ appartiene alla scatola, quindi $\varphi_{u}(\mathbf{w}_k) \in L$ per un opportuno $u$ piccolo. Questo punto appartiene a $\Omega$, poiché $\Omega$ è invariante, e non coincide con $\mathbf{w}$, poiché l'orbita di $\mathbf{w}_k$ non è $\Gamma$ e orbite distinte sono disgiunte. Quindi $\Omega \cap L$ contiene due punti, contro la @prop:pbt-one-crossing.
:::

Per il @thm:pbt-limit-set, la distanza da $\varphi_t(\boldsymbol{\xi})$ all'orbita periodica $\Gamma = \omega(\boldsymbol{\xi})$ tende a $0$. O $\boldsymbol{\xi} \in \Gamma$, oppure la soluzione va a spirale verso $\Gamma$: le intersezioni con una trasversale in un punto di $\Gamma$ formano una successione monotona che tende a quel punto. Nel secondo caso nessun'altra orbita periodica passa tra due intersezioni consecutive, poiché dovrebbe attraversare il segmento che le unisce, e la soluzione non potrebbe oltrepassarla. Quindi $\Gamma$ non ha altre orbite periodiche nelle vicinanze, dalla parte di $\boldsymbol{\xi}$. La @sec:pbt-poincare-map misura la rapidità con cui le soluzioni si avvicinano a $\Gamma$. La @fig:pbt-proof mostra i due passi della dimostrazione.

::: figure fig:pbt-proof {fig=n4-pbt-proof panels=2 width=1.0}
La dimostrazione del @thm:pbt-poincare-bendixson per il sistema di van der Pol con $\mu = 0.3$. (a) La soluzione da $(0.1, 0)$ incontra la trasversale $L$ sul semiasse $x$ positivo in punti che crescono verso il punto d'intersezione del ciclo (in colore). (b) La soluzione da $(4, 0)$ la incontra in punti che decrescono verso lo stesso punto. In ogni pannello l'insieme limite incontra $L$ una volta.
:::

## Insiemi limite con equilibri

Quando $\omega(\boldsymbol{\xi})$ contiene equilibri, non è necessariamente un'orbita periodica. La @fig:pbt-omega mostra altri due casi, un punto e un ciclo di selle. Quando gli equilibri sono in numero finito, questi sono tutti i casi.

::: corollary cor:pbt-general (Insiemi limite nel piano)
Supponiamo che la soluzione di $\boldsymbol{\xi}$ rimanga in un insieme compatto $K \subseteq W$ per ogni $t \ge 0$, e che $K$ contenga un numero finito di equilibri. Allora vale una delle seguenti condizioni.

1. $\omega(\boldsymbol{\xi})$ è un equilibrio.
2. $\omega(\boldsymbol{\xi})$ è un'orbita periodica.
3. $\omega(\boldsymbol{\xi})$ è formato da un numero finito di equilibri insieme a orbite $\Gamma$ il cui insieme $\alpha$-limite e il cui insieme $\omega$-limite sono ciascuno uno di questi equilibri.
:::

::: proof
Sia $\Omega = \omega(\boldsymbol{\xi})$. Se $\Omega$ non contiene equilibri, è un'orbita periodica per il @thm:pbt-poincare-bendixson. Se contiene solo equilibri, è un insieme finito e connesso, quindi è un punto. Altrimenti $\Omega$ contiene equilibri e un punto $\mathbf{y}$ che non lo è.

Mostriamo che $\omega(\mathbf{y})$ è un equilibrio. È un sottoinsieme non vuoto, compatto e connesso di $\Omega$. Supponiamo che contenga un punto $\mathbf{z}$ che non è un equilibrio. Come nel primo passo della dimostrazione precedente, $\mathbf{y}$ appartiene a un'orbita periodica $\Gamma \subseteq \Omega$. Gli equilibri in $K$ sono in numero finito e nessuno sta sul compatto $\Gamma$, quindi hanno distanza positiva da $\Gamma$. Nel secondo passo della dimostrazione precedente i punti $\mathbf{w}_k$ vicini a $\Gamma$ non sono allora equilibri, e le loro orbite incontrano una trasversale per $\mathbf{w}$, quindi quel passo dà $\Omega = \Gamma$. Questo contraddice la presenza di un equilibrio in $\Omega$. Quindi $\omega(\mathbf{y})$ è formato da equilibri e, poiché è connesso e finito, è un solo equilibrio. Lo stesso ragionamento per il campo $-\mathbf{f}$ mostra che $\alpha(\mathbf{y})$ è un equilibrio.
:::

Il terzo caso è il ciclo di selle dell'@eq:pbt-saddle-cycle. Si presenta anche per una singola sella con un'orbita omoclina, un'orbita che lascia la sella e vi ritorna; le soluzioni all'interno del cappio possono andare a spirale verso il cappio e la sella.

Il teorema vale solo nel piano. La sua dimostrazione usa il teorema di Jordan sulle curve chiuse, che non ha un analogo per le curve in $\mathbb{R}^3$: una curva chiusa non separa lo spazio, e un'orbita può passare accanto a un segmento che ha già attraversato. La @sec:pbt-next mostra che cosa accade invece.

::: check chk:pbt-theorem
1. Quale ipotesi del @thm:pbt-poincare-bendixson non vale per la soluzione da $(\pi/2, 1.2)$ nella @fig:pbt-omega (c)?
2. Una soluzione limitata di un sistema piano del tutto privo di equilibri: che cosa può essere il suo insieme $\omega$-limite?
3. Perché il @thm:pbt-poincare-bendixson non si applica alla soluzione da $(1, 0)$ di $x' = 1$, $y' = 0$?
:::
