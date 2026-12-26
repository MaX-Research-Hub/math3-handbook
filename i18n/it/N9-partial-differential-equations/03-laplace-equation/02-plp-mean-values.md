---
title: Valori medi
source: content/N9-partial-differential-equations/03-laplace-equation/02-plp-mean-values.md
source_hash: "ce4c959e"
translator: agent
reviewed_by: ""
---

## Il teorema della divergenza in $\mathbb{R}^n$

Sia $V$ un aperto limitato in $\mathbb{R}^n$ con bordo liscio, e sia $\nu$ la suo versore normale esterno. Sia $F$ un campo vettoriale di classe $C^1$ su un aperto che contiene la chiusura $\bar V$. Allora
$$ \int_V \operatorname{div} F \, dx = \int_{\partial V} F \cdot \nu \, dS . $$ {#eq:plp-divergence}
Qui $dS$ è la misura superficiale del bordo, che ha dimensione $n - 1$. Questo è il [[divergence-theorem|teorema della divergenza]]. N2 lo enuncia per solidi in $\mathbb{R}^3$ nel @thm:gauss-general, e dice che vale in $\mathbb{R}^n$. Qui usiamo la forma generale senza dimostrarla. Questo volume lo usa da qui in poi, e le dimostrazioni di questo capitolo lo usano solo per le palle. Per $F = \nabla u$ vale $\operatorname{div} F = \Delta u$ e $F \cdot \nu = \partial_\nu u$, la derivata nella direzione della normale.

Sulla sfera $\partial B(x, r)$ la misura $dS$ è $r^{n-1}$ volte la misura $\sigma$ della sfera unitaria $S^{n-1}$ (@def:cvar-surface-measure). Per $f$ continua,
$$ \int_{\partial B(x, r)} f \, dS = r^{n-1} \int_{S^{n-1}} f(x + r\xi) \, d\sigma(\xi) . $$ {#eq:plp-sphere-scaling}
Con $f = 1$ l'area è $n \omega_n r^{n-1}$.

## Medie su sfere

::: definition def:plp-spherical-mean (Media sferica)
Sia $u$ continua sulla sfera $\partial B(x, r)$ con $r > 0$. La **media sferica** di $u$ su questa sfera è
$$ M_u(x, r) = \frac{1}{n \omega_n} \int_{S^{n-1}} u(x + r\xi) \, d\sigma(\xi) = \frac{1}{n \omega_n r^{n-1}} \int_{\partial B(x, r)} u \, dS . $$ {#eq:plp-spherical-mean}
Se $u$ è definita in $x$, poni $M_u(x, 0) = u(x)$.
:::

::: lean def:plp-spherical-mean
:::

Se $u$ è continua su $\bar B(x, R)$, allora $M_u(x, r)$ è una funzione continua di $r \in [0, R]$. Infatti $u$ è uniformemente continua su questa palla compatta. Quindi $u(x + r\xi)$ varia di meno di $\varepsilon$ per ogni $\xi$ contemporaneamente, quando $r$ varia di meno di un opportuno $\delta$.

::: lemma lem:plp-mean-derivative (La derivata della media) {lean="none: Mathlib has no derivative of the spherical mean in the radius and no Gauss divergence theorem on a ball"}
Sia $u$ di classe $C^2$ su un aperto che contiene $\bar B(x, R)$. Per $0 < r < R$,
$$ \frac{\partial}{\partial r} M_u(x, r) = \frac{1}{n \omega_n r^{n-1}} \int_{B(x, r)} \Delta u \, dy . $$ {#eq:plp-mean-derivative}
:::

::: proof
La derivata di $u(x + r\xi)$ rispetto a $r$ è $\nabla u(x + r\xi) \cdot \xi$. È continua sul compatto $[0, R] \times S^{n-1}$, quindi è limitata. La misura $\sigma$ è finita. Quindi il @thm:mct-parameter-derivative permette di derivare sotto il segno di integrale, e
$$ \frac{\partial}{\partial r} M_u(x, r) = \frac{1}{n \omega_n} \int_{S^{n-1}} \nabla u(x + r\xi) \cdot \xi \, d\sigma(\xi) = \frac{1}{n \omega_n r^{n-1}} \int_{\partial B(x, r)} \nabla u \cdot \nu \, dS , $$
perché $\nu = \xi$ nel punto $x + r\xi$. Il teorema della divergenza dell'@eq:plp-divergence per la palla e $F = \nabla u$ dà la tesi.
:::

::: theorem thm:plp-mean-value (Proprietà del valor medio)
Sia $u$ di classe $C^2$ sull'aperto $U \subseteq \mathbb{R}^n$.

1. Se $u$ è armonica su $U$, allora per ogni palla chiusa $\bar B(x, r) \subseteq U$
$$ u(x) = M_u(x, r) = \frac{1}{\omega_n r^n} \int_{B(x, r)} u \, dy . $$ {#eq:plp-mean-value}
2. Se $u(x) = M_u(x, r)$ per ogni palla chiusa $\bar B(x, r) \subseteq U$, allora $u$ è armonica su $U$.

L'@eq:plp-mean-value vale anche se $u$ è continua su $\bar B(x, r)$ e armonica su $B(x, r)$.
:::

::: proof
*Parte 1.* La palla chiusa è compatta, quindi una palla più grande $\bar B(x, R)$ con $R > r$ è contenuta in $U$. Per il @lem:plp-mean-derivative la derivata di $s \mapsto M_u(x, s)$ è $0$ su $(0, R)$. Quindi la media è costante lì. Per $s \to 0$ tende a $u(x)$, e quindi $M_u(x, s) = u(x)$ per $0 < s < R$. Per la palla, le coordinate polari attorno a $x$ (@thm:cvar-polar) danno
$$ \int_{B(x, r)} u \, dy = \int_0^r n \omega_n s^{n-1} M_u(x, s) \, ds = u(x) \int_0^r n \omega_n s^{n-1} \, ds = \omega_n r^n u(x) . $$ {#eq:plp-ball-from-spheres}

*L'ultima affermazione.* Per $0 < s < r$, la parte 1 nell'aperto $B(x, r)$ dà $M_u(x, s) = u(x)$. Sia $s \to r$. La media è continua in $s \in [0, r]$, quindi $M_u(x, r) = u(x)$. Allora vale l'@eq:plp-ball-from-spheres come prima.

*Parte 2.* Supponi che $\Delta u(x) > 0$ per qualche $x \in U$. Per continuità $\Delta u > 0$ su una palla $B(x, R)$ con $\bar B(x, R) \subseteq U$. Per il @lem:plp-mean-derivative la media $M_u(x, r)$ cresce strettamente per $0 < r < R$. Ma per ipotesi ha il valore costante $u(x)$, e questo è assurdo. Se $\Delta u(x) < 0$, usa $-u$.
:::

::: lean thm:plp-mean-value
:::

Nel piano la prima formula è il @thm:harm-mean-value. La @fig:plp-mean-value mostra un esempio.

::: figure fig:plp-mean-value {fig=n9-plp-mean-value width=0.95}
La funzione armonica $u = e^x \cos y$. (a) Curve di uguale valore, e la circonferenza di centro $(0.3, 0.4)$ e raggio $1$. (b) I valori di $u$ lungo la circonferenza in funzione dell'angolo. La loro media è il valore $1.2433$ nel centro.
:::

La funzione $|x|^2$ non è armonica, e la sua media su $\partial B(x, r)$ è $|x|^2 + r^2$. La differenza $r^2$ è coerente con il @lem:plp-mean-derivative, poiché $\Delta |x|^2 = 2n$ e $\int_0^r \frac{2n \omega_n s^n}{n \omega_n s^{n-1}} \, ds = r^2$.

::: example ex:plp-shell (Teorema di Newton sui gusci)
Sia $a \in \mathbb{R}^3$, $a \ne 0$, e sia $u(x) = \frac{1}{|x - a|}$. Qual è la media di $u$ sulla sfera $|x| = r$? Per la @prop:plp-radial, $u$ è armonica all'esterno del punto $a$. Per $r < |a|$ la palla non contiene $a$, quindi la media è $u(0) = \frac{1}{|a|}$.

Per $r > |a|$ c'è un punto singolare all'interno, e calcoliamo. Ruota gli assi in modo che $a$ stia sul terzo asse. Per $x = r\xi$ sia $t = \xi_3$, così che $|x - a|^2 = r^2 + |a|^2 - 2r|a|t$. In coordinate sferiche (@thm:spherical-integral), $t = \cos \theta$ e la media di una funzione di $t$ è $\frac12 \int_{-1}^1 \dots \, dt$. Quindi
$$ M_u(0, r) = \frac12 \int_{-1}^1 \frac{dt}{\sqrt{r^2 + |a|^2 - 2r|a|t}} = \frac{(r + |a|) - \big| r - |a| \big|}{2r|a|} = \frac{1}{\max(r, |a|)} . $$ {#eq:plp-newton}
L'integrale converge anche per $r = |a|$, e la formula vale.

La media è simmetrica nei due ruoli. Quindi l'@eq:plp-newton è anche il potenziale nel punto $a$ di un guscio di raggio $r$ con massa totale $1$, distribuita uniformemente. All'esterno il guscio si comporta come se la sua massa fosse nel centro. All'interno il potenziale è costante, quindi il guscio non esercita nessuna forza (@fig:plp-shell). Newton lo dimostrò per le forze, con la geometria [@newton1687].
:::

::: figure fig:plp-shell {fig=n9-plp-shell width=0.7}
La media di $1/|x - a|$ sulla sfera $|x| = r$ in $\mathbb{R}^3$, con $a = (0, 0.6, 0.8)$, quindi $|a| = 1$. È $1$ per $r \le 1$ e poi $1/r$. I punti sono medie calcolate con la regola prodotto dell'@alg:plp-means.
:::

## Il viceversa per funzioni continue

La parte 2 del teorema suppone che $u$ abbia derivate seconde. Ora eliminiamo questa ipotesi.

::: theorem thm:plp-converse (Viceversa della proprietà del valor medio) {lean="none: Mathlib has no converse of the mean value property in R^n"}
Sia $u$ continua su $U$, e sia $u(x) = M_u(x, r)$ per ogni palla chiusa $\bar B(x, r) \subseteq U$. Allora $u$ ha derivate continue di ogni ordine su $U$, e $u$ è armonica.
:::

::: proof
Il piano ha tre passi. Regolarizza $u$ con un mollificatore radiale. Dimostra che questo non cambia $u$. Poi usa la parte 2 del @thm:plp-mean-value.

*Passo 1.* Sia $\varphi$ un [[mollifier|mollificatore]] su $\mathbb{R}^n$ che dipende solo da $|x|$, come l'esempio standard dopo la @def:lsp-mollifier. Scrivi $\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(x/\varepsilon) = \psi_\varepsilon(|x|)$. Si annulla per $|x| \ge \varepsilon$. Sia $x_0 \in U$, e scegli $\varepsilon > 0$ con $\bar B(x_0, 3\varepsilon) \subseteq U$. Sia $g = u$ su $\bar B(x_0, 3\varepsilon)$ e $g = 0$ altrove. Allora $g$ è integrabile su $\mathbb{R}^n$. Quindi $g * \varphi_\varepsilon$ ha derivate continue di ogni ordine, come mostra il testo dopo la @prop:lsp-mollify nella @sec:lsp-convolution.

*Passo 2.* Sia $|x - x_0| < \varepsilon$. Allora $\bar B(x, \varepsilon) \subseteq \bar B(x_0, 3\varepsilon)$. Le coordinate polari attorno a $x$ e l'ipotesi danno
$$ (g * \varphi_\varepsilon)(x) = \int_{B(x, \varepsilon)} u(y) \varphi_\varepsilon(x - y) \, dy = \int_0^\varepsilon \psi_\varepsilon(s) \, n \omega_n s^{n-1} M_u(x, s) \, ds = u(x) . $$ {#eq:plp-mollified}
Nell'ultimo passo $M_u(x, s) = u(x)$, e $\int_0^\varepsilon \psi_\varepsilon(s) n \omega_n s^{n-1} \, ds = \int \varphi_\varepsilon = 1$.

*Passo 3.* Quindi $u = g * \varphi_\varepsilon$ su $B(x_0, \varepsilon)$, e $u$ ha derivate continue di ogni ordine lì. Il punto $x_0$ era arbitrario. In particolare $u$ è di classe $C^2$, e la parte 2 del @thm:plp-mean-value mostra che $u$ è armonica.
:::

::: corollary cor:plp-smooth (Le funzioni armoniche sono lisce)
Una funzione armonica su $U$ ha derivate continue di ogni ordine su $U$, e ogni derivata parziale è a sua volta armonica.
:::

::: proof
Per la parte 1 del @thm:plp-mean-value una funzione armonica soddisfa l'ipotesi del @thm:plp-converse. Le derivate parziali commutano (@thm:schwarz), quindi $\Delta (D^\alpha u) = D^\alpha (\Delta u) = 0$.
:::

::: lean cor:plp-smooth
:::

Per l'equazione delle onde questo è falso: $u(x, t) = F(x - ct)$ non è più liscia di $F$.

## Medie al calcolatore

Una media su una sfera in $\mathbb{R}^3$ è un integrale sulla quota $t = \xi_3$ e sull'angolo $\phi$ attorno all'asse.

::: algorithm alg:plp-means (Medie su sfere con una regola prodotto)
In ingresso: una funzione $u$, un centro $c \in \mathbb{R}^3$, un raggio $r$ e un numero $m \ge 1$. In uscita: un'approssimazione di $M_u(c, r)$.

1. Calcola gli $m$ nodi $t_i$ e pesi $w_i$ della regola di Gauss-Legendre su $[-1, 1]$, con $\sum w_i = 2$.
2. Per ogni $t_i$, somma i valori di $u$ nei $2m$ punti con quota $t_i$ e angoli $\phi_j = \pi j/m$, $0 \le j < 2m$.
3. Moltiplica ogni somma per $w_i$, somma, e dividi per $4m$.
:::

```go file=examples/N9/laplace/laplace.go region=mean
// Mean returns the mean of u over the sphere with center c and radius r,
// by a product rule with m heights and 2m angles.
func Mean(u func(Point) float64, c Point, r float64, m int) float64 {
    heights, weights := gauss(m)
    sum := 0.0
    for i, t := range heights {
        s := math.Sqrt(1 - t*t)
        for j := range 2 * m {
            a := math.Pi * float64(j) / float64(m)
            x := Point{c[0] + r*s*math.Cos(a), c[1] + r*s*math.Sin(a), c[2] + r*t}
            sum += weights[i] * u(x)
        }
    }
    return sum / float64(4*m) // the weights have the sum 2
}
```

La regola è esatta per polinomi di grado al più $2m - 1$, salvo arrotondamenti. La somma su $2m$ angoli uguali integra esattamente $\cos^i \phi \sin^j \phi$ per $i + j < 2m$. Se $i$ o $j$ è dispari, la somma è $0$. Altrimenti resta un polinomio in $t$ di grado al più $2m - 1$, e la regola di Gauss con $m$ nodi lo integra esattamente. Un test calcola le medie di $20$ polinomi armonici di grado al più $7$ con $m = 5$. Differiscono dai valori nei centri di meno di $10^{-12}$.

Per $u = 1/|x - a|$ con $a = (0, 0.6, 0.8)$, quindi $|a| = 1$, e $m = 8$ il programma dà $1.0000008$ per $r = \frac12$ e $0.5000004$ per $r = 2$. Per l'@eq:plp-newton le medie esatte sono $1$ e $\frac12$.

::: check chk:plp-mean-values
1. Calcola la media di $x_1^2$ sulla sfera $|x| = r$ in $\mathbb{R}^n$ senza un integrale. Che cosa dà per la media di $3x_1^2 - x_2$?
2. Sia $u$ armonica su $\mathbb{R}^2 \setminus \{0\}$. Deve valere $u(x) = M_u(x, r)$ per $r > |x|$?
3. In quale punto della dimostrazione del @thm:plp-converse si usa che il mollificatore è radiale?
:::
