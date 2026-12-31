---
title: Il tempo sull'orbita
source: content/C8-classical-mechanics/01-newton-two-body/08-nwtn-kepler-equation.md
source_hash: "0e40e0be"
translator: agent
reviewed_by: ""
---

Il @thm:nwtn-kepler-orbit dà la forma dell'orbita ma non il tempo. La posizione a un dato istante richiede un angolo in più e un'equazione che il metodo di Newton risolve [@goldsteinpoolesafko2002, Cap. 3].

## L'anomalia eccentrica

Prendi un'orbita ellittica con $M > 0$, il semiasse maggiore $a$, l'eccentricità $0 \le e < 1$ e $b = a\sqrt{1 - e^2}$. Ruota gli assi in modo che $\mathbf{M}$ sia diretto lungo $\mathbf{e}_3$ e $\mathbf{A}$ lungo $\mathbf{e}_1$. Sia $t_0$ un istante in cui il punto è più vicino al centro. Se $e = 0$, allora $\mathbf{A} = \mathbf{0}$; prendi un $t_0$ e fai coincidere $\mathbf{e}_1$ con $\mathbf{x}(t_0)$. Per il @cor:nwtn-orbit-from-a, il punto più vicino è $(a(1 - e), 0)$ e quello più lontano è $(-a(1 + e), 0)$, quindi l'orbita è
$$ \frac{(x + ae)^2}{a^2} + \frac{y^2}{b^2} = 1 . $$
Ogni punto di essa si può scrivere come $x = a(\cos u - e)$, $y = b\sin u$. Lungo il moto esiste esattamente una funzione continua $u(t)$ con questa proprietà e con $u(t_0) = 0$. È l'anomalia eccentrica, e $u$ è di classe $C^1$, come mostra la dimostrazione che segue.

