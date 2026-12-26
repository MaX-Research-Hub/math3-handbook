---
title: Integrali gaussiani in $n$ dimensioni
source: content/N2-multivariable-calculus/11-change-of-variables/06-cov-gaussian.md
source_hash: "84307f72"
translator: agent
reviewed_by: ""
---

Le distribuzioni normali di probabilità hanno densità della forma $e^{-q(\mathbf{x})}$, dove $q$ è una forma quadratica. Per ottenere una densità, bisogna dividere per l'integrale di $e^{-q}$ su $\mathbb{R}^n$. Questa sezione calcola tale integrale con un cambio lineare di variabili. La stessa idea, scegliere coordinate nelle quali una forma quadratica è una somma di quadrati, era apparsa in A1 come forma diagonale di una matrice simmetrica.

## Il caso standard

Gli integrali impropri su $\mathbb{R}^n$ di funzioni non negative sono limiti sui cubi $Q_a = [-a, a]^n$, come nella @sec:mult-improper. Qualsiasi altra famiglia crescente di insiemi di Jordan misurabili che riempie $\mathbb{R}^n$ dà lo stesso limite, purché ogni insieme di una famiglia sia contenuto in un insieme dell'altra famiglia. La dimostrazione è la stessa che per quadrati e dischi nel piano.

