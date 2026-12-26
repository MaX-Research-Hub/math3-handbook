---
title: Singolarità isolate
source: content/N5-complex-analysis/05-laurent/03-laur-classification.md
source_hash: "40b090fd"
translator: agent
reviewed_by: ""
---

Una funzione come $\sin z / z$, $1/z^2$ o $e^{1/z}$ è olomorfa in un intorno di $0$ ma non è definita in $0$. La serie di Laurent su un disco privato del centro, con centro in quel punto, dice come si comporta la funzione lì vicino.

## Tre tipi

::: definition def:laur-isolated (Singolarità isolata)
Sia $f$ olomorfa su un disco privato del centro $D'(a, r) = \{ 0 < |z - a| < r \}$ con $r > 0$. Allora $a$ è una **singolarità isolata** di $f$. La funzione può essere definita in $a$ oppure no, e il suo valore lì non conta.
:::

::: lean def:laur-isolated
:::

Per il @thm:laur-laurent con la corona circolare $A(a; 0, r)$, la funzione ha una serie di Laurent
$$ f(z) = \sum_{n = -\infty}^{\infty} c_n (z - a)^n \quad (0 < |z - a| < r) . $$ {#eq:laur-punctured}

::: definition def:laur-principal-part (Parte principale)
La **parte principale** di $f$ nella singolarità isolata $a$ è la parte negativa $\sum_{n \ge 1} c_{-n} (z - a)^{-n}$ della serie @eq:laur-punctured.
:::

::: lean def:laur-principal-part
:::

La parte negativa dell'@eq:laur-punctured converge per $|z - a| > 0$, per la discussione dopo la @def:laur-laurent-series con $r = 0$. Quindi la parte principale $P(z)$ è olomorfa su $\mathbb{C} \setminus \{a\}$, e $f - P$ è la somma di una serie di potenze su $D'(a, r)$. Con il valore $c_0$ in $a$, la funzione $f - P$ è olomorfa su tutto il disco $D(a, r)$. La parte principale contiene tutto il cattivo comportamento di $f$ in $a$, e i tre tipi seguenti differiscono solo per questa parte.

::: definition def:laur-removable (Singolarità eliminabile)
La singolarità isolata $a$ di $f$ è una **singolarità eliminabile** quando esiste una funzione $g$, olomorfa su $D(a, r)$, con $g = f$ su $D'(a, r)$.
:::

::: lean def:laur-removable
:::

::: definition def:laur-pole (Polo)
La singolarità isolata $a$ di $f$ è un **polo** quando la parte principale di $f$ in $a$ ha almeno un termine non nullo e solo un numero finito di termini non nulli.
:::

::: lean def:laur-pole
:::

::: definition def:laur-essential (Singolarità essenziale)
La singolarità isolata $a$ di $f$ è una **singolarità essenziale** quando la parte principale di $f$ in $a$ ha infiniti termini non nulli.
:::

::: lean def:laur-essential
:::

Una singolarità è eliminabile esattamente quando la sua parte principale è $0$. Se la parte principale è $0$, allora $g = f - P$ con $g(a) = c_0$ è l'estensione. Se esiste un'estensione $g$, la sua serie di Taylor rispetto ad $a$ converge a $f$ su $D'(a, r)$, quindi per la @prop:laur-uniqueness è la serie di Laurent, e non ha potenze negative. Quindi ogni singolarità isolata è di uno e uno solo dei tre tipi.

::: example ex:laur-types (Tre tipi in $0$)
1. Per $z \neq 0$, la serie del seno dà $\frac{\sin z}{z} = 1 - \frac{z^2}{3!} + \frac{z^4}{5!} - \cdots$. La parte principale è $0$, quindi $0$ è una singolarità eliminabile. L'estensione vale $1$ in $0$.
2. La funzione $\frac{1 + z}{z^2} = z^{-2} + z^{-1}$ ha parte principale $z^{-2} + z^{-1}$ in $0$, quindi $0$ è un polo.
3. La funzione $e^{1/z}$ ha parte principale $\sum_{n \ge 1} z^{-n}/n!$ in $0$, con infiniti termini. Quindi $0$ è una singolarità essenziale.
:::

La @fig:laur-removable mostra la prima funzione sull'asse reale. Il suo grafico ha un buco in $0$, e l'estensione lo riempie.

::: figure fig:laur-removable {fig=n5-laur-removable width=0.6}
Il grafico di $\sin x / x$ per $-12 \le x \le 12$. La funzione non è definita in $0$, ma tende a $1$ lì, e il punto $(0, 1)$ riempie il buco. Gli zeri sono in $x = k\pi$, $k \neq 0$.
:::

## Il teorema di Riemann

Come possiamo vedere che una singolarità è eliminabile senza calcolare una serie di Laurent? Basta che $f$ sia limitata in un intorno del punto.

::: theorem thm:laur-riemann-removable (Teorema di Riemann sulle singolarità eliminabili)
Sia $a$ una singolarità isolata di $f$. Supponi che $|f(z)| \le M$ per $0 < |z - a| < s$, con $s > 0$. Allora $a$ è una singolarità eliminabile di $f$. Più in generale, la conclusione vale quando $(z - a) f(z) \to 0$ per $z \to a$.
:::

::: proof
Dimostriamo la forma generale. Sia $M(\rho)$ il valore massimo di $|f|$ su $C(a, \rho)$ per $\rho > 0$ piccolo. L'ipotesi dice che $\rho \, M(\rho) \to 0$ per $\rho \to 0$. Per $n \ge 1$, la @prop:laur-coefficients dà
$$ |c_{-n}| \le M(\rho) \, \rho^{n} = \rho M(\rho) \cdot \rho^{n - 1} \le \rho M(\rho) \quad (\rho \le 1) . $$
Il secondo membro tende a $0$, e $c_{-n}$ non dipende da $\rho$. Quindi $c_{-n} = 0$ per ogni $n \ge 1$, e la parte principale è $0$. Una funzione limitata soddisfa $|(z - a) f(z)| \le M |z - a| \to 0$.
:::

::: lean thm:laur-riemann-removable
:::

Il teorema ha una forma utile. Sia $f$ olomorfa su $D'(a, r)$ e continua in $a$, oppure solo limitata in un intorno di $a$. Allora $f$ si estende a una funzione olomorfa su $D(a, r)$, e l'estensione è analitica in $a$. Non serve alcuna condizione sulle derivate in $a$.

::: example ex:laur-riemann (Un quoziente con un punto eliminabile)
Sia $f(z) = (e^z - 1 - z)/z^2$ per $z \neq 0$. In un intorno di $0$, la serie dà $|e^z - 1 - z| \le |z|^2 \sum_{n \ge 2} |z|^{n-2}/n! \le |z|^2 e^{|z|}$. Quindi $|f(z)| \le e$ per $0 < |z| < 1$, e il @thm:laur-riemann-removable mostra che $0$ è eliminabile. La serie dà il valore $\frac12$ dell'estensione in $0$.
:::

::: pitfall pit:laur-real-bounded (Essere limitata sull'asse reale non basta)
La funzione $f(z) = e^{-1/z^2}$ soddisfa $0 < f(x) \le 1$ per $x$ reale, $x \ne 0$, e $f(x) \to 0$ per $x \to 0$. Ma $0$ è una singolarità essenziale, poiché $e^{-1/z^2} = \sum_n (-1)^n z^{-2n}/n!$. Sull'asse immaginario $f(iy) = e^{1/y^2} \to \infty$. Il teorema di Riemann richiede che la funzione sia limitata su tutto un disco privato del centro.
:::

::: check chk:laur-classification
1. Classifica la singolarità in $0$ di $\frac{1 - \cos z}{z^2}$, di $\frac{\cos z}{z^3}$ e di $z \sin \frac1z$.
2. Trova la parte principale di $\frac{e^z}{z^2}$ in $0$.
3. Sia $f$ olomorfa su $D'(0, 1)$ con $|f(z)| \le |z|^{-1/2}$. Dimostra che $0$ è eliminabile, così che $f$ è in effetti limitata in un intorno di $0$.
:::
