---
title: "Il grafico della tangente"
source: content/S19-trigonometry/07-waves/04-wav-tangent.md
source_hash: "67e6d4c0"
translator: agent
reviewed_by: ""
---

La tangente $\tan x = \frac{\sin x}{\cos x}$ non è definita dove $\cos x = 0$, cioè in $x = \frac{\pi}{2} + k\pi$. Vicino a questi punti il coseno è piccolo e la tangente è grande. In questa sezione disegniamo il grafico e dimostriamo che ha asintoti verticali, con la definizione di S17.

## Periodo, zeri e simmetria

::: proposition prop:wav-tan-period (La tangente ha periodo $\pi$)
La tangente è una funzione periodica dispari con periodo $\pi$. Vale 0 esattamente nei punti $x = k\pi$ con $k$ intero.
:::

::: proof
Il dominio della tangente è l'insieme di tutti gli $x \ne \frac{\pi}{2} + k\pi$. Se $x$ appartiene al dominio, vi appartengono anche $x + \pi$ e $x - \pi$. Per la @prop:rad-repeat, $\tan(x + \pi) = \tan x$. Quindi $\pi$ è un periodo. Sia $0 < p < \pi$. Allora 0 appartiene al dominio, e $\tan(0 + p)$ non è definita oppure è uguale a $\frac{\sin p}{\cos p}$ con $\sin p > 0$. In entrambi i casi non è $\tan 0 = 0$. Quindi nessun numero in $(0, \pi)$ è un periodo, e $\pi$ è il più piccolo.

La tangente è dispari, perché $\tan(-x) = \frac{-\sin x}{\cos x} = -\tan x$ per la @prop:rad-symmetry. Infine, $\tan x = 0$ esattamente quando $\sin x = 0$, cioè in $x = k\pi$ per la @prop:wav-zeros.
:::

La tangente si ripete dunque due volte più spesso del seno. Per disegnarne il grafico basta conoscerlo in un intervallo di lunghezza $\pi$. Scegliamo l'intervallo $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$, tra due punti in cui non è definita.

## Un ramo

::: theorem thm:wav-tangent (La tangente in un periodo)
(a) Se $-\frac{\pi}{2} < a < b < \frac{\pi}{2}$, allora $\tan a < \tan b$.

(b) Per ogni numero reale $m$ esiste esattamente un $t$ con $-\frac{\pi}{2} < t < \frac{\pi}{2}$ e $\tan t = m$.
:::

::: proof
(a) Se $0 < a < b$, entrambi sono angoli acuti, e la @prop:rtt-increasing dà $\tan a < \tan b$. Se $a = 0$, allora $\tan b > 0 = \tan a$, perché $\sin b > 0$ e $\cos b > 0$. Per $a < b \le 0$ si usa il fatto che la tangente è dispari, come nella dimostrazione della @prop:wav-increasing. Se $a < 0 < b$, allora $\tan a < 0 < \tan b$.

(b) Siano $r = \sqrt{1 + m^2}$ e $Q = \left(\frac{1}{r}, \frac{m}{r}\right)$. Per la formula della distanza, $OQ = \frac{\sqrt{1 + m^2}}{r} = 1$. Quindi $Q$ sta sulla circonferenza goniometrica, e la sua prima coordinata è positiva. Come nella dimostrazione della @prop:wav-range, $Q = P(t)$ per un numero $t$ con $-\frac{\pi}{2} < t < \frac{\pi}{2}$. Allora $\tan t = \frac{m/r}{1/r} = m$. Per (a), due numeri diversi dell'intervallo hanno tangenti diverse, quindi $t$ è unico.
:::

La parte (b) segue anche dalla @prop:uci-slope: la retta $y = mx$ per l'origine ha un angolo di inclinazione $t$ compreso tra $-\frac{\pi}{2}$ e $\frac{\pi}{2}$, e la sua pendenza $m$ è $\tan t$. Quindi i valori della tangente riempiono tutta la retta dei numeri, a differenza dei valori del seno e del coseno.

