---
title: Dipendenza differenziabile
source: content/N4-ordinary-differential-equations/04-dependence/04-dep-differentiable.md
source_hash: "7ee231a7"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che la derivata trovata nella sezione precedente esiste quando $D_{\mathbf{x}} \mathbf{f}$ è continua. La dimostrazione è un secondo uso del metodo del @lem:dep-near: confrontare due soluzioni, ma ora con l'approssimazione lineare, e stimare il resto con la disuguaglianza di Grönwall.

## Il teorema

Sia $U \subseteq \mathbb{R} \times \mathbb{R}^n$ aperto, e siano $\mathbf{f}$ e $D_{\mathbf{x}} \mathbf{f}$ continue su $U$. Allora $\mathbf{f}$ è localmente lipschitziana in $\mathbf{x}$ (@prop:exu-c1-lipschitz). Fissiamo $t_0$. Per $\boldsymbol{\xi}$ con $(t_0, \boldsymbol{\xi}) \in U$, sia $\mathbf{x}(t; \boldsymbol{\xi})$ la soluzione massimale con $\mathbf{x}(t_0; \boldsymbol{\xi}) = \boldsymbol{\xi}$, e sia $X(t; \boldsymbol{\xi})$ la soluzione dell'equazione variazionale @eq:dep-variational lungo essa. Come nella @prop:dep-flow-continuous, l'insieme $\Omega_{t_0}$ delle coppie $(t, \boldsymbol{\xi})$ dove $\mathbf{x}(t; \boldsymbol{\xi})$ è definita è aperto. Su $\mathbb{R}^{n \times n}$ usiamo la norma operatore.

::: theorem thm:dep-differentiable (Dipendenza differenziabile dal dato iniziale)
L'applicazione $(t, \boldsymbol{\xi}) \mapsto \mathbf{x}(t; \boldsymbol{\xi})$ è di classe $C^1$ su $\Omega_{t_0}$, e
$$ D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi}) = X(t; \boldsymbol{\xi}) . $$ {#eq:dep-derivative}
In particolare, il flusso di un sistema autonomo con un campo di classe $C^1$ è di classe $C^1$ su $\Omega$, e $D\varphi_t(\boldsymbol{\xi})$ è la soluzione dell'equazione variazionale lungo $t \mapsto \varphi_t(\boldsymbol{\xi})$.
:::

::: proof
Fissiamo $\boldsymbol{\xi}$, e scriviamo $\mathbf{x}(t) = \mathbf{x}(t; \boldsymbol{\xi})$, $A(t) = D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t))$ e $X(t) = X(t; \boldsymbol{\xi})$. Sia $t_1 > t_0$ nell'intervallo massimale. Il caso $t_1 < t_0$ segue invertendo il tempo, come prima.

*Passo 1: la derivata.* Prendiamo $r$, $K_r$, $L$ e $\delta$ come nella dimostrazione del @lem:dep-near, e sia $C = e^{L(t_1 - t_0)}$. Per $\lVert \mathbf{h} \rVert < \delta$ la soluzione $\mathbf{y}(t) = \mathbf{x}(t; \boldsymbol{\xi} + \mathbf{h})$ esiste su $[t_0, t_1]$, e $\lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le C \lVert \mathbf{h} \rVert$. L'applicazione $D_{\mathbf{x}} \mathbf{f}$ è continua sull'insieme compatto $K_r$, quindi lì è limitata da un certo $M > 0$ ed è uniformemente continua (@thm:uniform-continuity-rn). Sia $\eta > 0$, e prendiamo $\rho \in (0, r]$ tale che $\lVert D_{\mathbf{x}} \mathbf{f}(t, \mathbf{u}) - D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t)) \rVert \le \eta$ ogni volta che $\lVert \mathbf{u} - \mathbf{x}(t) \rVert < \rho$.

