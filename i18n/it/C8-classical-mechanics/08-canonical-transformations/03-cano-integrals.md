---
title: Integrali e teorema di Poisson
source: content/C8-classical-mechanics/08-canonical-transformations/03-cano-integrals.md
source_hash: "10a1b969"
translator: agent
reviewed_by: ""
---

Un primo integrale è una funzione che è costante lungo ogni soluzione. La parentesi trova gli integrali per via algebrica.

## La tasso di variazione

::: proposition prop:cano-first-integral (Rapidità di variazione lungo un flusso)
Siano $H$ e $f$ funzioni lisce su $\mathbb{R} \times N$, cioè funzioni di $(t, z)$. Lungo ogni soluzione $z(t)$ delle equazioni di Hamilton per $H$,
$$ \frac{d}{dt}f(t, z(t)) = \Bigl( \frac{\partial f}{\partial t} + \{f, H\} \Bigr)(t, z(t)) . $$ {#eq:cano-rate}
Qui la parentesi è calcolato a un tempo fisso. Quindi $f$ è costante lungo tutte le soluzioni se e solo se $\partial f/\partial t + \{f, H\} = 0$. Se $f$ e $H$ non dipendono da $t$, allora $f$ è un [[first-integral|primo integrale]] di $X_H$ se e solo se $\{f, H\} = 0$.
:::

::: proof
La regola della catena dà $\partial f/\partial t + df(X_H)$, e $df(X_H) = \{f, H\}$ per l'@eq:cano-bracket-derivative. Per ogni $(t, z)$ esiste una soluzione, definita almeno per un breve intervallo di tempo. Quindi la derivata è $0$ lungo tutte le soluzioni esattamente quando il secondo membro è $0$ in ogni punto.
:::

La condizione $\{f, H\} = 0$ è simmetrica. Se $f$ è un integrale per $H$, allora $H$ è un integrale per $f$: il flusso di $X_f$ conserva l'energia. Questa è un'altra forma del legame tra simmetrie e integrali del @thm:symn-noether.

::: theorem thm:cano-poisson-theorem (Teorema di Poisson)
Siano $f$ e $g$ costanti lungo tutte le soluzioni per $H$, dove $f$, $g$ e $H$ possono dipendere da $t$. Allora $\{f, g\}$ è costante lungo tutte le soluzioni.
:::

::: proof
Per la @prop:cano-first-integral, $\partial f/\partial t = -\{f, H\}$ e $\partial g/\partial t = -\{g, H\}$. La derivata in $t$ commuta con quelle dell'@eq:cano-bracket-coordinates. In coordinate canoniche, con l'@eq:cano-jacobi-derivation nell'ultimo passaggio,
$$ \frac{\partial}{\partial t}\{f, g\} = \Bigl\{ \frac{\partial f}{\partial t}, g \Bigr\} + \Bigl\{ f, \frac{\partial g}{\partial t} \Bigr\} = -\{\{f, H\}, g\} - \{f, \{g, H\}\} = -\{\{f, g\}, H\} . $$
Quindi $\{f, g\}$ soddisfa la condizione della @prop:cano-first-integral. Su una varietà senza coordinate canoniche date, osserva che $X_{\partial f/\partial t} = \partial X_f/\partial t$, poiché $\omega$ non dipende da $t$. Quindi il primo passaggio vale anche lì.
:::

Questo è il **teorema di Poisson**. Non garantisce che $\{f, g\}$ sia nuovo. Per una particella libera con $H = \frac1{2m}p^2$ le funzioni $p$ e $f = q - tp/m$ sono costanti lungo le soluzioni. La loro parentesi è $\{f, p\} = 1$. In altri casi la parentesi è $0$ o una funzione di $f$ e $g$. Il caso migliore è il successivo.

## Momento angolare

Sia $N = \mathbb{R}^3 \times \mathbb{R}^3$ con $\omega = \sum dq^i \wedge dp_i$, e indica con $\mathbf{q}$ e $\mathbf{p}$ i due vettori. Il momento angolare è $\mathbf{M} = \mathbf{q} \times \mathbf{p}$, con componenti $M_1 = q^2p_3 - q^3p_2$ e così via in ordine ciclico. Sia $\varepsilon_{ijk}$ uguale a $1$ o $-1$ se $(i, j, k)$ è una permutazione pari o dispari di $(1, 2, 3)$, e $0$ altrimenti.

::: proposition prop:cano-angular-brackets (Parentesi con il momento angolare)
Per $i, j \in \{1, 2, 3\}$,
$$ \{M_i, q^j\} = \sum_k \varepsilon_{ijk}\,q^k , \qquad \{M_i, p_j\} = \sum_k \varepsilon_{ijk}\,p_k , \qquad \{M_i, M_j\} = \sum_k \varepsilon_{ijk}\,M_k . $$ {#eq:cano-angular}
Se $f$ è una funzione liscia di $\lvert\mathbf{q}\rvert^2$, $\lvert\mathbf{p}\rvert^2$ e $\mathbf{q} \cdot \mathbf{p}$, allora $\{M_i, f\} = 0$ per $i = 1, 2, 3$. In particolare $\{M_i, \lvert\mathbf{M}\rvert^2\} = 0$.
:::

::: lean prop:cano-angular-brackets
:::

Dimostra questo nell'@exr:cano-angular. Scritto esplicitamente, $\{M_1, M_2\} = M_3$, $\{M_2, M_3\} = M_1$ e $\{M_3, M_1\} = M_2$.

::: example ex:cano-angular-point (I parentesi in un punto)
Calcoliamo $\{M_1, M_2\}$ con l'@eq:cano-bracket-coordinates. Vale $M_1 = q^2p_3 - q^3p_2$ e $M_2 = q^3p_1 - q^1p_3$. L'unica coppia di variabili che compare in tutte e due è $q^3$ e $p_3$, quindi
$$ \{M_1, M_2\} = \frac{\partial M_1}{\partial q^3}\frac{\partial M_2}{\partial p_3} - \frac{\partial M_1}{\partial p_3}\frac{\partial M_2}{\partial q^3} = (-p_2)(-q^1) - q^2p_1 = M_3 . $$
In $\mathbf{q} = (1, 2, 0)$ e $\mathbf{p} = (0, 1, 3)$ ottieni $\mathbf{M} = (6, -3, 1)$, quindi $\{M_1, M_2\} = 1$ in quel punto. In questo punto il flusso di $M_1$ varia $M_2$ al tasso $X_{M_1}M_2 = \{M_2, M_1\} = -1$.
:::

La @fig:cano-angular mostra il significato. Lungo il flusso di $M_3$ il vettore $\mathbf{M}$ ha tasso $\{\mathbf{M}, M_3\} = (-M_2, M_1, 0) = \mathbf{e}_3 \times \mathbf{M}$. Quindi questo flusso ruota $\mathbf{M}$ attorno al terzo asse, e $\lvert\mathbf{M}\rvert$ non cambia.

::: figure fig:cano-angular {fig=c8-cano-angular width=0.95}
(a) Le parentesi delle componenti di $\mathbf{M}$. La parentesi di due componenti lungo una freccia è la terza, e in senso contrario alla freccia è meno la terza. (b) La sfera $\lvert\mathbf{M}\rvert^2 = 46$ con il vettore $\mathbf{M} = (6, -3, 1)$. Il flusso di $M_3$ muove $\mathbf{M}$ lungo la circonferenza, nella direzione $\mathbf{e}_3 \times \mathbf{M} = (3, 6, 0)$.
:::

Per il teorema di Poisson non esiste un sistema nello spazio per cui esattamente due componenti di $\mathbf{M}$ siano integrali. Se $M_1$ e $M_2$ sono integrali, allora $M_3 = \{M_1, M_2\}$ lo è pure.

## L'algebra del problema di Keplero

Sia $H = \frac1{2m}\lvert\mathbf{p}\rvert^2 - k/\lvert\mathbf{q}\rvert$ con $m, k > 0$. Il vettore di Runge-Lenz della @def:nwtn-runge-lenz è, con $\mathbf{x}' = \mathbf{p}/m$,
$$ \mathbf{A} = \frac1m\,\mathbf{p} \times \mathbf{M} - k\frac{\mathbf{q}}{\lvert\mathbf{q}\rvert} . $$ {#eq:cano-lenz}
è costante lungo ogni moto (@thm:nwtn-runge-lenz). Le ellissi corrispondono a $H < 0$. Sull'aperto $N_- = \{\mathbf{q} \ne \mathbf{0}, \; H < 0\}$ poni
$$ \mathbf{D} = \sqrt{\frac{m}{-2H}}\;\mathbf{A} . $$ {#eq:cano-scaled-lenz}

::: proposition prop:cano-kepler-algebra (Gli integrali del problema di Keplero)
Su $\{\mathbf{q} \ne \mathbf{0}\}$,
$$ \{M_i, A_j\} = \sum_k \varepsilon_{ijk}A_k , \qquad \{A_i, A_j\} = -\frac{2H}{m}\sum_k \varepsilon_{ijk}M_k . $$ {#eq:cano-lenz-brackets}
Su $N_-$ le sei funzioni $M_i$, $D_i$ sono integrali, sono linearmente indipendenti, e
$$ \{M_i, M_j\} = \sum_k \varepsilon_{ijk}M_k , \quad \{M_i, D_j\} = \sum_k \varepsilon_{ijk}D_k , \quad \{D_i, D_j\} = \sum_k \varepsilon_{ijk}M_k . $$ {#eq:cano-so4}
Lo spazio che generano è un'algebra di Lie rispetto al parentesi, ed è isomorfa all'algebra di Lie $\mathfrak{so}(4)$ delle matrici antisimmetriche $4 \times 4$, l'algebra di Lie di $SO(4)$.
:::

::: lean prop:cano-kepler-algebra
:::

Dimostra questo nell'@exr:cano-kepler-algebra. Le rotazioni dello spazio spiegano solo $\mathbf{M}$. Gli altri tre integrali non hanno un'origine così semplice (@prop:symn-not-from-space), e per questo si parla di una simmetria nascosta. Le combinazioni $\mathbf{B}^\pm = \frac12(\mathbf{M} \pm \mathbf{D})$ separano l'algebra: per l'@eq:cano-so4
$$ \{B^\pm_i, B^\pm_j\} = \sum_k \varepsilon_{ijk}B^\pm_k , \qquad \{B^+_i, B^-_j\} = 0 . $$
Queste sono due copie dell'algebra di $\mathbf{M}$ che commutano tra loro. L'enunciato riguarda le parentesi. Non dice che il gruppo $SO(4)$ agisca su tutto $N_-$. Le orbite con $\mathbf{M} = \mathbf{0}$ convergono verso il centro in un tempo finito, quindi il flusso di $H$ non è completo lì.

::: check chk:cano-integrals
1. Usa le parentesi per mostrare che $H = \frac1{2m}(p_1^2 + p_2^2) + U(q^1 - q^2)$ ha l'integrale $p_1 + p_2$.
2. Per $H = \frac12(p_1^2 + p_2^2 + (q^1)^2 + (q^2)^2)$ poni $f = p_1p_2 + q^1q^2$ e $g = q^1p_2 - q^2p_1$. Mostra che tutti e due sono integrali, e calcola $\{f, g\}$.
3. Mostra che $\lvert\mathbf{D}\rvert^2 + \lvert\mathbf{M}\rvert^2 = mk^2/(-2H)$. Usa $\lvert\mathbf{A}\rvert = ke$ e la formula per $e$ nell'@eq:nwtn-p-e.
:::
