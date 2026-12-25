---
title: I sistemi lineari esistono per ogni istante
source: content/N4-ordinary-differential-equations/05-variable-coefficients/01-lvar-global.md
source_hash: "16059ab0"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 abbiamo risolto $\mathbf{x}' = A\mathbf{x}$ con matrice costante $A$ mediante l'esponenziale di matrice. D'ora in poi la matrice può dipendere dal tempo. In generale non esiste una formula per le soluzioni, ma la struttura dell'insieme delle soluzioni resta la stessa, ed è proprio questa struttura l'oggetto del capitolo. Il primo fatto è che un sistema lineare non ha esplosioni: le sue soluzioni esistono finché esistono i suoi coefficienti.

## Il teorema

Sia $J$ un intervallo aperto e siano $A \colon J \to \mathbb{R}^{n \times n}$ e $\mathbf{b} \colon J \to \mathbb{R}^n$ continue. Studiamo il sistema
$$ \mathbf{x}' = A(t) \mathbf{x} + \mathbf{b}(t) , \qquad t \in J , $$ {#eq:lvar-system}
e il sistema omogeneo
$$ \mathbf{x}' = A(t) \mathbf{x} . $$ {#eq:lvar-homogeneous}
Una soluzione è una funzione derivabile su un sottointervallo di $J$ che lì soddisfa l'equazione. Usiamo la norma operatore $\lVert A(t) \rVert$ associata a una norma su $\mathbb{R}^n$.

