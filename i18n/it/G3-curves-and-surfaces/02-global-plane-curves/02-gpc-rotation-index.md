---
title: L'indice di rotazione
source: content/G3-curves-and-surfaces/02-global-plane-curves/02-gpc-rotation-index.md
source_hash: "f5016346"
translator: agent
reviewed_by: ""
---

Percorri una volta una curva chiusa e osserva la direzione in cui guardi. Quando torni al punto di partenza guardi nella stessa direzione, quindi la direzione ha compiuto un numero intero di giri. Questo numero è l'indice di rotazione. Questa sezione lo definisce con una funzione angolo, dimostra che non dipende dalle scelte fatte e che non cambia quando la curva si deforma passando per curve regolari.

## Curve chiuse e il loro indice

Una curva chiusa regolare $\boldsymbol{\gamma} : [a, b] \to \mathbb{R}^2$ di classe $C^k$ è una curva il cui prolungamento periodico a $\mathbb{R}$, di periodo $b - a$, è di classe $C^k$. Per $k = 1$ questo significa $\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$ e $\boldsymbol{\gamma}'(a) = \boldsymbol{\gamma}'(b)$. Il suo versore tangente $\mathbf{T} = \boldsymbol{\gamma}'/\lVert \boldsymbol{\gamma}' \rVert$ è continuo su $[a, b]$, quindi ha una funzione angolo $\theta$ per il @thm:gpc-lifting. Poiché $\mathbf{e}(\theta(b)) = \mathbf{T}(b) = \mathbf{T}(a) = \mathbf{e}(\theta(a))$, la differenza $\theta(b) - \theta(a)$ è un multiplo di $2\pi$.

::: definition def:gpc-rotation-index (Indice di rotazione)
L'**indice di rotazione** di una curva chiusa regolare piana $\boldsymbol{\gamma}$ di classe $C^1$ su $[a, b]$ è l'intero
$$ n_{\boldsymbol{\gamma}} = \frac{\theta(b) - \theta(a)}{2\pi} , $$
dove $\theta$ è una funzione angolo di $\boldsymbol{\gamma}$.
:::

::: lean def:gpc-rotation-index
:::