Sia $\lVert \mathbf{h} \rVert < \min(\delta, \rho / C)$, e sia
$$ \mathbf{r}(t) = \mathbf{y}(t) - \mathbf{x}(t) - X(t) \mathbf{h} . $$
Allora $\mathbf{r}(t_0) = \boldsymbol{\xi} + \mathbf{h} - \boldsymbol{\xi} - \mathbf{h} = \mathbf{0}$, e
$$ \mathbf{r}' = \mathbf{f}(t, \mathbf{y}) - \mathbf{f}(t, \mathbf{x}) - A(t) X(t) \mathbf{h} = \big[ \mathbf{f}(t, \mathbf{y}) - \mathbf{f}(t, \mathbf{x}) - A(t)(\mathbf{y} - \mathbf{x}) \big] + A(t) \mathbf{r} . $$
Per $t$ fisso, l'applicazione $\mathbf{g}(\mathbf{u}) = \mathbf{f}(t, \mathbf{u}) - A(t) \mathbf{u}$ sulla palla $B(\mathbf{x}(t), \rho)$ ha derivata $D_{\mathbf{x}} \mathbf{f}(t, \mathbf{u}) - D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t))$, di norma al massimo $\eta$. La palla è convessa e contiene $\mathbf{x}(t)$ e $\mathbf{y}(t)$. Quindi per il @cor:chain-convex-lipschitz la parentesi quadra ha norma al massimo $\eta \lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le \eta C \lVert \mathbf{h} \rVert$. Integriamo da $t_0$:
$$ \lVert \mathbf{r}(t) \rVert \le \int_{t_0}^t \big( M \lVert \mathbf{r}(s) \rVert + \eta C \lVert \mathbf{h} \rVert \big) \, ds . $$
Il @cor:dep-gronwall-affine con le costanti $0$, $M$ e $\eta C \lVert \mathbf{h} \rVert$ dà
$$ \lVert \mathbf{r}(t) \rVert \le \frac{\eta C}{M} \big( e^{M(t_1 - t_0)} - 1 \big) \lVert \mathbf{h} \rVert \qquad (t_0 \le t \le t_1) . $$
Il fattore davanti a $\lVert \mathbf{h} \rVert$ è piccolo quanto si vuole, per la scelta di $\eta$. Quindi $\mathbf{r}(t) / \lVert \mathbf{h} \rVert \to \mathbf{0}$ per $\mathbf{h} \to \mathbf{0}$, uniformemente in $t \in [t_0, t_1]$. Questa è l'@eq:dep-derivative.

*Passo 2: continuità della derivata.* Sia $\boldsymbol{\eta}_k \to \boldsymbol{\xi}$, e siano $\mathbf{x}_k$, $A_k$ e $X_k$ relativi a $\boldsymbol{\eta}_k$. Per il @lem:dep-near, $\mathbf{x}_k \to \mathbf{x}$ uniformemente su $[t_0, t_1]$, e per $k$ grande il grafico di $\mathbf{x}_k$ sta in $K_r$. Per la continuità uniforme di $D_{\mathbf{x}} \mathbf{f}$ su $K_r$, $\varepsilon_k = \max_{[t_0, t_1]} \lVert A_k(t) - A(t) \rVert \to 0$. Per l'@ex:dep-gronwall-norm, $\lVert X_k(t) \rVert \le e^{M(t_1 - t_0)} = B$. La differenza $Z_k = X_k - X$ risolve
$$ Z_k' = A(t) Z_k + \big( A_k(t) - A(t) \big) X_k , \qquad Z_k(t_0) = 0 , $$
quindi $\lVert Z_k(t) \rVert \le \int_{t_0}^t \big( M \lVert Z_k(s) \rVert + \varepsilon_k B \big) \, ds$, e il @cor:dep-gronwall-affine dà $\lVert Z_k(t) \rVert \le (\varepsilon_k B / M)(e^{M(t_1 - t_0)} - 1) \to 0$, uniformemente in $t$. Insieme alla continuità di ogni $X$ in $t$, ciò dimostra che $(t, \boldsymbol{\eta}) \mapsto X(t; \boldsymbol{\eta})$ è continua.

*Passo 3: classe $C^1$.* Le derivate parziali di $\mathbf{x}(t; \boldsymbol{\xi})$ rispetto a $\boldsymbol{\xi}$ sono le colonne di $X(t; \boldsymbol{\xi})$, e la derivata parziale rispetto a $t$ è $\mathbf{f}(t, \mathbf{x}(t; \boldsymbol{\xi}))$. Entrambe sono continue su $\Omega_{t_0}$, per il Passo 2 e la @prop:dep-parameters. Per il @thm:c1-implies-differentiable l'applicazione è di classe $C^1$.
:::

