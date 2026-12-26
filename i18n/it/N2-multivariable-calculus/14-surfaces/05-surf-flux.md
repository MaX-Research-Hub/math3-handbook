---
title: Orientazione e flusso
source: content/N2-multivariable-calculus/14-surfaces/05-surf-flux.md
source_hash: "e4aff902"
translator: agent
reviewed_by: ""
---

Supponiamo che un fluido scorra nello spazio con campo di velocità $\mathbf{F}$, e teniamo una piccola rete piana di area $\Delta S$ nella corrente. Quanto fluido attraversa la rete in un breve intervallo di tempo $\Delta t$? Se $\mathbf{F}$ è costante, il fluido che attraversa riempie un prisma obliquo che ha la rete per base e $\mathbf{F} \, \Delta t$ per spigolo laterale. Sia $\mathbf{n}$ un versore normale alla rete. L'altezza del prisma è la componente $|\mathbf{F} \cdot \mathbf{n}| \, \Delta t$ dello spigolo lungo $\mathbf{n}$, quindi il suo volume è $|\mathbf{F} \cdot \mathbf{n}| \, \Delta t \, \Delta S$.

Il segno di $\mathbf{F} \cdot \mathbf{n}$ ci indica il verso. È positivo quando il fluido passa dal lato verso cui punta $\mathbf{n}$, e negativo quando attraversa nel verso opposto. Quindi la portata attraverso la rete è $(\mathbf{F} \cdot \mathbf{n}) \, \Delta S$, con un segno, e la portata attraverso una superficie curva è l'integrale di $\mathbf{F} \cdot \mathbf{n}$. Questo numero dipende dalla scelta di $\mathbf{n}$, perciò dobbiamo prima scegliere un lato della superficie.

## Orientazione

::: definition def:orientation-surface (Orientazione di una superficie)
Sia $S$ una superficie. Un'**orientazione** di $S$ è un'applicazione continua $\mathbf{n}$ che assegna a ogni punto liscio $\mathbf{p}$ di $S$ un versore $\mathbf{n}(\mathbf{p})$ ortogonale al piano tangente a $S$ in $\mathbf{p}$. Una superficie insieme a un'orientazione è una [superficie orientata]{.idx}, e una superficie che ammette un'orientazione è [orientabile]{.idx}.
:::

::: lean def:orientation-surface
:::

In ogni punto liscio ci sono due versori ortogonali al piano tangente, e un'orientazione ne sceglie uno in modo continuo. Se $\mathbf{n}$ è un'orientazione, allora anche $-\mathbf{n}$ lo è.

Una parametrizzazione regolare $\mathbf{r}$ induce un'orientazione nei punti $\mathbf{r}(u, v)$ con $(u, v)$ interno a $D$:
$$ \mathbf{n} = \frac{\mathbf{r}_u \times \mathbf{r}_v}{\lVert \mathbf{r}_u \times \mathbf{r}_v \rVert} . $$
La chiamiamo l'orientazione della parametrizzazione. Per la sfera dell'@ex:surf-sphere-normal è il versore normale esterno $\mathbf{r}/a$, e questa formula è continua su tutta la sfera, quindi la sfera è orientabile. Lo stesso vale per il toro. Per un grafico, l'orientazione della parametrizzazione $(x, y, f(x, y))$ punta verso l'alto, per l'@eq:surf-graph-normal. Per una superficie chiusa, come una sfera, un toro o il bordo di un cubo, usiamo la [normale esterna]{.idx} salvo indicazione contraria.

## Il nastro di Möbius

