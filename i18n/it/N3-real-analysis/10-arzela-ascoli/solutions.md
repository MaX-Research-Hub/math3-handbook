---
title: Soluzioni
source: content/N3-real-analysis/10-arzela-ascoli/solutions.md
source_hash: "e268d124"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:asc-equicontinuous
1. Sì. Per le funzioni costanti $|f(x) - f(x')| = 0$, quindi ogni $\delta$ va bene per ogni $\varepsilon$, e la famiglia è uniformemente equicontinua. Non è limitata, nemmeno in un punto, poiché le costanti assumono tutti i valori reali.
2. Sì per la prima famiglia, poiché $|cx - cx'| \le 3|x - x'|$ e $\delta = \varepsilon/3$ va bene per ogni $c$. La seconda famiglia non è equicontinua in $0$. Per ogni $\delta > 0$, il punto $x = \delta/2$ e $c = 4\varepsilon/\delta$ danno $|cx - c \cdot 0| = 2\varepsilon$.
3. Abbiamo $|x/n - x'/n| \le |x - x'|$ per ogni $n$, quindi $\delta = \varepsilon$ va bene per tutta la famiglia. La funzione $f_1(x) = x$ non è limitata su $\mathbb{R}$.
:::

::: answer chk:asc-bounded
1. Sì a entrambe le domande. Ogni valore appartiene a $[-1, 1]$, quindi la famiglia è uniformemente limitata e quindi anche puntualmente limitata.
2. È limitata solo in $x = 0$, poiché $nx \to \infty$ per $x > 0$. Quindi non è puntualmente limitata. Non è equicontinua in $0$: per ogni $\delta > 0$, il punto $x = 1/n < \delta$ dà $|f_n(x) - f_n(0)| = 1$.
3. Gli estremi superiori $M_x = \sup_f |f(x)|$ esistono in ogni punto, ma l'estremo superiore di infiniti numeri finiti $M_x$ può essere infinito, come per le tende dell'@ex:asc-pointwise-not-uniform. La dimostrazione usa solo un numero finito di punti $x_i$, dove il massimo degli $M_i$ è finito.
:::

::: answer chk:asc-theorem
1. Sì. L'applicazione $c \mapsto \sin(\cdot + c)$ da $[0, 2\pi]$ a $C[0, 2\pi]$ soddisfa $\lVert \sin(\cdot + c) - \sin(\cdot + c') \rVert_\infty \le |c - c'|$, quindi è continua. Poiché $\sin(x + c)$ ha periodo $2\pi$ in $c$, l'insieme è l'immagine dell'intervallo compatto $[0, 2\pi]$ ed è quindi compatto. Il teorema di Arzelà-Ascoli mostra inoltre che è relativamente compatto, poiché è limitato da $1$ e ha pendenze al più $1$.
2. No. La funzione $\sin(cx)$ vale $1$ in $x = \pi/(2c)$, che tende a $0$ per $c \to \infty$, mentre il suo valore in $0$ è $0$. Quindi l'insieme non è equicontinuo in $0$ e per il @thm:asc-arzela-ascoli non è relativamente compatto.
3. È importante nella scelta di $N$. Ogni punto $d_i$ ha il suo $N_i$ e $N = \max_i N_i$ esiste perché i punti sono in numero finito. Con infiniti punti i numeri $N_i$ potrebbero non essere limitati.
:::

::: answer chk:asc-peano
1. Su $R = [0, 1] \times [-1, 1]$ si ha $M = \max (1 + y^2) = 2$, quindi $h = \min(1, \tfrac12) = \tfrac12$. La soluzione $\tan t$ esiste fino a $\pi/2$, quindi l'intervallo dato dal teorema è più corto di quello vero.
2. Il passo è $\tau = 1$. Allora $y_1 = 1 + \sqrt{1} = 2$ e $y_2 = 2 + \sqrt2 \approx 3.414$. La soluzione $(\tfrac{t}{2} + 1)^2$ vale $4$ in $t = 2$.
3. Poiché $f(t, 0) = \sqrt{0} = 0$, ogni passo di Eulero da $y_i = 0$ dà $y_{i+1} = 0$ e ogni poligono è la funzione nulla. Il teorema garantisce una soluzione, qui $y = 0$, e non pretende di trovare tutte.
:::

