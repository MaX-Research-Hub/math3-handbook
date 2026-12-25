---
title: Esercizi
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/exercises.md
source_hash: "9e4ceaf3"
translator: agent
reviewed_by: ""
---

::: exercise exr:exu-quadratic-t {level=1}
Risolvi $y' = 2ty^2$ con $y(0) = c$, e trova l'intervallo massimale per ogni $c \in \mathbb{R}$. Per quali valori di $c$ la soluzione esiste su tutto $\mathbb{R}$?
:::

::: exercise exr:exu-abs-lipschitz {level=1}
Dimostra che $f(t, y) = |y|$ soddisfa una condizione di Lipschitz rispetto a $y$ su $\mathbb{R}^2$, benché non sia differenziabile sulla retta $y = 0$. Trova tutte le soluzioni di $y' = |y|$ con $y(0) = c$.
:::

::: exercise exr:exu-flow-scalar {level=1}
Trova il flusso $\varphi_t$ di $x' = x$ su $\mathbb{R}$ e di $x' = -x + 1$ su $\mathbb{R}$. Verifica @eq:exu-group, e trova le orbite e gli equilibri di entrambi.
:::

::: exercise exr:exu-tan-interval {level=2}
Trova la soluzione massimale di $y' = 1 + y^2$ con $y(t_0) = y_0$ e il suo intervallo massimale. Dimostra che la sua lunghezza è $\pi$ per ogni punto iniziale, e confrontala con l'intervallo del @thm:exu-picard-lindelof relativo al miglior rettangolo attorno a $(t_0, 0)$.
:::

::: exercise exr:exu-t2-y2 {level=2}
Dimostra che nessuna soluzione di $y' = t^2 + y^2$ esiste su tutto $\mathbb{R}$. Dimostra che l'intervallo massimale di ogni soluzione è contenuto in $(-1 - \pi, 1 + \pi)$. Suggerimento: per $|t| \ge 1$ confronta con $y' = 1 + y^2$, e considera $\arctan y$.
:::

::: exercise exr:exu-sin-global {level=2}
Dimostra che ogni soluzione di $x' = \sin x + t$ esiste su tutto $\mathbb{R}$, e che due soluzioni con valori diversi in $t = 0$ non si incontrano mai. Vale lo stesso per $x' = \sin(x^2) + t^3$?
:::

::: exercise exr:exu-flow-matrix {level=2}
Sia $A$ una matrice $n \times n$. Dimostra che il flusso di $\mathbf{x}' = A\mathbf{x}$ è $\varphi_t(\boldsymbol{\xi}) = e^{tA}\boldsymbol{\xi}$, usando il @thm:lsys-exp-solution. Poi usa il @thm:exu-flow per dimostrare di nuovo che $e^{(t + s)A} = e^{tA}e^{sA}$. Quali proprietà di $e^{tA}$ vengono usate in questa dimostrazione?
:::

::: exercise exr:exu-log-lipschitz {level=2}
Sia $f(y) = -y\log|y|$ per $y \ne 0$ e $f(0) = 0$.

1. Dimostra che $|f(y) - f(z)| \le 3|y - z| \log(1/|y - z|)$ per $|y|, |z| \le e^{-2}$ con $y \ne z$. Suggerimento: per $y$ e $z$ dello stesso segno, scrivi $f(y) - f(z)$ come integrale di $f'$, e usa il fatto che $|\log s|$ decresce su $(0, 1)$.
2. Deduci dal @thm:exu-osgood che $y = 0$ è l'unica soluzione di $y' = f(y)$ per un punto della retta $y = 0$.
3. Risolvi $y' = f(y)$ con $y(0) = y_0 > 0$ mediante la sostituzione $u = \log y$. Dimostra che la soluzione esiste per ogni $t$, non raggiunge mai $0$, e tende a $1$ quando $t$ cresce.
:::

::: exercise exr:exu-sqrt-nonunique {level=2}
Trova tutte le soluzioni di $y' = \sqrt{|y|}$ con $y(0) = 0$, e tutte le soluzioni con $y(0) = -1$. Dimostra che il problema con $y(0) = -1$ ha esattamente una soluzione su $(-\infty, 2)$, ma infinite su $\mathbb{R}$.
:::

::: exercise exr:exu-hard-spring {level=2}
Scrivi $x'' = -x - x^3$ come sistema, e dimostra che $H = \tfrac12 y^2 + \tfrac12 x^2 + \tfrac14 x^4$ è un primo integrale. Dimostra che i suoi insiemi di livello sono compatti, e deduci che tutte le soluzioni esistono per ogni istante. Il membro di destra soddisfa la condizione di crescita della @prop:exu-linear-growth?
:::

::: exercise exr:exu-blowup-compute {level=2 compute=true}
Segui la soluzione di $y' = y^2 - t$ con $y(0) = 1$ mediante il metodo classico di Runge-Kutta finché non esplode, e stima il tempo di esplosione con quattro cifre significative. Vicino all'esplosione il passo deve ridursi, oppure il programma deve passare a $w = 1/y$: ricava l'equazione per $w$ e usala. Ripeti con $y(0) = 0.8$ e $y(0) = 0.75$. Che cosa succede al tempo di esplosione quando $y(0)$ si avvicina a $0.7290$, il valore della @fig:foe-opening?
:::

::: exercise exr:exu-lean {level=2 lean=true}
In Lean con Mathlib, il teorema `ODE_solution_unique` afferma che due soluzioni di $\mathbf{x}' = \mathbf{v}(t, \mathbf{x})$ su $[a, b]$ con lo stesso valore in $a$ coincidono su $[a, b]$, quando $\mathbf{v}(t, \cdot)$ è lipschitziana su un insieme che contiene entrambe le soluzioni. Usalo per dimostrare che due funzioni $f, g \colon \mathbb{R} \to \mathbb{R}$ con $f' = f$, $g' = g$ e $f(0) = g(0)$ coincidono su $[0, b]$ per ogni $b$. Poi deduci che una funzione con $f' = f$ e $f(0) = 1$ è $\exp$ su $[0, b]$.
:::

