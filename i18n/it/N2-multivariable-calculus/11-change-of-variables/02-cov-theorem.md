---
title: Il teorema di cambio di variabili
source: content/N2-multivariable-calculus/11-change-of-variables/02-cov-theorem.md
source_hash: "98ebccc2"
translator: agent
reviewed_by: ""
---

Un'applicazione che non è lineare dilata parti diverse dello spazio di quantità diverse. Ma vicino a un punto $\mathbf{c}$ un'applicazione $\boldsymbol{\Phi}$ di classe $C^1$ è vicina alla sua approssimazione affine $\mathbf{u} \mapsto \boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c})(\mathbf{u} - \mathbf{c})$, e per il @thm:linear-change-volume questa applicazione affine moltiplica i volumi per $|\det J_{\boldsymbol{\Phi}}(\mathbf{c})|$. Quindi un piccolo cubo vicino a $\mathbf{c}$ va in un piccolo insieme curvo il cui volume è circa $|\det J_{\boldsymbol{\Phi}}(\mathbf{c})|$ volte il volume del cubo. Si divide una regione in piccoli cubi, si somma, e il fattore $|\det J_{\boldsymbol{\Phi}}|$ entra nell'integrale. Questa sezione rende esatto questo ragionamento.

## Diffeomorfismi

::: definition def:diffeomorphism (Diffeomorfismo)
Siano $U$ e $V$ insiemi aperti in $\mathbb{R}^n$. Un **diffeomorfismo** da $U$ su $V$ è una biiezione $\boldsymbol{\Phi} \colon U \to V$ tale che $\boldsymbol{\Phi}$ è di classe $C^1$ su $U$ e l'applicazione inversa $\boldsymbol{\Phi}^{-1}$ è di classe $C^1$ su $V$.
:::

::: lean def:diffeomorphism
:::

::: definition def:jacobian-determinant (Determinante jacobiano)
Sia $\boldsymbol{\Phi} \colon U \to \mathbb{R}^n$ differenziabile in $\mathbf{u}$. Il **determinante jacobiano** di $\boldsymbol{\Phi}$ in $\mathbf{u}$ è $\det J_{\boldsymbol{\Phi}}(\mathbf{u})$, il determinante della sua matrice jacobiana (@def:jacobian-matrix). Quando $\boldsymbol{\Phi}$ manda $(u, v)$ in $(x, y)$, scriviamo anche
$$ \frac{\partial(x, y)}{\partial(u, v)} = \det \begin{bmatrix} \partial x / \partial u & \partial x / \partial v \\ \partial y / \partial u & \partial y / \partial v \end{bmatrix} , $$
e allo stesso modo in tre variabili.
:::

::: lean def:jacobian-determinant
:::

Il determinante jacobiano di un diffeomorfismo non è mai 0. Infatti $\boldsymbol{\Phi}^{-1}(\boldsymbol{\Phi}(\mathbf{u})) = \mathbf{u}$, quindi per la regola della catena (@thm:chain-rule-rn) si ha $J_{\boldsymbol{\Phi}^{-1}}(\boldsymbol{\Phi}(\mathbf{u})) \, J_{\boldsymbol{\Phi}}(\mathbf{u}) = I$, e il prodotto dei determinanti dei due fattori è 1. Viceversa, il teorema della funzione inversa del Capitolo 8 (@thm:inverse-function) mostra come trovare diffeomorfismi. Sia $\boldsymbol{\Phi} \colon U \to \mathbb{R}^n$ di classe $C^1$ e iniettiva, con determinante jacobiano mai nullo. Allora $V = \boldsymbol{\Phi}(U)$ è aperto e $\boldsymbol{\Phi}$ è un diffeomorfismo da $U$ su $V$.

::: example ex:cov-polar-diffeomorphism (Coordinate polari)
L'applicazione polare $\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$ della @def:polar-map è di classe $C^1$ e ha determinante jacobiano $r$ (@eq:chain-polar-jacobian). Sulla striscia aperta $U = (0, \infty) \times (-\pi, \pi)$ è iniettiva e $r > 0$. Quindi $\mathbf{P}$ è un diffeomorfismo da $U$ al piano privato della semiretta $\{ (x, 0) : x \le 0 \}$. Sull'insieme più grande $[0, \infty) \times [-\pi, \pi]$ non è iniettiva: tutti i punti con $r = 0$ vanno nell'origine, e $\theta = \pm\pi$ danno gli stessi punti.
:::

## Il teorema