::: answer chk:asc-compact-operators
1. Sì. L'immagine è la retta dei multipli di $(1, 0, 0, \dots)$, quindi ha rango $1$, e un operatore di rango finito è compatto (@ex:asc-compact-operators).
2. Qui $(Tf)(x) = x \int_0^1 y f(y) \, dy$, quindi l'immagine è la retta dei multipli della funzione $x$. L'operatore ha rango $1$ ed è compatto per il punto 1 dell'@ex:asc-compact-operators.
3. No. Lo scorrimento a destra $S$ conserva le norme, quindi le immagini $S e_n = e_{n+1}$ dei versori soddisfano $\lVert S e_n - S e_m \rVert_2 = \sqrt2$ per $n \ne m$. Nessuna sottosuccessione converge, benché $(e_n)$ sia limitata.
:::

::: answer chk:asc-uses
1. Il primo insieme è relativamente compatto per la @prop:asc-c0-compact: ciascuna delle sue successioni soddisfa $|x_n| \le 1/n$, quindi l'insieme è limitato da $1$ e le sue code oltre $N$ sono minori di $1/N$. Non è chiuso, poiché i suoi elementi convergono a $(1, \tfrac12, \tfrac13, \dots)$. Il secondo insieme è limitato, ma il suo elemento con i termini $1$ nelle posizioni $k$ e $k + 1$ ha una coda di ampiezza $1$ oltre ogni $N < k$. Quindi non è relativamente compatto.
2. Ogni gradino ha un tratto orizzontale e uno verticale di lunghezza $1/m$, quindi la lunghezza è $m \cdot 2/m = 2$. I punti più distanti dalla diagonale sono i vertici fuori dalla diagonale, alla distanza $1/(m\sqrt2)$.
3. Nella dimostrazione che $\Gamma$ è chiuso: i valori $\gamma(t) = \lim_j \gamma_j(t)$ di un limite uniforme appartengono a $K$ perché $K$ è chiuso. Senza questa ipotesi, la curva limite potrebbe uscire da $K$ passando per un punto del bordo che manca.
:::

## Esercizi

::: solution exr:asc-equicontinuous-or-not
1. Su $[0, \tfrac12]$ si ha $|f_n'(x)| = n x^{n-1} \le n 2^{1-n} \le 1$. Quindi la famiglia ha costante di Lipschitz $1$ ed è uniformemente equicontinua per la @prop:asc-lipschitz-family. È equicontinua in ogni punto.
2. Sia $x \in [0, \pi]$ e $n \ge 2$, e supponiamo che $x \le \pi/2$. I punti $x + \frac{\pi}{2n}$ e $x + \frac{\pi}{n}$ appartengono a $[0, \pi]$. Ponendo $s = \sin nx$ e $c = \cos nx$, i valori di $f_n$ in $x$, $x + \frac{\pi}{2n}$ e $x + \frac{\pi}{n}$ sono $s$, $c$ e $-s$. Se $|s| \ge \tfrac12$, il primo e l'ultimo valore differiscono di $2|s| \ge 1$. Altrimenti $|c| \ge \sqrt3/2$, e i primi due valori differiscono di almeno $\sqrt3/2 - \tfrac12 > \tfrac13$. Per $x > \pi/2$ usiamo i punti $x - \frac{\pi}{2n}$ e $x - \frac{\pi}{n}$, con i valori $-c$ e $-s$. Quindi entro la distanza $\pi/n$ da $x$, la funzione $f_n$ differisce da $f_n(x)$ di più di $\tfrac13$. Per $\varepsilon = \tfrac13$ nessun $\delta$ vale per ogni $n$, e la famiglia non è equicontinua in nessun punto.
3. Sia $x > 0$. Per $t \ge x/2$ si ha $f_n'(t) = n/(1 + n^2 t^2) \le 1/(n t^2) \le 4/x^2$. Quindi su $[x/2, \infty)$ tutte le $f_n$ hanno costante di Lipschitz $4/x^2$, e la famiglia è equicontinua in $x$. Il caso $x < 0$ è analogo per simmetria. In $0$ la famiglia non è equicontinua, poiché $f_n(1/n) = \arctan 1 = \pi/4$ e $f_n(0) = 0$. Quindi non è uniformemente equicontinua.
:::