::: theorem thm:lvar-global (I sistemi lineari esistono su tutto l'intervallo)
Per ogni $t_0 \in J$ e ogni $\boldsymbol{\xi} \in \mathbb{R}^n$ esiste una e una sola soluzione dell'@eq:lvar-system su tutto $J$ con $\mathbf{x}(t_0) = \boldsymbol{\xi}$. Per $t \in J$ soddisfa
$$ \lVert \mathbf{x}(t) \rVert \le \Big( \lVert \boldsymbol{\xi} \rVert + \Big| \int_{t_0}^t \lVert \mathbf{b}(s) \rVert \, ds \Big| \Big) \exp \Big| \int_{t_0}^t \lVert A(s) \rVert \, ds \Big| . $$ {#eq:lvar-bound}
:::

::: proof
Il campo $\mathbf{f}(t, \mathbf{x}) = A(t)\mathbf{x} + \mathbf{b}(t)$ è continuo su $U = J \times \mathbb{R}^n$. Su un intervallo compatto $K \subset J$ il numero $L = \max_K \lVert A \rVert$ è finito, e
$$ \lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert = \lVert A(t)(\mathbf{x} - \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert \qquad (t \in K) . $$
Quindi $\mathbf{f}$ è localmente lipschitziana in $\mathbf{x}$, e per il @thm:exu-maximal esiste una e una sola soluzione massimale con $\mathbf{x}(t_0) = \boldsymbol{\xi}$. Ogni soluzione è una sua restrizione. Poiché $\lVert \mathbf{f}(t, \mathbf{x}) \rVert \le \lVert \mathbf{b}(t) \rVert + \lVert A(t) \rVert \, \lVert \mathbf{x} \rVert$, il campo ha crescita lineare, e la @prop:exu-linear-growth afferma che la soluzione massimale esiste su tutto $J$.

Per la stima, sia $t \ge t_0$. La forma integrale dell'equazione dà
$$ \lVert \mathbf{x}(t) \rVert \le \lVert \boldsymbol{\xi} \rVert + \int_{t_0}^t \lVert \mathbf{b}(s) \rVert \, ds + \int_{t_0}^t \lVert A(s) \rVert \, \lVert \mathbf{x}(s) \rVert \, ds . $$
I primi due termini formano una funzione crescente di $t$, quindi la parte finale del @thm:dep-gronwall dà l'@eq:lvar-bound. Per $t < t_0$ applichiamo lo stesso ragionamento a $\mathbf{y}(s) = \mathbf{x}(t_0 - s)$, che risolve il sistema con $-A(t_0 - s)$ e $-\mathbf{b}(t_0 - s)$.
:::

Il teorema non vale per equazioni non lineari con coefficienti regolari. La soluzione di $x' = x^2$ con $x(0) = 1$ è $1/(1 - t)$, che lascia ogni insieme limitato prima di $t = 1$, benché il campo sia un polinomio. Un sistema lineare non può fare questo. Le sue soluzioni possono diventare grandi solo a un estremo di $J$, dove $A$ o $\mathbf{b}$ possono diventare grandi.

Una seconda conseguenza è che l'insieme di tutte le soluzioni su $J$ ha la stessa descrizione per ogni istante iniziale. Ogni soluzione su $J$ è determinata dal suo valore in un qualsiasi punto di $J$, e ogni valore in un qualsiasi punto è assunto da una soluzione su $J$. Nella sezione seguente questo diventa un enunciato su uno spazio vettoriale.

## Equazioni di ordine n

Un'equazione lineare di ordine $n$ con coefficienti continui $p_0, \dots, p_{n-1}$ e $g$ su $J$ è
$$ y^{(n)} + p_{n-1}(t) y^{(n-1)} + \dots + p_1(t) y' + p_0(t) y = g(t) . $$ {#eq:lvar-order-n}
Con $\mathbf{x} = (y, y', \dots, y^{(n-1)})$ diventa un sistema @eq:lvar-system. La matrice $A(t)$ è la matrice compagna @eq:lsys-companion con $p_k(t)$ al posto di $a_k$, e $\mathbf{b}(t) = (0, \dots, 0, g(t))$. Una funzione $y$ risolve l'@eq:lvar-order-n esattamente quando $\mathbf{x}$ risolve il sistema, quindi il @thm:lvar-global dà una e una sola soluzione su $J$ per i dati iniziali $y(t_0), y'(t_0), \dots, y^{(n-1)}(t_0)$.

Il coefficiente direttore dell'@eq:lvar-order-n è $1$. Un'equazione $a(t) y'' + b(t) y' + c(t) y = 0$ è di questa forma solo dopo una divisione per $a(t)$, e quindi solo su un intervallo dove $a$ non ha zeri. Gli zeri di $a$ dividono la retta in intervalli, e il teorema vale su ciascuno di essi. In uno zero di $a$ le soluzioni possono diventare infinite. Il Capitolo 6 studia questi punti singolari.

::: example ex:lvar-legendre (L'equazione di Legendre di primo grado)
L'equazione $(1 - t^2) y'' - 2t y' + 2y = 0$ ha coefficiente direttore $1 - t^2$, con zeri in $\pm 1$. Su $J = (-1, 1)$ diventa
$$ y'' - \frac{2t}{1 - t^2} y' + \frac{2}{1 - t^2} y = 0 , $$
con coefficienti continui, e tutte le soluzioni esistono su tutto $(-1, 1)$. Una soluzione è $y = t$, che si estende a $\mathbb{R}$. Un'altra è
$$ Q_1(t) = \frac{t}{2} \ln \frac{1 + t}{1 - t} - 1 , $$
che deduciamo nella @sec:lvar-second-order. Con $L(t) = \frac12 \ln \frac{1 + t}{1 - t}$ si ha $L' = 1/(1 - t^2)$, e un calcolo diretto dà
$$ (1 - t^2) Q_1'' - 2t Q_1' + 2 Q_1 = 1 + \frac{1 + t^2}{1 - t^2} - \frac{2t^2}{1 - t^2} - 2 = 0 . $$
Per $t \to 1$, $Q_1(t) \to \infty$. Quindi la soluzione esiste su tutto l'intervallo $(-1, 1)$, come afferma il teorema, e non si estende oltre il suo estremo.
:::

::: example ex:lvar-airy (L'equazione di Airy)
L'equazione $y'' = t y$ dell'@ex:foe-airy ha coefficienti $p_1 = 0$ e $p_0 = -t$, continui su $\mathbb{R}$. Quindi ogni soluzione esiste per ogni $t \in \mathbb{R}$. La stima @eq:lvar-bound con la norma $\lVert (y, y') \rVert = \max(|y|, |y'|)$ e $\lVert A(t) \rVert = \max(1, |t|)$ dà $|y(t)| \le C e^{t^2/2}$ per $|t| \ge 1$. La crescita effettiva delle funzioni di Airy è del tipo $e^{\frac23 t^{3/2}}$, molto minore. La stima della disuguaglianza di Grönwall è spesso lontana dal valore vero, ma basta per escludere l'esplosione.
:::

::: check chk:lvar-global
1. Su quali intervalli il @thm:lvar-global si applica a $t y'' + y' + t y = 0$?
2. Perché la dimostrazione del @thm:lvar-global non vale per $x' = x^2$?
3. Usa l'@eq:lvar-bound per stimare la soluzione di $x' = (\sin t) x$ con $x(0) = 1$, e confronta con la soluzione esatta.
:::