In gradi, la parte (a) dice che la tangente cresce in $(-90^\circ, 90^\circ)$. Nel Capitolo 9 questo ci permette di confrontare due angoli di questo intervallo attraverso le loro tangenti.

## Gli asintoti

::: theorem thm:wav-asymptote (Asintoti della tangente)
Per ogni intero $k$, la retta $x = \frac{\pi}{2} + k\pi$ è un asintoto verticale del grafico di $y = \tan x$.
:::

::: proof
Per la @prop:wav-tan-period basta dimostrarlo per $k = 0$, in $a = \frac{\pi}{2}$. La tangente è definita in ogni $x$ con $0 < |x - a| < \pi$. Sia $0 < |x - a| < \frac{\pi}{3}$. Allora $\frac{\pi}{6} < x < \frac{5\pi}{6}$.

Primo, $\sin x > \frac12$. Per $\frac{\pi}{6} < x \le \frac{\pi}{2}$ questo vale per la @prop:wav-increasing, perché $\sin\frac{\pi}{6} = \frac12$. Per $\frac{\pi}{2} < x < \frac{5\pi}{6}$ si usa $\sin x = \sin(\pi - x)$, con $\pi - x$ compreso tra $\frac{\pi}{6}$ e $\frac{\pi}{2}$.

Secondo, $\cos x = \sin\left(\frac{\pi}{2} - x\right)$ per la @prop:rad-symmetry. Quindi per il @cor:rad-sin-bound, $|\cos x| \le |x - a|$, e $\cos x \ne 0$. Perciò
$$ |\tan x| = \frac{\sin x}{|\cos x|} > \frac{1}{2|x - a|} . $$
Sia ora $M > 0$, e sia $\delta$ il minore dei numeri $\frac{\pi}{3}$ e $\frac{1}{2M}$. Se $0 < |x - a| < \delta$, allora $|\tan x| > \frac{1}{2\delta} \ge M$. Questa è la @def:rfn-vertical.
:::

A sinistra di $\frac{\pi}{2}$ il coseno è positivo, quindi la tangente è grande e positiva. A destra è negativa e grande in valore assoluto. La @fig:wav-tangent mostra tre rami del grafico. Ogni ramo sale dall'asintoto alla sua sinistra all'asintoto alla sua destra, e passa per uno zero nel suo centro.

::: figure fig:wav-tangent {fig=s19-wav-tangent width=0.7}
Il grafico di $y = \tan x$ per $-\frac{3\pi}{2} < x < \frac{3\pi}{2}$, con gli asintoti tratteggiati. I tre rami sono copie l'uno dell'altro, spostate di $\pi$.
:::

::: example ex:wav-tan-solve (Tutte le soluzioni)
Trova tutti gli $x$ con $\tan x = 1$.

Per il @thm:wav-tangent c'è esattamente una soluzione in $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$, ed è $\frac{\pi}{4}$. Poiché il periodo è $\pi$, le soluzioni sono $x = \frac{\pi}{4} + k\pi$ con $k$ intero. Ogni ramo del grafico incontra la retta $y = 1$ esattamente una volta.
:::

::: pitfall pit:wav-tan-connect (Non unire i rami)
Un programma che disegna grafici può tracciare una linea quasi verticale in $x = \frac{\pi}{2}$, dalla cima di un ramo al fondo del successivo. Questa linea non fa parte del grafico. La tangente non ha alcun valore in $\frac{\pi}{2}$, e lì salta da valori positivi molto grandi a valori negativi molto grandi in valore assoluto.
:::

::: check chk:wav-tangent
1. Trova tutti gli $x$ con $\tan x = 0$ e tutti gli $x$ con $\tan x = -\sqrt3$.
2. Qual è il periodo di $y = \tan 3x$? Dove sono i suoi asintoti?
3. Qual è maggiore, $\tan 1.5$ o $\tan(-1.5)$? Qual è maggiore, $\tan 1.5$ o $\tan 1.6$? Spiegalo con il grafico.
:::
