---
title: Funzioni di Ljapunov
source: content/N4-ordinary-differential-equations/10-lyapunov/02-lyap-functions.md
source_hash: "a505e456"
translator: agent
reviewed_by: ""
---

Il pendolo @eq:exu-pendulum, $x_1' = x_2$, $x_2' = -\sin x_1$, non si risolve con le funzioni elementari. Eppure possiamo vedere che la sua posizione più bassa è stabile. L'energia $E(\mathbf{x}) = \frac12 x_2^2 + 1 - \cos x_1$ è costante lungo ogni soluzione, poiché
$$ \frac{d}{dt} E(\mathbf{x}(t)) = x_2 x_2' + \sin x_1 \, x_1' = -x_2 \sin x_1 + x_2 \sin x_1 = 0 . $$
In un intorno dell'origine $E$ è positiva tranne in $\mathbf{0}$, e le sue curve di livello piccole sono curve chiuse attorno a $\mathbf{0}$. Una soluzione che parte su una curva di livello piccola vi resta, quindi resta vicina a $\mathbf{0}$. L'idea di Ljapunov è di tenere questo ragionamento e togliere la fisica. Qualsiasi funzione con un minimo stretto nell'equilibrio che non cresce lungo le soluzioni svolge lo stesso ruolo.

## La derivata lungo le soluzioni

