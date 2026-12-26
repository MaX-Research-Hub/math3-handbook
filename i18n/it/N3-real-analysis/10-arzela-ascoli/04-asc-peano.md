---
title: Il teorema di esistenza di Peano
source: content/N3-real-analysis/10-arzela-ascoli/04-asc-peano.md
source_hash: "9e64d648"
translator: agent
reviewed_by: ""
---

Il teorema di Picard-Lindelöf (@thm:cmap-picard-local) risolve $y' = f(t, y)$ quando $f$ soddisfa una condizione di Lipschitz rispetto a $y$. Senza questa condizione una soluzione esiste comunque, quando $f$ è continua. L'unicità può venire meno, quindi nessuna contrazione può trovare la soluzione.

Lavoriamo con una sola equazione reale. Siano $\alpha, r > 0$ e sia $f$ continua sul rettangolo
$$ R = [a, a + \alpha] \times [y_0 - r, y_0 + r] . $$ {#eq:asc-rectangle}
Sia $M > 0$ un numero con $|f| \le M$ su $R$, e siano $h = \min(\alpha, r/M)$ e $J = [a, a + h]$, come nel @thm:cmap-picard-local.

## Poligoni di Eulero

Per $m \ge 1$ sia $\tau = h/m$ e $t_i = a + i\tau$ per $i = 0, \dots, m$. Il poligono di Eulero $\varphi_m$ della @def:euler-method ha i valori
$$ y_{i+1} = y_i + \tau f(t_i, y_i) \qquad (i = 0, \dots, m - 1) $$ {#eq:asc-euler-step}
nei nodi $t_i$, ed è lineare tra i nodi.

::: lemma lem:asc-euler-polygons (I poligoni di Eulero restano nel rettangolo)
Ogni poligono $\varphi_m$ è definito su $J$, soddisfa $|\varphi_m(t) - y_0| \le M(t - a) \le r$, e ha pendenze al massimo $M$:
$$ |\varphi_m(t) - \varphi_m(t')| \le M |t - t'| \qquad (t, t' \in J) . $$ {#eq:asc-euler-lipschitz}
Sia $g_m(s) = f(t_i, y_i)$ per $t_i \le s < t_{i+1}$, e $g_m(t_m) = f(t_{m-1}, y_{m-1})$. Allora
$$ \varphi_m(t) = y_0 + \int_a^t g_m(s) \, ds \qquad (t \in J) . $$ {#eq:asc-euler-integral}
:::

::: proof
Dimostriamo per induzione su $i$ che $|y_i - y_0| \le M(t_i - a)$. Vale per $i = 0$. Se vale per $i < m$, allora $|y_i - y_0| \le Mh \le r$, quindi $(t_i, y_i) \in R$ e $|f(t_i, y_i)| \le M$. Allora l'@eq:asc-euler-step dà $|y_{i+1} - y_0| \le M(t_i - a) + M\tau = M(t_{i+1} - a)$. Così ogni segmento ha pendenza $f(t_i, y_i)$ di valore assoluto al massimo $M$, il che dà l'@eq:asc-euler-lipschitz e la stima $|\varphi_m(t) - y_0| \le M(t - a)$. La funzione $g_m$ è la pendenza di $\varphi_m$ su ogni segmento, il che dà l'@eq:asc-euler-integral.
:::

La @fig:asc-euler-polygons mostra quattro poligoni di Eulero per una stessa equazione.

::: figure fig:asc-euler-polygons {fig=n3-asc-euler-polygons width=0.62}
I poligoni di Eulero di $y' = t - y^2$, $y(0) = 1$ su $[0, 3]$ con $m = 2, 4, 8$ e $16$ passi, e la soluzione in nero. I poligoni finiscono in $1.375$, $1.559$, $1.639$ e $1.636$, e la soluzione in $1.633$. Tutti hanno pendenze al massimo $\tfrac54$, quindi formano una famiglia equicontinua.
:::

## Il teorema

::: theorem thm:asc-peano (Teorema di esistenza di Peano)
Sia $f$ continua sul rettangolo $R$ dell'@eq:asc-rectangle, con $|f| \le M$ su $R$. Allora il problema $y' = f(t, y)$, $y(a) = y_0$ ha una soluzione $y \colon J \to [y_0 - r, y_0 + r]$ su $J = [a, a + h]$, dove $h = \min(\alpha, r/M)$. Una sottosuccessione dei poligoni di Eulero $\varphi_m$ converge uniformemente su $J$ a una soluzione di questo tipo.
:::

::: proof
Per il @lem:asc-euler-polygons i poligoni soddisfano $|\varphi_m| \le |y_0| + r$ e hanno pendenze al massimo $M$. Quindi formano un insieme limitato ed equicontinuo di $C(J)$ (@prop:asc-lipschitz-family). Per il @thm:asc-arzela-ascoli una sottosuccessione $\varphi_{m_k}$ converge uniformemente su $J$ a una funzione $\varphi \in C(J)$. I suoi valori appartengono a $[y_0 - r, y_0 + r]$, poiché vi appartengono i valori di ogni $\varphi_m$.

Mostriamo che $g_{m_k}(s) \to f(s, \varphi(s))$ uniformemente su $J$. La funzione $f$ è uniformemente continua sull'insieme compatto $R$ (@thm:mcont-heine-cantor). Sia $\varepsilon > 0$ e scegliamo $\eta > 0$ tale che $|f(s, y) - f(s', y')| < \varepsilon$ ogni volta che $|s - s'| < \eta$ e $|y - y'| < \eta$. Sia $s \in J$ e sia $t_i$ il nodo di $\varphi_m$ con $g_m(s) = f(t_i, y_i)$. Allora $|s - t_i| \le h/m$, e per l'@eq:asc-euler-lipschitz
$$ |y_i - \varphi(s)| \le |\varphi_m(t_i) - \varphi_m(s)| + |\varphi_m(s) - \varphi(s)| \le \frac{Mh}{m} + \lVert \varphi_m - \varphi \rVert_\infty . $$
Per $m = m_k$ con $k$ abbastanza grande, entrambe le stime sono minori di $\eta$, contemporaneamente per ogni $s$. Allora $|g_{m_k}(s) - f(s, \varphi(s))| < \varepsilon$ per ogni $s \in J$.

Fissiamo $t \in J$ e facciamo tendere $k$ a $\infty$ nell'@eq:asc-euler-integral con $m = m_k$. Il primo membro tende a $\varphi(t)$. Al secondo membro, gli integrali differiscono da $\int_a^t f(s, \varphi(s)) \, ds$ al più di $h \sup_{s \in J} |g_{m_k}(s) - f(s, \varphi(s))|$, che tende a $0$. Quindi
$$ \varphi(t) = y_0 + \int_a^t f(s, \varphi(s)) \, ds \qquad (t \in J) . $$
La funzione integranda è continua, quindi $\varphi$ risolve il problema per il @lem:ode-integral-equation.
:::

Quando la soluzione è unica, non serve alcuna sottosuccessione.

::: corollary cor:asc-euler-convergence (Il metodo di Eulero converge)
Se il problema del @thm:asc-peano ha una sola soluzione $y$ su $J$ con valori in $[y_0 - r, y_0 + r]$, allora l'intera successione $\varphi_m$ converge a $y$ uniformemente su $J$.
:::

::: proof
Supponiamo il contrario. Allora esistono un $\varepsilon > 0$ e indici $m_1 < m_2 < \cdots$ con $\lVert \varphi_{m_k} - y \rVert_\infty \ge \varepsilon$ per ogni $k$. La dimostrazione del @thm:asc-peano, applicata ai poligoni $\varphi_{m_k}$, fornisce un'ulteriore sottosuccessione che converge uniformemente a una soluzione con valori in $[y_0 - r, y_0 + r]$. Questa soluzione è $y$, il che contraddice la scelta degli $m_k$.
:::

A differenza della @prop:euler-method-error, questo corollario non richiede una condizione di Lipschitz. Però non dice quanto è veloce la convergenza.

## Molte soluzioni

::: example ex:asc-sqrt-solutions (L'equazione $y' = \sqrt{|y|}$)
La funzione $f(t, y) = \sqrt{|y|}$ è continua su $\mathbb{R}^2$, quindi il @thm:asc-peano vale per ogni dato iniziale. Non soddisfa una condizione di Lipschitz vicino a $y = 0$, poiché $\sqrt{y}/y = 1/\sqrt{y}$ non è limitata. Per $c_1 \le 0 \le c_2$ la funzione
$$ y(t) = \begin{cases} -\tfrac14 (t - c_1)^2 , & t \le c_1 , \\ 0 , & c_1 \le t \le c_2 , \\ \tfrac14 (t - c_2)^2 , & t \ge c_2 \end{cases} $$ {#eq:asc-sqrt-solutions}
risolve $y' = \sqrt{|y|}$ con $y(0) = 0$. Per $t \ge c_2$ si ha $y' = \tfrac12 (t - c_2) = \sqrt{y}$. Per $t \le c_1$ si ha $y' = -\tfrac12 (t - c_1) = \sqrt{-y}$. Nei punti di giunzione entrambe le parti hanno valore $0$ e derivata $0$. Quindi il problema ha infinite soluzioni, come nell'@ex:ode-non-unique. L'@exr:asc-sqrt-solutions mostra che non ce ne sono altre.
:::

La @fig:asc-peano-solutions mostra queste soluzioni e i poligoni di Eulero con valori iniziali vicini a $0$. Da $y(0) = 0$ ogni poligono di Eulero è $0$, quindi i poligoni convergono alla soluzione $y = 0$. Da $y(0) = 10^{-k}$ la soluzione è unica, e i poligoni crescono dopo un ritardo.

::: figure fig:asc-peano-solutions {fig=n3-asc-peano-solutions width=1}
Il problema $y' = \sqrt{|y|}$, $y(0) = 0$. (a) Le soluzioni dell'@eq:asc-sqrt-solutions con $c_1 \in \{ 0, -1, -2 \}$ e $c_2 \in \{ 0, 1, 2 \}$, con quella per $c_1 = -1$ e $c_2 = 2$ in colore. (b) I poligoni di Eulero con passo $\tfrac1{16}$ da $y(0) = 10^{-k}$ per $k = 2, 4, 8, 16$, e da $y(0) = 0$, con $t^2/4$ tratteggiata. Da $0$ il poligono resta sull'asse. Da $10^{-k}$ cresce dopo qualche passo.
:::

## Un programma

Dalla dimostrazione si ricava un programma.

::: algorithm alg:asc-euler-polygon (Poligoni di Eulero con passi dimezzati)
1. dati $f$, l'intervallo $[a, b]$ con $b - a \le r/M$, il valore $y_0$, le costanti $r$ e $M$, il numero iniziale $m_0$ di passi e il numero di livelli
2. per $l = 0, 1, 2, \dots$ fino al numero di livelli
3. | poni $m = 2^l m_0$ e calcola il poligono di Eulero $\varphi_m$ con l'@eq:asc-euler-step con $\tau = (b - a)/m$
4. | se qualche valore $y_i$ soddisfa $|y_i - y_0| > r$, o qualche pendenza supera $M$, fermati con un errore
5. | se $l > 0$, calcola $\lVert \varphi_m - \varphi_{m/2} \rVert_\infty$ come la massima differenza nei nodi dei due poligoni
6. restituisci i valori finali, le pendenze massime e le distanze
:::

La differenza tra due poligoni è lineare tra i nodi di entrambi, quindi il passo 5 richiede solo i nodi. Il passo di Eulero è il ciclo dell'@eq:asc-euler-step, dove il programma chiama il passo $\tau$ con il nome `h`.

```go file=examples/N3/peano/peano.go region=step
for i := 0; i < m; i++ {
    p.T[i+1] = a + float64(i+1)*h
    p.Y[i+1] = p.Y[i] + h*f(p.T[i], p.Y[i])
}
```

Ogni livello controlla il rettangolo e le pendenze, e misura la distanza dal poligono del livello precedente.

```go file=examples/N3/peano/peano.go region=refine
p := Euler(f, a, b, y0, m)
for _, y := range p.Y {
    if math.Abs(y-y0) > r {
        return rep, ErrBox
    }
}
slope := p.MaxSlope()
if slope > bound {
    return rep, ErrSlope
}
gap := 0.0
if l > 0 {
    gap = Dist(p, prev)
}
```

Per $y' = \sqrt{|y|}$ su $[0, 2]$ da $y(0) = 10^{-4}$, il poligono con $10$ passi finisce in $0.649$, quello con $160$ passi in $0.991$ e quello con $20480$ passi in $1.0199$. La soluzione $(\tfrac{t}{2} + 10^{-2})^2$ finisce in $1.0201$. La convergenza è lenta, poiché la pendenza $\sqrt{|y|}$ varia rapidamente vicino a $y = 0$. L'@exr:asc-euler-compute chiede altri calcoli di questo tipo.

::: pitfall
Il @thm:asc-peano non vale per equazioni in alcuni spazi di Banach di dimensione infinita. In $c_0$, sia $f(x)_n = \sqrt{|x_n|} + \frac{1}{n + 1}$. Poiché $|\sqrt{|u|} - \sqrt{|v|}| \le \sqrt{|u - v|}$, questa applicazione $c_0 \to c_0$ è continua. Supponiamo che $x \colon [0, h] \to c_0$ risolva $x' = f(x)$, $x(0) = 0$. Ogni coordinata soddisfa $x_n' = \sqrt{|x_n|} + \frac{1}{n + 1} > 0$, quindi $x_n(t) > 0$ per $t > 0$. Per questi $t$ si ha $(2\sqrt{x_n})' = x_n'/\sqrt{x_n} \ge 1$, il che dà $x_n(t) \ge t^2/4$ per ogni $n$. Questo contraddice $x(t) \in c_0$. La dimostrazione del @thm:asc-peano qui viene meno perché un insieme limitato di $c_0$ non è sempre relativamente compatto.
:::

::: check chk:asc-peano
1. Per $y' = 1 + y^2$, $y(0) = 0$ sul rettangolo con $\alpha = r = 1$, trova $M$ e $h$.
2. Calcola il poligono di Eulero di $y' = \sqrt{|y|}$, $y(0) = 1$ su $[0, 2]$ con $m = 2$ passi.
3. Perché i poligoni di Eulero da $y(0) = 0$ non trovano la soluzione $t^2/4$ di $y' = \sqrt{|y|}$?
:::