::: solution exr:asc-lipschitz-bound
1. Abbiamo $f_c'(x) = 1/(2\sqrt{x + c}) \le 1/(2\sqrt{c}) \le \tfrac12$, quindi per il teorema di Lagrange tutte le $f_c$ hanno costante di Lipschitz $\tfrac12$. Nessuna costante minore va bene, poiché $(\sqrt{1 + t} - 1)/t \to \tfrac12$ per $t \to 0$.
2. Sia $u \ge v \ge 0$. Allora $(\sqrt{v} + \sqrt{u - v})^2 = u + 2\sqrt{v(u - v)} \ge u$, quindi $\sqrt{u} - \sqrt{v} \le \sqrt{u - v}$. Dunque $|\sqrt{x + c} - \sqrt{x' + c}| \le \sqrt{|x - x'|}$ e $\delta = \varepsilon^2$ va bene per ogni $c > 0$. Una costante di Lipschitz $L$ per $\sqrt{x + c}$ su $[0, 1]$ deve soddisfare $L \ge 1/(2\sqrt{c})$, la pendenza in $0$. Questa non è limitata per $c \to 0$.
3. Su $[0, 1]$ si ha $|p'(x)| \le \sum_{k = 1}^{d} k |a_k| \le d(d + 1)/2$. Quindi $d(d + 1)/2$ è una costante di Lipschitz comune.
:::

::: solution exr:asc-sin-nx
1. Sviluppiamo il quadrato. Abbiamo $\int_0^{2\pi} \sin^2 nx \, dx = \pi$, e $\int_0^{2\pi} \sin nx \sin mx \, dx = \tfrac12 \int_0^{2\pi} (\cos(n - m)x - \cos(n + m)x) \, dx = 0$ per $n \ne m$. Quindi l'integrale è $\pi + \pi - 0 = 2\pi$.
2. L'integrale è al più $2\pi \lVert \sin nx - \sin mx \rVert_\infty^2$, quindi la norma è almeno $1$. Una successione uniformemente convergente sarebbe una successione di Cauchy rispetto alla norma del sup, il che è impossibile.
3. L'insieme è limitato da $1$. Sia $(g_j)$ una successione nell'insieme convergente in $C[0, 2\pi]$. È una successione di Cauchy, quindi $\lVert g_j - g_k \rVert_\infty < 1$ per $j, k \ge N$. Per il punto 2, $g_j = g_N$ per $j \ge N$, e il limite $g_N$ appartiene all'insieme. Quindi l'insieme è chiuso. La successione $(\sin nx)$ non ammette sottosuccessioni convergenti, quindi l'insieme non è compatto.
:::

::: solution exr:asc-convergent-equicontinuous
1. Sia $\varepsilon > 0$ e scegliamo $N$ tale che $\lVert f_n - f \rVert_\infty < \varepsilon/3$ per $n \ge N$. Le funzioni $f_1, \dots, f_{N-1}, f$, in numero finito, sono uniformemente continue per il @thm:mcont-heine-cantor, quindi esiste un $\delta > 0$ tale che $|g(x) - g(y)| < \varepsilon/3$ per ciascuna di esse quando $d(x, y) < \delta$. Per $n \ge N$ e $d(x, y) < \delta$,
$$ |f_n(x) - f_n(y)| \le |f_n(x) - f(x)| + |f(x) - f(y)| + |f(y) - f_n(y)| < \varepsilon . $$
2. Ogni successione in $S = \{ f \} \cup \{ f_n : n \ge 1 \}$ assume qualche valore infinite volte oppure ha una sottosuccessione degli $f_n$ con indici che tendono all'infinito, convergente a $f$. Quindi $S$ è compatto ed equicontinuo per il @thm:asc-arzela-ascoli. Un sottoinsieme di una famiglia equicontinua è equicontinuo e, sullo spazio compatto $K$, è uniformemente equicontinuo per il @thm:asc-uniform-equicontinuity.
3. Abbiamo $f_n(0) = 0$ e per $x > 0$ si ha $f_n(x) = 0$ appena $2/n < x$. Quindi $f_n \to 0$ in ogni punto. Ma $f_n(1/n) = 1$, dunque $\lVert f_n \rVert_\infty = 1$ e la convergenza non è uniforme. Poiché $1/n \to 0$ e $f_n(1/n) - f_n(0) = 1$, la famiglia non è equicontinua in $0$.
:::