Prendiamo una striscia lunga di carta, ruotiamo un'estremità di mezzo giro e incolliamo le due estremità. Il risultato è un **nastro di Möbius**. Lo parametrizziamo con un segmento di lunghezza 1 il cui centro percorre la circonferenza di raggio 2 nel piano $xy$, ruotando di mezzo giro mentre il centro compie un giro completo:
$$ \mathbf{r}(u, v) = \Big( \big( 2 + v \cos\tfrac{u}{2} \big) \cos u, \ \big( 2 + v \cos\tfrac{u}{2} \big) \sin u, \ v \sin\tfrac{u}{2} \Big) , \quad (u, v) \in [0, 2\pi] \times \big[ -\tfrac{1}{2}, \tfrac{1}{2} \big] . $$ {#eq:surf-mobius}
Per $u = 0$ il segmento è orizzontale e va da $(1.5, 0, 0)$ a $(2.5, 0, 0)$. Quando $u$ passa da 0 a $2\pi$, l'angolo $u/2$ passa da 0 a $\pi$, quindi il segmento si capovolge. Le due estremità della striscia sono incollate con una torsione: $\mathbf{r}(2\pi, v) = \mathbf{r}(0, -v)$.

La formula definisce $\mathbf{r}$ per ogni $u$ reale, e si ripete con $\mathbf{r}(u + 2\pi, v) = \mathbf{r}(u, -v)$. Quindi la stessa applicazione su $[u_0 - \pi, u_0 + \pi] \times [-\tfrac12, \tfrac12]$ copre ancora il nastro, con la giuntura sul lato opposto, e ogni punto del nastro che non sta sul bordo è un punto liscio.

::: proposition prop:mobius-not-orientable (Il nastro di Möbius non è orientabile)
Il nastro di Möbius dell'@eq:surf-mobius non è orientabile.
:::

::: proof
Sulla circonferenza centrale $\mathbf{c}(u) = \mathbf{r}(u, 0) = (2\cos u, 2\sin u, 0)$ si ha $\mathbf{r}_u = (-2\sin u, 2\cos u, 0)$ e $\mathbf{r}_v = (\cos\tfrac{u}{2} \cos u, \ \cos\tfrac{u}{2} \sin u, \ \sin\tfrac{u}{2})$. Il loro prodotto vettoriale è
$$ \mathbf{N}(u, 0) = 2 \Big( \cos u \sin\tfrac{u}{2}, \ \sin u \sin\tfrac{u}{2}, \ -\cos\tfrac{u}{2} \Big) , $$
un vettore di lunghezza 2. Quindi $\mathbf{N}(0, 0) = (0, 0, -2)$, mentre $\mathbf{N}(2\pi, 0) = (0, 0, 2)$, nello stesso punto $\mathbf{c}(0) = \mathbf{c}(2\pi) = (2, 0, 0)$.

Supponiamo che $\mathbf{n}$ sia un'orientazione del nastro. Nel punto $\mathbf{c}(u)$ il vettore $\mathbf{n}(\mathbf{c}(u))$ è un versore ortogonale al piano tangente, quindi è $\pm \mathbf{N}(u, 0)/2$. Sia
$$ \lambda(u) = \mathbf{n}\big( \mathbf{c}(u) \big) \cdot \frac{\mathbf{N}(u, 0)}{2} , \quad 0 \le u \le 2\pi . $$
Allora $\lambda(u)$ vale $1$ oppure $-1$ per ogni $u$, e $\lambda$ è continua, poiché $\mathbf{n}$, $\mathbf{c}$ e $\mathbf{N}$ lo sono. Per il teorema dei valori intermedi una funzione continua su un intervallo che assume solo i valori $\pm 1$ è costante. Ma $\mathbf{n}(\mathbf{c}(2\pi)) = \mathbf{n}(\mathbf{c}(0))$ e $\mathbf{N}(2\pi, 0) = -\mathbf{N}(0, 0)$, quindi $\lambda(2\pi) = -\lambda(0)$. Questa è una contraddizione.
:::

::: lean prop:mobius-not-orientable
:::

La @fig:surf-mobius illustra la dimostrazione: se portiamo con continuità un vettore normale lungo la circonferenza centrale, alla fine punta dalla parte opposta. Il nastro ha un solo lato. Una formica che cammina lungo la circonferenza centrale ritorna al punto di partenza capovolta: è in piedi sulla carta nello stesso punto, ma sulla faccia che all'inizio era sotto.

::: figure fig:surf-mobius {fig=n2-mobius width=0.75}
Il nastro di Möbius dell'@eq:surf-mobius. Le frecce mostrano la normale $\mathbf{N}(u, 0)/2$ in otto punti della circonferenza centrale, per $u = 0, \pi/4, \dots, 7\pi/4$, e infine per $u = 2\pi$. La normale ruota in modo continuo e alla fine punta in alto dove all'inizio puntava in basso. La freccia scura a $u = 0$ e la freccia chiara a $u = 2\pi$ sono nello stesso punto. Le parti delle frecce dietro il nastro si vedono in trasparenza, attenuate.
:::

## Flusso

::: definition def:flux-integral (Integrale di flusso)
Sia $\mathbf{r}$ una parametrizzazione regolare con dominio dei parametri $D$, sia $S = \mathbf{r}(D)$ e sia $\mathbf{F}$ un campo vettoriale continuo su un aperto che contiene $S$. L'**integrale di flusso** di $\mathbf{F}$ attraverso $S$ è
$$ \iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_D \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \big( \mathbf{r}_u \times \mathbf{r}_v \big) \, dA . $$ {#eq:surf-flux}
Prendiamo una superficie orientata composta da un numero finito di parametrizzazioni le cui immagini si incontrano solo lungo i bordi, e diamo a ogni parametrizzazione l'orientazione della superficie. Allora l'integrale di flusso è la somma degli integrali sulle parametrizzazioni.
:::

::: lean def:flux-integral
:::

Il simbolo $d\mathbf{S} = (\mathbf{r}_u \times \mathbf{r}_v) \, du \, dv$ è l'[elemento di area vettoriale]{.idx}. Poiché $\mathbf{r}_u \times \mathbf{r}_v = \mathbf{n} \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert$ all'interno di $D$, dove $\mathbf{n}$ è l'orientazione della parametrizzazione, si ottiene $d\mathbf{S} = \mathbf{n} \, dS$ e
$$ \iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_S \mathbf{F} \cdot \mathbf{n} \, dS . $$ {#eq:surf-flux-normal}
Il flusso è l'integrale di superficie della componente normale di $\mathbf{F}$, come nell'esempio del fluido all'inizio di questa sezione. La @fig:surf-flux-through-surface mostra un campo che attraversa una superficie, e la sua componente normale in alcuni punti.

::: figure fig:surf-flux-through-surface {fig=n2-flux-through-surface width=0.7}
Il campo costante $\mathbf{F} = (0.4, 0.2, 1)$, disegnato in grigio, attraversa il grafico di $f(x, y) = 0.3 \sin(x) \cos(y)$ sul quadrato $[-1.5, 1.5]^2$. Le frecce a colori sono i versori normali $\mathbf{n}$ dell'orientazione verso l'alto. Il flusso attraverso la superficie è l'integrale di $\mathbf{F} \cdot \mathbf{n}$, che qui è positivo in ogni punto, poiché il campo attraversa verso l'alto ovunque.
:::

Se usiamo $-\mathbf{n}$ al posto di $\mathbf{n}$, il flusso cambia segno. Su una superficie orientabile un flusso ha un significato solo dopo aver fissato l'orientazione. Sulil nastro di Möbius non ne ha nessuno.

## Esempi

::: example ex:surf-radial-flux (Un campo radiale attraverso una sfera)
Sia $\mathbf{F}(\mathbf{x}) = \mathbf{x}$ e sia $S$ la sfera di raggio $a$ con la normale esterna. Per l'@eq:surf-sphere-normal, $\mathbf{N} = a \sin\varphi \, \mathbf{r}$, quindi
$$ \mathbf{F}(\mathbf{r}) \cdot \mathbf{N} = a \sin\varphi \, \lVert \mathbf{r} \rVert^2 = a^3 \sin\varphi , \qquad \iint_S \mathbf{F} \cdot d\mathbf{S} = \int_0^{2\pi} \int_0^\pi a^3 \sin\varphi \, d\varphi \, d\theta = 4\pi a^3 . $$
Con l'@eq:surf-flux-normal è più veloce: sulla sfera $\mathbf{F} \cdot \mathbf{n} = \mathbf{x} \cdot \mathbf{x}/a = a$, quindi il flusso è $a$ volte l'area $4\pi a^2$.
:::

::: example ex:surf-inverse-square (Un campo inversamente proporzionale al quadrato della distanza)
Il campo elettrico di una carica puntiforme nell'origine è un multiplo di $\mathbf{E}(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert^3$. La sua lunghezza $1/\lVert \mathbf{x} \rVert^2$ decresce con il quadrato della distanza. Sulla sfera di raggio $a$ con la normale esterna, $\mathbf{E} \cdot \mathbf{n} = (\mathbf{x}/a^3) \cdot (\mathbf{x}/a) = 1/a^2$, quindi
$$ \iint_S \mathbf{E} \cdot d\mathbf{S} = \frac{1}{a^2} \cdot 4\pi a^2 = 4\pi . $$
Il flusso è lo stesso per ogni raggio. Il campo si indebolisce con la distanza tanto quanto cresce l'area della sfera. Nel Capitolo 15 il teorema di Gauss spiega questo fatto, e mostra che il flusso è $4\pi$ attraverso ogni superficie chiusa che circonda l'origine.
:::

Per un grafico $z = f(x, y)$ su $D$ con l'orientazione verso l'alto, l'@eq:surf-graph-normal dà il flusso di $\mathbf{F} = (P, Q, R)$ come
$$ \iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_D \big( -P f_x - Q f_y + R \big) \, dA , $$ {#eq:surf-graph-flux}
dove $P$, $Q$ e $R$ sono valutati in $(x, y, f(x, y))$. La pioggia che cade verticalmente ha campo $\mathbf{F} = (0, 0, -c)$, e la formula dà $-c \operatorname{area}(D)$ per ogni tetto $z = f(x, y)$ su $D$. La pioggia che un tetto raccoglie dipende solo dalla sua ombra, non dalla sua forma.

::: example ex:surf-cube-flux (Il flusso uscente da un cubo)
Sia $S$ il bordo del cubo $[0, 1]^3$ con la normale esterna, e sia $\mathbf{F}(x, y, z) = (x, y, z)$. Su ogni faccia la normale esterna è un vettore costante $\pm \mathbf{e}_i$, e usiamo l'@eq:surf-flux-normal faccia per faccia. Sulla faccia $x = 1$ si ha $\mathbf{n} = \mathbf{e}_1$ e $\mathbf{F} \cdot \mathbf{n} = x = 1$, quindi questa faccia dà la sua area 1. Sulla faccia $x = 0$ si ha $\mathbf{n} = -\mathbf{e}_1$ e $\mathbf{F} \cdot \mathbf{n} = -x = 0$. Le altre quattro facce si comportano allo stesso modo, e il flusso uscente dal cubo è $1 + 1 + 1 = 3$. Questo è 3 volte il volume del cubo. Nel Capitolo 15 vediamo perché: il numero 3 è la divergenza $\partial x/\partial x + \partial y/\partial y + \partial z/\partial z$ di questo campo.
:::

::: check chk:surf-flux
1. Calcola il flusso di $\mathbf{F} = (0, 0, z)$ uscente dalla sfera di raggio $a$. Usa l'@ex:surf-sphere-z2.
2. Calcola il flusso di $\mathbf{F} = (y, -x, 0)$ uscente dalla sfera di raggio $a$. Spiega il risultato con la direzione del campo.
:::
