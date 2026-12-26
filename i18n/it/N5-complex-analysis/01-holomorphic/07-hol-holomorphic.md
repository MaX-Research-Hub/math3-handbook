---
title: Funzioni olomorfe
source: content/N5-complex-analysis/01-holomorphic/07-hol-holomorphic.md
source_hash: "9cb3dbd2"
translator: agent
reviewed_by: ""
---

Una derivata complessa in un punto dice poco: $|z|^2$ ne ha una in $0$ e in nessun altro punto. Le funzioni che l'analisi complessa studia hanno una derivata complessa in ogni punto di un insieme aperto. Costituiscono l'oggetto principale di questo libro.

::: definition def:hol-holomorphic (Funzione olomorfa)
Sia $U \subseteq \mathbb{C}$ un insieme aperto. Una funzione $f \colon U \to \mathbb{C}$ è una **funzione olomorfa** su $U$ quando è derivabile in senso complesso in ogni punto di $U$. Indichiamo con $H(U)$ l'insieme delle funzioni olomorfe su $U$. Una funzione è olomorfa in un punto $a$ quando è olomorfa in un qualche disco $D(a, r)$.
:::

::: lean def:hol-holomorphic
:::

::: definition def:hol-entire (Funzione intera)
Una **funzione intera** è una funzione olomorfa su tutto $\mathbb{C}$.
:::

::: lean def:hol-entire
:::

I polinomi sono intere, e una funzione razionale $p/q$ è olomorfa sull'insieme aperto dove $q \neq 0$. La funzione dell'@ex:hol-exponential-cr è intera. Per la @prop:hol-rules, somme, prodotti e composizioni di funzioni olomorfe sono olomorfe, e lo sono anche i quozienti con denominatore privo di zeri. Quindi $H(U)$ è un anello, e uno spazio vettoriale su $\mathbb{C}$. Le funzioni $\bar z$, $\operatorname{Re} z$ e $|z|$ non sono olomorfe su alcun insieme aperto, per la @sec:hol-complex-derivative.

## Funzioni costanti

Una funzione reale con derivata $0$ su un intervallo è costante per il teorema di Lagrange. Nel piano l'intervallo diventa una regione, e la dimostrazione si sviluppa lungo i cammini della @prop:hol-region-polygonal.

::: theorem thm:hol-zero-derivative (Derivata nulla su una regione)
Sia $U$ una regione e $f \in H(U)$ con $f' = 0$ su $U$. Allora $f$ è costante.
:::

::: proof
Scrivi $f = u + iv$. Per il @thm:hol-cauchy-riemann, $u_x + i v_x = f' = 0$ e $v_y - i u_y = f' = 0$, quindi tutte e quattro le derivate parziali di $u$ e $v$ si annullano su $U$. Sia $[p, q]$ un segmento in $U$ parallelo all'asse reale. Su di esso $u$ è una funzione di $x$ con derivata $u_x = 0$, quindi $u(p) = u(q)$ per il teorema di Lagrange, e lo stesso vale per $v$. Per i segmenti paralleli all'asse immaginario usiamo $u_y = v_y = 0$. Per la @prop:hol-region-polygonal, due punti qualsiasi di $U$ sono uniti da un cammino di tali segmenti, quindi $f$ assume lo stesso valore in entrambi.
:::

::: lean thm:hol-zero-derivative
:::

La regione conta: la funzione dell'@ex:hol-not-region ha $f' = 0$ ma non è costante. Il @thm:hol-zero-derivative ha una serie di conseguenze, poiché molte condizioni su una funzione olomorfa impongono che la sua derivata si annulli.

::: proposition prop:hol-modulus-constant (Modulo costante o parte reale)
Sia $U$ una regione e sia $f \in H(U)$. Se $\operatorname{Re} f$ è costante, oppure $\operatorname{Im} f$ è costante, oppure $|f|$ è costante su $U$, allora $f$ è costante.
:::

::: proof
Scrivi $f = u + iv$. Se $u$ è costante, allora $u_x = u_y = 0$, quindi per l'@eq:hol-cauchy-riemann si ha $v_y = 0$ e $v_x = 0$, e $f' = u_x + i v_x = 0$. Applica il @thm:hol-zero-derivative. Il caso di $v$ è analogo.

Ora sia $|f|^2 = u^2 + v^2 = c$ su $U$. Se $c = 0$, allora $f = 0$. Altrimenti deriva rispetto a $x$ e $y$ e usa l'@eq:hol-cauchy-riemann per sostituire $v_x$ con $-u_y$ e $v_y$ con $u_x$:
$$ u u_x - v u_y = 0, \qquad v u_x + u u_y = 0 . $$
Questo è un sistema lineare in $(u_x, u_y)$ con determinante $u^2 + v^2 = c \neq 0$. Dunque $u_x = u_y = 0$ su $U$, e $u$ è costante per il @thm:hol-zero-derivative, applicato come nel primo caso.
:::

::: lean prop:hol-modulus-constant
:::

Dunque una funzione olomorfa su una regione a valori su una circonferenza è costante, e l'@exr:hol-line-constant mostra lo stesso per valori su una retta. Una funzione olomorfa a valori reali su una regione è costante. Le funzioni olomorfe sono rigide in un modo che le funzioni derivabili reali non sono.

## Parti reali e immaginarie armoniche

Sia $f = u + iv$ olomorfa su $U$ e supponiamo per il momento che $u$ e $v$ abbiano derivate parziali seconde continue. Deriva la prima equazione dell'@eq:hol-cauchy-riemann rispetto a $x$ e la seconda rispetto a $y$:
$$ u_{xx} = v_{yx}, \qquad u_{yy} = -v_{xy} . $$
Le derivate parziali miste di $v$ sono uguali per il teorema di Schwarz (@thm:schwarz), quindi $u_{xx} + u_{yy} = 0$. Lo stesso ragionamento vale per $v$.

::: corollary cor:hol-harmonic-parts (Parte reale e parte immaginaria sono armoniche)
Sia $f = u + iv \in H(U)$ e supponi che $u$ e $v$ abbiano derivate parziali seconde continue. Allora $u$ e $v$ sono armoniche su $U$: ciascuna è una [[harmonic-function|funzione armonica]] nel senso (@def:harmonic), con $\Delta u = \Delta v = 0$.
:::

::: lean cor:hol-harmonic-parts
:::

Il Capitolo 4 mostra che l'ipotesi sulle derivate seconde è soddisfatta da ogni funzione olomorfa: una funzione olomorfa ha derivate di ogni ordine. Allora la parte reale di ogni funzione olomorfa è armonica. Il Capitolo 8 procede nel verso opposto e trova, per una funzione armonica $u$ su un disco, una funzione armonica $v$ tale che $u + iv$ sia olomorfa.

::: example ex:hol-find-conjugate (Una funzione olomorfa con parte reale assegnata)
Sia $u = x^2 - y^2 + x$, che è armonica. Cerchiamo $v$ tale che $v_y = u_x = 2x + 1$ e $v_x = -u_y = 2y$. La prima equazione dà $v = 2xy + y + g(x)$, e la seconda dà allora $2y + g'(x) = 2y$, quindi $g$ è una costante $C$. Così $u + iv = z^2 + z + iC$.
:::

::: check chk:hol-holomorphic
1. Su quale insieme aperto $f(z) = 1/(z^2 + 1)$ è olomorfa?
2. Sia $f$ olomorfa su una regione e sia $f^2$ costante. Dimostra che $f$ è costante.
3. La funzione $u = x^2 + y^2$ è la parte reale di una funzione olomorfa?
:::