::: theorem thm:change-of-variables (Cambio di variabili)
Siano $U$ e $V$ insiemi aperti in $\mathbb{R}^n$, sia $\boldsymbol{\Phi} \colon U \to V$ un diffeomorfismo e sia $D \subseteq U$ compatto e di Jordan misurabile. Allora $\boldsymbol{\Phi}(D)$ è compatto e di Jordan misurabile, e per ogni funzione $f$ continua su $\boldsymbol{\Phi}(D)$,
$$ \int_{\boldsymbol{\Phi}(D)} f = \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$ {#eq:cov-formula}
:::

::: lean thm:change-of-variables
:::

In due variabili, con $\boldsymbol{\Phi}(u, v) = (x, y)$, la formula si scrive
$$ \iint_{\boldsymbol{\Phi}(D)} f(x, y) \, dx \, dy = \iint_D f\big( x(u, v), y(u, v) \big) \left| \frac{\partial(x, y)}{\partial(u, v)} \right| du \, dv . $$
Per usarla: scriviamo le variabili vecchie come funzioni di quelle nuove, troviamo la regione $D$ delle nuove variabili che va sulla regione di integrazione e sostituiamo $dx \, dy$ con $|\partial(x, y)/\partial(u, v)| \, du \, dv$.

Per $n = 1$ e con $\varphi$ crescente su $[a, b]$, l'@eq:cov-formula è la regola di sostituzione di N1. Con $\varphi$ decrescente, l'immagine di $[a, b]$ è $[\varphi(b), \varphi(a)]$, e il valore assoluto $|\varphi'| = -\varphi'$ compensa l'inversione degli estremi di integrazione. In più variabili una regione non ha primo e ultimo punto, quindi il valore assoluto è l'unica forma che ha senso.

La dimostrazione si fonda su una stima: un piccolo cubo va in un insieme contenuto in una copia leggermente ingrandita del parallelogramma della derivata. La @fig:cov-small-box-image mostra un cubo e la sua immagine.

::: figure fig:cov-small-box-image {fig=n2-small-box-image width=0.9}
L'applicazione $\boldsymbol{\Phi}(u, v) = (u^2 - v^2, \, 2uv)$. (a) Il quadrato $C = [1, 1.4] \times [0.4, 0.8]$ con il suo centro $\mathbf{c} = (1.2, 0.6)$, diviso in 16 quadratini. (b) L'immagine $\boldsymbol{\Phi}(C)$ è limitata da quattro archi di parabole, e i quadratini vanno in piccoli insiemi curvi. Il parallelogramma tratteggiato è $\boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c})(C - \mathbf{c})$, l'immagine tramite l'approssimazione affine in $\mathbf{c}$. La sua area è $\det J_{\boldsymbol{\Phi}}(\mathbf{c}) \cdot 0.16 = 7.2 \cdot 0.16 = 1.152$, mentre l'area di $\boldsymbol{\Phi}(C)$ è $1.169$. Con quadratini più piccoli i due insiemi coincidono meglio.
:::

::: lemma lem:cov-near-parallelogram (I piccoli cubi vanno in quasi parallelogrammi) {lean="none: the proof needs uniform bounds on the derivative of a diffeomorphism on a compact set, and it is long"}
Sia $\boldsymbol{\Phi} \colon U \to V$ un diffeomorfismo, sia $K \subseteq U$ compatto e sia $\varepsilon > 0$. Esiste allora un $\delta > 0$ con la proprietà seguente. Se $C \subseteq K$ è un cubo di centro $\mathbf{c}$ e lato minore di $\delta$, allora
$$ \boldsymbol{\Phi}(C) \subseteq \boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c}) \big( (1 + \varepsilon)(C - \mathbf{c}) \big) , \qquad v\big( \boldsymbol{\Phi}(C) \big) \le (1 + \varepsilon)^n \, |\det J_{\boldsymbol{\Phi}}(\mathbf{c})| \, v(C) . $$
:::

Qui $C - \mathbf{c}$ è il cubo $C$ traslato in modo che il suo centro sia l'origine, e $(1 + \varepsilon)(C - \mathbf{c})$ è quel cubo con ogni lato moltiplicato per $1 + \varepsilon$.

