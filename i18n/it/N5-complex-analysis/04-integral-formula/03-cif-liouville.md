---
title: Stime di Cauchy e teorema di Liouville
source: content/N5-complex-analysis/04-integral-formula/03-cif-liouville.md
source_hash: "c88a650c"
translator: agent
reviewed_by: ""
---

La formula dei coefficienti @eq:cif-coefficients, insieme alla stima con la lunghezza del Capitolo 3, limita le derivate di una funzione olomorfa in un punto con la grandezza della funzione su una circonferenza. La stima è abbastanza forte da mostrare che una funzione intera non può restare limitata se non è costante.

## Le stime

::: theorem thm:cif-estimates (Stime di Cauchy)
Sia $f$ olomorfa su un insieme aperto che contiene $\bar D(a, r)$, e sia $M_r$ il valore massimo di $|f|$ su $C(a, r)$. Allora per ogni $n \ge 0$,
$$ |f^{(n)}(a)| \le \frac{n! \, M_r}{r^n} , \qquad |a_n| \le \frac{M_r}{r^n} . $$ {#eq:cif-estimates}
:::

::: proof
Sulla circonferenza, $|f(\zeta)/(\zeta - a)^{n + 1}| \le M_r / r^{n + 1}$, e la circonferenza ha lunghezza $2\pi r$. La stima con la lunghezza @eq:cint-estimate applicata all'@eq:cif-coefficients dà $|a_n| \le \frac{1}{2\pi} \cdot 2\pi r \cdot M_r / r^{n + 1} = M_r / r^n$. Moltiplica per $n!$.
:::

::: lean thm:cif-estimates
:::

Queste disuguaglianze sono le **stime di Cauchy**. Dicono che i coefficienti di Taylor di una funzione limitata da $M$ su un disco di raggio $r$ decrescono almeno tanto velocemente quanto $M r^{-n}$. Una funzione reale può essere piccola su un intervallo e avere comunque derivate enormi: $\varepsilon \sin(x/\varepsilon^2)$ è al più $\varepsilon$ in valore assoluto, ma la sua derivata in $0$ è $1/\varepsilon$. Per le funzioni olomorfe questo non può accadere.

::: example ex:cif-estimates (Stime per $e^z$)
Per $f = e^z$ e $a = 0$, il massimo di $|e^z| = e^{\operatorname{Re} z}$ su $C(0, r)$ è $e^r$. Quindi l'@eq:cif-estimates dà $1/n! = |a_n| \le e^r / r^n$ per ogni $r > 0$. Il secondo membro è minimo per $r = n$, dove vale $e^n / n^n$. Questa è una limitazione inferiore $n! \ge n^n e^{-n}$, una forma debole della formula di Stirling, corretta a meno di un fattore dell'ordine di $\sqrt n$.
:::

## Il teorema di Liouville

Applica la stima per $n = 1$ a una funzione intera limitata. La costante $M$ è la stessa su ogni circonferenza, e il raggio può essere grande quanto si vuole. La @fig:cif-liouville mostra la stima $M/R$ su tre circonferenze.

::: figure fig:cif-liouville {fig=n5-cif-liouville width=1}
(a) Circonferenze di raggio $1$, $2$ e $3$ attorno a un punto $a$. (b) Se $|f| \le M$ su $\mathbb{C}$, la circonferenza di raggio $R$ dà $|f'(a)| \le M/R$. Il grafico mostra questa stima per $M = 1$, con i valori $1$, $1/2$ e $1/3$ indicati. Tende a $0$ al crescere di $R$, quindi $f'(a) = 0$.
:::

::: theorem thm:cif-liouville (Teorema di Liouville)
Una funzione intera limitata è costante.
:::

::: proof
Sia $|f(z)| \le M$ per ogni $z$. Per ogni $a$ e ogni $R > 0$, l'@eq:cif-estimates con $n = 1$ dà $|f'(a)| \le M/R$. Per $R \to \infty$ si ottiene $f'(a) = 0$. Quindi $f' = 0$ su $\mathbb{C}$, e $f$ è costante per il @thm:hol-zero-derivative.
:::

::: lean thm:cif-liouville
:::

Questo è il **teorema di Liouville**. Non vale per le funzioni reali: $\sin x$ e $1/(1 + x^2)$ sono limitate su $\mathbb{R}$ e hanno derivate di ogni ordine. Nel piano complesso $|\sin(iy)| = \sinh |y|$ non è limitata, e $1/(1 + z^2)$ non è intera. Una funzione limitata e non costante su $\mathbb{R}$ non può avere un'estensione olomorfa a tutto $\mathbb{C}$.

La stessa dimostrazione con $n$ più grande mostra che una funzione intera di crescita polinomiale è un polinomio.

::: proposition prop:cif-polynomial-growth (Funzioni intere di crescita polinomiale)
Sia $f$ intera e supponi che esistano costanti $A$, $B$ e un intero $N \ge 0$ tali che $|f(z)| \le A + B |z|^N$ per ogni $z$. Allora $f$ è un polinomio di grado al più $N$.
:::

::: proof
Per il @thm:cif-analytic, $f(z) = \sum_n a_n z^n$ su tutto $\mathbb{C}$. Per $n > N$, la stima su $C(0, R)$ dà $|a_n| \le (A + B R^N)/R^n$, che tende a $0$ al crescere di $R$. Quindi $a_n = 0$ per $n > N$.
:::

::: lean prop:cif-polynomial-growth
:::

## Il teorema fondamentale dell'algebra

S23 afferma che ogni polinomio di grado almeno $1$ ha una radice complessa, il teorema fondamentale dell'algebra. Il teorema di Liouville fornisce una dimostrazione breve, che chiamiamo **dimostrazione di Liouville del teorema fondamentale** per distinguerla dall'enunciato.

::: theorem thm:cif-fta (Teorema fondamentale dell'algebra)
Ogni polinomio $p(z) = c_n z^n + \dots + c_1 z + c_0$ a coefficienti complessi, con $n \ge 1$ e $c_n \neq 0$, ha una radice in $\mathbb{C}$. Quindi $p(z) = c_n (z - z_1) \cdots (z - z_n)$ per qualche $z_1, \dots, z_n \in \mathbb{C}$.
:::

::: proof
Supponi che $p$ non abbia radici. Allora $f = 1/p$ è intera. Per $|z| \ge 1$,
$$ |p(z)| \ge |c_n| |z|^n - \big( |c_{n-1}| + \dots + |c_0| \big) |z|^{n-1} = |z|^{n-1} \big( |c_n| |z| - S \big) , $$
con $S = |c_{n-1}| + \dots + |c_0|$. Quindi $|p(z)| \ge |c_n| |z|^n / 2$ quando $|z| \ge R = \max(1, 2S/|c_n|)$, e lì $|f(z)| \le 2/|c_n|$. Sul disco compatto $\bar D(0, R)$ la funzione continua $f$ è anch'essa limitata (@thm:mcont-extreme-value). Quindi $f$ è una funzione intera limitata, ed è costante per il @thm:cif-liouville. Allora $p$ è costante, il che contraddice $n \ge 1$ e $c_n \neq 0$.

Per la fattorizzazione, sia $z_1$ una radice. La divisione per $z - z_1$ dà $p(z) = (z - z_1) q(z)$ con $q$ di grado $n - 1$ e lo stesso coefficiente direttivo. L'induzione su $n$ completa la dimostrazione.
:::

::: lean thm:cif-fta
:::

La dimostrazione usa la grandezza di $p$ all'infinito ma non dice nulla su dove si trovino le radici. Il Capitolo 7 conta le radici all'interno di una curva con il principio dell'argomento e le trova con il teorema di Rouché.

::: check chk:cif-liouville
1. Sia $f$ olomorfa su un intorno di $\bar D(0, 2)$ con $|f| \le 5$ su $C(0, 2)$. Maggiora $|f'(0)|$, $|f''(0)|$ e $|f^{(10)}(0)|$.
2. Sia $f$ intera con $|f(z)| \le 3 + |z|^2$. Che cosa può essere $f$? Fai due esempi.
3. Sia $f$ intera con $|f(z)| \ge 1$ per ogni $z$. Dimostra che $f$ è costante.
:::
