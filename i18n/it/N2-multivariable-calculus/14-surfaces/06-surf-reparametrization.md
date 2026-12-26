---
title: Indipendenza dalla parametrizzazione
source: content/N2-multivariable-calculus/14-surfaces/06-surf-reparametrization.md
source_hash: "42f9c663"
translator: agent
reviewed_by: ""
---

Una superficie ha molte parametrizzazioni. L'emisfero superiore della sfera unitaria è un pezzo della parametrizzazione sferica dell'@ex:surf-sphere, ed è anche il grafico di $\sqrt{1 - x^2 - y^2}$ sul disco unitario. Abbiamo definito l'area, l'integrale di superficie e il flusso con una parametrizzazione, quindi dobbiamo mostrare che i numeri appartengono alla superficie e non alla parametrizzazione. Per le curve questo era il @thm:line-integral-reparametrization. Per le superfici lo strumento è il teorema di cambio di variabili del Capitolo 11.

## Cambio dei parametri

Sia $\mathbf{r}$ una parametrizzazione regolare su $D$, definita su un aperto $U \supseteq D$. Sia $\tilde{U}$ un aperto e sia $\boldsymbol{\phi} \colon \tilde{U} \to U$ un diffeomorfismo (@def:diffeomorphism), una biiezione di classe $C^1$ con inversa anch'essa di classe $C^1$. Scriviamo $\boldsymbol{\phi}(s, t) = (u(s, t), v(s, t))$. Sia $\tilde{D} \subseteq \tilde{U}$ una regione con $\boldsymbol{\phi}(\tilde{D}) = D$. Allora
$$ \tilde{\mathbf{r}} = \mathbf{r} \circ \boldsymbol{\phi} , \qquad \tilde{\mathbf{r}}(s, t) = \mathbf{r}\big( u(s, t), \ v(s, t) \big) , $$
è una superficie parametrizzata su $\tilde{D}$ con la stessa immagine $S$. La chiamiamo una [riparametrizzazione]{.idx} di $\mathbf{r}$.