::: theorem thm:gpc-rotation-integer (Proprietà dell'indice di rotazione)
Sia $\boldsymbol{\gamma}$ una curva chiusa regolare piana di classe $C^1$ su $[a, b]$.

1. L'intero $n_{\boldsymbol{\gamma}}$ non dipende dalla scelta della funzione angolo.
2. Non cambia con una riparametrizzazione $t = h(u)$ con $h' > 0$, e cambia segno con l'inversione $u \mapsto \boldsymbol{\gamma}(a + b - u)$.
3. Non dipende dal punto iniziale: la stessa curva percorsa da $c$ a $c + (b - a)$ ha lo stesso indice.
4. Se $\boldsymbol{\gamma}$ è di classe $C^2$ con lunghezza $L$ e $\boldsymbol{\beta}$ è la sua parametrizzazione per lunghezza d'arco, allora
$$ n_{\boldsymbol{\gamma}} = \frac{1}{2\pi} \int_0^L \kappa_s(s)\,ds . $$ {#eq:gpc-index-integral}
:::

::: proof
1. Due funzioni angolo differiscono per una costante, che si semplifica in $\theta(b) - \theta(a)$.

2. Se $\tilde{\boldsymbol{\gamma}} = \boldsymbol{\gamma} \circ h$ con $h' > 0$, allora $\tilde{\boldsymbol{\gamma}}' = h'\,(\boldsymbol{\gamma}' \circ h)$ ha versore tangente $\mathbf{T} \circ h$, quindi $\theta \circ h$ è una funzione angolo di $\tilde{\boldsymbol{\gamma}}$. Assume gli stessi valori agli estremi. La curva invertita ha versore tangente $-\mathbf{T}(a + b - u) = \mathbf{e}(\theta(a + b - u) + \pi)$, quindi il suo angolo varia di $\theta(a) - \theta(b)$.

3. Prolunghiamo $\boldsymbol{\gamma}$ in modo periodico a $\mathbb{R}$ e prendiamo una funzione angolo $\theta$ su $\mathbb{R}$, per l'osservazione dopo il @thm:gpc-lifting. La funzione $t \mapsto \theta(t + b - a) - \theta(t)$ è continua e assume valori in $2\pi\mathbb{Z}$, quindi è costante. Il suo valore in $t = c$ è $2\pi$ volte l'indice calcolato da $c$, e il suo valore in $t = a$ è $2\pi n_{\boldsymbol{\gamma}}$.

4. Per la parte 2 possiamo usare $\boldsymbol{\beta}$, e per la @prop:gpc-angle-derivative la sua funzione angolo soddisfa $\theta' = \kappa_s$. Integriamo da $0$ a $L$.
:::

L'integrale dell'@eq:gpc-index-integral è la rotazione totale con segno della tangente. Alcuni testi lo prendono come definizione dell'indice di rotazione. Questo funziona solo per curve di classe $C^2$, mentre la definizione con la funzione angolo richiede solo $C^1$.

## L'indice come numero di avvolgimento

N2 ha misurato quante volte una curva chiusa gira attorno a un punto con il numero di avvolgimento della @def:winding-number. Anche l'indice di rotazione è un numero di avvolgimento, quello della curva delle velocità $\boldsymbol{\gamma}'$, che non passa mai per $\mathbf{0}$ perché $\boldsymbol{\gamma}$ è regolare.

::: proposition prop:gpc-winding-tangent (L'indice di rotazione come numero di avvolgimento)
Per una curva chiusa regolare piana $\boldsymbol{\gamma}$ di classe $C^2$, $n_{\boldsymbol{\gamma}} = w(\boldsymbol{\gamma}', \mathbf{0})$.
:::

::: proof
La curva $\boldsymbol{\gamma}' = (x', y')$ è chiusa e di classe $C^1$. Per l'@eq:li-winding,
$$ w(\boldsymbol{\gamma}', \mathbf{0}) = \frac{1}{2\pi} \int_a^b \frac{x'y'' - y'x''}{x'^2 + y'^2}\,dt = \frac{1}{2\pi} \int_a^b \kappa_s\, \lVert \boldsymbol{\gamma}' \rVert\,dt , $$
per l'@eq:gpc-signed-formula. Con $ds = \lVert \boldsymbol{\gamma}' \rVert\,dt$, l'ultimo integrale è $\int_0^L \kappa_s\,ds$, e l'@eq:gpc-index-integral completa la dimostrazione.
:::

La dimostrazione del @thm:winding-integer in N2 costruiva una funzione angolo di $\boldsymbol{\gamma}(t) - \mathbf{p}$ per integrazione. Quel metodo richiede una curva di classe $C^1$ lungo la quale integrare, ed è per questo che la proposizione chiede una $\boldsymbol{\gamma}$ di classe $C^2$. Il teorema di sollevamento richiede solo la continuità.

::: example ex:gpc-index-examples (Circonferenze, la figura a otto e la limaçon)
La circonferenza $(\cos kt, \sin kt)$, $0 \le t \le 2\pi$, compie $k$ giri. La sua funzione angolo è $kt + \pi/2$, quindi il suo indice è $k$, per ogni intero $k \ne 0$.

La figura a otto $\boldsymbol{\gamma}(t) = (\sin t, \sin t\cos t)$, $0 \le t \le 2\pi$, ha $\boldsymbol{\gamma}'(t) = (\cos t, \cos 2t) \ne \mathbf{0}$. Sia $R(x, y) = (-x, y)$ la riflessione rispetto all'asse $y$. Allora $\boldsymbol{\gamma}(t + \pi) = R\boldsymbol{\gamma}(t)$, quindi il secondo laccio è l'immagine speculare del primo. Se $\theta$ è una funzione angolo su $[0, \pi]$, allora $R\,\mathbf{e}(\alpha) = \mathbf{e}(\pi - \alpha)$ mostra che $\pi - \theta(t - \pi)$ è una funzione angolo su $[\pi, 2\pi]$. I due pezzi coincidono in $t = \pi$ a meno di un multiplo di $2\pi$, che aggiungiamo al secondo. La seconda metà ruota quindi di $-(\theta(\pi) - \theta(0))$, la prima di $\theta(\pi) - \theta(0)$, e l'indice è $0$.

La limaçon $\boldsymbol{\gamma}(t) = (\tfrac12 + \cos t)(\cos t, \sin t)$ della @fig:li-winding-number si tratta più facilmente in notazione complessa, con $\boldsymbol{\gamma} = \tfrac12 e^{it} + \tfrac12(e^{2it} + 1)$. Allora
$$ \boldsymbol{\gamma}'(t) = i e^{2it}\big(1 + \tfrac12 e^{-it}\big) . $$
L'angolo di un prodotto è la somma degli angoli. Il primo fattore ha come funzione angolo $2t + \pi/2$. Il secondo fattore sta nel disco di raggio $\tfrac12$ centrato in $1$, quindi il suo argomento principale è continuo e assume lo stesso valore in $t = 0$ e in $t = 2\pi$. Quindi l'indice è $2$. L'@exr:gpc-epicycle-proof usa lo stesso metodo per un'intera famiglia di curve. La @fig:gpc-rotation mostra la figura a otto, una curva semplice, la limaçon e una quarta curva, con i rispettivi indici.
:::

::: figure fig:gpc-rotation {fig=g3-gpc-rotation width=1.0}
Quattro curve chiuse con indici di rotazione $0$, $1$, $2$ e $-1$: la figura a otto, una curva semplice non convessa, la limaçon $r = \frac12 + \cos t$ e la curva $e^{-it} + 0.4\,e^{2it}$, che è percorsa in senso orario. Le frecce indicano il verso del parametro.
:::

## Omotopie regolari

L'indice di rotazione non cambia quando la curva si deforma, se resta chiusa e regolare per tutta la deformazione.

Un'omotopia [regolare]{.idx} tra due curve chiuse regolari $\boldsymbol{\gamma}_0$ e $\boldsymbol{\gamma}_1$ su $[a, b]$ è una famiglia $\boldsymbol{\gamma}_u$, $0 \le u \le 1$, di curve chiuse regolari di classe $C^1$ su $[a, b]$. Le applicazioni $(u, t) \mapsto \boldsymbol{\gamma}_u(t)$ e $(u, t) \mapsto \boldsymbol{\gamma}_u'(t)$ devono essere continue su $[0, 1] \times [a, b]$. Per esempio, $\boldsymbol{\gamma}_u(t) = (\cos t, (1 + u)\sin t)$ deforma la circonferenza in un'ellisse.

::: proposition prop:gpc-homotopy-invariant (L'indice in un'omotopia regolare)
Due curve chiuse regolari collegate da un'omotopia regolare hanno lo stesso indice di rotazione.
:::

::: proof
L'applicazione $\boldsymbol{\varphi}(u, t) = \boldsymbol{\gamma}_u'(t)/\lVert \boldsymbol{\gamma}_u'(t) \rVert$ è continua sul rettangolo $K = [0, 1] \times [a, b]$, che è compatto e convesso. Per il @thm:gpc-lifting ha una funzione angolo $\Theta$ su $K$. Per ogni $u$, $t \mapsto \Theta(u, t)$ è una funzione angolo di $\boldsymbol{\gamma}_u$. Quindi $u \mapsto (\Theta(u, b) - \Theta(u, a))/2\pi$ è continua e ha valori interi su $[0, 1]$, quindi è costante per il teorema dei valori intermedi.
:::

Quindi la figura a otto, con indice $0$, non si può deformare in una circonferenza, con indice $1$, passando per curve regolari. In una deformazione di una nell'altra, qualche curva deve avere un punto con $\boldsymbol{\gamma}_u' = \mathbf{0}$, come una cuspide. Vale anche il viceversa. Lo enunciamo senza dimostrazione.

::: theorem thm:gpc-whitney-graustein (Whitney-Graustein)
Due curve chiuse regolari piane di classe $C^1$ su $[a, b]$ sono collegate da un'omotopia regolare se e solo se hanno lo stesso indice di rotazione [@whitney1937].
:::

L'articolo di Whitney calcola anche l'indice di una curva che incontra se stessa solo in incroci semplici, a partire dagli incroci, ognuno con un segno (@exr:gpc-whitney-paper).

::: check chk:gpc-rotation-index
1. Trova l'indice di rotazione dell'ellisse $(3\cos t, -\sin t)$, $0 \le t \le 2\pi$.
2. Una curva chiusa di classe $C^2$ e lunghezza $10$ ha $\kappa_s \le 0.5$ ovunque. Dimostra che il suo indice di rotazione è al più $0$.
3. Perché una famiglia di circonferenze $\boldsymbol{\gamma}_u(t) = (u\cos t, u\sin t)$, $0 \le u \le 1$, non è un'omotopia regolare?
:::
