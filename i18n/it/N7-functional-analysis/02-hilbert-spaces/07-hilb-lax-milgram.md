---
title: Il teorema di Lax-Milgram
source: content/N7-functional-analysis/02-hilbert-spaces/07-hilb-lax-milgram.md
source_hash: "7fa3ee47"
translator: agent
reviewed_by: ""
---

Il problema al contorno
$$ -u'' + u = f \quad \text{su } (0, 1) , \qquad u(0) = u(1) = 0 $$
ha, per $f = 1$, la soluzione $u(x) = 1 - \cosh(x - \frac12) / \cosh \frac12$. Infatti $u'' = -\cosh(x - \frac12)/\cosh \frac12$, quindi $-u'' + u = 1$, e $u(0) = u(1) = 0$. Il suo valore massimo è $u(\frac12) = 1 - 1/\cosh \frac12 \approx 0.11318$. Per un $f \in L^2[0, 1]$ qualsiasi non c'è una formula così semplice. Questa sezione dimostra che il problema ha una e una sola soluzione in senso debole e la calcola con il metodo di Galerkin.

## La forma debole

Supponi che $u$ abbia due derivate continue e risolva il problema. Moltiplica l'equazione per $v \in H_0^1$ e integra. Poiché $v(0) = v(1) = 0$, un'integrazione per parti trasforma $-\int u'' v$ in $\int u' v'$, e
$$ \int_0^1 (u' v' + u v) = \int_0^1 f v \qquad \text{per ogni } v \in H_0^1 . $$
Questa forma del problema richiede solo una derivata di $u$, in $L^2$. Il suo primo membro è una forma bilineare in $u$ e $v$, e il suo secondo membro è un funzionale limitato di $v$.

::: definition def:hilb-coercive (Forme bilineari limitate e coercive)
Sia $H$ uno spazio di Hilbert reale e $a : H \times H \to \mathbb{R}$ una [[bilinear-form|forma bilineare]]. La forma $a$ è limitata se esiste $C$ tale che $|a(u, v)| \le C \lVert u \rVert \lVert v \rVert$ per ogni $u, v$. Una forma bilineare limitata $a$ è una **forma bilineare coerciva** se esiste $\alpha > 0$ tale che $a(u, u) \ge \alpha \lVert u \rVert^2$ per ogni $u \in H$.
:::

::: lean def:hilb-coercive
:::

La forma può non essere simmetrica. Un prodotto scalare è una forma simmetrica coerciva con $\alpha = C = 1$.

::: example ex:hilb-coercive-form (Una forma coerciva su $H_0^1$)
Su $H_0^1$ poni $a(u, v) = \int_0^1 (u' v' + u v)$. Allora $a(u, u) = \lVert u \rVert^2 + \int u^2 \ge \lVert u \rVert^2$, quindi va bene $\alpha = 1$. Per la disuguaglianza di Cauchy-Schwarz in $L^2$ e per la parte 2 della @prop:hilb-h01,
$$ \Big| \int_0^1 u v \Big| \le \Big( \int u^2 \Big)^{1/2} \Big( \int v^2 \Big)^{1/2} \le \frac16 \lVert u \rVert \lVert v \rVert , $$
quindi $|a(u, v)| \le \frac76 \lVert u \rVert \lVert v \rVert$, e va bene $C = \frac76$. La forma $b(u, v) = a(u, v) + \int_0^1 u' v$ dell'equazione $-u'' + u' + u = f$ non è simmetrica. È coerciva con lo stesso $\alpha$, poiché $\int u' u = \frac12 (u(1)^2 - u(0)^2) = 0$.
:::

Una forma può essere limitata ma non coerciva. Poni $a(u, v) = \int_0^1 (u' v' - \pi^2 u v)$, la forma di $-u'' - \pi^2 u = f$. Per $u = \sin \pi x$ si ottiene $a(u, u) = 0$, e $u$ risolve $-u'' - \pi^2 u = 0$ con $u(0) = u(1) = 0$, quindi la soluzione non è unica. L'@exr:hilb-lax-milgram-second mostra che $\int (u' v' - c u v)$ è coerciva per ogni $c < \pi^2$.

::: definition def:hilb-weak-solution (Soluzione debole)
Sia $f \in L^2[0, 1]$. Una soluzione debole di $-u'' + u = f$ con $u(0) = u(1) = 0$ è una funzione $u \in H_0^1$ tale che $a(u, v) = \int_0^1 f v$ per ogni $v \in H_0^1$, dove $a$ è la forma dell'@ex:hilb-coercive-form.
:::