Per un campo di classe $C^1$ ogni applicazione al tempo $t$, $\varphi_t$, è di classe $C^1$ sull'insieme aperto $W_t$, e lo è anche la sua inversa $\varphi_{-t}$. Quindi $\varphi_t$ è un [[diffeomorphism|diffeomorfismo]] di $W_t$ su $W_{-t}$. La sua derivata $X(t)$ è invertibile, e la sezione successiva dà una formula per il suo determinante.

L'ipotesi è necessaria. Il campo $f(x) = |x|$ è lipschitziano ma non derivabile in $0$, e il suo flusso è $\varphi_t(\xi) = \xi e^t$ per $\xi \ge 0$ e $\varphi_t(\xi) = \xi e^{-t}$ per $\xi < 0$. Per $t \ne 0$ l'applicazione al tempo $t$ ha un punto angoloso in $\xi = 0$, con le derivate unilaterali $e^t$ e $e^{-t}$.

## Derivate superiori

Se $\mathbf{f}$ ha più derivate, ne ha anche la soluzione. La dimostrazione applica il teorema al sistema più grande formato da $\mathbf{x}$ e $X$ insieme.

::: corollary cor:dep-ck (Campi di classe $C^k$)
Sia $\mathbf{f}$ di classe $C^k$ su $U$, con $k \ge 1$. Allora $(t, \boldsymbol{\xi}) \mapsto \mathbf{x}(t; \boldsymbol{\xi})$ è di classe $C^k$ su $\Omega_{t_0}$.
:::

::: proof
Per induzione su $k$. Il caso $k = 1$ è il @thm:dep-differentiable. Sia $k \ge 2$, e consideriamo il sistema
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}) , \qquad Y' = D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}) Y $$
per $(\mathbf{x}, Y) \in \mathbb{R}^n \times \mathbb{R}^{n \times n}$. Il suo membro di destra è di classe $C^{k - 1}$. Per l'ipotesi induttiva, la sua soluzione con dato iniziale $(\boldsymbol{\xi}, \Xi)$ in $t_0$ è di classe $C^{k - 1}$ in $(t, \boldsymbol{\xi}, \Xi)$. Con $\Xi = I$ le sue componenti sono $\mathbf{x}(t; \boldsymbol{\xi})$ e $X(t; \boldsymbol{\xi})$. Quindi tutte le derivate parziali prime di $\mathbf{x}(t; \boldsymbol{\xi})$, cioè $\mathbf{f}(t, \mathbf{x}(t; \boldsymbol{\xi}))$ e le colonne di $X(t; \boldsymbol{\xi})$, sono di classe $C^{k - 1}$, e $\mathbf{x}$ è di classe $C^k$.
:::

Per un campo di classe $C^\infty$, come un campo polinomiale o il pendolo, il flusso è di classe $C^\infty$.

## Parametri e tempi iniziali

Il trucco della @prop:dep-parameters dà la derivata rispetto a un parametro. Sia $\mathbf{f}(t, \mathbf{x}, \boldsymbol{\mu})$ di classe $C^1$, e scriviamo $\mathbf{x}(t; \boldsymbol{\mu})$ per la soluzione con dato iniziale fisso $\mathbf{x}(t_0) = \boldsymbol{\xi}$.

::: corollary cor:dep-parameter-derivative (La derivata rispetto a un parametro)
La soluzione $\mathbf{x}(t; \boldsymbol{\mu})$ è di classe $C^1$ in $(t, \boldsymbol{\mu})$, e $Z(t) = D_{\boldsymbol{\mu}} \mathbf{x}(t; \boldsymbol{\mu})$, una matrice $n \times m$, risolve
$$ Z' = D_{\mathbf{x}} \mathbf{f}\big(t, \mathbf{x}(t), \boldsymbol{\mu}\big) Z + D_{\boldsymbol{\mu}} \mathbf{f}\big(t, \mathbf{x}(t), \boldsymbol{\mu}\big) , \qquad Z(t_0) = 0 . $$ {#eq:dep-parameter-variational}
:::