::: solution exr:asc-unit-ball
1. Gli intervalli $[\frac{1}{n+1}, \frac1n]$ per $n$ diversi si incontrano al più in un estremo, dove entrambe le tende si annullano. In cima a $f_n$ si ha $f_n = 1$ e $f_m = 0$, quindi $\lVert f_n - f_m \rVert_\infty \ge 1$. Tutti i valori appartengono a $[0, 1]$, quindi la distanza è $1$. Nessuna sottosuccessione di $(f_n)$ è una successione di Cauchy, quindi $B$ non è sequenzialmente compatta né compatta.
2. Le tende $f_n$ si annullano in $0$ e assumono il valore $1$ in punti più vicini di $1/n$ a $0$, quindi $B$ non è equicontinua in $0$. Lo stesso vale in ogni punto $x_0 \in [0, 1]$: le funzioni $\max(0, 1 - n|x - x_0|)$ appartengono a $B$, assumono il valore $1$ in $x_0$ e il valore $0$ in un punto di $[0, 1]$ alla distanza $1/n$. Quindi $B$ non è equicontinua in nessun punto.
3. Chiamiamo questo insieme $L$. Ogni $f \in L$ soddisfa $|f(x)| = |f(x) - f(0)| \le x \le 1$. La famiglia ha costante di Lipschitz $1$, quindi è equicontinua. Un limite uniforme di funzioni in $L$ si annulla in $0$ e soddisfa $|f(x) - f(y)| \le |x - y|$, poiché entrambe le condizioni passano al limite in ogni punto. Quindi $L$ è chiuso, limitato ed equicontinuo, ed è compatto per il @thm:asc-arzela-ascoli.
:::

::: solution exr:asc-sqrt-solutions
1. Poiché $y' = \sqrt{|y|} \ge 0$, il teorema di Lagrange dà $y(s) \le y(t)$ per $s \le t$. L'insieme $Z$ è chiuso perché $y$ è continua, e $0 \in Z$. Se $s < u < t$ con $s, t \in Z$, allora $0 = y(s) \le y(u) \le y(t) = 0$, quindi $u \in Z$. Dunque $Z$ è un intervallo chiuso $[c_1, c_2]$ con $-\infty \le c_1 \le 0 \le c_2 \le \infty$.
2. Dove $y > 0$, la regola della catena dà $(2\sqrt{y})' = y'/\sqrt{y} = \sqrt{y}/\sqrt{y} = 1$. Dove $y < 0$, dà $(2\sqrt{-y})' = -y'/\sqrt{-y} = -1$.
3. Per $t > c_2$ si ha $y(t) \ge 0$ e $t \notin Z$, quindi $y(t) > 0$. Per il punto 2, $2\sqrt{y(t)} = t + C$ su $(c_2, \infty)$. Per $t \to c_2$ si ottiene $C = -c_2$, quindi $y(t) = \tfrac14 (t - c_2)^2$. Allo stesso modo $y(t) < 0$ e $2\sqrt{-y(t)} = c_1 - t$ per $t < c_1$, quindi $y(t) = -\tfrac14 (t - c_1)^2$. Con $y = 0$ su $Z$, si ottiene l'@eq:asc-sqrt-solutions.
:::

::: solution exr:asc-euler-compute
Il programma `examples/N3/peano` fornisce i seguenti valori finali in $t = 2$, con il valore finale della soluzione nell'ultima colonna.

| $k$ | $m = 10$ | $m = 160$ | $m = 20480$ | soluzione |
| --- | --- | --- | --- | --- |
| 2 | 0.973525 | 1.193618 | 1.209871 | 1.21 |
| 4 | 0.649322 | 0.991332 | 1.019872 | 1.0201 |
| 6 | 0.530902 | 0.960634 | 1.001663 | 1.002001 |
| 8 | 0.462420 | 0.949274 | 0.999751 | 1.0002 |
| 10 | 0.415399 | 0.942457 | 0.999466 | 1.00002 |
| 12 | 0.380156 | 0.937580 | 0.999368 | 1.000002 |