::: lean def:hilb-weak-solution
:::

Una soluzione con due derivate continue è una soluzione debole, per l'integrazione per parti qui sopra. Viceversa, supponi che una soluzione debole $u$ abbia due derivate continue e che $f$ sia continua. Integra per parti all'indietro. Allora $g = -u'' + u - f$ è continua e $\int g v = 0$ per ogni $v \in H_0^1$. Se $g(x_0) > 0$, una piccola funzione a tenda $v$ centrata in $x_0$ dà $\int g v > 0$. Quindi $g = 0$ e $u$ risolve il problema.

## Il teorema

::: theorem thm:hilb-lax-milgram (Teorema di Lax-Milgram)
Sia $H$ uno spazio di Hilbert reale, $a$ una forma bilineare coerciva su $H$ con costanti $C$ e $\alpha$, e $\ell$ un funzionale lineare limitato su $H$. Esiste uno e un solo $u \in H$ tale che
$$ a(u, v) = \ell(v) \qquad \text{per ogni } v \in H , $$
e $\lVert u \rVert \le \lVert \ell \rVert / \alpha$.
:::

::: proof
Per il @thm:hilb-riesz-frechet esiste un operatore lineare limitato $A$ tale che $a(u, v) = \langle A u, v \rangle$ e un vettore $w$ tale che $\ell(v) = \langle w, v \rangle$, quindi l'equazione diventa $A u = w$. Qui $\lVert A u \rVert^2 = a(u, A u) \le C \lVert u \rVert \lVert A u \rVert$, quindi $\lVert A \rVert \le C$. Per $\rho > 0$ e $v \in H$,
$$ \lVert v - \rho A v \rVert^2 = \lVert v \rVert^2 - 2 \rho \, a(v, v) + \rho^2 \lVert A v \rVert^2 \le (1 - 2 \rho \alpha + \rho^2 C^2) \lVert v \rVert^2 . $$
Poni $\rho = \alpha / C^2$ e $T u = u - \rho (A u - w)$. Con $v = u - u'$ si ottiene $\lVert T u - T u' \rVert^2 \le (1 - \alpha^2 / C^2) \lVert u - u' \rVert^2$. Quindi $T$ è una contrazione con uno e un solo punto fisso, per il @thm:cmap-banach, e i punti fissi di $T$ sono le soluzioni. L'@exr:hilb-lax-milgram-proof dà i dettagli. Per la maggiorazione, $\alpha \lVert u \rVert^2 \le a(u, u) = \ell(u) \le \lVert \ell \rVert \lVert u \rVert$.
:::

::: lean thm:hilb-lax-milgram
:::

Questo è il **teorema di Lax-Milgram** [@laxmilgram1954]. Per $a$ simmetrica, il teorema di Riesz-Fréchet per il prodotto scalare $a$ dà subito $u$. Il teorema serve per le forme non simmetriche, come la forma $b$ dell'@ex:hilb-coercive-form.

::: example ex:hilb-lax-milgram-one (La soluzione per $f = 1$)
Prendi la forma $a$ dell'@ex:hilb-coercive-form su $H_0^1$, e $\ell(v) = \int_0^1 f v$ con $f \in L^2[0, 1]$, che è limitato per la @prop:hilb-h01. Il teorema dà una e una sola soluzione debole $u$ per ogni $f$.

Per $f = 1$, la funzione $u = 1 - \cosh(x - \frac12)/\cosh \frac12$ all'inizio della sezione ha due derivate continue, quindi è la soluzione debole. Con $\alpha = 1$ e $C = \frac76$ il fattore di contrazione è $\sqrt{1 - 36/49} = \frac{\sqrt{13}}{7} \approx 0.515$. La norma di $\ell$ è $\frac{1}{\sqrt{12}} \approx 0.2887$, per la @sec:hilb-riesz. La norma della soluzione è
$$ \lVert u \rVert = \Big( \int_0^1 \frac{\sinh^2 (x - \frac12)}{\cosh^2 \frac12} \, dx \Big)^{1/2} = \Big( \frac{\sinh 1 - 1}{2 \cosh^2 \frac12} \Big)^{1/2} \approx 0.2625 , $$
che è minore di $\lVert \ell \rVert / \alpha \approx 0.2887$, come dice il teorema.
:::

