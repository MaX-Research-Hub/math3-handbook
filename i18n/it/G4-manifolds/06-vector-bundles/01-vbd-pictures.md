---
title: Due fibrati sulla circonferenza
source: content/G4-manifolds/06-vector-bundles/01-vbd-pictures.md
source_hash: "39fc9039"
translator: agent
reviewed_by: ""
---

Le due famiglie di rette della @fig:vbd-opening sono varietà di dimensione $2$ con un'applicazione suriettiva sulla circonferenza, e ogni fibra dell'applicazione è una retta con le operazioni di uno spazio vettoriale.

## Il cilindro e il nastro di Möbius

::: example ex:vbd-cylinder (Il cilindro)
Sia $E_0 = S^1 \times \mathbb{R}$, con la proiezione $\pi(p, v) = p$. La fibra $\pi^{-1}(p) = \{ p \} \times \mathbb{R}$ è una retta, ed è uno spazio vettoriale con $(p, v) + (p, w) = (p, v + w)$ e $c(p, v) = (p, cv)$. L'applicazione $s(p) = (p, 1)$ sceglie un punto in ogni fibra, e quel punto non è mai $0$.
:::

::: example ex:vbd-mobius-band (Il nastro di Möbius)
Su $\mathbb{R} \times \mathbb{R}$, identifica $(t, v)$ con $(t + 2\pi, -v)$, e quindi con $(t + 2\pi m, (-1)^m v)$ per ogni intero $m$. Sia $E_1$ l'insieme delle classi $[t, v]$, con la topologia quoziente, e sia $\pi[t, v] = (\cos t, \sin t)$. Questo è ben definito, poiché gli angoli $t$ e $t + 2\pi m$ danno lo stesso punto di $S^1$. La fibra sopra $p = (\cos t, \sin t)$ è l'insieme delle classi $[t, v]$ con $v \in \mathbb{R}$, una retta. Le sue operazioni sono
$$ [t, v] + [t, w] = [t, v + w] , \qquad c[t, v] = [t, cv] . $$ {#eq:vbd-mobius-operations}
Non dipendono dall'angolo $t$ scelto per il punto $p$: con l'angolo $t + 2\pi$ tutti e tre i vettori cambiano segno, e $-v - w = -(v + w)$.
:::

$E_1$ è il nastro di Möbius aperto. È il nastro G1 (@fig:spq-mobius) con l'altezza resa infinita. È anche il [[mobius-band|nastro di Möbius]] di N2 senza bordo.

Vicino a ogni punto, $E_1$ è un prodotto. Fissa un angolo $t_0$, e sia $J$ l'arco dei punti $(\cos t, \sin t)$ con $t_0 < t < t_0 + 2\pi$, che è la circonferenza privata di un punto. Ogni classe $[t, v]$ sopra $J$ ha esattamente un rappresentante con il suo angolo nell'intervallo $(t_0, t_0 + 2\pi)$. Quindi
$$ \Phi_J[t, v] = \big( (\cos t, \sin t), \, v \big) , \qquad t_0 < t < t_0 + 2\pi , $$ {#eq:vbd-mobius-chart}
è una biiezione di $\pi^{-1}(J)$ su $J \times \mathbb{R}$, ed è lineare su ogni fibra, per l'@eq:vbd-mobius-operations, ed è un omeomorfismo, poiché l'applicazione quoziente è aperta sulla striscia $(t_0, t_0 + 2\pi) \times \mathbb{R}$. Sopra $J$ il nastro è il prodotto $J \times \mathbb{R}$, come il cilindro.

## Sezioni

Una sezione di $E_0$ o $E_1$ è un'applicazione $s \colon S^1 \to E$ con $\pi(s(p)) = p$ per ogni $p$, una scelta di un punto in ogni fibra. Il cilindro ha la sezione $p \mapsto (p, 1)$, che non si annulla mai. Il nastro non ne ha nessuna di questo tipo.

::: example ex:vbd-mobius-section (Ogni sezione del nastro si annulla)
Sia $s \colon S^1 \to E_1$ una sezione continua. Per ogni $t$ scrivi $s(\cos t, \sin t) = [t, f(t)]$, con l'altezza $f(t)$ presa all'angolo $t$. Vicino a ogni $t$ la funzione $f$ è la seconda componente di $\Phi_J \circ s$ per un arco $J$, quindi $f$ è continua. L'angolo $t + 2\pi$ dà lo stesso punto, quindi $[t + 2\pi, f(t + 2\pi)] = [t, f(t)] = [t + 2\pi, -f(t)]$, e
$$ f(t + 2\pi) = -f(t) . $$
Se $f(0) = 0$, allora $s$ si annulla in $(1, 0)$. Altrimenti $f(0)$ e $f(2\pi)$ hanno segni opposti, e $f$ ha uno zero in $(0, 2\pi)$ per il teorema dei valori intermedi. In tutti e due i casi $s(p) = 0$ in qualche punto $p$. Nel riquadro (b) della @fig:vbd-opening, $f(t) = 0.8\cos(t/2)$, che si annulla per $t = \pi$.
:::

Quindi il cilindro e il nastro sono diversi, benché vicino a ogni punto siano uguali. Un'applicazione $F \colon E_0 \to E_1$ con $\pi \circ F = \pi$ che sia un isomorfismo lineare su ogni fibra manderebbe la sezione $(p, 1)$ in una sezione di $E_1$ che non si annulla mai. Quindi un'applicazione così non esiste, nemmeno solo continua.

## Il fibrato tangente della circonferenza

Il fibrato tangente $TS^1$ del Capitolo 2 è una famiglia di rette sulla circonferenza. Per l'@ex:tgt-circle-bundle l'applicazione $(p, c) \mapsto (p, c \, \partial_\theta|_p)$ è un diffeomorfismo di $S^1 \times \mathbb{R}$ su $TS^1$, ed è lineare su ogni fibra. Quindi $TS^1$ è il cilindro, non il nastro. Come insieme di vettori del piano, $T_pS^1$ è la retta per $p$ ortogonale a $p$, e $\partial_\theta|_p$ è il vettore $(-y, x)$ in $p = (x, y)$.

::: check chk:vbd-pictures
1. È $[\pi, 2] = [-\pi, -2]$ in $E_1$? È $[\pi, 2] = [3\pi, 2]$?
2. Quale tra $f(t) = \sin(t/2)$ e $f(t) = \sin t$ dà una sezione $[t, f(t)]$ di $E_1$? Dove si annulla?
3. In $p = (0, 1)$, quale numero $c$ dà il vettore $(-3, 0)$ di $T_pS^1$ come $c \, \partial_\theta|_p$?
:::