1. I poligoni convergono alla soluzione per ogni $k$, ma più lentamente al crescere di $k$. Con $20480$ passi l'errore è circa $10^{-4}$ per $k = 2$ e circa $6 \cdot 10^{-4}$ per $k = 12$.
2. L'applicazione $y \mapsto y + \tau \sqrt{y}$ è crescente su $[0, \infty)$, quindi il valore finale del poligono con $m$ passi è una funzione crescente continua di $y(0)$. Per $y(0) = 0$ è $0$. Perciò per $m$ fissato, i valori finali decrescono a $0$ per $k \to \infty$. Guardando i passi: il primo passo da $10^{-k}$ aggiunge solo $\tau \, 10^{-k/2}$, e il poligono resta vicino a $0$ per diversi passi prima di salire. La soluzione sale immediatamente, poiché $\sqrt{y}$ cresce di $\tfrac12$ per unità di tempo fin dall'inizio.
3. Le soluzioni $(10^{-k/2} + \tfrac{t}{2})^2$ convergono a $\tfrac14 t^2$, la soluzione con $c_2 = 0$, che è la soluzione massima per $t \ge 0$.
:::

::: solution exr:asc-pointwise-uniform
1. Sia $x \in K$ e $\varepsilon > 0$, e prendiamo $\delta$ tale che $|f_n(y) - f_n(x)| < \varepsilon$ per ogni $n$ quando $d(x, y) < \delta$. Per $n \to \infty$ si ottiene $|f(y) - f(x)| \le \varepsilon$ per $d(x, y) < \delta$. Quindi $f$ è continua in $x$.
2. Le funzioni a tenda dell'@exr:asc-convergent-equicontinuous convergono a $0$ in ogni punto di $[0, 1]$, un insieme denso, ma non uniformemente. Non sono equicontinue in $0$, quindi il lemma non si applica e la sua conclusione non vale.
3. La funzione $\arctan$ ha costante di Lipschitz $1$, quindi la famiglia è uniformemente equicontinua. Per ogni $x$, $\arctan(x - n) \to -\pi/2$. Ma $f_n(n) = 0$, quindi $\sup_x |f_n(x) + \pi/2| \ge \pi/2$, e la convergenza non è uniforme. Lo spazio $\mathbb{R}$ non è compatto.
4. Per la @prop:asc-uniform-bound e il @thm:asc-arzela-ascoli, ogni sottosuccessione di $(f_n)$ ammette una sottosuccessione uniformemente convergente, con limite $f$ per ipotesi. Supponiamo che $f_n \not\to f$ uniformemente. Allora esistono $\varepsilon > 0$ e una sottosuccessione tale che $\lVert f_{n_k} - f \rVert_\infty \ge \varepsilon$ per ogni $k$. Un'altra sottosuccessione converge uniformemente a $f$, il che è una contraddizione.
:::

::: solution exr:asc-lean
Il lemma `LipschitzWith.uniformEquicontinuous` prende la famiglia, la costante e il limite di Lipschitz per ogni elemento.

```lean
import Mathlib

theorem lipschitz_family_uniformEquicontinuous {ι : Type*} (f : ι → ℝ → ℝ)
    (K : NNReal) (h : ∀ i, LipschitzWith K (f i)) : UniformEquicontinuous f :=
  LipschitzWith.uniformEquicontinuous f K h

example : UniformEquicontinuous (fun (_ : ℕ) => Real.sin) :=
  lipschitz_family_uniformEquicontinuous _ 1 fun _ => Real.lipschitzWith_sin

#check @BoundedContinuousFunction.arzela_ascoli
```

Il teorema `BoundedContinuousFunction.arzela_ascoli` prende uno spazio topologico compatto $\alpha$, uno spazio metrico $\beta$, un insieme compatto $s \subseteq \beta$ e un insieme $A$ di mappe continue limitate $\alpha \to \beta$ a valori in $s$. Se $A$ è equicontinua, allora la chiusura di $A$ è compatta. Per $\beta = \mathbb{R}$ e $s = [-C, C]$ questo è il passo da (2) a (1) nel @thm:asc-arzela-ascoli. Mathlib non richiede una metrica su $\alpha$ e i suoi valori possono appartenere a uno spazio metrico qualsiasi, come nell'@exr:asc-compact-range.
:::

