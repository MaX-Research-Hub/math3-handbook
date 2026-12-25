---
title: Derivazione e integrazione termine a termine
source: content/N1-calculus/15-power-series/03-ps-termwise.md
source_hash: "e7dca7d9"
translator: agent
reviewed_by: ""
---

Deriva la serie geometrica termine a termine:
$$ \frac{d}{dx} \bigl(1 + x + x^2 + x^3 + \cdots\bigr) \overset{?}{=} 1 + 2x + 3x^2 + \cdots . $$
Il membro di sinistra è la derivata di $1/(1 - x)$, che vale $1/(1 - x)^2$ per il @thm:derivative-rules. Il membro di destra è $\sum (n + 1) x^n$, la cui somma è $1/(1 - x)^2$ per $|x| < 1$ per l'@ex:ser-cauchy-geometric. La regola non vale per le serie di funzioni in generale (Capitolo 14), ma per le serie di potenze funziona dentro il raggio di convergenza.

Chiamiamo $\sum_{n=1}^\infty n c_n x^{n-1}$ la serie derivata di $\sum_{n=0}^\infty c_n x^n$; è la serie delle derivate dei termini. La serie integrata $\sum_{n=0}^\infty c_n x^{n+1}/(n + 1)$ è la serie delle primitive dei termini che si annullano in 0.

::: lemma lem:ps-derived-radius (Stesso raggio)
Una serie di potenze, la sua serie derivata e la sua serie integrata hanno lo stesso raggio di convergenza.
:::

::: proof
Per $x \ne 0$ la serie derivata è $\frac1x \sum n c_n x^n$ e quella integrata è $x \sum c_n x^n/(n + 1)$. Quindi basta confrontare i raggi di $\sum c_n x^n$, $\sum n c_n x^n$ e $\sum c_n x^n/(n + 1)$. Per il @thm:cauchy-hadamard confrontiamo
$$ \rho = \limsup \sqrt[n]{|c_n|} , \qquad \limsup \sqrt[n]{n} \sqrt[n]{|c_n|} , \qquad \limsup \frac{\sqrt[n]{|c_n|}}{\sqrt[n]{n + 1}} . $$
Qui $\sqrt[n]{n} \to 1$ per la @prop:seq-nth-root-n, e $\sqrt[n]{n + 1} \to 1$, poiché $\sqrt[n]{n} \le \sqrt[n]{n + 1} \le \sqrt[n]{2} \sqrt[n]{n}$ e $\sqrt[n]{2} \to 1$ per la @prop:seq-root-of-constant.

Resta da provare: se $u_n \ge 0$ e $v_n \to 1$, allora $\limsup u_n v_n = \limsup u_n = \rho$. Sia $0 < \varepsilon < 1$. Da un certo indice in poi si ha $(1 - \varepsilon) u_n \le u_n v_n \le (1 + \varepsilon) u_n$, quindi $(1 - \varepsilon)\rho \le \limsup u_n v_n \le (1 + \varepsilon)\rho$ quando $\rho < \infty$, ed $\varepsilon$ è arbitrario. Quando $\rho = \infty$, la disuguaglianza di sinistra mostra che entrambi sono $\infty$.
:::

::: lean lem:ps-derived-radius
:::

::: theorem thm:power-series-differentiable (Derivazione termine a termine)
Sia $f(x) = \sum_{n=0}^\infty c_n x^n$ con raggio di convergenza $R > 0$. Allora $f$ è derivabile su $(-R, R)$ e
$$ f'(x) = \sum_{n=1}^\infty n c_n x^{n-1} \qquad\text{per } |x| < R , $$ {#eq:ps-derivative}
dove la serie derivata ha lo stesso raggio $R$.
:::

::: proof
Fissiamo $x_0$ con $|x_0| < R$ e scegliamo $r$ con $|x_0| < r < R$. La derivata della somma parziale $s_N(x) = \sum_{n=0}^N c_n x^n$ è la somma parziale $s_N'$ della serie derivata. Questa serie ha raggio $R$ per il @lem:ps-derived-radius, quindi per il @thm:ps-uniform le $s_N'$ convergono uniformemente su $[-r, r]$ alla loro somma $g$. Inoltre $s_N(0) = c_0$ converge. Quindi, per il @thm:uniform-limit-derivative, $f = \lim s_N$ è derivabile su $[-r, r]$ con $f' = g$. Poiché $x_0$ sta dentro $(-r, r)$, questa è la derivata di $f$ in $x_0$.
:::

La serie derivata è a sua volta una serie di potenze con raggio $R$, quindi il teorema le si può applicare di nuovo.