Sul cubo $Q_a$ la funzione $e^{-\lVert \mathbf{x} \rVert^2} = e^{-x_1^2} \cdots e^{-x_n^2}$ è un prodotto, quindi per il teorema di Fubini (@cor:mult-iterated)
$$ \int_{Q_a} e^{-\lVert \mathbf{x} \rVert^2} \, d\mathbf{x} = \Big( \int_{-a}^a e^{-t^2} \, dt \Big)^n \to \pi^{n/2} , $$
per la @prop:gaussian-integral-polar. Dunque
$$ \int_{\mathbb{R}^n} e^{-\lVert \mathbf{x} \rVert^2} \, d\mathbf{x} = \pi^{n/2} . $$ {#eq:cov-gauss-standard}

## Forme definite positive

Sia $A$ una matrice simmetrica $n \times n$. La forma quadratica $\mathbf{x} \cdot A\mathbf{x}$ è definita positiva se $\mathbf{x} \cdot A\mathbf{x} > 0$ per ogni $\mathbf{x} \ne \mathbf{0}$. Per il teorema spettrale di A1 (@thm:spectral-real), $A = Q \Lambda Q^{\mathsf{T}}$ con una matrice ortogonale $Q$ e una matrice diagonale $\Lambda$ di autovalori $\lambda_1, \dots, \lambda_n$. La forma è definita positiva esattamente quando tutti i $\lambda_i > 0$, e allora $\det A = \lambda_1 \cdots \lambda_n > 0$.

::: proposition prop:gaussian-integral-rn (L'integrale gaussiano in $\mathbb{R}^n$)
Sia $A$ una matrice simmetrica definita positiva $n \times n$. Allora
$$ \int_{\mathbb{R}^n} e^{-\mathbf{x} \cdot A\mathbf{x}} \, d\mathbf{x} = \frac{\pi^{n/2}}{\sqrt{\det A}} . $$ {#eq:cov-gauss-rn}
:::

::: proof
Sia $\Lambda^{-1/2}$ la matrice diagonale con elementi $1/\sqrt{\lambda_i}$, e sia $B = Q \Lambda^{-1/2}$. Allora
$$ B^{\mathsf{T}} A B = \Lambda^{-1/2} Q^{\mathsf{T}} Q \Lambda Q^{\mathsf{T}} Q \Lambda^{-1/2} = \Lambda^{-1/2} \Lambda \Lambda^{-1/2} = I , $$
quindi per $\mathbf{x} = B\mathbf{u}$ si ottiene $\mathbf{x} \cdot A\mathbf{x} = \mathbf{u} \cdot B^{\mathsf{T}} A B \mathbf{u} = \lVert \mathbf{u} \rVert^2$. Il determinante di $Q$ è $\pm 1$, quindi $|\det B| = 1/\sqrt{\lambda_1 \cdots \lambda_n} = 1/\sqrt{\det A}$. Per il @thm:linear-change-volume,
$$ \int_{B(Q_a)} e^{-\mathbf{x} \cdot A\mathbf{x}} \, d\mathbf{x} = \frac{1}{\sqrt{\det A}} \int_{Q_a} e^{-\lVert \mathbf{u} \rVert^2} \, d\mathbf{u} . $$
I parallelepipedi $B(Q_a)$ crescono con $a$ e riempiono $\mathbb{R}^n$. Ciascuno di essi è contenuto in un cubo $Q_b$, e ogni cubo $Q_b$ è contenuto in qualche $B(Q_a)$, perché $B$ e $B^{-1}$ cambiano le lunghezze al più dei fattori $\lVert B \rVert$ e $\lVert B^{-1} \rVert$. Quindi per $a \to \infty$ il primo membro tende all'integrale su $\mathbb{R}^n$, e il secondo tende a $\pi^{n/2} / \sqrt{\det A}$ per l'@eq:cov-gauss-standard.
:::

::: lean prop:gaussian-integral-rn
:::

La @fig:cov-ellipse-area mostra il cambio di variabili per $n = 2$. Gli insiemi di livello di $\mathbf{x} \cdot A\mathbf{x}$ sono ellissi, con assi lungo gli autovettori di $A$. L'applicazione $B$ manda le circonferenze in queste ellissi, e il fattore $1/\sqrt{\det A}$ è l'area dell'ellisse $\mathbf{x} \cdot A\mathbf{x} \le 1$ divisa per $\pi$.

::: figure fig:cov-ellipse-area {fig=n2-ellipse-area width=0.85}
La forma $x^2 + xy + y^2 = \mathbf{x} \cdot A\mathbf{x}$ con $A = \begin{bmatrix} 1 & 1/2 \\ 1/2 & 1 \end{bmatrix}$. (a) Le circonferenze $\lVert \mathbf{u} \rVert = 0.5, 1, 1.5$ nel piano $\mathbf{u}$. (b) Le loro immagini tramite $B = Q\Lambda^{-1/2}$ sono le curve di livello $x^2 + xy + y^2 = 0.25, 1, 2.25$. Gli autovalori sono $\frac32$ lungo $(1, 1)$ e $\frac12$ lungo $(1, -1)$, quindi le ellissi sono allungate nella direzione $(1, -1)$. L'ellisse ombreggiata $x^2 + xy + y^2 \le 1$ ha area $\pi/\sqrt{\det A} = 2\pi/\sqrt3 \approx 3.628$.
:::

::: example ex:cov-gauss-2d (Una gaussiana nel piano)
Per $q(x, y) = x^2 + xy + y^2$ la matrice è $A = \begin{bmatrix} 1 & 1/2 \\ 1/2 & 1 \end{bmatrix}$ con $\det A = \frac34$. Quindi
$$ \iint_{\mathbb{R}^2} e^{-(x^2 + xy + y^2)} \, dA = \frac{\pi}{\sqrt{3/4}} = \frac{2\pi}{\sqrt3} \approx 3.6276 . $$
Per verificare questo risultato senza autovettori, si completa il quadrato: $x^2 + xy + y^2 = (x + y/2)^2 + \frac34 y^2$. L'integrale interno rispetto a $x$ vale $\sqrt\pi$ per ogni $y$, e quello esterno è $\int e^{-3y^2/4} \, dy = \sqrt{4\pi/3}$. Il prodotto è $\pi \cdot 2/\sqrt3$.
:::

## La distribuzione normale

Sia $\Sigma$ una matrice simmetrica definita positiva e $\boldsymbol{\mu}$ un vettore in $\mathbb{R}^n$. Applichiamo l'@eq:cov-gauss-rn con $A = \frac12 \Sigma^{-1}$, che ha $\det A = 2^{-n} / \det\Sigma$, e spostiamo il centro in $\boldsymbol{\mu}$, il che non cambia l'integrale. Il risultato è
$$ \int_{\mathbb{R}^n} \exp\Big( -\frac12 (\mathbf{x} - \boldsymbol{\mu}) \cdot \Sigma^{-1} (\mathbf{x} - \boldsymbol{\mu}) \Big) \, d\mathbf{x} = (2\pi)^{n/2} \sqrt{\det\Sigma} . $$
Quindi la funzione
$$ \frac{1}{(2\pi)^{n/2} \sqrt{\det\Sigma}} \exp\Big( -\frac12 (\mathbf{x} - \boldsymbol{\mu}) \cdot \Sigma^{-1} (\mathbf{x} - \boldsymbol{\mu}) \Big) $$
ha integrale 1. È la densità della distribuzione normale su $\mathbb{R}^n$ con media $\boldsymbol{\mu}$ e matrice di covarianza $\Sigma$. Per $n = 1$ e $\Sigma = (\sigma^2)$ si ottiene la densità $\frac{1}{\sigma\sqrt{2\pi}} e^{-(x - \mu)^2 / (2\sigma^2)}$ di P1. Il fattore $\sqrt{\det\Sigma}$ è il fattore di volume dell'applicazione lineare che manda un vettore normale standard in questo vettore.

::: pitfall pit:cov-gauss-positive
La formula richiede una matrice $A$ definita positiva. Se un autovalore è 0 o negativo, l'integrando non tende a 0 lungo l'autovettore corrispondente, e l'integrale è infinito. Per esempio, $x^2 + 3xy + y^2$ ha matrice con $\det A = 1 - \frac94 < 0$, e l'@eq:cov-gauss-rn richiederebbe la radice quadrata di un numero negativo. Lungo la retta $y = -x$ la forma vale $-x^2$, e l'integrando cresce.
:::

::: check chk:cov-gaussian
1. Calcola $\iint_{\mathbb{R}^2} e^{-(2x^2 + 3y^2)} \, dA$.
2. Calcola $\int_{\mathbb{R}^3} e^{-(x^2 + y^2 + z^2 + 2xy)} \, d\mathbf{x}$ se è finito, oppure spiega perché non lo è.
:::