::: solution exr:asc-total-boundedness
1. Poiché $|f(d_i)| \le C$, ogni $j_i$ è un intero compreso tra $-C/\varepsilon - 1$ e $C/\varepsilon$. Quindi si verificano al massimo $(2C/\varepsilon + 2)^p$ tuple.
2. Siano $f, g \in A$ con la stessa tupla. Allora $f(d_i)$ e $g(d_i)$ appartengono allo stesso intervallo $[j_i \varepsilon, (j_i + 1)\varepsilon)$, quindi $|f(d_i) - g(d_i)| < \varepsilon$. Per $x \in K$ scegli $i$ tale che $d(x, d_i) < \delta$. Allora
$$ |f(x) - g(x)| \le |f(x) - f(d_i)| + |f(d_i) - g(d_i)| + |g(d_i) - g(x)| < 3\varepsilon . $$
3. Scegli una funzione di $A$ per ogni tupla che si verifica. Queste finitarie funzioni formano una $\varepsilon$-rete di $A$. Poiché $\varepsilon$ è arbitrario, $A$ è totalmente limitata e poiché $C(K)$ è completa, $A$ è relativamente compatta per la @prop:asc-relatively-compact.
:::

::: solution exr:asc-tonelli
1. Su $[a, a + \tau]$ si ha $y_m = y_0$. Supponi che $y_m$ sia definita e continua su $[a, a + j\tau]$ con valori in $[y_0 - r, y_0 + r]$. Per $t \in [a + j\tau, a + (j + 1)\tau]$ l'integrale coinvolge solo $s \le t - \tau \le a + j\tau$, quindi definisce $y_m(t)$. Poiché $|f| \le M$ su $R$, si ottiene $|y_m(t) - y_0| \le M(t - \tau - a) \le Mh \le r$, quindi i valori restano nell'intervallo e l'induzione prosegue. Per $s, t \in J$ la funzione integranda è limitata da $M$, quindi $|y_m(t) - y_m(s)| \le M |t - s|$.
2. Le funzioni $y_m$ sono limitate da $|y_0| + r$ e hanno costante di Lipschitz $M$. Per la @thm:asc-arzela-ascoli una successione $y_{m_k}$ converge uniformemente a una funzione $y \in C(J)$. Per ogni $t \in J$,
$$ \Big| y_m(t) - y_0 - \int_a^t f(s, y_m(s)) \, ds \Big| \le M\tau = \frac{Mh}{m} , $$
poiché i due integrali differiscono di un integrale su un intervallo di lunghezza al più $\tau$. Come nella dimostrazione della @thm:asc-peano, $f(s, y_{m_k}(s)) \to f(s, y(s))$ uniformemente per la continuità uniforme di $f$ su $R$. Nel limite $y(t) = y_0 + \int_a^t f(s, y(s)) \, ds$, e per il @lem:ode-integral-equation la funzione $y$ risolve il problema.
3. Poiché $f(t, 0) = 0$, l'integrale di $f(s, 0)$ è $0$ e per induzione ogni $y_m$ è $0$. Il limite è la soluzione $y = 0$.
:::