Sia $U \subseteq W$ aperto e sia $V \colon U \to \mathbb{R}$ di classe $C^1$. La derivata di $V$ lungo le soluzioni di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ è la funzione
$$ \dot V(\mathbf{x}) = \nabla V(\mathbf{x}) \cdot \mathbf{f}(\mathbf{x}) , \qquad \mathbf{x} \in U . $$ {#eq:lyap-vdot}
Per una soluzione $\mathbf{x}(t)$ che resta in $U$, la regola della catena di N2 dà
$$ \frac{d}{dt} V(\mathbf{x}(t)) = \nabla V(\mathbf{x}(t)) \cdot \mathbf{x}'(t) = \dot V(\mathbf{x}(t)) . $$ {#eq:lyap-chain}
Il membro di destra dell'@eq:lyap-vdot richiede solo $V$ e $\mathbf{f}$, non le soluzioni. Se $\dot V \le 0$ su $U$, allora $V$ non cresce lungo una soluzione finché la soluzione resta in $U$. Un primo integrale (@def:exu-first-integral) è il caso $\dot V = 0$.

::: example ex:lyap-find-quadratic (Una funzione quadratica con coefficienti incogniti)
Prendiamo il sistema
$$ x_1' = -x_1 - 2 x_1 x_2 , \qquad x_2' = -x_2 + x_1^2 . $$ {#eq:lyap-level-system}
Il suo unico equilibrio vicino a $\mathbf{0}$ è $\mathbf{0}$. Proviamo con $V = a x_1^2 + b x_2^2$ con $a, b > 0$. Allora
$$ \dot V = 2 a x_1 (-x_1 - 2 x_1 x_2) + 2 b x_2 (-x_2 + x_1^2) = -2 a x_1^2 - 2 b x_2^2 + (2b - 4a) x_1^2 x_2 . $$
Il termine di grado $3$ può assumere entrambi i segni, quindi scegliamo $b = 2a$ per eliminarlo. Con $a = 1$ otteniamo $V = x_1^2 + 2 x_2^2$ e $\dot V = -2 x_1^2 - 4 x_2^2 = -2V$. Per l'@eq:lyap-chain, $V(\mathbf{x}(t)) = V(\boldsymbol{\xi}) e^{-2t}$ lungo ogni soluzione.
:::

Nella @fig:lyap-level-sets le curve di livello di $V$ sono ellissi e su ciascuna ellisse il campo punta verso l'interno. Quindi una soluzione attraversa ogni ellisse una volta, verso l'interno, e non torna più indietro.

::: figure fig:lyap-level-sets {fig=n4-lyap-level-sets width=1.0}
Il sistema @eq:lyap-level-system con $V = x_1^2 + 2 x_2^2$, per cui $\dot V = -2V$. A sinistra: le ellissi $V = 0.5$, $1$, $2$ e $3$, con la direzione del campo in dodici punti di ciascuna. Ogni freccia punta dentro l'ellisse. A destra: le orbite da otto punti dell'ellisse $V = 3.5$ attraversano verso l'interno le ellissi più piccole.
:::

## Il teorema di Ljapunov

::: definition def:lyap-function (Funzione di Ljapunov)
Sia $\mathbf{p}$ un equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ e sia $U \subseteq W$ un insieme aperto che contiene $\mathbf{p}$. Una funzione $V \colon U \to \mathbb{R}$ di classe $C^1$ è una **funzione di Ljapunov** per $\mathbf{f}$ in $\mathbf{p}$ se

1. $V(\mathbf{p}) = 0$ e $V(\mathbf{x}) > 0$ per ogni $\mathbf{x} \in U$ con $\mathbf{x} \ne \mathbf{p}$, e
2. $\dot V(\mathbf{x}) \le 0$ per ogni $\mathbf{x} \in U$.
:::

::: lean def:lyap-function
:::

La condizione 1 afferma che $V$ ha un minimo stretto in $\mathbf{p}$ con valore $0$. Una funzione con un minimo stretto in $\mathbf{p}$ diventa una $V$ di questo tipo sottraendo il suo valore in $\mathbf{p}$, e $\dot V$ non cambia.

::: theorem thm:lyap-stability (Teorema di stabilità di Ljapunov)
Sia $\mathbf{f}$ di classe $C^1$ sull'insieme aperto $W \subseteq \mathbb{R}^n$ e sia $\mathbf{p} \in W$ un equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$. Se $\mathbf{f}$ ha una funzione di Ljapunov in $\mathbf{p}$, allora $\mathbf{p}$ è un equilibrio stabile.
:::

::: proof
Idea: una soluzione che parte dove $V$ è piccola non può superare i valori di $V$ su una sfera attorno a $\mathbf{p}$.

Sia $V \colon U \to \mathbb{R}$ la funzione di Ljapunov e sia $\varepsilon > 0$. Come osservato dopo la @def:lyap-stable, possiamo rendere $\varepsilon$ più piccolo, quindi possiamo supporre che la palla chiusa $\overline{B}_\varepsilon$ sia contenuta in $U$. La sfera $S_\varepsilon = \{ \mathbf{x} : \lVert \mathbf{x} - \mathbf{p} \rVert = \varepsilon \}$ è compatta e lì $V > 0$, quindi $m = \min_{S_\varepsilon} V$ è positivo. Poiché $V$ è continua e $V(\mathbf{p}) = 0$, esiste un $\delta \in (0, \varepsilon)$ tale che $V(\mathbf{x}) < m$ per ogni $\mathbf{x} \in B_\delta$.

Sia $\boldsymbol{\xi} \in B_\delta$ e sia $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ sull'intervallo $J(\boldsymbol{\xi})$ della soluzione massimale. Affermiamo che $\mathbf{x}(t) \in B_\varepsilon$ per ogni $t \ge 0$ in $J(\boldsymbol{\xi})$. Se non fosse così, esisterebbe un primo istante $t_1 > 0$ con $\lVert \mathbf{x}(t_1) - \mathbf{p} \rVert = \varepsilon$, poiché la distanza da $\mathbf{p}$ è continua e minore di $\varepsilon$ in $t = 0$. Su $[0, t_1]$ la soluzione appartiene a $\overline{B}_\varepsilon \subseteq U$, quindi per l'@eq:lyap-chain e $\dot V \le 0$ la funzione $t \mapsto V(\mathbf{x}(t))$ lì non cresce. Quindi $V(\mathbf{x}(t_1)) \le V(\boldsymbol{\xi}) < m$. Ma $\mathbf{x}(t_1) \in S_\varepsilon$, dove $V \ge m$. Questa contraddizione dimostra l'affermazione.

Quindi la soluzione resta nell'insieme compatto $\overline{B}_\varepsilon \subseteq W$ per $t \ge 0$. Per il @thm:exu-blowup, applicato ai compatti $[0, T] \times \overline{B}_\varepsilon$, esiste per ogni $t \ge 0$. Insieme all'affermazione, questo è l'@eq:lyap-stable.
:::

## Esempi

::: example ex:lyap-pendulum (Il pendolo)
Per il pendolo @eq:exu-pendulum, sia $U = \{ \mathbf{x} : |x_1| < 2\pi \}$. L'energia $E = \frac12 x_2^2 + 1 - \cos x_1$ è positiva su $U$ tranne in $\mathbf{0}$, poiché $1 - \cos x_1 > 0$ per $0 < |x_1| < 2\pi$, e $\dot E = 0$. Quindi $E$ è una funzione di Ljapunov e la posizione più bassa è stabile per il @thm:lyap-stability.

Non è asintoticamente stabile. Sia $\boldsymbol{\xi} \in U$ con $\boldsymbol{\xi} \ne \mathbf{0}$. Allora $E(\varphi_t(\boldsymbol{\xi})) = E(\boldsymbol{\xi}) > 0$ per ogni $t$. Se $\varphi_t(\boldsymbol{\xi})$ tendesse a $\mathbf{0}$, per continuità $E(\varphi_t(\boldsymbol{\xi}))$ tenderebbe a $E(\mathbf{0}) = 0$.

Con attrito l'equazione diventa $x_1' = x_2$, $x_2' = -\sin x_1 - b x_2$ con $b > 0$. Ora $\dot E = x_2 (-\sin x_1 - b x_2) + x_2 \sin x_1 = -b x_2^2 \le 0$. Quindi $E$ è ancora una funzione di Ljapunov e $\mathbf{0}$ è stabile. L'energia decresce tranne quando $x_2 = 0$, e la @fig:lyap-opening suggerisce che le soluzioni tendono a $\mathbf{0}$. Poiché $\dot E$ si annulla su tutto l'asse $x_1$, il @thm:lyap-stability non può dimostrarlo. Lo fa la sezione 10.5 (@ex:lyap-damped-pendulum).
:::

::: example ex:lyap-center-cubic (La linearizzazione è un centro)
Prendiamo $x_1' = x_2$, $x_2' = -x_1 - x_2^3$. La linearizzazione in $\mathbf{0}$ è $x_1' = x_2$, $x_2' = -x_1$, un centro, quindi il metodo del Capitolo 9 non decide. Con $V = x_1^2 + x_2^2$,
$$ \dot V = 2 x_1 x_2 + 2 x_2 (-x_1 - x_2^3) = -2 x_2^4 \le 0 . $$
Quindi $V$ è una funzione di Ljapunov su $U = \mathbb{R}^2$ e $\mathbf{0}$ è stabile. Il termine cubico agisce come un attrito debole. Poiché $\dot V = 0$ sull'asse $x_1$, questo non dimostra ancora che le soluzioni tendano a $\mathbf{0}$. In realtà vi tendono, per l'@exr:lyap-cubic-friction.
:::

::: pitfall pit:lyap-not-definite (Una funzione che non è positiva)
La condizione $\dot V \le 0$ da sola non dimostra nulla. Per il punto di sella $x_1' = -x_1$, $x_2' = x_2$, la funzione $V = x_1^2$ ha $\dot V = -2 x_1^2 \le 0$, ma l'origine è instabile. La funzione non soddisfa la condizione 1, poiché $V(0, x_2) = 0$ per ogni $x_2$. Verifica entrambe le condizioni della @def:lyap-function, ciascuna su un intorno completo di $\mathbf{p}$, non solo sugli assi.
:::

::: check chk:lyap-functions
1. Calcola $\dot V$ per $V = x^2$ e $x' = -x^3$. Che cosa dà il @thm:lyap-stability?
2. Dimostra che $V = x_1^2 + x_2^2$ è una funzione di Ljapunov in $\mathbf{0}$ per $x_1' = x_2$, $x_2' = -x_1$. L'origine è asintoticamente stabile?
3. Per $x_1' = -x_1 + x_2$, $x_2' = -x_2$, trova $a > 0$ tale che $V = x_1^2 + a x_2^2$ abbia $\dot V \le 0$ ovunque.
:::