## Il metodo di Galerkin

Il teorema non dà una formula per $u$. Il metodo di Galerkin sostituisce $H$ con un sottospazio $V$ di dimensione finita e risolve la stessa equazione in $V$.

::: proposition prop:hilb-galerkin (Il metodo di Galerkin)
Siano $H$, $a$ e $\ell$ come nel @thm:hilb-lax-milgram, con soluzione $u$, e sia $V \subseteq H$ un sottospazio di dimensione finita.

1. Esiste uno e un solo $u_V \in V$ tale che $a(u_V, v) = \ell(v)$ per ogni $v \in V$.
2. $a(u - u_V, v) = 0$ per ogni $v \in V$.
3. $\lVert u - u_V \rVert \le \frac{C}{\alpha} \, \operatorname{dist}(u, V)$.
:::

::: proof
1. $V$ è chiuso, quindi è uno spazio di Hilbert, e $a$ e $\ell$ ristrette a $V$ soddisfano le ipotesi del teorema.
2. Sottrai $a(u_V, v) = \ell(v)$ da $a(u, v) = \ell(v)$ per $v \in V$.
3. Sia $v \in V$. Allora $u_V - v \in V$, e per la parte 2 si ha $a(u - u_V, u_V - v) = 0$. Quindi
$$ \alpha \lVert u - u_V \rVert^2 \le a(u - u_V, u - u_V) = a(u - u_V, u - v) \le C \lVert u - u_V \rVert \lVert u - v \rVert . $$
Dividi per $\alpha \lVert u - u_V \rVert$ e prendi l'estremo inferiore su $v \in V$.
:::

::: lean prop:hilb-galerkin
:::

La parte 3 è il lemma di Céa. Per $a$ simmetrica, la parte 2 dice che $u_V$ è la proiezione ortogonale di $u$ su $V$ rispetto al prodotto scalare $a$.

Su $H_0^1$ prendi le funzioni a tenda. Poni $h = 1/(n + 1)$ e $x_i = i h$. La tenda $\varphi_i$ vale $1$ in $x_i$, $0$ negli altri nodi e fuori da $(x_{i-1}, x_{i+1})$, ed è lineare tra i nodi. Sia $V_n$ lo spazio generato da $\varphi_1, \dots, \varphi_n$, cioè delle spezzate con i vertici nei nodi. Scrivi $u_n = \sum_j c_j \varphi_j$. Allora la parte 1 dà il sistema lineare $\sum_j a(\varphi_j, \varphi_i) c_j = \ell(\varphi_i)$. Per la forma dell'@ex:hilb-coercive-form,
$$ a(\varphi_i, \varphi_i) = \frac2h + \frac{2h}{3} , \qquad a(\varphi_i, \varphi_{i \pm 1}) = -\frac1h + \frac{h}{6} , $$
e $a(\varphi_i, \varphi_j) = 0$ per $|i - j| \ge 2$. Quindi la matrice è tridiagonale. Il valore $u_n(x_i)$ è $c_i$.

::: example ex:hilb-galerkin-one (Una tenda e quattro tende)
Prendi $f = 1$ e $n = 1$, quindi $h = \frac12$ e $\varphi_1$ è la tenda con vertice $1$ in $\frac12$. Allora $a(\varphi_1, \varphi_1) = 4 + \frac13 = \frac{13}{3}$ e $\ell(\varphi_1) = \int_0^1 \varphi_1 = \frac12$, quindi $c_1 = \frac{3}{26} \approx 0.11538$. Il valore esatto è $u(\frac12) \approx 0.11318$.

Con $n = 4$ tende, $h = \frac15$, il sistema dà i valori nei nodi $0.073197$, $0.109073$, $0.109073$, $0.073197$. I valori esatti $u(\frac15) \approx 0.072974$ e $u(\frac25) \approx 0.108743$ ne differiscono per meno di $4 \cdot 10^{-4}$. La @fig:hilb-galerkin mostra $u$, $u_1$ e $u_4$.
:::

::: figure fig:hilb-galerkin {fig=n7-hilb-galerkin width=0.95}
A sinistra: la soluzione $u$ di $-u'' + u = 1$, $u(0) = u(1) = 0$ (nero), con le soluzioni di Galerkin $u_1$ (una tenda) e $u_4$ (quattro tende), che sono spezzate. A destra: l'errore $\lVert u - u_n \rVert$ nella norma di $H_0^1$ in funzione del passo $h = 1/(n + 1)$, per $n = 1, 2, 4, 9, 19$. I punti sono vicini alla retta $0.267 \, h$.
:::