::: solution exr:asc-volterra-compact
1. Per $\lVert f \rVert_\infty \le 1$ si ha $|Vf(x) - Vf(x')| \le |x - x'|$ e $Vf(0) = 0$, quindi $|Vf| \le 1$. Dunque l'immagine della palla unitaria è limitata ed equicontinua, ed è relativamente compatta per il @thm:asc-arzela-ascoli. Quindi $V$ è compatta.
2. Supponi che $|V^{n-1} f(t)| \le \frac{t^{n-1}}{(n-1)!} \lVert f \rVert_\infty$. Allora $|V^n f(x)| \le \int_0^x \frac{t^{n-1}}{(n-1)!} \, dt \, \lVert f \rVert_\infty = \frac{x^n}{n!} \lVert f \rVert_\infty$. Quindi $\lVert V^n \rVert \le 1/n!$, e con $f = 1$ si ottiene $V^n 1 = x^n/n!$ con norma $1/n!$.
3. L'immagine contiene $V(x^k) = x^{k+1}/(k + 1)$ per ogni $k \ge 0$, e queste funzioni sono linearmente indipendenti. Quindi $V$ non ha rango finito. L'applicazione $L_m$ è lineare, i suoi valori sono somme di $m + 1$ funzioni a cappello, e $\lVert L_m g \rVert_\infty \le \lVert g \rVert_\infty$. Quindi $L_m V$ è un operatore limitato di rango finito. Sia $\lVert f \rVert_\infty \le 1$, così che $g = Vf$ abbia costante di Lipschitz $1$. Per $x \in [j/m, (j + 1)/m]$ il valore $L_m g(x)$ è compreso tra $g(j/m)$ e $g((j + 1)/m)$, entrambi a distanza $1/m$ da $g(x)$. Quindi $\lVert L_m V - V \rVert \le 1/m \to 0$.
:::

::: solution exr:asc-lp-compact
1. Sia $\lVert x \rVert_p \le C$ per $x \in A$, e sia $\varepsilon > 0$. Prendi $N$ con code minori di $\varepsilon^p$, e sia $P_N x = (x_1, \dots, x_N, 0, 0, \dots)$. L'insieme $P_N(A)$ è limitato in un sottospazio di dimensione $N$, quindi è totalmente limitato per la @cor:nsp-finite-dim. Prendi una $\varepsilon$-rete finita $\{ z_1, \dots, z_q \}$ di esso. Per $x \in A$ scegli $j$ tale che $\lVert P_N x - z_j \rVert_p < \varepsilon$. Allora $\lVert x - z_j \rVert_p \le \lVert P_N x - z_j \rVert_p + \lVert x - P_N x \rVert_p < 2\varepsilon$. Dunque $A$ è totalmente limitato. Lo spazio $\ell^p$ è completo, quindi $A$ è relativamente compatto per la @prop:asc-relatively-compact.
2. Un insieme relativamente compatto è totalmente limitato, quindi è limitato. Prendi una $\varepsilon$-rete finita $\{ y^1, \dots, y^q \}$ di $A$ in $\ell^p$. Ciascun $y^j$ soddisfa $\sum_{n > N_j} |y^j_n|^p < \varepsilon^p$ per un opportuno $N_j$, e sia $N = \max_j N_j$. Per $x \in A$ prendi $j$ con $\lVert x - y^j \rVert_p < \varepsilon$. La disuguaglianza di Minkowski sulle componenti oltre $N$ dà $(\sum_{n > N} |x_n|^p)^{1/p} < \varepsilon + \varepsilon = 2\varepsilon$.
3. È compatto. Chiama l'insieme $E$. Per $x \in E$ si ha $\sum x_n^2 \le \sum n x_n^2 \le 1$ e $\sum_{n > N} x_n^2 \le \frac1N \sum_{n > N} n x_n^2 \le \frac1N$. Dunque $E$ è limitato e ha code uniformemente piccole, ed è relativamente compatto per la parte 1. Se $x^{(j)} \to x$ in $\ell^2$ con $x^{(j)} \in E$, allora ogni componente converge, quindi $\sum_{n \le N} n x_n^2 \le 1$ per ogni $N$, e $x \in E$. Dunque $E$ è chiuso, ed è compatto.
:::

::: solution exr:asc-no-inverse
1. Spezza l'integrale in $y = x$:
$$ u(x) = (1 - x) \int_0^x y f(y) \, dy + x \int_x^1 (1 - y) f(y) \, dy . $$
La regola del prodotto e il teorema fondamentale dell'analisi danno $u'(x) = -\int_0^x y f(y) \, dy + \int_x^1 (1 - y) f(y) \, dy$, poiché i termini con $f(x)$ si cancellano. Allora $u''(x) = -x f(x) - (1 - x) f(x) = -f(x)$. Inoltre $u(0) = u(1) = 0$. Se $Tf = 0$, allora $f = -(Tf)'' = 0$, quindi $T$ è iniettiva.
2. La funzione $v = \sin(n\pi x)/(n\pi)^2$ soddisfa $-v'' = f_n$ e $v(0) = v(1) = 0$. La differenza $w = Tf_n - v$ ha $w'' = 0$ e $w(0) = w(1) = 0$, quindi $w = 0$. Dunque $T f_n = f_n/(n\pi)^2$.
3. Poniamo $g_n = g + f_n/(n\pi)^2 = T(f + f_n)$. Allora $\lVert g_n - g \rVert_\infty = 1/(n\pi)^2 \to 0$, ma le soluzioni $f + f_n$ e $f$ di $T h = g_n$ e $T h = g$ hanno distanza $\lVert f_n \rVert_\infty = 1$. Quindi la mappa inversa $Tf \mapsto f$ sull'immagine di $T$ non è continua in alcun punto $g$ e non è limitata.
:::

::: solution exr:asc-peano-rn
1. Usa la norma euclidea $|\cdot|$ su $\mathbb{R}^n$. L'induzione del @lem:asc-euler-polygons funziona parola per parola: se $|y_i - y_0| \le M(t_i - a) \le Mh \le r$, allora $(t_i, y_i) \in R$, quindi $|f(t_i, y_i)| \le M$ e $|y_{i+1} - y_0| \le M(t_{i+1} - a)$. I poligoni hanno valori nella palla e soddisfano $|\varphi_m(t) - \varphi_m(s)| \le M |t - s|$.
2. I poligoni formano un insieme limitato di $C([a, a + h], \mathbb{R}^n)$ con una costante di Lipschitz. Per il @thm:asc-arzela-ascoli con valori in $\mathbb{R}^n$, una sottosuccessione converge uniformemente a una qualche $\varphi$. La dimostrazione del @thm:asc-peano si applica quindi a ciascuna coordinata. Le funzioni a gradini $g_m$ convergono uniformemente a $f(s, \varphi(s))$ per la continuità uniforme di $f$ sull'insieme compatto $R$, e $\varphi$ risolve l'equazione integrale. Per il @lem:ode-integral-equation applicato a ciascuna coordinata, $\varphi$ risolve il problema.
3. Sia $|f| \le M$ su $[a, b] \times \mathbb{R}^n$, e prendi $\alpha = b - a$ e $r = M(b - a)$, oppure $r = 1$ se $M = 0$. Allora $h = \min(\alpha, r/M) = b - a$ per $M > 0$ e $h = \alpha = b - a$ per $M = 0$, e la parte 2 dà una soluzione su tutto $[a, b]$.
:::

::: solution exr:asc-compact-range
1. Sia $(f_n)$ una successione di Cauchy in $C(X, Y)$. Per ogni $x$ la successione $(f_n(x))$ è una successione di Cauchy in $Y$ e $Y$ è completa per la @prop:cpt-sequential-complete. Sia $f(x)$ il suo limite. Se $d(f_n, f_k) < \varepsilon$ per $n, k \ge N$, facendo tendere $k \to \infty$ si ottiene $d_Y(f_n(x), f(x)) \le \varepsilon$ per ogni $x$. Quindi $f_n \to f$ uniformemente e $f$ è continua per il @thm:nsp-uniform-limit.
2. Supponi che $\overline{A}$ sia compatto. Sia $\varepsilon > 0$ e prendi un $\varepsilon/3$-reticolo finito $g_1, \dots, g_q$ di $A$. Ciascuna $g_j$ è uniformemente continua, quindi un unico $\delta$ soddisfa $d_Y(g_j(x), g_j(x')) < \varepsilon/3$ per ogni $j$ quando $d(x, x') < \delta$. Per $f \in A$ scegli $j$ tale che $d(f, g_j) < \varepsilon/3$. Tre passaggi danno $d_Y(f(x), f(x')) < \varepsilon$. Quindi $A$ è equicontinua. Viceversa, sia $A$ equicontinua e sia $(f_n)$ una successione in $A$. Lo spazio $X$ ha un insieme denso numerabile per la @prop:cpt-separable. Ogni successione in $Y$ ha una sottosuccessione convergente, quindi il ragionamento diagonale della @prop:asc-diagonal fornisce una sottosuccessione che converge in ogni punto di $D$. La dimostrazione del @lem:asc-dense-convergence, con $d_Y$ al posto di $|\cdot|$, mostra che questa sottosuccessione è una successione di Cauchy in $C(X, Y)$. Per la parte 1 essa converge, quindi $A$ è relativamente compatta per la @prop:asc-relatively-compact.
3. Qui $X = Y = [0, 1]$ e l'insieme ha costante di Lipschitz $1$, quindi è equicontinuo e relativamente compatto per la parte 2. È chiuso, poiché la limitazione di Lipschitz si conserva nei limiti in ogni punto. Quindi è compatto e una funzione continua su di esso raggiunge il suo valore massimo per il @thm:mcont-extreme-value.
:::