::: proof
Gli elementi di $J_{\boldsymbol{\Phi}}(\mathbf{u})^{-1}$ sono funzioni continue di $\mathbf{u}$, per la formula dell'inversa tramite i cofattori, quindi la norma operatore di $J_{\boldsymbol{\Phi}}(\mathbf{u})^{-1}$ è limitata sull'insieme compatto $K$ da un numero $M$. Gli elementi di $J_{\boldsymbol{\Phi}}$ sono uniformemente continui su $K$. Esiste quindi un $\delta > 0$ tale che
$$ \lVert J_{\boldsymbol{\Phi}}(\mathbf{u}) - J_{\boldsymbol{\Phi}}(\mathbf{c}) \rVert \le \frac{\varepsilon}{M \sqrt{n}} \qquad \text{per } \mathbf{u}, \mathbf{c} \text{ in } K \text{ con } \lVert \mathbf{u} - \mathbf{c} \rVert < \sqrt{n} \, \delta . $$
Sia $C$ un cubo di lato $s < \delta$, poniamo $T = J_{\boldsymbol{\Phi}}(\mathbf{c})$ e
$$ \mathbf{g}(\mathbf{u}) = T^{-1} \big( \boldsymbol{\Phi}(\mathbf{u}) - \boldsymbol{\Phi}(\mathbf{c}) \big) - (\mathbf{u} - \mathbf{c}) . $$
Allora $\mathbf{g}(\mathbf{c}) = \mathbf{0}$ e $D\mathbf{g}(\mathbf{u}) = T^{-1} \big( J_{\boldsymbol{\Phi}}(\mathbf{u}) - T \big)$, la cui norma operatore è al più $M \cdot \varepsilon / (M\sqrt{n}) = \varepsilon / \sqrt{n}$ su $C$. Un punto $\mathbf{u}$ di $C$ soddisfa $\lVert \mathbf{u} - \mathbf{c} \rVert \le \sqrt{n} \, s/2$, e il cubo è convesso, quindi la disuguaglianza del valor medio (@thm:mean-value-inequality) dà $\lVert \mathbf{g}(\mathbf{u}) \rVert \le \varepsilon s / 2$. Ogni coordinata di $\mathbf{u} - \mathbf{c}$ sta in $[-s/2, s/2]$, quindi ogni coordinata di
$$ T^{-1} \big( \boldsymbol{\Phi}(\mathbf{u}) - \boldsymbol{\Phi}(\mathbf{c}) \big) = (\mathbf{u} - \mathbf{c}) + \mathbf{g}(\mathbf{u}) $$
sta in $[-(1 + \varepsilon)s/2, (1 + \varepsilon)s/2].$ Cioè $T^{-1}(\boldsymbol{\Phi}(\mathbf{u}) - \boldsymbol{\Phi}(\mathbf{c}))$ appartiene a $(1 + \varepsilon)(C - \mathbf{c})$. Si applica $T$ e si aggiunge $\boldsymbol{\Phi}(\mathbf{c})$ per ottenere l'inclusione. L'insieme $\boldsymbol{\Phi}(C)$ è di Jordan misurabile per il @lem:cov-lipschitz-content-zero, come nella dimostrazione del teorema seguente. Una traslazione non cambia i volumi, quindi il @thm:linear-change-volume dà la stima del volume.
:::

::: proof (Dimostrazione del @thm:change-of-variables)
*$\boldsymbol{\Phi}(D)$ è di Jordan misurabile.* L'immagine di un compatto tramite un'applicazione continua è compatta. L'applicazione $\boldsymbol{\Phi}$ è continua con inversa continua, quindi manda i punti interni di $D$ in punti interni di $\boldsymbol{\Phi}(D)$, e $\partial \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(\partial D)$. L'insieme $\partial D$ ha contenuto nullo ed è contenuto nel compatto $D$, quindi la sua immagine ha contenuto nullo per il punto 2 del @lem:cov-lipschitz-content-zero.

*Una disuguaglianza per $f \ge 0$.* Poiché $D$ è compatto e $U$ è aperto, esiste un $r > 0$ tale che l'insieme $K$ dei punti a distanza al più $r$ da $D$ sta in $U$. L'insieme $K$ è compatto. Poniamo $h = (f \circ \boldsymbol{\Phi}) |\det J_{\boldsymbol{\Phi}}|$ su $D$ e $h = 0$ fuori da $D$, e sia $B$ una limitazione superiore di $f$ su $\boldsymbol{\Phi}(D)$. Sia $\varepsilon > 0$. La funzione $|\det J_{\boldsymbol{\Phi}}|$ è uniformemente continua su $K$, quindi su cubi piccoli $C$ contenuti in $K$ varia meno di $\varepsilon$.