::: corollary cor:ps-smooth (Le serie di potenze sono funzioni lisce)
Sia $f(x) = \sum c_n x^n$ con raggio $R > 0$. Allora $f$ ha derivate di ogni ordine su $(-R, R)$, quindi è di classe $C^k$ per ogni $k$ (@def:class-ck), e
$$ f^{(k)}(x) = \sum_{n=k}^\infty n(n - 1) \cdots (n - k + 1) \, c_n x^{n-k} . $$
In particolare $f^{(k)}(0) = k! \, c_k$, cioè
$$ c_k = \frac{f^{(k)}(0)}{k!} \qquad\text{per } k = 0, 1, 2, \dots $$ {#eq:ps-coefficient}
:::

::: proof
Per induzione su $k$ con il @thm:power-series-differentiable. Ogni $f^{(k)}$ è derivabile, quindi è continua. In $x = 0$ l'unico termine non nullo è quello con $n = k$, ed è $k!\, c_k$.
:::

::: corollary cor:ps-uniqueness (Unicità dei coefficienti)
Se $\sum a_n x^n$ e $\sum b_n x^n$ convergono e hanno la stessa somma su un intervallo $(-\delta, \delta)$ con $\delta > 0$, allora $a_n = b_n$ per ogni $n$.
:::

::: proof
La somma comune $f$ ha $a_n = f^{(n)}(0)/n! = b_n$ per l'@eq:ps-coefficient. Le derivate in 0 usano solo i valori di $f$ vicino a 0.
:::

L'unicità vuol dire che ogni modo di trovare una serie di potenze di una funzione dà gli stessi coefficienti. L'integrazione termine a termine segue dalla derivazione.

::: proposition prop:ps-integrate (Integrazione termine a termine)
Sia $f(x) = \sum c_n x^n$ con raggio $R > 0$. Per $|x| < R$,
$$ \int_0^x f(t) \, dt = \sum_{n=0}^\infty \frac{c_n}{n + 1} x^{n+1} . $$
:::

::: proof
Sia $F$ la somma della serie integrata. Ha raggio $R$ per il @lem:ps-derived-radius, e la sua serie derivata è $\sum c_n x^n$, quindi $F' = f$ su $(-R, R)$ per il @thm:power-series-differentiable. La funzione $f$ è continua, e il @thm:ftc-second dà $\int_0^x f = F(x) - F(0) = F(x)$.
:::

Il @thm:uniform-limit-integral dà una seconda dimostrazione. Integrando la serie geometrica si ottengono due nuove serie.

::: example ex:ps-log-arctan (Due serie per integrazione)
1. Per $|t| < 1$, la @prop:ser-geometric dà $\frac{1}{1 + t} = \sum_{n=0}^\infty (-1)^n t^n$. Integriamo da 0 a $x$ con la @prop:ps-integrate e spostiamo l'indice:
$$ L(x) = \int_0^x \frac{dt}{1 + t} = \sum_{n=1}^\infty \frac{(-1)^{n+1}}{n} x^n = x - \frac{x^2}{2} + \frac{x^3}{3} - \cdots \qquad\text{per } |x| < 1 . $$ {#eq:ps-log-series}
Il Capitolo 16 mostra che $L(x) = \ln(1 + x)$.
2. Allo stesso modo, $\frac{1}{1 + t^2} = \sum (-1)^n t^{2n}$ per $|t| < 1$ dà
$$ A(x) = \int_0^x \frac{dt}{1 + t^2} = \sum_{n=0}^\infty \frac{(-1)^n}{2n + 1} x^{2n+1} = x - \frac{x^3}{3} + \frac{x^5}{5} - \cdots \qquad\text{per } |x| < 1 . $$ {#eq:ps-arctan-series}
Il Capitolo 16 mostra che $A(x) = \arctan x$.
:::

La @fig:ps-termwise disegna la serie derivata della serie geometrica.

::: figure fig:ps-termwise {fig=n1-termwise-derivative width=1}
Derivazione termine a termine della serie geometrica. (a) $f(x) = 1/(1 - x)$ e le sue somme parziali $s_4$ e $s_8$. (b) $f'(x) = 1/(1 - x)^2$ e le derivate $s_4'$ e $s_8'$, che sono le somme parziali della serie derivata. Entrambe convergono su $(-1, 1)$; le derivate si avvicinano più lentamente vicino agli estremi.
:::

La serie dell'@eq:ps-log-series in $x = -\frac12$ dà una serie rapida per $\ln 2$, poiché $L(-\tfrac12) = \ln \tfrac12 = -\ln 2$:
$$ \ln 2 = \sum_{n=1}^\infty \frac{1}{n \, 2^n} = \frac12 + \frac18 + \frac{1}{24} + \cdots . $$

::: example ex:ps-ln2 (Dieci termini per ln 2)
La coda dopo $N$ termini è
$$ \sum_{n > N} \frac{1}{n \, 2^n} \le \frac{1}{N + 1} \sum_{n > N} \frac{1}{2^n} = \frac{1}{(N + 1) \, 2^N} . $$
Per $N = 10$ la somma parziale è $0.693064856\dots$ e la stima è $8.88 \times 10^{-5}$. Poiché $\ln 2 = 0.693147180\dots$, l'errore è $8.23 \times 10^{-5}$, vicino alla stima. Venti termini danno un errore minore di $4.6 \times 10^{-8}$.
:::

::: pitfall pit:ps-termwise-ends
Agli estremi una serie e la sua serie derivata possono comportarsi in modo diverso. La serie $\sum x^n/n^2$ converge su $[-1, 1]$, ma la sua serie derivata $\sum x^{n-1}/n$ diverge in $x = 1$. L'integrazione può aggiungere un estremo: $\sum (-1)^n x^n$ diverge in $x = 1$, ma l'@eq:ps-log-series vi converge. Osserva anche l'indice: la serie derivata comincia da $n = 1$.
:::

::: check chk:ps-termwise
1. Deriva due volte $\sum_{n=0}^\infty x^n$ per trovare una serie di potenze di $2/(1 - x)^3$.
2. Calcola $f^{(5)}(0)$ con $f(x) = \sum_{n=0}^\infty (n + 1)^2 x^n$.
3. Trova una serie di potenze di $\int_0^x \frac{dt}{1 - t^2}$ su $(-1, 1)$.
:::
