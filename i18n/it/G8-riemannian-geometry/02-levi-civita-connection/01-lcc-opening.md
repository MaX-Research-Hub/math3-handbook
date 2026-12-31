---
title: La derivata di un campo vettoriale
source: content/G8-riemannian-geometry/02-levi-civita-connection/01-lcc-opening.md
source_hash: "de4b37a5"
translator: agent
reviewed_by: ""
---

Un campo vettoriale su $\mathbb{R}^n$ si deriva componente per componente. Su una varietà ci sono due ostacoli. La prima si vede su una superficie in $\mathbb{R}^3$, la seconda compare in ogni carta.

## La derivata lascia il piano tangente

Sia $c(t) = (\sin\varphi \cos t, \sin\varphi \sin t, \cos\varphi)$ la circonferenza sulla sfera unitaria all'angolo $\varphi$ dal polo nord. Il campo unitario $X(t) = (-\sin t, \cos t, 0)$ punta a est lungo la circonferenza. La sua derivata in $\mathbb{R}^3$ è $X'(t) = (-\cos t, -\sin t, 0)$, che punta direttamente verso l'asse. Un vettore tangente in $c(t)$ è ortogonale a $c(t)$, ma $\langle X', c \rangle = -\sin\varphi$. La parte di $X'$ lungo $c$ è $-\sin\varphi \, c$, quindi la parte tangente è
$$ X' + \sin\varphi \, c = \cos\varphi \, (-\cos\varphi \cos t, \, -\cos\varphi \sin t, \, \sin\varphi) . $$ {#eq:lcc-opening}
Il vettore tra parentesi è il versore che punta a nord. Quindi la parte tangente ha lunghezza $|\cos\varphi|$. Per $\varphi = 60^\circ$ questa vale $0.5$, come nella @fig:lcc-opening. Sull'equatore vale $0$. Per le superfici in $\mathbb{R}^3$, G3 ha preso questa parte tangente come derivata (@def:geo-covariant-derivative).

## Le derivate delle componenti non formano un vettore

Senza uno spazio esterno, si potrebbe provare a derivare le componenti in una carta. Prendi il campo costante $\partial_x$ sul piano. Nella carta $(x, y)$ le sue componenti sono $1$ e $0$, e le loro derivate si annullano. In coordinate polari $\partial_x = \cos\theta \, \partial_r - \frac{\sin\theta}{r} \, \partial_\theta$, e le componenti non sono costanti. Una carta dice che il campo non cambia, l'altra dice che cambia.

Il calcolo generale mostra il motivo. Siano $x$ e $y$ due carte, e sia $X = X^i \partial_i$ nella carta $x$. Qui $\partial_i$ è l'abbreviazione di $\partial/\partial x^i$. Un indice ripetuto che appare una volta in alto e una volta in basso viene sommato, e questo vale per tutto il libro. Nella carta $y$ le componenti sono $\tilde{X}^a = \frac{\partial y^a}{\partial x^i} X^i$. Le loro derivate sono
$$ \frac{\partial \tilde{X}^a}{\partial x^j} = \frac{\partial y^a}{\partial x^i} \, \frac{\partial X^i}{\partial x^j} + \frac{\partial^2 y^a}{\partial x^j \, \partial x^i} \, X^i . $$ {#eq:lcc-second-derivatives}
Il primo termine è la regola per un vettore. Il secondo termine compare appena le carte non sono legate da un'applicazione affine. Una derivata che non dipende dalla carta ha bisogno di un termine di correzione.

## Quali regole dovrebbe soddisfare una derivata?

G4 ha una derivata di campi vettoriali che non richiede metrica, la derivata di Lie $\mathcal{L}_X Y = [X, Y]$. Non risponde alla nostra domanda. Per una funzione $f$ si ha $[fX, Y] = f[X, Y] - (Yf) X$. Quindi il valore di $[X, Y]$ in $p$ dipende dalle derivate di $X$, e non solo dal vettore $X_p$.

Per la derivata $\nabla_X Y$ di $Y$ lungo $X$ chiediamo quindi due regole:

1. in $p$ dipende da $X$ solo attraverso il vettore $X_p$, ed è lineare in esso;
2. è lineare in $Y$ rispetto a $\mathbb{R}$, e $\nabla_X(fY) = (Xf) Y + f \, \nabla_X Y$.

La parte tangente della derivata in $\mathbb{R}^3$ ha tutte e due le proprietà. Le hanno anche molti altri operatori, come la derivata ordinaria su $\mathbb{R}^2$ più $\langle a, X \rangle Y$ con un vettore costante $a$. Quindi le regole non individuano una sola derivata una derivata. Nelle sezioni seguenti le studiamo tutte insieme, e nella Sezione 2.7 la metrica fa la scelta.

::: check chk:lcc-opening
1. Per quali circonferenze $\varphi = \text{cost}$ sulla sfera unitaria la parte tangente di $X'$ nell'@eq:lcc-opening ha lunghezza $1/\sqrt{2}$?
2. Calcola $\partial_y$ sul piano in coordinate polari, e verifica che le sue componenti non sono costanti.
3. Sia $X = \partial_x$ e $Y = \partial_y$ su $\mathbb{R}^2$. Trova una funzione $f$ con $f = 1$ nell'origine e con $[fX, Y] \ne f[X, Y]$ nell'origine.
:::
