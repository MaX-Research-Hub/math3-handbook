---
title: L'azione come funzione del punto finale
source: content/C8-classical-mechanics/09-hamilton-jacobi/03-hjac-principal-function.md
source_hash: "412689c4"
translator: agent
reviewed_by: ""
---

L'equazione di Hamilton-Jacobi ha una soluzione con un significato diretto. È l'azione del Capitolo 3, calcolata lungo i moti reali e considerata come funzione del punto finale [@landau1976, Capitolo VII], [@arnold1989, §46].

## Funzione principale di Hamilton

Sia $L(q, v, t)$ una lagrangiana iperregolare (@def:hmec-hyperregular) su un aperto di posizioni in $\mathbb{R}^n$, e sia $H$ la sua funzione hamiltoniana. Fissa un punto iniziale $(q_0, t_0)$. Il moto da $q_0$ è determinato dal suo primo momento $p_0$. La sua posizione al tempo $t$ è una funzione liscia di $p_0$ e $t$.

::: definition def:hjac-principal-function (Funzione principale di Hamilton)
Sia $V$ un aperto di punti $(q, t)$ con $t > t_0$. Per ogni $(q, t) \in V$ sia $\gamma_{q, t}$ un moto su $[t_0, t]$ da $q_0$ a $q$ il cui primo momento è una funzione liscia di $(q, t)$. La **funzione principale di Hamilton** di questa famiglia è
$$ \mathcal{S}(q, t) = \int_{t_0}^tL\bigl( \gamma_{q, t}(s), \gamma_{q, t}'(s), s \bigr)\,ds . $$ {#eq:hjac-principal}
:::

Nel Capitolo 3 la lettera $S$ indica l'azione di una qualsiasi curva (@def:varp-action). Qui ci sono solo i moti, e $\mathcal{S}$ è una funzione su $V$, non su uno spazio di curve.

Quando esiste una famiglia di questo tipo? Se la derivata del punto finale $q$ rispetto a $p_0$ è invertibile in un moto, allora il @thm:inverse-function dà una famiglia vicino a quel moto. Per tempi brevi succede sempre. Infatti $q = q_0 + (t - t_0)\,\partial H/\partial p(q_0, p_0, t_0) + O((t - t_0)^2)$, e lo stesso vale per le derivate rispetto a $p_0$, uniformemente sugli insiemi compatti di $p_0$. La matrice $\partial^2H/\partial p^2$ è invertibile, poiché $L$ è iperregolare. Quindi la derivata di $q$ è invertibile per $t - t_0 > 0$ piccolo. All'istante $t = t_0$ tutti i moti sono in $q_0$, e lì $\mathcal{S}$ ha una singolarità.

::: theorem thm:hjac-principal-function (La funzione principale risolve l'equazione)
Su $V$ la funzione $\mathcal{S}$ è liscia, e
$$ d\mathcal{S} = p\,dq - H\,dt , $$ {#eq:hjac-dprincipal}
dove $p$ è l'ultimo momento di $\gamma_{q, t}$, e $H$ è valutata in $(q, p, t)$. Quindi $\mathcal{S}$ risolve l'equazione di Hamilton-Jacobi @eq:hjac-time.
:::

Lo dimostri nell'@exr:hjac-principal-function. La formula per $\partial\mathcal{S}/\partial q$ viene dalla prima variazione (@thm:varp-first-variation) con un estremo mobile. Per un moto l'integrale nell'@eq:varp-first-variation-parts è $0$, e resta solo il termine all'estremo $L_v \cdot h = p \cdot h$.

::: example ex:hjac-principal-free (Due funzioni principali)
Sia $m = 1$ e $t_0 = 0$.

- Per la particella libera il moto verso $(q, t)$ ha velocità costante $(q - q_0)/t$, quindi $\mathcal{S} = \lvert q - q_0 \rvert^2/(2t)$. Allora $\partial\mathcal{S}/\partial q = (q - q_0)/t$ è il momento, e $-\partial\mathcal{S}/\partial t = \lvert q - q_0 \rvert^2/(2t^2)$ è l'energia.
- Per l'oscillatore $H = \frac12(p^2 + \nu^2q^2)$ il moto con $q(0) = q_0$ e $q(t) = q$ esiste ed è unico per $0 < \nu t < \pi$, e
$$ \mathcal{S}(q, t) = \frac{\nu}{2\sin\nu t}\Bigl( (q^2 + q_0^2)\cos\nu t - 2qq_0 \Bigr) . $$ {#eq:hjac-principal-oscillator}
Per $q_0 = 0$ e $q = \nu = 1$ questo è il valore $\frac12\cot t$ dell'@ex:varp-oscillator.
:::

## Dove i moti si incrociano

A $\nu t = \pi$ la formula @eq:hjac-principal-oscillator non è più valida. I moti da $q_0$ sono $q(t) = q_0\cos\nu t + \frac{p_0}\nu\sin\nu t$, e a $t = \pi/\nu$ tutti sono in $-q_0$, per ogni $p_0$ (@fig:hjac-principal). In questo punto arrivano infiniti moti, e in ogni altro punto a questo istante non ne arriva nessuno. Quindi $\mathcal{S}$ lì non è definita come funzione di $q$. Nel Capitolo 3 lo stesso tempo compariva come l'estremo dell'intervallo su cui l'azione ha un minimo (@prop:varp-short-minimum).

::: figure fig:hjac-principal {fig=c8-hjac-principal width=0.85}
Moti dell'oscillatore con $\nu = 1$ da $q_0 = \frac12$ a $t = 0$, per primi momenti da $-2$ a $2$. Tra l'asse $q$ e la linea tratteggiata ogni punto $(q, t)$ appartiene a un solo moto. A $t = \pi$ tutti i moti si incontrano in $q = -\frac12$.
:::

## Caratteristiche

Possiamo anche partire da valori iniziali qualsiasi $S(q, t_0) = \sigma(q)$. Ogni punto $q$ parta con il momento $p = \partial\sigma/\partial q$ e si muova secondo le equazioni di Hamilton, e $S$ cresca lungo il moto con la rapidità $p \cdot q' - H = L$. Finché l'applicazione dal punto iniziale $q$ alla posizione al tempo $t$ è un diffeomorfismo, questo dà un valore in ogni punto, e il risultato risolve l'@eq:hjac-time. I moti sono le caratteristiche dell'equazione alle derivate parziali. Quindi le equazioni di Hamilton e l'equazione di Hamilton-Jacobi sono due forme di un unico problema [@evans2010, Sezione 3.3].

## La funzione caratteristica

Supponi che $L$ e $H$ non dipendano da $t$, e sia $t_0 = 0$. Allora possiamo chiedere il moto da $q_0$ a $q$ con un'energia data $E$ al posto di un tempo dato.

::: definition def:hjac-characteristic-function (Funzione caratteristica di Hamilton)
Supponi che $\partial^2\mathcal{S}/\partial t^2 \ne 0$ in un punto di $V$. Vicino a quel punto, risolvi $-\partial\mathcal{S}/\partial t(q, t) = E$ rispetto a $t = t(q, E)$. La **funzione caratteristica di Hamilton** è
$$ W(q, E) = \mathcal{S}(q, t(q, E)) + E\,t(q, E) . $$ {#eq:hjac-characteristic}
:::

Il numero $E = -\partial\mathcal{S}/\partial t$ è l'energia del moto, per l'@eq:hjac-dprincipal. Quindi $W$ si ottiene da $-\mathcal{S}$ con lo stesso passaggio che porta da $L$ a $H$, ora nella coppia $(t, E)$. Da $dW = d\mathcal{S} + E\,dt + t\,dE$ si ottiene
$$ dW = p\,dq + t\,dE , \qquad \text{quindi} \qquad H\Bigl( q, \frac{\partial W}{\partial q} \Bigr) = E , \qquad \frac{\partial W}{\partial E} = t . $$ {#eq:hjac-dw}
Lungo il moto $L + H = p \cdot q'$, e quindi $W = \int_0^tp \cdot q'\,ds$. Questa è l'azione ridotta della @def:varp-reduced-action, presa lungo il moto.

::: example ex:hjac-characteristic-free (La particella libera)
Per $\mathcal{S} = \lvert q - q_0 \rvert^2/(2t)$ l'energia è $E = \lvert q - q_0 \rvert^2/(2t^2)$. Quindi $t = \lvert q - q_0 \rvert/\sqrt{2E}$, e $W = \sqrt{2E}\,\lvert q - q_0 \rvert$. La sua derivata in $E$ è $\lvert q - q_0 \rvert/\sqrt{2E} = t$.
:::

::: pitfall pit:hjac-three-s (Tre funzioni)
Una funzione generatrice $S(q, P)$ può essere qualsiasi funzione con l'@eq:hjac-mixed. Un integrale completo è una funzione generatrice che risolve anche l'equazione di Hamilton-Jacobi. La funzione principale $\mathcal{S}(q, t)$ è un'unica soluzione, e appartiene a un singolo punto iniziale.
:::

::: check chk:hjac-principal
1. Calcola $\mathcal{S}(q, t)$ per una particella libera di massa $m$, e verifica l'@eq:hjac-time.
2. Verifica dall'@eq:hjac-principal-oscillator che $\partial\mathcal{S}/\partial q$ è l'ultimo momento del moto.
3. Per l'oscillatore con $\nu = 1$, $q_0 = \frac12$, quanti moti vanno da $q_0$ a $q$ nel tempo $\frac{3\pi}2$?
:::