Dividiamo $\mathbb{R}^n$ in una griglia di cubi di lato piccolo $s$, e siano $C_1, \dots, C_m$ i cubi che incontrano $D$. Per $s$ piccolo essi stanno in $K$ e soddisfano il @lem:cov-near-parallelogram. Le loro immagini coprono $\boldsymbol{\Phi}(D)$, e due immagini si incontrano in un insieme di contenuto nullo. Poniamo $f_{\boldsymbol{\Phi}(D)}$ uguale a $f$ su $\boldsymbol{\Phi}(D)$ e a 0 altrove. Su $\boldsymbol{\Phi}(C_i)$ essa è al più $M_i$, il valore massimo di $f \circ \boldsymbol{\Phi}$ su $C_i \cap D$. Con la @prop:volume-additive e il lemma,
$$ \int_{\boldsymbol{\Phi}(D)} f = \sum_{i=1}^m \int_{\boldsymbol{\Phi}(C_i)} f_{\boldsymbol{\Phi}(D)} \le (1 + \varepsilon)^n \sum_{i=1}^m M_i \, |\det J_{\boldsymbol{\Phi}}(\mathbf{c}_i)| \, v(C_i) . $$
In un punto $\mathbf{u}$ di $C_i \cap D$ dove $f \circ \boldsymbol{\Phi}$ vale $M_i$ si ha $|\det J_{\boldsymbol{\Phi}}(\mathbf{c}_i)| \le |\det J_{\boldsymbol{\Phi}}(\mathbf{u})| + \varepsilon$, quindi $M_i |\det J_{\boldsymbol{\Phi}}(\mathbf{c}_i)| \le \sup_{C_i} h + \varepsilon B$. La somma a destra è quindi al più $\sum_i (\sup_{C_i} h) \, v(C_i) + \varepsilon B \, v(Q)$, dove $Q$ è una scatola che contiene $K$. Questa è una somma superiore di $h$ più un termine piccolo. Per $s \to 0$ il volume totale dei cubi che incontrano $\partial D$ tende a 0, come nella dimostrazione del @lem:cov-lipschitz-content-zero, e sugli altri cubi $h$ è uniformemente continua. Quindi le somme superiori tendono a $\int_D h$, come nella dimostrazione del @thm:continuous-integrable-box. Facciamo tendere $s \to 0$ e poi $\varepsilon \to 0$:
$$ \int_{\boldsymbol{\Phi}(D)} f \le \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$ {#eq:cov-half}

*La disuguaglianza inversa.* Applichiamo l'@eq:cov-half al diffeomorfismo $\boldsymbol{\Phi}^{-1} \colon V \to U$, all'insieme compatto e di Jordan misurabile $\boldsymbol{\Phi}(D)$ e alla funzione $F = (f \circ \boldsymbol{\Phi}) |\det J_{\boldsymbol{\Phi}}|$ su $D$, che è continua e non negativa:
$$ \int_D F \le \int_{\boldsymbol{\Phi}(D)} (F \circ \boldsymbol{\Phi}^{-1}) \, |\det J_{\boldsymbol{\Phi}^{-1}}| . $$
In un punto $\mathbf{x} = \boldsymbol{\Phi}(\mathbf{u})$ l'integrando a destra è $f(\mathbf{x}) \, |\det J_{\boldsymbol{\Phi}}(\mathbf{u})| \, |\det J_{\boldsymbol{\Phi}^{-1}}(\mathbf{x})| = f(\mathbf{x})$, perché il prodotto dei due determinanti è 1. Quindi $\int_D F \le \int_{\boldsymbol{\Phi}(D)} f$, e insieme all'@eq:cov-half si ottiene l'@eq:cov-formula.

*Segno qualsiasi.* Una funzione $f$ continua sul compatto $\boldsymbol{\Phi}(D)$ è limitata inferiormente da un qualche $-B$. Applichiamo la formula a $f + B \ge 0$ e alla costante $B$, e sottraiamo.
:::

La dimostrazione qui sopra è completa tranne che per un punto che abbiamo solo abbozzato: le somme superiori di $h$ sulle griglie di cubi tendono a $\int_D h$. L'@exr:cov-full-proof ti chiede di completare questo punto e gli altri dettagli.

## Bordi che non contano

Le coordinate polari mandano il rettangolo $[0, R] \times [0, 2\pi]$ sul disco di raggio $R$, ma questa applicazione non è un diffeomorfismo. Tutto il lato $r = 0$ va nell'origine, e i lati $\theta = 0$ e $\theta = 2\pi$ vanno sullo stesso segmento. Questi punti cattivi stanno sul bordo del rettangolo, un insieme di contenuto nullo, e non fanno danni.

::: corollary cor:cov-boundary (Cambio di variabili con un bordo cattivo)
Sia $U \subseteq \mathbb{R}^n$ aperto, sia $\boldsymbol{\Phi} \colon U \to \mathbb{R}^n$ di classe $C^1$ e sia $D \subseteq U$ compatto e di Jordan misurabile. Supponiamo che $\boldsymbol{\Phi}$ sia iniettiva sull'interno di $D$ e che $\det J_{\boldsymbol{\Phi}} \ne 0$ lì. Allora $\boldsymbol{\Phi}(D)$ è di Jordan misurabile, e l'@eq:cov-formula vale per ogni $f$ continua su $\boldsymbol{\Phi}(D)$.
:::

::: proof
Sia $W$ l'interno di $D$. Per il teorema della funzione inversa, $\boldsymbol{\Phi}$ è un diffeomorfismo da $W$ sull'aperto $\boldsymbol{\Phi}(W)$. Quindi i punti di $\boldsymbol{\Phi}(W)$ sono punti interni di $\boldsymbol{\Phi}(D)$, e $\partial \boldsymbol{\Phi}(D) \subseteq \boldsymbol{\Phi}(\partial D)$, che ha contenuto nullo per il @lem:cov-lipschitz-content-zero. Dunque $\boldsymbol{\Phi}(D)$ è di Jordan misurabile.

Per ogni $k$, sia $D_k$ l'unione dei cubi della griglia di lato $2^{-k}$ che stanno in $W$. È compatto e di Jordan misurabile, e per il teorema, applicato al diffeomorfismo su $W$,
$$ \int_{\boldsymbol{\Phi}(D_k)} f = \int_{D_k} (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$
Un cubo della griglia che incontra $D$ ma non sta in $W$ incontra $\partial D$. Quindi $D \setminus D_k$ sta nei cubi che incontrano $\partial D$, il cui volume totale tende a 0 al crescere di $k$. Le loro immagini hanno volume totale che pure tende a 0, per la stima nella dimostrazione del @lem:cov-lipschitz-content-zero. Entrambi gli integrandi sono limitati, quindi entrambi i membri tendono ai due membri dell'@eq:cov-formula.
:::

::: lean cor:cov-boundary
:::

## Un esempio

Il teorema è più utile quando la regione ha una descrizione semplice nelle nuove variabili, anche se l'integrando non diventa più semplice.

::: example ex:cov-hyperbolas (Una regione tra due iperboli)
Sia $E$ la regione nel primo quadrante compresa tra le iperboli $xy = 1$ e $xy = 2$ e tra le rette $y = x$ e $y = 2x$. Nelle nuove variabili $u = xy$ e $v = y/x$ diventa il quadrato $D = [1, 2]^2$. Risolviamo rispetto alle variabili vecchie: $uv = y^2$ e $u/v = x^2$, quindi
$$ \boldsymbol{\Phi}(u, v) = \big( \sqrt{u/v}, \ \sqrt{uv} \big) , $$
che è un diffeomorfismo dal quadrante aperto $u, v > 0$ al quadrante aperto $x, y > 0$, con inversa $(x, y) \mapsto (xy, y/x)$. È più comodo calcolare il determinante jacobiano dell'inversa e usare che il prodotto dei due determinanti è 1:
$$ \frac{\partial(u, v)}{\partial(x, y)} = \det \begin{bmatrix} y & x \\ -y/x^2 & 1/x \end{bmatrix} = \frac{y}{x} + \frac{y}{x} = 2v , \qquad \frac{\partial(x, y)}{\partial(u, v)} = \frac{1}{2v} . $$
Quindi l'area di $E$ è $\iint_D \frac{1}{2v} \, du \, dv = \frac12 \ln 2$, e
$$ \iint_E xy \, dA = \int_1^2 \int_1^2 \frac{u}{2v} \, du \, dv = \frac32 \cdot \frac12 \ln 2 = \frac34 \ln 2 \approx 0.520 . $$
:::

::: pitfall pit:cov-covering-twice
L'applicazione deve essere iniettiva, almeno sull'interno di $D$. L'applicazione polare manda $[0, 1] \times [0, 4\pi]$ sul disco unitario, ma copre il disco due volte, e $\iint r \, dr \, d\theta = 2\pi$ su questo rettangolo è il doppio dell'area del disco. Anche il valore assoluto conta. Senza di esso, un'applicazione che inverte l'orientamento, come $(u, v) \mapsto (v, u)$, darebbe aree negative.
:::

::: check chk:cov-theorem
1. Calcola $\partial(x, y)/\partial(u, v)$ per $x = u^2 - v^2$, $y = 2uv$.
2. Calcola $\iint_E \frac{y}{x} \, dA$ per la regione $E$ dell'@ex:cov-hyperbolas.
3. Per l'applicazione $\Phi(u) = u^2$ su $[-1, 1]$, la formula darebbe $\int_{[0,1]} f = \int_{-1}^1 f(u^2) \, 2|u| \, du$. Verifica che questa è falsa per $f = 1$ e indica quale ipotesi non vale.
:::
