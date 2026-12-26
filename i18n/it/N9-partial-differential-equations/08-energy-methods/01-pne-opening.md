---
title: Un'identità
source: content/N9-partial-differential-equations/08-energy-methods/01-pne-opening.md
source_hash: "f51aac6c"
translator: agent
reviewed_by: ""
---

## Moltiplica e integra per parti

Sia $w$ di classe $C^2$ su $\bar U \times [0, T]$. La regola del prodotto dà $\operatorname{div}(w \nabla w) = w \, \Delta w + |\nabla w|^2$ e $\operatorname{div}(w_t \nabla w) = w_t \, \Delta w + \partial_t \, \tfrac12 |\nabla w|^2$. Integra su $U$. La derivata in $t$ può passare davanti all'integrale, poiché la funzione integranda e la sua derivata sono continue su un insieme compatto (@thm:mct-parameter-derivative). Il teorema della divergenza dà
$$ \int_U |\nabla w|^2 \, dx = -\int_U w \, \Delta w \, dx + \int_{\partial U} w \, \partial_\nu w \, dS , $$ {#eq:pne-by-u}
$$ \frac{d}{dt} \, \frac12 \int_U |\nabla w|^2 \, dx = -\int_U w_t \, \Delta w \, dx + \int_{\partial U} w_t \, \partial_\nu w \, dS . $$ {#eq:pne-by-ut}
La prima riga è un'identità per ogni istante, e vale anche per una funzione della sola $x$. Ora sostituiamo le equazioni. Per una soluzione dell'equazione di Laplace, dell'equazione del calore $w_t = \Delta w$ e dell'equazione delle onde $w_{tt} = \Delta w$ otteniamo nell'ordine
$$ \int_U |\nabla w|^2 \, dx = \int_{\partial U} w \, \partial_\nu w \, dS , $$ {#eq:pne-laplace-energy}
$$ \frac{d}{dt} \, \frac12 \int_U w^2 \, dx = -\int_U |\nabla w|^2 \, dx + \int_{\partial U} w \, \partial_\nu w \, dS , $$ {#eq:pne-heat-energy}
$$ \frac{d}{dt} \, \frac12 \int_U \big( w_t^2 + |\nabla w|^2 \big) \, dx = \int_{\partial U} w_t \, \partial_\nu w \, dS . $$ {#eq:pne-wave-energy}
Per l'equazione del calore il primo membro è $\int_U w \, w_t \, dx = \int_U w \, \Delta w \, dx$. Per l'equazione delle onde è $\int_U w_t w_{tt} \, dx$ più il primo membro dell'@eq:pne-by-ut, e gli integrali di $w_t \, \Delta w$ si cancellano.

Gli integrali su $\partial U$ sono $0$ se $w = 0$ su $\partial U$ per ogni $t$, e anche se lì $\partial_\nu w = 0$. Quello che resta ha un segno.

::: definition def:pne-energy-method (Metodo dell'energia) {lean="none: an informal description of a method, not a definition to state"}
Il **metodo dell'energia** moltiplica un'equazione differenziale per la funzione incognita, per la sua derivata in $t$, o per un'altra espressione che la contiene. Poi integra per parti e trae le conclusioni dal segno degli integrali che restano.
:::

Per l'unicità prendi la differenza $w$ di due soluzioni con gli stessi dati. Le equazioni sono lineari, quindi $w$ risolve l'equazione con dati $0$. Se $w = 0$ su $\partial U$, allora $\int |\nabla w|^2$ è $0$ per l'equazione di Laplace. Per il calore $\frac12 \int w^2$ non cresce, e per le onde $\frac12 \int (w_t^2 + |\nabla w|^2)$ è costante. In tutti e tre i casi segue $w = 0$.

L'energia vede meno del principio del massimo: limita un integrale di $w$, non i valori. Ma non richiede una funzione di confronto, tratta le derivate normali con la stessa facilità dei valori, e funziona per le onde, che non hanno principio del massimo.

::: example ex:pne-first (Una forma, due energie)
Sia $U = (0, 1)$. La funzione $e^{-\pi^2 t} \sin \pi x$ risolve l'equazione del calore, e $\frac12 \int_0^1 u^2 \, dx = \frac14 e^{-2\pi^2 t}$. La derivata di questo numero è $-\frac{\pi^2}{2} e^{-2\pi^2 t}$, e questa è $-\int_0^1 u_x^2 \, dx$, come dice l'@eq:pne-heat-energy. La funzione $\cos \pi t \, \sin \pi x$ risolve l'equazione delle onde. La sua energia è $\frac{\pi^2}{4} ( \sin^2 \pi t + \cos^2 \pi t ) = \frac{\pi^2}{4}$ a ogni istante.
:::

::: pitfall pit:pne-boundary (Il bordo può alimentare l'energia)
La funzione $u = x^2 + 2t$ risolve l'equazione del calore su $(0, 1)$, e $\int_0^1 u^2 \, dx$ cresce. L'integrale di bordo in $x = 1$ è $u \, u_x = 2(1 + 2t)$, e questo calore entra attraverso l'estremo. Prima di affermare che un'energia decresce, esamina i termini di bordo.
:::

::: check chk:pne-opening
1. Quali condizioni al bordo diverse da $w = 0$ e $\partial_\nu w = 0$ rendono l'integrale di bordo nell'@eq:pne-heat-energy al più $0$?
2. Sia $w_t = \Delta w - w$ su $U$ con $w = 0$ su $\partial U$. Qual è la derivata di $\frac12 \int_U w^2 \, dx$?
3. Calcola entrambi i membri dell'@eq:pne-laplace-energy per $w = xy$ sul disco unitario.
:::