::: proposition prop:nwtn-kepler-equation (Equazione di Keplero)
Sia $n = \sqrt{k/(ma^3)}$. Allora lungo il moto
$$ n(t - t_0) = u - e\sin u , $$ {#eq:nwtn-kepler-equation}
e la distanza è $r = a(1 - e\cos u)$. Il periodo è $T = 2\pi/n$.
:::

::: proof
Vicino a ogni suo valore, $u$ è una funzione di classe $C^1$ di $y = b\sin u$ dove $\cos u \ne 0$, e di $x = a(\cos u - e)$ dove $\sin u \ne 0$. Quindi $u$ è una funzione di classe $C^1$ di $t$. La distanza è
$$ r^2 = a^2(\cos u - e)^2 + a^2(1 - e^2)\sin^2 u = a^2(1 - 2e\cos u + e^2\cos^2 u) = a^2(1 - e\cos u)^2 . $$
La terza componente di $\mathbf{x} \times \mathbf{x}'$ è $xy' - yx'$, e $\mathbf{M} = M\mathbf{e}_3$. Con $x' = -a\sin u \, u'$ e $y' = b\cos u \, u'$,
$$ \frac{M}{m} = xy' - yx' = ab\bigl((\cos u - e)\cos u + \sin^2 u\bigr) u' = ab(1 - e\cos u) \, u' . $$
Per il @thm:nwtn-kepler-orbit, $M^2/(mk) = p = a(1 - e^2) = b^2/a$, quindi $M/m = b\sqrt{k/(ma)}$, e
$$ (1 - e\cos u) \, u' = \sqrt{\frac{k}{ma^3}} = n . $$
Integra da $t_0$ a $t$ con $u(t_0) = 0$. Questo dà l'@eq:nwtn-kepler-equation. Quando $u$ cresce di $2\pi$, il punto percorre una volta l'ellisse, e $t$ cresce di $2\pi/n$.
:::

::: lean prop:nwtn-kepler-equation
:::

La formula $T = 2\pi/n = 2\pi\sqrt{ma^3/k}$ è una seconda dimostrazione della terza legge di Keplero, la @prop:nwtn-third-law. Il numero $n$ è il moto medio. L'angolo $\ell = n(t - t_0)$, l'anomalia media, cresce uniformemente nel tempo. L'**equazione di Keplero** $u - e\sin u = \ell$ trasforma il tempo nell'anomalia eccentrica, e $u$ dà il punto $(a(\cos u - e), b\sin u)$.

## Una soluzione per ogni istante

::: proposition prop:nwtn-kepler-unique (L'equazione di Keplero ha una soluzione)
Sia $0 \le e < 1$. Per ogni $\ell \in \mathbb{R}$ l'equazione $u - e\sin u = \ell$ ha esattamente una soluzione $u(\ell)$. Se $0 \le \ell \le \pi$, allora $0 \le u(\ell) \le \pi$. Inoltre $u(-\ell) = -u(\ell)$ e $u(\ell + 2\pi) = u(\ell) + 2\pi$.
:::

::: proof
Sia $g(u) = u - e\sin u$. Allora $g'(u) = 1 - e\cos u \ge 1 - e > 0$, quindi $g$ è strettamente crescente e ha al più un punto con $g(u) = \ell$. Inoltre $g(u) \ge u - e$ e $g(u) \le u + e$, quindi $g(u) \to \pm\infty$ per $u \to \pm\infty$, e per il teorema dei valori intermedi $g$ assume il valore $\ell$. Se $0 \le \ell \le \pi$, allora $g(0) = 0 \le \ell$ e $g(\pi) = \pi \ge \ell$, quindi la soluzione appartiene a $[0, \pi]$. Infine $g(-u) = -g(u)$ e $g(u + 2\pi) = g(u) + 2\pi$, e l'unicità dà le ultime due affermazioni.
:::

::: lean prop:nwtn-kepler-unique
:::

## Il metodo di Newton

La funzione $f(u) = u - e\sin u - \ell$ è crescente e ha $f'' = e\sin u \ge 0$ su $[0, \pi]$, quindi è convessa lì. [[newton-method|Il metodo di Newton]] per una funzione convessa crescente, avviato a destra della radice, non la supera mai. Questo dà un algoritmo sicuro.

::: algorithm alg:nwtn-kepler-equation (L'equazione di Keplero col metodo di Newton)
1. In ingresso: $0 \le e < 1$ e $\ell \in \mathbb{R}$
2. poni $j$ uguale all'intero più vicino a $\ell/(2\pi)$ e $\ell \leftarrow \ell - 2\pi j$, in modo che $\lvert\ell\rvert \le \pi$
3. poni $s = 1$, e se $\ell < 0$ poni $s = -1$ e $\ell \leftarrow -\ell$
4. poni $u = \pi$
5. ripeti al massimo 50 volte:
6. $\quad$ poni $\delta = (u - e\sin u - \ell)/(1 - e\cos u)$ e $u \leftarrow u - \delta$
7. $\quad$ se $\lvert\delta\rvert \le 10^{-15}(1 + u)$, fermati
8. restituisci $2\pi j + s u$
:::

I passi 2 e 3 usano la @prop:nwtn-kepler-unique per portare $\ell$ in $[0, \pi]$. Le iterazioni del passo 6 decrescono verso la radice $u^*$: sia $u_i \ge u^*$ in $[0, \pi]$, così che $f(u_i) \ge 0$ e $u_{i+1} = u_i - f(u_i)/f'(u_i) \le u_i$. La convessità su $[u^*, u_i]$ dà $0 = f(u^*) \ge f(u_i) + f'(u_i)(u^* - u_i) = f'(u_i)(u^* - u_{i+1})$, quindi $u_{i+1} \ge u^*$. Una successione decrescente e limitata inferiormente converge, e il suo limite $L$ soddisfa $L = L - f(L)/f'(L)$, quindi $f(L) = 0$ e $L = u^*$. Vicino alla radice la convergenza è quadratica, poiché $f' \ge 1 - e > 0$. La funzione `SolveKepler` del pacchetto `kepler` esegue i passi da 2 a 8.

```go file=examples/C8/kepler/kepler.go region=kepler
k := math.Round(l / (2 * math.Pi))
l -= 2 * math.Pi * k
sign := 1.0
if l < 0 {
    sign, l = -1, -l
}
u := math.Pi
for i := 0; i < 50; i++ {
    du := (u - e*math.Sin(u) - l) / (1 - e*math.Cos(u))
    u -= du
    if math.Abs(du) <= 1e-15*(1+u) {
        break
    }
}
return 2*math.Pi*k + sign*u
```

::: example ex:nwtn-kepler-quarter (Un quarto di periodo sull'orbita di esempio)
Sull'orbita di esempio, $e = 0.44$ e $n = 2\pi/T = 0.419066$. A $t = T/4$ l'anomalia media è $\ell = \pi/2$. Il metodo di Newton da $u_0 = \pi$ dà le iterazioni
$$ 2.050762, \quad 1.976225, \quad 1.975289, \quad 1.975289 , $$
con un errore inferiore a $2 \times 10^{-7}$ dopo tre passi. Il ciclo si ferma al sesto passaggio, con $\delta = 0$. Il punto è
$$ x = a(\cos u - e) = -1.488487 , \qquad y = b\sin u = 1.474163 , \qquad r = a(1 - e\cos u) = 2.094934 . $$
In un quarto di periodo l'angolo $\theta = 2.361029$ ha superato $3\pi/4$, poiché il punto si muove rapidamente vicino al centro.
:::

L'iterazione di punto fisso $u \leftarrow \ell + e\sin u$ è una contrazione con fattore $e$ per l'@exr:nwtn-kepler-contraction, quindi converge, ma solo linearmente. Nello stesso esempio dà $2.010796$, $1.968887$, $1.976390$, $1.975098$ partendo da $u_0 = \ell$.

::: pitfall pit:nwtn-kepler-start (Un avvio sbagliato per il metodo di Newton)
Il metodo di Newton avviato in $u_0 = \ell$ può fallire quando $e$ è vicino a 1. Per $e = 0.99$ e $\ell = 0.1$, la derivata $1 - e\cos u_0$ vale $0.015$, e il primo passo salta a $6.71$, il secondo a $-55.3$. L'avvio $u_0 = \pi$ dell'@alg:nwtn-kepler-equation raggiunge la radice $0.8317$ in cinque passi.
:::

::: check chk:nwtn-kepler-equation
1. Risolvi l'equazione di Keplero per $\ell = \pi$ e per ogni $e$. Dove si trova il punto?
2. Per $e = 0.44$, quanto vale $u$ a $\ell = -\pi/2$? A $\ell = 5\pi/2$?
3. Dimostra che all'istante $t_0 + T/2$ il punto si trova nel punto più lontano dell'orbita.
:::