::: lemma lem:surf-normal-reparametrization (La normale sotto un cambio di parametri)
In questa situazione,
$$ \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t = \det D\boldsymbol{\phi}(s, t) \; \big( \mathbf{r}_u \times \mathbf{r}_v \big)\big( \boldsymbol{\phi}(s, t) \big) . $$ {#eq:surf-normal-reparametrization}
:::

::: proof
Per la regola della catena (@thm:chain-rule-rn), con $\mathbf{r}_u$ e $\mathbf{r}_v$ valutate in $\boldsymbol{\phi}(s, t)$,
$$ \tilde{\mathbf{r}}_s = u_s \, \mathbf{r}_u + v_s \, \mathbf{r}_v , \qquad \tilde{\mathbf{r}}_t = u_t \, \mathbf{r}_u + v_t \, \mathbf{r}_v . $$
Il prodotto vettoriale è lineare in ciascun fattore (@prop:cross-rules), quindi
$$ \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t = u_s u_t \, \mathbf{r}_u \times \mathbf{r}_u + u_s v_t \, \mathbf{r}_u \times \mathbf{r}_v + v_s u_t \, \mathbf{r}_v \times \mathbf{r}_u + v_s v_t \, \mathbf{r}_v \times \mathbf{r}_v . $$
Il primo e l'ultimo termine sono $\mathbf{0}$, e $\mathbf{r}_v \times \mathbf{r}_u = -\mathbf{r}_u \times \mathbf{r}_v$. Ciò che resta è $(u_s v_t - v_s u_t) \, \mathbf{r}_u \times \mathbf{r}_v$, e $u_s v_t - v_s u_t$ è il determinante della matrice jacobiana di $\boldsymbol{\phi}$.
:::

::: lean lem:surf-normal-reparametrization
:::

Un diffeomorfismo ha $\det D\boldsymbol{\phi} \ne 0$ in ogni punto, poiché $D\boldsymbol{\phi}$ ha inversa $D(\boldsymbol{\phi}^{-1})$ per la regola della catena. Quindi il lemma mostra che $\tilde{\mathbf{r}}$ è ancora una parametrizzazione regolare, e che le normali delle due parametrizzazioni stanno sulla stessa retta. Hanno lo stesso verso dove $\det D\boldsymbol{\phi} > 0$ e verso opposto dove $\det D\boldsymbol{\phi} < 0$.

## Area e integrali di superficie

::: theorem thm:surface-area-reparametrization (L'area non dipende dalla parametrizzazione)
Nella situazione del lemma, sia $f$ una funzione continua su $S$. Allora
$$ \iint_{\tilde{D}} f\big( \tilde{\mathbf{r}}(s, t) \big) \, \lVert \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t \rVert \, dA = \iint_D f\big( \mathbf{r}(u, v) \big) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA . $$
In particolare, per $f = 1$, entrambe le parametrizzazioni danno la stessa area.
:::

::: proof
Sia $g(u, v) = f(\mathbf{r}(u, v)) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert$, una funzione continua su $D$. Per l'@eq:surf-normal-reparametrization, l'integrando a sinistra è
$$ f\big( \mathbf{r}(\boldsymbol{\phi}(s, t)) \big) \, \big| \det D\boldsymbol{\phi}(s, t) \big| \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \big( \boldsymbol{\phi}(s, t) \big) = g\big( \boldsymbol{\phi}(s, t) \big) \, \big| \det D\boldsymbol{\phi}(s, t) \big| . $$
Per il teorema di cambio di variabili (@thm:change-of-variables), il suo integrale su $\tilde{D}$ è l'integrale di $g$ su $\boldsymbol{\phi}(\tilde{D}) = D$.
:::

::: lean thm:surface-area-reparametrization
:::

L'elemento d'area si trasforma come $d\tilde{S} = dS$: il fattore $|\det D\boldsymbol{\phi}|$ del lemma è lo stesso fattore per cui $\boldsymbol{\phi}$ dilata l'area del dominio dei parametri, e il teorema di cambio di variabili lo elimina.

## Flusso

Per il flusso il segno del determinante resta, poiché l'integrando contiene $\tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t$ stesso e non la sua lunghezza.

::: theorem thm:flux-reparametrization (Il flusso non dipende dalla parametrizzazione)
Nella situazione del lemma, sia $\mathbf{F}$ un campo vettoriale continuo su un aperto che contiene $S$. Supponiamo che $\tilde{D}$ sia connesso per cammini. Allora $\det D\boldsymbol{\phi}$ ha lo stesso segno in tutti i punti di $\tilde{D}$, e
$$ \iint_{\tilde{D}} \mathbf{F}(\tilde{\mathbf{r}}) \cdot \big( \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t \big) \, dA = \pm \iint_D \mathbf{F}(\mathbf{r}) \cdot \big( \mathbf{r}_u \times \mathbf{r}_v \big) \, dA , $$
con il segno $+$ se $\det D\boldsymbol{\phi} > 0$ e il segno $-$ se $\det D\boldsymbol{\phi} < 0$.
:::

::: proof
La funzione $\det D\boldsymbol{\phi}$ è continua e non è mai nulla sull'insieme connesso per cammini $\tilde{D}$, quindi ha un solo segno per il teorema dei valori intermedi (@prop:path-connected-ivt). Sia $\varepsilon = \pm 1$ questo segno, così che $\det D\boldsymbol{\phi} = \varepsilon \, |\det D\boldsymbol{\phi}|$. Sia $g(u, v) = \mathbf{F}(\mathbf{r}(u, v)) \cdot (\mathbf{r}_u \times \mathbf{r}_v)$. Per il lemma l'integrando a sinistra è
$$ \det D\boldsymbol{\phi}(s, t) \; g\big( \boldsymbol{\phi}(s, t) \big) = \varepsilon \, g\big( \boldsymbol{\phi}(s, t) \big) \, \big| \det D\boldsymbol{\phi}(s, t) \big| , $$
e il teorema di cambio di variabili trasforma il suo integrale in $\varepsilon \iint_D g \, dA$.
:::

::: lean thm:flux-reparametrization
:::

Quindi il flusso dipende solo dalla superficie e dalla sua orientazione. Due parametrizzazioni che inducono la stessa orientazione, con $\det D\boldsymbol{\phi} > 0$, danno lo stesso flusso. Due parametrizzazioni con orientazioni opposte danno flussi di segno opposto.

::: example ex:surf-swap-parameters (Scambio dei parametri)
Sia $\tilde{\mathbf{r}}(s, t) = \mathbf{r}(t, s)$, così che $\boldsymbol{\phi}(s, t) = (t, s)$ e $\det D\boldsymbol{\phi} = -1$. Allora $\tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t = \mathbf{r}_v \times \mathbf{r}_u = -\mathbf{r}_u \times \mathbf{r}_v$. L'ordine dei parametri fissa l'orientazione. La sfera con i parametri $(\theta, \varphi)$ invece di $(\varphi, \theta)$ ha la normale interna, e dà il flusso $-4\pi a^3$ nell'@ex:surf-radial-flux.
:::

## Due parametrizzazioni con punti problematici

I teoremi richiedono un diffeomorfismo su un aperto, e le due parametrizzazioni dell'emisfero non sono legate in questo modo. Il cambio di parametri $(\varphi, \theta) \mapsto (\sin\varphi \cos\theta, \sin\varphi \sin\theta)$ dalla parametrizzazione sferica al grafico è quello delle coordinate polari con raggio $\sin\varphi$. Non è iniettiva sul lato $\varphi = 0$, e il suo determinante $\sin\varphi \cos\varphi$ è nullo sui lati $\varphi = 0$ e $\varphi = \pi/2$. Il teorema di cambio di variabili del Capitolo 11 ammette punti problematici di questo tipo su un insieme di misura nulla, e lo fanno anche i due teoremi qui sopra, con la stessa dimostrazione. Qui la parametrizzazione del grafico ha anche un secondo problema.

::: example ex:surf-hemisphere-graph (L'emisfero come grafico)
L'emisfero superiore della sfera di raggio $a$ è il grafico di $f(x, y) = \sqrt{a^2 - x^2 - y^2}$ sul disco di raggio $a$. Allora $f_x = -x/f$ e $f_y = -y/f$, quindi
$$ \sqrt{1 + f_x^2 + f_y^2} = \sqrt{\frac{f^2 + x^2 + y^2}{f^2}} = \frac{a}{\sqrt{a^2 - x^2 - y^2}} . $$
Questa funzione non è limitata vicino alla circonferenza $x^2 + y^2 = a^2$, dove $f$ non ha derivata, quindi il grafico non è una parametrizzazione sul disco chiuso. Sul disco più piccolo di raggio $b < a$, le coordinate polari danno
$$ \int_0^{2\pi} \int_0^b \frac{a \, r}{\sqrt{a^2 - r^2}} \, dr \, d\theta = 2\pi a \big( a - \sqrt{a^2 - b^2} \big) . $$
Per $b \to a$ questo tende a $2\pi a^2$, l'area dell'emisfero per la @prop:sphere-area. Il grafico dà l'area corretta come limite, un integrale improprio.
:::

## Il piano tangente a una superficie

Ora possiamo completare un ragionamento della @sec:surf-normal. Sia $\mathbf{p}$ un punto liscio di una superficie $S$, e siano $\mathbf{r}$ e $\tilde{\mathbf{r}}$ due parametrizzazioni regolari, ciascuna iniettiva sul proprio dominio, che coprono tutti i punti di $S$ vicino a $\mathbf{p}$. Vicino a $\mathbf{p}$ l'applicazione $\boldsymbol{\phi} = \mathbf{r}^{-1} \circ \tilde{\mathbf{r}}$ cambia i parametri di una parametrizzazione in quelli dell'altra. Il teorema della funzione inversa del Capitolo 8 (@thm:inverse-function) mostra che $\boldsymbol{\phi}$ è un diffeomorfismo tra insiemi aperti attorno ai parametri di $\mathbf{p}$; non diamo i dettagli. Allora il @lem:surf-normal-reparametrization mostra che le due normali in $\mathbf{p}$ sono proporzionali. Quindi le due parametrizzazioni danno lo stesso piano tangente in $\mathbf{p}$, e la stessa coppia $\pm \mathbf{n}$ di versori normali.

::: check chk:surf-reparametrization
1. Sia $\mathbf{r}$ la parametrizzazione del grafico $(x, y, x^2 + y^2)$ sul disco unitario, e sia $\tilde{\mathbf{r}}(r, \theta) = \mathbf{r}(r\cos\theta, r\sin\theta)$ su $[0, 1] \times [0, 2\pi]$. Calcola $\tilde{\mathbf{r}}_r \times \tilde{\mathbf{r}}_\theta$, e verifica il @lem:surf-normal-reparametrization con $\det D\boldsymbol{\phi} = r$.
2. $\tilde{\mathbf{r}}$ induce l'orientazione verso l'alto o verso il basso del paraboloide?
:::