::: lean exr:exu-lean
:::

::: exercise exr:exu-comparison {level=3}
Sia $f$ continua e localmente lipschitziana su $\mathbb{R}^2$, e sia $y$ la soluzione massimale di $y' = f(t, y)$ con $y(t_0) = b$, su $(\omega_-, \omega_+)$.

1. Sia $f(t, y) \ge y^2$ per ogni $t$ e ogni $y \ge 1$, e sia $b \ge 1$. Dimostra che $\omega_+ \le t_0 + 1/b$.
2. Sia $|f(t, y)| \le 1 + y^2$ ovunque. Dimostra che $\omega_+ \ge t_0 + \pi/2 - \arctan|b|$.
3. Applica entrambe le parti a $y' = y^2 + 1/(1 + t^2)$ con $y(0) = 1$.
:::

::: exercise exr:exu-bounded-global {level=3}
Sia $\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^n$ localmente lipschitziana, e sia $\mathbf{x}$ una soluzione massimale di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ su $(\omega_-, \omega_+)$.

1. Dimostra che se $\mathbf{x}$ è limitata su $[0, \omega_+)$, allora $\omega_+ = \infty$.
2. Dimostra che se $\omega_+ = \infty$ e $\mathbf{x}(t) \to \mathbf{p}$ quando $t$ cresce, allora $\mathbf{f}(\mathbf{p}) = \mathbf{0}$.
3. Fornisci un esempio di soluzione limitata con $\omega_+ = \infty$ che non converge.
:::

::: exercise exr:exu-periodic {level=3}
Sia $\mathbf{x}$ una soluzione massimale di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ con $\mathbf{x}(t_1) = \mathbf{x}(t_2)$ per un certo $t_1 < t_2$, e sia $T = t_2 - t_1$. Dimostra che $\mathbf{x}$ è definita su tutto $\mathbb{R}$, che $\mathbf{x}(t + T) = \mathbf{x}(t)$ per ogni $t$, e che l'orbita è la curva chiusa $\mathbf{x}([t_1, t_2])$. Dimostra che se $\mathbf{x}$ non è costante, allora esiste un $p > 0$ minimo tale che $\mathbf{x}(t + p) = \mathbf{x}(t)$ per ogni $t$.
:::

::: exercise exr:exu-sublevel {level=3}
Sia $\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^n$ localmente lipschitziana.

1. Sia $H \colon \mathbb{R}^n \to \mathbb{R}$ di classe $C^1$ con $\nabla H \cdot \mathbf{f} \le 0$ ovunque, e sia ogni insieme $\{ H \le c \}$ compatto. Dimostra che questi insiemi sono positivamente invarianti e che ogni soluzione esiste per ogni $t \ge 0$.
2. Sia $\mathbf{x} \cdot \mathbf{f}(\mathbf{x}) < 0$ per ogni $\mathbf{x}$ con $\lVert \mathbf{x} \rVert = R$, rispetto alla norma euclidea. Dimostra che la palla chiusa $\bar B(\mathbf{0}, R)$ è positivamente invariante.
3. Dimostra che ogni palla chiusa centrata in $\mathbf{0}$ è positivamente invariante per $x' = -x + y^2$, $y' = -y - xy$, e che ogni soluzione esiste per ogni $t \ge 0$.
:::

::: exercise exr:exu-osgood-paper {level=4 source=osgood1898}
Nel suo articolo del 1898 [@osgood1898], Osgood dimostrò che $dy/dx = f(x, y)$ ammette una soluzione per $f$ continua, senza la condizione di Lipschitz, e diede una condizione più debole su $f$ sotto la quale la soluzione è unica. La condizione della @def:exu-osgood-condition non può essere indebolita nel senso seguente. Sia $\omega$ continua, crescente e concava su $[0, \infty)$, con $\omega(0) = 0$, $\omega(r) > 0$ per $r > 0$, e $\int_0^1 dr/\omega(r) < \infty$.

1. Dimostra che $|\omega(a) - \omega(b)| \le \omega(|a - b|)$ per $a, b \ge 0$, e che $f(y) = \omega(|y|)$ soddisfa $|f(y) - f(z)| \le \omega(|y - z|)$.
2. Dimostra che $y' = \omega(|y|)$, $y(0) = 0$ ha una soluzione positiva per $t > 0$, oltre a $y = 0$.
3. Quali $\omega(r) = r^\alpha$ soddisfano @eq:exu-osgood-integral?
:::

::: exercise exr:exu-lindelof-paper {level=4 source=lindelof1894}
Picard dimostrò che le sue iterate convergono su un intervallo $|t - t_0| \le h$ con $h$ minore di $a$, $b/M$ e $1/L$, dove $L$ è la costante di Lipschitz. La nota di Lindelöf [@lindelof1894] elimina il vincolo $1/L$. Dimostra il suo risultato per un'equazione sul rettangolo $|t - t_0| \le a$, $|y - y_0| \le b$, con $h = \min(a, b/M)$. Dimostra per induzione che le iterate restano nel rettangolo e che
$$ |\varphi_{k+1}(t) - \varphi_k(t)| \le \frac{M L^k |t - t_0|^{k+1}}{(k + 1)!} , $$
e deduci la convergenza uniforme. Confronta con la norma pesata di N3 (@def:cmap-weighted-norm), che raggiunge lo stesso intervallo.
:::