::: proof
Il sistema $\mathbf{x}' = \mathbf{f}(t, \mathbf{x}, \mathbf{m})$, $\mathbf{m}' = \mathbf{0}$ ha un membro di destra di classe $C^1$ in $(\mathbf{x}, \mathbf{m})$, con matrice jacobiana $\begin{bmatrix} A(t) & B(t) \\ 0 & 0 \end{bmatrix}$, dove $A = D_{\mathbf{x}} \mathbf{f}$ e $B = D_{\boldsymbol{\mu}} \mathbf{f}$ lungo la soluzione. Per il @thm:dep-differentiable la sua soluzione è di classe $C^1$ rispetto al dato iniziale $(\boldsymbol{\xi}, \boldsymbol{\mu})$. La derivata rispetto al dato iniziale di $\mathbf{m}$ è la colonna di blocchi a destra $\begin{bmatrix} Z \\ W \end{bmatrix}$ della soluzione dell'equazione variazionale, con dato iniziale $\begin{bmatrix} 0 \\ I \end{bmatrix}$. L'equazione variazionale dà $W' = 0$, quindi $W = I$, e allora $Z' = AZ + B$.
:::

L'equazione @eq:dep-parameter-variational è l'equazione variazionale con un termine sorgente.

::: example ex:dep-secular (Una frequenza sbagliata)
L'oscillatore $x'' = -\omega^2 x$ con $x(0) = 1$, $x'(0) = 0$ ha soluzione $x(t; \omega) = \cos \omega t$. La sua derivata rispetto a $\omega$ è
$$ z(t) = \frac{\partial x}{\partial \omega} = -t \sin \omega t . $$
Possiamo trovare $z$ anche dall'@eq:dep-parameter-variational senza usare la formula per $x$. Deriviamo $x'' = -\omega^2 x$ rispetto a $\omega$: $z'' = -\omega^2 z - 2\omega x$, con $z(0) = z'(0) = 0$. Per $\omega = 1$ l'equazione è $z'' + z = -2\cos t$, un oscillatore forzato in risonanza, e la sua soluzione cresce come $t$ (@prop:lsys-resonance). L'ampiezza di $z$ cresce senza limite, benché tutte le soluzioni $\cos \omega t$ restino limitate. Un errore $\Delta\omega$ nella frequenza produce un errore di circa $t\, \Delta\omega$ nella fase, e dopo il tempo $\pi/\Delta\omega$ le due oscillazioni hanno segni opposti.
:::

Termini come $t \sin \omega t$, che crescono col tempo benché il moto sia limitato, si chiamano termini secolari. Mostrano che la variazione al primo ordine rispetto a un parametro può essere buona per molto tempo e non dare comunque una stima valida per ogni tempo.

La derivata rispetto al tempo iniziale segue nello stesso modo. Se $\mathbf{x}(t; t_0, \boldsymbol{\xi})$ è la soluzione con $\mathbf{x}(t_0) = \boldsymbol{\xi}$, allora
$$ \frac{\partial \mathbf{x}}{\partial t_0}(t; t_0, \boldsymbol{\xi}) = -X(t) \, \mathbf{f}(t_0, \boldsymbol{\xi}) , $$
dove $X$ risolve l'equazione variazionale con $X(t_0) = I$. Per vederlo, osserva che $\mathbf{x}(t; t_0 + s, \mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi})) = \mathbf{x}(t; t_0, \boldsymbol{\xi})$, poiché entrambi i membri sono la stessa soluzione. Deriviamo in $s$ in $s = 0$ con la regola della catena; questo è l'@exr:dep-initial-time.

::: check chk:dep-differentiable
1. La soluzione di $x' = \mu x$, $x(0) = 1$ è $e^{\mu t}$. Verifica che $z = \partial x / \partial \mu$ risolve l'@eq:dep-parameter-variational.
2. Il flusso di $x' = x^{1/3}$ vicino a $0$ è coperto dal @thm:dep-differentiable?
3. Perché la dimostrazione del @thm:dep-differentiable richiede la continuità uniforme di $D_{\mathbf{x}} \mathbf{f}$ su un insieme compatto, e non solo la sua continuità nei punti della soluzione?
:::