Gli errori in figura decrescono in proporzione a $h$. Il lemma di Céa spiega perché tendono a $0$. Sia $I_n u \in V_n$ la spezzata con $I_n u(x_i) = u(x_i)$. Sulla cella $(x_i, x_{i+1})$ la sua pendenza è $(u(x_{i+1}) - u(x_i)) / h$, che è il valor medio di $u'$ sulla cella. Quindi $(I_n u)' = E_h u'$, dove $E_h g$ prende il valor medio di $g$ su ogni cella. Per la disuguaglianza di Cauchy-Schwarz, il quadrato del valor medio di $g$ su una cella è al più il valor medio di $|g|^2$, quindi $\lVert E_h g \rVert_2 \le \lVert g \rVert_2$. Per una funzione continua $g$, sia $\omega_g(h)$ il massimo di $|g(s) - g(t)|$ con $|s - t| \le h$. Allora $|g - E_h g| \le \omega_g(h)$ in ogni punto, quindi $\lVert g - E_h g \rVert_2 \le \omega_g(h)$. Così
$$ \lVert u' - E_h u' \rVert_2 \le \lVert u' - g \rVert_2 + \lVert g - E_h g \rVert_2 + \lVert E_h (g - u') \rVert_2 \le 2 \lVert u' - g \rVert_2 + \omega_g(h) . $$
Per il @thm:lsp-dense, $\lVert u' - g \rVert_2$ si può rendere piccolo, e poi $\omega_g(h) \to 0$ per $h \to 0$, poiché $g$ è uniformemente continua. Quindi $\operatorname{dist}(u, V_n) \le \lVert u - I_n u \rVert = \lVert u' - E_h u' \rVert_2 \to 0$, e $u_n \to u$ in $H_0^1$ per il lemma di Céa. Per la parte 2 della @prop:hilb-h01 la convergenza è anche uniforme.

::: algorithm alg:hilb-galerkin (Galerkin con tende)
1. dato $n$ e $f$; poni $h = 1/(n + 1)$, $d = 2/h + 2h/3$ e $e = -1/h + h/6$
2. per $i = 1, \dots, n$, poni $b_i = h f(i h)$
3. poni $e_1' = e / d$ e $c_1 = b_1 / d$
4. per $i = 2, \dots, n$
5. | poni $m = d - e \, e_{i-1}'$
6. | poni $e_i' = e / m$ e $c_i = (b_i - e \, c_{i-1}) / m$
7. per $i = n - 1, \dots, 1$, poni $c_i = c_i - e_i' c_{i+1}$
8. restituisci $c_1, \dots, c_n$, i valori di $u_n$ nei nodi
:::

Il passo 2 sostituisce $\ell(\varphi_i) = \int f \varphi_i$ con $h f(x_i)$, poiché $\int \varphi_i = h$. I passi da 3 a 7 sono l'eliminazione di Gauss per una matrice tridiagonale, che costa $O(n)$ operazioni.

```go file=examples/N7/hilbert/hilbert.go region=galerkin
d, e := 2/h+2*h/3, -1/h+h/6 // the diagonal and the entries next to it
cp := make([]float64, n)    // the new upper entries
c := make([]float64, n)     // first the new right side, then the solution
for i := 0; i < n; i++ {
    b := h * f(float64(i+1)*h)
    if i == 0 {
        cp[i], c[i] = e/d, b/d
        continue
    }
    m := d - e*cp[i-1]
    cp[i], c[i] = e/m, (b-e*c[i-1])/m
}
for i := n - 2; i >= 0; i-- {
    c[i] -= cp[i] * c[i+1]
}
return c
```

::: check chk:hilb-lax-milgram
1. La forma $a(u, v) = \int_0^1 (u' v' + 2 u' v + u v)$ è coerciva su $H_0^1$? È simmetrica?
2. Scrivi la forma debole di $-u'' = 1$, $u(0) = u(1) = 0$. Quali $\alpha$ e $C$ vanno bene, e qual è la soluzione debole?
3. Risolvi $-u'' = 1$ con il metodo di Galerkin con una tenda. Confronta $c_1$ con il valore esatto $u(\frac12)$.
:::
